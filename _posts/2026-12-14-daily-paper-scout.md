---
layout: post
title: "每日論文雷達｜2026-12-14"
date: 2026-12-14 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-14
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次爬取總計 1,331 篇論文，經去重與候選篩選後，收錄 54 篇高度相關論文，並精選出最核心的 18 篇進行深度解讀與趨勢分析。

---

## Must-Read

### 1. Rethinking Exploration in Online RL with Diffusion-Based Robot Policies
- **作者**：Zeeshan Khan, Javier Alejandro Lopetegui Gonzalez, Paul Pacaud, Shizhe Chen, Cordelia Schmid
- **來源**：[arXiv:2612.17766](https://arxiv.org/abs/2612.17766)
- **技術突破點與啟發**：
  擴散模型（Diffusion Models）在機器人策略生成展現強大效能，但線上強化學習（Online RL）時的探索常因去噪步驟、動作區塊與任務回合的高維空間而陷入瓶頸。本文提出 PACE-GRPO 框架（Persistent Action perturbations for Concentrated Exploration），透過輸出空間擾動、動作結構化調整，有效解決擴散策略在互動式學習中的行為多樣性探索問題，為具身基礎模型的後訓練（Post-training）提供了極具參考價值的最佳化路徑。

### 2. EmbodiChain: Generative Simulation and Model Learning for Physical AI
- **作者**：Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju
- **來源**：[arXiv:2612.18550](https://arxiv.org/abs/2612.18550)
- **技術突破點與啟發**：
  針對物理 AI（Physical AI）對多樣化真實世界經驗與預測模型的迫切需求，EmbodiChain 整合了 Real2Sim 與 Gen2Sim，建立了一個連接生成式模擬與神經策略及動力學模型學習的統一平台。該研究透過資產、場景與機器人動作的結構化變異，顯著擴展了模擬互動的邊界，大幅降低了具身智慧從模擬走向真實世界的摩擦力。

### 3. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- **作者**：Sara Pieri, Paul Pacaud, Josef Sivic, Shizhe Chen, Cordelia Schmid
- **來源**：[arXiv:2612.19034](https://arxiv.org/abs/2612.19034)
- **技術突破點與啟發**：
  視覺-語言-動作模型（VLAs）擅長即時動作執行，但在長跨距（Long-horizon）推理與失敗恢復上往往力不從心。PLAMI 提出了一種創新的代理架構，透過「計劃、監控與介入」（Plans, Monitors, and Intervenes）協調機制，將子任務委派給凍結的 VLA 政策，同時建構結構化的執行報告與簡潔的視覺狀態記憶，有效解決了通用型機器人代理在長任務中的推理負擔與錯誤累積。

### 4. Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration
- **作者**：Sheng Yin, Rui Li, Jiabao Tang, Yingzhu Wang, Hanfang Liang
- **來源**：[Hugging Face / arXiv:2612.18396](https://arxiv.org/abs/2612.18396)
- **技術突破點與啟發**：
  人形機器人的靈巧全身操作示範資料多源且雜亂（如穿戴式動作捕捉、不同控制器遙操作、公開線上數據集）。傳統方法常受限於硬體對應的幾何介面或控制器特化的動作標記。Σ-0 突破了此限制，實現從「任意示範」中學習人形靈巧全身操作，消弭了不同資料來源與硬體配置之間的鴻溝，對於推動具身智慧基礎模型的資料規模化有重大意義。

---

## Highly Relevant

1. **LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence**
   - **作者**：Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim
   - **來源**：[arXiv:2612.18693](https://arxiv.org/abs/2612.18693)
   - **簡評**：提出訓練免費（Training-free）的線上空間記憶與即時查詢推理框架，解決穿戴式助理與具身機器人在串流視訊中的長期空間記憶難題。

2. **Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot**
   - **作者**：Thinker Team 等
   - **來源**：[arXiv:2612.18668](https://arxiv.org/abs/2612.18668)
   - **簡評**：結合推理代理（S2）、異質技能庫（S1）與即時控制系統（S0）的三系統架構，實現人形機器人桌面操作與全身移動操作的自我改進能力。

3. **Beyond Task Success in Language-Conditioned Robotics**
   - **作者**：Margareta A. Kulcsar 等
   - **來源**：[arXiv:2612.18169](https://arxiv.org/abs/2612.18169)
   - **簡評**：深入探討語言條件化機器人中「任務成功之外」的語言接地（Language Grounding）現象，揭示微調 VLA 時指令詞可能成為錄製動作捷徑的盲點。

4. **NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation**
   - **作者**：Jiahe Cao, Qiang Liu
   - **來源**：[arXiv:2612.17748](https://arxiv.org/abs/2612.17748)
   - **簡評**：針對多機器人協同操作提出網路化 VLA 模型，中央化團隊推理並解決通訊延遲與區域動作更新不一致的問題。

5. **A Generalist via Latent Actions for Real-World Robot Manipulation**
   - **作者**：Jung Min Lee 等
   - **來源**：[arXiv:2612.18079](https://arxiv.org/abs/2612.18079)
   - **簡評**：透過潛在動作監督（Latent Action Supervision）在大量異質影片上預訓練 GLA 模型，降低對昂貴動作標註資料的依賴。

6. **Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2**
   - **作者**：Vishal Das, Vivek Khetan
   - **來源**：[arXiv:2612.18975](https://arxiv.org/abs/2612.18975)
   - **簡評**：研究視訊世界模型（V-JEPA 2）中表徵幾何如何控制物理變數，發現拓樸結構是區分速度與加速度因果控制能力的關鍵。

7. **WorldTriage: Typed Evidence Repair for Multimodal World Models**
   - **作者**：Yupeng Tang
   - **來源**：[arXiv:2612.18338](https://arxiv.org/abs/2612.18338)
   - **簡評**：針對多模態世界模型提出信念條件下的推理期修復層，處理區域嵌入噪聲與語義衝突。

8. **ObsOcc: Observation-Structured Gaussian Occupancy for Embodied Scenes**
   - **作者**：Yanheng Wen 等
   - **來源**：[arXiv:2612.18211](https://arxiv.org/abs/2612.18211)
   - **簡評**：提出保持觀測投影結構的高斯佔據預測方法，解決串流地圖建構中的效率與稀疏區域模糊性。

9. **Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice**
   - **作者**：Zhiling Chen 等
   - **來源**：[Hugging Face / arXiv:2612.18043](https://arxiv.org/abs/2612.18043)
   - **簡評**：結合雷射檢測與真實到模擬（Real-to-Sim-to-Real）的反覆練習架構，實現精密組裝失敗恢復能力的自我迭代。

---

## Interesting

1. **BodyFutures: Predictive Interoception for Preserving Future Action Capacity Under Self-Induced Degradation**
   - **作者**：Rahath Malladi 等
   - **來源**：[arXiv:2612.17733](https://arxiv.org/abs/2612.17733)
   - **簡評**：跳脫傳統僅關注外部世界變化的動力學模型，提出「預測性內感覺」（Predictive Interoception），讓機器人預測自身動作對內部狀態（如馬達發熱、能量耗損）及未來行動能力的影響。

2. **Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners**
   - **作者**：Hyeongmin Lee 等
   - **來源**：[Hugging Face / arXiv:2612.17541](https://arxiv.org/abs/2612.17541)
   - **簡評**：關注雙臂協作中非受控夥伴（如人類或其他機器人）的節奏改變，透過 CollaParte 基準測試評估並增強機器人對時間差（Timing Shifts）的適應力。

3. **LAXE: Learning a Unified Latent Action Space across Embodiments**
   - **作者**：Xinxuan Lu 等
   - **來源**：[arXiv:2612.17745](https://arxiv.org/abs/2612.17745)
   - **簡評**：透過跨不同本體（Embodiments）的潛在動作編碼器與世界動作模型解碼器，嘗試在無動作標註的人類影片與多樣機器人資料間建立統一的潛在動作空間。

---

## Idea Sparks

1. **從「外部世界預測」到「內部身體退化感知」的具身控制革新**
   - **跨論文觀察**：傳統世界模型多數聚焦於預測外部環境與物體狀態的變化（如 V-JEPA 2 或一般視訊世界模型），但如 *BodyFutures* 等研究開始將目光轉向機器人自身的「預測性內感覺」，即思考自身動作如何導致馬達發熱、零件磨損與能力退化。這標誌著具身智慧正從純粹的任務執行，邁向具備生物學特徵的「自我健康管理與動態調整」。
   - **具體後續問題**：當機器人將自身內部狀態（Interoception）納入世界模型的預測迴圈時，我們該如何設計強化學習的獎勵函數（Reward Shaping），以在「最大化任務產出」與「最小化硬體自損」之間取得最佳平衡？

2. **多源異質示範與跨本體潛在動作空間的收斂**
   - **跨論文觀察**：今日多篇論文（如 *Σ-0* 與 *LAXE*）均指向同一個核心痛點：如何打破特定硬體配置或控制器（如 UMI、SONIC）的資料孤島，並利用無動作標註的大規模人類影片。透過學習跨本體的統一潛在動作空間（Latent Action Space），研究人員正試圖將異質來源的示範資料轉化為具身基礎模型的共通燃料。
   - **具體後續問題**：在將完全不同自由度與運動學限制的異質機器人/人類影片對齊至統一潛在動作空間時，解碼器（Decoder）在轉譯回具體硬體動作指令的過程中，累積的幾何與動力學誤差該如何被有效量化與消除？
