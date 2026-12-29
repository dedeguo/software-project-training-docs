# AI-02 流式问答

普通接口要等模型把整段话全部生成完才一次返回，回答长一点，页面会空白十几秒。这一节沿用上一节的报修描述草稿场景，改成 SSE 流式输出：模型每返回一段，后端转发一段，前端追加一段，同时支持点击“停止”结束等待。

做完之后，你的后端会有 `POST /api/ai/repair-draft/stream`，前端能逐字显示并手动停止，部署到 Nginx 后面也不会被缓冲成一次性返回。如果上一节的普通调用还没调通，先回去把它跑通再来。

## 为什么用 SSE 和 `fetch`

流式问答主要是服务端单向往浏览器推文本，用 SSE（Server-Sent Events）就够了，基于普通 HTTP，不用上 WebSocket。每次推送由 `event` 行、`data` 行和一个空行组成：

```text
event: delta
data: {"text":"3号宿舍楼302"}

event: delta
data: {"text":"空调启动后有异响"}

event: done
data: {}
```

这里只约定三个事件：`delta` 表示新增一段文本，`done` 表示正常生成结束，`error` 表示中途出错、`message` 里放给用户看的提示。

浏览器自带的 `EventSource` 只能发 `GET` 请求，也不方便带 `Authorization: Bearer ...` 请求头。这个接口既要用 `POST` 提交 JSON 表单，又要过脚手架的 JWT 拦截器，所以前端用 `fetch` 读响应流，再配合 `AbortController` 做停止按钮。

只有结果确实需要等一会儿的长文本（问答、摘要、草稿）才值得做流式。如果接口要返回严格的 JSON 对象、标签或分数，等后端拿全了校验完再一次返回，反而更稳。

## 后端：给 `LlmClient` 加流式方法

OpenAI 兼容接口在请求体里加 `"stream": true` 后，返回的不再是一个大 JSON，而是一行行的 `data: {...}`，文本藏在 `choices[0].delta.content` 里，结束时发一行 `data: [DONE]`。

在上一节的 `LlmClient` 里补上这几个 `import`：

```java
import com.fasterxml.jackson.databind.JsonNode;
import java.util.concurrent.CompletableFuture;
import java.util.function.Consumer;
import java.util.stream.Stream;
```

再新增 `streamChat` 和 `handleLine` 两个方法：

```java
    public CompletableFuture<Void> streamChat(String systemPrompt, String userInput, Consumer<String> onDelta) {
        HttpRequest req = buildRequest(systemPrompt, userInput, true);
        return http.sendAsync(req, HttpResponse.BodyHandlers.ofLines()).thenAccept(resp -> {
            checkStatus(resp.statusCode());
            try (Stream<String> lines = resp.body()) {
                lines.forEach(line -> handleLine(line, onDelta));
            }
        });
    }

    private void handleLine(String line, Consumer<String> onDelta) {
        if (line == null || !line.startsWith("data:")) return;
        String payload = line.substring(5).trim();
        if (payload.isEmpty() || "[DONE]".equals(payload)) return;
        try {
            JsonNode root = mapper.readTree(payload);
            String text = root.path("choices").path(0).path("delta").path("content").asText("");
            if (!text.isEmpty()) onDelta.accept(text);
        } catch (IOException e) {
            log.warn("忽略无法解析的流片段");
        }
    }
```

这里直接复用了 `buildRequest` 和 `checkStatus`，所以 `.version(HttpClient.Version.HTTP_1_1)` 依然生效。不同平台的流式字段名可能略有差别，遇到解析不出内容时先用 `curl` 看一眼原始返回行。

## 后端：用 `SseEmitter` 转发

在 `AiDraftController` 里补上这些 `import`：

```java
import org.springframework.http.MediaType;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;
```

再增加 `streamDraft` 方法。返回类型是 `SseEmitter`，不再用 `ApiResponse` 包裹整条响应；但 `/api/ai/**` 仍然经过 `JwtInterceptor`，登录校验照样生效。

```java
    @PostMapping(value = "/repair-draft/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter streamDraft(@RequestBody RepairDraftRequest req) {
        String input = buildInput(req);
        SseEmitter emitter = new SseEmitter(60_000L);
        AtomicBoolean done = new AtomicBoolean(false);
        AtomicInteger len = new AtomicInteger(0);

        emitter.onTimeout(() -> {
            if (done.compareAndSet(false, true)) emitter.complete();
        });
        emitter.onError(e -> done.set(true));
        emitter.onCompletion(() -> done.set(true));

        CompletableFuture<Void> task = llmClient.streamChat(SYSTEM_PROMPT, input, delta -> {
            if (done.get()) throw new IllegalStateException("SSE 连接已关闭");
            if (len.addAndGet(delta.length()) > 4000) throw new BusinessException(503, "AI 生成内容过长");
            send(emitter, "delta", Map.of("text", delta));
        });
        task.whenComplete((v, err) -> {
            if (!done.compareAndSet(false, true)) return;
            try {
                if (err == null) send(emitter, "done", Map.of());
                else send(emitter, "error", Map.of("message", errMsg(err)));
            } catch (UncheckedIOException | IllegalStateException ignored) {
            } finally {
                emitter.complete();
            }
        });
        return emitter;
    }

    private void send(SseEmitter e, String name, Object data) {
        try { e.send(SseEmitter.event().name(name).data(data, MediaType.APPLICATION_JSON)); }
        catch (IOException ex) { throw new UncheckedIOException(ex); }
    }

    private String errMsg(Throwable err) {
        Throwable c = err;
        while (c.getCause() != null && (c instanceof CompletionException || c instanceof ExecutionException)) c = c.getCause();
        return c instanceof BusinessException be ? be.getMessage() : "AI 服务暂不可用，请手工填写";
    }
```

几处实现细节：`AtomicBoolean` 保证 `emitter.complete()` 只执行一次；客户端断开或超时后，`done` 变为 `true`，下一次回调检查 `done.get()` 或 `emitter.send(...)` 抛出 `IOException`（包装为 `UncheckedIOException`）时，读取循环才会退出并关闭响应流；`errMsg` 把 `sendAsync` 包装的 `CompletionException` 拆开，向前端返回业务提示，不透传第三方错误原文。

也要对齐各层超时时间。上面 `SseEmitter` 是 60 秒，`application.yml` 里的 `ai.timeout-seconds` 默认也是 60 秒，避免前端 SSE 先断开而后端请求还在等待。

## 前端：用 `fetch` 读流并支持停止

课程脚手架 `frontend/vite.config.js` 已经把 `/api` 代理到了 `http://localhost:8080`，`frontend/src/api/request.js` 里也是从 `useUserStore()` 取 `token`。但 Axios 默认等完整响应才回调，所以流式接口单独写一个 `frontend/src/api/ai.js`：

```javascript
export async function streamRepairDraft({ payload, token, signal, onDelta, onDone, onError }) {
  const response = await fetch('/api/ai/repair-draft/stream', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {})
    },
    body: JSON.stringify(payload),
    signal
  })

  if (!response.ok) {
    throw new Error(`请求失败（${response.status}）`)
  }
  const contentType = response.headers.get('content-type') || ''
  if (!contentType.includes('text/event-stream')) {
    const res = await response.json().catch(() => null)
    throw new Error(res?.message || '未返回流式响应')
  }

  const reader = response.body.getReader()
  const decoder = new TextDecoder('utf-8')
  let buffer = ''

  while (true) {
    const { value, done } = await reader.read()
    buffer += decoder.decode(value || new Uint8Array(), { stream: !done })

    const blocks = buffer.replace(/\r\n/g, '\n').split('\n\n')
    buffer = blocks.pop() || ''
    for (const block of blocks) {
      dispatchBlock(block, { onDelta, onDone, onError })
    }

    if (done) {
      if (buffer.trim()) {
        dispatchBlock(buffer, { onDelta, onDone, onError })
      }
      break
    }
  }
}

function dispatchBlock(block, { onDelta, onDone, onError }) {
  let eventName = 'message'
  const dataLines = []
  for (const line of block.split('\n')) {
    if (line.startsWith('event:')) {
      eventName = line.slice(6).trim()
    } else if (line.startsWith('data:')) {
      dataLines.push(line.slice(5).trimStart())
    }
  }
  if (!dataLines.length) return

  const data = JSON.parse(dataLines.join('\n'))
  if (eventName === 'delta') onDelta?.(data.text || '')
  else if (eventName === 'done') onDone?.()
  else if (eventName === 'error') onError?.(data.message || 'AI 生成失败')
}
```

网络分包不一定按完整的事件边界到达，`buffer = blocks.pop() || ''` 就是把还没收全的那半块留到下一轮拼接。

在 Vue 报修页面里，用 `<textarea v-model="draft">` 显示结果；不要用 `v-html` 直接渲染模型返回的文本，防止 HTML 或脚本标签带来 XSS 风险。确实需要渲染 Markdown 时，等 `done` 之后再统一解析并过滤原始 HTML。调用逻辑如下：

```javascript
import { ref, onBeforeUnmount } from 'vue'
import { useUserStore } from '@/stores/userStore'
import { streamRepairDraft } from '@/api/ai'

const userStore = useUserStore()
const draft = ref('')
const generating = ref(false)
const status = ref('idle') // idle | streaming | completed | stopped | failed
const errorMsg = ref('')
let controller = null

async function startGenerate(form) {
  if (generating.value) return
  draft.value = ''
  errorMsg.value = ''
  status.value = 'streaming'
  generating.value = true
  controller = new AbortController()

  try {
    let gotDone = false
    await streamRepairDraft({
      payload: {
        location: form.location,
        device: form.device,
        symptom: form.symptom,
        attemptedAction: form.attemptedAction
      },
      token: userStore.token,
      signal: controller.signal,
      onDelta(text) {
        draft.value += text
      },
      onDone() {
        gotDone = true
        status.value = 'completed'
      },
      onError(msg) {
        status.value = 'failed'
        errorMsg.value = msg
      }
    })
    if (!gotDone && status.value === 'streaming') {
      status.value = 'failed'
      errorMsg.value = '生成中断，当前内容可能不完整'
    }
  } catch (err) {
    if (err.name === 'AbortError') {
      status.value = 'stopped'
    } else {
      status.value = 'failed'
      errorMsg.value = 'AI 服务暂不可用，请手工填写'
    }
  } finally {
    generating.value = false
    controller = null
  }
}

function stopGenerate() {
  controller?.abort()
}

onBeforeUnmount(() => {
  controller?.abort()
})
```

这里专门记了一个 `gotDone` 标记：如果网络半路断了、没收到 `done` 事件，`reader.read()` 也会正常结束循环，没有这个判断就会误以为生成完成了。用户点“停止”或离开页面时调用 `abort()`，已经生成的部分文本保留在文本框里，用户还可以接着改。

## Nginx 配置：关闭 `proxy_buffering`

本地通过 Vite 开发服务器跑时流式正常，部署到 Nginx 后面时，常见问题是页面空白十几秒后一次性显示全部内容。原因是 Nginx 默认缓冲后端响应，攒够一定大小再发给浏览器。

课程脚手架 `deploy/nginx/default.conf` 里已经定义了 `upstream backend`。你在里面额外加一段 `location /api/ai/`，专门给 AI 流式接口关掉缓冲和缓存，并把读取超时调到比 `SseEmitter` 稍长：

```nginx
    # AI 流式接口：关闭缓冲，避免 SSE 攒成一次性返回
    location /api/ai/ {
        proxy_pass         http://backend;
        proxy_http_version 1.1;
        proxy_buffering    off;
        proxy_cache        off;
        proxy_read_timeout 90s;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
```

!!! warning "只关流式路径，保留其他路径的缓冲"
    `proxy_buffering off;` 只加在 `/api/ai/`（或更精确的 `/api/ai/repair-draft/stream`）里，不要放到全局 `server` 块里，以免影响静态资源和普通接口。

如果你发现线上不流式，先看后端日志是不是在持续输出、浏览器 Network 的 EventStream 面板是不是等很久才一次显示；是的话基本就是代理层缓冲了。

## 测试与常见坑

Servlet 脚手架的同学不用急着上 `SseEmitter`，在 `Servlet` 里设 `Content-Type: text/event-stream; charset=UTF-8`，调用 `streamChat` 时每收到一段就往 `resp.getWriter()` 写 `event: delta\ndata: ...\n\n` 并 `flush()` 即可（Servlet 异步模式另说，课程项目直接同步写也能跑通）。

上线或答辩前测这几项：

| 场景 | 操作 | 应该看到 |
| --- | --- | --- |
| 正常流式 | 提交完整表单 | 页面逐段出现文字，最后收到 `done` |
| 重复点击 | 生成中再点按钮 | 按钮禁用，不发第二个请求 |
| 主动停止 | 生成到一半点停止 | 停止追加，保留已有文字，状态标为已停止 |
| 离开页面 | 生成中切换路由 | 前端中止 fetch 请求；后端在下一次回调发现连接已关闭或发送异常时退出读取并结束会话 |
| 半路中断 | 停掉上游或模拟报错 | 页面提示中断且内容可能不完整，不标成完成 |
| 经过 Nginx | 访问 80 端口的地址 | 依然逐段出现，不是一次性返回全文 |

注意前端点“停止”并不会立刻让模型平台停止计费。`CompletableFuture.cancel` 不会中断正在执行的 HTTP 读取，所以后端代码里没有调用它；只有下一次收到片段、回调发现 `done` 为 `true` 或 `emitter.send` 抛异常时，后端才会退出读取循环并关闭响应流。长度上限、超时和禁用连点依然需要保留。

流式问答到这里就够用了。下一节讲怎么把项目自己的文档接给模型，让它先查资料再回答，并把引用来源一起返给页面。

[下一节：AI-03 RAG 知识库](03-rag-knowledge-base.md){ .md-button .md-button--primary }
