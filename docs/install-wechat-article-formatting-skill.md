# 安装微信公众号排版技能

`wechat-article-formatting` 由 [VkRainB/MySkills](https://github.com/VkRainB/MySkills) 维护。只做排版不需要 Python、公众号凭据或 n8n。

## 安装

在目标项目中使用 [skills CLI](https://github.com/vercel-labs/skills)：

```bash
pnpx skills add VkRainB/MySkills --skill wechat-article-formatting
```

按提示选择客户端。需要全局安装时加 `-g`。也可直接复制整个 [wechat-article-formatting](../skills/wechat-article-formatting/) 目录到客户端的技能目录，例如项目内的 `.claude/skills/`。不要只复制 `SKILL.md`，入口会使用相邻的 `references/` 和 `scripts/`。

## 验证

在客户端的技能列表中查找 `wechat-article-formatting`。支持斜杠命令的客户端可以直接调用：

```text
/wechat-article-formatting 把下文排成微信公众号正文 HTML，只做本地排版：
## 安装
运行 `pnpm install`。
```

预期得到带内联样式的章节标题和段落，命令保留为行内代码。此请求不应上传内容、创建工作区或调用 n8n。普通网页排版不属于此技能。

## 可选：管理文章或创建草稿

脚本只使用 Python 3.8+ 标准库。进入包含 [SKILL.md](../skills/wechat-article-formatting/SKILL.md) 的技能目录，先检查模块是否可用：

```bash
python -m scripts.workspace --help
```

1. 按[工作区管理](../skills/wechat-article-formatting/references/features-workspace.md)指定文章项目目录。项目和技能安装目录可以不同。
2. 仅在需要外部操作时配置 [n8n 客户端](../skills/wechat-article-formatting/references/features-n8n-integration.md)与[服务端工作流](../skills/wechat-article-formatting/references/features-n8n-setup.md)。不要把真实凭据写入技能或提交到仓库。
3. 确认素材和正文后，按[图片上传与草稿创建](../skills/wechat-article-formatting/references/features-auto-publish.md)核对返回结果。脚本不会向读者群发文章。
