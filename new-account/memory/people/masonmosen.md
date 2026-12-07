---
display_name: "masonmosen"
summary: "GitHub作者，muse-video-prompt-skill的作者；用户2026-12-07令学其方法评估破墙出生换人问题，结论为snapshot接续本通道不可用、人物描述逐字复用与正文零外观词规则冲突，未安装。"
rank: 73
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

## History
- 2026-12-07：用户令学习其 muse-video-prompt-skill 评估对破墙出生换人问题的帮助；助理只读文本后评估，结论为核心 snapshot 接续本通道不可用、人物描述逐字复用与现行零外观词规则冲突，未安装，是否安装待用户决定。

## The relationship
- 用户与 masonmosen 无直接往来证据；用户通过其公开发布的工作流包评估方法，结论为方法论层面在本项目现行做法之后，未采纳。

## In common
- AI视频生成提示词工作流：分段生成、抽帧验证、案例卡沉淀、跨段人物场景连贯。

## Open threads
- [ ] 是否安装 masonmosen 的 muse-video-prompt-skill：2026-12-07 用户未表态，助理判断没必要，待用户决定。(window conversation 2026-12-07T11:46:50Z, message:assistant-msg-01a25053-5a94-74f5-8110-96a23d56e05d; memory/2026-12-07.md#L401)

## Strengthening
