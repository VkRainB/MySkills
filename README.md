# MySkills

[VkRainB](https://github.com/VkRainB) 的 [Agent Skills](https://agentskills.io/) 集合。这个仓库 Fork 自 [antfu/skills](https://github.com/antfu/skills)，个人技能与上游技能分开维护。

## 安装个人技能

| 操作 | 命令 |
|---|---|
| 安装全部个人技能 | `pnpx skills add https://github.com/VkRainB/MySkills/tree/main/personal-skills --skill '*' -g` |
| 安装单个个人技能 | `pnpx skills add VkRainB/MySkills --skill <skill-name> -g` |

将 `<skill-name>` 替换为下表中的技能名。两条命令均为全局安装；只在当前项目使用时，去掉 `-g`。

## 个人技能

| 技能名 | 用途 | 文档 |
|---|---|---|
| [wechat-article-formatting](personal-skills/wechat-article-formatting/SKILL.md) | 将 Markdown、纯文本或 HTML 排成微信公众号正文，检查手机上的代码块、配图和段落样式。 | [安装与使用](docs/install-wechat-article-formatting-skill.md) |

## 技能来源与安装范围

[个人技能目录](personal-skills/) 只收录我编写的技能。[上游技能目录](skills/) 同步自 [antfu/skills](https://github.com/antfu/skills#readme)，包含 Vue、Nuxt、Vite、Vitest 等开发技能。

![指定 personal-skills/ 并全选时只安装个人技能；指定仓库并按名称查找时，个人和上游技能都可选。](docs/skill-selection.png)

## 致谢与许可

感谢 [Anthony Fu](https://github.com/antfu) 开源 [antfu/skills](https://github.com/antfu/skills)。本仓库采用 [MIT 许可证](LICENSE.md)。
