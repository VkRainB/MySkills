# MySkills

Fork of [antfu/skills](https://github.com/antfu/skills). Upstream skills live in [skills/](skills/). [VkRainB](https://github.com/VkRainB)'s own skills live in [personal-skills/](personal-skills/).

## Personal Skills

[wechat-article-formatting](personal-skills/wechat-article-formatting/SKILL.md) — 将 Markdown、纯文本或 HTML 排成微信公众号正文，检查移动端阅读效果。[安装与使用](docs/install-wechat-article-formatting-skill.md)

| 操作 | 命令 |
|---|---|
| 安装全部个人技能 | `pnpx skills add https://github.com/VkRainB/MySkills/tree/main/personal-skills --skill '*' -g` |
| 安装单个个人技能 | `pnpx skills add VkRainB/MySkills --skill <skill-name> -g` |

Add personal skills under `personal-skills/<name>/SKILL.md` with a name unique across both directories. [skills.sh.json](skills.sh.json) makes this directory discoverable by the CLI. No `meta.ts` entry is needed; upstream cleanup only manages `skills/` and `sources/`.

## Installation

For upstream skills, [Anthony Fu's skills pack](https://github.com/antfu/skills-pack) uses [skills-npm](https://github.com/antfu/skills-npm). It does not include the fork-specific skill.

```bash
pnpm i -D skills-npm @antfu/skills
pnpx skills-npm setup
```

See [antfu/skills-pack](https://github.com/antfu/skills-pack) for the full list of skills in the pack.

### Install From This Repo

To install skills from this repo directly, use the [skills](https://github.com/vercel-labs/skills) CLI:

```bash
pnpx skills add VkRainB/MySkills --skill='*'
```

or to install all of them globally:

```bash
pnpx skills add VkRainB/MySkills --skill='*' -g
```

## Upstream Skills

### Hand-maintained Skills

> Opinionated

Manually maintained by Anthony Fu with his preferred tools, setup conventions, and best practices.

| Skill | Description |
|-------|-------------|
| [antfu](skills/antfu) | Anthony Fu's preferences and best practices for app/library projects (eslint, pnpm, vitest, vue, etc.) |
| [antfu-create-pr](skills/antfu-create-pr) | Open reviewable PRs: Conventional Commits title, evidence-based body, before/after screenshots via `gh --attach` (adapted from [moeru-ai/airi](https://github.com/moeru-ai/airi/blob/main/.agents/skills/create-pr/SKILL.md)) |
| [antfu-dispatcher](skills/antfu-dispatcher) | Manual master-session mode: delegate tasks to isolated worktree subagents, track branches and PRs on a persistent board, auto-heal CI/conflicts/bot & maintainer review comments, and escalate uncertainties via the question tool |
| [antfu-issue-triage](skills/antfu-issue-triage) | Triage issues and PRs of the current repo: find fixed, duplicate, and spam items, suggest labels, gauge demand, and confirm an action table before acting |
| [antfu-query](skills/antfu-query) | Interview the user about a plan or decision in rounds via the agent's question tool until reaching shared understanding (adapted from [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md)) |
| [antfu-repo-security](skills/antfu-repo-security) | Audit, harden, and triage GitHub repository and organization security: Actions workflows, secrets and environments, repo and org rulesets, member/collaborator permissions, 2FA/PAT/OAuth policies, npm Trusted Publishing (OIDC) branch binding, supply-chain defaults, and stolen-token workflow exfiltration incidents |
| [antfu-review](skills/antfu-review) | Review single or batched PRs in isolated worktrees: close spam or malicious PRs, approve first-time contributor CI, resolve conflicts, review maintenance surface strictly, push clear fixes, normalize the PR title, and label `bot:reviewed` |
| [antfu-simplify](skills/antfu-simplify) | Simplify the current PR or changes with an ablation study: keep only what is proven needed, with just-right abstraction, minimal, robust, and universal code |
| [antfu-upgrade-deps](skills/antfu-upgrade-deps) | Upgrade dependencies with taze: migrate majors from their changelogs, ask before user-facing breaking changes, dedupe the lockfile, verify checks, and open a PR |

> [!TIP]
> For design, see [antfu/design](https://github.com/antfu/design), which ships the `antfu-design` skill alongside the `@antfu/design` package.

### Skills Generated from Official Documentation

> Unopinionated but with tilted focus (e.g. TypeScript, ESM, Composition API, and other modern stacks)

Generated from official documentation and fine-tuned by Anthony.

| Skill | Description | Source |
|-------|-------------|--------|
| [vue](skills/vue) | Vue.js core - reactivity, components, composition API | [vuejs/docs](https://github.com/vuejs/docs) |
| [nuxt](skills/nuxt) | Nuxt framework - file-based routing, server routes, modules | [nuxt/nuxt](https://github.com/nuxt/nuxt) |
| [pinia](skills/pinia) | Pinia - intuitive, type-safe state management for Vue | [vuejs/pinia](https://github.com/vuejs/pinia) |
| [vite](skills/vite) | Vite build tool - config, plugins, SSR, library mode | [vitejs/vite](https://github.com/vitejs/vite) |
| [vitepress](skills/vitepress) | VitePress - static site generator powered by Vite | [vuejs/vitepress](https://github.com/vuejs/vitepress) |
| [vitest](skills/vitest) | Vitest - unit testing framework powered by Vite | [vitest-dev/vitest](https://github.com/vitest-dev/vitest) |
| [unocss](skills/unocss) | UnoCSS - atomic CSS engine, presets, transformers | [unocss/unocss](https://github.com/unocss/unocss) |
| [pnpm](skills/pnpm) | pnpm - fast, disk space efficient package manager | [pnpm/pnpm.io](https://github.com/pnpm/pnpm.io) |

## FAQ

### What Makes This Collection Different?

This collection is opinionated, but the key difference is that it clones the source documentation locally (into the git-ignored `sources/`) and generates skills directly from it. This provides more reliable context and allows the skills to stay up-to-date with upstream changes over time.

The project is also designed to be flexible - you can use it as a template to generate your own skills collection.

### Skills vs llms.txt vs AGENTS.md

To me, the value of skills lies in being **shareable** and **on-demand**.

Being shareable makes prompts easier to manage and reuse across projects. Being on-demand means skills can be pulled in as needed, scaling far beyond what any agent's context window could fit at once.

You might hear people say "AGENTS.md outperforms skills". I think that's true — AGENTS.md loads everything upfront, so agents always respect it, whereas skills can have false negatives where agents don't pull them in when you'd expect. That said, I see this more as a gap in tooling and integration that will improve over time. Skills are really just a standardized format for agents to consume—plain markdown files at the end of the day. Think of them as a knowledge base for agents. If you want certain skills to always apply, you can reference them directly in your AGENTS.md.

## Generate Your Own Skills

Fork this project to create your own customized skill collection.

1. Fork or clone this repository
2. Install dependencies: `pnpm install`
3. Update `meta.ts` with your own projects and skill sources
4. Run `pnpm start cleanup` to remove existing sources and skills
5. Run `pnpm start init` to clone the sources
6. Run `pnpm start sync` to pull the latest source docs
7. Ask your agent to `Generate skills for \<project\>` (recommended one at a time to manage token usage)

See [AGENTS.md](AGENTS.md) for detailed generation guidelines.

## Sponsors

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/antfu/static/sponsors.svg">
    <img src='https://cdn.jsdelivr.net/gh/antfu/static/sponsors.svg' alt='Sponsors' />
  </a>
</p>

## License

Skills and the scripts in this repository are [MIT](LICENSE.md) licensed.
