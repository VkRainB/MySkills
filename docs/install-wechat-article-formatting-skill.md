# 安装微信公众号排版技能

[wechat-article-formatting](../personal-skills/wechat-article-formatting/SKILL.md) 由 [VkRainB/MySkills](https://github.com/VkRainB/MySkills) 维护。技能只做本地排版和检查，无需配置账号或安装额外的运行环境。

## 安装

在目标项目中使用 [skills CLI](https://github.com/vercel-labs/skills)：

```bash
pnpx skills add VkRainB/MySkills --skill wechat-article-formatting
```

按提示选择客户端。需要全局安装时加 `-g`。也可直接复制整个 [wechat-article-formatting](../personal-skills/wechat-article-formatting/) 目录到客户端的技能目录，例如项目内的 `.claude/skills/`。保留 `SKILL.md` 和相邻的 `references/` 目录。

## 验证

在客户端的技能列表中查找 `wechat-article-formatting`。支持斜杠命令的客户端可以直接调用：

```text
/wechat-article-formatting 把下文排成微信公众号正文 HTML，只做本地排版：
## 安装
运行 `pnpm install`。
```

预期得到带内联样式的章节标题和段落，`pnpm install` 保留为行内代码。只要求检查排版时，技能应指出问题并给出修改建议，不重写整篇文章。
