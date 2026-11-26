---
title: "World4V2X: A Consistency-driven World Model for Robust V2X Cooperative Perception"
title_zh: World4V2X：一种面向鲁棒 V2X 协同感知的一致性驱动世界模型
authors: "Rui Wang, Shuai Wang, Xiangyi Qin, Ze Yu, Xiaojun Tan"
date: 2026-09-16
pdf: "https://www.ijcai.org/proceedings/2026/0195.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 结合世界模型与V2X通信，提升遮挡及观测退化条件下的协同感知
tldr: 现有V2X协同感知常按单帧处理信息，遇到遮挡或观测退化时难以利用历史场景补偿，导致检测不稳定。World4V2X提出面向V2X协同感知的世界模型框架，通过时空一致性利用历史上下文，并建立空间可观测性建模以区分可靠区域和不确定区域。该方法将预测式环境建模与车联网通信感知结合，旨在提升动态环境下多智能体感知的稳定性与鲁棒性。
source: IJCAI-2026-Accepted
selection_source: topic_research
id: ijcai-2026-195
canonical_id: "work:5e24fd155e2c909b9fd7cfda"
publication_date: 2026-09-16
publication_date_precision: day
publication_date_source: "https://www.ijcai.org/proceedings/2026/1"
publication_date_kind: proceedings
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 620, \"height\": 246}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 3216, \"height\": 2462}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 3216, \"height\": 2462}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 3216, \"height\": 2462}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 3216, \"height\": 2462}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-006.webp\", \"caption\": \"\", \"page\": 6, \"index\": 6, \"width\": 1542, \"height\": 478}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-007.webp\", \"caption\": \"\", \"page\": 6, \"index\": 7, \"width\": 1553, \"height\": 482}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-008.webp\", \"caption\": \"\", \"page\": 6, \"index\": 8, \"width\": 1521, \"height\": 472}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-009.webp\", \"caption\": \"\", \"page\": 6, \"index\": 9, \"width\": 1503, \"height\": 466}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-010.webp\", \"caption\": \"\", \"page\": 7, \"index\": 10, \"width\": 779, \"height\": 274}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-195/fig-011.webp\", \"caption\": \"\", \"page\": 7, \"index\": 11, \"width\": 828, \"height\": 277}]"
motivation: 逐帧式协同感知难以利用历史信息应对遮挡和退化观测，检测结果容易不稳定。
method: 构建面向V2X的世界模型，利用时空一致性及空间可观测性判断信息可靠区域。
result: 框架旨在借助历史上下文补偿局部观测缺失，增强协同感知的稳定性和检测鲁棒性。
conclusion: 世界模型可将动态环境预测能力融入通信协同感知，提升多智能体环境理解。
---

## 摘要
协同感知使智能体能够通过智能体间通信扩展感知能力。然而，现有方法大多仍采用逐帧范式，限制了对动态场景中时空一致性的利用。因此，当观测受到部分遮挡或退化时，这些方法无法利用历史上下文进行补偿，导致感知不稳定、检测精度下降。为应对这些挑战，我们提出 World4V2X，这是首个专为 V2X 协同感知设计的世界模型框架。该方法首先引入空间可观测性建模模块，通过定义空间一致性边界来区分可靠区域与不确定区域，从而实现对多智能体异构观测的空间一致性建模。在此基础上，我们构建了一种一致性引导的世界建模模块。具体而言，时序一致性演化机制利用历史帧与当前帧的特征对场景状态演化进行建模，捕捉环境动态并生成时序一致性置信信息。同时，一致性引导的确定性重建机制利用空间边界和时序置信信息，通过基于扩散的细化实现鲁棒协同感知。在 OPV2V 和 V2XSet 数据集上的大量实验表明，World4V2X 在多种 V2X 场景中均实现了先进的感知性能。

## Abstract
Cooperative perception allows agents to extend perceptual capabilities through inter-agent communication. However, most existing methods still adopt a frame-wise paradigm, which limits the exploitation of spatio-temporal consistency in dynamic scenes. Therefore, when observations are partially occluded or degraded, these methods are unable to leverage historical context for compensation, leading to unstable perception and reduced detection accuracy. To address these challenges, we propose World4V2X, the first world model framework tailored for V2X cooperative perception. The proposed method first introduces a spatial observability modeling module that defines spatial consistency boundaries to distinguish reliable regions from uncertain ones, thereby enabling spatial consistency modeling over multi-agent heterogeneous observations. Building upon this, we construct a consistency-guided world modeling module. Specifically, a temporal consistency evolution mechanism leverages features from historical and current frames to model the state evolution of the scene, capturing environmental dynamics and producing temporal consistency beliefs. Meanwhile, a consistency-guided deterministic reconstruction mechanism exploits spatial boundaries and temporal beliefs to perform diffusion-based refinement for robust cooperative perception. Extensive experiments on the OPV2V and V2XSet datasets demonstrate that World4V2X achieves state-of-the-art perception performance across diverse V2X scenarios.

---

## 论文详细总结（自动生成）

# World4V2X 论文总结

## 1. 核心问题与整体含义

- **研究背景：** V2X 协同感知通过车辆之间共享感知特征，弥补单车视野受限、目标遮挡等问题。但许多现有方法采用逐帧处理：每一帧独立进行特征融合，较少利用连续帧之间的场景变化规律。
- **核心问题：** 当目标受到遮挡、传感器观测退化，或车辆间存在定位误差与通信延迟时，单帧协同感知难以借助历史信息弥补当前观测缺失，可能造成漏检、误检和检测结果波动。
- **论文思路：** 作者将协同感知从“当前帧特征融合”转化为“基于时空一致性的世界状态估计与重建”，提出 World4V2X。它试图结合多车当前观测与历史场景信息，区分可信观测区域和不确定区域，再针对性地细化当前世界表示。

## 2. 方法论：核心思想与技术流程

World4V2X 由**空间可观测性建模（SOM）**和**一致性引导的世界建模（CWM）**构成。CWM 中包含**时序一致性演化（TCE）**和**一致性引导的确定性重建（CDR）**两个环节。

### 2.1 空间可观测性建模（SOM）

- 每个智能体将传感器数据编码为 BEV 特征图 \(X_t^i\)，再由轻量卷积估计空间置信图：
  \[
  C_t^i=\sigma(\varepsilon(X_t^i))
  \]
- 置信图经归一化和缩放后得到可观测性图 \(M_t^i\)，并与特征逐元素相乘，提取较可靠的观测信息：
  \[
  \bar X_t^i=X_t^i\odot M_t^i
  \]
- 同时定义未观测区域图 \(U_t^i=1-M_t^i\)。二者组成空间边界：已观测区域应尽量遵循传感器证据，未观测区域则可更多依赖历史时序信息。论文采用软置信建模，而不是用硬阈值直接丢弃低置信区域。

### 2.2 多智能体融合与世界状态构造

- 智能体通过 V2X 交换特征，并将收到的特征聚合为协同观测 \(\hat X_t^i\)，作为当前时刻的世界表示。
- 为模拟定位误差、通信延迟等带来的不确定性，方法依据扩散式噪声调度构造带噪表示：
  \[
  F_{t,s}^i=\sqrt{\alpha_s}\hat X_t^i+\sqrt{1-\alpha_s}\epsilon,\qquad
  \epsilon\sim\mathcal N(0,I)
  \]
  该表示作为后续重建的起点。

### 2.3 时序一致性演化（TCE）

- TCE 维护历史记忆 \(H_t^i\)，并将上一时刻的记忆、当前协同观测以及上一帧重建结果融合，得到当前时序一致性信念：
  \[
  h_t^i=\Phi(H_{t-1}^i,\hat X_t^i,F_{t-1}^i)
  \]
- \(\Phi\) 被描述为带门控机制的卷积融合网络；随后通过多层空间 GRU 更新历史记忆。
- 设计意图是让历史场景信息提供稳定的时间先验，同时利用当前观测修正历史信息，以减少短时波动和累积漂移。

### 2.4 一致性引导的确定性重建（CDR）

- 条件去噪器根据带噪世界表示、时序信念和扩散步数，分别预测已观测区域与未观测区域的噪声：
  \[
  (\hat\epsilon_{\mathrm{obs}},\hat\epsilon_{\mathrm{occ}})
  =\epsilon_\theta(F_{t,s}^i,h_t^i,s)
  \]
- 再用空间边界融合两类噪声估计：
  \[
  \hat\epsilon_t^i=M_t^i\odot\hat\epsilon_{\mathrm{obs}}
  +U_t^i\odot\hat\epsilon_{\mathrm{occ}}
  \]
  因而，已观测区域由当前观测主导，未观测区域则更多由时序信念引导。
- 方法先估计去噪后的中间表示，再按反向扩散调度逐步更新，最终得到重建世界表示并输入 3D 检测头。
- 论文强调该过程借鉴 DDIM，目标是**确定性地细化已有表示**，而非从零生成场景。实际实验中扩散去噪步数设为 \(S=2\)。

### 2.5 训练目标

- 使用 CenterPoint 风格的 3D 检测损失训练，包括热图分类的 Gaussian focal loss，以及位置偏移、高度、尺寸和方向等回归项的 Smooth-L1 loss。
- 论文称不需要世界表示重建的额外真值监督，而是通过下游检测目标端到端训练，使重建服务于检测任务。

## 3. 实验设计、数据集与对比方法

### 3.1 数据集与任务

- **OPV2V：** 基于 CARLA/OpenCDA 的 V2V 仿真数据集，包含 11,464 帧、73 个场景，官方划分为训练 6,764 帧、验证 1,981 帧、测试 2,719 帧。
- **V2XSet：** 基于 CARLA，包含定位噪声和通信延迟等因素，共 11,447 帧；训练、验证、测试分别为 6,694、1,920、2,833 帧。
- **Benchmark：** 车辆 3D 目标检测，采用 AP@50 和 AP@70，即 IoU 阈值为 0.5 和 0.7 时的平均精度。
- **场景设置：**
  - 同步（sync）：无通信延迟和位姿偏差。
  - 异步（async）：传输延迟设为 200 ms，骨干网络计算延迟设为 10 ms；非自车位姿加入高斯噪声，位置和偏航角噪声参数均设为 0.2。
  - 通信范围为 70 m，最多连接 5 辆车。

### 3.2 对比方法与主要结果

- 对比方法包括单车感知，以及 V2X-ViT、Where2comm、Select2Col、ERMVP、CoST、Confidence-V2X 六种协同感知方法。
- 表中 World4V2X 的结果为：
  - **OPV2V：** sync 下 AP@50/AP@70 为 96.9/92.8；async 下为 95.6/85.3。
  - **V2XSet：** sync 下为 92.1/84.7；async 下为 91.6/78.7。
- 论文报告其在四种数据集—设置组合中均优于表中对比方法。例如，OPV2V sync 下，相比第二高结果，AP@50 高 3.5 个百分点、AP@70 高 3.9 个百分点。

## 4. 资源与算力

- 论文说明模型使用 **NVIDIA A100 GPU** 训练，batch size 为 4，优化器为 Adam，学习率 0.001，权重衰减因子为 0.0001。
- **没有明确报告** GPU 数量、训练时长、显存占用、推理吞吐率或端到端延迟。
- 为控制计算开销，CDR 的去噪步数设为 2；但论文未提供不同去噪步数下的速度—精度对比，也未报告相较基线的额外计算成本。

## 5. 实验数量、充分性与公平性

- **主要对比实验：** 两个数据集分别进行 sync 和 async 测试，共形成 4 个主要评测组合，并在每个组合上报告两种 AP 指标。
- **鲁棒性实验：** 在异步设置下改变位置噪声和旋转噪声水平，并在两个数据集上评估，论文以曲线展示整体趋势；但给出的文本未列明所有噪声档位及其具体数值。
- **消融实验：** 在 V2XSet 上比较完整模型及 3 个变体：移除 SOM、移除 TCE、同时移除 TCE 与 CDR（逐帧融合基线）。
- **定性分析：** 展示弯道场景中的检测结果，以及时序一致性信念热图。
- **充分性判断：** 实验覆盖了两个常用仿真数据集、同步与异步条件、位姿噪声鲁棒性及模块消融，能初步支持方法在这些设置下有效的结论。不过，覆盖范围仍有限：没有真实道路数据评测；通信带宽、丢包、不同车辆数量和更复杂传感器异构性等因素未被系统考察；也缺少运行效率和资源成本的完整评估。
- **公平性判断：** 论文给出了较具体的主要实验设置，包括骨干网络 PointPillars、通信范围、车辆数上限和异步噪声条件，有助于理解比较环境。但正文未充分交代各基线是否使用完全相同的骨干、训练预算和调参流程，也未报告多随机种子或方差，因此无法仅凭文中信息全面核验比较公平性与统计稳定性。

## 6. 主要结论与发现

- 论文的核心结论是：将空间可观测性边界、历史时序信念和扩散式细化结合起来，可以提升 V2X 协同感知在遮挡、噪声和异步条件下的检测表现。
- 消融结果显示，移除 SOM、TCE，或同时移除时序建模与重建模块，性能均有下降，支持各组件具有互补作用。
- 论文还通过噪声实验和可视化结果说明，时序信息可能有助于稳定检测，并为未观测区域提供补偿线索。上述结论主要由仿真数据上的检测指标支持，尚不能直接等同于真实道路部署效果。

## 7. 优点

- **问题定位明确：** 针对逐帧协同感知难以利用历史上下文这一具体不足，提出将时序建模引入 V2X 协同感知。
- **空间与时间约束分工清晰：** SOM 区分可靠观测区和不确定区，TCE 提供历史先验，CDR 再依区域差异进行条件重建，整体设计逻辑较连贯。
- **面向任务设计：** 通过下游检测损失训练重建模块，避免将重建目标与实际检测需求完全割裂。
- **评测维度较丰富：** 除常规检测指标外，还包含同步/异步设置、位姿噪声变化、消融和定性可视化。
- **考虑计算开销：** 将去噪步数控制在 2 步，体现出对协同感知实时性需求的关注，尽管尚缺少实测效率数据。

## 8. 不足与局限

- **真实场景验证不足：** OPV2V 和 V2XSet 均为仿真数据，论文未在真实道路或真实 V2X 通信环境中验证泛化能力。
- **效率证据不完整：** 未报告训练时长、推理延迟、吞吐率、显存、通信开销及相对基线的额外计算量；“少量去噪步数”本身不足以证明满足实时部署要求。
- **实验覆盖仍有限：** 重点是车辆检测，未验证行人、骑行者、占用预测、跟踪或规划等任务；对带宽受限、丢包、更多智能体及多种异构传感器组合的分析也不足。
- **方法细节仍有待澄清：** 论文称重建是确定性的扩散式细化，但同时描述了高斯噪声注入；训练和推理中噪声采样、确定性保证及异常情况下的处理细节，现有文本没有充分展开。
- **时序状态管理的适用性未充分检验：** TCE 依赖历史记忆和前一帧重建结果，但对长时间运行中的误差累积、车辆进出通信范围、通信中断及场景突变的稳定性缺少专项实验。
- **统计与基线公平性信息有限：** 未报告多次运行的均值、方差或显著性检验；各基线是否使用完全一致的训练配置与调参预算也未充分说明。因此，领先结果有参考价值，但其稳定性和可复现性还需要更多证据。

（完）
