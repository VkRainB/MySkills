---
name: features-auto-publish
description: 经授权后上传工作区图片或创建公众号草稿，检查业务响应与重复提交风险；不群发。
---

# 图片上传与草稿创建

两个操作独立授权。先确认目标公众号、n8n 接收地址、文章目录和要发送的内容。以下命令在技能目录执行，沿用目标项目的 `WECHAT_WORKSPACE_ROOT`，将 `文章目录名` 换成 `python -m scripts.workspace list` 给出的完整目录名。

**执行前先查历史记录。** 同一工作区的操作会覆盖对应的结果文件。需要追溯时先备份；已有可用结果时复用，不要为检查状态再次发送请求。无服务端去重保障时先把 `upload.retry_times` 设为 1，它也控制建稿请求。

## 上传图片

1. 核对 `source/images/` 顶层的所有文件，脚本会尝试处理每一个文件，不递归。只放用户授权的 JPG、JPEG、PNG、GIF、BMP 或 WebP，单个文件不超过 10 MiB。这是脚本限制，服务端可能更严格。
2. 确认图片清单和素材类型后执行：

   ```bash
   python -m scripts.upload --workspace "文章目录名"
   ```

   可用 `--material-type` 和 `--max-concurrent` 覆盖配置。没有图片时脚本不写新记录，不能把之前的文件当作本次结果。
3. 检查 `publish/images.json` 里的 `count` 和 `results`。按 `file` 对应源图，不按并发返回顺序。逐项核对 `success`、`response.success` 以及实际所需的 `response.url` 或 `response.media_id`。有失败、缺项或不明确的响应时，先停下核查。
4. 上传脚本不会修改正文或填写封面。把正文中对应的本地 `src` 改成已确认可用的远端图片 URL；封面使用素材 ID，而不是 URL。仅要求上传时，到此交付映射，不建稿。

## 创建草稿

先核对非空的 `output/article.html` 和 `meta.json`。检查标题、署名、摘要、原文链接、封面素材 ID、正文和所有图片，不能残留本地路径或示例内容。已具备有效素材时无需为建稿重新上传。用户确认最终版本和账号后执行：

```bash
python -m scripts.publish --workspace "文章目录名"
```

`--title`、`--author`、`--digest`、`--thumb-media-id` 和 `--source-url` 分别覆盖 `meta.json` 中的 `title`、`author`、`digest`、`cover` 和 `source_url`。

检查 `publish/draft.json` 中的 `title`、`response.success` 和 `response.draft_id`。仅当明确成功且有草稿标识时报告已建稿，返回标识和记录路径。**结果文件、时间戳、退出码或 HTTP 200 单独都不能证明成功。** 失败时报告脱敏错误；若超时、响应缺字段或结果不明，先核对 n8n 执行记录和公众号草稿箱，再决定是否重试。此命令不群发。

<!--
Source references:
- ../scripts/upload.py
- ../scripts/publish.py
- ../scripts/core.py
-->
