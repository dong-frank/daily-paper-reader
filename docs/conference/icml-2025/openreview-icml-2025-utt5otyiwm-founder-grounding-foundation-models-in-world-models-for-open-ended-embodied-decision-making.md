---
title: "FOUNDER: Grounding Foundation Models in World Models for Open-Ended Embodied Decision Making"
title_zh: FOUNDER：将基础模型锚定于世界模型，以实现开放式具身决策
authors: "Yucen Wang, Rui Yu, Shenghua Wan, Le Gan, De-Chuan Zhan"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/wang25ee/wang25ee.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 将基础模型表征映射到世界模型状态空间以支持具身决策
tldr: 开放式具身任务往往难以依赖固定奖励和预设策略完成，基础模型的通用知识与环境动态建模能力也难以直接结合。FOUNDER学习映射函数，将外部观察中的基础模型表征落到世界模型状态空间，以推断智能体的物理状态。随后，智能体在模型想象的轨迹中学习目标条件策略，并利用映射后的任务作为目标状态。该框架支持无奖励的开放式任务求解，体现了预测模型连接感知、任务理解与行动规划的作用。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-utt5otyiwm
canonical_id: "work:73921b165bfcba7df93b2092"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/wang25ee/wang25ee.pdf"
official_link: "https://proceedings.mlr.press/v267/wang25ee.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 369, \"height\": 369}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-007.webp\", \"caption\": \"\", \"page\": 6, \"index\": 7, \"width\": 405, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 405, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 405, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-010.webp\", \"caption\": \"\", \"page\": 6, \"index\": 10, \"width\": 406, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-011.webp\", \"caption\": \"\", \"page\": 6, \"index\": 11, \"width\": 406, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-012.webp\", \"caption\": \"\", \"page\": 6, \"index\": 12, \"width\": 406, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-013.webp\", \"caption\": \"\", \"page\": 7, \"index\": 13, \"width\": 1350, \"height\": 548}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 1351, \"height\": 548}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 1350, \"height\": 548}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 1350, \"height\": 548}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 1350, \"height\": 548}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-018.webp\", \"caption\": \"\", \"page\": 12, \"index\": 18, \"width\": 2262, \"height\": 914}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-019.webp\", \"caption\": \"\", \"page\": 18, \"index\": 19, \"width\": 1441, \"height\": 881}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-020.webp\", \"caption\": \"\", \"page\": 18, \"index\": 20, \"width\": 1441, \"height\": 881}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-021.webp\", \"caption\": \"\", \"page\": 18, \"index\": 21, \"width\": 1441, \"height\": 881}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-022.webp\", \"caption\": \"\", \"page\": 18, \"index\": 22, \"width\": 1441, \"height\": 1012}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-023.webp\", \"caption\": \"\", \"page\": 18, \"index\": 23, \"width\": 1441, \"height\": 1012}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-utt5otyiwm/fig-024.webp\", \"caption\": \"\", \"page\": 18, \"index\": 24, \"width\": 1441, \"height\": 1012}]"
motivation: 基础模型虽具备任务泛化知识，但需要环境动态模型来支撑开放式具身决策。
method: 学习表征映射，将外部观察对应到世界模型状态，并通过想象训练目标条件策略。
result: 该框架支持无奖励的开放式任务求解，并利用预测轨迹开展具身行为学习。
conclusion: 将基础模型知识与世界模型结合，可提升智能体在开放环境中的任务泛化能力。
---

## 摘要
基础模型（FMs）与世界模型（WMs）在不同层次的任务泛化方面各具优势。本文提出 FOUNDER 框架，将基础模型中蕴含的可泛化知识与世界模型的动态建模能力相结合，从而在无需奖励信号的情况下实现具身环境中的开放式任务求解。我们学习一个映射函数，将基础模型的表征锚定到世界模型的状态空间中，从而根据外部观测有效推断智能体在世界模拟器中的物理状态。在行为学习过程中，该映射使我们能够通过想象学习目标条件策略，并将映射得到的任务作为目标状态。我们利用预测的目标状态时间距离作为信息丰富的奖励信号。FOUNDER 在多种多任务离线视觉控制基准上展现出优越性能，尤其擅长捕捉由文本或视频指定任务的深层语义；在观测复杂或存在领域差异、以往方法难以应对的场景中，表现尤为突出。实验结果还验证了所学习奖励函数与真实奖励的一致性。项目网站：https://sites.google.com/view/founder-rl。

## Abstract
Foundation Models (FMs) and World Models (WMs) offer complementary strengths in task generalization at different levels. In this work, we propose FOUNDER, a framework that integrates the generalizable knowledge embedded in FMs with the dynamic modeling capabilities of WMs to enable open-ended task solving in embodied environments in a reward-free manner. We learn a mapping function that grounds FM representations in the WM state space, effectively inferring the agent's physical states in the world simulator from external observations. This mapping enables the learning of a goal-conditioned policy through imagination during behavior learning, with the mapped task serving as the goal state. Our method leverages the predicted temporal distance to the goal state as an informative reward signal. FOUNDER demonstrates superior performance on various multi-task offline visual control benchmarks, excelling in capturing the deep-level semantics of tasks specified by text or videos, particularly in scenarios involving complex observations or domain gaps where prior methods struggle. The consistency of our learned reward function with the ground-truth reward is also empirically validated. Our project website is https://sites.google.com/view/founder-rl.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究问题**：如何让具身智能体在没有任务奖励和任务标签的离线数据条件下，完成由自然语言或视频指定的开放式任务？
- **研究背景**：
  - 基础模型（FM）擅长理解语言、视频等多模态信息，拥有较强的通用语义知识，但其表征通常不直接对应具体环境中的可执行状态。
  - 世界模型（WM）能够学习环境动态、模拟状态转移并支持想象式策略学习，但通常需要奖励函数来定义具体任务。
  - 两者的能力互补，却难以直接衔接：FM 提供的“任务含义”与 WM 中可用于控制的“环境状态”并不天然处于同一空间。
- **论文的整体思路**：提出 FOUNDER，将 FM 的任务表征映射到 WM 的状态空间，再把映射结果作为目标状态；智能体在 WM 中通过想象训练目标条件策略，并用预测的时间距离构造奖励。这样，任务无需预先配备人工奖励，也可以转化为可学习的控制目标。

## 2. 方法论

### 2.1 预训练世界模型

- 使用 DreamerV3 风格的 RSSM 世界模型，从离线的图像—动作轨迹中学习环境表示和动态。
- WM 状态由确定性状态与随机状态组成，编码器根据历史观测和动作得到潜在状态，转移模型预测后续状态，解码器重建观测。
- 训练目标是最大化离线数据的证据下界（ELBO）。由于数据不含任务奖励，预训练阶段不学习奖励模型。

### 2.2 将 FM 表征映射到 WM 状态

- 对离线轨迹中的连续观测片段（短视频）使用视频语言模型 InternVideo2 得到表征 \(e_t\)，同时用 WM 对对应历史观测与动作编码，得到状态 \(z_t\)。由此构造 FM 表征与 WM 状态的配对数据。
- 学习映射分布 \(Q_\psi(\hat z_t\mid e_t)\)，将 FM 表征映射为 WM 状态。训练包含两类约束：
  1. **状态分布对齐**：让映射状态分布与对应时刻的 WM 状态分布接近，以 KL 散度作为约束。
  2. **表征重建**：从映射状态重建原始 FM 表征，降低映射过程中丢失语义信息的风险。
- 对下游任务提示（文本或视频）提取 FM 表征 \(e_g\)，再经映射得到目标状态 \(z_g\)。这一步试图把“任务描述”落到目标环境中具有物理含义、可用于控制的状态上。

### 2.3 时间距离奖励与策略学习

- 训练时间距离预测器 \(D_\theta(z_i,z_j)\)，预测两个 WM 状态之间所需的时间步数，并将距离归一化。正样本来自同一轨迹中相隔一定步数的状态对；负样本来自不同轨迹，目标距离设为最大值。
- 在 WM 中进行想象式轨迹展开，将每个想象状态到任务目标状态的预测时间距离转化为奖励：
  \[
  r(z_t,z_g)=-D_\theta(z_t,z_g)
  \]
- 使用 Dreamer 风格的 Actor–Critic 学习目标条件策略。智能体据此逐步缩短到目标状态的预测时间距离。
- 作者认为，直接用余弦相似度或表征距离容易让策略只模仿目标的视觉表象，产生奖励投机；时间距离能提供更强的动态和任务完成信息。

## 3. 实验设计

### 3.1 环境与任务

- **DeepMind Control Suite（DMC）**：Cheetah、Walker、Stickman、Quadruped 等运动控制环境，任务包括 Stand、Walk、Run、Flip。
- **Franka Kitchen**：Light、Slide、Microwave、Burner、Kettle 等操作任务。
- **Minecraft / MineDojo**：Hunt Cow、Shear Sheep、Chop Trees、Milk Cow、Hunt Sheep 五项任务，观测复杂、指令和交互更具开放性。
- **任务提示形式**：DMC 和 Kitchen 中既有文本任务，也有视频任务；视频实验包括不同视角、不同身体形态，以及真实世界视频提示。

### 3.2 数据与 benchmark

- 使用无奖励的离线图像—动作数据训练 WM 和策略。DMC 与 Kitchen 数据主要沿用 GenRL 数据集，包含 Plan2Explore 探索轨迹以及特定任务 RL 智能体训练缓冲区；Quadruped 数据由作者另行收集。Minecraft 数据采用类似策略收集。
- 数据规模约为：DMC 各域 180 万至 250 万观测、Kitchen 360 万、Minecraft 340 万观测。
- 主要 benchmark 包括：
  - **归一化任务得分**：相对于专家策略与随机策略归一化。
  - **任务成功率**：Minecraft 使用成功率评估。
  - **奖励一致性**：将伪奖励与真实奖励比较，报告相关性、Regret、Precision、Recall 和 F1。
  - **跨域视频任务表现**：测试不同身体形态、不同视角或真实视频作为提示时的任务迁移效果。

### 3.3 对比方法

- **GenRL**：使用逐步视频序列匹配连接基础模型与世界模型。
- **WM-CLIP**：学习从 WM 状态到 FM 表征的映射，并在 FM 空间中用相似度作为奖励。
- **GenRL-TempD**：在 GenRL 框架中使用时间距离奖励。
- **FOUNDER w/o TempD**：保留 FOUNDER 映射和策略框架，但以余弦相似度替代时间距离奖励。
- **MineCLIP-IQL**：Minecraft 上使用 MineCLIP 产生奖励、再以 IQL 学策略的基线。
- 附录还比较了 **TD3** 和 **HILP** 等模型无关离线 RL 方法。

## 4. 资源与算力

- 论文说明所有实验在 **一块 RTX 3090 GPU** 上进行；未报告多 GPU 训练或集群算力。
- 预训练阶段约需：
  - FOUNDER：约 **3 天**；
  - GenRL：约 **5 天**；
  - HILP：约 **30 小时**。
- 下游行为学习：
  - DMC/Kitchen 中，GenRL 和 FOUNDER 每个任务最多进行约 **50K 梯度更新**，耗时均低于 **5 小时**；
  - Minecraft 下游学习为 **100K 步**；
  - TD3 单任务从头训练约需 **500K 梯度更新、7 小时**。
- 论文称 FOUNDER 相比 GenRL 的预训练开销较低，主要原因是避免了 GenRL 中较昂贵的序列到序列生成式建模。

## 5. 实验数量与充分性

- 实验覆盖面较广，主要包括：
  - DMC 与 Kitchen 的 **19 个文本任务**；
  - **12 个跨身体形态视频任务**；
  - Kitchen 的 **4 个跨视角任务**和 DMC 的 **5 个跨视角任务**；
  - **5 个真实世界视频提示任务**；
  - **7 个 DMC 任务**上的奖励一致性评估；
  - Minecraft 的 **5 个任务**；
  - 另有 Cheetah 与 Kitchen 上 **8 个任务**的模型无关基线比较。
- 论文还设置了时间距离消融（FOUNDER w/o TempD）、GenRL-TempD 对照、奖励一致性评估和训练效率比较，能够区分“映射框架”的作用与“时间距离奖励”的作用。
- 结果通常来自多个随机种子：主表为 6 个种子，跨域实验多为 4 个种子，Minecraft 为 3 个种子。整体上，实验广度较好，但部分实验的种子数不多，Minecraft 尤其如此。
- **公平性方面**：主要模型基线使用相同的 VLM，且大体遵循相近的预训练和行为学习预算，具有一定可比性。但数据集含有来自特定任务训练缓冲区的轨迹，虽然训练过程不使用奖励或任务标签，这些数据仍可能包含接近目标行为的示例；因此，“无奖励”不等于“无任务相关经验”。不同方法的结构和训练流程也并不完全相同，不能将所有性能差距都归因于单一模块。

## 6. 主要结论与发现

- FOUNDER 在 DMC 和 Kitchen 的 19 个文本任务中总体表现最佳，综合归一化得分为 **0.81**，高于 GenRL 的 **0.60**、WM-CLIP 的 **0.57** 和 GenRL-TempD 的 **0.59**。
- 在跨身体形态视频任务中，FOUNDER 在 12 项任务中的 **11 项表现最好**；在跨视角场景中，多数任务也优于或不逊于基线。
- Minecraft 上，FOUNDER 在 5 项任务中有 3 项达到或超过 MineCLIP-IQL 基线，并在多项任务上优于 GenRL。
- 时间距离奖励对动态任务尤其重要：仅用相似度奖励时，策略可能看似模仿“跑步”或“行走”的姿态，却停留在原地，出现奖励投机；加入时间距离后，伪奖励与真实表现的变化趋势更一致。
- 在奖励一致性评估中，FOUNDER 的平均相关性为 **0.54**、Regret 为 **0.07**，并取得 **1.0 的 Precision**；但其 Recall 和 F1 并非所有方法中最高，WM-CLIP 的平均 F1 更高。这说明 FOUNDER 的伪奖励较少把低质量行为误判为高质量行为，但不一定能找出所有高质量行为。

## 7. 优点

- **明确解决跨表征落地问题**：不是直接把 FM 相似度当作奖励，而是将 FM 任务表征映射到包含环境动态信息的 WM 状态空间。
- **将语义理解转化为可控制目标**：映射后的目标状态可直接用于目标条件强化学习，形成“理解任务—建立目标—学习行为”的完整链路。
- **时间距离奖励有明确的动态含义**：相较于单纯的视觉相似度，它更能区分“做出相似姿态”和“实际完成运动任务”。
- **实验覆盖多样**：不仅测试常规文本任务，还包含跨身体形态、跨视角、真实视频和复杂 Minecraft 任务。
- **有机制分析和消融**：对照 FOUNDER w/o TempD 与 GenRL-TempD，有助于说明性能提升来自整体架构，而非仅仅来自替换奖励形式。
- **资源开销相对 GenRL 更低**：论文报告其预训练约需 3 天，而 GenRL 约需 5 天。

## 8. 不足与局限

- **受离线数据覆盖范围限制**：作者明确指出，提示中涉及但离线数据未覆盖的状态或行为，可能无法被映射到合适的 WM 目标；方法性能也受数据质量和行为覆盖上限约束。
- **映射依赖目标环境数据**：方法需要先针对环境训练 WM 和映射函数，并非完全零样本地直接迁移到任意新环境。
- **开放式任务能力仍有边界**：实验主要集中于较短时程任务。长程任务分解、持续记忆和复杂推理尚未充分解决，论文也将其作为未来方向。
- **WM 误差与奖励投机风险仍存在**：策略在想象轨迹中优化，若世界模型的转移预测不准确，行为学习可能利用模型漏洞。实验中没有采用 MOPO 式的不确定性惩罚。
- **任务与数据可能存在经验重叠**：离线数据中包含特定任务训练缓冲区，虽然没有显式奖励标签，但这些轨迹可能提供了与评测任务相关的行为先验；这会影响对“纯开放式泛化”的解读。
- **评测规模和统计强度有限**：部分实验只有 3–4 个种子，环境和任务规模仍有限；论文未展示真实机器人上的闭环部署结果。
- **奖励评估并非全面领先**：FOUNDER 在相关性、Regret 和 Precision 上表现突出，但 Recall/F1 并非最佳，说明其奖励估计仍可能漏掉部分成功轨迹。
- **不同领域的可迁移性仍需进一步验证**：实验虽包含 Minecraft 和真实视频提示，但主要结论仍建立在有限数量的模拟环境与任务上，尚不足以证明对广泛现实具身场景的普遍适用性。

（完）
