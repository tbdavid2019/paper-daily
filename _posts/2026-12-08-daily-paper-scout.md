---
layout: post
title: "每日論文雷達｜2026-12-08"
date: 2026-12-08 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-08
- **主題**：具身智慧（Embodied Intelligence）
- **收錄數量**：本次爬取總數達 1,465 篇，經去重與候選篩選後，涵蓋 60 篇精選論文，並評估 250 篇核心決策模型輸出。
- **資料統計**：涵蓋 Hugging Face 及多個 arXiv 分類（如 `arxiv_cs.RO`、`arxiv_cs.AI`、`arxiv_cs.CV`、`arxiv_cs.LG`），其中關鍵字匹配論文達 159 篇，展現出人形機器人動態控制、視覺語言動作模型（VLA）、世界模型與長序列自主操作的強烈研究動能。

## Must-Read

1. **The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception**
   - **作者**：Aditya Bhatt, Ansh Prakash, João Carvalho, Puze Liu, Jan Peters
   - **來源與連結**：[arXiv:2612.11084](https://arxiv.org/abs/2612.11084)
   - **技術突破與啟發**：本篇研究實現了首個在無視覺追蹤、無外加力矩感測器與標記情況下，僅依賴機器人車載本體感覺（Proprioception）完成複雜滑板特技（如 ollies、kickflips 等）的人形機器人系統。這項突破證明了窄參考模仿策略在高度動態非完整約束（underactuated）物件控制中的極限，為強固的無視覺盲操作提供了創新的互動感知範例。

2. **Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model**
   - **作者**：Yanran Wei, Fan Qiao, Shuo Zhang, Weiping Liu, Qi Yao
   - **來源與連結**：[arXiv:2612.09684](https://arxiv.org/abs/2612.09684)
   - **技術突破與啟發**：提出了 SharpSurg 系統，為首個基於具身基礎模型的腹腔鏡手術系統，在商業多臂手術機器人上實現全自主長序列活體手術。其核心突破在於透過手術結構先驗（structural priors）引導高信賴度任務規劃器，成功克服呼吸運動及解剖變異帶來的不確定性，為高風險醫療場域的具身AI落地開創了新局。

3. **EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation**
   - **作者**：Ilyass Taouil, Jim Yun-Jin Li, Tuba Girgin, Angela Schoellig, Angela Dai
   - **來源與連結**：[arXiv:2612.10702](https://arxiv.org/abs/2612.10702)
   - **技術突破與啟發**：提出 EMBODY 方法，僅憑單一日常的第一人稱視角（Egocentric）影片，便能重建人類動作、剛體與關節物件及其互動，並轉換為人形機器人的全身協同移運動作（Loco-Manipulation）。這大幅降低了具身控制對昂貴且難以規模化之機器人遙操作數據的依賴，是擴展跨情境資料的一大亮點。

## Highly Relevant

1. **MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects**
   - **作者**：Haoyang He, Jay Karhade, Karan Khanna, Jinyao Zhou, Abhishek Iyer
   - **來源與連結**：[arXiv:2612.10181](https://arxiv.org/abs/2612.10181)
   - **重點摘要**：針對人形機器人搬運重物時面臨的馬達扭矩與熱限限制，提出結合約束感知的全身動態控制框架，有效防止硬體過熱與過載停機。

2. **OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination**
   - **作者**：Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li
   - **來源與連結**：[arXiv:2612.10940](https://arxiv.org/abs/2612.10940)
   - **重點摘要**：提出基於共享數位雙生（Digital Twin）的 real-to-sim-to-real 框架，運用外ocentric 想像力合成可擴展的全身軌跡。

3. **ReLimb: Recovering Locomotion After Limb Loss with One Policy on a Wheel-Legged Robot**
   - **作者**：Zong Chen, Fei Pan, Xuebin Li, Xiang Zou, Yifei Jiang
   - **來源與連結**：[arXiv:2612.08960](https://arxiv.org/abs/2612.08960)
   - **重點摘要**：透過強制左右等變性（equivariance），僅以單一策略與 0.1 秒的本體感覺歷史，使輪足機器人在斷肢受損後即時自適應切換滾動與步態。

4. **SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control**
   - **作者**：Chongyang Xu, Zipeng Ye, Yuchen Xie, Ziliang Feng
   - **來源與連結**：[arXiv:2612.09664](https://arxiv.org/abs/2612.09664)
   - **重點摘要**：利用六個語義關鍵點（雙手、骨盆、軀幹與雙足）解耦高維機器人控制，將雙足平衡委由冷凍的稀疏全身控制器處理。

5. **NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop**
   - **作者**：Huaiyuan Xu, Junliang Chen, Yixiong Jing, Hao Lu, Sixu Lin
   - **來源與連結**：[arXiv:2612.10197](https://arxiv.org/abs/2612.10197)
   - **重點摘要**：結合任務自發、執行、自驗證與策略優化的提出-執行-驗證-改進（propose-act-verify-improve）自主演化認知迴圈。

6. **Self-Refining Scene Memory toward Open-World Robot Autonomy**
   - **作者**：Mingjie Zhang, Tengkai Zhuang, Xinlu Yan, Chengkai Wu, Guiyong Zheng
   - **來源與連結**：[arXiv:2612.09451](https://arxiv.org/abs/2612.09451)
   - **重點摘要**：推出 SMART 閉環框架，透過 3D 物件-區域圖與遮罩條件注意力讀取，主動填補開放世界場景記憶中的知識空白。

7. **One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO**
   - **作者**：Aarav Jaisingh
   - **來源與連結**：[arXiv:2612.08663](https://arxiv.org/abs/2612.08663)
   - **重點摘要**：捨棄傳統端到端學習的記憶導向策略，提出基於接地（grounding）的 K9D-v2 架構，在 LIBERO-PRO 擾動基準上取得 93.8% 的高泛化表現。

8. **C3-LoRM: Unified Multi-Skill Locomotion Control for Wheel-Legged Robots via Contrastive Command-Conditioned Low-Rank Modulation**
   - **作者**：Xing He, Jiatao Ding, Liang Hu
   - **來源與連結**：[arXiv:2612.11178](https://arxiv.org/abs/2612.11178)
   - **重點摘要**：以參數高效的對比指令條件低秩調製（C3-LoRM）架構，在共享主幹網路上實現輪行、步態與跳躍等多技能統一控制。

9. **ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer**
   - **作者**：Yichen Liu, Guodong Lv, Yintianrun Zhang, Quanwei Zhang, Shilong Li
   - **來源與連結**：[arXiv:2612.11007](https://arxiv.org/abs/2612.11007)
   - **重點摘要**：實現零樣本跨本體數據轉換，將源機器人的示範轉化為目標機器人可直接訓練的真實世界資料。

10. **Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World**
    - **作者**：Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou
    - **來源與連結**：[arXiv:2612.11498](https://arxiv.org/abs/2612.11498)
    - **重點摘要**：推出涵蓋真實部署空間、兼具高視覺與幾何保真度的人形全身移運動作模擬到真實世界（sim-to-real）綜合基準。

11. **SwarmEQA: Multi-UAV Embodied Question Answering**
    - **作者**：Maojia Wu, Bairong Zhang, Hangzheng Yu, Qingle Wu, Wei Suo
    - **來源與連結**：[arXiv:2612.08833](https://arxiv.org/abs/2612.08833)
    - **重點摘要**：建立多無人機具體問答（EQA）室外基準，用於評估分散式團隊在多視角場景中的資訊搜集與推理能力。

12. **LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator**
    - **作者**：Hongyu Yan, Jiahang Cao, Hang Lai, Hangjun Ye, Tao Kong
    - **來源與連結**：[arXiv:2612.10559](https://arxiv.org/abs/2612.10559)
    - **重點摘要**：提出透過雙腕姿態與射線坐標轉換的機器人動作位置嵌入，建構能進行頭鏡與雙腕視角預測的線性時間動作條件世界模型。

13. **R$^2$SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents**
    - **作者**：Honglin Zhang, Xvyuan Liu, Zhaolu Wang, Wentao Jiang, Zhiheng Zheng
    - **來源與連結**：[arXiv:2612.11024](https://arxiv.org/abs/2612.11024)
    - **重點摘要**：在固定模型權重下，利用遞迴代理（Recursion Agent）自動改進跨任務共用的指令、Python 工具與執行設定。

14. **UniWAVE: Unifying World as Video for Embodied Intelligence**
    - **作者**：Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang
    - **來源與連結**：[arXiv:2612.11656](https://arxiv.org/abs/2612.11656)
    - **重點摘要**：直接在像素空間渲染動作，消弭傳統影片世界模型與機器人控制之間的表現鴻溝，實現影片生成與控制的緊密耦合。

## Interesting

1. **Vision-Based Punch Evasion and Rapid Stance Recovery for Humanoid Boxing Defense**
   - **作者**：Kai S. Yun, Andrea Goertzen, Zeyang Li, Sunbochen Tang, Navid Azizan
   - **來源與連結**：[arXiv:2612.08611](https://arxiv.org/abs/2612.08611)
   - **想法說明**：探討人形機器人在 0.5 秒內基於視覺閃避拳擊並快速恢復平衡的防禦機制。這類極端動態反應的控制思維，有助於延伸思考非結構化環境中突發威脅的避撞與姿態恢復。

## Idea Sparks

1. **第一人稱與外部想像力（Egocentric/Exocentric Imagination）在跨本體資料轉換中的協同效應**
   - **跨論文觀察**：近期如 EMBODY（利用第一人稱影片）與 OneExo（利用外ocentric 想像力與數位雙生）皆旨在擺脫高成本的機器人遙操作數據收集。這顯示出「從人類日常視覺重構來推導機器人全身軌跡」已成為解決具體資料匱乏的主流途徑。
   - **具體後續問題**：當第一人稱（Egocentric）與外ocentric（Exocentric）的觀測視角結合時，如何設計一個統一的表徵空間，以同時保留人類動作的動態細節與機器人的硬體物理約束？

2. **從端到端記憶模型轉向模組化接地（Grounding）與稀疏控制（Sparse Control）**
   - **跨論文觀察**：如 K9D-v2 在 LIBERO-PRO 展現出不依賴記憶、純靠語意地接（grounding）的高強健性，而 SParseToBody 與 C3-LoRM 也強調利用稀疏關鍵點或低秩調製來避免過度依賴高維過擬合。這反映出具身智慧正逐步從「大而無當的端到端黑箱」反思並走向「語意結構約束＋低維精確調控」的架構。
   - **具體後續問題**：在大規模 VLA 模型中，如何有效注入這類基於語意關鍵點與稀疏全身控制（Sparse WBC）的歸納偏置（Inductive Bias），以提升模型在面對完全陌生物件時的零樣本（Zero-Shot）泛化能力？
