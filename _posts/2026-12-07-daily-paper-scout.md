---
layout: post
title: "每日論文雷達｜2026-12-07"
date: 2026-12-07 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- **日期**：2026-12-07
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次爬取總計 1,360 篇論文，經去重與候選篩選後，涵蓋 60 篇重點論文，並評估出 18 篇高相關與突破性研究。

---

## Must-Read
- **Robot morphology bridges task intent and robot-native action for embodied intelligence**
  - **作者**：Yunpeng Wang, Yichao Cao, Zhongze Wu, Yi Chen, Ming Zeng
  - **連結**：[arXiv:2612.07456](https://arxiv.org/abs/2612.07456)
  - **來源**：arxiv_cs.AI
  - **技術突破點與啟發**：針對跨機械臂或夾爪變更時需重新收集示範資料的痛點，本研究提出 EmbodiX，透過大規模形態特徵預訓練（Morphology-Representation Pretraining）實現未見過機械形體（Unseen Robot Embodiments）的零樣本控制。同步推出包含 110,602 種可追溯配置的大型機械形態資料集 EmbodiVerse-110K。這項工作成功將標準機器人描述轉換為可重用表達，直接將共享任務意圖轉化為符合身體可行性的本機動作，為多形體具身控制提供重要基礎。

- **FAR-1: a robotics-native omni-model**
  - **作者**：FAR Technical Staff
  - **連結**：[arXiv:2612.06623](https://arxiv.org/abs/2612.06623)
  - **來源**：arxiv_cs.RO, arxiv_cs.CV
  - **技術突破點與啟發**：介紹了針對機器人與物理智慧打造的頂尖基礎模型 FAR-1。這是一個自回歸的任意對任意（any-to-any）模型，原生支援文字、影像、深度圖、分割遮罩與機器人動作。在各項關鍵感知與理解任務上超越專門模型（如 SAM 3 與 DepthAnything3），並在即時控制到多模態推理的運算設定中展現強大競爭力，開啟了機器人原生全能模型的新篇章。

---

## Highly Relevant
- **RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model**
  - **作者**：Chenhui Dong, Zhipeng Wang, Haozhe Xu, Wenhao Feng, Yifei Zhao
  - **連結**：[arXiv:2612.06159](https://arxiv.org/abs/2612.06159)
  - **摘要重點**：提出 RoboMo 條件驅動框架，透過語意文字與音樂的時間特徵引導潛在空間條件可微分世界模型，解決人形機器人由高階任務指令自主執行全身動作控制的挑戰。

- **SpecMotion: Toward Open-Ended Robot Motion Control**
  - **作者**：Banghai Zhang, Borui Xu, Wenyuan Shao, Xiaoyu Ma, Hantao Mei
  - **連結**：[arXiv:2612.06860](https://arxiv.org/abs/2612.06860)
  - **摘要重點**：探討突破傳統視覺語言動作模型（VLA）與世界動作模型（WAM）訓練分佈限制的開放式機器人動作控制方法。

- **AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments**
  - **作者**：Andrew Ting Yan Li, Zhelin Yang, Quentin Rouxel, Fei Chen
  - **連結**：[arXiv:2612.06980](https://arxiv.org/abs/2612.06980)
  - **摘要重點**：結合視覺語言模型與強化學習，透過單一人類影片與機器人描述，實現跨各種機械形態的長視距移動操縱（loco-manipulation）策略訓練。

- **MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions**
  - **作者**：Yuwei Gui, Shuai Yuan, Siyuan Meng, Wenhao Cui, Ruibing Hou
  - **連結**：[arXiv:2612.05191](https://arxiv.org/abs/2612.05191)
  - **摘要重點**：提出線上框架 MotionRelay，協調人形機器人動作的即時並行生成與連續執行，降低啟動延遲並允許動態回應中斷指令。

- **CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation**
  - **作者**：Qiwei Li, Jun Guo, Xicheng Gong, Nan Sun, Peiyan Li
  - **連結**：[arXiv:2612.05268](https://arxiv.org/abs/2612.05268)
  - **摘要重點**：聚焦零樣本跨形態操縱，使單一來源形態訓練出的策略能直接適應未見過的機器人本體與相機配置改變。

- **Language to Co-Design (L2D): Towards Self Evolving Robots**
  - **作者**：Kehlani Fay, Michael Tolley, Sha Yi, Xiaolong Wang
  - **連結**：[arXiv:2612.06297](https://arxiv.org/abs/2612.06297)（請參考實際登錄網址 [arXiv:2612.06259](https://arxiv.org/abs/2612.06259)）
  - **摘要重點**：提出免訓練的共同設計（co-design）框架，利用語言提示與測量物理學，將機器人設計與控制器優化轉化為簡單的提示詞任務。

- **Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers**
  - **作者**：Yifei Huang, Yazhao Yang, Zhihui Cai, Xiaolong Wu, Weijia Li
  - **連結**：[arXiv:2612.05294](https://arxiv.org/abs/2612.05294)
  - **摘要重點**：將跨形態追蹤從黑盒子關節設定點預測，升級為動作-旋量（motion-wrench）雙空間阻抗導納架構，避免質量規模差異引起的衝擊崩潰。

- **World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds**
  - **作者**：Haifei Liu, Peiyao Zhao, Shuhan Guo, Yaqing Wang
  - **連結**：[arXiv:2612.05553](https://arxiv.org/abs/2612.05553)
  - **摘要重點**：提出 3DWorld-Nav，透過將持久重建的 3D 世界作為外部介面供預訓練前沿代理主動檢查與導航，減輕心智佈局重構負擔。

- **DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments**
  - **作者**：Juexiao Zhang, Luca Macesanu, Yanheng Zhu, Mohammed K Imam, Yaxi Wang
  - **連結**：[arXiv:2612.06469](https://arxiv.org/abs/2612.06469)
  - **摘要重點**：提出基於特徵空間精確組織的無度量動態空間記憶，利用開放詞彙感知與視覺語言理解克服傳統幾何地圖在長期動態環境中的退化問題。

- **The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences**
  - **作者**：Tuan Van Vo, Anamika J H, Ian Reid
  - **連結**：[arXiv:2612.05956](https://arxiv.org/abs/2612.05956)
  - **摘要重點**：提出根據動作對場景造成的物理後果來判斷動作正確性，解決相機視角改變導致機器人策略失效的感知問題。

- **Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors**
  - **作者**：Gangyang Li, Weitao Zhang, Hongwu Wang, Hongzhe Shi, Chenhao Yu
  - **連結**：[arXiv:2612.05666](https://arxiv.org/abs/2612.05666)
  - **摘要重點**：結合 VR 動態捕捉與雙手三軸力感測，提出從同步動作-力示範中學習的力感知全身控制框架 Thor2。

- **RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos**
  - **作者**：Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang
  - **連結**：[arXiv:2612.06297](https://arxiv.org/abs/2612.06297)
  - **摘要重點**：從第一人稱人類影片中學習互動感知導航，使機器人在動態多人群環境中同時兼顧安全導航與自然對話反應。

- **EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model**
  - **作者**：Yitong Li, Zhen Luo, Luyang Mei, Jinchuan Zhang, Ziquan Lan
  - **連結**：[arXiv:2612.07016](https://arxiv.org/abs/2612.07016)
  - **摘要重點**：利用程式碼世界模型在模擬中學習電梯場景的禮貌社交導航，並實現零樣本真實機器人轉移。

- **Next-WAM: Any-to-any World Action Model for Robotic Manipulation**
  - **作者**：Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang
  - **連結**：[arXiv:2612.05971](https://arxiv.org/abs/2612.05971)
  - **摘要重點**：基於混合轉換器（MoT）架構，將任務意圖推理、視覺預測與精確動作輸出統一在單一多模態框架中。

- **Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots**
  - **作者**：Shiyu Huang, Junjie He, Lianrui Fan, Qize Yu, Zetian Song
  - **連結**：[arXiv:2612.05701](https://arxiv.org/abs/2612.05701)
  - **摘要重點**：提出具身智慧六級框架（LoEI），從程式化控制到學習過程本身的改善，規範自演化機器人的能力評估與發展路線圖。

- **AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction**
  - **作者**：Yufei Liu, Xieyuanli Chen, Zilong Zhang, Ang Li, Hainan Pan
  - **連結**：[arXiv:2612.07435](https://arxiv.org/abs/2612.07435)
  - **摘要重點**：整合互動行為基礎模型與代理機制，透過獎勵、目標與動作提示實現穩健的人形機器人與物件互動。

---

## Interesting
- 本日無特別低關聯或偏門的次要創新構想被列入此區，所有選出之論文皆在跨形態、模擬到真實、或是多模態控制上展現扎實的推進。

---

## Idea Sparks
1. **跨形態通用表示與底層動力學解耦（Cross-Embodiment Representation & Dynamics Decoupling）**：
   - 觀察：如 EmbodiX（2612.07456）與 Zero-Tracker（2612.05294）等研究顯示，當前具身研究正快速由「黑盒子關節預測」轉向「形態特徵預訓練」與「運動-旋量雙空間阻抗控制」，以徹底擺脫對特定機械結構的依賴。
   - 後續問題：如何將力矩感測（Force-Aware）與幾何形態特徵更緊密地結合，以支援動態負載下未見過之異質機械臂的零樣本動態適應？

2. **基於世界模型與程式碼生成環境的 Sim-to-Real 模擬典範轉移**：
   - 觀察：如 EleNav（2612.07016）利用程式碼世界模型自動生成複雜社交場景（如電梯場景），避開了傳統繁瑣的手工建模。
   - 後續問題：利用 LLM/VLM 自動生成的程式碼世界模型，是否能進一步推廣至極端與非結構化戶外環境中的長視距互動導航？

3. **從「相機視角依賴」到「物理後果導向」的策略學習**：
   - 觀察：Tuan Van Vo 等人（2612.05956）指出改變相機視角會破壞策略，因此提出基於動作後果（consequence）而非單純視覺特徵對齊的學習法。
   - 後續問題：在盲操或動態干擾場景中，如何有效即時評估「動作後果」與真實物理世界回饋之間的誤差？
