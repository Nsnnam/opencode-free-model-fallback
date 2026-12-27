# opencode-free-model-fallback
Chuyển tự động cái model free trong opencode
# OpenCode Free Model Fallback

Cấu hình OpenCode V2 mặc định dùng `opencode/hy4-flash-free`, bật auto-compaction và tự động chuyển sang các model `opencode/*-free` khác khi model hiện tại gặp lỗi hết quota, rate limit, quá context, model không khả dụng hoặc lỗi server.

> Đây là cơ chế fallback theo hạn mức riêng của từng model free. Plugin **không** vượt giới hạn/quota phía server và không sửa mã nguồn OpenCode. Khi tất cả model free đều hết hạn mức, OpenCode sẽ báo lỗi như bình thường.

Đã kiểm thử với **OpenCode 2.6.7** (Windows, Node.js). Không chứa API key, token hay thông tin tài khoản.

---

## 1. Tính năng

- Model mặc định: `opencode/hy4-flash-free`.
- Compaction tự động (`auto: true`, `background: true`, giữ lại `24000` token).
- Fallback ngay trong cùng request khi gặp:
  - `429` / rate limit / hết quota free (`usage limit`, `quota`, ...).
  - `402`, `403`.
  - `413` hoặc lỗi context quá dài.
  - `404` / model không tồn tại, không hỗ trợ.
  - `5xx` / lỗi server.
- Khi fallback thành công, session tự chuyển sang model dự phòng cho các request tiếp theo.
- Có cooldown cho model lỗi để tránh gọi lại liên tục.
- Lỗi context: ưu tiên model còn dùng được có cửa sổ input lớn nhất; sau khi compaction xong sẽ xóa danh sách tránh model do context.
- Ghi log JSONL để theo dõi các lần chuyển model.

## 2. Thứ tự fallback mặc định

1. `hy4-flash-free`
2. `nemotron-3.5-super-vl-free`
3. `muse-ember-1.1-free`
4. `flint-v1.1-free`
5. `nemotron-3.5-lightning-free`
6. `iceman-free`
7. `deepseek-v4.1-flash-free`
8. `mimo-v2.6-flash-free`
9. `big-pickle`

Tất cả thuộc provider `opencode`.

Giới hạn tham khảo (plugin tự đọc catalog live từ OpenCode và dùng bảng dưới đây làm dự phòng):

| Model | Context | Input | Output |
| --- | ---: | ---: | ---: |
| `hy4-flash-free` | 1,048,576 | 983,040 | 65,536 |
| `nemotron-3.5-super-vl-free` | 1,048,576 | 1,048,576 | 131,072 |
| `muse-ember-1.1-free` | 1,048,576 | 270,000 | 131,072 |
| `flint-v1.1-free` | 262,144 | 262,144 | 65,536 |
| `nemotron-3.5-lightning-free` | 262,144 | 262,144 | 131,072 |
| `iceman-free` | 262,144 | 131,072 | 131,072 |
| `deepseek-v4.1-flash-free` | 200,000 | 200,000 | 32,000 |
| `mimo-v2.6-flash-free` | 200,000 | 200,000 | 32,000 |
| `big-pickle` | 200,000 | 160,000 | 32,000 |

## 3. Cài đặt

Yêu cầu: OpenCode V2 đã cài và đăng nhập/chạy được với provider `opencode`.

### Bước 1: Tạo cấu hình `opencode.json`

Tạo file:

```text
~/.config/opencode/opencode.json
```

Trên Windows: `C:\Users\<TênNgườiDùng>\.config\opencode\opencode.json`

Nội dung:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "opencode/hy4-flash-free",
  "compaction": {
    "auto": true,
    "background": true,
    "keep": {
      "tokens": 24000
    }
  }
}
```

### Bước 2: Tạo plugin

Tạo thư mục và file:

```text
~/.config/opencode/plugins/free-model-fallback/index.js
```

Trên Windows: `C:\Users\<TênNgườiDùng>\.config\opencode\plugins\free-model-fallback\index.js`

Dán toàn bộ nội dung sau:

```js
import { Plugin } from "@opencode/plugin"
import * as zlib from "node:zlib"
import { appendFileSync, mkdirSync } from "node:fs"
import { homedir } from "node:os"
import { dirname, join } from "node:path"

const DEFAULT_MODELS = [
  "hy4-flash-free",
  "nemotron-3.5-super-vl-free",
  "muse-ember-1.1-free",
  "flint-v1.1-free",
  "nemotron-3.5-lightning-free",
  "iceman-free",
  "deepseek-v4.1-flash-free",
  "mimo-v2.6-flash-free",
  "big-pickle",
]

// Fallback values from models.dev in case the live model catalog is unavailable.
const DEFAULT_LIMITS = {
  "hy4-flash-free": { context: 1048576, input: 983040, output: 65536 },
  "nemotron-3.5-super-vl-free": { context: 1048576, input: 1048576, output: 131072 },
  "muse-ember-1.1-free": { context: 1048576, input: 270000, output: 131072 },
  "flint-v1.1-free": { context: 262144, input: 262144, output: 65536 },
  "nemotron-3.5-lightning-free": { context: 262144, input: 262144, output: 131072 },
  "iceman-free": { context: 262144, input: 131072, output: 131072 },
  "deepseek-v4.1-flash-free": { context: 200000, input: 200000, output: 32000 },
  "mimo-v2.6-flash-free": { context: 200000, input: 200000, output: 32000 },
  "big-pickle": { context: 200000, input: 160000, output: 32000 },
}

const DEFAULTS = {
  providerID: "opencode",
  models: DEFAULT_MODELS,
  cooldownSeconds: 60,
  quotaCooldownSeconds: 900,
  modelCooldownSeconds: 3600,
  serverCooldownSeconds: 30,
  maxAttempts: 12,
  logFile: join(homedir(), ".local", "share", "opencode", "free-model-fallback.log"),
}

function normalizeId(id) {
  return String(id ?? "").replace(/^opencode\//, "")
}

async function decodeRequestBodyAsync(request) {
  try {
    const enc = (request.headers.get("content-encoding") || "").toLowerCase()
    let buf = Buffer.from(await request.clone().arrayBuffer())
    if (enc.includes("gzip")) buf = zlib.gunzipSync(buf)
    else if (enc.includes("deflate")) buf = zlib.inflateSync(buf)
    else if (enc.includes("br")) buf = zlib.brotliDecompressSync(buf)
    else if (enc.includes("zstd") && typeof zlib.zstdDecompressSync === "function") buf = zlib.zstdDecompressSync(buf)
    const json = JSON.parse(buf.toString("utf8"))
    if (!json || typeof json !== "object" || typeof json.model !== "string") return null
    return json
  } catch {
    return null
  }
}

function parseRetryAfterMs(value) {
  if (!value) return null
  const n = Number(value)
  if (Number.isFinite(n)) return Math.max(0, n * 1000)
  const t = Date.parse(value)
  if (Number.isFinite(t)) return Math.max(0, t - Date.now())
  return null
}

export default Plugin.define({
  id: "free-model-fallback",
  async setup(ctx) {
    const opts = { ...DEFAULTS, ...(ctx.options ?? {}) }
    if (!Array.isArray(opts.models) || opts.models.length === 0) opts.models = DEFAULT_MODELS
    const models = [
      ...new Set(opts.models.map((m) => normalizeId(typeof m === "string" ? m : m?.id)).filter(Boolean)),
    ]
    const providerID = opts.providerID

    const logFile = opts.logFile || DEFAULTS.logFile
    let logReady = false
    function log(event, data = {}) {
      if (opts.log === false) return
      const line = JSON.stringify({ ts: new Date().toISOString(), event, ...data })
      try {
        if (!logReady) {
          mkdirSync(dirname(logFile), { recursive: true })
          logReady = true
        }
        appendFileSync(logFile, line + "\n")
      } catch {}
    }

    let catalog = new Map()
    async function refreshCatalog() {
      try {
        const raw = await ctx.model.list()
        let list = []
        if (Array.isArray(raw)) list = raw
        else if (raw && typeof raw === "object") {
          for (const key of ["data", "models", "items"]) {
            if (Array.isArray(raw[key])) {
              list = raw[key]
              break
            }
          }
        }
        const next = new Map()
        for (const m of list) {
          if (!m) continue
          const id = normalizeId(m.modelID ?? m.id)
          if (normalizeId(m.providerID) !== providerID) continue
          if (!models.includes(id)) continue
          next.set(id, {
            context: m.limit?.context,
            input: m.limit?.input ?? m.limit?.context,
            output: m.limit?.output,
          })
        }
        if (next.size > 0) catalog = next
      } catch (err) {
        log("catalog-error", { error: String(err), stack: String(err?.stack ?? "").slice(0, 800) })
      }
    }

    const cooldownUntil = new Map()
    const sessionStates = new Map()

    function sessionState(sessionID) {
      let state = sessionStates.get(sessionID)
      if (!state) {
        state = { avoidContext: new Set() }
        sessionStates.set(sessionID, state)
      }
      return state
    }

    function limitsFor(id) {
      const live = catalog.get(id)
      const fallback = DEFAULT_LIMITS[id] ?? { context: 200000, input: 200000, output: 32000 }
      const context = Number(live?.context) || fallback.context
      const input = Math.min(Number(live?.input) || fallback.input || context, context)
      return { context, input, output: Number(live?.output) || fallback.output }
    }

    function isAvailable(id, state) {
      if (state?.avoidContext?.has(id)) return false
      return (cooldownUntil.get(id) ?? 0) <= Date.now()
    }

    function nextCandidate(fromId, state, reason) {
      const available = models.filter((id) => isAvailable(id, state))
      if (available.length === 0) return null
      if (reason === "context") {
        const fromLimit = limitsFor(fromId).input
        const larger = available.filter((id) => limitsFor(id).input > fromLimit)
        const pool = larger.length > 0 ? larger : available
        pool.sort((a, b) => limitsFor(b).input - limitsFor(a).input)
        return pool[0]
      }
      const index = models.indexOf(fromId)
      const ordered = index >= 0 ? [...models.slice(index + 1), ...models.slice(0, index)] : models
      return ordered.find((id) => available.includes(id)) ?? null
    }

    async function classifyFailure(response) {
      const status = response.status
      if (status >= 200 && status < 300) return null
      let text = ""
      try {
        text = await response.clone().text()
      } catch {}
      const lower = text.toLowerCase()
      const snippet = text.replace(/\s+/g, " ").slice(0, 300)
      const retryAfter = parseRetryAfterMs(response.headers.get("retry-after"))

      const quotaRe =
        /quota|insufficient[ _-]?(quota|credit|balance)|credit balance|billing|daily limit|monthly limit|usage limit|hết hạn|vượt quá giới hạn/
      const rateRe = /rate[ _-]?limit|too many requests/
      const contextRe =
        /context[_ -]?(length|window)|maximum context|too many tokens|prompt is too long|input is too long|request too large|exceeds? (the )?(context|maximum|token)|token limit|max_tokens.*exceed|context_length_exceeded/
      const modelRe =
        /model.*(not found|unavailable|not exist|invalid|unsupported|not supported|disabled|does not exist)|unknown model|no such model/

      if (status === 402 || (quotaRe.test(lower) && [400, 403, 429].includes(status))) {
        return {
          kind: "quota",
          status,
          cooldownMs: retryAfter ?? opts.quotaCooldownSeconds * 1000,
          body: snippet,
        }
      }
      if (status === 429 || rateRe.test(lower)) {
        return {
          kind: "rate",
          status,
          cooldownMs: retryAfter ?? opts.cooldownSeconds * 1000,
          body: snippet,
        }
      }
      if (status === 413 || (status === 400 && contextRe.test(lower))) {
        return { kind: "context", status, cooldownMs: 0, body: snippet }
      }
      if (status === 404 || (status === 400 && modelRe.test(lower))) {
        return {
          kind: "model",
          status,
          cooldownMs: opts.modelCooldownSeconds * 1000,
          body: snippet,
        }
      }
      if (status === 403) {
        return {
          kind: "quota",
          status,
          cooldownMs: opts.quotaCooldownSeconds * 1000,
          body: snippet,
        }
      }
      if (status >= 500) {
        return {
          kind: "server",
          status,
          cooldownMs: opts.serverCooldownSeconds * 1000,
          body: snippet,
        }
      }
      return null
    }

    function markFailure(modelId, failure, state, sessionID) {
      if (failure.kind === "context") {
        state.avoidContext.add(modelId)
        log("context-limit", {
          sessionID,
          model: modelId,
          status: failure.status,
          body: failure.body,
        })
        return
      }
      if (failure.cooldownMs > 0) {
        const until = Date.now() + failure.cooldownMs
        if (until > (cooldownUntil.get(modelId) ?? 0)) cooldownUntil.set(modelId, until)
      }
      log("model-failed", {
        sessionID,
        model: modelId,
        kind: failure.kind,
        status: failure.status,
        cooldownMs: failure.cooldownMs,
        body: failure.body,
      })
    }

    function inspectRateLimitHeaders(response, modelId) {
      try {
        for (const [name, value] of response.headers) {
          const key = name.toLowerCase()
          if ((key.includes("ratelimit") || key.includes("rate-limit")) && key.includes("remaining")) {
            if (Number(value) <= 0) {
              const cooldown = opts.cooldownSeconds * 1000
              if ((cooldownUntil.get(modelId) ?? 0) <= Date.now()) {
                cooldownUntil.set(modelId, Date.now() + cooldown)
                log("rate-limit-remaining-zero", { model: modelId, header: name, value, cooldownMs: cooldown })
              }
            }
          }
        }
      } catch {}
    }

    async function switchSessionModel(sessionID, modelId) {
      try {
        await ctx.session.switchModel({
          sessionID,
          model: { providerID, id: modelId },
        })
      } catch (err) {
        log("switch-model-error", { sessionID, model: modelId, error: String(err) })
      }
    }

    await refreshCatalog()
    log("loaded", { version: ctx.app?.version, models, catalog: [...catalog.keys()] })

    const simulateOnce = Array.isArray(opts.simulateFailureOnce)
      ? opts.simulateFailureOnce.map((m) => normalizeId(m))
      : []
    const simulateKinds = Array.isArray(opts.simulateKinds) ? opts.simulateKinds : ["primary"]
    const simulated = new Set()

    await ctx.session.hook("experimental.model.resolve", async (event) => {
      if (event.model?.providerID !== providerID) return
      const current = normalizeId(event.model.id)
      if (!models.includes(current)) return
      const state = sessionState(event.sessionID)
      if (isAvailable(current, state)) return
      const reason = state.avoidContext.has(current) ? "context" : "rate"
      const next = nextCandidate(current, state, reason)
      if (!next) return
      event.model = { ...event.model, id: next }
      log("resolve-failover", {
        sessionID: event.sessionID,
        kind: event.kind,
        from: current,
        to: next,
        reason,
      })
      await switchSessionModel(event.sessionID, next)
    })

    await ctx.session.hook("http.response", async (event) => {
      if (!event?.request || !event?.response) return
      const payload = await decodeRequestBodyAsync(event.request)
      const initialModel = normalizeId(payload?.model ?? event.model?.id ?? "")
      if (!models.includes(initialModel)) return

      const state = sessionState(event.sessionID)
      let activeModel = initialModel
      let response = event.response
      let switched = false
      let body = payload
      const tried = []
      const maxAttempts = Math.min(Math.max(1, Number(opts.maxAttempts) || models.length), models.length + 1)

      for (let attempt = 0; attempt < maxAttempts; attempt++) {
        if (
          simulateOnce.length > 0 &&
          simulateKinds.includes(event.kind) &&
          simulateOnce.includes(activeModel) &&
          !simulated.has(activeModel)
        ) {
          simulated.add(activeModel)
          response = new Response(
            JSON.stringify({ error: { message: "Simulated 429 rate limit (free-model-fallback test)", type: "rate_limit_error" } }),
            { status: 429, headers: { "content-type": "application/json", "retry-after": "1" } },
          )
          log("simulate-failure", { sessionID: event.sessionID, model: activeModel })
        }

        const failure = await classifyFailure(response)
        if (!failure) {
          if (switched) {
            event.response = response
            log("switch-success", {
              sessionID: event.sessionID,
              kind: event.kind,
              from: initialModel,
              to: activeModel,
              tried,
              status: response.status,
            })
            await switchSessionModel(event.sessionID, activeModel)
          }
          inspectRateLimitHeaders(response, activeModel)
          return
        }

        tried.push({ model: activeModel, status: failure.status, kind: failure.kind })
        markFailure(activeModel, failure, state, event.sessionID)

        if (attempt === maxAttempts - 1) break
        const next = nextCandidate(activeModel, state, failure.kind)
        if (!next) {
          log("no-fallback-model", { sessionID: event.sessionID, from: activeModel, tried })
          break
        }
        if (!body) {
          log("decode-failed", { sessionID: event.sessionID, from: activeModel, to: next })
          break
        }

        const headers = new Headers(event.request.headers)
        headers.delete("content-encoding")
        headers.delete("content-length")
        if (!headers.has("content-type")) headers.set("content-type", "application/json")

        const nextBody = { ...body, model: next }
        let nextResponse
        try {
          nextResponse = await fetch(event.request.url, {
            method: event.request.method || "POST",
            headers,
            body: JSON.stringify(nextBody),
            redirect: "manual",
          })
        } catch (err) {
          const message = err instanceof Error ? err.message : String(err)
          log("fetch-error", { sessionID: event.sessionID, from: activeModel, to: next, error: message })
          cooldownUntil.set(next, Date.now() + (opts.cooldownSeconds ?? 60) * 1000)
          response = new Response(JSON.stringify({ error: { message: `Fallback fetch failed: ${message}` } }), {
            status: 502,
            headers: { "content-type": "application/json" },
          })
          activeModel = next
          switched = true
          continue
        }

        log("template-failover", {
          sessionID: event.sessionID,
          kind: event.kind,
          from: activeModel,
          to: next,
          reason: failure.kind,
          status: failure.status,
          attempt: attempt + 1,
        })
        activeModel = next
        response = nextResponse
        switched = true
      }

      if (switched) event.response = response
      log("all-models-failed", { sessionID: event.sessionID, kind: event.kind, tried })
    })

    const controller = new AbortController()
    void (async () => {
      try {
        for await (const ev of ctx.event.subscribe({
          types: ["session.compaction.ended"],
          signal: controller.signal,
        })) {
          const sessionID = ev.data?.sessionID ?? ev.sessionID
          if (!sessionID) continue
          const state = sessionStates.get(sessionID)
          if (state && state.avoidContext.size > 0) {
            state.avoidContext.clear()
            log("context-avoid-cleared", { sessionID })
          }
        }
      } catch {}
    })()

    const timer = setInterval(() => void refreshCatalog(), 10 * 60 * 1000)
    if (typeof timer.unref === "function") timer.unref()

    return () => {
      controller.abort()
      clearInterval(timer)
    }
  },
})
```

### Bước 3: Khởi động lại / reload OpenCode

Plugin trong `~/.config/opencode/plugins/` được OpenCode tự động nạp toàn cục. Không cần thêm mục `plugins` vào `opencode.json`.

Nếu OpenCode đang chạy, hãy reload cấu hình hoặc khởi động lại. Có thể kiểm tra nhanh:

```powershell
opencode --standalone run "Reply with exactly: OK"
```

Kết quả mong đợi hiển thị model `hy4-flash-free` và trả lời `OK`.

---

## 4. Kiểm tra và theo dõi

### Xem log

Plugin ghi log JSONL tại:

```text
~/.local/share/opencode/free-model-fallback.log
```

Windows: `C:\Users\<TênNgườiDùng>\.local\share\opencode\free-model-fallback.log`

```powershell
Get-Content "$HOME\.local\share\opencode\free-model-fallback.log" -Tail 30
```

Các sự kiện chính:

| Event | Ý nghĩa |
| --- | --- |
| `loaded` | Plugin đã nạp, kèm danh sách model và catalog live |
| `model-failed` | Model lỗi và bị đưa vào cooldown |
| `template-failover` | Đã gửi lại request sang model kế tiếp |
| `switch-success` | Fallback thành công, session đã chuyển model |
| `resolve-failover` | Session đang trỏ model bị cooldown, tự đổi model khi resolve |
| `context-limit` | Model bị đánh dấu vượt context trong session |
| `all-models-failed` | Không còn model dự phòng khả dụng |

### Giả lập lỗi để kiểm thử (tùy chọn)

Có thể tạm cấu hình trong một project test để giả lập 429 cho 2 model đầu:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "./plugins/free-model-fallback",
      "options": {
        "simulateFailureOnce": ["hy4-flash-free", "nemotron-3.5-super-vl-free"],
        "simulateKinds": ["primary"],
        "logFile": "C:/Users/YourName/AppData/Local/Temp/fallback-test.log",
        "cooldownSeconds": 30
      }
    }
  ]
}
```

Sao chép thư mục plugin vào `./plugins/free-model-fallback` của project test rồi chạy. Log mong đợi:

1. `simulate-failure` cho `hy4-flash-free`
2. `template-failover` `hy4-flash-free` → `nemotron-3.5-super-vl-free`
3. `simulate-failure` cho `nemotron-3.5-super-vl-free`
4. `template-failover` `nemotron-3.5-super-vl-free` → `muse-ember-1.1-free`
5. `switch-success` với `to: "muse-ember-1.1-free"`, `status: 200`

> Lưu ý: khi project test cũng dùng plugin toàn cục, hãy tạm di chuyển thư mục `~/.config/opencode/plugins/free-model-fallback` ra chỗ khác để tránh trùng `id` plugin.

### Xóa log test

```powershell
Remove-Item "$HOME\.local\share\opencode\free-model-fallback.log" -ErrorAction SilentlyContinue
```

---

## 5. Tùy chọn plugin

Có thể truyền `options` khi khai báo plugin trong `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "C:/Users/YourName/.config/opencode/plugins/free-model-fallback",
      "options": {
        "models": ["hy4-flash-free", "nemotron-3.5-super-vl-free"],
        "cooldownSeconds": 60,
        "quotaCooldownSeconds": 900,
        "modelCooldownSeconds": 3600,
        "serverCooldownSeconds": 30,
        "maxAttempts": 12,
        "log": true
      }
    }
  ]
}
```

| Option | Mặc định | Mô tả |
| --- | --- | --- |
| `providerID` | `"opencode"` | Provider áp dụng fallback |
| `models` | Danh sách 9 model ở trên | Thứ tự model ưu tiên |
| `cooldownSeconds` | `60` | Cooldown khi rate limit (nếu không có `Retry-After`) |
| `quotaCooldownSeconds` | `900` | Cooldown khi hết quota |
| `modelCooldownSeconds` | `3600` | Cooldown khi model không khả dụng |
| `serverCooldownSeconds` | `30` | Cooldown khi lỗi server 5xx |
| `maxAttempts` | `12` | Số lần thử tối đa trong một request |
| `log` | `true` | `false` để tắt ghi log |
| `logFile` | `~/.local/share/opencode/free-model-fallback.log` | Đường dẫn file log |
| `simulateFailureOnce` | không có | Danh sách model giả lập 429 một lần (chỉ để test) |
| `simulateKinds` | `["primary"]` | Loại request được giả lập lỗi |

---

## 6. Ghi chú vận hành

- Khi một session đã chuyển sang model dự phòng, session sẽ giữ model đó cho các lượt tiếp theo; muốn quay lại `hy4-flash-free` hãy chọn lại model trong session.
- Cooldown của model là toàn cục giữa các session; trạng thái tránh context là riêng từng session.
- Sau khi compaction hoàn tất (`session.compaction.ended`), danh sách model bị tránh do context của session được xóa.
- Nếu toàn bộ model free đều lỗi/hết quota, request trả về lỗi gốc và ghi `all-models-failed`.
- Plugin dùng `fetch` với chính request/headers của OpenCode để gửi lại sang model free khác cùng provider; không gọi API bên thứ ba và không lưu trữ token.
- File `service.json`, API key, token, thông tin tài khoản và log cá nhân **không** được đưa vào tài liệu này.

## 7. Xử lý sự cố

| Hiện tượng | Cách xử lý |
| --- | --- |
| Không thấy file log | Kiểm tra plugin nằm đúng `~/.config/opencode/plugins/free-model-fallback/index.js`; xem log OpenCode tại `~/.local/share/opencode/log/opencode.log` |
| Vẫn dùng model cũ | Reload/khởi động lại OpenCode; kiểm tra `opencode.json` đúng vị trí |
| Fallback không kích hoạt | Xem log có `model-failed`/`template-failover` không; kiểm tra lỗi trả về có phải HTTP 429/402/403/413/404/5xx không |
| Trùng plugin khi test | Tạm di chuyển plugin toàn cục ra khỏi `~/.config/opencode/plugins/` khi test bằng project config |

## 8. Giấy phép

Bạn có thể thêm giấy phép mong muốn (ví dụ MIT) trước khi đăng lên GitHub.
