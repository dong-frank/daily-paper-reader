---
title: "Dream to Manipulate: Compositional World Models Empowering Robot Imitation Learning with Imagination"
title_zh: 从想象到操控：组合式世界模型赋能机器人借助想象进行模仿学习
authors: "Leonardo Barcellona, Andrii Zadaianchuk, Davide Allegro, Samuele Papa, Stefano Ghidoni, Efstratios Gavves"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/8f0d446441a938d9de420a8ab8d7fd36-Paper-Conference.pdf"
tags: ["query:embodied-ai"]
score: 8.0
evidence: 构建真实机器人环境的学习型数字孪生，以预测行动后果并支持模仿学习
tldr: 机器人世界模型有时无法明确复现眼前环境，可能生成不真实行为或幻觉，限制其用于真实机器人模仿学习。论文提出DreMa，将世界模型重新构想为可学习的数字孪生，自动构建真实环境及其动态的显式表示。通过复制观测到的世界状态与变化规律，模型旨在让智能体在想象中预测行动后果，并更贴近真实环境进行模仿。该方法促进预测式世界模型与机器人学习的结合。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-3rslw9ysgk
canonical_id: "work:8c06834993c421d356c70199"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/8f0d446441a938d9de420a8ab8d7fd36-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/8f0d446441a938d9de420a8ab8d7fd36-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1664, \"height\": 558}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1428, \"height\": 341}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 1238, \"height\": 353}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-004.webp\", \"caption\": \"\", \"page\": 10, \"index\": 4, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-005.webp\", \"caption\": \"\", \"page\": 10, \"index\": 5, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-006.webp\", \"caption\": \"\", \"page\": 10, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-007.webp\", \"caption\": \"\", \"page\": 10, \"index\": 7, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-008.webp\", \"caption\": \"\", \"page\": 10, \"index\": 8, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-009.webp\", \"caption\": \"\", \"page\": 18, \"index\": 9, \"width\": 1002, \"height\": 692}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-010.webp\", \"caption\": \"\", \"page\": 18, \"index\": 10, \"width\": 1002, \"height\": 691}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-011.webp\", \"caption\": \"\", \"page\": 18, \"index\": 11, \"width\": 1002, \"height\": 694}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-012.webp\", \"caption\": \"\", \"page\": 22, \"index\": 12, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-013.webp\", \"caption\": \"\", \"page\": 22, \"index\": 13, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-014.webp\", \"caption\": \"\", \"page\": 22, \"index\": 14, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-015.webp\", \"caption\": \"\", \"page\": 22, \"index\": 15, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-016.webp\", \"caption\": \"\", \"page\": 22, \"index\": 16, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-017.webp\", \"caption\": \"\", \"page\": 22, \"index\": 17, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-018.webp\", \"caption\": \"\", \"page\": 22, \"index\": 18, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-019.webp\", \"caption\": \"\", \"page\": 22, \"index\": 19, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-020.webp\", \"caption\": \"\", \"page\": 22, \"index\": 20, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-021.webp\", \"caption\": \"\", \"page\": 22, \"index\": 21, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-022.webp\", \"caption\": \"\", \"page\": 22, \"index\": 22, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-023.webp\", \"caption\": \"\", \"page\": 22, \"index\": 23, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-024.webp\", \"caption\": \"\", \"page\": 22, \"index\": 24, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-025.webp\", \"caption\": \"\", \"page\": 22, \"index\": 25, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-026.webp\", \"caption\": \"\", \"page\": 22, \"index\": 26, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-027.webp\", \"caption\": \"\", \"page\": 22, \"index\": 27, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-028.webp\", \"caption\": \"\", \"page\": 22, \"index\": 28, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-029.webp\", \"caption\": \"\", \"page\": 22, \"index\": 29, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-030.webp\", \"caption\": \"\", \"page\": 22, \"index\": 30, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-031.webp\", \"caption\": \"\", \"page\": 22, \"index\": 31, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-032.webp\", \"caption\": \"\", \"page\": 22, \"index\": 32, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-033.webp\", \"caption\": \"\", \"page\": 22, \"index\": 33, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-034.webp\", \"caption\": \"\", \"page\": 22, \"index\": 34, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-035.webp\", \"caption\": \"\", \"page\": 22, \"index\": 35, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-036.webp\", \"caption\": \"\", \"page\": 22, \"index\": 36, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-037.webp\", \"caption\": \"\", \"page\": 26, \"index\": 37, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-038.webp\", \"caption\": \"\", \"page\": 26, \"index\": 38, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-039.webp\", \"caption\": \"\", \"page\": 26, \"index\": 39, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-040.webp\", \"caption\": \"\", \"page\": 26, \"index\": 40, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-041.webp\", \"caption\": \"\", \"page\": 26, \"index\": 41, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-042.webp\", \"caption\": \"\", \"page\": 26, \"index\": 42, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-043.webp\", \"caption\": \"\", \"page\": 26, \"index\": 43, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-044.webp\", \"caption\": \"\", \"page\": 26, \"index\": 44, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-045.webp\", \"caption\": \"\", \"page\": 26, \"index\": 45, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-046.webp\", \"caption\": \"\", \"page\": 26, \"index\": 46, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-047.webp\", \"caption\": \"\", \"page\": 26, \"index\": 47, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-048.webp\", \"caption\": \"\", \"page\": 26, \"index\": 48, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-049.webp\", \"caption\": \"\", \"page\": 28, \"index\": 49, \"width\": 857, \"height\": 279}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-050.webp\", \"caption\": \"\", \"page\": 28, \"index\": 50, \"width\": 688, \"height\": 245}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-051.webp\", \"caption\": \"\", \"page\": 28, \"index\": 51, \"width\": 1064, \"height\": 576}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-052.webp\", \"caption\": \"\", \"page\": 28, \"index\": 52, \"width\": 851, \"height\": 379}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-053.webp\", \"caption\": \"\", \"page\": 34, \"index\": 53, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-054.webp\", \"caption\": \"\", \"page\": 35, \"index\": 54, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-055.webp\", \"caption\": \"\", \"page\": 35, \"index\": 55, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-056.webp\", \"caption\": \"\", \"page\": 35, \"index\": 56, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-057.webp\", \"caption\": \"\", \"page\": 35, \"index\": 57, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-3rslw9ysgk/fig-058.webp\", \"caption\": \"\", \"page\": 35, \"index\": 58, \"width\": 512, \"height\": 512}]"
motivation: 现有机器人世界模型可能无法复现真实环境，产生不现实行为，妨碍真实场景中的模仿学习。
method: DreMa自动构建可学习数字孪生，以显式表示复现观测到的真实世界及其动态。
result: 该方法旨在缩小世界模型与现实环境的差距，使行动后果预测更贴近真实机器人场景。
conclusion: 基于真实环境构建数字孪生，为世界模型支持机器人模仿学习提供新途径。
---

## 摘要
世界模型为智能体提供环境表征，使其能够预测自身行动所产生的因果后果。当前的世界模型通常无法直接、明确地模仿机器人面前的真实环境，因此往往会产生不切实际的行为和幻觉，不适用于真实世界的机器人应用。
为应对这些挑战，我们提出将机器人世界模型重新构想为可学习的数字孪生。我们提出 DreMa，这是一种利用学习得到的真实世界及其动力学的显式表征，自动构建数字孪生的新方法，旨在弥合传统数字孪生与世界模型之间的差距。
DreMa 通过融合 Gaussian Splatting 与物理仿真器，复现观测到的世界及其结构。得益于其组合性，机器人可以据此想象物体的新配置，并预测机器人行动对未来产生的影响。
我们利用这一能力，通过对少量示范数据应用等变变换，为模仿学习生成新数据。在多种场景下的评估结果表明，通过扩展动作和物体分布，该方法显著提升了准确性与鲁棒性，减少了学习策略所需的数据量，并增强了智能体的泛化能力。
值得一提的是，我们展示了一台由 DreMa 的想象能力驱动的真实 Franka Emika Panda 机器人，仅凭每种任务变化的一个示例，就能成功学会新的物理任务（单样本策略学习）。
项目主页：https://dreamtomanipulate.github.io/。

## Abstract
A world model provides an agent with a representation of its environment, enabling it to predict the causal consequences of its actions. Current world models typically cannot directly and explicitly imitate the actual environment in front of a robot, often resulting in unrealistic behaviors and hallucinations that make them unsuitable for real-world robotics applications. 
To overcome those challenges, we propose to rethink robot world models as learnable digital twins. We introduce DreMa, a new approach for constructing digital twins automatically using learned explicit representations of the real world and its dynamics, bridging the gap between traditional digital twins and world models.
DreMa replicates the observed world and its structure by integrating Gaussian Splatting and physics simulators, allowing robots to imagine novel configurations of objects and to predict the future consequences of robot actions thanks to its compositionality.
We leverage this capability to generate new data for imitation learning by applying equivariant transformations to a small set of demonstrations. Our evaluations across various settings demonstrate significant improvements in accuracy and robustness by incrementing actions and object distributions, reducing the data needed to learn a policy and improving the generalization of the agents. 
As a highlight, we show that a real Franka Emika Panda robot, powered by DreMa’s imagination, can successfully learn novel physical tasks from just a single example per task variation (one-shot policy learning).
Our project page can be found in: https://dreamtomanipulate.github.io/.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究问题：**机器人如何在示范数量很少时，仍能学会对物体进行操作，并泛化到训练中未出现的物体位置或场景配置？
- 现有一些机器人世界模型主要依靠从训练数据中学习环境和动力学，未必能准确复现机器人眼前的具体场景；在训练分布之外，可能产生不符合真实物理规律的预测，难以直接用于真实机器人。
- 论文提出的核心思路是：把世界模型构造成一个**可学习的、显式的数字孪生**，以真实环境的重建结果和物理仿真为基础，让机器人在模型中尝试新配置、验证动作，再利用生成的数据学习策略。
- 因而，论文的重点不仅是重建场景或预测未来，而是把场景重建、物理交互和示范数据扩增串成一条用于机器人模仿学习的流程。

## 2. 方法论：DREMA 如何构建世界模型并生成示范

### 2.1 核心表示与构建流程

DREMA 将世界表示为物体资产、机器人状态、动力学和任务的组合。其主要流程如下：

1. **采集环境数据：**输入环境的 RGB-D 图像序列；仿真实验中通过旋转相机收集约 200 帧。
2. **分割物体：**使用 DEVA 等开放词汇视频跟踪与分割模型，得到物体在多帧中的掩码。论文使用“object”“table”等较简单的提示词。
3. **重建物体外观：**对每个物体分别训练对象中心的 Gaussian Splatting 表示。为改善几何和深度质量，论文采用 2D Gaussian Splatting，并利用深度信息进行额外约束。
4. **生成碰撞几何：**Gaussian Splatting 主要用于高质量渲染，不直接适合物理碰撞。因此，论文将其进一步转换为网格，作为 PyBullet 中的物体几何。
5. **建立物理场景：**把物体网格、外观表示和物理参数组合成对象资产；机器人模型则由其已知的 URDF 等信息提供。
6. **执行并渲染：**在 PyBullet 中执行机器人动作，由物理模拟更新物体位姿，再更新对应 Gaussian 的位置和方向，渲染新的 RGB-D 观测。

简言之，DREMA 用 Gaussian Splatting 表示“看起来是什么”，用网格和物理模拟器表示“如何发生碰撞与运动”，并将二者组合起来。

### 2.2 利用等变变换生成新示范

- 论文将原始示范中的动作表示为末端执行器位姿和夹爪状态，将观测表示为 RGB-D 图像。
- 对物体配置和对应动作施加一致的**刚体变换**，使变换后的动作仍与变换后的场景相匹配，尽量保持任务语义不变。
- 主要包括：
  - **环境与物体的旋转、平移：**同时变换物体、场景和动作轨迹。
  - **物体旋转：**围绕动作终点附近的中心旋转物体及相应轨迹。
- 对生成的轨迹在仿真环境中进行执行和验证。论文描述的目标位置检查使用 **1.5 厘米**的经验阈值，过滤未能抵达预期目标的示范。
- 验证后的新观测和动作组成想象示范，与原始数据一起训练模仿学习策略。主要策略基线是 **PerAct**。

该方法的关键不是仅对图像做增强，而是同时变换场景与动作，并借助仿真器检查变换后的示范是否仍然可执行。

## 3. 实验设计：数据、场景与对比方法

### 3.1 仿真实验

- **环境与 benchmark：**RLBench，使用 Franka Emika Panda 和平行夹爪。
- **任务：**共评估 9 个单任务，包括关罐、插 peg、抬起物体、拿杯子、形状分类、放置酒瓶、放入橱柜、滑动方块、堆叠方块。
- **测试规模：**每个仿真测试设置包含 50 个环境配置，并重复 5 次，以考虑运动规划和环境交互带来的变化。
- **单任务少样本设置：**每个任务变化通常使用一个示范，最多约五个示范；部分任务变化数较少。
- **多任务设置：**同时训练 close jar、slide block 和 sort shape 三项任务。
- **数据规模分析：**对 slide block 和 sort shape 改变原始示范数，比较原始策略与 DREMA 生成数据的效果。

### 3.2 真实机器人实验

- **硬件与传感器：**Franka Emika Panda；使用装在机械臂上的 Kinect Azure，并在桌前配置 Kinect V2。论文的真实示范采集主要使用桌前相机。
- **任务：**pick block、pick shape、push、place object、erase 五项。
- **数据量：**各任务分别有 3–5 个原始示范。
- **测试方式：**每项任务评估 20 种环境配置，其中 10 种与训练分布相近，另 10 种为分布外（OOD）配置。

### 3.3 对比方法

- **主要策略基线：**PerAct，仅使用原始示范训练。
- **数据增强基线：**随机图像 patch、随机桌面颜色、加入干扰物。
- **方法消融：**原始示范回放（Replay）、物体旋转、旋转平移，以及结合原始数据与 DREMA 想象数据。
- **比较关注点：**成功率、对物体位置变化的泛化，以及增加原始示范后想象数据是否仍有帮助。

## 4. 资源与算力

- **策略训练 GPU：**论文说明 PerAct 仿真训练使用 Nvidia **A40**；单任务约训练 100k 次迭代，batch size 为 4，耗时约 **两天**。多任务训练约 600k 次迭代，但未给出明确时长。
- **世界模型相关耗时：**论文使用 Nvidia **RTX 4090** 报告工程耗时；DEVA 分割速度约为每秒 5 张图像，单个物体的 Gaussian 模型与网格生成约需 4 分钟。
- **轨迹回放速度：**到达一个 waypoint 平均约 1.715 秒；包含渲染时约 1.883 秒，其中更新 Gaussian、渲染并处理五张 128×128 RGB-D 图像约占 0.168 秒。
- **未充分披露之处：**论文没有明确给出各任务的 GPU 数量、CPU 型号、总 GPU 小时数，也没有清晰报告真实机器人实验训练所用硬件和训练时长。仿真策略训练约两天的描述，不能直接代表完整系统的数据采集、世界模型构建和实验总成本。

## 5. 实验数量与充分性

- **实验覆盖面：**包括 9 项仿真单任务、1 组 3 任务多任务实验、2 项任务的数据规模分析、3 项任务的变换消融，以及 5 项真实机器人任务。另有仿真和真实场景中的模型重建误差、数据生成效果等分析。
- **重复与统计：**仿真主要结果重复 5 次，并报告均值、标准差和最大值；真实任务每个分布类别约 10 个配置，样本规模相对有限。
- **充分性评价：**
  - 优点是既有仿真也有真实机器人验证，并覆盖单任务、多任务、少样本、OOD 和部分消融，而非只报告单一成功案例。
  - 但对比策略主要集中在 PerAct，未与 RVT2、Diffusion Policy 等较新的模仿学习方法进行系统比较；增强基线也较有限。
  - 论文有时报告“平均准确率提升”，但不同表格中的均值和比较对象并不总能直接对应。例如，单任务表中想象数据单独训练的平均值为 19.1，干扰物增强为 20.1；而原始数据与想象数据合用的平均值为 25.1。解读提升幅度时应注意区分“仅想象数据”与“合并数据”。
  - 论文未报告显著性检验；而真实实验的配置数、任务数和示范数都较少。因此结果能支持方法的可行性，但对广泛场景下的稳定优势仍需更多验证。

## 6. 主要结论与发现

- 在仿真单任务实验中，DREMA 生成的想象数据总体能改善少样本策略的表现；将想象数据与原始示范结合，单任务表中的平均成功率由原始数据训练的 **16.0** 提升至 **25.1**。
- 多任务设置中，PerAct 原始数据训练的平均成功率为 **22.4**；仅用想象数据训练为 **31.3**；结合原始数据和想象数据为 **35.5**。不过，合并数据在 sort shape 任务上未优于原始数据基线，表明增益并非在所有任务上都一致。
- 在数据规模分析中，即使原始示范增加，DREMA 生成的新配置仍可能带来额外收益，说明想象数据的作用不只是在示范极少时补数量，也在于扩展场景和动作的覆盖范围。
- 真实机器人实验中，合并想象与原始数据后，五项任务的平均成绩为 **62.9%**，原始 PerAct 为 **31.7%**；OOD 平均成绩分别为 **58.3%** 和 **25.0%**。这支持 DREMA 在所测试真实任务中的实用潜力，但不能据此推断它已对复杂、多样的真实操作普遍有效。
- 真实世界任务中 pick shape 表现相对较弱，论文将其部分归因于物体较小、识别困难；世界模型对复杂示范的末态定位误差也会增大。

## 7. 优点与亮点

- **表示具有明确的组合结构：**物体可被独立表示和移动，较容易构造未直接观测过的物体位置组合。
- **连接视觉重建与物理交互：**Gaussian Splatting 提供逼真渲染，物理引擎负责碰撞与运动，两者共同支持在想象环境中生成可执行示范。
- **增强动作与场景保持对应：**相较于仅修改图像外观，方法同步变换物体和机器人动作，并对生成结果做仿真验证。
- **数据利用方式较有针对性：**目标是扩大任务相关的状态和动作覆盖，而非只增加视觉扰动。
- **包含真实机器人验证：**论文在 Franka 机器人上测试了多项操作任务和 OOD 配置，而不只依赖仿真成功率。
- **给出工程经验和失败案例：**讨论了分割错误、网格不准、深度渲染问题、相机标定和模型选择等实际因素，有助于理解系统落地的条件。

## 8. 不足与局限

- **依赖场景可观测性与重建质量：**遮挡、分割掩码错误或网格碰撞几何不准确，都可能使生成数据失效。论文附录也指出，即使少量错误示范就可能严重影响策略。
- **物理参数处理较简化：**质量、摩擦等参数在实验中主要采用经验设定，没有系统估计；模型预测的可靠性可能因此随物体和任务变化。
- **目前主要适用于刚体和简单物体：**方法尚不能自动处理一般可变形或铰接物体。机器人自身的关节模型已知，并不意味着任意现实中的铰接物体也能被自动建模。
- **动力学验证较有限：**主要通过任务末端物体位置判断生成示范是否成功，不能充分证明整段轨迹中的状态、接触力和时间演化都准确。
- **变换的有效性依赖任务条件：**平移、旋转并不对所有任务天然保持语义与可达性；物体可能被转到桌外，动作也可能超出机械臂可达范围，所以必须依赖筛选，且筛选规则本身可能漏掉问题。
- **世界模型采用较开放环的流程：**构建过程中缺乏持续的真实机器人反馈来校正模型；论文指出，未来可用真实示范进一步调整物理参数或引入反馈。
- **实验规模和对比范围有限：**真实实验每任务仅有少量示范和测试配置，benchmark 以 RLBench 任务为主，也没有与多种先进策略架构充分比较。
- **资源与部署成本仍需评估：**世界模型构建涉及分割、重建、网格提取和相机校准；论文提供了部分耗时，但缺少完整系统的总算力、总成本和规模化性能数据。

（完）
