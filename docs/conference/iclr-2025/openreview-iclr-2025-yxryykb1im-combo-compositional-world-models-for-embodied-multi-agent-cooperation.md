---
title: "COMBO: Compositional World Models for Embodied Multi-Agent Cooperation"
title_zh: COMBO：面向具身多智能体协作的组合式世界模型
authors: "Hongxin Zhang, Zeyuan Wang, Qiushi Lyu, Zheyuan Zhang, Sunli Chen, Tianmin Shu, Behzad Dariush, Kwonjoon Lee, Yilun Du, Chuang Gan"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/7d03c6bf9f07acb4038eea96c63db52d-Paper-Conference.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 从局部第一人称观测学习组合式世界模型，模拟多智能体行动结果以支持规划。
tldr: 分散式具身智能体仅凭各自的第一人称局部视角协作时，难以恢复整体状态并预判联合行动结果。COMBO先利用生成模型从部分视觉观测估计世界状态，再学习组合式世界模型，以模拟不同数量智能体采取多种动作后的环境演化。该方法针对部分可观测下的多智能体规划问题，将状态估计与动作条件预测结合，为具身协作中的预测和决策提供了专门建模框架。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-yxryykb1im
canonical_id: "work:60d9f78ef4ab10dd88712db9"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/7d03c6bf9f07acb4038eea96c63db52d-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/7d03c6bf9f07acb4038eea96c63db52d-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-001.webp\", \"caption\": \"\", \"page\": 9, \"index\": 1, \"width\": 690, \"height\": 230}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-002.webp\", \"caption\": \"\", \"page\": 9, \"index\": 2, \"width\": 690, \"height\": 230}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-003.webp\", \"caption\": \"\", \"page\": 9, \"index\": 3, \"width\": 690, \"height\": 230}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-004.webp\", \"caption\": \"\", \"page\": 9, \"index\": 4, \"width\": 600, \"height\": 200}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-005.webp\", \"caption\": \"\", \"page\": 9, \"index\": 5, \"width\": 600, \"height\": 200}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-006.webp\", \"caption\": \"\", \"page\": 9, \"index\": 6, \"width\": 600, \"height\": 200}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-007.webp\", \"caption\": \"\", \"page\": 19, \"index\": 7, \"width\": 1004, \"height\": 1000}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-008.webp\", \"caption\": \"\", \"page\": 23, \"index\": 8, \"width\": 438, \"height\": 420}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-009.webp\", \"caption\": \"\", \"page\": 23, \"index\": 9, \"width\": 437, \"height\": 421}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-010.webp\", \"caption\": \"\", \"page\": 23, \"index\": 10, \"width\": 437, \"height\": 420}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-011.webp\", \"caption\": \"\", \"page\": 23, \"index\": 11, \"width\": 438, \"height\": 418}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-012.webp\", \"caption\": \"\", \"page\": 23, \"index\": 12, \"width\": 437, \"height\": 418}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-013.webp\", \"caption\": \"\", \"page\": 23, \"index\": 13, \"width\": 437, \"height\": 418}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-014.webp\", \"caption\": \"\", \"page\": 23, \"index\": 14, \"width\": 689, \"height\": 481}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-yxryykb1im/fig-015.webp\", \"caption\": \"\", \"page\": 24, \"index\": 15, \"width\": 2371, \"height\": 829}]"
motivation: 分散具身智能体仅有局部视角，难以估计整体状态并预测协同行动结果。
method: 先用生成模型估计全局状态，再训练可按多个智能体动作组合预测的世界模型。
result: 该框架面向部分可观测协作场景模拟多种联合行动，为规划提供预测依据。
conclusion: 组合式世界模型能够支持具身多智能体在局部观测下进行协作规划。
---

## 摘要
本文研究具身多智能体协作问题：在该问题中，分散的智能体只能通过对世界的自我中心视角进行观察，并必须据此协同合作。为了在这一场景中有效规划，与在单智能体场景中学习世界动态不同，我们必须仅凭对世界的局部自我中心视觉观测，模拟由任意数量智能体的动作所决定的世界动态。为解决这一部分可观测性问题，我们首先训练生成模型，根据局部自我中心观测估计整体世界状态。为准确模拟该世界状态下的多组动作，我们进一步提出学习一种用于多智能体协作的组合式世界模型：通过分解多个智能体天然可组合的联合动作，并以组合方式生成以世界状态为条件的视频。借助这一组合式世界模型，并结合用于推断其他智能体动作的视觉语言模型，我们可以通过树搜索过程整合这些模块，从而实现在线协作规划。我们在包含 2 至 4 个智能体的三个具有挑战性的基准上评估了所提出的方法。结果表明，我们的组合式世界模型效果良好；该框架使具身智能体能够在各种任务中与不同智能体以及任意数量的智能体高效协作，展现出所提方法良好的应用前景。更多视频请见 https://umass-embodied-agi.github.io/COMBO

## Abstract
In this paper, we investigate the problem of embodied multi-agent cooperation, where decentralized agents must cooperate given only egocentric views of the world. To effectively plan in this setting, in contrast to learning world dynamics in a single-agent scenario, we must simulate world dynamics conditioned on an arbitrary number of agents' actions given only partial egocentric visual observations of the world. To address this issue of partial observability, we first train generative models to estimate the overall world state given partial egocentric observations. To enable accurate simulation of multiple sets of actions on this world state, we then propose to learn a compositional world model for multi-agent cooperation by factorizing the naturally composable joint actions of multiple agents and compositionally generating the video conditioned on the world state. By leveraging this compositional world model, in combination with Vision Language Models to infer the actions of other agents, we can use a tree search procedure to integrate these modules and facilitate online cooperative planning. We evaluate our methods on three challenging benchmarks with 2-4 agents. The results show our compositional world model is effective and the framework enables the embodied agents to cooperate efficiently with different agents across various tasks and an arbitrary number of agents, showing the promising future of our proposed methods. More videos can be found at https://umass-embodied-agi.github.io/COMBO

---

## 论文详细总结（自动生成）

# 论文总结：COMBO——面向具身多智能体协作的组合式世界模型

## 1. 核心问题与整体含义

- **研究问题**：多个具身智能体需要仅凭各自的第一人称、局部视觉观测协作完成任务。由于每个智能体看到的只是环境的一部分，它们既难以掌握整体世界状态，也难以预测多个智能体同时采取行动后环境会如何变化。
- **研究动机**：单智能体世界模型通常只需预测单个动作对环境的影响；多智能体协作则要求模型能够处理由多个智能体组成的联合动作，并支持对不同协作方案进行预测和比较。若无法可靠模拟联合行动，长期规划就容易失误。
- **整体思路**：论文提出 **COMBO**，将局部观测恢复、联合动作模拟和在线规划结合起来：先估计整体世界状态，再用组合式世界模型预测不同联合动作的后果，最后借助视觉语言模型和树搜索选择行动。
- **重要边界**：论文所说的“任意数量智能体”，主要来自按智能体动作进行组合的建模思路；实验中实际测试的是 **2—4 个智能体**，并非对任意规模均做了验证。

## 2. 方法论：核心思想、技术细节与流程

### 2.1 从局部观测估计整体世界状态

1. 收集多个智能体的局部 RGB-D 观测，并据此重建部分点云。
2. 将点云转换为统一的俯视正交图像，按照时间顺序叠加不同视角的信息。
3. 由于环境动态变化，这一表示可能不完整、存在噪声；论文使用图像扩散模型对其进行补全和修复，作为后续规划使用的世界状态。

这使规划不再直接基于某个智能体不完整的第一人称画面，而是基于模型估计的整体场景表示。

### 2.2 组合式世界模型

论文将当前世界状态视为视频的初始帧，将智能体动作转成文本条件，并通过视频扩散模型生成未来状态。关键在于将联合动作拆分为每个智能体各自的动作条件：

- 假设联合动作是 \(a=(a_1,\ldots,a_n)\)，模型分别计算当前状态与每个 \(a_i\) 对应的扩散得分。
- 然后将这些得分组合，形成对联合动作的预测。概念上，联合得分由无条件得分与各动作条件带来的得分增量组成：
  \[
  \hat{\epsilon}
  =
  \epsilon_{\text{base}}
  +
  \sum_i
  \bigl(\epsilon_{\theta}(\cdot\mid x_0,a_i)-\epsilon_{\text{base}}\bigr).
  \]
  推理时还使用引导权重调节文本动作条件的影响。
- 训练采用两个阶段：先用单个智能体动作训练基础条件视频扩散模型，再用多个智能体的联合动作对模型进行微调，学习组合生成。

**Agent-Dependent Loss Scaling（智能体相关损失缩放）**是作者提出的辅助技术：根据智能体的可达区域，对与其动作相关的图像区域赋予更高损失权重，引导模型重点学习相应区域的变化。论文给出的简单实现示例是：若智能体位于图像上半部，就提高该区域像素的损失权重。

### 2.3 规划模块与搜索流程

COMBO 使用微调后的 LLaVA-1.5-7B 实现三个规划子模块：

- **Action Proposer（动作提议器）**：根据当前估计状态和任务目标，提出若干个本智能体可能采取的动作。
- **Intent Tracker（意图跟踪器）**：利用最近若干步的状态历史，推断其他智能体可能采取的动作。
- **Outcome Evaluator（结果评估器）**：根据预测状态及任务目标，对候选结果进行启发式评分。

规划时，系统将本智能体的候选动作与其他智能体的预测动作组成联合动作，由组合式世界模型生成下一状态，再由结果评估器排序。算法保留评分较高的计划分支，继续向前展开；执行一步后重新规划，以适应环境和其他智能体行为的变化。论文默认设置为每步 **3 个动作提议、3 个计划分支、3 步展开深度**。

考虑到生成模型可能产生不合理画面，进而被评估器“钻空子”，论文还加入了异常分数处理：如果新生成状态的评分相对上一状态出现可疑的大幅改善，则沿用上一状态的默认评分。

## 3. 实验设计：场景、Benchmark 与对比方法

### 3.1 主要任务与数据

论文在 ThreeDWorld 仿真平台构建两个主要协作任务，并评估一个改编任务：

- **TDW-Game**：3—4 个智能体协作处理随机摆放的拼图块，根据视觉线索将其放入正确拼图框。动作包括等待、拾取和放置。
- **TDW-Cook**：2 个智能体协作处理食材，根据随机生成的食谱完成菜品；需要传递、切割和摆放食材，且只有一个砧板，因而需要协调。
- **2D-FetchQ**：改编自协作寻宝任务，两名智能体需要配合按住按钮、开启房间并获取宝物；论文将其改为视觉观测和高层动作设置。

TDW 任务中智能体接收 **336×336 的 egocentric RGB-D 观测**。作者为训练世界模型收集了约 **107,000 条 TDW-Game 视频**和 **50,000 条 TDW-Cook 视频**；规划子模块的数据来自随机化环境和脚本规划器生成的示例。

### 3.2 对比方法与评测指标

- **主要对比方法**：Recurrent World Models、MAPPO、CoELA、LLaVA，以及可访问真实环境状态和其他智能体策略的 Shared Belief Cooperator。
- **评测指标**：任务成功率、成功回合的平均步数；任务有最大步数限制，超时则判定失败。
- **重要评测结果**：
  - TDW-Game 中，COMBO 与两类合作策略配合时，成功率均为 **1.00**，平均约 **17.4—17.5 步**。
  - TDW-Cook 中，成功率为 **0.90 和 1.00**，平均约 **22.8—22.9 步**。
  - 在 TDW-Game 与 TDW-Cook 的主要对比中，COMBO 总体优于普通 LLaVA 和不带 Intent Tracker 的 COMBO；但拥有 oracle 环境状态与合作方策略的 Shared Belief Cooperator 在部分平均步数指标上仍更好。
  - 在 2D-FetchQ 上，COMBO 的成功率为 **81.3%**，高于表中 BC-single（21.1%）、BC-GAIL（27.2%）和 Co-GAIL（53.3%）。
- **补充评估**：作者还报告了世界模型视频生成的人工评估、树搜索预算消融、不同智能体数量下的测试，以及真实人机协作小规模试验。

## 4. 资源与算力

论文给出了较具体的训练资源配置：

- **组合式视频世界模型**：第一阶段训练 50,000 步，batch size 为 384，使用 **192 张 V100 GPU，约 1 天**；第二阶段微调 25,000 步，batch size 为 120，使用 **120 张 V100 GPU，约 1 天**。
- **状态补全与超分辨率扩散模型**：各训练 60,000 步，batch size 为 288，使用 **24 张 V100 GPU，约 1 天**。
- **规划子模块**：LLaVA-1.5-7B 使用 LoRA 微调，每个模块训练 1 个 epoch，batch size 为 144，使用 **18 张 V100 GPU，约 3 小时**。
- 论文还报告了单独训练较简单监督模型的资源，但主要方法的训练资源已经相当可观。作者指出，推理阶段需要多次调用大型生成模型和 VLM，导致速度较慢；文中没有给出完整的单步推理延迟或部署吞吐量数据。

## 5. 实验数量与充分性、客观性和公平性

### 5.1 实验覆盖情况

从论文报告看，实验主要包括：

- **3 类任务场景**：TDW-Game、TDW-Cook 和 2D-FetchQ。
- **主要基准评测**：TDW 任务通常报告两个合作方策略，每项约 **20 个回合**；2D-FetchQ 使用 **60 个回放评估回合**。
- **消融与机制分析**：比较有无 Intent Tracker、有无 Agent-Dependent Loss Scaling，以及不同世界模型对生成质量和规划结果的影响。
- **计算预算实验**：改变动作提议数、搜索分支数和 rollout 深度，观察成功率和步数变化。
- **智能体数量泛化**：在 TDW-Game 中，以 4 智能体训练后测试 3、2 智能体设置。
- **真实场景试验**：人和 XArm 机器人共同完成拼图任务，共 **5 次试验**，成功 **4 次**，成功试验平均 **8.4 步**。

因此，实验不仅有总体性能对比，也覆盖了关键模块、搜索预算、智能体数量和初步真实机器人验证。

### 5.2 充分性与公平性判断

- **优点**：实验有多个任务、合作方策略和消融设置；部分基线使用了与 COMBO 相近的数据训练。作者也展示了世界模型生成质量与规划表现之间的关联，而非只报告最终任务分数。
- **样本规模有限**：TDW 的主要评估回合数较少，真实机器人仅 5 次，且正文未充分展示多随机种子、置信区间或显著性检验。因此，性能差异的统计稳定性难以充分判断。
- **基线条件不完全一致**：CoELA 使用 oracle 视觉感知；Shared Belief Cooperator 可访问 oracle 世界状态和其他智能体策略，因此它更像是信息条件更强的参照上界，而不是同条件基线。MAPPO、循环世界模型、LLaVA 等方法的模型假设和训练方式也不同。
- **人工视频评估的主观性**：生成质量评估依赖人工判断，所给样本规模有限；论文提供了结果，但评估者人数、标注流程和一致性等细节有限。
- **泛化结论需谨慎**：模型在 2—3 智能体设置上的测试展示了有价值的泛化迹象，但整体实验仍局限于特定模拟任务和有限合作方行为，不能据此认定已实现一般意义上的任意规模或任意策略泛化。

## 6. 主要结论与发现

- 组合式世界模型可以利用每个智能体的动作条件，生成对联合动作后果的预测；相较于直接使用常规视频模型，作者报告其在多智能体动作模拟上更准确。
- 基于扩散模型估计整体状态、由 VLM 推断其他智能体意图、再通过树搜索比较计划，能够提高所测任务中的协作成功率或减少完成步数。
- 消融结果表明，**Intent Tracker** 对协作规划有帮助；**Agent-Dependent Loss Scaling** 也能改善世界模型生成质量及下游规划表现。
- 增加动作提议、计划分支和搜索深度通常能改善规划结果，但也意味着更高的计算成本。
- 论文展示了从 4 智能体训练向 2、3 智能体测试的迁移，以及一个小规模真实人机协作案例；这些结果支持方法的可行性，但尚不足以证明其在更广泛真实环境中的可靠性。

## 7. 方法与实验的优点

- **针对性强**：明确处理多智能体场景中的两个关键难点——局部观测下的整体状态估计，以及联合动作对环境的影响建模。
- **利用动作的组合结构**：不必为每一种智能体数量和联合动作都单独构建完全独立的模型，而是尝试组合个体动作条件，具有扩展思路上的优势。
- **规划模块分工明确**：动作提议、意图跟踪、结果评估和世界模型各自承担不同功能，并由树搜索整合，便于定位错误来源和做模块消融。
- **不仅评测任务成功率**：还检查世界模型视频质量、搜索预算影响、智能体数量变化，并给出失败案例分析。
- **报告了训练细节与失败模式**：包括视频生成中的矛盾动作、动作误解等问题，以及相当具体的 GPU 训练资源，增强了方法描述的可追溯性。
- **提供真实场景初步验证**：人机拼图任务表明该框架不只停留在仿真评测，但这一验证规模仍较小。

## 8. 不足与局限

- **世界模型仍会产生明显错误**：论文报告多智能体条件下仍有一定比例的预测失败，主要问题包括画面质量差、扩散引导造成相互矛盾的动作，以及模型未正确理解动作文本。基于这些预测进行规划可能导致错误决策。
- **世界状态估计依赖信息整合和生成式补全**：多视角观测的汇总、俯视图构建和扩散补全可能引入遗漏或虚构内容；真实环境中遮挡、视角误差和对象变化会进一步放大此类风险。
- **推理成本较高、响应速度有限**：多轮树搜索需要反复调用视频扩散模型和 VLM。论文承认这会限制其在要求快速响应的场景中的实用性。
- **基准与合作行为覆盖有限**：主要环境是结构化的桌面任务，动作集合和对象类别较受限；Intent Tracker 对训练中未见行为的适应性虽有迹象，但更复杂、变化更大的合作策略仍是开放问题。
- **“任意智能体数量”的实证支持有限**：方法通过动作分解具备组合性，但实验规模仅覆盖 2—4 个智能体，也没有验证大规模团队中的计算、预测和协调效果。
- **真实机器人证据较弱**：真实实验只有 5 次试验，且真实世界中的物理参数、感知误差和长期执行可靠性尚未得到系统测试。
- **对比结果存在条件差异**：部分基线拥有 oracle 信息，另一些方法在模型、数据和决策机制上与 COMBO 不同；因此，虽然实验提供了有意义的相对表现，但不宜把所有结果视为严格同条件下的全面比较。
- **仍依赖启发式评分与异常处理**：Outcome Evaluator 的估分和防止模型“钻空子”的分数回退规则都可能影响搜索结果，评估器偏差也可能被搜索过程放大。

（完）
