---
layout: post
title: "每日論文雷達｜2026-12-11"
date: 2026-12-11 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- **日期**：2026-12-11
- **主題**：具身智慧 (Embodied Intelligence)
- **收錄數量**：本次爬取總計 1,181 篇論文，經去重與篩選後納入 60 篇候選文，涵蓋視覺-語言-動作模型 (VLA)、世界模型與空間智慧、靈巧與移動操作等關鍵領域。

## Must-Read
### 1. Real-Time VLAs with World Model Foresight
- **作者**：Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui
- **來源**：[arXiv:2612.17132](https://arxiv.org/abs/2612.17132)
- **技術突破與啟發**：
  針對視覺-語言-動作 (VLA) 模型在即時機器人控制中常見的高延遲與非同步動作區塊（Action Chunking）造成的觀察-執行不對齊問題，本篇提出 WM4VLA 框架。該框架透過世界模型預測執行時的視覺觀測，協調機器人動作執行與序列世界模型預測、VLA 推論排程。這項研究為解決高延遲 VLA 模型在動態環境中的閉環控制提供了關鍵的預測性對齊方案，對即時具身決策極具啟發。

### 2. MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos
- **作者**：Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang
- **來源**：[arXiv:2612.16918](https://arxiv.org/abs/2612.16918)
- **技術突破與啟發**：
  VLA 模型極度依賴大規模遙控操作（Teleoperated）軌跡，限制了擴展性。MiDiVLA 提出了利用未標註網際網路影片透過多尺度解耦動態建模來學習潛在動作（Latent Actions）的預訓練框架。研究發現動作資訊分佈於多個量化尺度，且最粗尺度具有獨特的任務定位價值，為突破具身資料瓶頸提供了從大規模無標註視訊中萃取具身先驗的重要途徑。

### 3. PhAIL: Real-Robot Policy Benchmarking from First Principles
- **作者**：Sergey Arkhangelskiy, Dmitry Matov, Vladimir Yakunin, Alexander Sobol
- **來源**：[arXiv:2612.16633](https://arxiv.org/abs/2612.16633)
- **技術突破與啟發**：
  面對物理人工智慧（Physical AI）在快速反應政策、慢思考語言模型與人類操作員之間評估的實際三難困境，作者從第一原理出發建立了閉環真實機器人基準測試框架 PhAIL。透過在共享桌上型設定上執行多政策批次，並以 $L_2$ 正規化解決任務完成率的混淆問題，為具身演算法的公平、可擴展評估建立了一個扎實的標準。

### 4. CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies
- **作者**：Jinhe Tang, Yuhao Wei, Ruixiao Dai, Yanan Zhou, Weiming Zhi
- **來源**：[arXiv:2612.16912](https://arxiv.org/abs/2612.16912)
- **技術突破與啟發**：
  將編碼代理程式（Coding Agents）生成的程式作為強化學習的暫時鷹架（Scaffolds）。當抓取滑動或物件移動時，教師模型會介入並透過評論家評估回報，隨後訓練視覺運動學生模型去模仿這些示範與修正動作。此方法成功將高階程式邏輯無縫轉化為零樣本移動雙臂視覺運動政策，提升了具身代理在動態干擾下的強健性。

## Highly Relevant
### 1. REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation
- **作者**：Wolin Liang, Yuirui Yuan, Chenxu Zhang, Zhoutou Liu, Yang Gao
- **來源**：[arXiv:2612.16579](https://arxiv.org/abs/2612.16579)
- **摘要重點**：探討任務條件下的靈巧手內重抓（In-Hand Regrasping），判斷當前抓取是否符合指定的工具使用情境，並進行即時手內重定向調整。

### 2. FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models
- **作者**：Shenli Zheng, Yu Zhong, Jiacheng Yang, Rongyu Zhang, Zhou Fang
- **來源**：[arXiv:2612.16444](https://arxiv.org/abs/2612.16444)
- **摘要重點**：針對 VLA 模型提出任務條件式的視覺路由框架，透過聯合選擇與聚合視覺 Token 來平衡細節與背景壓縮，降低運算負擔。

### 3. Visual State-Attention Stagnation for Detecting and Escaping VLA Failures
- **作者**：Hyeonbeom Choi, Daechul Ahn, Taewook Kang, Jonghyun Choi
- **來源**：[arXiv:2612.16143](https://arxiv.org/abs/2612.16143)
- **摘要重點**：觀察 VLA 模型在陷入無效動作迴圈時的視覺狀態與注意力停滯現象，提出無需額外模型的自我診斷與逃脫機制。

### 4. GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models
- **作者**：Haijier Chen, Shoujian Zhang, Xiaoquan Sun, Bo Chen, Ziyi Ding
- **來源**：[arXiv:2612.16438](https://arxiv.org/abs/2612.16438)
- **摘要重點**：提出幾何條件式隨插即用動作細化模組，為基底 VLA 模型補充明確的 3D 空間結構與幾何監督。

### 5. Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models
- **作者**：Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh
- **來源**：[arXiv:2612.15996](https://arxiv.org/abs/2612.15996)
- **摘要重點**：設計輕量級視覺專家指派給額外攝影機視角，在不破壞主幹 VLM 視聽路徑的前提下實現高效的多視角整合。

### 6. Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation
- **作者**：Le Liu, Yuhang Yang, Xuan Gao, Zefan Tian, Yiheng Zhang
- **來源**：[arXiv:2612.17206](https://arxiv.org/abs/2612.17206)
- **摘要重點**：結合 VLA 指令理解與幾何預測，透過視角變換扭曲來支援無人機在視角大幅變動時的細粒度導航。

### 7. DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models
- **作者**：Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin
- **來源**：[arXiv:2612.17024](https://arxiv.org/abs/2612.17024)
- **摘要重點**：透過任務導向的安全教師建構與事件感知政策蒸餾，在維持 VLA 任務效能的同時確保執行安全性。

## Interesting
### 1. Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models
- **作者**：Fei Wang
- **來源**：[arXiv:2612.15873](https://arxiv.org/abs/2612.15873)
- **想法亮點**：探討在聯邦微調場景下，針對視覺-語言-動作模型（VLA）的梯度反演攻擊（Gradient Inversion Attacks），突顯了軌跡資料隱私保護在機器人學習中的潛在安全漏洞。

### 2. Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead
- **作者**：Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk
- **來源**：[arXiv:2612.17284](https://arxiv.org/abs/2612.17284)
- **想法亮點**：揭示影片與世界模型在測試「時間之箭 (Arrow of Time)」時，常依賴影片編碼器的不對稱偽影作為捷徑而非真正的時間理解，對動態物理世界模型的評估方法提出強烈警示。

### 3. FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions
- **作者**：Daniel Zou, Shalin Jain, Xianghui Xie, Ziqiang Huang, Hang Qiu
- **來源**：[arXiv:2612.15683](https://arxiv.org/abs/2612.15683)
- **想法亮點**：建構無標記、大規模的 4D 人機互動（HOI）資料集與自動化處理管線，透過融合多視角視覺基礎模型預測，提供豐富的互動示範資料。

## Idea Sparks
1. **多模態預訓練與無標註視訊的尺度對齊**：
   從 MiDiVLA（利用網際網路影片的多尺度解耦潛在動作）與潛在技能世界模型的趨勢來看，如何將網際網路層級的視覺資料轉化為機器人動作先驗已成顯學。
   - *後續問題*：多尺度解耦潛在動作的表徵，是否能與基於文字指令的世界模型（如 WM4VLA）進一步融合，以實現跨本體（Cross-Embodiment）的零樣本轉移？

2. **VLA 模型的即時性與幾何感知補強**：
   多篇論文（如 WM4VLA、GeoRefiner、FocalRoute）皆聚焦於改善 VLA 處理速度、視訊 Token 壓縮及 3D 幾何空間引導的不足。
   - *後續問題*：當我們將世界模型的預測前瞻（Foresight）與幾何精煉器（Geometry Refiner）結合時，能否在維持端到端 VLA 架構優勢的同時，完全消除高動態操作中的軌跡飄移？
