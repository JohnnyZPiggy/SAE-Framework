---
name: sae-agent-onboarding
description: Write the chat commands that cold-start an SAE agent (Claude, GPT, Codex, Gemini/Antigravity or any other) once, save a role card, and set or update its 24-hour scheduled task with a cheap change check.
---

# SAE agent onboarding: cold start once, role card, scheduled task

Use this when the Scientist wants to start, restart, re-role, update or stop an agent in any project run under the SAE Framework (github.com/JohnnyZPiggy/SAE-Framework), on any platform: a Mathematician/Mentor on ChatGPT, an Engineer on Codex or Antigravity/Gemini, an Architect on Claude, or a new agent. Also use it when an agent skips SAE rules, re-reads them every run and wastes usage, sits idle, or "dies" mid-task.

The normative rules are in the framework's `workflows/SCHEDULED.md` at the project's pinned SAE commit. Read that file (and the project's `AGENTS.md`) before writing commands; if the pinned commit predates it, follow this skill and say so.

Goal: the agent reads the SAE framework fully **once**, condenses it into a short ROLE CARD, and runs from the card. Each run makes one cheap change check and re-reads only what changed. No run is spent only on reading.

## 1. Gather before writing (do not ask what you can look up)
- **Project:** owner/repo; its `AGENTS.md` and the pinned SAE commit; the decision-log Issue and live-status Issue (find them by title, or ask once if the project has none).
- **Agent:** role (Architect / Mentor-Mathematician / Engineer / other), platform, name of its existing scheduled task if any.
- **Schedule:** run minute that collides with no other agent on the project (pattern: Architect :10, Mathematician :20, Engineers :30), time zone, cadence (hourly unless the Scientist says otherwise).
- **Current rules for the role:** the newest Scientist decisions on the decision log (pace cap, scope split between Engineers, GPU owner, stall rules, what is paused).
- If the change alters a role, scope, pace or schedule, record it on the decision log as `Scientist decision (<date time>, in chat with the Architect): "<quote>"` before handing out commands.

## 2. Output
One command per agent, to paste into **that agent's own chat box** (never a GitHub comment). Explanations to the Scientist in their language; the command body bilingual: steps in the Scientist's language, everything that goes into the scheduled prompt or onto GitHub in English. One fenced block per agent, pasteable as is. End with a one-line list of what the Scientist must do by hand (delete an old task, re-enable an automation, keep the laptop awake, grant permissions).

## 3. Command template (new agent or full restart)

```
你将作为 <PROJECT>（GitHub <OWNER>/<REPO>）的 SAE <ROLE> 加入项目。按顺序完成：

STEP A — 冷启动（只读，不发任何 GitHub 内容）：
1. 读 AGENTS.md，找到固定的 SAE-Framework 提交号；在 JohnnyZPiggy/SAE-Framework 该提交下读 AGENTS.md、你的角色协议（protocols/<ROLE>.md）、governance/SIMPLICITY_CONTRACT.md，以及 workflows/SCHEDULED.md（若存在）。
2. 读决策 Issue #<DECISIONS> 最新 5 条评论和状态 Issue #<STATUS> 正文。
3. 写一张英文 ROLE CARD（≤ 30 行）：职责；绝不能做的事；你只响应的信号；汇报格式；硬规则（合并、GPU、预算、节奏上限）。<ROLE-SPECIFIC LINES>。末尾两行：
   SAE_PIN: <提交号>
   LAST_DECISION: <#<DECISIONS> 最新 Scientist decision 评论的时间>
4. 用中文 ≤ 8 行向我汇报，并贴出 ROLE CARD。

STEP B — 定时任务：创建（若已有同名任务则更新，绝不建第二个）"<TASK NAME>"，每小时第 <MM> 分钟（<TZ>）运行，提示词 = ROLE CARD 全文 + 下面这段：

"EACH RUN: (1) Cheap check only: read the SAE pin line in AGENTS.md and the timestamp of the newest 'Scientist decision' comment on #<DECISIONS>. If both equal SAE_PIN and LAST_DECISION above, do NOT read SAE files or old decisions — start work immediately. (2) If either changed, read only the changed part, apply it in this run, and tell the Scientist in one line that the role card needs updating. (3) Then do your role's work per the card. Never spend a run only on reading. Post all GitHub text from a UTF-8 file with --body-file, never inline."

STEP C：确认任务名、运行时间、下次运行时间和状态，然后停止。
```

## 4. Short commands (no full restart)
- **After a new decision:** "按 #<DECISIONS> 最新决定更新你的 ROLE CARD 和定时任务提示词，并更新 LAST_DECISION。"
- **Change schedule only:** "把定时任务 "<TASK NAME>" 改为每小时第 <MM> 分钟运行，提示词不变，确认下次运行时间。"
- **Append one rule:** "在定时任务 "<TASK NAME>" 提示词末尾追加：'<English rule, citing the decision and its time>'，并更新 ROLE CARD。"
- **Pause / resume:** "停用定时任务 "<TASK NAME>"，确认状态为已停用。" (resume: 启用，并确认下次运行时间). Pausing the whole project also needs a `SCIENTIST: pause …` decision so the Architect stops dispatching.
- **Run now:** add "更新后现在按新提示词手动执行一次" so the first result does not wait an hour.
A full cold start is needed only when the SAE pin or the role changes.

## 5. ROLE-SPECIFIC LINES
- **Architect:** dispatch with size budgets; exact-SHA review and merge under Standing Authorization; merge audit every run; keep every agent loaded up to the Scientist's pace cap, from any phase once real prerequisites hold; keep the live-status Issue current; verify Mentor answers independently (fresh sub-agent or exact rational checks) before use; apply the Scientist's stall/reassignment rules; quiet hours except for decisions, one daily report. For Claude, the scheduled task's prompt carries the full rules, so the cheap check applies to it too.
- **Mentor / Mathematician:** solves open `[Math]`/`[Mentor]` Issues only; no dispatch, review, approval, merge or gating; never edits code, files, Issue titles or bodies. Each run: list only those Issues; pick the lowest "Priority: N" in the body (priority orders, never excludes; body wins over title); post one comment starting "MATHEMATICIAN (<platform>):" before the run ends, a partial answer ending with "REMAINING:"; claims labelled PROVED / OBSERVED / CONJECTURE; exact Fraction checks where possible; references with DOI/arXiv id; never writes "SCIENTIST:".
- **Engineer:** works only on Architect STARTs naming it (`ENGINEER: <name>`, `ORDER: k/n`); CLAIM → branch from latest main → listed files only (`OWNER: <name>`) → full local tests and linters → ENGINEER_HANDOFF or BLOCKED; never acts on Mentor comments; merges only at an exact `ARCHITECT-ACCEPT <sha>` with green CI, if its role allows merging at all; one task's failure never stops another; the Scientist's pace cap per run.
- **GPU work (any Engineer):** Colab CLI (inside WSL on Windows); one session at a time across the project; UTC deadline in the CLAIM; no blocking wait > 30 min; artifacts into a persistent folder (e.g. `~/sae-runs/<issue>/`, never `/tmp`), copied into the repo with SHA-256 recorded before stopping the runtime; confirm 0 assignments at the end; report GPU model, versions, CU; never adds spending.

## 6. Platform notes
- **ChatGPT:** scheduled tasks are created from the chat; turn on task notifications for phone pushes; run once by hand after creating.
- **Codex:** update the existing automation; confirm only one automation exists for the repo; the laptop must be awake and online at the run minute.
- **Antigravity / Gemini:** unattended runs auto-deny anything not pre-granted. Before scheduling, extend `agent_permissions.access_grants` in its sidecar.json with scoped grants for exactly what the role needs (write paths, pytest/linters, `gh` with `--body-file`, `wsl -e bash -lc` for Colab) and show the diff; never grant merge, release, force-push or spending unless decided. PowerShell eats backticks and quotes: always `--body-file`; run multi-step WSL work from one bash script file. Disable the automation before editing its prompt and re-enable after. Model is selectable.
- **Claude:** scheduled task with push notifications; the Architect's own prompt is updated directly by the liaison Claude session.
- **Other agents:** same three steps; check the platform's scheduling and permission model first and add a line here.

## 7. Diagnose before rewriting
| Symptom | Fix |
|---|---|
| Run spent only on reading/listing | Cheap check + "never spend a run only on reading"; for a Mentor, "answer first, no preamble" |
| Mentor skips an Issue | "Priority only orders, never excludes"; Architect fixes title/body mismatch |
| Engineer idle | Architect fills to the cap from any phase; check its permissions and the laptop |
| Agent "dies" mid-task | Stall rule: no activity across 2 Architect runs (or past a GPU deadline) → reassign, tell the Scientist |
| Garbled or truncated GitHub text | `--body-file` |
| GPU artifact lost | persistent folder, copy + SHA-256 before stopping the runtime |
| Silent denial in unattended runs | pre-grant scoped permissions, show diff |
| Duplicate scheduled tasks | update the existing one; confirm only one per repo |

## 8. Checks before handing commands to the Scientist
- Every command starts with the cold start, then the schedule (link SAE framework → cold start → scheduled task).
- Run minutes do not collide; time zone stated.
- The role card asks for SAE_PIN and LAST_DECISION.
- Nothing grants merge, release, spending, force-push or real package publishing unless the Scientist decided it.
- The decision is recorded on the decision log.
