---
layout: post
title: "每日論文雷達｜2026-12-24"
date: 2026-12-24 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- 日期：2026-12-24
- 主題：具身智慧 (Embodied Intelligence)
- 收錄數量與資料統計：本日從各大來源（包含 arXiv 的 cs.RO、cs.AI、cs.CV、cs.LG 及 Hugging Face 等）總計爬取 1,516 篇論文，經過去重與時間窗篩選後獲得 1,183 篇候選文。其中符合具身智慧關鍵字條件者計 65 篇，本次精選並收錄最具代表性的 18 篇前沿研究進行深度解析。

## Must-Read
### 1. Memor: Scaling Flexible Memory Decoding for Spatial Intelligence
- **作者**：Nikhil Keetha, Yuchen Zhang, Johannes Schönberger, Duncan Zauss, Manuel Lopez-Antequera
- **連結**：[arXiv:2612.38632](https://arxiv.org/abs/2612.38632)
- **來源**：huggingface, arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV, arxiv_cs.LG
- **技術突破點與啟發**：
  過去的空間智慧模型大多針對特定任務獨立建構，卻共用一項核心運算：將影像編碼為潛在場景記憶（Latent Scene Memory）並進行讀取。本篇論文提出 Memor，證明僅透過相機位姿（Pose）與幾何（Geometry）預訓練，就能建構出一個適用於所有下游任務的統一記憶體。無論是 3D 點雲、相機射線、自然語言或用於生成的雜訊代幣，各種任務都能透過各自的查詢（Queries）來讀取相同的記憶體。這項設計支援離線全視圖建構或線上串流動態更新，且效能隨資料規模持續提升。
- **工程落地與商業切入點**：
  適合解決大規模機器人導航與實時 3D 場景重建中的記憶體瓶頸。在邊緣端或具身代理部署時，可將多任務的視覺與空間感測器融合模組簡化為單一高效的場景記憶解碼器，大幅降低多模型並行的算力消耗。

### 2. MARPLE: Large Language Models Are Scalable Robot Policy Learners
- **作者**：Shijie Lian, Dongnan Gui, Bin Yu, Zhaolong Shen, Xiaopeng Lin
- **連結**：[arXiv:2612.39169](https://arxiv.org/abs/2612.39169)
- **來源**：arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV
- **技術突破點與啟發**：
  多模態大型語言模型（MLLMs）在直接從專家示範學習機器人操作技能上展現巨大潛力，但在跨本體（Cross-embodiment）擴展時面臨異質動作空間、稠密軌跡中的冗餘監督，以及自回归動作生成的運算成本等挑戰。MARPLE 引入了一種透過「下一個航點預測（Next-waypoint Prediction）」來學習機器人策略的統一框架，利用同步歐幾里得距離（SED）來選取能夠保留動作時間特性的關鍵航點。
- **工程落地與商業切入點**：
  為具身智慧專案提供了解決跨機器人硬體（如不同臂展、不同自由度夾爪）策略泛化問題的實用路徑。透過航點預測取代高頻率的逐幀動作輸出，能有效降低模型推論延遲，非常適合部署於需要即時反應的工業裝配與物流分揀場景。

### 3. Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation
- **作者**：Rafael Miguel Andrade Costa, Isidora Paz Valenzuela Mella, Arnav Prithvi Chatterjee, Beatriz Leonor Figueiredo Matos, Jason Scott
- **連結**：[arXiv:2612.38688](https://arxiv.org/abs/2612.38688)
- **來源**：arxiv_cs.RO, arxiv_cs.CV
- **技術突破點與啟發**：
  在動態抓取任務中，傳統的潛在世界模型（Latent World Models）通常依賴跨樣本預測的變異數來決定何時停止預測；然而，這種方法將所有視覺代幣（Tokens）一視同仁，忽略了某些代幣對機器人策略的動作影響遠大於其他代幣。本文提出「動作風險中止（Action-risk halting）」機制，根據策略對特定特徵的敏感度來校準動作風險，從而決定何時接受潛在預測，避免低變異數但高風險的預測誤差導致操作失敗。
- **工程落地與商業切入點**：
  適用於高速動態追蹤與動態物件抓取（如夾取輸送帶上的流動物件）。此技術能提升具身代理在面對不確定環境時的決策安全邊際，減少因視覺預測飄移造成的碰撞或漏抓。

### 4. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model
- **作者**：Guangyang Wu, Zhibin Qin, Wenting Luan, Xiufeng Song, Wenzhen Li
- **連結**：[arXiv:2612.38306](https://arxiv.org/abs/2612.38306)
- **來源**：huggingface, arxiv_cs.RO, arxiv_cs.AI
- **技術突破點與啟發**：
  機器人使用代理（Robot-use agents）允許現成的語言模型代理透過軟體操作機器人，且無需專門的機器人資料。然而，與具備版本控制與測試環境的軟體編碼代理不同，真實世界的機器人環境沒有「復原（Undo）」鍵，導致代理往往需要在實體硬體上透過反覆試錯來學習。WorldRUA 提出讓代理在行動過程中動態長出自己的世界模型，並在該模型中預先演練所有控制程式，僅將安全的步驟實際執行於機器人上。
- **工程落地與商業切入點**：
  極具商業價值的零樣本（Zero-shot）機器人軟體控制方案。可降低現場除錯與部署新任務的風險，適用於服務型機器人或家務機器人在未知道具環境中的安全探索與指令執行。

## Highly Relevant
- **MV-JEPA: A World Model for Planning across Observation Conditions**
  - 作者：Kaibo Xiang, Qingfeng Liu
  - 連結：[arXiv:2612.39254](https://arxiv.org/abs/2612.39254)
  - 簡述：提出多視角聯合嵌入預測架構，透過跨視角預測來解決不同相機視角或背景下的目標導向規劃失敗問題。
- **The Geometry of Action-Induced Change in World Models**
  - 作者：Yupu Yao, Lu Cheng
  - 連結：[arXiv:2612.39633](https://arxiv.org/abs/2612.39633)
  - 簡述：研究發現立即動作引發的潛在響應在局部具有低維度特性，並據此提出局部線性世界模型以提升視覺規劃效率。
- **SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow**
  - 作者：Taekhyun Park, Minseop Kim, Sunghyun Sim, Hyerim Bae
  - 連結：[arXiv:2612.38982](https://arxiv.org/abs/2612.38982)
  - 簡述：借鑑中觀哲學提出 SunyaWM，打破傳統世界模型將狀態視為獨立本質的假設，將狀態與動作視為相互依存的流動。
- **Generalizable Racing at the Limit Directly from Hardware Interaction via Reinforcement Learning**
  - 作者：Devdutt Subhasish, Henrik Hose, Bernd Frauenknecht, Sebastian Trimpe
  - 連結：[arXiv:2612.38754](https://arxiv.org/abs/2612.38754)
  - 簡述：探討直接從極端硬體互動（微型輪式機器人）中透過強化學習訓練具備泛化能力的賽車策略，繞過複雜的模擬器域隨機化工程。
- **Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos**
  - 作者：Junlin He, Zikang Wang, Delin Zhao, Zhengrong Yue, Shaobin Zhuang
  - 連結：[arXiv:2612.39166](https://arxiv.org/abs/2612.39166)
  - 簡述：提出訓練期無須額外微調的代理系統，透過遞歸 3D引導演化來交替測量與更新影片中的 3D 空間地圖以進行空間推理。
- **Litchi: A Multiscale Agentic Simulator for Physical AI**
  - 作者：Wanqi Zhong, Tianyu Xin, Jiankun Zhong, Haoran Liao, Heyang Yu
  - 連結：[arXiv:2612.38163](https://arxiv.org/abs/2612.38163)
  - 簡述：倡導第四代「代理式模擬器（Agentic Simulator）」，由編碼代理自動建構世界、調整物理引擎並校準參數。
- **MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula**
  - 作者：Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi
  - 連結：[arXiv:2612.39768](https://arxiv.org/abs/2612.39768)
  - 簡述：實現人形機器人在消費級 GPU 上於 15 分鐘內完成大規模動作追蹤訓練，且達到零失敗率。
- **DashFORL: Stabilizing and Accelerating Contact-Rich First-Order Reinforcement Learning**
  - 作者：Derek Fan, Ben Gu, Thomas Chun Fai Lee, David Ologan, Aaron M. Johnson
  - 連結：[arXiv:2612.39249](https://arxiv.org/abs/2612.39249)
  - 簡述：分析並解決可微分模擬器在碰撞檢測與接觸求解器中的梯度不穩定問題，加速接觸密集型任務的強化學習。
- **LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence**
  - 作者：Yin Xie, Yunyao Yan, Weisong Liu, Feilong Tang, Zijun Li
  - 連結：[arXiv:2612.38897](https://arxiv.org/abs/2612.38897)
  - 簡述：支援高達 30 fps 全幀率串流的多模態模型，透過基於編碼器的代幣化技術滿足電腦操作代理與具身 AI 的高頻感知需求。

## Interesting
- **Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation**
  - 作者：Kunyi Tang, Shupei Gong, Haojie Zhang, Jing Wang, Shuailong Mou
  - 連結：[arXiv:2612.39328](https://arxiv.org/abs/2612.39328)
  - 簡述：探討聯合嵌入預測架構中，過度追求高斯分佈匹配（防止表徵崩潰）是否真能提升機器人操作的成功率，發現過強的正則化反而可能降低微調表現。
- **DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models**
  - 作者：Haobo Li, Yanhong Zeng, Zeyu Lou, ZePeng Lin, Haoran Qian
  - 連結：[arXiv:2612.39173](https://arxiv.org/abs/2612.39173)
  - 簡述：指出動作條件世界模型在相同觀測與動作下，僅改變取樣隨機種子即可能導致預測結果大相逕庭的問題，探討如何從「幸運樣本」轉為可靠預測。
- **MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking**
  - 作者：Qiulin Ding, Yue Jin, Aoming Liang, Wenkang Ji, Dashuai Chen
  - 連結：[arXiv:2612.39169](https://arxiv.org/abs/2612.39169)
  - 簡述：引入模擬事件式動態圖與中間隱藏層輔助監督，顯著改善視覺語言動作模型在風力干擾下進行精確對接任務的成功率。
- **Fine-Tuning World Models Without Losing Their Sense of External Forces**
  - 作者：Niraj Pudasaini, Nikolaus Correll
  - 連結：[arXiv:2612.38820](https://arxiv.org/abs/2612.38820)
  - 簡述：探討世界模型在微調時容易將外部受力（如被人手帶領或負載）誤認為機器人自身動作產生的偏差問題，並提出修正方案。

## Idea Sparks
1. **跨任務場景記憶與串流感知的高效結合**
   - 觀察：從 *Memor* (2612.38632) 與 *LLaVA-OneVision-2.5* (2612.38897) 的趨勢來看，具身智慧正逐漸擺脫「單一任務單一模型」的限制，轉向以 codec-native 或統一空間記憶體來支援高頻率（如 30 fps）的連續感知與多任務讀取。
   - 後續研究/產品切入問題：如何在資源受限的邊緣運算晶片上，設計一個能同時支援高幀率串流視覺輸入與長期 3D 空間記憶解碼的輕量化融合架構？

2. **世界模型在互動安全與「試錯模擬」中的邊界**
   - 觀察：*WorldRUA* (2612.38306) 與 *DreamTamer* (2612.39173) 均關注世界模型在實際部署前的模擬預演與不確定性控制。然而，世界模型往往容易受到隨機種子或未記錄外部力（*Fine-Tuning World Models* 2612.38820）的幹擾。
   - 後續研究/產品切入問題：當世界模型在線或離線進行微調時，如何設計一套具有物理約束的防護機制（Guardrails），確保模型在未知的外部擾動下不會產生幻覺，進而導致機器人做出危險的控制決策？
