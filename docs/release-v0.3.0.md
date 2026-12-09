# Commit Rationale v0.3.0

Code shows what changed. Git should remember why. This release simplifies both skills to pure Markdown + local Git, adds universal multi-agent installation and a standard root manifest, ships a 512×512 icon, and redesigns the bilingual READMEs.

## What's new

- **Zero-runtime pure-Markdown skills:** removed `scripts/read_commit.py` and its Python 3 dependency. Ordinary history reads use `git show -s --format=%B`; truncated long messages fall back to pinning the full commit SHA with `git rev-parse` and chunking with `git show | sed -n`.
- **Multi-agent installation:** documented one-command installation via `npx skills add SunneeYang/commit-rationale` (Cursor, OpenCode, Windsurf, GitHub Copilot, Gemini CLI, Codex, Claude Code, Antigravity) alongside native plugin installs.
- **Root manifest & icon:** added an Agent Plugins 1.0.0 `plugins/commit-rationale/plugin.json` (Antigravity-compatible) and a 512×512 transparent PNG icon at `plugins/commit-rationale/assets/icon.png`, clearing Claude Code's `ICON_MISSING` directory warning.
- **Refreshed documentation:** reorganized `README.md` and `README.en.md` around an above-the-fold before/after example, cleaner install blocks, a Mermaid workflow diagram, and a compact verification-and-limits table.

## Validation and limits

- 27 deterministic unit tests (`python3 -m unittest discover -s tests -v`) pass, covering packaging allowlist/integrity and event-capture parsing.
- `claude plugin validate ./plugins/commit-rationale` and `claude plugin validate .` pass with zero warnings.
- `agy plugin validate ./plugins/commit-rationale` passes (2 skills discovered; retains only the expected warning that `hooks/hooks.json` is not loaded by Antigravity).
- Offline Codex CLI (`0.174.0`) native discovery probe (`benchmarks/native_readback_probe.py`) passes (`catalog_probe_passed`).
- `npx skills add . --list` discovers both `commit-rationale` and `read-commit-history` without changing the repository layout.

Limits: this release did not re-run live model evaluations; the `sed -n` truncation fallback targets macOS/Linux (Windows without a POSIX shell relies on host pagination or raw Git output). History reading still requires an authorized local Git repository, and implicit skill activation remains a host capability rather than a guarantee.

## Install or update

**Universal (Agent Skills — Cursor, OpenCode, Windsurf, Copilot, Gemini CLI, Codex, Claude Code, Antigravity):**

```bash
npx skills add SunneeYang/commit-rationale
```

**Codex:**

```bash
codex plugin marketplace add SunneeYang/commit-rationale
codex plugin add commit-rationale@commit-rationale
```

**Claude Code — send separately:**

```text
/plugin marketplace add SunneeYang/commit-rationale
```

```text
/plugin install commit-rationale@commit-rationale
```

**Antigravity:**

```bash
git clone https://github.com/SunneeYang/commit-rationale.git
agy plugin install ./commit-rationale/plugins/commit-rationale
```

## Documentation

[English guide](https://github.com/SunneeYang/commit-rationale/blob/v0.3.0/README.en.md) · [中文说明](https://github.com/SunneeYang/commit-rationale/blob/v0.3.0/README.md) · [MIT License](https://github.com/SunneeYang/commit-rationale/blob/v0.3.0/LICENSE)

---

本版本精简掉 `read_commit.py` 脚本与 Python 3 运行时依赖，使两项技能成为纯 Markdown + 本地 Git 指令；补齐 `npx skills add` 通用多 Agent 安装方式，新增符合 Agent Plugins 1.0.0 规范的根 `plugin.json` 与 512×512 图标（适配 Antigravity 并消除 Claude Code `ICON_MISSING` 警告），同时重构并美化了中英文 README。

27 项确定性单测、Claude Code / Antigravity 插件校验及 Codex 离线发现探针均通过；本版本未重跑真实模型端到端验收，`sed -n` 截断兜底面向 macOS/Linux。
