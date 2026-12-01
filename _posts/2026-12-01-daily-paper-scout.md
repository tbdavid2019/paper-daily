---
layout: post
title: "每日論文雷達｜2026-12-01"
date: 2026-12-01 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-01
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次爬取總計 1,519 篇論文，經去重複與窗格篩選後獲得 1,134 篇候選，評估後正式收錄 60 篇。
- **資料統計**：涵蓋 Hugging Face 及 arXiv 相關分類（`cs.RO`、`cs.AI`、`cs.CV`、`cs.LG`），其中符合關鍵字對應的有 196 篇。今日焦點集中於視覺語言動作模型（VLA）、機器人基礎模型、世界模型與具身自我改善（Recursive Self-Improvement, RSI）等前沿突破。

---

## Must-Read

### 1. Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware
- **作者**：Yida Yang, Ao Zhou, Wei He, Guang Chen
- **來源**：[arXiv:2611.39816](https://arxiv.org/abs/2611.39816)
- **技術突破點**：過去的具身智慧代理多半著重於軟體控制與策略最佳化，而硬體則維持不變。本文推出 **HardwareRSI**，這是首個針對機器人硬體進行遞歸自我改善（RSI）的框架。閉環操作代理能從執行回饋中識別現有硬體的侷限，並利用每次修改後的設計觀測來引導下一步的硬體變更（包含機構與感測器）。
- **研究者啟發**：將自我改善的迴圈從「軟體運算」推進至「硬體實體設計」，打破了傳統機器人開發中硬體固定的盲點，為具身代理實現真正自主進化開啟了新路徑。

### 2. RoMA: VLM as Universal Robot Policy via Environment Scaling
- **作者**：Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu
- **來源**：[arXiv:2611.41797](https://arxiv.org/abs/2611.41797)
- **技術突破點**：本研究指出視覺語言模型（VLMs）原生具備的世界知識、程式碼編寫與 3D 幾何推理能力，足以轉化為具身世界模型與端到端機器人策略 **RoMA**。透過 VLM 程式碼代理自動合成 5,000 個具備驗證機制的模擬環境，使 RoMA-27B 能夠在**完全不需要外部機器人數據或人類示範**的情況下進行訓練。
- **研究者啟發**：示範資料往往是具身模型規模化的瓶頸。利用 VLM 的程式碼合成能力實現環境規模化與自我監督，是擺脫資料荒的重要典範轉移。

---

## Highly Relevant

1. **WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception**
   - **作者**：Yutian Zhang 等人
   - **來源**：[arXiv:2611.41697](https://arxiv.org/abs/2611.41697)
   - **簡介**：針對人形機器人全身操作提出自我進化框架，結合世界模型規劃與主動感知，在部署中重複利用並累積驗證經驗。

2. **QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation**
   - **作者**：Zhiming Xu 等人
   - **來源**：[arXiv:2611.40244](https://arxiv.org/abs/2611.40244)
   - **簡介**：探討四足全身複合具身的 VLA 管道，透過解耦「協調發現」與「執行控制」，解決四足機械臂缺乏直接動作重定標（retargeting）的難題。

3. **ViSiR-Parkour: Visual Sim-to-Real Locomotion for Scalable and Generalizable Legged Robot In-the-Wild Parkour**
   - **作者**：Haitong Wang 等人
   - **來源**：[arXiv:2611.39105](https://arxiv.org/abs/2611.39105)
   - **簡介**：結合進度感知地形重新分配（PATR）課程學習法，實現野外具身機器人視覺跑酷的強健 Sim-to-Real 轉移。

4. **Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation**
   - **作者**：Zhaoyuan Gu
   - **來源**：[arXiv:2611.40646](https://arxiv.org/abs/2611.40646)
   - **簡介**：探討人形機器人在面對非預期干擾與不確定接觸時，如何透過強健控制奠定真實世界自主操作的基石。

5. **UNMAKE: Language-Agent Planning over Structured World States for Adaptive Dual-arm Robotic Disassembly**
   - **作者**：Adip Das 等人
   - **來源**：[arXiv:2611.41012](https://arxiv.org/abs/2611.41012)
   - **簡介**：提出雙臂自適應電子廢棄物拆解框架，利用語言代理在感知扎根的結構化世界狀態上進行互動規劃。

6. **RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation**
   - **作者**：Yu Bai 等人
   - **來源**：[arXiv:2611.41507](https://arxiv.org/abs/2611.41507)
   - **簡介**：探討透過代理式組合與適應來規模化人形機器人通用智慧，並放寬資料採集上的嚴格限制。

7. **X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots**
   - **作者**：Kaige Liu 等人
   - **來源**：[arXiv:2611.40488](https://arxiv.org/abs/2611.40488)
   - **簡介**：提出階層式跨型態對抗框架，解決不同人形機器人形態下的高動態機器人對戰（如拳擊）互動難題。

8. **Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation**
   - **作者**：Mingchao Qi 等人
   - **來源**：[arXiv:2611.38702](https://arxiv.org/abs/2611.38702)
   - **簡介**：透過將像素對齊的點雲圖融合進視覺標記中，讓 7B VLM 能夠在 3D 空間中完整扎根具身推理鏈（包含接觸點與放置位置）。

9. **Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds**
   - **作者**：Chang Dong 等人
   - **來源**：[arXiv:2611.39809](https://arxiv.org/abs/2611.39809)
   - **簡介**：介紹 EVA 框架，探討如何透過遞歸自我改善，實現從虛擬代理到實體世界的漸進式轉移。

10. **Terrain-as-Mimic: Co-Optimization of Terrain and Policy for Multi-Contact Physics-Based Humanoid Motion Imitation**
    - **作者**：Yifei Zhao 等人
    - **來源**：[arXiv:2611.41517](https://arxiv.org/abs/2611.41517)
    - **簡介**：提出 Mimic-T-Gen，透過共同最佳化地形與模仿策略，將純動作捕捉資料（motion-only clips）在無實體場景觀測下對齊物理世界。

11. **LoGo: Look-to-Go via Task-Aware Active Perception for End-to-End Legged Mobility**
    - **作者**：Dapeng Jia 等人
    - **來源**：[arXiv:2611.39475](https://arxiv.org/abs/2611.39475)
    - **簡介**：借鏡人類主動尋找任務相關視覺資訊的行為，提出聯合學習主動視覺感知、導航與全身行走的端到端強化學習框架。

12. **RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation**
    - **作者**：Zihan Yang 等人
    - **來源**：[arXiv:2611.40428](https://arxiv.org/abs/2611.40428)
    - **簡介**：為解決通用大模型直接生成動作時的決策頻率與延遲困境，提出多時間尺度監控增強控制層級（MATCH）。

13. **Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering**
    - **作者**：Hongjin Chen 等人
    - **來源**：[arXiv:2611.41729](https://arxiv.org/abs/2611.41729)
    - **簡介**：提出 NavCWM，透過可執行的 3D 場景程式碼，在導航中將語意路徑規劃與視覺像素渲染進行解耦，避免生成式影片的模態崩潰。

14. **WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation**
    - **作者**：Chengzhi Wang 等人
    - **來源**：[arXiv:2611.41757](https://arxiv.org/abs/2611.41757)
    - **簡介**：建立自我進化的代理 harness 與連續動作評估基準，用於評估具身世界模型的物理合理性與 3D 幾何表現。

15. **Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model**
    - **作者**：Yifei Yuan 等人
    - **來源**：[arXiv:2611.40448](https://arxiv.org/abs/2611.40448)
    - **簡介**：透過可微分肌肉骨骼世界模型，訓練控制 354 條肌肉的全身肌肉驅動運動通用代理。

16. **FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos**
    - **作者**：Zhe-Han Mo 等人
    - **來源**：[arXiv:2611.40406](https://arxiv.org/abs/2611.40406)
    - **簡介**：提出 FreeAct 框架，將生成的具身影片轉化為物理扎根的監督信號，實現無需示範的機器人適應。

---

## Interesting

1. **Myodyssey (arXiv:2611.40448)**：跳脫傳統剛體機器人控制，直接挑戰 354 條冗餘肌肉的肌肉骨骼（Musculoskeletal）世界模型訓練。雖然應用場景相對前沿小眾，但對於生物力學與仿生具身智慧的結合提供了極具創意的工程實現。
2. **X-Box (arXiv:2611.40488)**：以機器人之間的「拳擊對抗」作為跨型態（Cross-Embodiment）動態互動的測試台。將對抗策略與 motion tracking 階層化解耦，為高動態多形體互動提供了有趣的思路。

---

## Idea Sparks

1. **從「軟體自我改善」到「硬體迴圈進化」**
   - **觀察**：近期如 HardwareRSI (arXiv:2611.39816) 的出現，顯示具身智慧代理的自我改善（RSI）已不侷限於政策微調或程式碼修正，而是開始將硬體機構與感測器配置納入閉環迴圈。
   - **具體後續問題**：當硬體設計納入自動化代理迴圈後，代理在面臨動態未知環境時，如何平衡「修改控制策略」與「重新設計物理硬體」的時間尺度與成本效益？

2. **以程式碼與符號化世界模型取代像素級影片生成**
   - **觀察**：NavCWM (arXiv:2611.41729) 與 RoMA (arXiv:2611.41797) 顯示，利用 3D 場景程式碼或可執行環境合成來替代容易發生模態崩潰的像素/潛在空間影片生成，正成為具身世界模型的新主流。
   - **具體後續問題**：在需要處理高度非結構化、柔性體或流體互動的真實場景中，基於程式碼的符號化世界模型是否會面臨語意表達的極限？如何將連續的物理觸覺回饋有效回寫至程式碼生成架構中？

3. **從運動捕捉到「場景-地形共最佳化」的實體扎根**
   - **觀察**：Mimic-T-Gen (arXiv:2611.41517) 透過地形與模仿策略的共最佳化（Terrain-as-Mimic），成功在沒有真實場景觀測下將純動作捕捉剪輯對齊物理世界。
   - **具體後續問題**：這種「由動導場」的逆向工程方法，能否推廣至高度複雜且具備互動工具的人類日常環境中？
