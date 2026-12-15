---
name: wechat-article-formatting
description: >-
  将 Markdown、纯文本或现有 HTML 排成微信公众号图文，检查手机阅读效果、代码块、配图和封面。
  用户要求「公众号排版」「转成公众号 HTML」或检查公众号文章在手机上的显示效果时使用。
  不用于普通网页设计、朋友圈短文、素材上传或文章发布。
metadata:
  author: VkRainB
  version: "2026.12.15"
  source: https://github.com/VkRainB/MySkills/tree/main/personal-skills/wechat-article-formatting
---

# 微信公众号文章排版

只做本地排版。没有原稿时先索取正文或文件。用户只要求检查时，指出具体段落、问题和改法，不重写全文；要求转换时，交付可粘贴的正文 HTML。不要登录账号、上传素材或对外发布。

## 排版与交付

1. 保留原文事实、数字、引用、链接和代码。遵循用户提供的品牌样式；不从示例中带入作者、数据、宣传语或互动引导。
2. 分离公众号标题与正文。正文从段落或 `h2` 开始，子节用 `h3`。无指定样式时，正文用 15–16px、行高 1.8–2、左对齐，段间留白；同层标题保持一致。
3. 输出 UTF-8 HTML 片段，样式直接写在元素上。不要依赖外部样式表、脚本或事件处理器。转义代码中的 `&`、`<`、`>`，保留缩进和换行。图片提供替代文字，限制 `max-width:100%;height:auto`。
4. 对照原稿核对标题顺序、数字、链接、图片和代码。检查窄屏下长行、表格和图注；复杂布局在微信预览中失效时改为单列。未做客户端预览就说明这一点，不声称已适配。
5. 按要求返回正文或写入指定文件，不覆盖原稿。保留原有图片地址，单独列出需要手动插入的本地图片或缺失素材，不编造图片地址。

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
