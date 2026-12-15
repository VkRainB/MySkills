---
name: wechat-article-formatting
description: >-
  将 Markdown、纯文本或现有 HTML 排成微信公众号图文，检查手机阅读效果、代码块、配图和封面。
  用户要求「公众号排版」「转成公众号 HTML」、管理 .wechat 文章工作区或通过 n8n 上传配图、创建公众号草稿时使用。
  不用于普通网页设计、朋友圈短文、群发或正式发布。
metadata:
  author: VkRainB
  version: "2026.12.15"
  source: https://github.com/VkRainB/MySkills/tree/main/skills/wechat-article-formatting
---

# 微信公众号文章排版

先区分用户要的是排版建议、可粘贴的正文，还是公众号草稿。**默认只做本地排版**，不要求 Python、登录或配置 n8n。没有原稿时先索取正文或文件；只要求检查时，指出具体段落、问题和改法，不重写全文。

## 排版与交付

1. 保留原文事实、数字、引用、链接和代码。遵循用户提供的品牌样式；不从示例中带入作者、数据、宣传语或互动引导。
2. 分离公众号标题与正文。正文从段落或 `h2` 开始，子节用 `h3`。无指定样式时，正文用 15–16px、行高 1.8–2、左对齐，段间留白；同层标题保持一致。
3. 输出 UTF-8 HTML 片段，样式直接写在元素上。不要依赖外部样式表、脚本或事件处理器。转义代码中的 `&`、`<`、`>`，保留缩进和换行。图片提供替代文字，限制 `max-width:100%;height:auto`。
4. 对照原稿核对标题顺序、数字、链接、图片和代码。检查窄屏下长行、表格和图注；复杂布局在微信预览中失效时改为单列。未做客户端预览就说明这一点，不声称已适配。
5. 按要求返回正文或写入指定文件，不覆盖原稿。工作区模式写入 `output/article.html`。列出仍需替换的本地图片或缺失素材，不编造图片地址。

例如原稿为 `## 安装` 和 `运行 pnpm install。`，正文可输出：

```html
<h2 style="font-size:18px;line-height:1.5;margin:2em 0 1em;color:#1a1a1a">安装</h2>
<p style="font-size:15px;line-height:2;margin:0 0 1.5em;color:#333">运行 <code style="background:#f4f4f4;padding:2px 4px">pnpm install</code>。</p>
```

## 按任务查阅

| 需要处理的内容 | 参考 |
|---|---|
| 字号、行距、段落、标题层级 | [排版基础](references/core-typography.md)、[文章结构](references/core-structure.md) |
| 封面裁剪、正文配图、图注 | [图片处理](references/core-images.md) |
| 引用、提示、卡片、编号章节、案例 | [样式组件](references/features-components.md)、[章节设计](references/features-section-design.md) |
| 流程、占比、对比数据 | [可视化元素](references/features-visual-elements.md) |
| 技术文章、语法高亮、命令行 | [代码展示](references/features-code-blocks.md) |
| 预览、对比度、统一账号风格 | [移动端适配](references/best-practices-mobile.md)、[可读性](references/best-practices-readability.md)、[品牌一致性](references/best-practices-branding.md) |
| 用户明确要求选编辑器或转换工具 | [排版工具](references/features-tools.md) |

## 可选：工作区与草稿

- **管理本地文章**：按[工作区管理](references/features-workspace.md)设置文章项目根目录，从本技能目录运行 Python 模块。脚本不会把 Markdown 自动转成 HTML。
- **配置 n8n**：已有服务时读[客户端配置](references/features-n8n-integration.md)；搭建服务时另读[工作流配置](references/features-n8n-setup.md)。随附工作流不包含微信接口调用。
- **上传或建稿**：先读[图片上传与草稿创建](references/features-auto-publish.md)。分别确认目标账号、接收端、素材范围和最终正文。只授权上传不代表授权建稿；缺少授权或必需素材时停在本地。核对每张图片的返回值和草稿 ID，失败或结果不明时不要重复提交。创建草稿不等于发布。
