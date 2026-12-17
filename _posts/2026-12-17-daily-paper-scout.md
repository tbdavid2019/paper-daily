---
layout: post
title: "每日論文雷達｜2026-12-17"
date: 2026-12-17 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- **日期**：2026-12-17
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次從總計 1,503 篇原始文獻中過濾並去重複，保留 552 篇新候選論文，精選出 18 篇高度相關之研究進行深度分析。
- **資料統計**：涵蓋領域包含機器人學 (`arxiv_cs.RO`)、人工智慧 (`arxiv_cs.AI`)、電腦視覺 (`arxiv_cs.CV`) 與機器學習 (`arxiv_cs.LG`)。

---

## Must-Read
這幾篇論文在資料擴展、模擬真實對齊與動態任務基準上帶來了突破性的進展，極具啟發性：

1. **Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos**
   - **作者**：Feng Jiang, YuAn Wang, Yuntian Wang, Yue Zhang, Shawn Xie
   - **連結**：[arXiv:2612.25745](https://arxiv.org/abs/2612.25745)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`, `arxiv_cs.LG`, `arxiv_keyword`
   - **突破點與啟發**：通用型視覺-語言-動作 (VLA) 模型長期受限於機器人操作資料的規模與多樣性。本研究系統性探討如何利用富含物件、場景與技能但缺乏結構化動作標註的「開源網際網路影片」來預訓練 Web-VLA。這為突破機器人資料採集成本高昂的瓶頸提供了強而有力的資料規模化途徑。

2. **LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving**
   - **作者**：Jinhyung Kim, Dowon Kim, Jung Min Lee, Gunhee Lee, Hyunmin Lee
   - **連結**：[arXiv:2612.25945](https://arxiv.org/abs/2612.25945)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`, `arxiv_cs.LG`, `arxiv_keyword`
   - **突破點與啟發**：現有的桌面 VLA 基準大多假設環境靜止。LIBERO-Belt 引入了延伸至動態時間軸的模擬基準，讓目標物件或目標容器在輸送帶上以可控速度移動，且多實例場景需要未明示數量的重複操作。這對評估 VLA 在真實動態環境下的非同步控制與反應能力具有關鍵價值。

3. **Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution**
   - **作者**：Jin Cao, Wenkun He, Shixun Huang, Haonan Ge, Yunze Liu
   - **連結**：[arXiv:2612.26114](https://arxiv.org/abs/2612.26114)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **突破點與啟發**：指出視覺上逼真的 Real-to-Sim 重播不代表控制器能在實體硬體上存活。Narcissus 提出了一套開源框架，透過日常機器人影片與已知幾何資訊，將快速物理引擎與離線路徑追蹤相機光學解耦，建立能讓代理程式在真實硬體怪癖下反覆練習、部署並利用真實日誌精煉數位雙胞胎的閉環架構。

4. **EtherWM: Large Video Models for Minute-Long Robot World Modeling**
   - **作者**：Shiqin Nie, Junyu Wu, Youyi Kou, Xiang Liu, Brian Qiu
   - **連結**：[arXiv:2612.26939](https://arxiv.org/abs/2612.26939)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`
   - **突破點與啟發**：將大型影片模型調適至機器人世界模型時，常面臨動態追隨與互動一致性無法持續數分鐘的挑戰。EtherWM 透過輕量級 Motion Tower 預測潛在狀態變化，結合分析去噪校正與凍結的大型視訊骨幹，實現長達一分鐘的機器人世界建模，大幅推進了長時序預測的能力。

---

## Highly Relevant
這些論文在具體架構優化、控制策略、模擬與實際對齊上提供了扎實的研究貢獻：

1. **SeamPrune: One Visual-Token Pruner for Any Driving VLA**
   - **作者**：Jiayan Deng, Zhengnan Deng, Peng Xu, Pei Long, Shaohua Wan
   - **連結**：[arXiv:2612.25979](https://arxiv.org/abs/2612.25979)
   - **來源**：`arxiv_cs.AI`, `arxiv_cs.CV`, `arxiv_keyword`
   - **簡評**：針對駕駛 VLA 消耗大量視覺 Token 的問題，透過極輕量的 MLP 學習介面評分，在語言模型層運算前進行高效剪枝。

2. **ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation**
   - **作者**：Litao Liu, Qi Zhang, Sixu Lin, Yunpeng Qing, Haoran Zhang
   - **連結**：[arXiv:2612.25728](https://arxiv.org/abs/2612.25728)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_cs.LG`
   - **簡評**：改良 CVAE 動作頭的固定先驗問題，提出適應性先驗（Adaptive Prior）以解決訓練與推論的不匹配。

3. **AuraWorld: An Agent Harness for Self-Evolving Code to World**
   - **作者**：Yaqi Zhao, Zeyue Tian, Lin Wang, Mingzhe Zheng, Mengtian Li
   - **連結**：[arXiv:2612.26709](https://arxiv.org/abs/2612.26709)
   - **來源**：`huggingface`, `arxiv_cs.AI`, `arxiv_cs.CV`
   - **簡評**：讓代理程式撰寫並自我演化程式碼定義的世界，藉此驅動影片擴散模型渲染出更真實的環境觀測。

4. **Improving Counterfactual Action Faithfulness for Surgical World Models**
   - **作者**：Ziyan Wu, Zhongpai Gao, Benjamin Planche, Meng Zheng, Chaoyi Zhou
   - **連結**：[arXiv:2612.25474](https://arxiv.org/abs/2612.25474)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_cs.CV`
   - **簡評**：提出 SurgVerse 以改善手術影片世界模型中的反事實動作忠實度，提升停止與夾持指令的響應準確度。

5. **Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation**
   - **作者**：Xingping Chen, Zihao Mo, Yimin Chen, Yu Lu, Zhanghui Kuang
   - **連結**：[arXiv:2612.26742](https://arxiv.org/abs/2612.26742)
   - **來源**：`arxiv_cs.RO`, `arxiv_keyword`
   - **簡評**：結合 GPT-6 Astra 與 RoboMME VLA，處理高度依賴記憶與任務歷史的機器人操作。

6. **Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation**
   - **作者**：Zhonghao Yan, Hao Chen, Nuowei Han, Di Wu, Xuheng Zhang
   - **連結**：[arXiv:2612.26675](https://arxiv.org/abs/2612.26675)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **簡評**：提出強化在線蒸餾 (ReOPD)，在 VLA 後訓練中平衡教師引導與環境回饋，避免稀疏獎勵造成的收斂緩慢。

7. **Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators**
   - **作者**：Qin Zhao, Haobo Li, Yanhong Zeng, Xinyang Wang, Zeyu Lou
   - **連結**：[arXiv:2612.26425](https://arxiv.org/abs/2612.26425)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **簡評**：透過 TwinTrial 實驗協議探討世界模型作為策略評估器的局限性，指出相關性高不等於單一試驗的決策一致性。

8. **DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation**
   - **作者**：Xiangyu Chen, Chuhao Zhou, Jiaxiao Shi, Yuxuan Hu, Yue Yang
   - **連結**：[arXiv:2612.25982](https://arxiv.org/abs/2612.25982)
   - **來源**：`arxiv_cs.RO`
   - **簡評**：建立整合觸覺、雙手靈巧操作、模仿學習與強化學習的統一研究平台。

9. **World-Model-Based System Identification and Adaptive Humanoid Control**
   - **作者**：Wenxi Chen, Vittorio Pastore, Alessandro Roncone, Mac Schwager
   - **連結**：[arXiv:2612.25700](https://arxiv.org/abs/2612.25700)
   - **來源**：`arxiv_cs.RO`
   - **簡評**：利用可微分世界模型進行系統辨識 (WMsysID)，實現無須模擬器評估的梯度式適應性人形機器人控制。

---

## Interesting
這些研究關聯較間接或偏向特定視角，但具備有趣的創新思維：

1. **Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies**
   - **作者**：Momen Khalil, Julia Duerr, Johannes Hechtl, Philipp Schmitt, Benjamin Busam
   - **連結**：[arXiv:2612.26913](https://arxiv.org/abs/2612.26913)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **簡評**：引入相對投影相機編碼 (Cam-GRIP)，探討如何讓模仿策略對相機配置變更具備更好的視角強健性。

2. **Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control**
   - **作者**：Qihang Chen, Tengjie Li, Hongwei Lu, Shikui Tu
   - **連結**：[arXiv:2612.26909](https://arxiv.org/abs/2612.26909)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.LG`
   - **簡評**：探討了一個反直覺的現象：更精確的表徵與探針分數未必能提升實際閉環控制的成功率，點出表徵學習與動作執行的脫節。

3. **CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI**
   - **作者**：Yiji Chen, Yuchen Xi, Youhan Xie, Zhengjie Shu, Lai Jiang
   - **連結**：[arXiv:2612.26777](https://arxiv.org/abs/2612.26777)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
   - **簡評**：專注於為具身 AI 階層式生成具備室內外動態連通性的社群與模擬資產，擴大訓練場景的豐富度。

4. **Context as Action: Composable Language Interventions for Time-Series World Models**
   - **作者**：Gary Simethy, Daniel Ortiz-Arroyo, Petar Durdevic
   - **連結**：[arXiv:2612.26681](https://arxiv.org/abs/2612.26681)
   - **來源**：`arxiv_cs.AI`, `arxiv_cs.LG`
   - **簡評**：將文字脈絡視為潛在世界模型的「動作 (Action)」，在時間序列預測中模擬策略衝擊與外部干預。

---

## Idea Sparks
1. **跨視角與網際網路影片的動作萃取泛化**
   - *觀察*：近期如 Web-VLA 等研究嘗試利用不受控的第三方網路影片來擴大資料規模，而 Cam-GRIP 則探討相機幾何編碼對視角變化的強健性。這兩者暗示未來的具身代理模型可能解耦「海量網際網路視覺理解」與「精確的相對幾何對齊」。
   - *後續問題*：當我們從毫無動作標註的第三方影片中預訓練 VLA 時，如何設計幾何感知機制來自動校正跨視角與跨具身的動作對齊誤差？

2. **表徵學習與動作執行的不一致性 (Knowing Is Not Acting)**
   - *觀察*：多篇論文（如 Qihang Chen 等人的研究）指出，更好的表徵與更精準的狀態預測並不一定能直接轉化為更高的任務成功率。這反映出策略模型在從「狀態感知」過渡到「連續控制動作」時存在嚴重的鴻溝。
   - *後續問題*：在具身控制中，傳統的輔助幾何監督與最終的策略梯度最佳化之間，應如何建立更緊密的激勵機制以消除「知道卻不會做」的現象？

3. **從長時序世界模型到動態互動基準的評估對齊**
   - *觀察*：EtherWM 成功將世界模型的預測拉長至一分鐘尺度，而 LIBERO-Belt 與 TwinTrial 則分別針對動態輸送帶與世界模型作為策略評估器的協議進行基準測試。
   - *後續問題*：在長時序（如分鐘級）的世界模型模擬中，如何有效結合在線環境回饋來避免累積誤差，並作為可靠的機器人策略離線評估器？
