---
name: features-n8n-setup
description: 搭建或检查公众号图片上传和草稿创建的 n8n 服务端工作流，约定请求与响应字段。
---

# n8n 服务端工作流

已有可用服务时只需核对下列协议。新建、修改或启用工作流前，确认实例、目标公众号、环境和操作权限。微信凭据留在服务端的凭据管理中。

## 搭建

1. 查看[图片入口](../scripts/n8n-workflows/image-upload.json)与[草稿入口](../scripts/n8n-workflows/create-draft.json)。两份 JSON 只有 Webhook 和响应节点，默认未启用；**没有接入微信服务**。不要直接在生产环境启用。
2. 分别配置 POST Webhook。远端使用 HTTPS，在 Webhook 节点配置 Header Auth 或 Basic Auth，客户端凭据与之对应。不要把密钥写进表达式或导出的工作流。
3. 将模板的 `onReceived` 改为 **Using 'Respond to Webhook' Node**。在 Webhook 和响应节点之间加入参数校验、实际的素材上传或草稿创建服务，确认业务结果后再响应。不要原样回传请求头、正文或图片。
4. 在隔离环境用合成内容分别验证成功和失败分支。测试 URL 仅在监听测试事件时使用；经授权启用后，把生产 URL 的地址和路径分别写入客户端配置。测试和生产不得共用真实素材。

## POST JSON 协议

| 默认路径 | 请求字段 | 成功响应要求 |
|---|---|---|
| `/webhook/wechat-upload-image` | `image`（原始 Base64）、`filename`、`type` | `success: true`；按用途返回正文可用的 `url` 或封面 `media_id`。 |
| `/webhook/wechat-create-draft` | `title`、`content`（正文 HTML）、`author`、`digest`、`thumb_media_id`、`content_source_url` | `success: true` 和非空 `draft_id`；将实际草稿标识映射到该字段。 |

失败返回 JSON 对象，例如 `{"success":false,"error":"封面素材不可用"}`。不要返回空响应、数组、原始微信错误对象或只表示已接收的回执。没有服务端去重时，将客户端 `upload.retry_times` 设为 1。

## 本地联调

在技能目录运行 `python test/mock_n8n_server.py`，另一个终端使用**独立的测试项目目录**，将客户端指向 `http://127.0.0.1:5679`，使用默认路径和 `none` 鉴权。只发送合成数据。测试服务返回 `TEST_MEDIA_ID` 和 `TEST_DRAFT_ID`，只能证明客户端与本地接口连通。结束后用 Ctrl+C 停止服务，不把测试 ID 用于真实草稿。

<!--
Source references:
- https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/
- ../scripts/core.py
- ../test/mock_n8n_server.py
-->
