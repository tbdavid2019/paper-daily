---
layout: post
title: "每日論文雷達｜2026-11-30"
date: 2026-11-30 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-11-30
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次檢索共爬取 1,290 篇論文，經去重與候選篩選後，涵蓋 Hugging Face 及 arXiv (cs.RO, cs.AI, cs.CV, cs.LG) 等來源，共計評估 250 篇，收錄 18 篇高品質研究論文。

## Must-Read

1. **POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception**
   - **作者**：Yiming Ren, Yichuan Yu, Aoru Xue, Yujing Sun, Zhenxuan Wu
   - **連結**：[arXiv:2611.36413](https://arxiv.org/abs/2611.36413)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **技術突破與啟發**：本篇提出一個統一的感知到動作框架（POINT），實現人形機器人在真實網球場上的反應式網球對打。傳統系統高度依賴動態捕捉基礎設施，該研究克服此限制，僅使用單一外部光達（LiDAR）與機載本體感覺。其核心亮點在於結合多模態人形定位與物理引導的球體追蹤（physics-guided ball tracking），整合本體感覺動作、接觸限制與彈跳感知軌跡。這對研究者而言是一大啟發：在面對高度動態、非結構化且具嚴格時間限制的真實物理任務時，精準融合稀疏非同步觀測與物理模型，遠比盲目堆疊龐大視覺模型更具實際部署價值。

## Highly Relevant

1. **Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots**
   - **作者**：Haihong Hao, Hui Zhu, Tingda Zhuang, Wenwen Luo, Chen Liang
   - **連結**：[arXiv:2611.37799](https://arxiv.org/abs/2611.37799)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`
   - **摘要重點**：探討人形機器人導航不應沿用車輪與四足平台的解耦範式，提出 HumiAct 框架，將感知、移動與物理互動緊密耦合，提升全身操作流暢度。

2. **ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision**
   - **作者**：Cao Zhuo, Zhang Yingsheng, Qi Zekun, Chen Xuchuan, Li Zekai
   - **連結**：[arXiv:2611.37854](https://arxiv.org/abs/2611.37854)
   - **來源**：`huggingface`, `arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_cs.CV`
   - **摘要重點**：主張全身智慧應從身體底層向上建立，提出依序學習「動作、語言、視覺」的漸進式框架，先以追蹤器驗證的動作建立基礎馬達能力，再引入高層語意。

3. **Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments**
   - **作者**：Anqi Li, Yijia Weng, Yang You, Yining Hong, Leonidas Guibas
   - **連結**：[arXiv:2611.37955](https://arxiv.org/abs/2611.37955)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`
   - **摘要重點**：針對開放世界中的異質不確定性（如物件位置未知、室友隨意移動物品），提出 BeliefAct，透過基於 LLM 的規劃框架結合想像中的信念引導，在動態環境中規劃任務。

4. **Models Matter: Physical Interaction Effects Reveal the Necessary Model Structure for Reliable Contact-Rich Manipulation Learning**
   - **作者**：Flroian Voigt, Sami Haddadin
   - **連結**：[arXiv:2611.35929](https://arxiv.org/abs/2611.35929)
   - **來源**：`arxiv_cs.RO`
   - **摘要重點**：透過長達兩年、涵蓋 22 種微米級至毫米級接觸豐富（contact-rich）插入任務的調查，評估不同物理結構模型對可靠機器人操作學習的必要性。

5. **DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction**
   - **作者**：Zhenyu Wei, Haoyang Luo, Chixuan Zhang, Guo Chen, Suting Ni
   - **連結**：[arXiv:2611.35954](https://arxiv.org/abs/2611.35954)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **摘要重點**：推出包含同步觸覺感測、第一人稱 RGB-D、身體動作與物件軌跡的多模態第一人稱人類-物件互動（HOI）基準，以改善人形機器人全身靈巧操作的物理一致性。

6. **RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation**
   - **作者**：Haifeng Zhang, Yuchen Wang, Yuchen Bian, Ningze Qi, Shengze Xu
   - **連結**：[arXiv:2611.37700](https://arxiv.org/abs/2611.37700)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **摘要重點**：提出 RoboHome 框架，受機器人移動操作可行性約束，自動在真實樓板上生成全屋模擬場景與長歷程資料，解決真實世界資料收集成本過高問題。

7. **LEAP: Lean as Policy for Verifiable Robot Control**
   - **作者**：Weichen Fan, Kairui Hu, Haiwen Diao, Siyuan Hu, Ziyi Wang
   - **連結**：[arXiv:2611.36564](https://arxiv.org/abs/2611.36564)
   - **來源**：`huggingface`, `arxiv_cs.RO`, `arxiv_cs.CV`, `arxiv_keyword`
   - **摘要重點**：翻轉 VLA 模型先生成單一動作再執行的邏輯，改由語言模型代理將任務的可行動作集寫成 Lean 4 動作家族，結合物理定律實現可驗證的機器人控制。

8. **HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA**
   - **作者**：Guanyu Cai, Zheng Cao, Quanbao Lin, Tengjie Zhu, Guanzhu Ren
   - **連結**：[arXiv:2611.36260](https://arxiv.org/abs/2611.36260)
   - **來源**：`arxiv_cs.RO`
   - **摘要重點**：引入 HuScale 管線，透過以物件為中心的關鍵點姿勢校準可重複的原子技能，並組合為全身參考序列，搭配 KeypointVLA 實現可擴展的任務級資料生成。

9. **PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces**
   - **作者**：Amir Hossain Raj, Dibyendu Das, Harsh Rangwala, Xuesu Xiao
   - **連結**：[arXiv:2611.36906](https://arxiv.org/abs/2611.36906)
   - **來源**：`arxiv_cs.RO`
   - **摘要重點**：開發基於視覺的協同搬運學習框架，允許多個雙足人形機器人將彼此視為單一系統，共同將大型物件透過狹窄通道。

10. **EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory**
    - **作者**：Yiyan Ji, Ziteng Feng, Jiayi Tian, Qianqian Xie, wang jingbo
    - **連結**：[arXiv:2611.36464](https://arxiv.org/abs/2611.36464)
    - **來源**：`arxiv_cs.AI`
    - **摘要重點**：基於 UnrealZoo 建立可配置的 3D 互動環境，提供第一人稱觀測與統一工具介面，專門用於評估多模態大模型在具身任務中的探索、資訊獲取與長期記憶能力。

11. **Localization Is Sufficient for GPS-Denied Aerial Navigation**
    - **作者**：Rukai Gao, Michael Lanier, Eric Xing, Nathan Jacobs
    - **連結**：[arXiv:2611.37888](https://arxiv.org/abs/2611.37888)
    - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
    - **摘要重點**：研究在無 GPS 的空中導航中，僅透過序列觀測與預先獲取的參考地圖進行零樣本視覺地點識別，正式化為連續 POMDP 並證明定位已足夠達成任務。

12. **COACT: Learning Human-Humanoid Collaborative Carrying via Contact-Guided Motion Tracking**
    - **作者**：Yibo Xia, Li Rui, RongSheng Qu, Weixin Li, Yunhong Wang
    - **連結**：[arXiv:2611.35808](https://arxiv.org/abs/2611.35808)
    - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_cs.CV`
    - **摘要重點**：提出接觸引導的動作追蹤框架，從人類-物件-人類示範中學習單一策略，實現從未持握物件開始的提起、搬運與放置等協同行為。

13. **RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation**
    - **作者**：Yifan Luo, Xin Wu, Xiancong Ren, Chenhui Deng, Huimin Ma
    - **連結**：[arXiv:2611.36418](https://arxiv.org/abs/2611.36418)
    - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
    - **摘要重點**：引入代理式 Real2Sim2Real 資料引擎，利用重建代理根據接觸與物件運動差異來優化場景幾何與物理，將單一真實示範擴展為多樣化動作與視覺資料。

14. **EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data**
    - **作者**：Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang
    - **連結**：[arXiv:2611.35934](https://arxiv.org/abs/2611.35934)
    - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
    - **摘要重點**：提出 EgoMirror 框架，透過條件化 4D 場景幾何，將人類第一人稱示範影片轉換為多視角機器人示範，以橋接觀測鴻溝。

15. **Bio-Skin-Palm: An Open-Source Multimodal Tactile Sensor for the Palm of Dexterous Robotic Hands**
    - **作者**：Haoran Guo, Sicheng Xiong, Ruilin Zhang, Haoyang Wang, Chenxi Xiao
    - **連結**：[arXiv:2611.35402](https://arxiv.org/abs/2611.35402)
    - **來源**：`arxiv_cs.RO`
    - **摘要重點**：推出開源且具成本效益的多模態手掌觸覺感測器（Bio-Skin-Palm），整合多種感測模態，補足靈巧手過去過度偏重指尖感測而忽略手掌互動面的缺口。

16. **GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization**
    - **作者**：Hui Liu, Fangqi Zhu, Junhao Li, Xiaoyi Pang, Huang Jiarui
    - **連結**：[arXiv:2611.36926](https://arxiv.org/abs/2611.36926)
    - **來源**：`arxiv_cs.RO`, `arxiv_keyword`
    - **摘要重點**：針對世界模型在像素級訓練容易外觀逼真但物理預測失準的問題，提出基於物理動態對齊（PDA）的後訓練框架，在預測潛在空間中訓練條件式評判器。

17. **Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion**
    - **作者**：Fatemeh Alvankarian, Samarth Chopra, Juan Esteban Carlier Blanco, Owen M. Hoffman, Jianyu An
    - **連結**：[arXiv:2611.36777](https://arxiv.org/abs/2611.36777)
    - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
    - **摘要重點**：提出 VisPro-Phys 框架，利用視覺語言模型（VLM）產生地形物理屬性的偽真值標籤，從本體感覺資料中估算被遮擋戶外地形的物理特性。

## Interesting

1. **Localization Is Sufficient for GPS-Denied Aerial Navigation** (`2611.37888`)：探討在無 GPS 空中導航中，完全依賴視覺地點辨識與預先地圖即可完成目標導航，挑戰了傳統高度依賴慣性導航鏈的設計思維。
2. **Bio-Skin-Palm: An Open-Source Multimodal Tactile Sensor for the Palm of Dexterous Robotic Hands** (`2611.35402`)：將觸覺研究焦點從「指尖」轉移至「手掌」，透過開源硬體設計提供接觸生命週期的全方位多模態感知。

## Idea Sparks

1. **「身體優先 (Body-First)」與「反向演進 (Reverse Learning)」的典範轉移**
   - *觀察*：近期如 ALV (`2611.37854`) 等研究開始挑戰過去「先有高層語言與視覺、再對應動作」的傳統 VLA 範式，主張先建立扎實且經追蹤器驗證的底層馬達與身體動作空間，再向上疊加語言與視覺。這顯示社群正反思如何解決全身人形機器人示範資料稀缺且易失衡的痛點。
   - *後續問題*：當我們以「動作 $\to$ 語言 $\to$ 視覺」的反向順序構建全身智慧時，如何確保底層馬達策略在後續與大型多模態語意模型對齊時，不會喪失原有的動態穩定性與物理泛化能力？
2. **從像素審美到物理動態對齊 (PDA) 的世界模型變革**
   - *觀察*：GroundedDream (`2611.36926`) 指出生成式世界模型常因像素級訓練目標而「金玉其外，敗絮其中」（畫面逼真但物理推論錯誤）。這促使研究者轉向在潛在空間（Latent Space）利用條件式評判器校準真實物理動態。
   - *後續問題*：在不依賴高成本密集真實資料的情況下，如何有效利用模擬器或大規模物理引擎來監督潛在空間中的動態對齊，以防止世界模型在多階段長歷程滾動（multi-chunk rollout）時出現誤差累積？
3. **形式化驗證（Formal Verification）與學習型策略的融合**
   - *觀察*：LEAP (`2611.36564`) 提出讓語言模型代理將任務可行動作集寫成 Lean 4 動作家族，將物理定律與機器人控制透過形式化邏輯先定義再選擇，而非盲目試錯。
   - *後續問題*：這種將符號邏輯驗證（如 Lean 4）與底層資料驅動策略（VLA）結合的方法，能否擴展到高頻率、高度動態的人形機器人全身移動與接觸操作中，而不受限於運算延遲？
