---
title: "BIP3D: Bridging 2D Images and 3D Perception for Embodied Intelligence"
title_zh: BIP3D：连接二维图像与三维感知，赋能具身智能
authors: "Lin, Xuewu, Lin, Tianwei, Huang, Lichao, Xie, Hongyu, Su, Zhizhong"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Lin_BIP3D_Bridging_2D_Images_and_3D_Perception_for_Embodied_Intelligence_CVPR_2025_paper.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 通过图像中心三维感知帮助具身智能体理解周围环境
tldr: 具身智能体需要准确理解周围三维环境，但传统点云感知容易受到稀疏、噪声和数据不足的限制。BIP3D提出图像中心的三维感知模型，将预训练二维视觉基础模型的特征与显式三维位置编码结合，并加入空间增强模块。该设计同时强化语义理解和空间理解，目标是改善智能体对环境的感知能力，为具身任务中的场景识别与后续行动提供更可靠的三维基础。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-lin-bip3d-bridging-2d-images-and-3d-perception-for-embodied-intelligence-cvpr-2025-paper
canonical_id: "work:7ed58ce573e60468f078947a"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lin-bip3d-bridging-2d-images-and-3d-perception-for-embodied-intelligence-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1542, \"height\": 900}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lin-bip3d-bridging-2d-images-and-3d-perception-for-embodied-intelligence-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 1975, \"height\": 1267}]"
motivation: 点云稀疏、噪声和数据不足限制了具身智能体对周围三维环境的理解。
method: 融合预训练二维视觉特征、显式三维位置编码与空间增强模块，构建图像中心感知模型。
result: 模型旨在同时提升环境语义理解和空间理解能力，改进具身三维感知。
conclusion: 图像特征与三维空间信息结合，为具身智能环境感知提供了替代路径。
---

## 摘要
在具身智能系统中，三维感知算法是关键组成部分，使智能体能够理解周围环境。以往的算法主要依赖点云；尽管点云能够提供精确的几何信息，但其固有的稀疏性、噪声和数据匮乏仍会限制感知性能。本文提出一种新颖的以图像为中心的三维感知模型 BIP3D，该模型利用表达能力丰富的图像特征，并结合显式的三维位置编码，以克服以点云为中心的方法所面临的局限。具体而言，我们利用预训练的二维视觉基础模型增强语义理解，并引入空间增强模块以提升空间理解能力。这些模块共同使 BIP3D 能够实现多视角、多模态特征融合与端到端三维感知。在实验中，BIP3D 在 EmbodiedScan 基准测试上超越了当前最先进的结果，在三维检测任务和三维视觉定位任务中分别提升了 5.69% 和 15.25%。代码已发布于 https://github.com/HorizonRobotics/BIP3D。

## Abstract
In embodied intelligence systems, a key component is 3D perception algorithm, which enables agents to understand their surrounding environments. Previous algorithms primarily rely on point cloud, which, despite offering precise geometric information, still constrain perception performance due to inherent sparsity, noise, and data scarcity. In this work, we introduce a novel image-centric 3D perception model, BIP3D, which leverages expressive image features with explicit 3D position encoding to overcome the limitations of point-centric methods. Specifically, we leverage pre-trained 2D vision foundation models to enhance semantic understanding, and introduce a spatial enhancer module to improve spatial understanding. Together, these modules enable BIP3D to achieve multi-view, multi-modal feature fusion and end-to-end 3D perception. In our experiments, BIP3D outperforms current state-of-the-art results on the EmbodiedScan benchmark, achieving improvements of 5.69% in the 3D detection task and 15.25% in the 3D visual grounding task. Code has been released at https://github.com/HorizonRobotics/BIP3D.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究问题：**具身智能体需要从传感器输入中理解周围物体的位置、类别及其与语言指令的关系。传统室内三维感知方法主要依赖点云，但点云可能稀疏、含噪，且深度传感器在反光、透明物体、远距离或强光环境下存在局限；三维数据的采集与标注成本也较高。
- **研究动机：**二维视觉基础模型从大量图像中学习了丰富的语义特征，图像数据也更易规模化获取。论文希望把这些优势用于三维感知，同时补足普通图像缺乏显式空间几何信息的问题。
- **整体思路：**提出图像中心模型 **BIP3D**，以多视角图像和文本为主要输入，结合相机参数、显式三维位置编码及可选深度图，统一完成三维物体检测与三维视觉定位。其核心不是将图像特征先稠密转换成三维体素，而是保留多视角二维特征，并通过相机几何将其与三维空间联系起来。

## 2. 方法论

### 核心架构

- BIP3D 基于 **GroundingDINO** 的架构与预训练权重，处理多视角图像和文本；深度图为可选输入。
- 模型主要由图像、文本和深度编码器，特征增强模块、空间增强模块及 Transformer 解码器构成。
- 论文将三维检测也转化为**类别文本条件下的 grounding**：训练时输入类别名称，模型以文本和场景特征为条件预测三维框；视觉定位任务则输入自然语言描述。

### 关键技术

1. **多模态特征增强**
   - 对文本与图像特征进行交互。由于 EmbodiedScan 场景中最多需要处理约 50 个视角，若在所有尺度特征上做双向交叉注意力，计算和显存开销过大，因此论文仅在最大步幅的特征图上执行交叉注意力；其他尺度通过视图内的多尺度可变形注意力间接获得文本信息。

2. **空间增强与三维位置编码**
   - 利用相机内外参构成相机投影函数，将图像像素位置与感知坐标系中的三维位置联系起来。
   - 在每条图像特征射线上按深度采样多个三维点，并用线性层将其编码为位置特征。模型再根据图像特征和深度特征预测离散深度分布，以该分布加权射线上的三维位置编码，得到图像位置嵌入。
   - 最终融合图像特征、深度特征和位置嵌入，使二维特征携带与相机几何相关的空间信息。与不考虑深度分布的固定位置编码相比，这种编码会随图像内容调整。

3. **基于三维框的多视角特征聚合**
   - 解码器为每个查询维护一个九自由度三维框：中心、长宽高和姿态角。
   - 在框内生成一组可学习采样点，并加入基于先验设置的固定采样点，例如框中心和各面中心；随后通过相机模型将三维点投影到各个视角的特征图上，双线性采样图像特征。
   - 模型根据查询特征、三维框和相机参数预测各采样点的融合权重，用加权特征更新查询。对于投影到视锥范围外的无效点，显式屏蔽其权重，以适应视角数量和相机外参变化。

4. **相机内参标准化**
   - 为缓解训练集相机参数不足、不同相机造成的泛化问题，论文将输入图像变换到由训练集平均内参定义的虚拟相机坐标系；训练和推理阶段均执行这一标准化。

5. **训练目标**
   - 对解码器各层输出采用一对一匹配监督，损失包含文本—查询分类损失（Focal Loss）、中心点 L2 回归损失，以及三维框回归损失。
   - 针对长宽高和姿态角可能存在的标注歧义，作者采用简化 Wasserstein 距离：将三维框表示为高斯分布，综合比较中心与协方差差异。此外，还使用了 DINO 式去噪训练任务。

## 3. 实验设计

### 数据集与基准

- 使用 **EmbodiedScan** 室内三维感知基准，数据来自 **ScanNet、3RScan 和 Matterport3D（MP3D）**，共 4,633 个场景：分别为 1,513、1,335 和 1,785 个。
- 训练、验证、测试集分别包含 3,113、817 和 703 个场景。
- 论文报告三维检测的 3D IoU 阈值为 0.25 的 AP（AP\(_{3D}@0.25\)），并分析类别频次、物体尺寸以及数据集/传感器来源上的表现。视觉定位还按样本难度和是否依赖方向描述进行分组。

### 对比方法与结果

- **三维检测：**与 VoteNet、ImVoxelNet、FCAF3D、EmbodiedScan-D 等方法比较。
  - BIP3D 的 AP\(_{3D}@0.25\) 为 **20.91**，EmbodiedScan-D 为 **15.22**，差值为 **5.69 个百分点**。
  - RGB-only 版本为 **17.40**，仍高于表中其他对比方法。
- **三维视觉定位：**与 EmbodiedScan、SAG3D、DenseG 等方法比较。
  - 验证集上 BIP3D 为 **54.66**，高于 EmbodiedScan 的 **39.41**，差值为 **15.25 个百分点**。
  - 测试集上，单模型 BIP3D 为 **57.05**；论文集成版本 BIP3D* 为 **62.08**，比 DenseG* 的 **59.59** 高 **2.49 个百分点**。需要注意，优于 DenseG 的结果是模型集成结果，单模型结果并未超过表中的 DenseG*。

### 消融与分析

- 检验了二维预训练权重、相机内参标准化、框回归损失类型、训练时文本描述数量等因素。
- 还比较 RGB 与 RGB-D 输入，并分析不同类别频次、物体尺寸和数据集来源上的结果。
- 数据配置分析包括仅用 ScanNet 训练及跨数据集评测等设置，用于观察跨相机、跨场景迁移表现。

## 4. 资源与算力

- 论文说明使用 **8 张 NVIDIA RTX 4090（每张 24GB）**训练模型，优化器为 AdamW。
- 训练时随机输入 18 张图像；测试时选取 50 个关键帧。检测训练使用 128 个类别名称作为文本，推理时使用全部 284 个类别名称；定位训练每个样本随机抽取 1–10 条描述，测试时每个实例输入一条描述。
- **未明确报告**训练时长、总训练步数、各实验实际 GPU 时长、推理速度或峰值显存，因此无法据此比较训练成本和部署效率。
- 参数量方面，论文报告 BIP3D 总参数约 **166.84 MB**，低于 EmbodiedScan grounding 模型的 **219.76 MB**；其中 BIP3D 的三维编码器参数显著较少。但参数量并不直接等同于实际推理计算量或时延。

## 5. 实验数量与充分性、公平性

- 从论文正文可归纳为：**两项主要任务**（检测、视觉定位）、多类基线对比，以及约 **4 组核心消融方向**（预训练、相机内参标准化、框回归损失、描述数量），另有 RGB/RGB-D、类别/尺寸/数据集分组分析。具体配置包含多个变体和分组结果，整体实验覆盖较丰富。
- **充分性方面：**实验不仅报告总体指标，也分析尾部类别、小物体、困难定位样本和跨数据来源结果，有助于理解方法在哪些情形下获益；消融实验也覆盖了多个关键设计选择。
- **公平性方面的注意事项：**
  - 检测比较中，BIP3D 可使用 RGB-D，而 RGB-only 版本也单独报告；与不同输入模态的方法比较时，传感器信息并不完全一致。
  - 视觉定位中，测试集的最高结果使用模型集成，而部分对比数字也带有集成标记；比较时应区分单模型与集成设置。
  - 论文没有报告多随机种子结果、方差或显著性检验，因此指标提升的稳定程度无法判断。
  - 尽管使用同一基准并提供多种评估切分，正文信息不足以全面核实所有基线的训练预算、数据处理和调参预算是否完全一致。

## 6. 主要结论与发现

- BIP3D 表明，**二维图像特征与显式三维几何信息结合**，可以成为点云中心三维感知之外的一条有效路线。
- 二维基础模型预训练对图像中心模型尤为重要：消融实验中，GroundingDINO 权重显著提升 BIP3D 的检测表现；对照的点云中心模型获得的提升则较小。
- 图像特征的稠密性及预训练语义能力，特别有利于**尾部类别和小物体**；深度输入主要帮助定位精度，去掉深度后小物体表现下降较明显。
- 相机内参标准化、考虑朝向歧义的框损失、训练时随机抽取描述数量等设计均带来一定收益。
- 在 EmbodiedScan 上，BIP3D 的检测和定位结果总体优于论文所列基线，但对测试集定位结果的解读应区分单模型与集成结果。

## 7. 优点

- **问题定位清晰：**直接针对点云稀疏、噪声和数据成本等限制，探索图像数据及二维基础模型在三维感知中的价值。
- **几何融合设计具体：**不只利用图像语义特征，还通过相机模型、深度分布和三维采样点显式引入空间约束。
- **任务统一性较好：**在相近框架下支持类别条件检测与自然语言视觉定位，具备向开放词汇感知扩展的潜力。
- **实验分析维度较多：**除了总体表现，还考察了类别长尾、物体尺寸、数据集来源、输入模态和关键模块消融。
- **对资源有一定披露：**给出了 GPU 型号与数量、显存容量、部分训练设置及模型参数量。

## 8. 不足与局限

- **对相机几何和多视角输入有依赖：**图像中心并不意味着无需三维传感信息；模型仍需相机内外参，完整版本还使用深度图。相机参数缺失或不可靠时的表现，论文未充分验证。
- **部署成本尚不清楚：**测试使用 50 个关键帧，且图像特征处理涉及多视角融合；论文没有报告推理时延、吞吐量、峰值显存和端侧部署结果，难以判断实时具身应用可行性。
- **实验范围有限：**评测集中于室内静态扫描场景，没有验证动态场景中的跟踪能力，也没有展示真实机器人闭环任务或行动效果。
- **泛化证据仍有限：**虽然包含多个数据来源及跨数据集分析，但数据均属于室内扫描基准；对室外、真实部署环境、极端光照及不同相机体系的泛化能力仍待检验。
- **结果稳健性信息不足：**没有多随机种子、置信区间或显著性检验；此外，模型集成结果与单模型对比需谨慎解释。
- **后续任务未覆盖：**论文主要考察检测和视觉定位，实例分割、占据预测、抓取姿态估计、视觉问答和规划等更高层任务尚未实证。

（完）
