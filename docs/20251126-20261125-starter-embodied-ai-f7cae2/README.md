<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251126-20261125-starter-embodied-ai-f7cae2/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251126-20261125-starter-embodied-ai-f7cae2/papers.md" download data-no-router>下载 Markdown 清单</a></div>

# embodied-ai · 入门导读

> 本导读基于所列论文的标题、摘要和已有速览，不代表已阅读全部全文。近期窗口不是完整领域史；检索不保证覆盖全部相关论文。模型导读需结合原文核验。

检索窗口：2025-11-26 ~ 2026-11-25

## 方向概览

本导读聚焦的问题是：如何让具身智能体在物理环境中行动时，利用世界模型预测环境与自身状态的变化，并将无线信道、通信资源和网络协作纳入感知、规划与控制，从而在带宽、时延、可靠性及机载算力受限的条件下完成任务。输入论文呈现了从机器人动作后果预测、通信信道建模，到感知—通信—决策联合优化的若干路径；其中少数工作直接耦合世界模型与无线状态或资源管理，多数工作分别提供世界模型、协同感知或网络架构方面的支撑。近期检索结果尚不足以证明这些方法已形成统一范式，也不能据此判断其在真实部署中的普遍效果。本文只概括输入所列近期检索窗口，不代表完整领域史。

依据：[Coupled Control and Wireless World Models for Resilient Remote Robotic Control](/20251126-20261125-starter-embodied-ai-f7cae2/2609.04851v1-coupled-control-and-wireless-world-models-for-resilient-remote-robotic-control)；[Data-Model Co-Driven Continuous Channel Map Construction: A Perceptive Foundation for Embodied Intelligent Agents in 6G Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2604.01060v1-data-model-co-driven-continuous-channel-map-construction-a-perceptive-foundation-for-embodied-intelligent-agents-in-6g-networks)；[Towards World Model-Empowered Integrated Sensing, Communication, and Decision for Complex Unmanned Systems](/20251126-20261125-starter-embodied-ai-f7cae2/2606.30568v1-towards-world-model-empowered-integrated-sensing-communication-and-decision-for-complex-unmanned-systems)；[World Models for Embodied Intelligence: From Plausible to Controllable to Actionable](/20251126-20261125-starter-embodied-ai-f7cae2/2609.16697v1-world-models-for-embodied-intelligence-from-plausible-to-controllable-to-actionable)

## 问题框架：从环境预测到闭环具身决策

世界模型可以预测动作之后的环境或智能体状态，但对具身任务而言，预测是否有用，关键不只是画面是否逼真，还包括模型能否表示任务相关状态、反映动作干预的后果，并改善规划、行动或恢复。输入中的综述将能力概括为从可信、可控到可行动，并指出长时程一致性、不确定性校准、因果干预测试、时延和跨具身迁移仍是挑战。无线通信进一步使问题变成闭环系统问题：通信质量可能影响信息获取、控制和任务执行，因此研究目标需要同时考虑预测能力与任务表现。

依据：[World Models for Embodied Intelligence: From Plausible to Controllable to Actionable](/20251126-20261125-starter-embodied-ai-f7cae2/2609.16697v1-world-models-for-embodied-intelligence-from-plausible-to-controllable-to-actionable)；[World Model for Robot Learning: A Comprehensive Survey](/20251126-20261125-starter-embodied-ai-f7cae2/2605.00080v1-world-model-for-robot-learning-a-comprehensive-survey)；[World Action Models: The Next Frontier in Embodied AI](/20251126-20261125-starter-embodied-ai-f7cae2/2605.12090v1-world-action-models-the-next-frontier-in-embodied-ai)；[Empowering Embodied AI in 6G Networks: Architecture, Enablers, and Open Challenges](/20251126-20261125-starter-embodied-ai-f7cae2/2606.20592v1-empowering-embodied-ai-in-6g-networks-architecture-enablers-and-open-challenges)

## 世界模型怎样支持具身规划与行动

输入论文展示了多种将预测接入行动的方法：用高层动作降低规划空间的复杂度；为部分可观测场景保留持久空间记忆，支持长时程模拟；用视觉轨迹连接机器人控制与未来视觉预测；或让策略先提出动作，再由潜在世界模型检查其可能后果。另有方法把世界模型与任务规划或动作生成联合训练。它们共同关注预测如何成为决策接口，但具体表示、训练方式和评测任务并不相同，不能据此推断某一种设计普遍优越。

依据：[Lifting Embodied World Models for Planning and Control](/20251126-20261125-starter-embodied-ai-f7cae2/2604.26182v2-lifting-embodied-world-models-for-planning-and-control)；[Learning 3D Persistent Embodied World Models](/conference/neurips-2025/openreview-neurips-2025-xttbzc7o2t-learning-3d-persistent-embodied-world-models)；[TrAct: Bridging Robot Control and Visual Prediction with Visual Tracks](/20251126-20261125-starter-embodied-ai-f7cae2/2608.24101v3-tract-bridging-robot-control-and-visual-prediction-with-visual-tracks)；[&#36;ω&#36;-EVA: Envision, Verify, and Act with Latent Interactive World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.09457v2--eva-envision-verify-and-act-with-latent-interactive-world-models)；[World Modeling Makes a Better Planner: Dual Preference Optimization for Embodied Task Planning](/conference/acl-2025/anthology-2025acl-long1044-world-modeling-makes-a-better-planner-dual-preference-optimization-for-embodied-task-planning)

## 把无线信道与通信资源纳入世界模型

与本主题最直接相关的一条路线，是让预测模型同时表示机器人状态和无线条件。远程机器人控制工作使用耦合的控制与无线JEPA世界模型，根据视觉和射频表征预测机器人状态及信道变化，并据此安排通信、应对预测偏差。另一条路线把连续信道地图作为具身智能体的无线感知基础，结合物理模型先验与稀疏测量补全时空信道信息。面向复杂无人系统的框架则把环境动态、无线信道和智能体移动纳入统一潜在表示，用预测推演支持感知更新、通信调度和决策。这些工作说明了联合建模的设计方向；摘要所述仿真或测量评估不足以单独证明其对不同实际网络和任务均有效。

依据：[Coupled Control and Wireless World Models for Resilient Remote Robotic Control](/20251126-20261125-starter-embodied-ai-f7cae2/2609.04851v1-coupled-control-and-wireless-world-models-for-resilient-remote-robotic-control)；[Data-Model Co-Driven Continuous Channel Map Construction: A Perceptive Foundation for Embodied Intelligent Agents in 6G Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2604.01060v1-data-model-co-driven-continuous-channel-map-construction-a-perceptive-foundation-for-embodied-intelligent-agents-in-6g-networks)；[Towards World Model-Empowered Integrated Sensing, Communication, and Decision for Complex Unmanned Systems](/20251126-20261125-starter-embodied-ai-f7cae2/2606.30568v1-towards-world-model-empowered-integrated-sensing-communication-and-decision-for-complex-unmanned-systems)

## 多智能体协作：共享状态、V2X与行动导向通信

多主体具身系统需要把交换来的信息转化为可用于本地判断和协同行动的共享状态。相关工作分别从共享世界模型、V2X协同感知和具身语义通信切入：共享世界模型综述整理了车辆、基础设施和交通参与者间的信息交换及协作规划；V2X世界模型利用时空一致性处理历史信息与当前观测；具身语义通信则强调信息表示应结合任务、主体状态和协作意图。另有组合式世界模型面向各主体只有局部视角的协作规划。现有材料也指出评测仍较多依赖仿真、整理后的基准或离线协议，开放环境下的安全与跨主体一致性仍待检验。

依据：[Multi-Agent Embodied Autonomous Driving &#40;MAEAD&#41;: From V2X Information Exchange to Shared World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.13840v4-multi-agent-embodied-autonomous-driving-maead-from-v2x-information-exchange-to-shared-world-models)；[World4V2X: A Consistency-driven World Model for Robust V2X Cooperative Perception](/conference/ijcai-2026/ijcai-2026-195-world4v2x-a-consistency-driven-world-model-for-robust-v2x-cooperative-perception)；[Embodied Semantic Communication for Collective Autonomous Agents: A Tutorial on Representation, Wireless Delivery, and Closed-Loop Coordination](/20251126-20261125-starter-embodied-ai-f7cae2/2609.35936v1-embodied-semantic-communication-for-collective-autonomous-agents-a-tutorial-on-representation-wireless-delivery-and-closed-loop-coordination)；[COMBO: Compositional World Models for Embodied Multi-Agent Cooperation](/conference/iclr-2025/openreview-iclr-2025-yxryykb1im-combo-compositional-world-models-for-embodied-multi-agent-cooperation)

## 网络、边缘计算与具身系统架构

另一类研究从系统设计出发，讨论如何让网络支持实体感知—通信—行动闭环。相关工作提出面向具身智能体的6G通信架构与原型、以任务执行为中心的移动具身智能体网络，以及将通信、感知、计算和控制联合设计的框架。面向具体部署的研究还包括无线边缘辅助VLA推理和5G边缘SLAM中的语义分割推理。这些方向有助于界定网络如何承载具身任务，但并非都使用世界模型；应将它们视为系统支撑或相邻方案，而不是已验证的世界模型—无线通信一体化方法。

依据：[6G Communication Networks Enabling Embodied Agents: Architecture and Prototype](/20251126-20261125-starter-embodied-ai-f7cae2/2605.23263v1-6g-communication-networks-enabling-embodied-agents-architecture-and-prototype)；[Mobile Embodied Agent Network &#40;MEAN&#41;: Integrated Framework, Enabling Technologies, and Task-Driven Deployment](/20251126-20261125-starter-embodied-ai-f7cae2/2610.26297v1-mobile-embodied-agent-network-mean-integrated-framework-enabling-technologies-and-task-driven-deployment)；[Empowering Embodied AI in 6G Networks: Architecture, Enablers, and Open Challenges](/20251126-20261125-starter-embodied-ai-f7cae2/2606.20592v1-empowering-embodied-ai-in-6g-networks-architecture-enablers-and-open-challenges)；[Wireless Edge-Assisted Adaptive Latent Reasoning for Vision-Language-Action Models in Physical AI](/20251126-20261125-starter-embodied-ai-f7cae2/2611.19131v1-wireless-edge-assisted-adaptive-latent-reasoning-for-vision-language-action-models-in-physical-ai)；[A Semantic Communication Approach to Fiducial Marker Processing in 5G-Enabled Edge SLAM](/20251126-20261125-starter-embodied-ai-f7cae2/2608.09620v1-a-semantic-communication-approach-to-fiducial-marker-processing-in-5g-enabled-edge-slam)

## 评测重点、已见进展与证据边界

输入材料中的评测方式包括仿真任务、机器人操作基准、测量数据、无线测试床和系统原型；不同工作衡量的对象并不一致。对世界模型，应区分预测质量与动作后果是否预测正确；有研究提出用动作扰动敏感性分析检查反事实后果建模。对无线规划，专用5G环境的测量研究显示，仅凭信道层指标推断端到端吞吐量可能产生偏差，提醒研究者直接验证与任务相关的链路表现。总体而言，材料支持的进展是出现了联合预测信道与机器人状态、信道地图、联合感知—通信—决策以及共享世界状态等具体方案；局限则包括评测场景与指标分散、模拟和现实之间的证据不等价，以及真实环境下安全、泛化和闭环可靠性仍缺乏充分说明。摘要未提供的实验细节、跨论文可比结论和外部资源在此不作补充。

依据：[Does Your World Model Know Actions Have Consequences?](/20251126-20261125-starter-embodied-ai-f7cae2/2611.15048v1-does-your-world-model-know-actions-have-consequences)；[Why Channel-Centric Models are not Enough to Predict End-to-End Performance in Private 5G: A Measurement Campaign and Case Study](/20251126-20261125-starter-embodied-ai-f7cae2/2603.08865v1-why-channel-centric-models-are-not-enough-to-predict-end-to-end-performance-in-private-5g-a-measurement-campaign-and-case-study)；[Coupled Control and Wireless World Models for Resilient Remote Robotic Control](/20251126-20261125-starter-embodied-ai-f7cae2/2609.04851v1-coupled-control-and-wireless-world-models-for-resilient-remote-robotic-control)；[Towards World Model-Empowered Integrated Sensing, Communication, and Decision for Complex Unmanned Systems](/20251126-20261125-starter-embodied-ai-f7cae2/2606.30568v1-towards-world-model-empowered-integrated-sensing-communication-and-decision-for-complex-unmanned-systems)；[Multi-Agent Embodied Autonomous Driving &#40;MAEAD&#41;: From V2X Information Exchange to Shared World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.13840v4-multi-agent-embodied-autonomous-driving-maead-from-v2x-information-exchange-to-shared-world-models)

## 建议阅读顺序

以下为建议学习顺序，不是公布时间排序。

1. [World Models for Embodied Intelligence: From Plausible to Controllable to Actionable](/20251126-20261125-starter-embodied-ai-f7cae2/2609.16697v1-world-models-for-embodied-intelligence-from-plausible-to-controllable-to-actionable) · 入门
   - 阅读理由：先用可信、可控、可行动的框架理解世界模型为何要服务于具身行为，而不只是生成未来观测。
   - 公布时间：2026-09-15（日精度）
   - arxiv · 2026-09-15（日精度）：[原文](https://arxiv.org/pdf/2609.16697v1)

2. [World Model for Robot Learning: A Comprehensive Survey](/20251126-20261125-starter-embodied-ai-f7cae2/2605.00080v1-world-model-for-robot-learning-a-comprehensive-survey) · 入门
   - 阅读理由：从机器人学习视角了解世界模型的用途、常见结合方式及相关评测范围。
   - 公布时间：2026-04-30（日精度）
   - arxiv · 2026-04-30（日精度）：[原文](https://arxiv.org/pdf/2605.00080v1) / [PDF](https://arxiv.org/pdf/2605.00080v1)

3. [Empowering Embodied AI in 6G Networks: Architecture, Enablers, and Open Challenges](/20251126-20261125-starter-embodied-ai-f7cae2/2606.20592v1-empowering-embodied-ai-in-6g-networks-architecture-enablers-and-open-challenges) · 入门
   - 阅读理由：补充具身智能与6G闭环架构的系统视角，建立通信影响实体任务的背景。
   - 公布时间：2026-05-17（日精度）
   - arxiv · 2026-05-17（日精度）：[原文](https://arxiv.org/pdf/2606.20592v1) / [PDF](https://arxiv.org/pdf/2606.20592v1)

4. [World Action Models: The Next Frontier in Embodied AI](/20251126-20261125-starter-embodied-ai-f7cae2/2605.12090v1-world-action-models-the-next-frontier-in-embodied-ai) · 进阶
   - 阅读理由：了解世界模型与动作生成结合的世界动作模型范式及其分类。
   - 公布时间：2026-05-12（日精度）
   - arxiv · 2026-05-12（日精度）：[原文](https://arxiv.org/pdf/2605.12090v1) / [PDF](https://arxiv.org/pdf/2605.12090v1)

5. [Lifting Embodied World Models for Planning and Control](/20251126-20261125-starter-embodied-ai-f7cae2/2604.26182v2-lifting-embodied-world-models-for-planning-and-control) · 进阶
   - 阅读理由：通过高层动作接口理解如何降低具身世界模型规划的动作空间复杂度。
   - 公布时间：2026-04-28（日精度）
   - arxiv · 2026-04-28（日精度）：[原文](https://arxiv.org/pdf/2604.26182v2) / [PDF](https://arxiv.org/pdf/2604.26182v2)

6. [Learning 3D Persistent Embodied World Models](/conference/neurips-2025/openreview-neurips-2025-xttbzc7o2t-learning-3d-persistent-embodied-world-models) · 进阶
   - 阅读理由：关注持久空间记忆如何应对部分可观测环境中的长时程预测与规划。
   - 公布时间：2025（年精度）
   - NeurIPS-2025-Accepted · 2025（年精度）：[官方论文集](https://papers.neurips.cc/paper_files/paper/2025/hash/970f59b22f4c72aec75174aae63c7459-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=XTTbzC7O2T)

7. [TrAct: Bridging Robot Control and Visual Prediction with Visual Tracks](/20251126-20261125-starter-embodied-ai-f7cae2/2608.24101v3-tract-bridging-robot-control-and-visual-prediction-with-visual-tracks) · 进阶
   - 阅读理由：阅读视觉轨迹如何充当控制与未来视觉预测之间的中间接口。
   - 公布时间：2026-08-25（日精度）
   - arxiv · 2026-08-25（日精度）：[原文](https://arxiv.org/pdf/2608.24101v1)
   - arxiv · 2026-08-25（日精度）：[原文](https://arxiv.org/pdf/2608.24101v2)
   - arxiv · 2026-08-25（日精度）：[原文](https://arxiv.org/pdf/2608.24101v3) / [PDF](https://arxiv.org/pdf/2608.24101v3)

8. [&#36;ω&#36;-EVA: Envision, Verify, and Act with Latent Interactive World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.09457v2--eva-envision-verify-and-act-with-latent-interactive-world-models) · 专题
   - 阅读理由：进一步了解如何在潜在空间中检查策略提出的动作后果并反馈到最终行动。
   - 公布时间：2026-06-08（日精度）
   - arxiv · 2026-06-08（日精度）：[原文](https://arxiv.org/pdf/2606.09457v2) / [PDF](https://arxiv.org/pdf/2606.09457v2)

9. [Coupled Control and Wireless World Models for Resilient Remote Robotic Control](/20251126-20261125-starter-embodied-ai-f7cae2/2609.04851v1-coupled-control-and-wireless-world-models-for-resilient-remote-robotic-control) · 专题
   - 阅读理由：这是输入中直接联合预测机器人状态和无线信道演化、并用于通信感知控制的代表工作。
   - 公布时间：2026-09-04（日精度）
   - arxiv · 2026-09-04（日精度）：[原文](https://arxiv.org/pdf/2609.04851v1)

10. [Data-Model Co-Driven Continuous Channel Map Construction: A Perceptive Foundation for Embodied Intelligent Agents in 6G Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2604.01060v1-data-model-co-driven-continuous-channel-map-construction-a-perceptive-foundation-for-embodied-intelligent-agents-in-6g-networks) · 专题
   - 阅读理由：从信道地图角度理解稀疏测量、物理模型先验和具身无线感知的结合。
   - 公布时间：2026-04-01（日精度）
   - arxiv · 2026-04-01（日精度）：[原文](https://arxiv.org/pdf/2604.01060v1) / [PDF](https://arxiv.org/pdf/2604.01060v1)

11. [Towards World Model-Empowered Integrated Sensing, Communication, and Decision for Complex Unmanned Systems](/20251126-20261125-starter-embodied-ai-f7cae2/2606.30568v1-towards-world-model-empowered-integrated-sensing-communication-and-decision-for-complex-unmanned-systems) · 专题
   - 阅读理由：考察世界模型如何把感知时效、无线通信与无人系统决策放进统一闭环。
   - 公布时间：2026-06-29（日精度）
   - arxiv · 2026-06-29（日精度）：[原文](https://arxiv.org/pdf/2606.30568v1) / [PDF](https://arxiv.org/pdf/2606.30568v1)

12. [Multi-Agent Embodied Autonomous Driving &#40;MAEAD&#41;: From V2X Information Exchange to Shared World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.13840v4-multi-agent-embodied-autonomous-driving-maead-from-v2x-information-exchange-to-shared-world-models) · 进阶
   - 阅读理由：了解V2X信息交换如何走向跨主体共享世界模型和协同行动，并留意综述指出的评测局限。
   - 公布时间：2026-06-11（日精度）
   - arxiv · 2026-06-11（日精度）：[原文](https://arxiv.org/pdf/2606.13840v4) / [PDF](https://arxiv.org/pdf/2606.13840v4)

13. [World4V2X: A Consistency-driven World Model for Robust V2X Cooperative Perception](/conference/ijcai-2026/ijcai-2026-195-world4v2x-a-consistency-driven-world-model-for-robust-v2x-cooperative-perception) · 专题
   - 阅读理由：聚焦世界模型与V2X协同感知的结合，以及历史信息和时空一致性的作用。
   - 公布时间：2026-09-16（日精度）
   - IJCAI-2026-Accepted · 2026-09-16（日精度）：[原文](https://www.ijcai.org/proceedings/2026/195) / [PDF](https://www.ijcai.org/proceedings/2026/0195.pdf)

14. [Embodied Semantic Communication for Collective Autonomous Agents: A Tutorial on Representation, Wireless Delivery, and Closed-Loop Coordination](/20251126-20261125-starter-embodied-ai-f7cae2/2609.35936v1-embodied-semantic-communication-for-collective-autonomous-agents-a-tutorial-on-representation-wireless-delivery-and-closed-loop-coordination) · 专题
   - 阅读理由：从行动导向语义表示理解多智能体通信如何支持任务中的信息对齐和闭环协作。
   - 公布时间：2026-09-28（日精度）
   - arxiv · 2026-09-28（日精度）：[原文](https://arxiv.org/pdf/2609.35936v1)

15. [6G Communication Networks Enabling Embodied Agents: Architecture and Prototype](/20251126-20261125-starter-embodied-ai-f7cae2/2605.23263v1-6g-communication-networks-enabling-embodied-agents-architecture-and-prototype) · 进阶
   - 阅读理由：了解具身智能通信架构如何从概念延伸到远程人机交互原型。
   - 公布时间：2026-05-22（日精度）
   - arxiv · 2026-05-22（日精度）：[原文](https://arxiv.org/pdf/2605.23263v1) / [PDF](https://arxiv.org/pdf/2605.23263v1)

16. [Wireless Edge-Assisted Adaptive Latent Reasoning for Vision-Language-Action Models in Physical AI](/20251126-20261125-starter-embodied-ai-f7cae2/2611.19131v1-wireless-edge-assisted-adaptive-latent-reasoning-for-vision-language-action-models-in-physical-ai) · 专题
   - 阅读理由：研究无线边缘协同推理中，执行位置、推理程度与任务和资源约束之间的权衡。
   - 公布时间：2026-11-14（日精度）
   - arxiv · 2026-11-14（日精度）：[原文](https://arxiv.org/pdf/2611.19131v1)

17. [Why Channel-Centric Models are not Enough to Predict End-to-End Performance in Private 5G: A Measurement Campaign and Case Study](/20251126-20261125-starter-embodied-ai-f7cae2/2603.08865v1-why-channel-centric-models-are-not-enough-to-predict-end-to-end-performance-in-private-5g-a-measurement-campaign-and-case-study) · 专题
   - 阅读理由：用无线测量案例检视仅依赖信道指标预测端到端通信表现可能带来的规划风险。
   - 公布时间：2026-03-09（日精度）
   - arxiv · 2026-03-09（日精度）：[原文](https://arxiv.org/pdf/2603.08865v1) / [PDF](https://arxiv.org/pdf/2603.08865v1)

18. [Does Your World Model Know Actions Have Consequences?](/20251126-20261125-starter-embodied-ai-f7cae2/2611.15048v1-does-your-world-model-know-actions-have-consequences) · 专题
   - 阅读理由：以动作扰动敏感性评测补充对世界模型预测后果能力的检验视角。
   - 公布时间：2026-11-11（日精度）
   - arxiv · 2026-11-11（日精度）：[原文](https://arxiv.org/pdf/2611.15048v1)

## 检索覆盖与论文目录

- 检索窗口：2025-11-26 ~ 2026-11-25（截止 2026-11-26，不含当天）
- 最终入选：50 篇（精读区 50 篇 · 速读区 0 篇）
- 研究需求：请帮我查找具身智能、世界模型、无线通信及三者交叉领域的相关论文 原始语义意图（必须保留已有的全部限定，仅在原需求内收窄）： Research on intelligent systems that perceive and act through interaction with physical environments. Perception methods that help robots interpret sensory data and understand their surroundings. Research on learned predictive models that represent environments and support planning or decision-making. Research on artificial intelligence systems that perceive and act through physical or simulated bodies. Research on wireless communication methods, systems, and networks. Communication systems designed to support embodied agents interacting with physical environments. Find research on embodied intelligence that connects perception, reasoning, and action in physical environments. Find methods that help robots learn reusable skills and complete tasks through interaction with their environments. Find research papers on wireless communication methods and networks for robots and embodied agents. Find research that combines embodied artificial intelligence, predictive world models, and wireless communication in integrated systems. 本次研究限定（具体研究问题）：聚集世界模型能帮助解决的具身智能中的一些问题，和无线通信具有高相关性 请生成符合原始语义意图及本次限定的英文检索词和语义查询，关键词最多4个，应体现正向限定条件，不要仅重复原来的宽泛方向，也不得丢掉原有范围限定。排除要求保留为评审语义，不宣称执行关键词NOT过滤。
- 本次细化：聚集世界模型能帮助解决的具身智能中的一些问题，和无线通信具有高相关性
- 缺失会议库存：eccv 2025、emnlp 2026

# 日报 · embodied-ai · 大礼包 (2025-11-26 ~ 2026-11-25)

- 最近生成时间：2026-11-26T06:24:53.887088+00:00
- 今日累计更新：1 次
- 今日累计推荐总数：50
- 精读区：50
- 速读区：0

## 精读区
1. [Data-Model Co-Driven Continuous Channel Map Construction: A Perceptive Foundation for Embodied Intelligent Agents in 6G Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2604.01060v1-data-model-co-driven-continuous-channel-map-construction-a-perceptive-foundation-for-embodied-intelligent-agents-in-6g-networks) （10.0/10）
2. [Multi-Agent Embodied Autonomous Driving (MAEAD): From V2X Information Exchange to Shared World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.13840v4-multi-agent-embodied-autonomous-driving-maead-from-v2x-information-exchange-to-shared-world-models) （10.0/10）
3. [Towards World Model-Empowered Integrated Sensing, Communication, and Decision for Complex Unmanned Systems](/20251126-20261125-starter-embodied-ai-f7cae2/2606.30568v1-towards-world-model-empowered-integrated-sensing-communication-and-decision-for-complex-unmanned-systems) （10.0/10）
4. [Coupled Control and Wireless World Models for Resilient Remote Robotic Control](/20251126-20261125-starter-embodied-ai-f7cae2/2609.04851v1-coupled-control-and-wireless-world-models-for-resilient-remote-robotic-control) （10.0/10）
5. [Why Channel-Centric Models are not Enough to Predict End-to-End Performance in Private 5G: A Measurement Campaign and Case Study](/20251126-20261125-starter-embodied-ai-f7cae2/2603.08865v1-why-channel-centric-models-are-not-enough-to-predict-end-to-end-performance-in-private-5g-a-measurement-campaign-and-case-study) （9.0/10）
6. [AgentComm: Semantic Communication for Embodied Agents](/20251126-20261125-starter-embodied-ai-f7cae2/2604.13558v1-agentcomm-semantic-communication-for-embodied-agents) （9.0/10）
7. [Lifting Embodied World Models for Planning and Control](/20251126-20261125-starter-embodied-ai-f7cae2/2604.26182v2-lifting-embodied-world-models-for-planning-and-control) （9.0/10）
8. [World Model for Robot Learning: A Comprehensive Survey](/20251126-20261125-starter-embodied-ai-f7cae2/2605.00080v1-world-model-for-robot-learning-a-comprehensive-survey) （9.0/10）
9. [World Action Models: The Next Frontier in Embodied AI](/20251126-20261125-starter-embodied-ai-f7cae2/2605.12090v1-world-action-models-the-next-frontier-in-embodied-ai) （9.0/10）
10. [6G Communication Networks Enabling Embodied Agents: Architecture and Prototype](/20251126-20261125-starter-embodied-ai-f7cae2/2605.23263v1-6g-communication-networks-enabling-embodied-agents-architecture-and-prototype) （9.0/10）
11. [World-Language-Action Model for Unified World Modeling, Language Reasoning, and Action Synthesis](/20251126-20261125-starter-embodied-ai-f7cae2/2606.05979v1-world-language-action-model-for-unified-world-modeling-language-reasoning-and-action-synthesis) （9.0/10）
12. [$ω$-EVA: Envision, Verify, and Act with Latent Interactive World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2606.09457v2--eva-envision-verify-and-act-with-latent-interactive-world-models) （9.0/10）
13. [Vision-Language-Action Models Meet World Models: Embodied Agentic AI for Low-Altitude Wireless Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2606.11618v1-vision-language-action-models-meet-world-models-embodied-agentic-ai-for-low-altitude-wireless-networks) （9.0/10）
14. [Empowering Embodied AI in 6G Networks: Architecture, Enablers, and Open Challenges](/20251126-20261125-starter-embodied-ai-f7cae2/2606.20592v1-empowering-embodied-ai-in-6g-networks-architecture-enablers-and-open-challenges) （9.0/10）
15. [From Passive Mirrors to Active Agents: Holonic Digital Twins for Physical AI over Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2608.06227v1-from-passive-mirrors-to-active-agents-holonic-digital-twins-for-physical-ai-over-networks) （9.0/10）
16. [A Semantic Communication Approach to Fiducial Marker Processing in 5G-Enabled Edge SLAM](/20251126-20261125-starter-embodied-ai-f7cae2/2608.09620v1-a-semantic-communication-approach-to-fiducial-marker-processing-in-5g-enabled-edge-slam) （9.0/10）
17. [ADEPT: Accelerating Dexterity via Pre-Training and Post-Training using Reinforcement Learning](/20251126-20261125-starter-embodied-ai-f7cae2/2608.19182v1-adept-accelerating-dexterity-via-pre-training-and-post-training-using-reinforcement-learning) （9.0/10）
18. [Beyond Instance Slots: Semantically Rich World Models for Physical Interaction Planning](/20251126-20261125-starter-embodied-ai-f7cae2/2608.22294v1-beyond-instance-slots-semantically-rich-world-models-for-physical-interaction-planning) （9.0/10）
19. [TrAct: Bridging Robot Control and Visual Prediction with Visual Tracks](/20251126-20261125-starter-embodied-ai-f7cae2/2608.24101v3-tract-bridging-robot-control-and-visual-prediction-with-visual-tracks) （9.0/10）
20. [Spatially Aware World Action Model via Geometric Latent Diffusion](/20251126-20261125-starter-embodied-ai-f7cae2/2609.02531v1-spatially-aware-world-action-model-via-geometric-latent-diffusion) （9.0/10）
21. [Modality-Decoupled Federated Learning for Privacy-Preserving Embodied Intelligence in 6G](/20251126-20261125-starter-embodied-ai-f7cae2/2609.09591v1-modality-decoupled-federated-learning-for-privacy-preserving-embodied-intelligence-in-6g) （9.0/10）
22. [CausalWM: Causal Chain-of-Thought Reasoning for Embodied World Model](/20251126-20261125-starter-embodied-ai-f7cae2/2609.23184v2-causalwm-causal-chain-of-thought-reasoning-for-embodied-world-model) （9.0/10）
23. [FRESHLATENT: Channel-Aware Latent Adaptation for Resource-Constrained Embodied VLM Perception](/20251126-20261125-starter-embodied-ai-f7cae2/2609.30629v1-freshlatent-channel-aware-latent-adaptation-for-resource-constrained-embodied-vlm-perception) （9.0/10）
24. [AquaWAM: A Dynamics-aware World Action Model for Underwater Embodied Agents](/20251126-20261125-starter-embodied-ai-f7cae2/2609.33299v2-aquawam-a-dynamics-aware-world-action-model-for-underwater-embodied-agents) （9.0/10）
25. [Embodied Semantic Communication for Collective Autonomous Agents: A Tutorial on Representation, Wireless Delivery, and Closed-Loop Coordination](/20251126-20261125-starter-embodied-ai-f7cae2/2609.35936v1-embodied-semantic-communication-for-collective-autonomous-agents-a-tutorial-on-representation-wireless-delivery-and-closed-loop-coordination) （9.0/10）
26. [One from Infinity: Actualizing Futures from Pretrained World Models into Robot Actions](/20251126-20261125-starter-embodied-ai-f7cae2/2609.36413v3-one-from-infinity-actualizing-futures-from-pretrained-world-models-into-robot-actions) （9.0/10）
27. [Rethinking Representations for World-Action Modeling](/20251126-20261125-starter-embodied-ai-f7cae2/2609.38163v1-rethinking-representations-for-world-action-modeling) （9.0/10）
28. [Skill2Real: Agentic Skill Learning for Zero-Shot Sim-to-Real Robot Manipulation](/20251126-20261125-starter-embodied-ai-f7cae2/2610.02788v1-skill2real-agentic-skill-learning-for-zero-shot-sim-to-real-robot-manipulation) （9.0/10）
29. [KineWorld: Action-Induced Transport Fields for Embodied World Modeling](/20251126-20261125-starter-embodied-ai-f7cae2/2610.06349v2-kineworld-action-induced-transport-fields-for-embodied-world-modeling) （9.0/10）
30. [Mobile Embodied Agent Network (MEAN): Integrated Framework, Enabling Technologies, and Task-Driven Deployment](/20251126-20261125-starter-embodied-ai-f7cae2/2610.26297v1-mobile-embodied-agent-network-mean-integrated-framework-enabling-technologies-and-task-driven-deployment) （9.0/10）
31. [Embodied AI for Radio Mapping: From Solo to Swarm](/20251126-20261125-starter-embodied-ai-f7cae2/2611.00770v1-embodied-ai-for-radio-mapping-from-solo-to-swarm) （9.0/10）
32. [Does Your World Model Know Actions Have Consequences?](/20251126-20261125-starter-embodied-ai-f7cae2/2611.15048v1-does-your-world-model-know-actions-have-consequences) （9.0/10）
33. [Wireless Edge-Assisted Adaptive Latent Reasoning for Vision-Language-Action Models in Physical AI](/20251126-20261125-starter-embodied-ai-f7cae2/2611.19131v1-wireless-edge-assisted-adaptive-latent-reasoning-for-vision-language-action-models-in-physical-ai) （9.0/10）
34. [World Modeling Makes a Better Planner: Dual Preference Optimization for Embodied Task Planning](/conference/acl-2025/anthology-2025acl-long1044-world-modeling-makes-a-better-planner-dual-preference-optimization-for-embodied-task-planning) （9.0/10）
35. [Navigation World Models](/conference/cvpr-2025/cvpr-2025-bar-navigation-world-models-cvpr-2025-paper-navigation-world-models) （9.0/10）
36. [BIP3D: Bridging 2D Images and 3D Perception for Embodied Intelligence](/conference/cvpr-2025/cvpr-2025-lin-bip3d-bridging-2d-images-and-3d-perception-for-embodied-intelligence-cvpr-2025-paper-bip3d-bridging-2d-images-and-3d-perception-for-embodied-intelligence) （9.0/10）
37. [World4V2X: A Consistency-driven World Model for Robust V2X Cooperative Perception](/conference/ijcai-2026/ijcai-2026-195-world4v2x-a-consistency-driven-world-model-for-robust-v2x-cooperative-perception) （9.0/10）
38. [COMBO: Compositional World Models for Embodied Multi-Agent Cooperation](/conference/iclr-2025/openreview-iclr-2025-yxryykb1im-combo-compositional-world-models-for-embodied-multi-agent-cooperation) （9.0/10）
39. [FOUNDER: Grounding Foundation Models in World Models for Open-Ended Embodied Decision Making](/conference/icml-2025/openreview-icml-2025-utt5otyiwm-founder-grounding-foundation-models-in-world-models-for-open-ended-embodied-decision-making) （9.0/10）
40. [Learning 3D Persistent Embodied World Models](/conference/neurips-2025/openreview-neurips-2025-xttbzc7o2t-learning-3d-persistent-embodied-world-models) （9.0/10）
41. [A Tutorial on World Models and Physical AI](/20251126-20261125-starter-embodied-ai-f7cae2/2606.12783v1-a-tutorial-on-world-models-and-physical-ai) （8.0/10）
42. [From Traditional Automation to Embodied Wireless Intelligence: Vision-Language-Action Empowered Physics-Aware Communication Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2606.13458v2-from-traditional-automation-to-embodied-wireless-intelligence-vision-language-action-empowered-physics-aware-communication-networks) （8.0/10）
43. [Edge-Native Embodied Intelligence for Action-Aware Wireless Edge Networks](/20251126-20261125-starter-embodied-ai-f7cae2/2608.17774v1-edge-native-embodied-intelligence-for-action-aware-wireless-edge-networks) （8.0/10）
44. [Toward Unified Robot Learning: Bridging Representation, Vision-Language-Action, and World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2609.03927v1-toward-unified-robot-learning-bridging-representation-vision-language-action-and-world-models) （8.0/10）
45. [World Models for Embodied Intelligence: From Plausible to Controllable to Actionable](/20251126-20261125-starter-embodied-ai-f7cae2/2609.16697v1-world-models-for-embodied-intelligence-from-plausible-to-controllable-to-actionable) （8.0/10）
46. [EmbodiedWorld-200K: Toward Embodied World Agents via Embodied-Planning Dataset and Interactive World Models](/20251126-20261125-starter-embodied-ai-f7cae2/2610.25959v2-embodiedworld-200k-toward-embodied-world-agents-via-embodied-planning-dataset-and-interactive-world-models) （8.0/10）
47. [The World Model Planning Accelerator (WMPA): Hardware-Algorithm Co-Design for Embedded AI in Robotics](/20251126-20261125-starter-embodied-ai-f7cae2/2611.10316v1-the-world-model-planning-accelerator-wmpa-hardware-algorithm-co-design-for-embedded-ai-in-robotics) （8.0/10）
48. [$\Sigma$-LeWM: Learning World Models via S-Information for Robot Control](/20251126-20261125-starter-embodied-ai-f7cae2/2611.12732v1-sigma-lewm-learning-world-models-via-s-information-for-robot-control) （8.0/10）
49. [WorldWeave: Rethinking Embodied Navigation through Cross-Task World Modeling](/20251126-20261125-starter-embodied-ai-f7cae2/2611.28553v1-worldweave-rethinking-embodied-navigation-through-cross-task-world-modeling) （8.0/10）
50. [Dream to Manipulate: Compositional World Models Empowering Robot Imitation Learning with Imagination](/conference/iclr-2025/openreview-iclr-2025-3rslw9ysgk-dream-to-manipulate-compositional-world-models-empowering-robot-imitation-learning-with-imagination) （8.0/10）

## 速读区
- 本次无速读推荐。

---
使用键盘方向键可在日报/论文之间快速切换。
