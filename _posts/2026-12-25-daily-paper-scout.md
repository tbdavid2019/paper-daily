---
layout: post
title: "每日論文雷達｜2026-12-25"
date: 2026-12-25 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- **日期**：2026-12-25
- **主題**：具身智慧（Embodied Intelligence）
- **收錄數量**：本次爬取總計 1,524 篇論文，經去重與候選篩選後，涵蓋 60 篇高品質預印本，並嚴選出 18 篇最具代表性的前沿研究進行深度解析。
- **資料統計**：涵蓋 Hugging Face、arXiv (cs.RO, cs.AI, cs.CV, cs.LG) 等多源資料庫，其中機器人與具身智慧關鍵字高度匹配之核心論文計 71 篇。

## Must-Read

### ORIGIN-0: Embracing Action-Centric Physical AI Pretraining
- **作者**：Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu
- **連結**：[arXiv:2612.40796](https://arxiv.org/abs/2612.40796)
- **來源**：arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV
- **技術突破點與啟發**：
  本研究指出，如同大型多模態模型（MLLMs）仰賴以語言為中心的下一個 Token 預測（Next-Token Prediction）實現規模化，實體智慧（Physical AI）的規模化瓶頸在於過去架構過度分散於 VLA、世界動作模型（WAM）等。作者提出「以動作為中心（Action-Centric）」的學習目標，透過在物理互動中進行自我監督的下一個潛在變數預測（Next-Latent Prediction），成功統一了物理世界的預測與決策。
- **工程落地與商業切入點**：
  適合應用於需要跨本體、跨任務的大規模機器人基礎模型（Foundation Model）預訓練。工程團隊可藉此建立統一的動作潛在空間，降低針對異質機器人硬體進行微調的算力成本，並提升長序列操作的泛化能力。

### GRAM: Geometric Relational Action Model for Robotic Manipulation
- **作者**：Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai
- **連結**：[arXiv:2612.40603](https://arxiv.org/abs/2612.40603)
- **來源**：arxiv_cs.RO, arxiv_cs.CV
- **技術突破點與啟發**：
  現今許多視覺-語言-動作（VLA）模型透過預測未來視覺目標來引導動作，但作者發現此機制容易讓策略學習到捷徑（Shortcuts），因而限制了空間泛化能力。GRAM（Geometric Relational Action Model）創新性地將幾何感知、關係建模與動作提案生成進行整合，確保模型在遭遇未見過的空間配置時，依然能依賴嚴謹的幾何約束來規劃抓取與操作動作。
- **工程落地與商業切入點**：
  極適合導入具備高動態與複雜空間互動需求的工業分揀或倉儲物流機器人。此方法能有效降低因環境光影變化或物體擺放角度微調所導致的辨識失敗率，減少產線上重新校正的停機時間。

### WAM Beats VLA on Most Tasks in a Controlled Comparison
- **作者**：Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo
- **連結**：[arXiv:2612.41454](https://arxiv.org/abs/2612.41454)
- **來源**：huggingface, arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.CV
- **技術突破點與啟發**：
  過去對 VLA 與世界動作模型（WAM）的比較往往受到預訓練骨幹與訓練排程不同的干擾。本研究進行了嚴格的控制實驗，採用規模相當的 Qwen3-VL-8B 與 Wan2.2-TI2V-5B 作為骨幹，並搭配相同設計的 638M 參數流匹配（Flow-Matching）動作專家進行對比。實驗結果顯示，在多數具身操作任務中，W-WAM（World Action Model）展現出比 VLA 更優異的任務成功率。
- **工程落地與商業切入點**：
  為機器人架構選型提供關鍵的參考依據。當系統需要強大的動態預測與反應能力時，優先採用 WAM 架構能比單純依賴 VLA 獲得更好的物理模擬與決策表現，有助於優化邊緣端模型推論的投資報酬率。

---

## Highly Relevant

- **Blink: Efficient Egocentric Video Labeling for Robot Foundation Models**
  - **作者**：Runyu Lu, Shenggui Li, Ang Chen, Mosharaf Chowdhury
  - **連結**：[arXiv:2612.40092](https://arxiv.org/abs/2612.40092)
  - **摘要重點**：針對超過百萬小時的第一人稱視角（Egocentric）機器人訓練影片，提出優化標註管線。傳統視覺 SLAM 佔去 74%-85% 的運算時間，本研究透過架構改進大幅降低運算成本，解決大規模機器人數據預處理的硬體瓶頸。

- **WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models**
  - **作者**：Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang
  - **連結**：[arXiv:2612.41035](https://arxiv.org/abs/2612.41035)
  - **摘要重點**：探討大型語言模型直接編寫權重更新程式（Weight Space Programming）在 VLA 模型中的跨任務泛化能力，透過 SmolVLA 與 X-VLA 在 LIBERO 與 Meta-World 的實驗，驗證編輯規則的轉移效益。

- **MoRA-World: A World Robots Can Practice In**
  - **作者**：Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng
  - **連結**：[arXiv:2612.40964](https://arxiv.org/abs/2612.40964)
  - **摘要重點**：結合影片生成與 3D 具體引導的混合神經模擬器，利用 MiniMax H3 預測場景物件對機器人動作的反應，提供機器人進行平行化試驗的高擬真訓練世界。

- **From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets**
  - **作者**：Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen
  - **連結**：[arXiv:2612.39800](https://arxiv.org/abs/2612.39800)
  - **摘要重點**：提出由下而上的自迴歸生成方法，能合成具備幾何細節、外觀、運動學連接與物理屬性的模擬就緒（Sim-Ready）3D 資產，為具身學習提供豐富的虛擬訓練物件。

- **SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation**
  - **作者**：Wenzhi He, Yang Li
  - **連結**：[arXiv:2612.40948](https://arxiv.org/abs/2612.40948)
  - **摘要重點**：運用 3D 高斯分佈濺射（3DGS）世界模型構建機器人資料引擎，解耦並擴展視覺環境的多樣性，有效提升策略在未見過場景中的抓取與操作泛化力。

- **AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation**
  - **作者**：Haoyin Fan, Yifan Zhang, Xu Yang, Zilong Huang, Xianyu Shu
  - **連結**：[arXiv:2612.41209](https://arxiv.org/abs/2612.41209)
  - **摘要重點**：針對 EngineAI T800 Pro 雙足人形機器人全身移動操作（Loco-Manipulation）推出包含 18 項任務與 62 個評分階段的診斷式模擬基準，並提供嚴格的真實與模擬（Real-to-Sim）驗證。

- **Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space**
  - **作者**：Wanshui Gan, Jinghao Yan, Kaixu Chen, Xinyu Lian, Qiao Yu
  - **連結**：[arXiv:2612.39846](https://arxiv.org/abs/2612.39846)
  - **摘要重點**：建立評估視覺語言模型（VLMs）在公制空間中原生空間編碼能力的基準測試，實證大型模型在駕駛、室內與桌面環境重建可執行 3D 程式的強大潛力。

- **WorldPACE: Physically Aligned Post-Training for Reliable World Modeling**
  - **作者**：Yuquan Xue, Chuanrui Zhang, Zhiliang Zhu, Zhirui Fang, Jinwei Liu
  - **連結**：[arXiv:2612.40834](https://arxiv.org/abs/2612.40834)
  - **摘要重點**：針對世界模型常出現幻覺、接觸動力學不準確的問題，提出物理對齊的後訓練（Post-Training）框架，強約物理一致性約束，以確保機器人行為模擬的可靠度。

- **JASPER: Joint Action-State Prediction with Embedding Regularization**
  - **作者**：Akash Karnatak, Abhishek Parmar, Anurag Maurya
  - **連結**：[arXiv:2612.40588](https://arxiv.org/abs/2612.40588)
  - **摘要重點**：提出端到端潛在世界動作模型，聯合學習編碼器、無動作條件的未來預測器以及策略網路，改善傳統模型在測試時無法有效利用想像未來的缺點。

- **Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement**
  - **作者**：Yuxing Qin, Shuai Tian, Yuhui Chen, Yupeng Zheng, Mingcai Zhou
  - **連結**：[arXiv:2612.40531](https://arxiv.org/abs/2612.40531)
  - **摘要重點**：針對充滿複雜接觸動態的高摩擦/接觸操作任務，提出線上強化學習框架，將獎勵最大化與推論時的成本感知動作優化進行解耦，兼顧效率與硬體安全性。

---

## Interesting

- **CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows**
  - **作者**：Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu
  - **連結**：[arXiv:2612.41332](https://arxiv.org/abs/2612.41332)
  - **摘要重點**：利用專業電腦輔助設計（CAD）工作流程作為基準，測試多模態代理在需要長序列視覺空間推理與工具操作的生產力任務上的表現。

- **VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB**
  - **作者**：Tianyi Yan, Zijun Wang, Dubing Chen, Jiasen Zheng, Xingtai Gui
  - **連結**：[arXiv:2612.40194](https://arxiv.org/abs/2612.40194)
  - **摘要重點**：提出純粹由多視角 RGB、語言與動作輸入驅動的 3D 原生世界動作框架，利用 4D 語意佔用場（Semantic Occupancy Fields）監督工作空間中的自由空間與遮擋結構。

- **GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents**
  - **作者**：Yuanshuai Li, Yuping Yan, Yunqi Zhao, Jiaqi Cheng, Bingxun Guo
  - **連結**：[arXiv:2612.41331](https://arxiv.org/abs/2612.41331)
  - **摘要重點**：為長序列機器人代理（Robot-Use Agents）導入輕量級、具決定性的物理計算，將高階語言規劃與底層物理執行進行接地（Grounding），以精準修復任務中斷處。

- **WorldShop: Training-Free Scene Editing for Interactive World Models**
  - **作者**：Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag
  - **連結**：[arXiv:2612.41455](https://arxiv.org/abs/2612.41455)
  - **摘要重點**：針對互動式世界模型提出免訓練的場景編輯框架，允許使用者在互動探索過程中對先前已生成的內容進行持續性修改。

- **Strongly Language-Centric Causal World Models**
  - **作者**：Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng
  - **連結**：[arXiv:2612.41447](https://arxiv.org/abs/2612.41447)
  - **摘要重點**：探討以語言為中心的因果世界模型，透過提高每影格的文本 Token 密度與更新頻率，利用語言處理物理因果關係，其表現優於傳統僅將語言作為淺層提示詞的影片模型。

---

## Idea Sparks

1. **從視覺目標導向轉向幾何關係約束的動作生成**
   - **觀察**：如同 `GRAM` 與 `VoxWAM` 的研究指出，傳統 VLA 模型過度依賴視覺目標或相機視錐，容易導致空間泛化失效。結合 3D 語意佔用場與幾何關係建模，能有效建立不依賴特定相機視角的穩定動作空間。
   - **後續研究切入問題**：如何在保持大型模型語言理解優勢的同時，將 3D 空間佔用場（Semantic Occupancy Fields）嵌入至 Transformer 架構的注意力機制中，以提升端到端機器人在動態混雜環境中的空間定位與操作精確度？

2. **世界模型（WAM）與線上強化學習（Online RL）的結合與推論時修正**
   - **觀察**：`WAM Beats VLA` 與 `Constrained Chunking` 顯示，世界動作模型在預測能力上展現優勢，但在接觸密集（Contact-Rich）任務中仍需推論時的成本感知優化（Inference-Time Refinement）來防範硬體碰撞與過度受力。
   - **後續研究切入問題**：如何利用具備物理對齊後訓練（如 `WorldPACE`）的世界模型作為線上強化學習的環境代理，在零樣本（Zero-Shot）推論階段實現毫秒級的安全限制檢查與路徑修正？

3. **大規模第一人稱視角影片的高效資料引擎與輕量標註管線**
   - **觀察**：隨著百萬小時級第一人稱視角影片的累積，如 `Blink` 與 `SplatWorlds` 所示，傳統 SLAM 與 3D  реконструкция 正成為 GPU 運算成本的主要瓶頸。
   - **後續研究切入問題**：如何設計非基於傳統稠密 SLAM、而是基於神經隱式表徵（Neural Implicit Representations）的極速串流標註管線，以降低機器人基礎模型預訓練前的資料處理時間與硬體門檻？
