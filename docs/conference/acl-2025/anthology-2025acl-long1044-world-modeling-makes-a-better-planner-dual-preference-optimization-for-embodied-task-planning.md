---
title: "World Modeling Makes a Better Planner: Dual Preference Optimization for Embodied Task Planning"
title_zh: 世界建模造就更优规划器：面向具身任务规划的双重偏好优化
authors: "Siyin Wang, Zhaoye Fei, Qinyuan Cheng, Shiduo Zhang, Panpan Cai, Jinlan Fu, Xipeng Qiu (邱锡鹏)"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.1044.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 联合学习环境状态预测与动作选择，以改进具身任务规划
tldr: 视觉语言模型用于具身任务规划时，常难以处理动作依赖关系与执行效率；仅优化动作选择或直接调用预训练世界模型，也未充分利用学习环境动态对规划的帮助。本文提出双偏好优化框架，通过偏好学习联合优化状态预测和动作选择，并自动收集轨迹及逐步偏好数据。该方法让模型在规划时更好地理解环境变化，推动世界建模与具身行动决策的协同学习。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.1044
canonical_id: "work:9e5461f72fd50e412d87fd03"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 693, \"height\": 857}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 1645, \"height\": 1233}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 789, \"height\": 591}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 589, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 461, \"height\": 461}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 791, \"height\": 448}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 351, \"height\": 351}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 350, \"height\": 351}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 587, \"height\": 525}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 877, \"height\": 287}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 460, \"height\": 461}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 644, \"height\": 273}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-016.webp\", \"caption\": \"\", \"page\": 14, \"index\": 16, \"width\": 1008, \"height\": 1023}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-017.webp\", \"caption\": \"\", \"page\": 14, \"index\": 17, \"width\": 772, \"height\": 1024}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-018.webp\", \"caption\": \"\", \"page\": 14, \"index\": 18, \"width\": 868, \"height\": 882}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-019.webp\", \"caption\": \"\", \"page\": 14, \"index\": 19, \"width\": 1201, \"height\": 1683}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-020.webp\", \"caption\": \"\", \"page\": 18, \"index\": 20, \"width\": 1500, \"height\": 970}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-021.webp\", \"caption\": \"\", \"page\": 18, \"index\": 21, \"width\": 1500, \"height\": 970}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-022.webp\", \"caption\": \"\", \"page\": 19, \"index\": 22, \"width\": 1500, \"height\": 1270}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1044/fig-023.webp\", \"caption\": \"\", \"page\": 19, \"index\": 23, \"width\": 1500, \"height\": 970}]"
motivation: 具身规划模型常忽略环境动态学习，因而难以处理任务依赖并提升行动效率。
method: 提出双偏好优化，通过偏好学习联合训练状态预测与动作选择。
result: 框架利用自动收集的轨迹和逐步偏好数据，增强模型对环境动态的理解。
conclusion: 将世界建模与动作选择联合优化，有助于提升视觉语言模型的具身规划能力。
---

## 摘要
大型视觉语言模型（LVLM）的最新进展展现出其在具身任务规划方面的潜力，但在依赖约束和效率等基本挑战上仍表现不佳。现有方法要么只优化动作选择，要么在推理过程中直接利用预训练模型作为世界模型，忽视了通过学习建模世界来增强规划能力的益处。我们提出双重偏好优化（D²PO），这是一种新的学习框架，通过偏好学习联合优化状态预测与动作选择，使 LVLM 能够理解环境动态，从而实现更优规划。为在无需人工标注的情况下自动收集轨迹和逐步偏好数据，我们引入一种树搜索机制，通过试错进行广泛探索。在 VoTa-Bench 上的大量实验表明，将基于 D²PO 的方法应用于 Qwen2-VL（7B）、LLaVA-1.6（7B）和 LLaMA-3.2（11B）时，其表现显著优于现有方法和 GPT-4o，在实现更高任务成功率的同时，执行路径也更加高效。

## Abstract
Recent advances in large vision-language models (LVLMs) have shown promise for embodied task planning, yet they struggle with fundamental challenges like dependency constraints and efficiency. Existing approaches either solely optimize action selection or directly leverage pre-trained models as world models during inference, overlooking the benefits of learning to model the world as a way to enhance planning capabilities. We propose Dual Preference Optimization (D 2 PO), a new learning framework that jointly optimizes state prediction and action selection through preference learning, enabling LVLMs to understand environment dynamics for better planning. To automatically collect trajectories and stepwise preference data without human annotation, we introduce a tree search mechanism for extensive exploration via trial-and-error. Extensive experiments on VoTa-Bench demonstrate that our D 2 PO-based method significantly outperforms existing methods and GPT-4o when applied to Qwen2-VL (7B), LLaVA-1.6 (7B), and LLaMA-3.2 (11B), achieving superior task success rates with more efficient execution paths.

---

## 论文详细总结（自动生成）

# 论文总结：World Modeling Makes a Better Planner

## 1. 核心问题与整体含义

- **研究问题：** 视觉语言模型（LVLM）用于具身任务规划时，往往只根据当前视觉观察和任务目标选择动作，却没有充分掌握动作会如何改变环境。这使模型容易犯两类错误：
  - **依赖关系错误：** 未满足前置条件便执行动作，例如尚未找到或拿起物体就尝试放置。
  - **低效规划：** 重复执行不必要的动作，或行动顺序不合理。
- **研究动机：** 以往方法主要优化“当前该做什么”，而较少让模型学习“执行动作后环境会变成什么样”。另一些方法虽在推理时调用世界模型辅助规划，但没有在训练阶段把世界建模能力内化到模型中。
- **整体思路：** 作者提出，学习预测环境状态变化本身可以帮助模型规划。因此，他们让同一个模型同时学习**动作选择**和**状态预测**，通过对两类任务进行联合偏好优化，使模型不仅能选动作，也能理解动作后果。

## 2. 方法论

### 2.1 双重偏好优化（D²PO）

- D²PO 建立在直接偏好优化（DPO）之上，针对两项能力分别构造“偏好答案”和“非偏好答案”：
  1. **动作选择：** 给定任务目标、历史动作和视觉观察，偏好正确的推理—动作输出，抑制不合适的备选动作。
  2. **状态预测：** 给定当前状态和一个动作，偏好该动作实际导致的后续状态描述，抑制其他备选状态描述。
- 两项损失分别记为 \(L_{\text{action}}\) 和 \(L_{\text{state}}\)，均采用 DPO 式目标：提高模型对偏好样本相对于参考模型的概率，同时降低其对非偏好样本的相对概率。总损失为：

  \[
  L_{\text{total}} = L_{\text{action}} + \lambda L_{\text{state}}
  \]

  其中，\(\lambda\) 用于平衡动作选择与状态预测；论文实验中设为 1。
- 状态以自然语言描述表示，涵盖物体属性、空间关系和智能体状态等信息。训练时模型接收图像作为状态输入，并生成文字状态描述。

### 2.2 基于逐步树搜索的数据收集

- 作者设计了一个与模拟环境交互的树搜索流程，自动收集成功轨迹以及逐步偏好数据：
  1. **动作采样与评估：** 基础策略模型在每个状态生成多个候选动作。候选动作由 GPT-4o 评估其对目标的推进程度，并由环境判断是否可执行。
  2. **混合打分：** 将过程奖励和环境可执行性分数归一化后等权组合：
     \[
     r_{\text{total}} = \alpha r_{\text{proc}} + (1-\alpha)r_{\text{env}}, \quad \alpha=0.5
     \]
  3. **逐层扩展：** 采用广度优先方式扩展达到阈值的候选动作，执行动作并获得环境反馈；论文附录报告每个状态采样 5 个候选动作、最大搜索深度为 25，筛选阈值为 3.75。
  4. **回溯构造偏好对：** 找到目标状态后回溯成功轨迹。轨迹中的动作或动作后状态作为偏好样本，同一步的其他候选动作及其对应状态作为非偏好样本。
- 数据收集并非完全不借助外部判断器：它不需要人工逐条标注，但使用 GPT-4o 对动作过程进行评分，也使用模拟环境反馈判断动作能否执行。

### 2.3 训练流程与实现

- 论文使用**先监督微调（SFT）、再偏好优化**的训练流程：
  - SFT：3 个 epoch，学习率 \(3\times10^{-5}\)，batch size 为 32。
  - D²PO：1 个 epoch，学习率 \(5\times10^{-7}\)，batch size 为 32。
  - 训练数据约为 **4.5K 条 SFT 样本和 15K 条偏好样本**。
- 主要设置使用全参数微调；评估时最大步数为 25，温度为 0。
- DPO 对照组使用相同训练设置，但只优化动作选择，不使用状态预测偏好目标。

## 3. 实验设计

### 3.1 数据集与 benchmark

- 论文提出 **VoTa-Bench**，在 LoTa-Bench 基础上构建，并使用 AI2-THOR 模拟环境及 ALFRED 相关任务数据。
- 与原有设置相比，VoTa-Bench 的主要特点是：
  - 将第一人称视觉观察作为初始输入及每步执行后的反馈，要求模型根据图像进行规划。
  - 使用开放式动作生成，而非仅在预设可执行动作中通过 logits 选取动作。
  - 纳入未见过的环境布局以测试泛化能力。
- 测试集包含 **549 个 seen 场景样本**和 **646 个 unseen 场景样本**，覆盖 108 种物体、120 个场景。任务分为六类：检查与开灯、取放、堆叠与放置、清洁与放置、加热与放置、冷却与放置。
- 任务以闭环方式执行：模型每一步只规划下一个动作，环境返回执行结果和更新后的视觉观察，直至模型完成任务或达到 25 步上限。

### 3.2 对比方法与指标

- **对比方法：**
  - 多种模型的零样本表现，以及 5-shot In-Context Learning（ICL）。
  - SFT：仅用收集到的数据进行监督微调。
  - DPO：仅优化动作选择偏好。
  - D²PO：联合优化动作选择和状态预测偏好。
- **评估模型：** 包括 GPT-4o、GPT-4o-mini、Gemini-1.5-Pro、Qwen2-VL-72B、LLaVA-1.6-34B 等零样本基线，以及 Qwen2-VL-7B、LLaVA-1.6-7B、LLaMA-3.2-Vision-11B 等训练模型。
- **指标：**
  - **成功率（SR）：** 最终环境状态是否满足任务条件。
  - **路径长度加权成功率（PL）：** 在成功率基础上惩罚超过专家轨迹长度的执行路径，综合衡量成功与效率。

## 4. 资源与算力

- **未明确报告** GPU 型号、GPU 数量、显存、训练耗时或数据收集耗时，因此无法据文中信息准确估算训练算力成本。
- 论文仅说明计算使用了复旦大学的 **CFFF 计算平台**，没有给出具体硬件配置。
- 数据收集使用 Qwen2-VL-7B 作为策略模型，并使用 GPT-4o 作为过程奖励模型；后者会产生额外的模型调用和计算成本。作者也将这种依赖列为数据收集扩展性的局限。

## 5. 实验数量与充分性、公平性

### 5.1 实验覆盖范围

论文报告了多类实验与分析，主要包括：

- **主实验：** 在 seen 场景上比较多个基座模型的零样本、ICL、SFT、DPO 和 D²PO 表现，并按六类任务分别报告 SR、PL。
- **泛化实验：** 在 unseen 场景上比较 SFT、DPO、D²PO 等方法。
- **数据规模分析：** 改变训练数据规模，考察成功率变化。
- **模型规模分析：** 比较不同参数规模模型上的方法表现。
- **世界建模形式分析：** 比较动作条件状态预测与目标导向状态想象。
- **错误分析与案例研究：** 对依赖错误、可供性错误、低效错误进行统计，并展示依赖处理和行动效率案例。

因此，实验并非只有单一主结果，而是包含主比较、泛化、规模分析、建模方式分析及定性案例等多个维度。不过论文没有给出一个统一的“实验组数”统计；从报告内容看，可概括为**多模型、多方法、多场景的系统比较，加若干专项分析**。

### 5.2 充分性与公平性判断

- **较充分之处：** 同时评估成功率与路径效率，并引入未见场景测试；DPO 对照组与 D²PO 训练设置基本一致，有助于判断增加状态预测偏好是否带来收益。
- **仍需谨慎之处：**
  - 数据收集使用 GPT-4o 作为过程奖励模型，而 GPT-4o 同时也是重要比较对象；虽然模型在该 benchmark 上的直接表现低于训练后的模型，但监督信号仍受到 GPT-4o 判断能力和偏好的影响。
  - 论文提出 D²PO 的效用，但从所提供内容看，未报告多个随机种子、置信区间或显著性检验，因此结果的统计稳定性难以判断。
  - 基线模型、模型规模与训练方式并不完全一致；例如零样本商业模型与经过 SFT、偏好优化的开源模型之间，比较反映的是整体系统表现，不完全是单一算法因素的控制实验。
  - 论文报告了数据规模和模型规模分析，但具体设置覆盖有限；同时，较大数据规模下 D²PO 表现并非单调上升，提示数据质量和分布可能影响结果。

## 6. 主要结论与发现

- 在 VoTa-Bench 的 seen 和 unseen 场景中，D²PO 整体优于仅优化动作选择的 DPO，说明加入状态预测偏好与规划性能提升相关。
- 在 seen 测试中，Qwen2-VL-7B 的 D²PO 总体 SR 为 **58.11**、PL 为 **53.33**；对应 SFT 为 **44.63**、**40.33**。论文报告，Qwen2-VL-7B 的 D²PO 也超过 GPT-4o 的总体 SR（14.39）及 GPT-4o + ICL（23.50）。
- 在 unseen 测试中，三个训练模型的 D²PO 总体 SR、PL 均高于各自的 SFT 基线；与 DPO 相比，论文报告跨模型的平均相对提升约为 **7.17% SR** 和 **8.58% PL**。
- 作者的错误分析显示，D²PO 相比 SFT 减少了依赖错误（212→141）、可供性错误（144→128）和低效错误（141→78）。这为成功率和效率提升提供了较具体的行为层面解释。
- 在动作条件与目标导向的世界建模分析中，动作条件预测在 seen 场景表现较好，而目标导向预测在 unseen 场景显示出更强泛化，提示明确动作监督与跨场景灵活性之间可能存在权衡。

## 7. 优点

- **将世界建模纳入训练目标：** 不只是把世界模型作为推理时的外部工具，而是通过状态预测偏好直接训练模型理解动作后果。
- **优化目标与任务需求紧密对应：** 动作选择处理“做什么”，状态预测处理“做完会怎样”，二者结合有助于改善依赖关系和行动顺序。
- **逐步偏好数据构造较有针对性：** 树搜索让模型在环境中探索成功及失败分支，能够为动作和状态预测提供同一步的对照样本，而非只依赖专家成功轨迹。
- **同时关注成功率与效率：** SR 和 PL 分别考察任务完成及路径长度，较单一成功率更能体现具身规划对效率的要求。
- **加入未见场景评估和错误类型分析：** 有助于检验方法是否只记住训练场景，并观察性能变化对应的具体错误模式。

## 8. 不足与局限

- **模拟到现实的差距：** 训练和评估均在 AI2-THOR 中进行，真实环境中的感知噪声、执行误差、物体变化和安全约束尚未验证。
- **依赖 GPT-4o 进行数据评估：** 自动收集减少了人工标注需求，但仍依赖外部强模型打分，带来计算成本，也可能把评估器偏差传入训练数据。
- **算力与成本信息不足：** 没有报告 GPU 资源、训练时间和 GPT-4o 调用规模，难以复现成本或评估实际部署门槛。
- **benchmark 范围有限：** 主要是室内家居模拟环境和六类预设任务，尚不能据此推断在更开放的机器人任务、真实设备或长时序复杂任务上的效果。
- **结果稳健性信息有限：** 文中所提供内容未显示多随机种子、误差条或显著性检验，部分提升的统计可靠性仍有待进一步验证。
- **规模扩大不保证持续收益：** 数据规模分析显示 D²PO 性能可能在增长后趋于平台或略有下降，说明更多偏好样本不必然带来更好泛化，数据多样性和质量仍是关键。

（完）
