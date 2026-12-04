---
layout: post
title: "每日論文雷達｜2026-12-04"
date: 2026-12-04 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況
- **日期**：2026-12-04
- **主題**：具身智能（Embodied Intelligence）
- **收錄數量**：本次共爬取 1,537 篇論文，經去重後保留 1,195 篇候選，評估了 250 篇核心決策論文，最終精選出 18 篇高質量研究進行深度追蹤與推薦。

## Must-Read
### Teaching Robots to Grasp Unknown Objects using Foundation Models and Quality-Diversity Algorithms
- **作者**：Alessandro Tarsi, Mohamed Amine Marnissi, Mahdi Khoramshahi, Stephane Doncieux
- **連結**：[arXiv:2612.04702](https://arxiv.org/abs/2612.04702)
- **來源**：`arxiv_cs.RO`
- **技術突破與啟發**：
  該論文提出了一種模組化架構，僅透過單一立體影像對與文字提示，便能在約 6 分鐘內自主學習抓取先前未見過的新穎物體。系統完美結合了多模態基礎模型與品質多樣性演算法（Quality-Diversity Algorithms）：利用 SAM 3 進行目標物體分割、SAM 3D 進行網格重建、SAM-6D 進行姿態估計，並引入 QD-Grasp 2 進行抓取生成。此研究展示了基礎模型在零樣本（Zero-shot）具身抓取中的強大感知與動態適應潛力，對未來減少機械手臂訓練資料集依賴、實現即插即用（Plug-and-play）的操作能力提供了重要啟發。

## Highly Relevant
### EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments
- **作者**：Chengyang Li, Bai Xu, Chi Su, Anqi Li, Haowen Sun
- **連結**：[arXiv:2612.04362](https://arxiv.org/abs/2612.04362)
- **來源**：`huggingface`, `arxiv_cs.RO`
- **摘要證據**：推出了涵蓋 143 種本體、1,000 項任務的大規模基準測試，專注於開放世界的具身任務與實際部署時的干擾適應。

### QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains
- **作者**：Quancheng Qian, Peng Zhai, Zonghao Zhang, Long Yang, Yujie Xiong
- **連結**：[arXiv:2612.04860](https://arxiv.org/abs/2612.04860)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：針對小型四足機械手臂在複雜地形上的全身控制，解決了移動穩定性與操作靈活性之間的固有權衡。

### EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying
- **作者**：Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu
- **連結**：[arXiv:2612.04361](https://arxiv.org/abs/2612.04361)
- **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`, `arxiv_cs.LG`
- **摘要證據**：提出層次化框架，利用車載光達、本體感覺與機器間通訊，實現雙人形機器人以共享物體為中心的協同搬運。

### BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments
- **作者**：Vignesh Rajagopal, Rohan Chandra
- **連結**：[arXiv:2612.03153](https://arxiv.org/abs/2612.03153)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：不需重新訓練或微調控制器，即可使非均質機器人在非結構化環境中學習並執行蹲伏、爬行等全新行為模式。

### Complete3D: Unified 3D Scene Reconstruction and Completion
- **作者**：Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg
- **連結**：[arXiv:2612.03578](https://arxiv.org/abs/2612.03578)
- **來源**：`arxiv_cs.RO`, `arxiv_cs.CV`
- **摘要證據**：提出統一框架，結合空間對齊的多模態證據，從捕獲或影像預測的點雲中進行 3D 場景重建與填補，解決遮擋問題。

### Beyond Hitting: Learning Diverse Humanoid Badminton Skills with Targeted Return Control
- **作者**：Chenhao Liu, Ningyuan Tian, Leyun Jiang, Kairan Yao, Jincheng Fu
- **連結**：[arXiv:2612.03794](https://arxiv.org/abs/2612.03794)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：利用對抗性動作先驗指導人形機器人執行羽球擊球，實現多樣化揮拍技巧選擇與目標回擊控制。

### MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation
- **作者**：Xiwen Chen, Zelin Li, Zhiruo Zhou, Yinghao Wang, Xiaojun Zhu
- **連結**：[arXiv:2612.03290](https://arxiv.org/abs/2612.03290)
- **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_keyword`
- **摘要證據**：在凍結的具身視覺語言模型與共享多本體策略之間建立公制狀態介面，透過輕量級讀取頭估計物理單位的物體與末端執行器位置。

### EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents
- **作者**：Zhifeng Gu, Ying Chen, Zhe Hu, Rui Jiang, Zhengjie Zhang
- **連結**：[arXiv:2612.03276](https://arxiv.org/abs/2612.03276)
- **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_cs.CV`, `arxiv_cs.LG`
- **摘要證據**：提出組合經驗圖（Compositional Experience Graph），利用執行回饋驅動具身代理進行持續經驗演化。

### UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains
- **作者**：Jimin Song, Yongsik Jin, Sang Jun Lee
- **連結**：[arXiv:2612.04822](https://arxiv.org/abs/2612.04822)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：引入具備不確定性感知能力的世界模型，在模糊或暫時不一致的深度觀測下提升有感知能力的四足機器人行走魯棒性。

### EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands
- **作者**：Zuxing Lu, Jinyi Sun, Han Zhou, Changyin Sun, Xingxing Zuo
- **連結**：[arXiv:2612.03948](https://arxiv.org/abs/2612.03948)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：實現兼具高效與高物理保真度的運動重定向，解決人形機器人與靈巧手在接觸和碰撞幾何上的延遲與失真問題。

### ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems
- **作者**：Jan Stiefel, Arthur Alleaume, Jonathan Allen, Qi Wu, Brendan Tidd
- **連結**：[arXiv:2612.02952](https://arxiv.org/abs/2612.02952)
- **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`
- **摘要證據**：透過工具介面讓多模態大型語言模型代理與機器人互動，改善運算延遲並提升開放式任務的反應速度。

### PingParty: Real-Time Coordination of Embodied Agent Teams
- **作者**：Yunwei Jiang, Fanrui Zhang, Kang He, Zizhen Li, Jianwen Sun
- **連結**：[arXiv:2612.04935](https://arxiv.org/abs/2612.04935)
- **來源**：`arxiv_cs.AI`
- **摘要證據**：推出基準測試以評估具身基礎模型團隊在世界持續運轉、時間緊迫情況下的即時協同與私有觀測共享能力。

### Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair
- **作者**：Mukesh Mani Tripathi, Huang Xin, Qingqing Li
- **連結**：[arXiv:2612.04796](https://arxiv.org/abs/2612.04796)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：針對機器人家具修理任務，結合故障定位、反向依賴推理與模擬執行的視覺-語言-行動框架。

### InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning
- **作者**：Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li
- **連結**：[arXiv:2612.04415](https://arxiv.org/abs/2612.04415)
- **來源**：`arxiv_cs.RO`, `arxiv_cs.LG`
- **摘要證據**：利用強化學習與世界狀態驗證器，解決 System 2 VLM 規劃器無法追蹤 System 1 執行結果而導致指令衝突的問題。

### SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain
- **作者**：Aneesh Chavan, Claudia Castagna, Rohan Chandra
- **連結**：[arXiv:2612.03074](https://arxiv.org/abs/2612.03074)
- **來源**：`arxiv_cs.RO`, `arxiv_keyword`
- **摘要證據**：提出基於真實到模擬再到真實（Real2Sim2Real）的 RGB-D 測試時訓練框架，克服人形機器人跨地形的領域偏移。

### SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation
- **作者**：Yangkun Zhu, Yifan Zhu, Chengyu Lin, Jiaqi Quan, Zilong Xie
- **連結**：[arXiv:2612.02556](https://arxiv.org/abs/2612.02556)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：非同步雙系統框架，將通用的 VLM 任務規劃器與預訓練的高頻互動專家相結合，適應靈巧操作中的接觸條件變化。

### Aligning Arm-Guided Prosthetic Hands with Latent Human Intent through Uncertainty-Aware Semantic Reasoning
- **作者**：Zhaoda Du, Michael Bowman, Xiaoli Zhang
- **連結**：[arXiv:2612.02685](https://arxiv.org/abs/2612.02685)
- **來源**：`arxiv_cs.RO`
- **摘要證據**：利用視覺語言模型進行不確定性感知語義推理，將手臂引導式義肢的抓取與釋放動作與使用者的潛在意圖對齊。

## Interesting
- 資料未提供

## Idea Sparks
- **跨論文趨勢一：System 1（高頻低階控制）與 System 2（低頻高階推理）的架構融合與對齊**
  - 多篇近期研究（如 `SageVLA-D0`、`InSync`）皆強調結合 VLM 推理與高頻執行策略的重要性。傳統 VLM 決策速度慢，容易導致機器人在動態實體環境中發生指令落差。
  - **後續問題**：如何設計更低延遲的轉爐式回饋機制，使 System 2 能在不中斷低階控制器（System 1）穩定性的前提下，即時修正因物理接觸改變而產生的決策偏差？
- **跨論文趨勢二：從單一機器人到開放世界多本體協同（Multi-Embodiment Collaboration）**
  - 如 `EmbodiVerse`、`EgoCo` 與 `PingParty` 等研究指出，當前的具身智能正在從標準化實驗室走向開放世界，並考驗多個異質機器人在物理時間持續流逝下的動態協調能力。
  - **後續問題**：當多個具身代理透過通訊共享私有觀測時，如何在去中心化架構下有效抑制通訊延遲對即時協同控制（如協同搬運）所造成的動態不穩定性？
