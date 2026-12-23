---
layout: post
title: "每日論文雷達｜2026-12-23"
date: 2026-12-23 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-23
- **主題**：具身智慧（Embodied Intelligence）
- **收錄數量**：本次爬取總計 1,457 篇論文，經去重與關鍵字篩選後獲得 18 篇高品質候選文獻。
- **資料統計**：涵蓋 Hugging Face 與 ArXiv (cs.RO, cs.AI, cs.CV, cs.LG) 等多個主要來源，其中符合研究興趣並納入深度評估的文獻主要聚焦於視覺-語言-動作模型（VLA）、世界模型與空間推理、具身代理自主自我改進以及模擬到真實世界的轉移（Sim-to-Real）。

---

## Must-Read

### 1. Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting
- **作者**：Donghwan Kim, Taewook Kang, Hyeonbeom Choi, Jonghyun Choi, Tae-Kyun Kim
- **連結**：[arXiv:2612.36153](https://arxiv.org/abs/2612.36153)
- **來源**：arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV, arxiv_cs.LG, arxiv_keyword
- **技術突破點與啟發**：本篇研究打破了現有測試時擴展（Test-Time Scaling, TTS）通常依賴訓練外部驗證器或受限於自迴歸動作解碼器的盲點。作者提出了無需訓練、無需外部驗證器的 Likelihood-Based Visual Prompting (LVP) 框架，巧妙地將動作候選直接投影至 2D 影像空間中，證明了通用型 VLA 政策本身即可作為內在驗證器。這對具身智慧研究者的一大啟發是，無需昂貴的額外微調，即可利用概率性視覺提示大幅提升 VLA 模型在推論時的決策可靠度。

### 2. Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs
- **作者**：TRI Raiden Team, Anthony Liang, Isabella Huang, Shun Iwase, Muhammad Zubair Irshad
- **連結**：[arXiv:2612.36361](https://arxiv.org/abs/2612.36361)
- **來源**：arxiv_cs.RO, arxiv_cs.CV, arxiv_cs.LG, arxiv_keyword
- **技術突破點與啟發**：雙手操作（Bimanual Manipulation）的資料收集與評估向來耗費龐大工程成本。本研究開源了 Raiden 工具包，涵蓋相機校正、多模態感知與遙操作，並對應推出 Raiden-Sim 數位雙生（Digital Twin）環境，讓相同的評估管線無縫在模擬與真實硬體間切換。此工作大幅降低了雙手機器人學習的門檻，為跨實體與模擬（Sim-to-Real）的政策驗證提供了一個標準化且具統計嚴謹性的開源基礎設施。

### 3. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots
- **作者**：Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu
- **連結**：[arXiv:2612.35514](https://arxiv.org/abs/2612.35514)
- **來源**：huggingface, arxiv_cs.RO
- **技術突破點與啟發**：本篇論文探討人形機器人如何透過代理式（Agentic）自我改進進行動作合成。SIMON 核心在於結合了程式碼編寫代理的推理與持續學習能力，將高自由度（DoF）全身動作轉換為可編輯的程式碼。透過對比運動學參考與物理執行的差異，系統能利用純語言遞迴自我改進蒸餾出可轉移的技能與工具，而無需頻繁更新模型權重。這為具身代理在動態環境中的長期自適應開闢了全新路徑。

### 4. Scaling Reinforcement Learning in World Models for Generalist Embodied Agents
- **作者**：Zhilong Zhang, Yihao Sun, Longfei Li, Hao Luo, Da Peng
- **連結**：[arXiv:2612.35592](https://arxiv.org/abs/2612.35592)
- **來源**：arxiv_cs.RO
- **技術突破點與啟發**：研究團隊深入探討在世界模型中擴展強化學習（RL）是否能有效增強機器人政策對未見真實任務的泛化能力。他們微調了預訓練的通用多模態模型 Omni，並結合代理驅動的任務建構管線，透過網羅人類影片、UMI 紀錄與真實機器人軌跡，實現了多視角觀察的閉環推演。這項研究證明了結合規模化世界模型與 RL 是解鎖通用具身代理泛化能力的可行解法。

---

## Highly Relevant

1. **PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations**
   - **作者**：Anda He, Haojian Huang
   - **連結**：[arXiv:2612.36440](https://arxiv.org/abs/2612.36440)
   - **簡介**：利用凍結的 VLA 表示法與單一成功示範，構建出能精確辨識抓取與打滑等微小任務進展的製程獎勵模型（Process Reward Modeling）。

2. **Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial**
   - **作者**：Khagendra Khatri, Moayed Daniel Daneshyari
   - **連結**：[arXiv:2612.35884](https://arxiv.org/abs/2612.35884)
   - **簡介**：探討機器人 VLA 政策在量化後失效的關鍵權重層，發現時間嵌入與特定投影層對任務成功率的決定性影響，為模型壓縮與高效部署提供關鍵指引。

3. **Ego4Wrist: What the Wrist Sees from Egocentric Videos**
   - **作者**：Tomoya Kaichi, Daichi Yashima, Ryosuke Watanabe, Koki Seno, Komei Sugiura
   - **連結**：[arXiv:2612.37306](https://arxiv.org/abs/2612.37306)
   - **簡介**：提出將頭戴式第一人稱視角影片合成為機器人常用手腕視角（Wrist-View）的框架，大幅擴充了機器人操作學習的資料來源。

4. **VoxWM: A Self-Evolving Voxel World Model**
   - **作者**：Xingjian Tian, Zhehan Tan, Hongyi Chen, Guohuan Xie, Haoqin Zhang
   - **連結**：[arXiv:2612.37697](https://arxiv.org/abs/2612.37697)
   - **簡介**：引入以無界全域體素地圖（Global Voxel Map）為核心的解耦世界模型架構，解決了互動式世界模型在長期推演中的記憶持久性與漂移問題。

5. **FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning**
   - **作者**：Xiyuan Yang, Lingjie Chen, Pinxin Liu, Shentao Yang, Tianxin Wei
   - **連結**：[arXiv:2612.36461](https://arxiv.org/abs/2612.36461)
   - **簡介**：針對開源 VLM 政策在決策時思考過多、延遲過高的痛點，提出高效後訓練與專屬草稿模型（Draft Model）的多步預測配方，實現近乎即時的機器人控制。

6. **PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models**
   - **作者**：Aleksandar Krnjaic, Guodong Long, Dinh Dang Khoa Le, Dikai Liu
   - **連結**：[arXiv:2612.36206](https://arxiv.org/abs/2612.36206)
   - **簡介**：探討 VLA 模型在不同執行視野（Execution Horizon）下的權衡，學習動態調整動作步數以平衡即時校正與流暢協調。

7. **HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation**
   - **作者**：Yihang Zhang, Shuai Yang, Boyun Zhang, Wenxu Jia, Tao Jin
   - **連結**：[arXiv:2612.36514](https://arxiv.org/abs/2612.36514)
   - **簡介**：結合 VLM 的視覺語意知識與 3D 關節關鍵點軌跡，為操作鉸鏈類物體提供具備空間泛化能力的階層式動作導引。

8. **Atlas: Persistent Spatial Memory for Map-Grounded World Generation**
   - **作者**：Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan, Philip Torr, Jeffrey Hawke
   - **連結**：[arXiv:2612.35528](https://arxiv.org/abs/2612.35528)
   - **簡介**：聯合生成第一人稱視角與抽象俯視地圖，解決互動式影片世界模型在重複探索區域時的記憶不一致問題。

---

## Interesting

1. **RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping**
   - **作者**：Bo Yan, Qianhong Zhao, Peng Wang, Chen Chen, Huiyuan Chen
   - **連結**：[arXiv:2612.37619](https://arxiv.org/abs/2612.37619)
   - **簡介**：探討世界模型在規劃時盲目增加搜尋輪次反而可能降低執行表現的現象，並提出基於誤差引導的早期停止策略。
   - **評價**：觀點有趣，點出了世界模型規劃中「過度優化預期代價」的隱藏陷阱。

2. **SLOVA: Multi-Task Policy Learning via Visual-Action Alignment for Separating Look-Alike Observations Whose Actions Differ**
   - **作者**：Yichen Wang, Yusei Shuto, Danill Vasconcellos Vargas
   - **連結**：[arXiv:2612.36421](https://arxiv.org/abs/2612.36421)
   - **簡介**：透過視覺-動作對齊的對比損失，強制模型在面對「外觀相似但動作截然不同」的觀測時分離視覺特徵。
   - **評價**：解決了多任務學習中常見的視覺混淆問題，方法直觀且具實用價值。

3. **RoboVIF: Do Robots Follow What They Are Shown?**
   - **作者**：Yuyang Liu, Xueguang Lyu, Yang Gao
   - **連結**：[arXiv:2612.35352](https://arxiv.org/abs/2612.35352)
   - **簡介**：系統性地評估機器人是否能真正遵循視覺示範（Visual Instruction Following）中的空間與程序細節，而非僅靠熟悉度完成任務。
   - **評價**：針對視覺指導評估提出了嚴格的基準測試，對衡量代理的真正的「理解」有實質幫助。

---

## Idea Sparks

1. **從「靜態外觀檢索」到「動態階段對齊」的記憶與重播機制**
   - **觀察**：多篇論文（如 *Alignment-Keyed Replay* 與 *PIVOT*）指出，傳統 VLA 模型在進行經驗回放或進度評估時，若單純依賴基於視覺外觀的相似度（如靠近與退開物件畫面相似），往往會導致混淆。新方法轉而利用「執行階段（Execution Phase）」或任務進度來對齊特徵。
   - **具體後續問題**：如何將這種階段感知的對齊機制內化為線上推論時的動態注意力權重，而不僅僅依賴離線回放緩衝區的索引？

2. **程式碼作為具身代理的自我改進與工具鏈**
   - **觀察**：以 *SIMON* 為代表的工作展現了利用程式碼作為高自由度動作合成的載體，結合大型語言模型的推理與遞迴自我改進，繞過了解析度與權重更新的瓶頸。
   - **具體後續問題**：這種「程式碼即動作（Code-as-Motion）」的範式，能否與基於世界模型的模擬評估（如 *Raiden-Sim*）結合，實現全自動的零樣本物理除錯迴圈？

3. **VLA 模型內在驗證與即時推論優化的兩難**
   - **觀察**：一方面研究指出 VLA 具備內在驗證能力（如 *LVP*）可透過測試時擴展提升準確率；另一方面 *FlashRobo* 則指出過多的推理代幣會帶來嚴重的延遲。
   - **具體後續問題**：如何在具身即時控制的嚴格延遲限制下，動態調配測試時擴展（Test-Time Scaling）的計算預算？
