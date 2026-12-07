---
display_name: "masonmosen"
summary: "GitHub作者，muse-video-prompt-skill的作者；用户2026-12-07两次令学其方法，强约束单独成段等三点被借入g24三版测试但未攻破丢掷核心问题，未安装。"
rank: 22
updated: "2026-12-07"
---

# masonmosen

## Facts
- GitHub用户 masonmosen，muse-video-prompt-skill 仓库（github.com/masonmosen/muse-video-prompt-skill）的作者，与此前 dichenxiang 的 muse-video-prompt 是两个不同的包。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d)
- 2026-12-07，用户发来该仓库链接并问「学下这个有没有办法」，针对当时卡住的「破墙出生就换人」问题评估其方法。(window conversation 2026-12-07T11:46:10Z, message:017e7c44-31c6-44fb-bc40-40787129c0e4)
- 该包是给 Muse 内置视频（media.generate_video）写的工作流包，核心方法三件：六段式提示词模板、snapshot 接续（后一段生成时传上一段的 resume_from_snapshot_id，在同一生成上下文里续生）、抽帧验证＋案例卡沉淀。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d)
- 助理评估结论已报用户：snapshot 接续是内置视频独有参数，本项目 gen 通道只有「词＋喂图列表」、没有续生入口，无法照搬；用户当日的五图状态链本质即该思路在本通道的实现，且图4拉丝图把运动中的状态也做成锚，走得更远。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d)
- 其一致性第一招「人物描述逐字复用」加「强锁脸指令」与本项目 2026-12-06 晚 AB 测实证的正文零外观词规则相冲突，搬到紫甲残躯上是回头路。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d)
- 包内自承没有任何提示词技巧能强制锁脸、参考图帮助有限、要锁脸请走 Seedance，与本项目一周实测结论一致，属第三方独立确认但未给出新解法。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d)
- 仓库只克隆到 workspace 里读了文本（~/workspace/study_muse-video-prompt-skill），未装进技能目录、未运行其自带脚本；是否安装待用户决定，助理判断没必要。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d; memory/2026-12-07.md#L401)
- 2026-12-07 13:57，用户再次发来该仓库链接（清单中重复出现两次，实际六个唯一仓库之一），令学习后重新给三版测试。(window conversation 2026-12-07T13:57:05Z, message:670c1192-e6db-4f6d-8cd4-d08fd3da6a7c; memory/2026-12-07.md#L566)
- 本轮取用其三点：强约束要单独成段（埋在长段落里会被模型忽略）、限制清单宁多勿少、每段只写少数节拍别拉长轴；三版都用了，其中第一版把节拍砍到只剩四拍。(window conversation 2026-12-07T14:10:48Z, message:assistant-msg-01a250cb-945d-7048-9443-a4bfa888b366; memory/2026-12-07.md#L566)
- 本轮未安装该仓库为技能；五个新仓库已克隆到 ~/workspace/study_repos/，masonmosen 已有本地副本 ~/workspace/study_muse-video-prompt-skill/。(memory/2026-12-07.md#L566)
- g24 三版测试结果（2026-12-07 14:13）：借来的结构没有攻破核心问题，三版都先举着人耗掉 3 到 5 秒才出手；卡点判定在喂进去的首帧图而非词结构。该评估为助理本轮结论，未经用户确认，不得记为新 canon。(window conversation 2026-12-07T14:13:43Z, message:assistant-msg-01a250da-7408-7968-a598-b2c80dd7ecd0; memory/2026-12-07.md#L566)

## History
- 2026-12-07：用户令学习其 muse-video-prompt-skill 评估对破墙出生换人问题的帮助；助理只读文本后评估，结论为核心 snapshot 接续本通道不可用、人物描述逐字复用与现行零外观词规则冲突，未安装，是否安装待用户决定。
- 2026-12-07 13:57–14:13：用户再次令学习六个仓库并重做三版；助理取用其强约束单独成段、限制清单宁多勿少、每段少数节拍三点，g24a/g24b/g24c 三版均用，但结果仍先举人 3–5 秒才出手，核心问题未破；未安装为技能。

## The relationship
- 用户与 masonmosen 无直接往来证据；用户通过其公开发布的工作流包评估方法，结论为方法论层面在本项目现行做法之后，未采纳。
- 2026-12-07 本轮仅作测试借用（强约束成段、限制清单、少节拍），未转为现行 canon，用户尚未对 g24 结果裁定。

## In common
- AI视频生成提示词工作流：分段生成、抽帧验证、案例卡沉淀、跨段人物场景连贯。

## Open threads
- [ ] 是否安装 masonmosen 的 muse-video-prompt-skill：2026-12-07 用户未表态，助理判断没必要，待用户决定。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d; memory/2026-12-07.md#L401)
- [ ] g24 三版（含借用 masonmosen 方法的第一版）待用户裁定是否保留或换首帧路线。(window conversation 2026-12-07T14:13:43Z, message:assistant-msg-01a250da-7408-7968-a598-b2c80dd7ecd0)

## Strengthening
