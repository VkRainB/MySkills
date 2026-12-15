---
name: features-n8n-integration
description: 已有 n8n 服务时，配置文章项目的 Webhook 地址、鉴权、超时和重试次数。
---

# n8n 客户端配置

在技能目录运行，先将 `WECHAT_WORKSPACE_ROOT` 指向目标文章项目。只做本地排版和文章管理时跳过此步骤。

```bash
python -m scripts.config init
```

此命令在项目的 `.wechat/` 下刷新 `config.template.json`，只在 `config.json` 不存在时创建它。只编辑 `config.json`；先确保目标项目忽略 `.wechat/config.json`，不要把凭据粘贴进对话、示例或日志。若需要 IDE 校验，把[配置 Schema](../scripts/templates/config.schema.json) 复制到该目录，初始化不会复制它。

## 核对配置

从[随附模板](../scripts/templates/config.template.json)修改以下字段，不要用片段覆盖整个配置：

| 字段 | 设置 |
|---|---|
| `n8n.base_url` | 用户确认的服务地址。远端用 HTTPS，本地测试服务为 `http://127.0.0.1:5679`。 |
| `n8n.webhooks.upload_image` | 以 `/` 开头的路径，默认 `/webhook/wechat-upload-image`。 |
| `n8n.webhooks.create_draft` | 同样是路径，默认 `/webhook/wechat-create-draft`。脚本直接拼接地址和路径，两项都要填。 |
| `n8n.auth.type` | `header` 需填 `n8n.auth.header.name` 和 `value`；`basic` 需填 `n8n.auth.basic.username` 和 `password`。仅在受控本地测试时用 `none`。 |
| `n8n.timeout` | 图片请求超时秒数，默认 60；建稿请求固定为 120 秒。 |
| `wechat.default_author`、`wechat.default_source_url` | 文章参数和元数据缺省时使用。 |
| `upload.material_type`、`upload.max_concurrent` | 默认 `permanent`、3。并发数应为正整数。 |
| `upload.retry_times` | 包括首次请求在内的总尝试次数，上传和建稿共用。模板为 3；服务没有去重保障时先设为 1，避免重复建稿。 |

## 仅在本地检查

```bash
python -c "from scripts.config import Config; Config(); print('配置已读取')"
```

若缺少配置，先核对根目录；若字段报错，对照模板修正。此检查只读取配置并校验必要地址、路径和鉴权类型，不验证凭据、连通性或服务端能力。确认地址与凭据属于同一个受信任的环境后，才可按用户授权发送内容。

<!--
Source references:
- ../scripts/config.py
- ../scripts/core.py
- ../scripts/templates/config.template.json
-->
