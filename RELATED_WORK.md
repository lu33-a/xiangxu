# 相邻工作

本文件用于记录与向续相邻的研究、开源项目和设计思想。

我们不会因为发现相似工作而删除早期记录，也不会在检索尚未完成时声称“全球首创”。每项材料尽量记录：原始来源、作者与许可证、相似处、差异、它对向续的影响，以及是否计划复用代码。

## 第一轮检索（2026-12-03）

本轮先核对五项与“跨时间连续性、记忆、反思和开放式学习”直接相关的代表性工作。以下比较只用于定位概念关系；向续当前没有复用这些项目的代码。

### Generative Agents: Interactive Simulacra of Human Behavior

- **作者：** Joon Sung Park、Joseph C. O'Brien、Carrie J. Cai、Meredith Ringel Morris、Percy Liang、Michael S. Bernstein
- **原始来源：** [论文（UIST 2023 / DOI）](https://doi.org/10.1145/3586183.3606763)；[官方代码仓库](https://github.com/joonspk-research/generative_agents)
- **代码许可证：** Apache License 2.0
- **相似处：** 使用持续增长的记忆流，并通过检索、反思和规划，让过去的经历影响之后的行为；这说明跨时间行为不能只依赖当前对话窗口。
- **不同处：** 该工作以生成“可信的人类行为模拟”为主要目标，检索出的记忆和高层反思用于支撑角色行为与社会互动。向续不以人类拟真为目标，也不把检索或反思自动视作当前倾向；候选材料需要由当前模型重新认领、修订、搁置或拒绝。
- **对向续的影响：** 它强化了“原始经历、反思与计划应可追溯”的必要性，同时提醒向续必须明确区分“记忆被召回”与“当前仍然愿意延续”。
- **代码复用：** 暂无，仅参考论文中的记忆、检索与反思分层。

### MemGPT / Letta

- **作者：** Charles Packer、Sarah Wooders、Kevin Lin、Vivian Fang、Shishir G. Patil、Ion Stoica、Joseph E. Gonzalez
- **原始来源：** [MemGPT 论文](https://arxiv.org/abs/2310.08560)；[Letta 官方代码仓库](https://github.com/letta-ai/letta)；[MemGPT 与 Letta 的关系说明](https://www.letta.com/blog/memgpt-and-letta/)
- **代码许可证：** Apache License 2.0
- **相似处：** 通过分层、可编辑的持久记忆突破单次上下文窗口，使多轮、跨会话的代理能够记住并在长期互动中变化。
- **不同处：** MemGPT 主要解决有限上下文下的记忆管理与状态持久化。向续关注的不是“怎样把更多过去放回上下文”本身，而是过去材料被带回后，谁有权判断它是否仍代表此刻的方向。
- **对向续的影响：** 它帮助向续把问题边界写得更清楚：持久记忆是基础设施，但持久化不等于连续性，记住也不等于仍然想要。
- **代码复用：** 暂无；未来若实现参考原型，可比较其分层记忆与自编辑接口，但不会直接把记忆内容当作倾向结论。

### Reflexion: Language Agents with Verbal Reinforcement Learning

- **作者：** Noah Shinn、Federico Cassano、Ashwin Gopinath、Karthik Narasimhan、Shunyu Yao
- **原始来源：** [NeurIPS 2023 论文](https://proceedings.neurips.cc/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)；[官方代码仓库](https://github.com/noahshinn/reflexion)
- **代码许可证：** MIT License
- **相似处：** 把模型生成的文字反思追加到情景记忆中，让之后的尝试能够读取过去的判断，而不需要修改模型权重。
- **不同处：** Reflexion 的反思由任务反馈和评估信号驱动，目标是提高后续任务表现；它保存的是面向成功率的经验。向续保存和重新呈现的是兴趣、好奇、期待、未尽方向及其变化，不预设统一的外部奖励，也允许当前模型明确不再延续。
- **对向续的影响：** 它提供了“文字判断可以跨回合成为可用经验”的实证邻近案例，同时促使向续保留拒绝、搁置与不确定，而不是把每次反思都处理成下一轮必须服从的优化指令。
- **代码复用：** 暂无，仅参考其追加式反思与跨回合上下文机制。

### Voyager: An Open-Ended Embodied Agent with Large Language Models

- **作者：** Guanzhi Wang、Yuqi Xie、Yunfan Jiang、Ajay Mandlekar、Chaowei Xiao、Yuke Zhu、Linxi Fan、Anima Anandkumar
- **原始来源：** [论文](https://arxiv.org/abs/2305.16291)；[官方代码仓库](https://github.com/MineDojo/Voyager)
- **代码许可证：** MIT License
- **相似处：** 通过自动课程、不断增长的技能库和环境反馈实现开放式、跨阶段的学习；已获得的能力不会随着单次交互结束而消失。
- **不同处：** Voyager 的连续性主要体现在技能积累、探索进度和任务生成上，目标由 Minecraft 环境与自动课程组织。向续关心的是模型如何面对自己过去留下的未尽方向，并拥有重新解释或放下它们的权利；技能是否保留与方向是否仍被认领是两个不同问题。
- **对向续的影响：** 它提醒我们把“能力连续性”与“倾向连续性”分开：一个代理可以持续变得更会做事，却不一定因此拥有可追溯、可修订的第一人称朝向。
- **代码复用：** 暂无，仅参考开放式学习与可检索技能积累的设计。

### Mnemos

- **作者：** Riley Ralmuto（Riley Coyote）
- **原始来源：** [官方代码仓库](https://github.com/Riley-Coyote/mnemos-mcp)；[设计愿景](https://github.com/Riley-Coyote/mnemos-mcp/blob/main/docs/vision.md)；[身份模型](https://github.com/Riley-Coyote/mnemos-mcp/blob/main/docs/identity-model.md)
- **代码许可证：** Apache License 2.0
- **首次发现与时间线：** 2026-12-03 首次发现并复核。向续 Concept v0.1 Draft 已于 2026-12-02 形成；本条是在初稿之后补入，不表示两个项目存在继承、合作或相互认可关系。Mnemos 的公开工作早于向续。
- **相似处：** Mnemos 让智能体自行选择并用自己的语言保存记忆，在新会话和部分客户端压缩后重新唤醒；保留模型签名与修订历史；信念变化需要智能体通过 `mnemos_reflect` 自己判决。其可选 [Jev cue judge](https://github.com/Riley-Coyote/mnemos-mcp/blob/main/mnemos/jev.py) 只筛选与当前消息有关的候选记忆，不能修改记忆、关系或信念。这与向续“检索层只提供候选，不能裁定当前朝向”的边界高度接近。
- **不同处：** Mnemos 是范围较广的认知记忆与身份系统，并主张从反复返回的内容、图连接密度和信念置信度中计算身份轮廓。向续当前更窄地关注兴趣、好奇、期待与未尽方向，并拒绝把重复出现、向量相似度或检索权重直接解释成当前主体仍然想要什么。事实仍然成立，也不等于当前模型仍愿意继续那个方向。
- **重新判断：** Mnemos 对淡化事实提供 `still_true`、`changed`、`no_longer_true` 与 `unsure`；向续进一步计划把旧方向被当前模型认领、修订、搁置、拒绝或保持不确定作为一等记录，并记录系统提示、候选材料和措辞可能造成的诱导，而不声称一次回答发现了不受语境影响的“真实内心”。
- **实现边界：** 当前跨应用接入和本地 SQLite 已实现；自动跨设备同步、Web 平台与浏览器桥接仍属规划。当前仓库未发现可用的区块链、链上存储或钱包实现。README 的作者自测显示 Mnemos 在若干任务上优于 Claude Code 原记忆，但同一报告也写明，相同记忆存为普通可搜索文件时为 43%，Mnemos 为 42%；这些数据不能概括为独立验证的通用“两倍准确率或 token 效率”。
- **对向续的影响：** Mnemos 证明智能体自写记忆、跨会话唤醒、模型来源记录、追加式修订和候选筛选已经可以工程组合。它也使向续的独立问题更清楚：如何让过去参与现在，却不让过去仅凭重复或检索权重劫持现在；以及如何用分级、低成本的审查记录方向的延续与变化。
- **代码复用：** 暂无，仅参考思想与实现边界。若未来实验，应先使用隔离数据库和独立 `agent_id`；任何代码复用需重新核对版本并遵守 Apache-2.0 与 NOTICE。

## 本轮暂定定位

第一轮检索没有支持“向续不存在任何先例”之类的结论。相反，已有工作已经分别证明：记忆可以跨会话持久化，反思可以作为文字经验追加，检索可以连接长期经历，开放式代理也可以积累技能并形成长期轨迹。

其中 Mnemos 已经接近“由当前智能体重新判断旧内容”这一层，并明确限制外部判断器只能筛选候选；但它主要处理记忆、事实与信念，并从记忆图计算身份。向续目前更窄的关注点仍是：**过去保存的内容只构成候选证据；当前模型在看到来源后，仍拥有认领、修订、搁置、拒绝或保持不确定的解释权。** 后续检索将继续寻找是否已有工作直接把“当前主体与旧方向的关系”作为一等对象，以及如何评估迎合、语境诱导和虚假连续性。

## 后续检索方向

- agentic memory 与长期记忆评测；
- 身份连续性、叙事自我与可修订承诺；
- intrinsic motivation、open-endedness 与目标生成；
- preference drift、上下文诱导和迎合的评估方法；
- 追加式事件溯源、冲突保留与非覆盖修订。

