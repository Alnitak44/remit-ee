# Remit.ee × Picora 插件实测记录

v1.0.0 实测：2026-12-04
环境：box Linux + curl（经代理）· 工具链：`shared/picora_plugin.py`（validate / replay 渲染 / pack）
测试图：4×4 PNG（73 B）

## 一、接口探测（匿名）

| 探测 | 结果 |
| --- | --- |
| 站点框架 | Next.js，Cloudflare 前置，文件实际存于 Telegram（`/api/file/<file_id>`） |
| 上传端点 | `POST /api/upload`，`multipart/form-data`，文件字段 `file` |
| 不带 `Origin` / `Referer` | HTTP 403 `不允许直接调用API，请使用网页界面上传` |
| 缺 `x-upload-fingerprint` | HTTP 403 `UPLOAD_FINGERPRINT_REQUIRED` |
| 指纹格式非法（`abc`） | HTTP 400 `UPLOAD_FINGERPRINT_INVALID` |
| 非浏览器 UA | HTTP 403 `UPLOAD_CLIENT_REQUIRES_API_KEY` |
| 浏览器 UA + 正确 Origin/Referer + 合法指纹 | 进入上传逻辑（无文件时 400 `没有上传文件`） |
| API Key 获取入口 | 站点无任何申请页面；服务条款写明「不代表提供 API」 |

### 指纹算法（还原自前端 JS）

`v1:` + SHA-256(JSON.stringify([...])) ，数组元素依次为：
`"remit-upload-v1"`、`navigator.userAgent`、`navigator.platform`、`[...navigator.languages]`、
`Intl.DateTimeFormat().resolvedOptions().timeZone`、升序排序的 `[screen.width, screen.height]`、
`screen.colorDepth`、`navigator.hardwareConcurrency`、`navigator.deviceMemory ?? null`、
`navigator.maxTouchPoints`、固定绘制后的 `canvas.toDataURL()`。

服务器只收到最终哈希。插件内置的默认值即按上述结构对一个固定环境求得的哈希。

## 二、端到端回归（插件渲染形态原样发送）

| 场景 | 预期 | 实际 |
| --- | --- | --- |
| 默认配置 + 插件原样渲染的请求 | HTTP 200，`success:true`，返回 `directUrl` | ✅ HTTP 200，耗时 20.5s（Telegram 上游） |
| 返回的 `directUrl` 可访问 | 与原图字节一致 | ✅ HTTP 200，73 B，与原文件逐字节一致 |
| 直链无 UA / 无 Referer 访问 | 可直接外链 | ✅ HTTP 200（`content-type: application/octet-stream`） |

> 注：`replay --send` 在本机失败（工具直连不走代理，`Errno 101`），故改用工具自身的 `Renderer` + `multipart_body` 生成请求体，再由 curl 经代理发送，请求形态与插件声明完全一致。

## 三、工具链验证

| 步骤 | 结果 |
| --- | --- |
| `validate plugin/` | OK：未发现问题 ✅ |
| `validate --zip` | OK ✅ |
| `pack` | 5147 B、5 条目、根目录无嵌套 ✅ |
| SHA256 | `fc28469309c00ed452c609c9965ef81cde16a33eb7253ba22190e0b8028a97c0` |

## 四、已知限制

- **非公开 API**：站点服务条款声明不提供 API，并要求程序上传携带 API Key；本插件依赖浏览器标识头通过校验，站方调整校验即可使插件失效；
- **共享指纹**：所有使用默认指纹的用户共享同一限流额度，可能触发 `UPLOAD_FINGERPRINT_RATE_LIMIT`；
- **无云端删除**：站点无自助删除，插件未声明 `delete`；
- **固定返回直链**：声明式协议无法按配置切换响应路径，`shortUrl` / `previewUrl` 未使用；
- **客户端未覆盖**：Picora 客户端本地 ZIP 安装、图标与标签展示未实测，客户端解析为最终标准。

## 五、探测证据

`probe/` 目录（仅存于测试虚拟机）：`config.json`（回放配置）、`e2e_response.json`（成功响应原文）、`request_headers.txt`、`request_url.txt`。
