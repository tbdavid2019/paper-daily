---
layout: post
title: "每日論文雷達｜2026-12-18"
date: 2026-12-18 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-18
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次從 1,523 篇檢索候選中進行去重與過濾，涵蓋 Hugging Face 與多個 arXiv 領域（cs.RO, cs.AI, cs.CV, cs.LG），最終精選出 18 篇最具代表性的前沿研究論文進行深度解析。

---

## Must-Read

### 1. ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation
- **作者**：Naman Shah, Yejin Kim, Rohun Tripathi, Sumeet Batra, Xinyu Zhang
- **來源**：[arXiv:2612.27334](https://arxiv.org/abs/2612.27334)
- **技術突破點**：針對機器人基礎模型（Robot Foundation Models）在真實世界評估中常面臨相機視角、物件佈局或任務結構無法獨立控制的痛點，提出 ToyBlocks 仿真框架。該框架專注於語義標註方塊的接觸豐富（contact-rich）與非抓取式（non-prehensile）操作，透過單一符號任務規格（symbolic task specification）驅動大規模且受控的實驗，解決模型泛化能力評估不公與訓練資料難以審計的問題。
- **對研究者的啟發**：此研究提供了一個高度可控且具備大規模資料生成能力的模擬環境，能有效解耦相機視角與物理接觸變因，有助於未來更嚴謹地診斷機器人基礎模型的失敗原因。

### 2. Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction
- **作者**：Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding
- **來源**：[Hugging Face / arXiv:2612.28983](https://arxiv.org/abs/2612.28983)
- **技術突破點**：為了解決擴展具身智慧時，在真實環境收集資料成本高昂的瓶頸，Pelican-Sim 2.0 提出一個統一的世界模型模擬器。它能預測指定動作或指令在導航與開放世界設定下的視覺後果，突破傳統世界模型受限於區域性操作的侷限，實現了可組合控制（composable control）、異質監督學習與持久場景上下文的整合。
- **對研究者的啟發**：將生成式世界模型從封閉桌面推向開放世界導航與互動，為具身代理提供更具規模化的訓練與預測環境。

### 3. RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments
- **作者**：Mengyang Li, Shengmin Song, Youquan Liu, Wenhui Wei, Alan Liang
- **來源**：[arXiv:2612.28726](https://arxiv.org/abs/2612.28726)
- **技術突破點**：指出傳統社交導航評估僅關注到達率（reach rate）的不足，提出「RAC-Nav」（Reach, Avoid, Comply）框架，結合包含 32 個場景、269 條路線及 1,614 個情境的閉環基準（RAC-NavBench），以及即時安全約束（RAC-Harness）。研究全面評估了 25 種專門策略、多款 VLM 與大語言模型，提供嚴格的動態人群導航效能基準。
- **對研究者的啟發**：在真實人類環境中部署服務型機器人時，導航不僅需避障，更需符合空間規範與安全性；此基準為社交導航提供了一個多維度且具挑戰性的評估標竿。

### 4. WAMology: What Matters in World Action Modeling
- **作者**：Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, Jenai Xuning Yang, Yashraj Narang
- **來源**：[arXiv:2612.29375](https://arxiv.org/abs/2612.29375)
- **技術突破點**：針對結合預訓練視訊模型與機器人策略的世界動作模型（WAMs），進行了大規模的系統性研究。作者訓練超過 200 種策略並在 4 個主要基準（如 LIBERO、RoboDojo 等）進行逾 300 萬次閉環試驗，深入解構並評估了視訊預訓練、聯合架構等設計選擇的實際影響。
- **對研究者的啟發**：這是一篇極具價值的消融與基準研究，有助於釐清 WAMs 在繁雜設計選項中的核心關鍵，避免後續研究盲目繼承無效的架構假設。

---

## Highly Relevant

### 1. Imitative Autonomous Play for Robotic World Model Data Collection
- **作者**：Albert J. Zhai, Huang Huang, Yide Shentu, Philipp Wu
- **來源**：[arXiv:2612.29261](https://arxiv.org/abs/2612.29261)
- **核心內容**：探討如何透過學習自主「玩耍」（autonomous play）策略來自動收集世界模型所需的多元物理互動資料，降低對高成本人工遙操作的依賴。

### 2. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies
- **作者**：Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao
- **來源**：[arXiv:2612.29367](https://arxiv.org/abs/2612.29367)
- **核心內容**：針對自動駕駛世界模型常偏向生成安全情境的偏差，提出可控的安全關鍵世界模型，能同時生成安全與不安全的未來情境以強固導航策略。

### 3. DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising
- **作者**：Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao
- **來源**：[Hugging Face / arXiv:2612.29037](https://arxiv.org/abs/2612.29037)
- **核心內容**：挑戰 VLA 與 WAM 中常見的基於流匹配（flow-matching）的反覆去噪動作生成方式，提出直接預測完整動作塊（action chunk）的確定性方法，減少計算開銷。

### 4. Improving Generalist Policies via Contrastive Flow at Test-Time
- **作者**：Dwip Dalal, Chahit Jain, Aditya Potnis, Paul Pamichev, Yanlin Chen
- **來源**：[arXiv:2612.27445](https://arxiv.org/abs/2612.27445)
- **核心內容**：提出 ContrastFlow，一種在測試時（test-time）無需額外訓練的方法，透過對比文字到視覺注意力區域來糾正通用策略在未見場景中的動作生成偏差。

### 5. Native-RUA: Learning to Use Robots Beyond Action Policies
- **作者**：Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen
- **來源**：[arXiv:2612.28879](https://arxiv.org/abs/2612.28879)
- **核心內容**：提出開源 VLM 後訓練方法，使模型能直接從 RGB 畫面與機器人狀態編寫可執行的 Python 次級目標，超越傳統短視界動作策略的多輪控制能力。

### 6. SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation
- **作者**：Nilay Kushawaha, Carlo Alessi, Satvik Sharma, Lorenzo Natale, Egidio Falotico
- **來源**：[arXiv:2612.28667](https://arxiv.org/abs/2612.28667)
- **核心內容**：針對軟體機器人難以建立精確物理模型與整合感測器的問題，提出不需本體感覺反饋的多模態 VLA 策略，直接預測氣動壓力變化。

### 7. COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks
- **作者**：Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim
- **來源**：[Hugging Face / arXiv:2612.27404](https://arxiv.org/abs/2612.27404)
- **核心內容**：提出長期廚房任務的人機協作基準（HRC Benchmark），同時評估機器人操作、規劃、通訊與推論延遲，填補現有評估多處於無人環境的缺口。

---

## Interesting

### 1. EgoCraft: A Recipe for Turning Human Experience into Robot Skills
- **作者**：Yan Huang, Linqing Zhong, Yang Zhao, Yingqiao Wang, Xinyue Zhang
- **來源**：[arXiv:2612.29351](https://arxiv.org/abs/2612.29351)
- **想法亮點**：探討如何透過自動化資料處理管線，將無明確動作標籤且視角、運動學不同的第一人稱人類日常影片，轉化為可供機器人策略學習的有效技能。

### 2. DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network
- **作者**：Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik
- **來源**：[arXiv:2612.29291](https://arxiv.org/abs/2612.29291)
- **想法亮點**：巧妙利用單一擴散網路同時兼具特徵空間世界模型（供快速規劃）與視訊世界模型（供生成評估）的雙重功能，解決傳統方法在計算速度與生成品質間的權衡。

### 3. A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models
- **作者**：Jin Li, Yijun Shen, Mingxi Huang, Boyao Yang, Jingheng Ma
- **來源**：[arXiv:2612.28528](https://arxiv.org/abs/2612.28528)
- **想法亮點**：指出以專家示範訓練的 JEPA 模型容易學到「延續（continuation）」而非「後果（consequences）」，並透過動作激發與動作推論框架來提升泛化至專家軌跡以外目標的能力。

---

## Idea Sparks

1. **從「去噪生成」到「直接預測」的效率博弈**：
   多篇近期研究（如 DirectAct）開始檢討基礎模型中流匹配與反覆去噪的過度運算，轉向直接預測動作塊。這引發了一個後續問題：*在需要即時反應的高動態具身控制中，捨棄去噪過程是否會犧牲掉多峰動作分佈的表達能力，還是能透過架構調整達到動態與準確度的最佳平衡？*

2. **自我導向與世界模型的資料擴增**：
   諸如 `Imitative Autonomous Play`、`Pelican-Sim 2.0` 與 `A$^2$-JEPA` 等研究顯示，利用世界模型進行自主探索與超越專家軌跡的資料合成正成為熱點。這引發了一個後續問題：*當世界模型在自我產生的非平衡或極端情境下訓練時，如何有效避免累積誤差（cumulative error）導致的策略崩潰？*

3. **從短視界動作到長視界多輪代理（Robot-Use Agents）**：
   如 `Native-RUA` 與 `COOK-E` 等工作開始將視覺語言模型延伸至編寫可執行程式碼或人機協作。這引發了一個後續問題：*當 VLM 從單純輸出低階動作轉為多輪子目標規劃時，底層控制器與高層語言推理之間的介面該如何設計，才能將延遲控制在可接受的範圍內？*
