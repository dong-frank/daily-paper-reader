---
title: Learning 3D Persistent Embodied World Models
title_zh: 学习三维持久化具身世界模型
authors: "Siyuan Zhou, Yilun Du, Yuncong Yang, Lei Han, Peihao Chen, Dit-Yan Yeung, Chuang Gan"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/970f59b22f4c72aec75174aae63c7459-Paper-Conference.pdf"
tags: ["query:embodied-ai"]
score: 9.0
evidence: 构建持久具身世界模型，模拟动作效果并支持连贯的长时程规划
tldr: 基于视频的世界模型常受当前可见图像限制，难以记住先前观察到但暂时被遮挡的场景内容，因此复杂环境中的长时程规划容易前后不一致。本文提出持久具身世界模型，在视频扩散生成过程中显式记忆此前生成的内容，并预测动作影响下的RGB-D视频。该设计旨在增强部分可观测场景中的长期模拟一致性，使智能体能更可靠地预想行动后果并制定计划。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-xttbzc7o2t
canonical_id: "work:926dba2448a22c4c56c3599f"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/970f59b22f4c72aec75174aae63c7459-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/970f59b22f4c72aec75174aae63c7459-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 5273, \"height\": 2978}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1775, \"height\": 828}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-004.webp\", \"caption\": \"\", \"page\": 5, \"index\": 4, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-006.webp\", \"caption\": \"\", \"page\": 5, \"index\": 6, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 2048, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 2048, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-017.webp\", \"caption\": \"\", \"page\": 5, \"index\": 17, \"width\": 2048, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-025.webp\", \"caption\": \"\", \"page\": 6, \"index\": 25, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-026.webp\", \"caption\": \"\", \"page\": 6, \"index\": 26, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-027.webp\", \"caption\": \"\", \"page\": 6, \"index\": 27, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-028.webp\", \"caption\": \"\", \"page\": 6, \"index\": 28, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-029.webp\", \"caption\": \"\", \"page\": 6, \"index\": 29, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-030.webp\", \"caption\": \"\", \"page\": 6, \"index\": 30, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-031.webp\", \"caption\": \"\", \"page\": 6, \"index\": 31, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-032.webp\", \"caption\": \"\", \"page\": 6, \"index\": 32, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-033.webp\", \"caption\": \"\", \"page\": 6, \"index\": 33, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-034.webp\", \"caption\": \"\", \"page\": 6, \"index\": 34, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-035.webp\", \"caption\": \"\", \"page\": 6, \"index\": 35, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-036.webp\", \"caption\": \"\", \"page\": 6, \"index\": 36, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-037.webp\", \"caption\": \"\", \"page\": 6, \"index\": 37, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-038.webp\", \"caption\": \"\", \"page\": 6, \"index\": 38, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-039.webp\", \"caption\": \"\", \"page\": 6, \"index\": 39, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-040.webp\", \"caption\": \"\", \"page\": 6, \"index\": 40, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-041.webp\", \"caption\": \"\", \"page\": 6, \"index\": 41, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-042.webp\", \"caption\": \"\", \"page\": 6, \"index\": 42, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-043.webp\", \"caption\": \"\", \"page\": 6, \"index\": 43, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-044.webp\", \"caption\": \"\", \"page\": 6, \"index\": 44, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-045.webp\", \"caption\": \"\", \"page\": 6, \"index\": 45, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-046.webp\", \"caption\": \"\", \"page\": 6, \"index\": 46, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-047.webp\", \"caption\": \"\", \"page\": 6, \"index\": 47, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-048.webp\", \"caption\": \"\", \"page\": 6, \"index\": 48, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-049.webp\", \"caption\": \"\", \"page\": 6, \"index\": 49, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-050.webp\", \"caption\": \"\", \"page\": 6, \"index\": 50, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-051.webp\", \"caption\": \"\", \"page\": 6, \"index\": 51, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-052.webp\", \"caption\": \"\", \"page\": 6, \"index\": 52, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-053.webp\", \"caption\": \"\", \"page\": 6, \"index\": 53, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-054.webp\", \"caption\": \"\", \"page\": 6, \"index\": 54, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-055.webp\", \"caption\": \"\", \"page\": 6, \"index\": 55, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-056.webp\", \"caption\": \"\", \"page\": 6, \"index\": 56, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-057.webp\", \"caption\": \"\", \"page\": 6, \"index\": 57, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-058.webp\", \"caption\": \"\", \"page\": 7, \"index\": 58, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-059.webp\", \"caption\": \"\", \"page\": 7, \"index\": 59, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-060.webp\", \"caption\": \"\", \"page\": 7, \"index\": 60, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-061.webp\", \"caption\": \"\", \"page\": 7, \"index\": 61, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-062.webp\", \"caption\": \"\", \"page\": 7, \"index\": 62, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-063.webp\", \"caption\": \"\", \"page\": 7, \"index\": 63, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-064.webp\", \"caption\": \"\", \"page\": 7, \"index\": 64, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-065.webp\", \"caption\": \"\", \"page\": 7, \"index\": 65, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-066.webp\", \"caption\": \"\", \"page\": 7, \"index\": 66, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-067.webp\", \"caption\": \"\", \"page\": 7, \"index\": 67, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-068.webp\", \"caption\": \"\", \"page\": 7, \"index\": 68, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-069.webp\", \"caption\": \"\", \"page\": 7, \"index\": 69, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-070.webp\", \"caption\": \"\", \"page\": 7, \"index\": 70, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-071.webp\", \"caption\": \"\", \"page\": 7, \"index\": 71, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-072.webp\", \"caption\": \"\", \"page\": 7, \"index\": 72, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-073.webp\", \"caption\": \"\", \"page\": 7, \"index\": 73, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-074.webp\", \"caption\": \"\", \"page\": 8, \"index\": 74, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-075.webp\", \"caption\": \"\", \"page\": 8, \"index\": 75, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-076.webp\", \"caption\": \"\", \"page\": 8, \"index\": 76, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-077.webp\", \"caption\": \"\", \"page\": 8, \"index\": 77, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-078.webp\", \"caption\": \"\", \"page\": 8, \"index\": 78, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-079.webp\", \"caption\": \"\", \"page\": 8, \"index\": 79, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-080.webp\", \"caption\": \"\", \"page\": 8, \"index\": 80, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-081.webp\", \"caption\": \"\", \"page\": 8, \"index\": 81, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-082.webp\", \"caption\": \"\", \"page\": 8, \"index\": 82, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-083.webp\", \"caption\": \"\", \"page\": 8, \"index\": 83, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-084.webp\", \"caption\": \"\", \"page\": 20, \"index\": 84, \"width\": 1610, \"height\": 645}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-085.webp\", \"caption\": \"\", \"page\": 21, \"index\": 85, \"width\": 2560, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-086.webp\", \"caption\": \"\", \"page\": 21, \"index\": 86, \"width\": 2560, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-087.webp\", \"caption\": \"\", \"page\": 21, \"index\": 87, \"width\": 2560, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-088.webp\", \"caption\": \"\", \"page\": 21, \"index\": 88, \"width\": 2560, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-089.webp\", \"caption\": \"\", \"page\": 22, \"index\": 89, \"width\": 4608, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-090.webp\", \"caption\": \"\", \"page\": 22, \"index\": 90, \"width\": 4608, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-091.webp\", \"caption\": \"\", \"page\": 22, \"index\": 91, \"width\": 4608, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-092.webp\", \"caption\": \"\", \"page\": 22, \"index\": 92, \"width\": 4608, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-xttbzc7o2t/fig-093.webp\", \"caption\": \"\", \"page\": 22, \"index\": 93, \"width\": 4608, \"height\": 512}]"
motivation: 只依赖当前图像的视频世界模型缺少场景记忆，难以在部分观测环境中维持长期规划一致性。
method: 在具身视频扩散模型中加入显式内容记忆，并生成动作影响下的RGB-D未来视频。
result: 持久记忆设计旨在提升复杂场景中长时程模拟的一致性与连贯性。
conclusion: 记住未当前可见的场景信息，有助于智能体预测行动后果并规划未来行为。
---

## 摘要
模拟未来行动对世界产生的影响，是智能具身智能体的一项关键能力，使其能够预判行动后果并据此制定计划。尽管已有大量研究探索如何利用视频模型构建此类世界模型，但这些模型往往具有短视性，无法记忆当前观测图像未能呈现的场景内容，因此智能体难以在场景中许多部分仅被部分观测的复杂环境中制定连贯的长时程计划。我们提出一种新型持久化具身世界模型，它能够显式记忆先前生成的内容，从而实现连贯性更强的长时程模拟。在生成过程中，我们的视频扩散模型会预测智能体未来观测到的 RGB-D 视频，并将生成结果汇总为环境的持久化三维地图。通过以该三维空间地图为视频模型提供条件，我们展示了视频世界模型如何忠实模拟世界中已观测和未观测的部分。最后，我们展示了该世界模型在下游具身应用中的有效性，使智能体能够进行有效规划并学习策略。

## Abstract
The ability to simulate the effects of future actions on the world is a crucial ability of intelligent embodied agents, enabling agents to anticipate the effects of their actions and make plans accordingly. While a large body of existing work has explored how to construct such world models using video models, they are often myopic in nature, without any memory of a scene not captured by currently observed images, preventing agents from making consistent long-horizon plans in complex environments where many parts of the scene are partially observed. We introduce a new persistent embodied world model with an explicit memory of previously generated content, enabling much more consistent long-horizon simulation. During generation time, our video diffusion model predicts RGB-D video of the future observations of the agent. This generation is then aggregated into a persistent 3D map of the environment. By conditioning the video model on this 3D spatial map, we illustrate how this enables video world models to faithfully simulate both seen and unseen parts of the world. Finally, we illustrate the efficacy of such a world model in downstream embodied applications, enabling effective planning and policy learning.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究问题：**视频生成式世界模型可以根据智能体动作预测未来观测，但通常主要依赖当前图像或短视频上下文。当场景中的物体或空间结构移出视野后，模型可能无法保留相关信息；智能体再次到达该位置时，生成内容便可能与先前观测矛盾。
- **研究动机：**在导航等具身任务中，智能体需要在部分可观测环境里进行长时程规划。若世界模型不能记住已观察区域，模拟出的未来就不够可靠，进而影响行动选择与策略学习。
- **整体思路：**论文提出 **Persistent Embodied World Model（持久化具身世界模型）**，将显式的三维场景记忆接入视频扩散模型。模型预测动作引导下的未来 RGB-D 视频，并将生成结果持续整合进三维地图，以便之后生成时重新利用已观察到的空间与语义信息。

## 2. 方法论

### 核心思想

模型以当前 RGB-D 观测、动作以及三维特征地图为条件，生成智能体执行动作后的未来观测。生成的视频及其深度、相机位姿随后用于更新地图，形成“**根据记忆生成—将生成结果写回记忆**”的迭代过程。

### 关键技术

1. **动作与相机运动表示**
   - 将导航动作（如前进、后退、左转、右转）转换为相对相机位姿变化。
   - 使用 Plücker 射线嵌入表达相机几何信息，并将其下采样后与视频潜变量拼接，以增强生成对相机运动和像素级变化的控制。
   - 论文提到非相机类交互动作也可单独编码，但主要实验聚焦导航。

2. **RGB-D 视频生成**
   - 以 CogVideoX 为视频扩散模型骨干，生成 RGB 与深度视频，而不只生成 RGB。
   - RGB 和深度分别经 3D VAE 编码，再在模型输入、输出端扩展通道，以利用深度提供的几何线索。
   - 训练目标是扩散模型的噪声预测损失；第二阶段的目标是在加入地图条件后继续预测扩散噪声。

3. **三维 DINO 特征地图**
   - 使用 DINOv2 从观测图像提取特征。
   - 根据深度、相机内参和外参，将图像特征反投影到世界坐标系的三维网格中；每个网格通过最大池化聚合特征，并加入三维位置编码。
   - 地图随生成过程增量更新，因而可以保存当前视野之外的已观测内容。
   - 文中给出的地图网格配置为 \(256\times32\times256\times384\)，单元尺寸为 \(0.25\text{m}\times1\text{m}\times0.25\text{m}\)。

4. **记忆模块与训练流程**
   - 在 CogVideoX 的 Transformer 块之后插入记忆模块，通过交叉注意力让视频隐藏状态读取三维地图特征。
   - 视频状态与地图状态使用独立的专家自适应 LayerNorm；相机嵌入也提供给隐藏状态，帮助模型把图像内容与地图位置对应起来。
   - 训练分两阶段：
     1. 微调 CogVideoX，使其适配数据域、理解动作/相机条件并生成 RGB-D 视频。
     2. 冻结视频模型主体，只训练记忆模块，使其利用三维地图，同时尽量保留原有生成能力。
   - 生成后，系统依据生成视频的深度和相机位姿构建新地图内容，再与已有地图聚合。

### 下游使用方式

- **轨迹排序：**用模型模拟候选动作轨迹，依据生成末帧与目标图像的 LPIPS 相似度排序。
- **模型预测控制（MPC）：**采样动作序列、模拟未来观测、计算代价，再迭代更新动作分布。
- **策略学习：**在新环境中用少量图像初始化地图，利用世界模型生成交互轨迹，再通过目标重标记等方式训练策略。

## 3. 实验设计

### 数据集与场景

- 数据在 **Habitat Simulation** 中收集，场景来自 **HM3D**，约有 1,000 个室内场景。
- 数据集约包含 **50,000 条轨迹**，单条轨迹最多 500 步；轨迹通过在场景中随机采样起点和终点并沿最短路径行走获得。
- 作者说明按训练场景和测试场景划分，但所给正文摘录没有列出具体划分数量。
- 数据包含深度，场景覆盖多房间环境；作者指出其导航数据也可扩展到交互任务，但论文的主要实证仍以导航为主。

### 评测任务、指标与对比方法

- **视频生成质量与一致性：**比较 PSNR、SSIM、LPIPS、FVD、DreamSim 和场景重访一致性 SRC。
  - 对比方法包括 NWM（Navigation World Model）、Image Memory、Ours (w/o depth)、Ours (w/ 2D-Map) 和完整模型。
  - NWM 原论文代码与架构未公开，作者据称基于相近的视频扩散架构自行实现；各基线被配置为参数量相当，NWM 使用空记忆作为条件。
- **轨迹排序：**使用 NoMaD 生成 8 条或 16 条候选轨迹，并比较 NoMaD、NWM 与本文模型；指标为 ATE、RPE 和 SIM。
- **MPC：**从离散动作空间采样动作块，报告 SIM 随优化迭代变化的结果。
- **策略学习：**在新环境中用少量图像建立记忆，再比较本文模型与 NWM 支持策略学习的效果。
- **长视频与未见场景：**展示自回归生成 112 帧的视频，以及模型在未见场景中的定性生成结果。
- **消融实验：**比较不同地图体素大小，以及点云、CLIP 特征和 DINO 特征等三维表示。

## 4. 资源与算力

- 训练使用 **8 张 NVIDIA H100 GPU**，视频扩散模型训练约 **3 天**。
- 推理采用 **50 步 DDIM 采样**；生成 9 帧视频约需 **5 秒**。
- 记忆模块总计约新增 **10 亿个参数**，这是较大的模型与算力开销。
- 摘录没有进一步给出 H100 的显存规格、各阶段分别耗时、完整实验总 GPU 时数或各下游实验的资源消耗，因此资源估算仍不够细化。

## 5. 实验数量与充分性

- 从实验类型看，论文覆盖了约 **6 类主要验证**：视频质量、场景重访一致性、轨迹排序、MPC、策略学习，以及长视频/未见场景展示。
- 另有两组明确的消融方向：
  - **地图分辨率：**体素配置 128、256、384。
  - **地图表示：**点云、CLIP 特征、DINO 特征。
- 主文称结果报告 **三个随机种子**的误差范围；这为结果稳定性提供了一定信息。
- **总体评价：**实验能支持论文关于三维记忆有助于生成一致性、并可用于规划的核心主张；不仅报告视频指标，也进行了下游具身任务验证。
- **充分性边界：**数据主要来自 Habitat/HM3D 仿真环境，未见场景结果以定性展示为主；没有展示大规模真实机器人验证。不同场景划分、显著性检验及各类下游实验的完整细节在给定摘录中有限，因而不能据此充分判断模型在真实世界中的稳健性。
- **公平性方面：**作者控制了基线参数量，并使用多种有记忆和无记忆基线；但 NWM 是作者自行实现而非直接复现官方实现，这会带来实现差异的潜在影响。论文也表示代码与数据计划未来发布，当前独立复现能力受到限制。

## 6. 主要结论与发现

- 在视频生成评测中，完整模型报告 **PSNR 22.5、SSIM 0.76、LPIPS 0.16、FVD 92、DreamSim 0.086、SRC 81.7**，整体优于表中其他基线。
- 消融结果显示，加入二维地图、深度信息和三维记忆表示均有帮助；完整模型优于不使用深度或使用二维地图的版本。DINO 特征表示也优于所比较的点云和 CLIP 表示。
- 在轨迹排序上，本文模型相较对应的 NWM 设置取得更好的 ATE、RPE 和 SIM；论文还报告 MPC 随采样优化能够提升表现，并在新环境策略学习实验中观察到收益。
- 作者展示了 112 帧长序列和未见场景中的生成案例，说明增量地图记忆可支持较长时段的场景一致性；但这些展示不应等同于对真实环境中长期稳定性的全面验证。

## 7. 优点

- **针对的问题明确：**抓住视频世界模型在部分可观测环境中的记忆缺失问题，并将记忆表示与三维空间结构联系起来。
- **方法链条完整：**把动作控制、相机几何、深度生成、三维地图构建、生成后地图更新整合进统一流程。
- **利用预训练生成能力：**以 CogVideoX 为基础，并采用分阶段训练、冻结主干的方式加入地图记忆，避免直接对大型视频模型和地图联合训练。
- **实证覆盖多层次：**除图像/视频相似度外，还测试重访一致性、候选轨迹排序、MPC 和策略学习，尝试验证对具身任务的实际价值。
- **提供了有针对性的消融：**比较深度、二维/三维地图、地图表示及体素大小，有助于分析各组件贡献。

## 8. 不足与局限

- **真实世界验证不足：**主要数据来自仿真室内场景；未见场景的结果主要为定性展示，尚不能证明方法在真实传感器噪声、光照变化和定位误差下同样有效。
- **依赖深度与位姿信息：**建图和特征反投影依赖深度、相机内外参及可靠的位姿估计。作者提出可用预训练深度模型补足无深度数据，但这并未在主要实验中验证。
- **动态场景建模能力有限：**作者明确指出地图没有建模环境随时间变化，因此对移动物体、动态交通或持续变化的室内场景支持不足。
- **应用验证仍偏导航：**尽管方法设计可扩展到交互命令，文中的核心实验主要围绕导航，不能据此断言其已验证物体操作等更复杂交互任务。
- **算力与模型规模较高：**约 10 亿新增记忆参数、8 张 H100 训练约 3 天，可能限制资源有限团队的训练和部署；地图规模及其运行时开销也值得进一步报告。
- **基线复现与开放性有限：**NWM 由作者自行实现，可能存在实现差异；论文检查表说明代码和数据尚未开放，需待后续发布后才能进一步检验可复现性。
- **评测指标有局限：**PSNR、SSIM、LPIPS、FVD 和 SRC 等指标可以衡量视觉质量或特征一致性，但并不直接等价于几何准确、物理可行或规划安全；规划评测也不能完全代表真实机器人闭环性能。
- **安全部署仍需防护：**如果模拟结果与真实环境不符，机器人可能据此采取危险动作。论文提到可通过碰撞检测缓解风险，但尚未展示完整的安全机制。

（完）
