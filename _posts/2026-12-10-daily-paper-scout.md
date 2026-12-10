---
layout: post
title: "每日論文雷達｜2026-12-10"
date: 2026-12-10 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-10
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次檢索共爬取 1,530 篇論文，經過重複刪除與候選過濾後，總計評估 250 篇，最終精選出 18 篇高價值研究（包含 3 篇 Must-Read 突破亮點論文與 15 篇 Highly Relevant 核心論文）。

---

## Must-Read

### 1. LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze
- **作者**：Fan Yang, David Hoeller, Mitja Alge, Dylan Vogel, Julian Nubert
- **來源**：[arXiv:2612.15247](https://arxiv.org/abs/2612.15247)
- **技術突破點與啟發**：
  過去人形機器人在複雜地形上的導航與移動通常依賴多模組串接（感知、規劃、移動分開）或多階段師生訓練架構。本文提出 LoNG，首次在單一策略與單一訓練階段中，直接端到端學習「人形 locomotion、navigation 與 gaze（凝視點）」三位一體的行為，且完全不需要人類動作參考、教師策略或預訓練模組。其核心創新在於目標函數中明確解耦了不同時間尺度的決策（例如毫秒級的平衡修正與秒級的路線選擇），為具身代理在動態環境下的全身協調開創了新範式。

### 2. SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation
- **作者**：Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You
- **來源**：[arXiv:2612.14607](https://arxiv.org/abs/2612.14607)
- **技術突破點與啟發**：
  訓練通用具身智慧代理需要極大規模的閉環互動，但現有模擬器常受限於沉重的圖形渲染管線，導致渲染與物理計算耦合而面臨「視覺並行性牆」。SpatialRT 提出了一個獨立的純 CUDA 渲染引擎，將物理模擬與視覺渲染完全解耦，並搭配 city-scale 的互動世界 SpatialWorld，實現超過 200 倍的加速。這項突破大幅緩解了線上訓練時的運算瓶頸，對未來大規模 Sim-to-Real 具身模型訓練具有極高的實用價值。

### 3. FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation
- **作者**：Zizhe Wang, Yi Huang, Jia Deng, Jianing Li
- **來源**：[arXiv:2612.14717](https://arxiv.org/abs/2612.14717)
- **技術突破點與啟發**：
  基於 10-30 Hz RGB 相機的視覺-語言-動作（VLA）模型在面對高速動態操作或極端低光環境時，經常遭遇嚴重的運動模糊與訊雜比崩潰。FlashVLA 提出一種非同步的 Event-VLA 架構，將預訓練的 VLM 骨幹錨定至 50 Hz 的 5-bin 事件體素串流，並透過事件錨定殘差融合與維納閘控機制（Wiener-Gated Asynchronous Fusion），在沒有場景閾值限制下兼顧物理可靠性。這為機器人在極端照明與高速動態場景中的視覺操作提供了強大的新解法。

---

## Highly Relevant

### 1. EXSM: A Compiled Physical Self-Model Framework for Embodied Foundation Models
- **作者**：Qibin Gu, Yunfeng Yan
- **來源**：[arXiv:2612.14455](https://arxiv.org/abs/2612.14455)
- **核心亮點**：提出 EXSM 框架，從機器人的 URDF、物理定律庫和控制器配置中編譯出具備型別與可執行性的實體自我模型，解決通用 VLA 模型對本體力學認知不足的問題。

### 2. Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations
- **作者**：Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang
- **來源**：[arXiv:2612.13810](https://arxiv.org/abs/2612.13810)
- **核心亮點**：提出分層的具身架構，透過頂層委託與底層升級，解耦隨需認知層與全天候感知-動作核心，平衡持續運作時的反應速度與計算成本。

### 3. RallyTT: A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis
- **作者**：Qilin Wang, Ziteng Feng, Yuming Chen, Yinghao Huang
- **來源**：[arXiv:2612.14158](https://arxiv.org/abs/2612.14158)
- **核心亮點**：推出 RallyTT 包含 1,513 個序列與超過 200 萬幀的全身桌球動態捕捉資料集，填補了物理基底人形控制在高速多技能互動上的資料缺口。

### 4. Large Language Models Can Edit Robot Policies in Weight Space
- **作者**：Sungmin Cho, Jangwon Kim, Soohee Han
- **來源**：[arXiv:2612.14417](https://arxiv.org/abs/2612.14417)
- **核心亮點**：提出 EDIT 框架，讓大型語言模型在推論時直接修改已部署移動策略的神經網路權重（無需透過反向傳播），實現高階推理與低階控制的緊密結合。

### 5. RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding
- **作者**：Bingxuan Li, Yizhuo Wu, Siqi Song, Rui Yang, Tong Zhang
- **來源**：[arXiv:2612.15093](https://arxiv.org/abs/2612.15093)
- **核心亮點**：利用凍結 VLM 內部注意力機制已編碼的空間與動作資訊，透過輕量級探針直接讀取連續動作目標，避開生成程式碼或調用工具帶來的延遲。

### 6. Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use
- **作者**：Xvyuan Liu, Honglin Zhang, Zhiheng Zheng, Zhaolu Wang, Zhuohang Li
- **來源**：[arXiv:2612.15470](https://arxiv.org/abs/2612.15470)
- **核心亮點**：透過高效強化學習將通用 VLM 轉化為原生的 robot-use 代理，解決過去對話歷史過長造成的脈絡極限與高昂計算成本。

### 7. From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel
- **作者**：Aliasghar Arab, Farshad Khorrami
- **來源**：[arXiv:2612.14151](https://arxiv.org/abs/2612.14151)
- **核心亮點**：提出「Earned-Authority Apprenticeship」，讓人形機器人從說明書的模糊規則出發，透過保留先前技能憑證的約束強化學習學會自平衡車騎乘。

### 8. The Missing Data for Human-Interactive Physical Intelligence: Wearable-Free Human Real2Sim2Real
- **作者**：Sookwan Han, Junsu Kim, Sihun Lim, Hoseung Choi, Haeun Ji
- **來源**：[arXiv:2612.14294](https://arxiv.org/abs/2612.14294)
- **核心亮點**：提出無需穿戴設備的室內真實互動資料收集與 Real2Sim2Real 重建技術，記錄長達 13.8 小時的自然人機互動物理雙胞胎數據。

### 9. MobileRUA: An Agent Framework for Household Mobile Manipulation
- **作者**：Zetian Song, Yijin Wang, Qize Yu, Yue Chen, Minghua He
- **來源**：[arXiv:2612.14377](https://arxiv.org/abs/2612.14377)
- **核心亮點**：結合空間提示、離線語言先驗與兩層式原語，解決家用移動操作中視角遮蔽與推理速度緩慢的問題。

### 10. NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics
- **作者**：Weyl Lu, Shaoxiong Yao, Gao Zhu, Weijie Lai, Yubei Chen
- **來源**：[arXiv:2612.14423](https://arxiv.org/abs/2612.14423)
- **核心亮點**：推出 NablaEngine，結合 MuJoCo 凸性軟接觸動態的隱式微分，為機器人學習與系統辨識提供高效且精確的接觸梯度模擬。

### 11. Hierarchical Central Pattern Generators for Zero-Shot Multi-Task Transfer of Evolved Morphologies and Controllers
- **作者**：Kevin Godin-Dubois, Anna V. Kononova, Anil Yaman
- **來源**：[arXiv:2612.14470](https://arxiv.org/abs/2612.14470)
- **核心亮點**：建立基於中樞模式發生器（CPG）的三層架構，使對稱形態機器人能夠在零樣本下完成路徑跟隨與搬運等多任務轉移。

### 12. RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs
- **作者**：Sungwoong Kim, Donghoon Kang, Jaemin Lee, Sangjun Park, Minhyeok Oh
- **來源**：[arXiv:2612.14646](https://arxiv.org/abs/2612.14646)
- **核心亮點**：提出 Isaac Sim 中的實體密室逃脫基準測試，透過替換規劃器或執行器來精準診斷雙系統 VLA 的失敗根源。

### 13. Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work
- **作者**：Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, Bolin Ding
- **來源**：[arXiv:2612.15352](https://arxiv.org/abs/2612.15352)
- **核心亮點**：推出機器人每日考試（RDE）基準，評估代理在六大真實工作場景中連續 10 天的持續互動與跨日自我改進能力。

### 14. MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies
- **作者**：Yifan Liu, Fangyi Dai, Shiyuan Wang, Jiacai Wang, Changxin Huang
- **來源**：[arXiv:2612.14899](https://arxiv.org/abs/2612.14899)
- **核心亮點**：提出多地形機器人世界模型（MT-RWM），結合地形幾何編碼器與動作動態預測，大幅提升四足移動策略的樣本效率。

### 15. Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies
- **作者**：William Thibault, William Melek, Katja Mombaur
- **來源**：[arXiv:2612.13867](https://arxiv.org/abs/2612.13867)
- **核心亮點**：發展全身形體滑板特技管線，透過無參考專家的強化學習策略蒸餾出本體感覺通用的滑板動作序列。

---

## Interesting

本期未收錄關聯間接或評價較低的論文，所有入選研究均保持高度的具身智慧相關性與扎實技術貢獻。

---

## Idea Sparks

1. **跨論文趨勢一：從「視覺-動作（VLA）端到端黑盒」轉向「結構化自我模型與潛在特徵引導」**
   - *觀察*：如 `EXSM`（編譯式物理自我模型）與 `RoboLive`（直接從 VLM 潛在注意力讀取動作）等研究顯示，學界正逐漸擺脫純粹依賴大型外掛動作頭或完全重新學習力學的黑盒模式，轉而利用結構化物理先驗或模型內部特徵來提升控制的即時性與對本體狀態的感知。
   - *具體後續問題*：當我們將編譯式物理自我模型（EXSM）與 VLM 潛在特徵探針（Latent2Target）結合時，是否能在未知動態環境中達到近乎零延遲且具備強大物理合理性的外推控制？

2. **跨論文趨勢二：模擬器渲染與物理計算的架構革新**
   - *觀察*：`SpatialRT` 透過純 CUDA 渲染引擎將物理與視覺渲染徹底解耦，配合 `NablaEngine` 的精確凸軟接觸梯度模擬，反映出大規模具身資料與世界模型訓練正逼近傳統渲染管線的極限，轉向硬體加速與微分模擬的深度整合。
   - *具體後續問題*：這些新一代純 CUDA 模擬引擎與可微分物理系統，能否順利整合進具體如 `Wearable-Free Human Real2Sim2Real` 所收集的大規模人類互動真實數據中，進一步實現全自動的 Sim-to-Real 閉環最佳化？
