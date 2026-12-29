---
layout: post
title: "每日論文雷達｜2026-12-29"
date: 2026-12-29 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- **日期**：2026-12-29
- **主題**：具身智慧（Embodied Intelligence）
- **收錄數量**：總共爬取 1,340 篇論文，經過重複篩選與關鍵字過濾後，本日納入候選並精選出 18 篇最具代表性的前沿研究進行深度解析。

## Must-Read
### 1. Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence
- **作者**：Genmo Team
- **連結**：[arXiv:2612.44398](https://arxiv.org/abs/2612.44398)
- **來源**：arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV, arxiv_cs.LG
- **技術突破點與啟發**：
  本研究透過擴展因果次一影格預測（causal next-frame prediction），成功訓練出規模達 450 億參數的稀疏混合專家（Sparse Mixture-of-Experts）通用的世界模型。該模型涵蓋超過 70 種人類與機器人本體視角（egocentric and robot video），克服了過去影片生成器在處理不熟悉機器人本體時容易產生形變、多視角同步不一致以及缺乏動作與狀態介面的痛點，實現了具備強大零樣本（zero-shot）能力的機器人控制。
- **工程落地與商業切入點**：
  適合應用於高擬真模擬環境與通用機器人控制器的預訓練基礎架構。對於需要處理複雜視角切換與長時間動態預測的真實場景（如家務雙臂機器人、無人搬運車），可作為核心世界模型來加速策略學習並減少真實世界資料收集成本。

### 2. PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps
- **作者**：Dongyoon Hwang, Dongjin Kim, Byungkun Lee, Kyungmin Lee, Dohyun Lee
- **連結**：[arXiv:2612.43639](https://arxiv.org/abs/2612.43639)
- **來源**：arxiv_cs.RO, arxiv_cs.CV, arxiv_cs.LG, arxiv_keyword
- **技術突破點與啟發**：
  針對現有視覺語言動作模型（VLA）因僅依賴 2D 影像觀測而缺乏實體環境公制 3D 幾何資訊，導致精細操作表現不佳的問題，研究團隊提出 PointmapVLA。這是首款大規模預訓練並以機器人中心點雲圖（robot-centric pointmaps）為核心的 VLA 模型，結合 3D 空間視覺問答（VQA）與點雲增強示範，實現 3D 接地、公制定位與動作預測的聯合最佳化。
- **工程落地與商業切入點**：
  非常適合解決工業組裝、精密零件抓取等高度依賴 3D 空間精確度的自動化產線痛點，能直接彌補現有純 2D VLA 模型在深度感知與空間定位上的不足。

### 3. DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling
- **作者**：Yibiao Hu, Haoyu Zhao, Xudong Wang, Weiguang Zhao, Xun Xu
- **連結**：[arXiv:2612.43260](https://arxiv.org/abs/2612.43260)
- **來源**：arxiv_cs.RO, arxiv_cs.AI
- **技術突破點與啟發**：
  在長序列雙手靈巧操作（long-horizon bimanual dexterous manipulation）中，當手指遮擋物體時，傳統純視覺模仿策略容易錯失滑動（slip）發生的瞬間。該論文提出 DexTacMimic 視觸覺框架，利用觸覺世界模型即時追蹤任務進度並修正抓取姿勢，透過指尖力道變化在物體明顯位移前預判滑動。
- **工程落地與商業切入點**：
  可直接應用於靈巧手（Dexterous Hand）硬體與高難度裝配任務，透過整合觸覺回饋有效降低昂貴零件在長序列操作過程中的掉落與損壞率。

### 4. PhyStory Technical Report: Persistent Chronological Memory and Real-Time Egocentric World Modeling
- **作者**：Yijie Xu, Sicheng Hu, Hongyang Cheng, Meihao Fan, Hao Jiang
- **連結**：[arXiv:2612.42818](https://arxiv.org/abs/2612.42818)
- **來源**：arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV, arxiv_cs.LG
- **技術突破點與啟發**：
  針對第一人稱視角世界模型往往透過滑動視窗或檢索規則丟棄中介動作的缺陷，提出開源 5B 參數規模的エゴセントリック世界模型 PhyStory。其核心在於保留完整的時間序列記憶（chronological history），每個 30 fps 的影像區塊（chunk）皆可對應長達 2,048 個時間步的注意力機制，以準確記錄物體狀態的動態變化（例如抽屜開關、物品拿取）。
- **工程落地與商業切入點**：
  適用於需要長期狀態追蹤的穿戴式智慧助理、家庭服務機器人，能有效解決記憶斷層與物件遺忘帶來的決策失誤。

## Highly Relevant
- **BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence** | [arXiv:2612.44088](https://arxiv.org/abs/2612.44088) — 提出針對人形機器人全身智慧（whole-body intelligence）的大規模模擬基準測試，彌補現有人形機器人全身移動與操作基準的不足。
- **AeroEVA: Unified World Modeling and VLM Policy Learning for Embodied Aerial Search** | [arXiv:2612.44292](https://arxiv.org/abs/2612.44292) — 結合世界模型與視覺語言模型策略，專為具身空中搜尋（aerial search）任務打造的 Envision-Verify-Act 框架。
- **EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid** | [arXiv:2612.44148](https://arxiv.org/abs/2612.44148) — 開發第一人稱視角視覺觸覺基礎設施，無縫橋接人類示範與人形機器人的高維觸覺資料採集。
- **Bringing $\pi_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation** | [arXiv:2612.42549](https://arxiv.org/abs/2612.42549) — 針對開源視覺語言動作模型 $\pi_{0.5}$ 進行監督式微調與推論最佳化，成功在消費級 NVIDIA RTX 5090 邊緣裝置上達成 60 Hz 的即時動態靈巧操作重規劃。
- **Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation** | [arXiv:2612.45387](https://arxiv.org/abs/2612.45387) — 透過共享預測大腦將多機器人協調與控制解耦，兼顧全域協調與各機器人自主控制。
- **LIBERO-Lens: Benchmarking Vision-Language-Action Models under Lens Contamination** | [arXiv:2612.42555](https://arxiv.org/abs/2612.42555) — 建立在鏡頭受水滴、凝結水與灰塵污染（Lens Contamination）環境下的 VLA 模型強健性評估基準。
- **Bilaterally Equivariant and Modular Architecture for Learning General-Terrain Humanoid Locomotion** | [arXiv:2612.45000](https://arxiv.org/abs/2612.45000) — 利用雙側等變性與模組化架構，解決人形機器人在複雜地形移動時的對稱性學習與控制衝突。
- **PACT: Learning Perceptive Humanoid Traversal through Contact and Path Composition** | [arXiv:2612.44993](https://arxiv.org/abs/2612.44993) — 透過接觸與路徑組合，由少數示範生成多種場景的人形機器人感知穿越（traversal）參考動作。

## Interesting
- **Trajectory-Consistent Diffusion Policies for Offline Reinforcement Learning** | [arXiv:2612.44457](https://arxiv.org/abs/2612.44457) — 探討離線強化學習中擴散策略的軌跡一致性，解決去噪過程中的動作漂移與外推誤差問題。
- **MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents** | [arXiv:2612.43021](https://arxiv.org/abs/2612.43021) — 探索利用可驗證的程式碼（Executable Code）作為硬體無關的機器人控制中介與中訓練（mid-training）資料合成方案。
- **Evaluating LoRA on Visual Spatial Reasoning with Matched, Shuffled, Blank, and Text-Only Inputs** | [arXiv:2612.42431](https://arxiv.org/abs/2612.42431) — 評估 LoRA 微調在視覺空間推理（VSR）任務中對影像真實相依性的影響，提供基礎模型微調行為的深入洞察。
- **Decoupled Counterfactual Action Distillation: Resolving the Debiasing-Manipulation Conflict in Vision-Language-Action Models** | [arXiv:2612.41990](https://arxiv.org/abs/2612.41990) — 提出解耦反事實動作蒸餾（DeCAD），解決 VLA 模型在反事實指令下的去偏見與操作表現衝突。
- **DM1-Flash: Towards Dexterous Intelligence** | [arXiv:2612.44337](https://arxiv.org/abs/2612.44337) — 透過輕量化 5B 參數模型將邏輯推理與高精度靈巧控制結合，監督具身資料背後的推理過程。

## Idea Sparks
1. **多視角世界模型與邊緣即時推論的硬體協同設計**
   - **觀察**：Mochi 2 與 PhyStory 展示了大規模次一影格預測在世界模型中的強大泛化能力，同時 $\pi_{0.5}$ 在 RTX 5090 上達到 60 Hz 顯示邊緣推論已逐漸可行。然而，將 45B 以上的世界模型與高頻率控制策略結合在邊緣運算上仍存在顯著延遲挑戰。
   - **後續研究切入點**：如何透過模型量化與視訊 token 壓縮，將具備長序列時間記憶的世界模型壓縮至能在雙足人形機器人機載電腦（Edge AI 晶片）上以 $>30\text{ Hz}$ 運行的輕量化架構？
2. **視觸覺基礎設施與具身資料集的一致性標準**
   - **觀察**：今日多篇論文（如 DexTacMimic、EgoTUI）強調了觸覺與視觸覺資料在接觸密集型操作中的關鍵地位，但目前資料採集設備多為實驗室自研硬體，缺乏標準化介面。
   - **後續研究切入點**：能否設計一套低成本、不干擾人類外觀且具備高維觸覺的開源穿戴式介面，並建立跨本體（Human-to-Humanoid）的觸覺動作對齊資料集標準？
