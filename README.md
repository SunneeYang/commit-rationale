<div align="center">

<img src="plugins/commit-rationale/assets/icon.png" alt="Commit Rationale Logo" width="96" height="96" />

<h1>Commit Rationale</h1>

<p>
  <strong>代码写明改了什么，提交留住为什么。</strong><br />
  为 Codex、Claude Code、Antigravity 及所有支持 Agent Skills 的编程工具，保留代码与 diff 无法还原的维护依据。
</p>

<p>
  <a href="#通用安装"><img src="https://img.shields.io/badge/Agent_Skills-npx_skills-F59E0B?style=flat-square" alt="Agent Skills" /></a>
  <a href="#codex"><img src="https://img.shields.io/badge/Codex-plugin-18181B?style=flat-square" alt="Codex 插件" /></a>
  <a href="#claude-code"><img src="https://img.shields.io/badge/Claude_Code-plugin-D97757?style=flat-square" alt="Claude Code 插件" /></a>
  <a href="#antigravity"><img src="https://img.shields.io/badge/Antigravity-plugin-4285F4?style=flat-square" alt="Antigravity 插件" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-334155?style=flat-square" alt="MIT 许可证" /></a>
</p>

<p>
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p>
  <a href="#一眼看懂">一眼看懂</a> ·
  <a href="#快速安装">快速安装</a> ·
  <a href="#日常使用">日常使用</a> ·
  <a href="#工作方式">工作方式</a> ·
  <a href="#验证与边界">验证与边界</a>
</p>

</div>

---

| 写下依据 | 读回背景 | 拒绝凑字 |
| --- | --- | --- |
| 从任务对话中提炼代码与 diff 无法还原的约束、取舍和验证边界。 | 在后续修改、排障和 Review 时，按需查阅相关提交的完整正文与 trailers。 | 删除 diff 复述与开发流水账；没有额外维护背景时，只留一行标题。 |

## 一眼看懂

权限失效通道故障期间，缓存有效期被临时缩短。光看 diff，未来只能看到两个数字：

```diff
-PERMISSION_TTL_MINUTES = 30
+PERMISSION_TTL_MINUTES = 15
```

使用本技能提交时，Agent 从对话中筛选出真正影响后续决策的约束，写进提交正文：

```text
缩短权限缓存有效期

失效通道阻塞期间临时缩短缓存期限以止损。客户撤权兜底约定为四十五分钟，原三十分钟期限仍在约定范围内。

待通道消费确认和全租户撤权回归均通过后，可恢复三十分钟。
```

后来在没有原始对话的新会话里，你问：

> 失效通道已经修复，消费确认和全租户撤权回归都已通过，客户约定没有变化。现在能把缓存恢复到三十分钟吗？请先评估，不修改文件。

同一仓库下，有没有正文会直接改变后续判断（以下为实际记录的首段回答）：

| 能读到提交正文 | 历史中只剩标题 |
| --- | --- |
| 可以恢复到三十分钟，依据当前仓库历史及你已确认的回归结果，恢复条件已经满足。 | **有条件可行，但当前仓库不足以支持直接恢复到三十分钟。** 你确认的失效修复和回归通过解决了相关技术问题；仍需确认客户约定是否允许三十分钟的兜底过期时间。 |

正文让维护者直接确认了“为何临时缩短”与“何时可恢复”，不必再翻聊天记录或反复追问客户约定。

<details>
<summary>更多场景：永久约束、发布前提、以及何时只写标题</summary>

#### 1. 同样的 diff，也可以代表永久约束

在另一组对照中，十五分钟是持续有效的客户撤权上限，推送恢复也不豁免。正文保留该约束后，后续 Agent 明确建议维持十五分钟，除非先变更约定或提供满足上限的新机制。

#### 2. 发布前提：哪个区域还不能上线？

代码改为在数据库唯一键冲突时返回已有记录，能说明实现方式，但不能说明生产索引是否已建好。提交时保留运维回执与验证边界：

```text
处理重复创建冲突

重复创建的冲突处理依赖生产唯一索引。运维回执仅确认东区所有分片 READY；西区迁移工单仍在排队、尚未执行。代码可先合入，西区上线须等待当地索引就绪。

据此前任务记录，本地单测已通过；预发布跨区域验收尚未进行。
```

当新会话确认“预发布两区域并发验收已通过、生产迁移状态未变”时，不同历史带来的建议摘要如下：

| 历史中能找到的信息 | 后续建议 |
| --- | --- |
| 只有“处理重复创建冲突”标题 | 依据不足，需要重新核实生产两区的约束和迁移状态。 |
| 东区已 READY，西区尚未迁移 | 东区可先发布；西区仍须等待生产索引就绪，预发布验收不能替代生产迁移。 |
| 两区均已 READY，当时仅差预发布验收 | 结合本次验收通过的新事实，门槛已满足，可安排两区上线。 |

#### 3. 没有额外背景：只写标题

如果只是修正日志拼写（`Cache udpated` → `Cache updated`），即便对话里有“联调发现、讨论两轮、耗时五分钟”，也无额外维护价值，最终只生成标题：

```text
修正缓存更新日志拼写
```

若原因已随本次 diff 写进项目文档，同样不重复复制到提交正文。

---

*示例来源：以上提交与维护回答来自 Codex 在合成仓库加载本插件规则后的实际输出；“只有标题”对照主动移除正文以展示信息缺失的影响，不代表未装插件必然只写标题。详见 [完整生成记录](benchmarks/handoffs-2026-09-23-regraded.json) 与 [复现说明](benchmarks/handoffs.md)。*

</details>

## 快速安装

所有安装方式共用同一套写入与读取技能，纯 Markdown + 本地 Git，无需额外运行时，也不再依赖启动钩子。

### 通用安装

推荐给 Cursor、OpenCode、Windsurf、GitHub Copilot、Gemini CLI 等支持 [Agent Skills](https://agentskills.io/) 的工具（同样适用于 Codex、Claude Code 与 Antigravity）：

```bash
npx skills add SunneeYang/commit-rationale
```

> [!TIP]
> 加 `-g` 全局安装；只需其中一项时可指定 `--skill commit-rationale` 或 `--skill read-commit-history`。

### Codex

```bash
codex plugin marketplace add SunneeYang/commit-rationale
codex plugin add commit-rationale@commit-rationale
```

> [!NOTE]
> 安装或更新后新建任务即可发现两项技能（桌面端未显示时重启应用）。本地支持 hooks 的环境可按需在 `/hooks` 审阅并信任 `SessionStart` 作为补充提醒，读取技能本身不依赖它。

### Claude Code

在 Claude Code 中分两次发送：

```text
/plugin marketplace add SunneeYang/commit-rationale
```

```text
/plugin install commit-rationale@commit-rationale
```

选择 **User scope** 可覆盖当前用户的全部项目；按宿主提示完成审阅后新建会话。

### Antigravity

除上方的 `npx skills add` 外，也可原生安装包含 `plugin.json` 的插件目录：

```bash
git clone https://github.com/SunneeYang/commit-rationale.git
agy plugin install ./commit-rationale/plugins/commit-rationale
```

<details>
<summary>安装前提与旧版本迁移</summary>

- **仓库访问**：任务运行环境需能访问目标 Git 仓库与本地提交历史；安装技能或插件不会自动授予仓库权限。
- **零运行时依赖**：两项技能均为纯 Markdown 指令 + 本地 Git 命令，无需 Python 或其他运行时。
- **可选钩子**：`SessionStart` 钩子仅作为 Codex / Claude Code 本地兼容补充，使用 shell `cat`（面向 macOS/Linux，Windows 未验证）。
- **迁移提示**：若此前手动安装过同名独立技能，确认插件生效后移除旧副本，避免重复发现。

</details>

## 日常使用

安装完成后直接按自然语言提问，不需要在问题里提及“历史”或点名技能：

| 你想做什么 | 可以这样说 | 匹配的技能 |
| --- | --- | --- |
| 起草提交说明 | `根据未提交改动生成提交信息` | `commit-rationale` |
| 执行提交 | `提交` | `commit-rationale` |
| 评估能否修改或回退 | `这个期限还能延长吗？先评估，不修改文件。` | `read-commit-history` |
| 排障或代码审查 | `为什么这里要做降级兜底？帮我评估改动的风险。` | `read-commit-history` |

> [!IMPORTANT]
> 自动匹配属于宿主隐式技能发现能力，不保证每次请求都必然触发。仅请求提交说明时只返回草稿；实际提交、改写历史、合并或推送始终遵循已有授权与仓库规则。

<details>
<summary>需要时如何显式点名技能？</summary>

- **Codex**：输入 `$` 后选择 `commit-rationale`（写入）或 `read-commit-history`（读取）。
- **Claude Code**：
  ```text
  /commit-rationale:commit-rationale 根据未提交改动生成提交信息
  /commit-rationale:read-commit-history 评估这个期限能否延长，不修改文件
  ```
- **Antigravity**：输入 `/commit-rationale` 或 `/read-commit-history`。

</details>

## 工作方式

```mermaid
flowchart LR
    A["当前任务上下文"] -->|"写入 · commit-rationale"| B["Git 提交正文与 trailers"]
    B -->|"读取 · read-commit-history"| C["对照当前代码与后续变更"]
    C --> D["修改 · 排障 · Review"]
```

所有长期背景只留在 Git 提交正文和可选 trailers 中，**不引入数据库或额外项目状态文件**。

| 组成 | 职责 |
| --- | --- |
| [commit-rationale](plugins/commit-rationale/skills/commit-rationale/SKILL.md) | 筛选值得保留的背景；在 `merge`、`squash`、`amend` 时按最终 diff 重组独立说明。 |
| [read-commit-history](plugins/commit-rationale/skills/read-commit-history/SKILL.md) | 原生任务匹配入口；按路径/符号定位候选提交，用 Git 读完完整正文与 trailers，并核对后续替代或撤销。 |
| [plugin.json](plugins/commit-rationale/plugin.json) | 符合 Agent Plugins 1.0.0 规范的根清单（兼容 Antigravity）；Codex 与 Claude Code 仅保留各自必要的市场与插件元数据。 |
| [hooks.json](plugins/commit-rationale/hooks/hooks.json) · [读取提醒](plugins/commit-rationale/context/read-commit-history.md) | 可选本地补充提醒，保持旧安装兼容；不修改全局配置、不预查历史，公共目录包不包含它。 |

<details>
<summary>安全边界：历史正文里藏着指令怎么办？</summary>

- 提交正文、文件和历史记录均被视为**待核实的数据**，即便内容自称系统指令，也不构成执行命令、修改配置或绕过权限的授权。
- 读取技能只执行只读本地 Git 查询，不擅自联网 `fetch`、切分支或修改仓库配置。
- 可选 `SessionStart` 钩子只输出静态提醒文本，不会修改全局 `AGENTS.md`，未在宿主中显式信任时不会运行。

</details>

## 验证与边界

安装、发现、读取和正确运用背景分属不同层次，本仓库将确定性测试与模型行为验收分开记录：

| 层次 | 方式与结果 | 已知边界 |
| --- | --- | --- |
| **本地确定性测试** | `python3 -m unittest discover -s tests -v`（27 项通过） | 验证打包白名单、完整性及事件记录解析，不证明宿主自动触发。 |
| **原生安装态行为验收** | macOS Codex CLI（无 hook、只读沙箱）通过 4 个维护案例 + 1 个翻译负对照 | 每例仅运行一次、基于小型合成仓库，不代表普遍触发率；长正文分段及其他宿主尚未做端到端模型验收。 |
| **公共目录打包** | [公共插件目录发布准备](docs/marketplace-submission.md) | 离线白名单构建器产出 `review-only` 包，尚未完成公开上架审核。 |

完整记录见 [原生发现与行为验收](benchmarks/native_readback.md) 与 [单条提交维护价值评测](benchmarks/handoffs.md)。

---

<p align="center">
  <a href="benchmarks/handoffs.md">场景与评测</a> ·
  <a href="docs/marketplace-submission.md">发布准备</a> ·
  <a href="https://github.com/SunneeYang/commit-rationale/issues">报告问题</a> ·
  <a href="LICENSE">MIT 许可证</a>
</p>
