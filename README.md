> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Agent Useful Skills

[![verify](https://github.com/Azzygoatcoder/agent-useful-skills/actions/workflows/verify.yml/badge.svg?branch=master)](https://github.com/Azzygoatcoder/agent-useful-skills/actions/workflows/verify.yml)

**A modular collection of AI research and engineering skills (works with Claude Code / DeepSeek Harness).** It turns recurring work — "read papers → draw figures → write docs → security audit" — into reusable skills + scripts, and every module ships with its own verification loop.

> In one line: **the LLM writes the intermediate artifact → scripts lock in the format → a cross-model verification loop catches what slips through**.

> Full index (module → skill → script → how it's verified): see [skeleton.md](skeleton.md).

<p align="center">
  <img src="assets/verification-loop.png" width="600" alt="Verification Loop"/>
</p>

## Design principles (and why it's built this way)

| Principle | Meaning |
|------|------|
| **Verification loop** | Anything the AI produces — figures, content — gets a safety net from an **independent model**: vision rendering re-checks, review does adversarial critique. Never trust a single output blindly. Note that this is about *independence*, not about adding capability: the host model's native vision can already see images, but **a model reviewing its own work inherits the same blind spots**, so the re-check still has to run through a different model |
| **Scenario triage + self-evolving log** | Every skill first decides "who is this for, and at what depth"; each real-world use writes its lessons back into the skill, so it gets stronger the more you use it |
| **No tool pile-up** | For any new tool, ask first: "does this actually add a new capability?" Only then adopt it — no duplicate wheels. **Once the host absorbs a capability, the tool must be repositioned or retired** — for example, after native vision arrived, `vision.py` went from "standing in for eyes" to "independent re-check" |
| **Config goes through env** | Scripts read environment variables first, falling back to Claude Code's local settings. **The repo hardcodes no vendor endpoints or keys** |

> **Design inspiration**: the research-skeleton design philosophy (cross-model review loops, adversarial verification) was inspired by [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) (arXiv:2605.03042); its code is not used directly. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Repository structure (monorepo)

```
agent-useful-skills/
├── index.mjs / package.json / cordis.patch.yml  # DSH 插件外壳（dsh.bundle，把全部技能注册进 ctx.skills）
├── plugins/     # 可独立安装的 Claude 插件（有 .claude-plugin）
│   ├── code-security-skills/
│   └── superpowers/
├── skills/      # 独立 skill（单 SKILL.md，非插件）
│   └── storage-analyzer/
├── archive/     # 归档 skill（保留在仓库，默认不注册）
├── bin/         # 共享辅助脚本
└── latex-templates/
```

## What's included

### Plugins (`plugins/`)

| Plugin | Version | Description |
|------|------|------|
| [Code Security Skills](plugins/code-security-skills/) | v1.5.1 | Systematic security auditing: scenario routing → parallel exploration → deep verification (cross-model adversarial) → report → incremental re-audit + status tracking tooling |
| [Dev Workflow](plugins/dev-workflow/) | v2.0.2 | Git collaboration and release: issue / PR / review / release (a single skill covers the whole chain) |
| [Superpowers (local fork)](plugins/superpowers/) | 6.2.0-local | superpowers fork + custom skills for the research skeleton |

### Custom skills (`plugins/superpowers/skills/`)

| Skill | Purpose |
|-------|------|
| figure-drawing | Paper figures: routes between concept diagrams / precise data plots / technical architecture diagrams, with native image self-check + independent model re-check |
| paper-reading | Paper reading: search and file / collision check / quick read / close read (six-section template + confidence levels) |
| office-tools | Office writing: md→docx/pptx (formulas converted to native equations), Excel handling, image extraction |
| paper-writing | End-to-end paper writing: pick a venue template → modular writing → compile and check page count |

### Standalone skill (`skills/`)

| Skill | Purpose |
|-------|------|
| [storage-analyzer](skills/storage-analyzer/) | Read-only disk storage analysis: three-color triage for cleanup decisions + interactive HTML report (third-party adaptation, MIT) |

### Helper scripts (`bin/`)

| Script | Purpose | Dependency |
|------|------|------|
| vision.py | **Cross-model image recognition (an independent second opinion)** — the host model already has native vision; this script serves verification scenarios | `LLM_API_URL` + key (env) |
| review.py | Cross-model adversarial review (kill-argument structured JSON, Qwen3.5-397B) | `LLM_API_URL` + key (env) |
| gen-image-mcp.cjs | General-purpose image-generation MCP server (OpenAI-compatible; `.cjs` because the repo is ESM) | `GEN_IMAGE_URL` / `GEN_IMAGE_PROVIDERS` (env) |
| office_tools.py | Office handling (Excel / pandoc md→docx/pptx / image extraction) | openpyxl + pandoc (extras `[office]`) |
| latex_build.py | LaTeX template library management (new/build/pages) | latexmk + xelatex |
| data_plot.py | Journal-grade data plots (styling / data-coupled saving) | matplotlib/pandas/numpy (extras `[plot]`) |
| security_audit_tools.py | Security audit report status management (auto-detects the report path) | standard library |
| fig2drawio.py | Paper figure → draw.io recreation | `LLM_API_URL` + key (env) |
| consistency_check.py | Vector graphics consistency check | `LLM_API_URL` + key (env) |
| check_skills.py | Validates whether SKILL.md conforms to DSH rules + manifest/cross-reference/plugin-version/figure consistency (`--strict`, `--no-refs`) | standard library |
| export_diagram.py | Figure export: HTML figure source → standalone `.svg` (adds xmlns/prolog/webfont); `--png` produces PNG, `--check` looks for drift | standard library (PNG needs rsvg-convert) |
| redeploy-skills.ps1 | DSH 技能链接部署/自愈/校验（Windows junction / POSIX symlink，`-Check` 只读模式） | pwsh 7 |

## 快速开始

```bash
# 识图：宿主模型（DeepSeek V4.1+）自带原生视觉，直接读图即可，无需脚本
#   仅在需要「与作者模型不同的独立判断」时才调 vision.py（验证场景）
python bin/vision.py <image_path> "这张图的渲染有没有错？"

# markdown → Word（公式转 OMML 原生方程）
python bin/office_tools.py md2docx 笔记.md 报告.docx --toc

# 期刊级数据图（自动双出 pdf+png+csv）
python bin/data_plot.py demo

# 安全审计
#   触发 code-security-audit skill，或直接用 /audit
```

## 安装

### 插件

```bash
claude plugins install https://github.com/<your-org>/agent-useful-skills --path code-security-skills
```

### Skills

`superpowers/skills/` 下的 skill 复制或符号链接到 `~/.claude/skills/`：

```bash
# macOS / Linux
ln -s "$(pwd)/superpowers/skills/paper-reading" ~/.claude/skills/paper-reading
# Windows（junction）
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\paper-reading" -Target "$pwd\superpowers\skills\paper-reading"
```

### Helper 脚本

`bin/` 下的脚本可直接 `python bin/<script>.py` 调用，也支持 `pip install -e .` 一键安装为 console 命令（推荐，不依赖 junction）。

核心命令（`review` / `vision` / `check-skills` / `latex-build` / `security-audit-tools` 等）**零第三方依赖**；带可选依赖的能力按用途分组，避免为用一个命令装齐全部重依赖：

```bash
pip install -e .                 # 核心命令
pip install -e ".[office]"       # + openpyxl / python-docx / python-pptx / PyMuPDF（Excel、Word、PPT、PDF 提图）
pip install -e ".[plot]"         # + matplotlib / pandas / numpy（期刊级数据图）
pip install -e ".[all]"          # 全部

review file.md           # 跨模型对抗评审（结构化 JSON）
vision img.png "渲染有没有错"   # 跨模型识图复核（看懂图用原生读图即可）
office-tools md2docx a.md b.docx      # md→docx 走 pandoc（无需 extras）
office-tools extract pdf 论文.pdf --outdir 图/ --min-size 250 --min-kb 5   # 需 [office]
data-plot demo                        # 需 [plot]
latex-build list
security-audit-tools list             # 审计报告状态（自动探测报告路径）
```

### DeepSeek Harness（DSH）接入

本仓库 skills 兼容 DSH（Agent Skills 标准运行时，本机已验证全部技能可注册）。DSH 只识别**单层**技能目录 `<技能根>/<技能名>/SKILL.md`，插件内技能需**逐个**建 junction（不要把整个 `skills/` 目录链过去）：

```powershell
# 用户级技能根：~/.dsh/skills（所有会话）；项目级：<工作区>/.dsh/skills
New-Item -ItemType Junction -Path "$env:USERPROFILE\.dsh\skills\paper-reading" -Target "$pwd\plugins\superpowers\skills\paper-reading"
```

- 校验：`python bin/check_skills.py`（或 `pip install -e .` 后 `check-skills`），确保 SKILL.md 符合 DSH 解析规则
- 自动化部署/自愈（推荐替代手写 junction）：`pwsh bin/redeploy-skills.ps1`（创建缺失链接、清理失效链接）；`-Check` 为只读校验（链接完整性 + frontmatter）。支持 `DSH_HOME` / `DSH_SKILLS` 环境变量覆盖目标目录
- ⚠️ 链接部署下，在 DSH 技能管理界面（如 skill-explorer）中**只用启用/禁用，不要用删除**——删除可能级联到链接目标（即仓库真实文件）
- 注意：`subagent-driven-development/scripts/` 下 3 个无扩展名脚本是 bash，Windows 需在 Git Bash / WSL 下运行

#### DSH 插件安装（dsh-market 一键）

仓库根带有 `dsh.bundle` 声明（`package.json` + `cordis.patch.yml` + `index.mjs`），可作 DSH 插件安装，在 dsh-market / awesome-dsh-plugin 中可见：

```powershell
dsh plugin --profile web add github:Azzygoatcoder/agent-useful-skills
```

- 插件按 `skills.manifest.json` 注册**默认技能清单**（当前 13 个模型可调用技能，另保留手动技能）；仓库中其余单层技能保留为归档/可选，不默认注册（与 redeploy-skills.ps1 同一份清单契约）
- **去重契约**：已通过 junction 部署在 `~/.dsh/skills`（或项目 `.dsh/skills`）且能通过官方解析器读取的技能名会被插件自动跳过，本地有效副本优先；损坏文件或 frontmatter 中的异名条目保留插件 fallback；全新机器才会获得插件自带的默认技能
- **默认清单（13）**：`test-driven-development`、`systematic-debugging`、`verification-before-completion`、`subagent-driven-development`、`figure-drawing`、`paper-reading`、`paper-writing`、`office-tools`、`md-format-fixer`、`storage-analyzer`、`code-security-audit`、`security-fix-skill`、`dev-workflow`
- **刻意不占 catalog**：`using-superpowers`（元纪律，`disable-model-invocation: true`）——仍可手动调用，但不参与模型自动触发（它的 description 是"任何对话开始时"）。`verify-plugin.mjs` 会断言该字段存在，防止静默失效
- **归档默认不注册（15）**：`brainstorming`、`writing-plans`、`dispatching-parallel-agents`、`finishing-a-development-branch`、`using-git-worktrees`、`requesting-code-review`、`receiving-code-review`、`writing-skills`、`self-evolve`（原 meta/流程类）；以及合并掉的 `audit`、`reaudit`（→ `code-security-audit`）、`issue-skill`、`pr-skill`、`release-skill`、`review-skill`（→ `dev-workflow`）。目录都在源码仓库的 `archive/`，不包含在插件发布包中；每个附 `README.md` 说明合并原因与原件，如需恢复，应先将技能移回活动技能根，再加入 `skills.manifest.json`
- **宿主适配**：支持原有 DSH `^0.1.1-rc.1` 与 `^0.2.2-rc.1` 两条版本线。运行时通过 optional peer 复用宿主的 `@deepseek-ai/dsh-skill-filesystem`，不再安装一份旧宿主依赖；源码开发用固定的 `0.2.2-rc.1` devDependency。无 DSH 宿主的独立消费者需自行安装该 peer
- **生命周期**：同一 context 重复挂载保持幂等；不同 context 分别注册，卸载后可重新挂载。真实注册错误向宿主抛出；临时发现失败返回 `complete: false`，取消请求继续向上传播
- 白盒自检：`npm install --no-audit --no-fund && npm test`（覆盖生命周期回归、去重、候选形状及全部 14 项技能正文）；已安装插件可单独运行 `node bin/verify-plugin.mjs`
- 发布包自检：`npm run test:pack`（也支持 `pnpm run test:pack`），打包后在临时消费者中安装、验证 13 项模型技能 + 1 项手动技能，并确认测试与归档目录未混入发布包；临时目录自动清理。依赖安装可能访问 registry，行为检查不调用模型/MCP

## CI（`.github/workflows/verify.yml`）

上面这些门禁在 CI 上自动跑，**四个组合**：`ubuntu` / `windows` × Python `3.9` / `3.11`。
（3.9 是 `pyproject.toml` 声明的 `requires-python` 下限——声明了下限就该被真实检验。）
插件另有 `ubuntu` / `windows` × provider `0.1.1-rc.2` / `0.2.2-rc.1` 四组合，在 Node 22 上执行回归与真实发布包消费测试。

每一步都能在本地原样复现；检查不调 LLM/MCP、不需要密钥，npm 依赖安装及发布包消费测试可能访问 registry：

```bash
python -m compileall -q bin tests              # 语法（按 matrix 的 Python 版本）
python bin/check_skills.py --strict            # DSH 契约 / 清单 / 交叉引用 / 插件版本 / 配图漂移
python tests/test_bin_contracts.py             # review 截断契约 + 审计 --reason 往返
npm install --no-audit --no-fund
npm test                                       # 生命周期 / 去重 / 全部技能正文
npm run test:pack                               # 真实发布包安装与消费验证
python bin/export_diagram.py --check <图源.html> ...   # 配图派生是否同步
pwsh bin/redeploy-skills.ps1 -Check            # 部署完整性（CI 先造 DSH_HOME，见 tests/make_dsh_home.py）
```

本地一次跑完：`python tests/test_bin_contracts.py && python bin/check_skills.py --strict`。

> `tests/` 下是**离线可跑的契约测试**——凡是能用 stub 替掉网络调用的行为契约都放这里，
> 这样可以进 CI；需要真调模型的部分不进来。

> **校验范围是全仓库**，`plugins/superpowers/` 不例外。它虽然 fork 自上游（且**不跟随上游更新**），
> 但已经过本地改造、是要维护并改进的代码（见 [plugins/superpowers/CLAUDE.md](plugins/superpowers/CLAUDE.md)：
> 「永不更新上游，原版 MIT 可自由修改」）。**"不跟随上游"是为了可以自由改，不是不去动它**——
> 该目录里我们自己的 skill（figure-drawing / paper-reading / paper-writing / office-tools）
> 与沿用下来的那些，接受同样的检查与同样的改进。

## 发布（`.github/workflows/release.yml`）

**推 tag 即可，由 CI 建 Release 并挂产物 —— 不要手跑 `gh release create`。**

```bash
git tag -a vX.Y.Z -m "vX.Y.Z — 一句话主题"
git push origin vX.Y.Z          # 到这里为止，剩下的交给 CI
```

`release.yml` 做三件事：① 复用 `verify.yml` 那一整套门禁（**不在红的提交上发版**）；
② `python -m build` 产出 **sdist + wheel** 并挂到 Release；③ 若 `release-notes/<tag>.md` 存在就用它当 notes，
否则 `--generate-notes`（约定见 [release-notes/](release-notes/)）。

> **为什么必须由 CI 建**：手动 `gh release create` 会和 tag 触发的 workflow **抢跑**，
> 而且**失败是静默的** —— workflow 的创建步骤看到 Release 已存在就跳过，连带把产物上传也跳过，
> 留下一个「有 notes、看着正常、却没有任何产物」的 Release。
> 本 workflow 因此把**创建写成幂等、上传写成无条件**。完整教训见
> [dev-workflow 的 release.md](plugins/dev-workflow/skills/dev-workflow/references/release.md) 的「发布机制」一节。

**发完必做**：核对产物 —— 与上一版对比 `gh release view <tag> --json assets`。
缺产物不会报错，只能靠对比发现。

## 外部 skill 依赖（`skills.external.json`）

有些能力引用了**不随本仓库分发**的第三方 skill（`diagram-design` / `fireworks-tech-graph` /
`wiretext`），它们常只装在 `~/.claude/skills`。而 **DSH 只发现** `~/.dsh/skills`、
`~/.agents/skills` 与 `<项目>/.dsh/skills` —— 于是会出现「技能里写着 use diagram-design，
DSH 里的模型却看不到它」。这在以前是**靠模型记得**，属于验证环唯一没覆盖的地方。

现在依赖是声明式 + 可校验的：

```bash
python bin/check_external.py      # 报告：找到没有 / frontmatter 是否适配 DSH / 链接是否悬空
pwsh  bin/redeploy-skills.ps1     # 修复：把找到的软链进 DSH 技能根
pwsh  bin/redeploy-skills.ps1 -Check   # 只读校验（会打印外部依赖小节）
```

- **软失败**：来源找不到就跳过并提示，**不算失败、退出码仍为 0**。换机器上没有这些 skill
  也不会让部署炸掉；引用它们的技能各自写明回退路线
- **悬空自愈**：链接目标消失后再部署会重建（与 `node_modules` 那个 pnpm-hash 悬空坑同类问题）
- **契约校验**：外部 skill 的 frontmatter 也按 DSH 规则查（`name` / `description` /
  legacy 键），并提示 catalog 截断风险 —— 实测 `diagram-design` 646 字符，**超过 DSH 的 500 上限**，挂进 catalog 会被截断
- `wiretext` 标为**可选**（本机未安装；它只是 `diagram-design` 内部推荐的轻量替代，
  不是本仓库技能的硬依赖）
- **`md-format-fixer` 已收进本仓库**（`skills/md-format-fixer/`，2026-09-21）：它原先按
  外部依赖声明，但实为**本仓库作者自研**——`external` 指「发现路径在仓库外」，与版权归属无关。
  收编时顺带把 `description` 从 532 字符压到 500 以内（它当时也是 catalog 截断的反例之一），
  并补上正文引用却一直缺失的 `references/fix-log.md`

## 密钥配置

脚本优先读环境变量，兜底 `~/.claude/settings.json`（Claude Code 本地设置）：

```bash
export LLM_API_URL="https://api.siliconflow.cn/v1/chat/completions"
export SILICONFLOW_API_KEY="sk-..."

# 识图后端一键切换（可选，默认 siliconflow）
export VISION_PROVIDER="sensenova"   # 自动带出 URL + 模型 + SENSENOVA_API_KEY
```

## 许可证

**[MIT](LICENSE)**（Copyright (c) 2026 Azzygoatcoder）—— 根 LICENSE **覆盖全仓库**。

嵌套单元的处理规则（完整策略见 [LICENSING.md](LICENSING.md)）：

| 单元 | 授权 |
|------|------|
| `bin/` `tests/` `assets/` `archive/` `latex-templates/` `skills/*` | 随根 MIT，**不单独放 LICENSE** |
| `plugins/code-security-skills/` `plugins/dev-workflow/` | 各自另带一份与根一致的 MIT LICENSE —— 它们可被单独安装（`claude plugins install <repo> --path plugins/X`），授权要随代码走 |
| `plugins/superpowers/` | **保留上游署名**：MIT © 2025 Jesse Vincent（obra/superpowers 的 fork），**不覆盖**成本仓库署名 |
| 第三方内容 | 按各自许可，登记于 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) |

> `latex-templates/` 是自写的最小骨架（ICML / NeurIPS 官方 `.sty` 刻意不 vendoring），
> 不涉及 IEEE / ICML / NeurIPS / SJTU 的模板许可。

## 贡献与安全

- **改东西之前先读 [CONTRIBUTING.md](CONTRIBUTING.md)** —— 它是**索引不是复述**：
  本仓库有若干 **CI 强制**的契约（技能目录单层、`description` ≤500、`## 自进化日志` 必备、
  清单双向一致、HTML 唯一图源、两层版本号），不知道就会拿到一个看不懂的红 CI
- **报安全问题走 [SECURITY.md](SECURITY.md)**，用 GitHub 的私密漏洞报告（仓库页 → Security → Report a vulnerability），
  **不要**开公开 issue。注意范围：**你用本仓库的技能审出来的、别人项目里的漏洞，请报给那个项目**


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
