---
title: Navigation World Models
title_zh: 导航世界模型
authors: "Bar, Amir, Zhou, Gaoyue, Tran, Danny, Darrell, Trevor, LeCun, Yann"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Bar_Navigation_World_Models_CVPR_2025_paper.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 依据导航动作预测未来观测，并通过模拟未来规划轨迹
tldr: 固定导航策略难以灵活适应不同目标和规划约束，具身智能体需要预测行动后可能出现的环境状态。本文提出导航世界模型，根据过去观测和导航动作生成未来视觉观测，并使用条件扩散变换器学习复杂环境动态。智能体可模拟候选轨迹并评估其是否抵达目标，在熟悉环境中从零规划路径，还能在规划时纳入变化约束。该方法直接把环境预测用于具身导航决策。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-bar-navigation-world-models-cvpr-2025-paper
canonical_id: "work:9d305ba51738b110fdc5c31c"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1401, \"height\": 885}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 525, \"height\": 850}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 1870, \"height\": 366}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 2266, \"height\": 700}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 1132, \"height\": 862}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 2084, \"height\": 450}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1662, \"height\": 329}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-008.webp\", \"caption\": \"\", \"page\": 8, \"index\": 8, \"width\": 1316, \"height\": 443}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper/fig-009.webp\", \"caption\": \"\", \"page\": 8, \"index\": 9, \"width\": 1548, \"height\": 555}]"
motivation: 固定行为的导航策略难以根据目标和约束灵活生成新的行动轨迹。
method: 训练条件扩散变换器，根据历史视觉观测与导航动作生成未来观测并模拟路径。
result: 模型支持从零规划导航轨迹，并能在规划过程中动态纳入约束条件。
conclusion: 通过模拟未来视觉结果，世界模型能够为具身导航提供灵活的目标导向规划。
---

## 摘要
导航是具备视觉运动能力的智能体的一项基本技能。我们提出导航世界模型（Navigation World Model，NWM），这是一种可控视频生成模型，能够根据过去的观测和导航动作预测未来的视觉观测。为捕捉复杂的环境动态，NWM采用条件扩散Transformer（Conditional Diffusion Transformer，CDiT）架构，在由人类和机器人智能体的多样化第一人称视角视频组成的数据集上训练，并扩展至10亿参数。在熟悉的环境中，NWM可以通过模拟导航轨迹并评估其是否能够实现预期目标来规划轨迹。不同于行为固定的监督式导航策略，NWM能够在规划过程中动态纳入约束。实验表明，NWM既能从头规划轨迹，也能对外部策略采样得到的轨迹进行排序，从而展现出良好的效果。此外，NWM还可利用所学到的视觉先验，根据单张输入图像在陌生环境中构想轨迹，使其成为下一代导航系统中灵活而强大的工具。

## Abstract
Navigation is a fundamental skill of agents with visual-motor capabilities. We introduce a Navigation World Model (NWM), a controllable video generation model that predicts future visual observations based on past observations and navigation actions. To capture complex environment dynamics, NWM employs a Conditional Diffusion Transformer (CDiT), trained on a diverse collection of egocentric videos of both human and robotic agents, and scaled up to 1 billion parameters. In familiar environments, NWM can plan navigation trajectories by simulating them and evaluating whether they achieve the desired goal. Unlike supervised navigation policies with fixed behavior, NWM can dynamically incorporate constraints during planning. Experiments demonstrate its effectiveness in planning trajectories from scratch or by ranking trajectories sampled from an external policy. Furthermore, NWM leverages its learned visual priors to imagine trajectories in unfamiliar environments from a single input image, making it a flexible and powerful tool for next-generation navigation systems.

---

## 论文详细总结（自动生成）

# 《Navigation World Models》论文总结

## 1. 核心问题与整体含义

- **研究问题：**如何让视觉导航智能体不只执行训练好的固定策略，而是能够预测不同动作可能带来的未来观测，并据此灵活规划路线。
- **研究动机：**现有监督式导航策略通常学习相对固定的行为，面对“禁止左转”等新约束时不易调整；同时，策略本身也难以在困难情形下通过增加搜索计算来改进决策。
- **核心思路：**把导航建模为“预测未来并评估行动”的过程。模型根据当前及历史图像和导航动作生成未来画面，再判断生成的轨迹是否接近目标、是否满足约束。
- **整体意义：**论文将视频生成、世界模型与视觉导航规划结合起来，尝试让一个跨环境、跨具身主体训练的模型既能模拟行动结果，也能直接服务于导航决策。

## 2. 方法论

### 2.1 导航世界模型

- 模型输入包括过去的视觉观测、导航动作，以及时间位移信息；输出是未来观测的视觉潜变量。
- 图像先经预训练 VAE 编码到压缩潜空间，预测结果可通过 VAE 解码回图像。
- 导航动作主要包含平面移动与偏航旋转，即移动分量 \(u\) 和旋转角 \(\omega\)。论文还引入时间位移 \(k\)，以指定向未来或过去预测多少时间。
- 训练时根据轨迹中多个时间点之间的相对位移估计累计动作；时间位移范围可达约 \(\pm16\) 秒。对于没有动作标注的视频，可以省略显式动作条件，只使用时间位移。

### 2.2 条件扩散 Transformer（CDiT）

- NWM 使用扩散模型预测未来潜变量：训练时向目标潜变量加入不同程度的高斯噪声，模型学习在历史观测、动作及扩散时间步条件下还原目标。
- 模型采用**时间自回归**方式生成未来观测，即预测一步后将结果反馈，继续预测后续帧。
- CDiT 的关键结构是：目标帧内部使用自注意力；目标帧再通过交叉注意力读取历史帧的信息。相较于对全部上下文 token 做完整自注意力的标准 DiT，这种设计减少了上下文计算开销。
- 动作、时间位移与扩散时间步分别编码后合并，通过 AdaLN 等机制调制网络。论文指出，CDiT 对上下文长度的计算复杂度近似线性，并报告其在相同参数规模下相较标准 DiT 更高效。

### 2.3 基于模型的轨迹规划与排序

- 给定起始观测和目标图像，规划器搜索一串候选动作，并让 NWM 自回归模拟相应的未来轨迹。
- 轨迹评分主要依据预测末帧与目标图像之间的感知相似度；论文采用 LPIPS 等感知指标。目标是找到预测终点更接近目标、同时满足状态和动作约束的轨迹。
- 约束可作用于动作或状态，例如限制转向顺序，或排除不安全区域。论文以较大的惩罚处理违反约束的轨迹。
- 搜索使用交叉熵方法（CEM）进行迭代优化。除了从头规划，NWM 还可评估外部策略生成的候选轨迹：本文使用 NoMaD 采样轨迹，再按 NWM 预测的终点表现进行排序。

## 3. 实验设计：数据集、场景与对比方法

### 3.1 数据集与评测场景

- **机器人导航训练数据：**SCAND、TartanDrive、RECON、HuRoN。它们覆盖社交导航、越野驾驶、开放环境导航和社会交互等场景；数据中可利用机器人位置与朝向信息估计相对导航动作。
- **无标注视频：**Ego4D。论文在这一数据中不使用明确导航动作，仅利用时间位移信息训练。
- **已知环境评测：**主要使用 RECON 验证未来观测预测，并在多个域内数据集上评估导航性能。
- **未知环境评测：**使用 GO Stanford（文中亦称 Go Stanford）考察加入 Ego4D 后的泛化表现，并展示从单张图像出发生成想象轨迹的案例。

### 3.2 评测指标与对比方法

- **轨迹与导航：**绝对轨迹误差（ATE）和相对位姿误差（RPE），用于衡量轨迹准确性与位姿一致性。
- **观测预测：**LPIPS、DreamSim、PSNR；视频生成质量还报告 FID、FVD。
- **对比方法：**
  - DIAMOND：扩散式世界模型，论文将其作为视频预测与生成质量的对照。
  - GNM、NoMaD：目标条件视觉导航方法；NoMaD 也作为外部轨迹生成策略，与 NWM 组合进行候选轨迹排序。
  - 标准 DiT：用于分析 CDiT 架构与计算效率。
- 导航规划实验还包括 NWM 单独规划、NWM 对 NoMaD 轨迹排序，以及多种规划约束设置。

## 4. 资源与算力

- 默认主模型为 **CDiT-XL，约 10 亿参数**，使用 4 帧上下文；训练设置中还报告了总 batch size 1024、每个样本训练多个目标帧后形成的最终 batch size 4096，以及 AdamW 优化器和 \(8\times10^{-5}\) 学习率。
- 论文明确报告 XL 模型使用 **8 台 H100 机器，每台 8 张 GPU，即共 64 张 H100** 训练。
- **训练时长未在所提供内容中明确说明**，也未提供足以复现总训练成本的完整算力消耗数据。
- 作者报告 CDiT 相较标准 DiT 可显著降低计算量；不同比较设置下，文中分别提到在大模型预测中 FLOPs 更低，以及同参数量时约快 4 倍。具体数值依赖比较设置，不能简单视作所有配置下均有同一倍数。

## 5. 实验数量与充分性

- 论文包含多类实验，整体可归纳为：
  1. **架构与训练消融：**模型规模及 CDiT/DiT 对比、每个样本的目标帧数量（1–4）、上下文帧数（1–4）、动作与时间条件的作用。
  2. **未来观测预测：**在 RECON 上比较不同预测时长与不同采样帧率下的表现，并与 DIAMOND 对比。
  3. **视频生成质量：**比较 NWM 与 DIAMOND 的 FVD。
  4. **导航规划：**评估 NWM 独立规划，并对照 GNM、NoMaD。
  5. **约束规划：**测试三类动作约束。
  6. **外部策略轨迹排序：**比较 NoMaD 原始结果与 NWM 对 16 或 32 条候选轨迹进行排序后的结果。
  7. **未知环境泛化：**比较仅用域内数据与额外加入 Ego4D 无标注视频的效果，并同时考察 GO Stanford 与 RECON。
- **充分性评价：**实验覆盖架构、预测、规划、约束、排序和泛化等多个环节，能够初步支撑论文的核心主张；但从给定内容看，主要量化结果集中在少数环境与数据集，真实部署、安全性和跨环境泛化的系统性测试仍有限。
- **公平性与解释边界：**
  - 论文提供了多种指标和多个基线，但不同方法的训练数据、模型目标与生成分辨率并不完全相同，因此不能把所有差异都归因于模型架构。
  - 规划方法的效果也会受到候选轨迹数量、搜索预算及感知评分方式影响；所给内容没有完整列出所有预算与实现细节，复现和严格横向比较仍需结合附录。
  - 未知环境结果体现了一个重要权衡：加入 Ego4D 后，GO Stanford 的预测指标有所改善，但 RECON 指标变差，说明无标注数据带来的收益并非在所有环境中都一致。

## 6. 主要结论与发现

- NWM 能根据历史观测和导航动作生成未来视觉观测，并将这种预测能力用于路径规划与候选轨迹评估。
- 在 RECON 的未来预测实验中，NWM 相较 DIAMOND 获得更好的预测表现；论文报告 16 秒、4 FPS 视频生成的 FVD 为 **200.969**，DIAMOND 为 **762.734**（该指标通常越低越好）。
- 在目标条件导航结果中，NWM 独立规划的 ATE/RPE 为 **1.13/0.35**；GNM 为 **1.87/0.73**，NoMaD 为 **1.93/0.52**。将 NWM 用于 NoMaD 候选轨迹排序后，使用 32 个候选时达到 **1.78/0.48**，优于未排序的 NoMaD。
- NWM 能在规划时纳入特定动作约束，展示了相对于固定策略的一种灵活性。
- 加入 Ego4D 无标注视频后，GO Stanford 上的未来预测指标有所改善；但 RECON 上指标下降，说明额外视频数据对已知与未知环境的作用不同。
- 在陌生环境中，模型能生成一定程度的未来想象，但预测会随时间推移变得不可靠，且可能逐渐偏向训练数据中的场景外观。

## 7. 优点

- **把预测与决策连接起来：**模型输出不仅用于视频生成，还被用于规划和轨迹排序，形成从行动模拟到目标评估的闭环。
- **允许规划时改变约束：**约束可在搜索阶段表达，不必针对每种新规则重新训练固定策略。
- **兼顾独立规划与策略增强：**既可从头搜索动作，也可作为外部导航策略的评估器，应用方式较灵活。
- **模型设计面向扩展：**CDiT 通过区分目标帧与历史上下文，降低长上下文建模的计算负担，并支持扩展至 10 亿参数。
- **训练数据来源多样：**结合不同机器人场景与人类第一人称视频，尝试学习跨环境的视觉动态，而不依赖显式三维地图或结构化环境表示。

## 8. 不足与局限

- **长时间预测容易累积误差：**自回归预测会反复使用模型生成的观测，误差可能随时间增加；论文还观察到低帧率设置在较长预测时段可能失去上下文。
- **未知环境存在模式坍塌与幻觉：**模型可能逐渐生成更像训练数据的画面，而非忠实延续当前环境；单张图像出发的未知环境想象尚不能视为可靠的真实世界模拟。
- **动态物体建模不足：**论文指出模型难以稳定模拟行人等物体的时间动态。
- **缺少显式几何与地图表示：**规划依赖生成图像和感知相似度，而非明确的可通行区域、距离或几何结构；因此，视觉相似不必然意味着实际可达或安全。
- **应用空间仍有限：**当前动作主要覆盖平面导航的 3 DoF，且论文说明数据处理中会过滤后退运动；扩展到完整 6 DoF 导航或机械臂控制仍是未来方向。
- **安全性证据不足：**尽管可以编码状态安全约束，所给实验并未建立对真实机器人安全性的充分验证。模型预测与真实环境存在偏差时，依赖其规划可能带来风险。
- **实验覆盖仍需扩大：**陌生环境评测和长期闭环部署证据有限；此外，加入无标注数据对域内性能可能产生负面影响，表明数据混合与域适配策略仍需研究。
- **资源报告不完整：**虽然报告了 64 张 H100 的训练配置，但没有明确训练时长，难以完整估计模型训练成本。

（完）
