# @todrink/dsh-http — 给 DSH agent 一个能发 HTTP 请求的工具

一个工具：**`http_request`**。让机器人（以及任何 DSH 会话）能直接发 HTTP(S) 请求，
不经过 PowerShell / zsh / bash / curl。

## 为什么要有它

DSH 的 shell 工具本来就能发请求（Windows PowerShell 的 `Invoke-WebRequest`、macOS/Linux 的 `curl`），但在真实使用里会碰到两类失败：

- **编码**：把中文当命令行参数传，经过 shell 的编码层后到达服务端的已经是乱码，而且请求一旦发出就撤不回；
- **引号**：在会话正文里手写 `<at>` / JSON / 引号，嵌套层数一多就反复出错。

`http_request` 把方法、请求头、body 当**结构化参数**传，不经过 shell 的编码层，
中文和 JSON 原样到达服务端。

## 参数

| 参数 | 类型 | 说明 |
|---|---|---|
| `url` | string | 必填，`http://` 或 `https://` |
| `method` | string | GET（默认）/ POST / PUT / PATCH / DELETE / HEAD / OPTIONS |
| `headers` | object | 请求头；**值只能是 ASCII/Latin-1**（中文报错，放 body） |
| `json` | object | JSON body，自动补 `Content-Type: application/json`；与 `body` 二选一 |
| `body` | string | 原始 body（表单、纯文本、JSON 数组等） |
| `timeout_ms` | number | 默认 30000，上限 180000 |
| `max_preview_bytes` | number | 正文预览上限，默认 100000 |
| `save_to` | string | 绝对路径，把完整响应体写出（图片 / 文件 / 大 JSON） |
| `follow_redirects` | boolean | 默认 true；false 时 3xx 原样返回 |

返回：`status` / `statusText` / `ok` / `headers` / `contentType` / `bytes` /
`bodyPreview` / `json`（合法 JSON 时）/ `truncated` / `binary` / `savedTo` /
`finalUrl` / `redirected` / `elapsedMs`；网络层失败返回 `error` + `errorCode` + `hint`。
**非 2xx 不是错误**（`ok=false`），照常返回。

## 安全边界

- 只允许 `http` / `https`，其他 scheme 直接拒。
- link-local（`169.254.*`，云元数据地址）默认拒；`blockedHosts` 可加名单。
- 不自动带任何凭据，`Authorization` 等头由调用方显式传；工具不记录请求头内容。
- 正文只回预览：没给 `save_to` 时，攒够预览上限就停止下载，不把大响应当全文拉一遍。
- 仍要守的规矩：**不要把 token / Cookie 的值抄进对话、日志或最终回答**，只报状态码和结论。

## 安装

```bash
# 图形界面：侧栏 插件 → 添加插件 → 填 @todrink/dsh-http
# 或者让 agent 调 plugin_manager → install_bundle → @todrink/dsh-http
dsh plugin --profile <profile> add @todrink/dsh-http
```

作为一个 profile bundle 装上后**热生效**，不用重启：`cordis.patch.yml` 往 profile 的插件名单里插一行
`id: http-tool`，工具注册到宿主后**对所有 agent 可见**（含 IM / 子代理等非交互会话）。

## 关掉 / 卸载

```bash
# 临时关掉（热生效，行还留在 patch 里）
plugin_manager set_plugin target=include:http-tool enabled=false

# 完全卸载
plugin_manager remove_bundle target=@todrink/dsh-http
```

手工兜底：从 profile 的 `package.json` 的 `dependencies` 和 `dsh.profile.bundles` 里删掉
`@todrink/dsh-http`，再删 `node_modules/@todrink/dsh-http` junction（都在 DSH 退出后做）。

## macOS

- 已在 macOS 26.4（Apple Silicon，arm64）+ DSH 0.2.2-rc.5 实机验证。
- 实现只用 Node 内置 `fetch` / `TextDecoder`，没有平台专属路径或命令；工具注册、中文 UTF-8 请求体、响应预览、`save_to` 存盘均可用。
- 请求头仍是 HTTP 规范的 Latin-1 限制，中文头值会明确报错；这不区分平台。
- 如果你从旧版本升级：**别再走「参数名到 schema 的映射」这条路**。DSH 的 `tools.register` 把 `definition.parameters` 原样投影给模型，必须是完整合法的 JSON Schema（顶层 `type: 'object'` + `properties` + `required`）。0.1.6 交的是字段表，顶层缺 `type`；严格的 MaaS 网关（`deepseek-flash`、`taocan/deepseek-v4.1-flash-1017` 等）会因此直接返回 `400 / code 400001`，而 `hy4-flash` 之类宽容线路察觉不到。0.1.7 起改为标准 JSON Schema。

## 自测

```bash
node _selftest.mjs
```

起一个本地 HTTP 服务，跑 51 条用例（文本/JSON/JSON 数组与标量/中文 POST/请求头/404/重定向/超时/
二进制/存盘/截断/参数校验/HEAD/渲染/参数 schema 形状/宿主 assertSupportedJsonSchema），
全过才返回 0。不联网、不写工作区外文件。

`prepublishOnly` 已挂上这条自测：schema 契约一旦被改回去，`npm publish` 会直接失败，发不出去。

## 已知限制

- 请求头只支持 Latin-1（HTTP 规范如此），中文头值会明确报错。
- `json` 输出字段不声明 `type`（无类型的空 schema，等于「任意 JSON」），对象 / 数组 / 标量都能拿到；一旦写成 `type: 'object'`，数组和标量就会被校验掉。参数侧同理：DSH 的 schema 校验器不接受 `type: 'json'`，那是它自己的 DSL，不是 JSON Schema。
- 不支持客户端证书 / 自签名证书放行（要连自签内网服务先用 shell 工具或改插件）。
- 不支持 multipart 上传（`-F` 那种）；要传文件先 `save_to`/脚本，或后续加 `form` 参数。
- 大文件必须给 `save_to`；不给只回预览（默认 100 KB）。
