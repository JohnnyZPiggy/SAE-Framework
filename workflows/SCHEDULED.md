# Scheduled Agents — Opt-in 24-Hour Operation (V3.5)

> English normative | [简体中文](../i18n/zh-CN/workflows/SCHEDULED.md)

By default every agent runs one bounded cycle per request ([AGENTS.md](../AGENTS.md) rule 6). This workflow is the only exception: the **Scientist** may explicitly ask for agents to run on a schedule (for example hourly, 24 hours a day). The decision is recorded in the project's decision log, and the Scientist can pause or stop it at any time. Nothing here applies until the Scientist opts in.

## Principle: read once, run from a role card
An agent reads the pinned SAE files **once** (cold start), condenses them into a short **role card**, and runs from that card. Each scheduled run makes one cheap change check and re-reads only what changed. A run never ends having only read.

## Project setup (Architect, once)
1. **Decision log Issue.** All Scientist decisions about agents, roles, pace and scope live here, as a comment starting `SCIENTIST:` or a relayed `Scientist decision (<date time>, in chat with the Architect): "<quote>"`. Scheduled runs never create either.
2. **Live status Issue.** The Architect rewrites its body in place: per-agent task table, blockers, items that need the Scientist. A `PAUSED` banner set by the Scientist stops all dispatch.
3. **Time slots.** One agent per minute slot, so runs do not collide. Example: Architect `:10`, Mentor/Mathematician `:20`, Engineers `:30`.
4. **Pace.** The Scientist sets the cap (for example "2 tasks per Engineer"); the Architect keeps every agent loaded up to it and records each change in the log.

## Starting an agent (Scientist pastes one command into that agent's chat)
Order is fixed: **link the SAE framework → cold start → scheduled task.**
- **STEP A — cold start (read-only):** project `AGENTS.md` and the pinned SAE commit (constitution, role protocol, Simplicity Contract); the newest 5 decision-log comments and the live status body. Write an English **role card** (≤ 30 lines): duties, what it must never do, the signals it acts on, report format, hard rules (merge, GPU, budget). End it with `SAE_PIN: <sha>` and `LAST_DECISION: <timestamp of the newest Scientist decision>`. Report in ≤ 8 lines and show the card.
- **STEP B — scheduled task:** create, or update the existing task of the same name (never a second one), with prompt = role card + the run rule below.
- **STEP C:** confirm name, schedule, next run and status, then stop.

**Run rule (append to every scheduled prompt):**
> EACH RUN: (1) Cheap check only: read the SAE pin line in AGENTS.md and the timestamp of the newest Scientist decision on the decision log. If both equal SAE_PIN and LAST_DECISION, do not read SAE files or old decisions — start work immediately. (2) If either changed, read only the changed part, apply it in this run, and say in one line that the role card needs updating. (3) Then do your role's work per the card. Never spend a run only on reading. Post all GitHub text from a UTF-8 file with `--body-file`, never inline.

**Updating:** after a new decision the Scientist sends one line: "Update your ROLE CARD and scheduled prompt per the newest decision on the decision log; update LAST_DECISION." A full cold start is needed only when the SAE pin or the role changes.

## Role card essentials
- **Architect:** dispatch, exact-SHA review and merge under [Standing Authorization](../governance/STANDING_AUTHORIZATION.md), merge audit every run, keep each agent loaded within the Scientist's cap, keep the live status Issue current, verify Mentor answers independently before use (a fresh sub-agent or exact rational checks), apply stall and reassignment rules the Scientist set.
- **Mentor / Mathematician:** solves open math Issues only. Each run lists only those Issues, picks the lowest priority number (priority orders, never excludes), and posts one answer comment before the run ends; a partial answer ends with `REMAINING:`. Claims marked proved / hypothesized / unverified (or PROVED / OBSERVED / CONJECTURE). No dispatch, review, merge or gating.
- **Engineer:** works only on Architect STARTs naming it; CLAIM → branch from latest main → listed files only → full local tests → handoff or BLOCKED; never merges its own work; one task's failure never stops another. Several Engineers split work by file ownership and never touch the same unmerged file.

## Failure modes seen in practice
| Symptom | Fix in the role card or task |
|---|---|
| Agent spends each run re-reading SAE, then stops | Cheap check + "never spend a run only on reading" |
| Mentor skips an Issue because of its priority number | "Priority only orders; never excludes" |
| Engineer idle while tasks wait behind a phase gate | Architect fills to the cap from any phase once real prerequisites hold |
| Agent "dies" mid-task | Stall rule: no activity across 2 Architect runs (or past a GPU deadline) → reassign and tell the Scientist |
| Text truncated or garbled on Windows | PowerShell treats backticks as escapes: always `--body-file` |
| GPU result lost after the runtime stopped | Artifacts into a persistent folder (not WSL `/tmp`), copied into the repo with SHA-256 recorded **before** stopping the runtime |
| Unattended run silently denied | Pre-grant exactly the needed permissions (paths, test commands, `gh`, WSL/Colab) and show the diff before scheduling |
| Two tasks for the same agent | Update the existing scheduled task; confirm only one exists per repo |

## Platform notes
- **ChatGPT (e.g. Mentor):** scheduled tasks are created from the chat; turn on task notifications for phone pushes; run once by hand after creating it.
- **Codex:** update the existing automation; keep the laptop awake and online at the run minute.
- **Antigravity / Gemini:** unattended runs auto-deny anything not pre-granted (sidecar `agent_permissions.access_grants`); disable the automation before editing its prompt and re-enable after; the model is selectable.
- **Claude (Architect):** a scheduled task with push notifications; quiet hours except for decisions; one daily report.

## Stopping
The Scientist can stop everything with a `SCIENTIST: pause …` comment (the Architect sets the live-status banner and dispatches nothing) and by disabling the scheduled tasks on each platform. Resuming is another Scientist decision.

The Simplicity Contract, Standing Authorization and Compute policy apply unchanged to scheduled runs. Scheduling never authorizes new spending.
