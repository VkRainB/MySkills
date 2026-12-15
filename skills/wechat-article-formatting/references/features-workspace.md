---
name: features-workspace
description: 指定文章项目根目录，创建、定位和检查本地 .wechat 文章工作区。
---

# 工作区管理

仅在用户希望保存素材、管理多篇文章或调用 n8n 时使用。脚本要求 Python 3.8+，无第三方依赖。

## 分清两个目录

- **文章项目目录**：`.wechat/` 的父目录。显式设置 `WECHAT_WORKSPACE_ROOT` 为它的绝对路径，不要把 `.wechat` 本身传进去。
- **技能目录**：包含 `SKILL.md` 和 `scripts/`。所有 `python -m scripts.…` 命令均在这里执行，用同一个终端保留环境变量。

例如从同时存放文章和技能的仓库根目录进入技能。若技能装在别处，将 `cd` 的目标换成实际技能目录：

```bash
export WECHAT_WORKSPACE_ROOT="$PWD"
cd skills/wechat-article-formatting
```

PowerShell：

```powershell
$env:WECHAT_WORKSPACE_ROOT = (Get-Location).Path
Set-Location skills/wechat-article-formatting
```

未指定变量时，程序从当前目录向上查找 `.git`、`pnpm-workspace.yaml`、`AGENTS.md` 或 `package.json`，找不到则用当前目录。全局安装时这可能指向技能仓库而不是文章项目。

## 创建或继续编辑

```bash
python -m scripts.workspace list
python -m scripts.workspace init "文章标题"
python -m scripts.workspace status "文章标题"
```

- 已存在就复用 `list` 显示的完整目录名，跳过 `init`。每次 `init` 都会新建目录，同名时追加 `_1`、`_2` 等后缀。
- `status`、`upload`、`publish` 都接受完整目录名或绝对路径。短名称只在唯一匹配时可用；遇到多项匹配先列出候选，不猜目标。
- 核对 `Workspace created:` 或 `Workspace:` 输出确实位于目标项目的 `.wechat/articles/` 下，再写文件。仅管理文章不需要 `scripts.config init`。

| 文章目录内路径 | 用途 |
|---|---|
| `meta.json` | 核对 `title`、`author`、`digest`；`cover` 是封面素材 ID，不是图片路径。 |
| `source/article.md`、`source/images/` | 原稿和需要上传的图片。初始化后先替换示例文字，不改写原始素材。 |
| `output/article.html` | 由排版者写入 UTF-8 正文片段，脚本不负责转换。 |
| `publish/images.json`、`publish/draft.json` | 最近一次操作的结果。`has_publish` 只表示目录存在，不能证明已建稿。 |

<!--
Source references:
- ../scripts/workspace.py
- ../scripts/config.py
-->
