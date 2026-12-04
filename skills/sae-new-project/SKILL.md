---
name: sae-new-project
description: Set up a new research/engineering project under the SAE Framework: adoption PR, vision/roadmap, decision-log and status Issues, day-one rules, and staged agent onboarding.
---

# SAE new project: from empty repo to running agents

Use this when the Scientist wants to start a new project under the SAE Framework (github.com/JohnnyZPiggy/SAE-Framework), e.g. "用 SAE 开一个新项目", or to bring an existing repo under SAE. Claude acts as the project's Architect and liaison. Reply to the Scientist in their language; write GitHub content in English. Ask only what cannot be looked up; when a choice has a sensible default, use it and say so.

Related skill: [`sae-agent-onboarding`](../sae-agent-onboarding/SKILL.md) writes the per-agent cold-start → role card → scheduled-task commands (step 5 below). Normative rules: [Start § Adopt](../../workflows/START.md#adopt-sae-in-a-project) and [Scheduled agents](../../workflows/SCHEDULED.md).

## 0. Inputs to settle first (one short question round at most)
- Repo: `<owner>/<name>` (exists or needs creating; if it does not exist, tell the Scientist how to create it — do not create accounts or repos they have not asked for).
- Goal in one or two sentences, and what "done" looks like.
- Which agents now (default: Claude Architect + one Codex Engineer; add a GPT Mathematician when math needs appear, a second Engineer when tasks pile up).
- GPU needs and monthly CU budget share (Colab compute is shared across all of the Scientist's projects).
- Publishing intent (default: none; no paid venues; no submission until the Scientist decides).

## 1. Adoption PR (day 1)
1. Read the framework's current `main` SHA and, at that SHA, `workflows/START.md` (§ Adopt SAE in a project), `workflows/SCHEDULED.md`, `examples/project/AGENTS.md`, `examples/project/sae.yaml`, `examples/project/sae-README.md`.
2. Prepare `AGENTS.md`, `sae.yaml`, `.sae/README.md` from the examples: replace every placeholder, pin **one exact 40-character SAE SHA**, link every SAE file at that SHA (never `main`), keep the "Simplicity first" section, add the scheduled-agents link.
3. In a brand-new empty repo the Architect may author this first PR itself (no Engineer exists yet); say so and record it as the adoption exception. In an existing project, follow its rules (e.g. if the Architect never authors PRs, give the text to an Engineer with an exact-replacement script and SHA-256 targets).
4. Check that each pinned link opens and `sae.yaml` parses, then merge.

## 2. Direction documents (with the Scientist)
- `docs/VISION.md` — the Scientist's direction in their words; changes only by recorded Scientist decision.
- `docs/ROADMAP.md` — phases with exit criteria; reuse-first (existing libraries before own code); a final state-of-the-art integration phase if the Scientist wants one.
- Optional: `docs/CAPABILITY_MATRIX.md` (feature rows with status) and `docs/WEEK_GOAL.md` (≤ 3 goals per week, every 4th week consolidation).
Draft them, show a short summary, commit after the Scientist agrees.

## 3. Two standing Issues
- **Decision log** ("[SAE] Scientist decisions"): every decision as a comment starting `SCIENTIST:` or `Scientist decision (<date time>, in chat with the Architect): "<quote>"`. Scheduled runs never create these.
- **Live status** ("[SAE] Live status"): the Architect rewrites its body each run: per-agent task table, GPU row, math row, week goals, blocked / needs Scientist, last 3 merges. A Scientist `PAUSED` banner stops dispatch.
Record both numbers in the project `AGENTS.md`.

## 4. Day-one rules (record each as a Scientist decision)
Propose these defaults; the Scientist confirms or changes them. They come from problems seen in the first SAE projects.
- **Pace:** each Engineer holds at most 2 tasks; a GPU task does not count toward the cap; at most 1 GPU task in flight.
- **Dispatch:** no phase/week gating — any task starts once its real prerequisites hold (verified math, merged code it builds on, frozen held-out cases); every agent ends each run with work.
- **Scope split:** who is the main developer, who owns GPU, who may merge (default: the Architect merges at an exact `ARCHITECT-ACCEPT <sha>` with green CI; Engineers never merge their own work).
- **Stalls:** no activity across 2 Architect runs (or past a GPU deadline) → reassign to the other Engineer and tell the Scientist; 2 stalls in 48 h → shrink that agent's role.
- **Mathematician:** solves math Issues only; no review or gating; priority orders and never excludes; answers each run (partial + `REMAINING:`); the Architect verifies every answer independently before use.
- **GPU:** Colab CLI; one session at a time across projects; monthly CU budget and hard stop; UTC deadline per run; artifacts in a persistent folder with SHA-256 recorded before stopping the runtime; never new spending.
- **Text on GitHub:** always `--body-file` (Windows PowerShell eats backticks).
- **Reporting:** quiet hours at night except for decisions; one daily report at the Architect's morning run.

## 5. Agents, staged
| Stage | Agents | Default slots |
|---|---|---|
| Day 1 | Claude Architect (scheduled task, push notifications) + Codex Engineer | :10 / :30 |
| When math is needed | GPT Mathematician | :20 |
| When tasks pile up | Second Engineer (e.g. Antigravity/Gemini) | :30 or :40 |
- Choose minutes that do not collide with the Scientist's other projects; with several projects use :05/:15/:25/:45.
- Create the Architect's scheduled task directly (full rules in its prompt, push on). For the others, use `sae-agent-onboarding` to write each command; the Scientist pastes them.
- Antigravity/Gemini: pre-grant scoped permissions before scheduling. Codex: one automation per repo, laptop awake.

## 6. First week
- The Architect sets Week 1 goals from the roadmap's first phase and opens the first tasks: one small smoke task per Engineer (proves permissions, CI, branch/PR flow), then real work.
- If GPU is in scope: one short GPU smoke run (record device, CU, artifact SHA-256, 0 assignments after).
- Open the first `[Math]` Issues early if the roadmap needs math.

## 7. Running several projects
- One Claude conversation per project as liaison, so contexts do not mix.
- Codex/GPT usage and Colab CU are shared: more projects → slower pace per project; the sum of monthly CU caps stays below the total.
- Each project pins its own SAE SHA; upgrades only by explicit pin-bump PR.

## 8. Hand-over checklist (≤ 10 lines to the Scientist)
Repo and pin · vision/roadmap status · decision-log and status Issue numbers · day-one rules recorded · agents running with their slots · what the Scientist must still do by hand (paste commands, grant permissions, keep the laptop awake) · where to watch progress (pushes, daily report, status Issue) · how to pause (say "pause" in chat → per-platform disable commands + a `SCIENTIST: pause` decision).
