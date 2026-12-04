# 定时 Agent —— 可选的 24 小时运行（V3.5）

> [English 为准](../../../workflows/SCHEDULED.md) | 简体中文

默认情况下，每个 agent 每次请求只推进一个有界周期（[AGENTS.md](../AGENTS.zh-CN.md) 第 6 条）。本流程是唯一例外：**Scientist** 可以明确要求 agent 按计划运行（例如每小时一次、全天 24 小时）。这一决定记录在项目的决策日志中，Scientist 可以随时暂停或停止。Scientist 没有明确选择之前，本流程不生效。

## 原则：读一次，按角色卡运行
agent 只在冷启动时完整读一次固定版本的 SAE 文件，把它们浓缩成一张简短的**角色卡**，之后按角色卡工作。每次定时运行只做一次低成本的变化检查，只重读发生变化的部分。任何一轮都不能只读不做。

## 项目设置（Architect，一次）
1. **决策日志 Issue。** Scientist 关于 agent、角色、节奏和范围的所有决定都记在这里：以 `SCIENTIST:` 开头的评论，或转述的 `Scientist decision (<日期时间>, in chat with the Architect): "<原话>"`。定时运行从不创建这两种评论。
2. **实时状态 Issue。** Architect 原地重写正文：各 agent 的任务表、阻塞项、需要 Scientist 决定的事项。Scientist 设置的 `PAUSED` 横幅会停止所有派发。
3. **时间槽。** 每个分钟时间槽只放一个 agent，避免冲突。例如：Architect `:10`，Mentor/数学家 `:20`，Engineer `:30`。
4. **节奏。** 上限由 Scientist 设定（例如“每个工程师 2 个任务”）；Architect 让每个 agent 在上限内保持满载，每次调整都记入日志。

## 启动一个 agent（Scientist 把一条命令粘贴到该 agent 的聊天框）
顺序固定：**接入 SAE 框架 → 冷启动 → 定时任务。**
- **STEP A —— 冷启动（只读）：** 项目 `AGENTS.md` 和固定版本的 SAE（宪章、角色协议、简洁契约）；决策日志最新 5 条评论和实时状态正文。写一张英文**角色卡**（≤ 30 行）：职责、绝不能做的事、只响应的信号、汇报格式、硬规则（合并、GPU、预算）。末尾写 `SAE_PIN: <提交号>` 和 `LAST_DECISION: <最新 Scientist 决定的时间>`。用 ≤ 8 行汇报并贴出角色卡。
- **STEP B —— 定时任务：** 新建，或更新已有的同名任务（绝不建第二个），提示词 = 角色卡 + 下面的运行规则。
- **STEP C：** 确认任务名、时间、下次运行和状态，然后停止。

**运行规则（附在每个定时提示词末尾，英文原文见英文版）：** 每轮先做低成本检查——读 AGENTS.md 中的 SAE 固定版本行和决策日志最新 Scientist 决定的时间；两者都与 SAE_PIN、LAST_DECISION 相同，就不读 SAE 文件和旧决定，直接开工；有变化只读变化部分，本轮就执行，并用一行提示角色卡需要更新；然后按角色卡工作。不能只读不做。GitHub 文字一律从 UTF-8 文件用 `--body-file` 发布，不内联。

**更新：** 有新决定后，Scientist 只需发一句：“按决策日志最新决定更新你的 ROLE CARD 和定时任务提示词，并更新 LAST_DECISION。”只有 SAE 固定版本或角色变化时才需要完整冷启动。

## 角色卡要点
- **Architect：** 派发任务；在[常设授权](../governance/STANDING_AUTHORIZATION.md)下按精确 SHA 审查和合并；每轮做合并审计；在 Scientist 的上限内让每个 agent 满载；维护实时状态 Issue；使用 Mentor 答案前独立验证（新的子 agent 或精确有理数检查）；执行 Scientist 设定的卡死与改派规则。
- **Mentor / 数学家：** 只解答开放的数学 Issue。每轮只列这些 Issue，选优先级数字最小的（优先级只排序、不排除），本轮结束前发一条答案评论；部分答案以 `REMAINING:` 结尾。结论标注 已证明 / 假设 / 未验证（或 PROVED / OBSERVED / CONJECTURE）。不派任务、不审查、不合并、不设关卡。
- **Engineer：** 只做点名给自己的 Architect START；CLAIM → 从最新 main 建分支 → 只改列出的文件 → 本地全量测试 → 交接或 BLOCKED；从不合并自己的工作；一个任务失败不阻塞另一个。多个 Engineer 按文件归属分工，未合并时不碰同一文件。

## 实践中遇到的问题
| 现象 | 在角色卡或任务中的修复 |
|---|---|
| 每轮都重读 SAE，然后就结束了 | 低成本检查 + “不能只读不做” |
| 数学家因优先级数字跳过问题 | “优先级只排序，不排除” |
| 工程师空闲，任务卡在阶段关卡后面 | 真实前提满足后，Architect 从任何阶段补满到上限 |
| agent 做到一半“死掉” | 卡死规则：连续 2 轮 Architect 运行无动静（或超过 GPU 截止时间）→ 改派并通知 Scientist |
| Windows 上文字被截断或乱码 | PowerShell 把反引号当转义符：一律用 `--body-file` |
| 停掉 GPU 后结果丢失 | 结果放持久文件夹（不用 WSL `/tmp`），**停卡前**复制进仓库并记录 SHA-256 |
| 无人值守运行被静默拒绝 | 事先只授予需要的权限（路径、测试命令、`gh`、WSL/Colab），排程前展示 diff |
| 同一个 agent 有两个定时任务 | 更新已有任务；确认每个仓库只有一个 |

## 平台说明
- **ChatGPT（如数学家）：** 在聊天里创建定时任务；打开任务通知以接收手机推送；创建后手动跑一次。
- **Codex：** 更新已有的自动化；运行时刻笔记本要醒着并联网。
- **Antigravity / Gemini：** 无人值守运行会自动拒绝未预先授权的操作（sidecar 的 `agent_permissions.access_grants`）；改提示词前先停用自动化，改完再启用；可以选择模型。
- **Claude（Architect）：** 带推送通知的定时任务；夜间只在需要决定时发消息；每天一份日报。

## 停止
Scientist 可以用一条 `SCIENTIST: pause …` 评论停止一切（Architect 设置状态横幅并不再派发），并在各平台停用定时任务。恢复需要 Scientist 的另一个决定。

简洁契约、常设授权和计算政策对定时运行同样适用。排程从不授权新的花费。
