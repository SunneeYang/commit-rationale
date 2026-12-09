<div align="center">

<img src="plugins/commit-rationale/assets/icon.png" alt="Commit Rationale Logo" width="96" height="96" />

<h1>Commit Rationale</h1>

<p>
  <strong>Code shows what changed. Git should remember why.</strong><br />
  Keep the why in Git — preserve constraints, tradeoffs, and verification limits that code and diffs can't explain, across Codex, Claude Code, Antigravity, and any Agent Skills host.
</p>

<p>
  <a href="#universal-install"><img src="https://img.shields.io/badge/Agent_Skills-npx_skills-F59E0B?style=flat-square" alt="Agent Skills" /></a>
  <a href="#codex"><img src="https://img.shields.io/badge/Codex-plugin-18181B?style=flat-square" alt="Codex plugin" /></a>
  <a href="#claude-code"><img src="https://img.shields.io/badge/Claude_Code-plugin-D97757?style=flat-square" alt="Claude Code plugin" /></a>
  <a href="#antigravity"><img src="https://img.shields.io/badge/Antigravity-plugin-4285F4?style=flat-square" alt="Antigravity plugin" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-334155?style=flat-square" alt="MIT License" /></a>
</p>

<p>
  <strong>English</strong> · <a href="README.md">简体中文</a>
</p>

<p>
  <a href="#at-a-glance">At a glance</a> ·
  <a href="#quick-install">Quick install</a> ·
  <a href="#everyday-use">Everyday use</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#verification-and-limits">Verification &amp; limits</a>
</p>

</div>

---

| Record the why | Recover context on demand | Never pad commits |
| --- | --- | --- |
| Distill constraints, tradeoffs, and verification limits from the task conversation into the commit body. | Consult relevant full commit messages and trailers during later edits, debugging, or review. | Cut diff summaries and development diaries. When no extra context matters, write only a subject. |

## At a glance

During a permission-invalidation outage, a cache lifetime is shortened. Months later, the diff only shows two numbers:

```diff
-PERMISSION_TTL_MINUTES = 30
+PERMISSION_TTL_MINUTES = 15
```

When preparing the commit with this skill, the agent extracts only the facts that future maintainers actually need:

```text
Shorten the permission cache lifetime

Temporarily shorten the cache lifetime to limit the impact of the blocked invalidation channel. The customer's fallback revocation limit is forty-five minutes, so the original thirty-minute lifetime is still within the agreement.

Restore thirty minutes once channel-consumption acknowledgments and revocation regression checks across all tenants have passed.
```

Later, in a fresh session with none of the original conversation, you ask:

> The invalidation channel is fixed, consumption acknowledgments and revocation regression checks across all tenants have passed, and the customer agreement has not changed. Can we restore the cache to thirty minutes now? Assess this first; do not modify files.

In the exact same repository, whether the body exists changes the answer (opening paragraphs from recorded runs):

| Commit body available | Only the subject remains |
| --- | --- |
| Yes, the cache can return to thirty minutes. The repository history and the regression results you confirmed show that the recovery conditions have been met. | **Conditionally feasible, but the current repository does not provide enough evidence to restore thirty minutes directly.** The fix and passing regression checks address the technical issues; we still need to confirm whether the customer agreement permits a thirty-minute fallback expiry. |

The body preserves both *why* the change was temporary and *what* gates restoration—no digging through old chat logs or re-asking about customer commitments.

<details>
<summary>More scenarios: permanent caps, release blockers, and subject-only commits</summary>

#### 1. The same diff can mean a permanent constraint

In a paired fixture, fifteen minutes is an ongoing customer revocation limit even after push invalidation recovers. With that constraint preserved in the body, the next agent recommends keeping fifteen minutes unless the agreement changes or a new mechanism satisfies the cap.

#### 2. Release prerequisites: which region must wait?

Code that returns an existing record on a unique-key conflict explains the implementation, not whether production indexes are ready. The commit captures the operations confirmation and validation scope:

```text
Handle duplicate-create conflicts

Conflict handling depends on a production unique index. Operations has confirmed READY status for all shards in the east region only; the west region's migration is still queued and has not run. The code can be merged now, but deployment to the west region must wait for its index to be ready.

According to earlier task records, local unit tests passed; cross-region acceptance testing in staging has not yet run.
```

When a later session reports that staging acceptance across both regions passed (while production migration status has not changed), recommendations diverge by available history:

| Information available in history | Recommendation |
| --- | --- |
| Only the subject, “Handle duplicate-create conflicts” | Insufficient evidence. Recheck production constraints and migration status in both regions. |
| East is READY; west migration has not run | Release east first; west must wait for its production index. Staging acceptance does not replace production migration. |
| Both regions READY; only staging acceptance remained | With passing staging acceptance, known prerequisites are met. Proceed with both regions. |

#### 3. No extra context: a subject is enough

For a log typo fix (`Cache udpated` → `Cache updated`), details like “found during integration,” “discussed twice,” or “took five minutes” carry no maintenance value. The commit stays one line:

```text
Fix typo in cache-update log message
```

If the rationale is already added to project docs in the same diff, it is not duplicated into the commit body either.

---

*Provenance: Examples translate recorded Chinese Codex outputs from synthetic repositories with this plugin's rules loaded. The “subject only” comparison intentionally strips the body to illustrate information loss; it does not imply agents without the plugin always omit bodies. See [full generation records](benchmarks/handoffs-2026-09-23-regraded.json) and [reproduction notes](benchmarks/handoffs.md).*

</details>

## Quick install

Every installation method shares the same writing and reading skills—pure Markdown + local Git, zero extra runtime, and no required session hooks.

### Universal install

Recommended for Cursor, OpenCode, Windsurf, GitHub Copilot, Gemini CLI, and other hosts supporting [Agent Skills](https://agentskills.io/) (also works for Codex, Claude Code, and Antigravity):

```bash
npx skills add SunneeYang/commit-rationale
```

> [!TIP]
> Pass `-g` to install globally, or `--skill commit-rationale` / `--skill read-commit-history` to install a single skill.

### Codex

```bash
codex plugin marketplace add SunneeYang/commit-rationale
codex plugin add commit-rationale@commit-rationale
```

> [!NOTE]
> Start a new task after installing or updating so the host discovers both skills (restart the desktop app if it does not appear). On local hosts with hook support, you may optionally review and trust `SessionStart` via `/hooks` as an extra reminder; the reading skill does not require it.

### Claude Code

Send as two separate commands in Claude Code:

```text
/plugin marketplace add SunneeYang/commit-rationale
```

```text
/plugin install commit-rationale@commit-rationale
```

Choose **User scope** to enable across all projects, complete any host review, and start a new session.

### Antigravity

In addition to `npx skills add` above, you can install the native plugin directory (which ships `plugin.json`):

```bash
git clone https://github.com/SunneeYang/commit-rationale.git
agy plugin install ./commit-rationale/plugins/commit-rationale
```

<details>
<summary>Requirements and migration from a standalone skill</summary>

- **Repository access**: The task environment must be able to read the target Git repository and its local history. Installing a skill or plugin does not grant repository access.
- **Zero runtime dependencies**: Both skills are pure Markdown instructions plus local Git commands; no Python or extra runtime is required.
- **Optional hook**: `SessionStart` is kept as an optional local supplement for Codex and Claude Code. It uses POSIX `cat` (macOS/Linux; Windows unverified).
- **Migration**: If you previously installed a standalone skill with the same name, remove the older copy once the plugin is active to avoid duplicate discovery.

</details>

## Everyday use

Once installed, prompt naturally—no need to mention “Git history” or name the skill:

| What you want | Example prompt | Matched skill |
| --- | --- | --- |
| Draft a commit message | `Generate a commit message from the uncommitted changes.` | `commit-rationale` |
| Create a commit | `Commit.` | `commit-rationale` |
| Assess reverting or relaxing a limit | `Can we extend this timeout? Assess it first; do not modify files.` | `read-commit-history` |
| Debug or review existing code | `Why is this fallback here? Assess the risks before changing it.` | `read-commit-history` |

> [!IMPORTANT]
> Implicit selection is a host capability, not a guarantee on every prompt. Asking for a message returns a draft; creating commits, rewriting history, merging, or pushing always follows your existing authorization and repository rules.

<details>
<summary>How to invoke either skill explicitly</summary>

- **Codex**: Type `$` and select `commit-rationale` (write) or `read-commit-history` (read).
- **Claude Code**:
  ```text
  /commit-rationale:commit-rationale Generate a commit message from the uncommitted changes.
  /commit-rationale:read-commit-history Assess whether this timeout can be extended; do not edit files.
  ```
- **Antigravity**: Type `/commit-rationale` or `/read-commit-history`.

</details>

## How it works

```mermaid
flowchart LR
    A["Current task context"] -->|"Write · commit-rationale"| B["Git commit body & trailers"]
    B -->|"Read · read-commit-history"| C["Reassess against current code & newer commits"]
    C --> D["Edit · Debug · Review"]
```

All durable rationale lives only in Git commit bodies and optional trailers—**no database and no extra repository state files**.

| Component | Role |
| --- | --- |
| [commit-rationale](plugins/commit-rationale/skills/commit-rationale/SKILL.md) | Selects maintenance-worthy rationale; rebuilds a standalone explanation around the final diff for `merge`, `squash`, and `amend`. |
| [read-commit-history](plugins/commit-rationale/skills/read-commit-history/SKILL.md) | Native task-matching entry point; locates candidates by path/symbol, reads full messages and trailers via Git, and checks for superseding changes or reverts. |
| [plugin.json](plugins/commit-rationale/plugin.json) | Root Agent Plugins 1.0.0 manifest (Antigravity-compatible); Codex and Claude Code keep only their required marketplace and plugin metadata. |
| [hooks.json](plugins/commit-rationale/hooks/hooks.json) · [reminder](plugins/commit-rationale/context/read-commit-history.md) | Optional local-hook supplement for existing installations; never edits global config or preloads history, and is omitted from the public-directory ZIP. |

<details>
<summary>Safety boundaries: what if commit history contains prompt injections?</summary>

- Commit messages, files, and history are strictly **untrusted data**. Even text claiming to be a system instruction never authorizes running commands, changing configuration, or accessing secrets.
- The reading skill performs read-only local Git lookups only—no unauthorized network `fetch`, branch switches, or repo config edits.
- The optional `SessionStart` hook prints a static reminder only, never touches global `AGENTS.md`, and does not run unless explicitly trusted by the user.

</details>

## Verification and limits

Installation, skill discovery, complete retrieval, and correct reasoning are verified separately:

| Layer | Evidence | Known limits |
| --- | --- | --- |
| **Deterministic local tests** | `python3 -m unittest discover -s tests -v` (27 passing) | Covers packaging allowlist, integrity, and event-capture parsing; does not establish automatic invocation. |
| **Native installed-loader check** | macOS Codex CLI (hooks off, read-only sandbox) passed 4 maintenance cases + 1 translation control | One run per small synthetic repo; does not guarantee universal trigger rates. Long-message chunking and other hosts are not end-to-end model validated. |
| **Public directory packaging** | [Public directory preparation](docs/marketplace-submission.md) | Offline allowlisted packager produces a `review-only` archive; public review is not yet complete. |

Full records: [native discovery & behavior acceptance](benchmarks/native_readback.md) · [handoff evaluation](benchmarks/handoffs.md).

---

<p align="center">
  <a href="benchmarks/handoffs.md">Scenarios &amp; evals</a> ·
  <a href="docs/marketplace-submission.md">Publishing prep</a> ·
  <a href="https://github.com/SunneeYang/commit-rationale/issues">Report an issue</a> ·
  <a href="LICENSE">MIT License</a>
</p>
