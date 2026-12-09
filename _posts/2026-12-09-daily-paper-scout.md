---
layout: post
title: "每日論文雷達｜2026-12-09"
date: 2026-12-09 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-09
- **主題**：具身智能（Embodied Intelligence）
- **收錄數量**：本次爬取總計 1,507 篇論文，經去重與候選篩選後，涵蓋 60 篇精選論文，並經決策模組深入評估收錄 117 篇合格結果。本篇報告精選出最具突破性與高相關性的研究進行深度解析。

## Must-Read

### Kinex: One Self-Improving Agent for Every Robot
- **作者**：Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, Huijie Tang
- **連結**：[arXiv:2612.12448](https://arxiv.org/abs/2612.12448)
- **來源**：arxiv_cs.RO, arxiv_cs.AI, arxiv_cs.LG
- **技術突破與啟發**：
  現有的機器人基礎模型（Robotics Harness）往往過度依賴針對特定任務的剛性封裝，容易面臨模擬與真實硬體（Sim-to-Real）的時間差問題，且缺乏跨任務持續累積經驗的能力。該研究提出 **Kinex** 代理，將機器人控制結構化為三個層級（包含 Device 層等），賦予任何基礎模型通用且自我進化的機械人控制能力，使其能在真實世界與模擬環境中跨多種機器人形態順暢操作。這為具身智能中「通用代理人與具體硬體解耦、並透過自我優化累積實戰經驗」提供了極具參考價值的架構解方。

### AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing
- **作者**：Jason Chen, Toan Nguyen, Yue Wang, Daniel Seita
- **連結**：[arXiv:2612.12289](https://arxiv.org/abs/2612.12289)
- **來源**：arxiv_cs.RO, arxiv_cs.CV, arxiv_cs.LG
- **技術突破與啟發**：
  人形機器人在全身動作追蹤（Whole-body motion tracking）中，若要將已訓練策略轉移到全新的本體形態（Cross-Embodiment），通常需要龐大的計算資源與大規模資料進行重新訓練。**AgentMimic** 突破性地提出透過「智慧代理權重編輯（Agentic Weight Editing）」直接修改網路權重，免去基於梯度的訓練、原始訓練資料或複雜訓練管線。這種透過推理網絡如何控制機器人來直接導出權重編輯的思路，大幅降低了跨形態遷移的門檻，對具身智能的快速部署是一大亮點。

### Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation
- **作者**：Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang, Qingda Hu
- **連結**：[arXiv:2612.13532](https://arxiv.org/abs/2612.13532)
- **來源**：arxiv_cs.RO, arxiv_cs.CV
- **技術突破與啟發**：
  針對接觸密集型操作（Contact-rich manipulation），現有視覺模型常忽略觸覺回饋的關鍵角色。本研究推出了大規模視觸覺語言動作資料集 **TouchAtlas**（包含 32,081 筆多模態軌跡），並提出 **TouchCompass**——一個分層視觸覺世界動作建模範式。該模型在執行與預測兩個層面上閉合了觸覺回饋迴圈，並將觸覺整合至三個不同時間尺度（包含慢速視觸覺世界動作模式）。這對未來需要精細觸覺感知的具體操作任務具有極高的啟發意義。

### GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling
- **作者**：Xin Long, Yue Cao, Ziyue Zhang, Guanqiu Guo, Chuan Yan
- **連結**：[arXiv:2612.13192](https://arxiv.org/abs/2612.13192)
- **來源**：arxiv_cs.RO, arxiv_cs.AI
- **技術突破與啟發**：
  許多長序列機器人操作任務取決於「目前視覺看不見」的狀態（例如不透明容器內的方塊數，或是物體是否被其他人移動過）。現有的 VLA 政策受限於即時視野，且過去以文字或關鍵幀形式保留的記憶往往難以驗證下一步是否確實完成。**GraphGit** 提出將場景記憶維護為「版本化場景圖（Versioned Scene Graph）」，讓每個世界狀態變更皆可追溯、可檢查。這為具身代理處理長期依賴、部分可觀測環境（POMDP）提供了極佳的記憶與驗證架構。

## Highly Relevant

- **HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks**
  - 作者：Erxin Guo, Jiaxu Kang, Yucheng Huang, Jiangbo Pei, Feifan Wen
  - 連結：[arXiv:2612.11989](https://arxiv.org/abs/2612.11989)
  - 摘要：提出涵蓋靈巧手與觸覺感知的人形機器人全身協調與長序列動作基準（HumanoidDojo），填補了現有基準缺乏實務工作依賴與物理約束的空白。

- **Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search**
  - 作者：Gao Zhu, Weyl Lu, Weijie Lai, Yubei Chen
  - 連結：[arXiv:2612.12968](https://arxiv.org/abs/2612.12968)
  - 摘要：結合可提示控制器與執行感知圖搜尋（Execution-aware graph search），達成無需蒸餾的零樣本人形機器人控制。

- **Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots**
  - 作者：Shichao Zhou, Yulin Wang
  - 連結：[arXiv:2612.11864](https://arxiv.org/abs/2612.11864)
  - 摘要：連結 SE(3) 全身軌跡最佳化與線上可微分世界模型模仿學習，解決輪式四足機器人的靈敏運動控制問題。

- **Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids**
  - 作者：David D. Yuan, Juze Zhang, Heng Yu, Ali Sartaz Khan, Nihar Mudigonda
  - 連結：[arXiv:2612.12202](https://arxiv.org/abs/2612.12202)
  - 摘要：提出 **LISMO** 框架，透過語音角色路由與四個動作專家模型，讓語音語言模型同時驅動虛擬化身與人形機器人的全身對話互動。

- **Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction**
  - 作者：Yifei Yang, Yueyue Hou, Cheng Xu, Zhexin Zhang, Zhixin Wu
  - 連結：[arXiv:2612.12429](https://arxiv.org/abs/2612.12429)
  - 摘要：提出 **ContactWM**，利用成對接觸標記（Pairwise contact tokens）作為統一的世界模型介面，以捕捉人形機器人與環境或可移動物體的物理互動。

- **MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model**
  - 作者：Zejian Kang, Mingyu Ma, Zekai Chen, Boyang Shen, Jianjie Zhang
  - 連結：[arXiv:2612.12622](https://arxiv.org/abs/2612.12622)
  - 摘要：利用可微分世界模型預測控制器產生的運動，修正單眼影片動作捕捉在人形機器人模仿時因累積誤差導致跌倒的問題。

- **Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning**
  - 作者：Nico Bohlinger, Jan Peters, Carmelo Sferrazza
  - 連結：[arXiv:2612.12774](https://arxiv.org/abs/2612.12774)
  - 摘要：針對人形機器人強化的視覺長期記憶架構，改進 Transformer-XL 記憶體管理以應對部分可觀測的真實環境。

- **HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning**
  - 作者：Wei Zhu, Zhongkai Gu, Irfan Tito Kurniawan, Mitsuhiro Hayashibe
  - 連結：[arXiv:2612.12609](https://arxiv.org/abs/2612.12609)
  - 摘要：提出分層深度強化學習（H-DRL）框架，實現兼顧人類行為感知與不平坦地形適應的人形機器人導航。

- **RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real**
  - 作者：Zengxiang Huang, Zhexiong Wang, Zhengyi Fang, Yuchen Bian, Hanbing Zhang
  - 連結：[arXiv:2612.12589](https://arxiv.org/abs/2612.12589)
  - 摘要：提出跨本體的 Real-to-Sim-to-Real 統一校準與後驗領域隨機化系統（RoboRAS），以提升零樣本模擬到真實世界的轉移成功率。

## Interesting

- **ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map**
  - 作者：Takumi Nakao, Kenji Koide, Mizuho Aoki, Aoki Takanose, Shuji Oishi
  - 連結：[arXiv:2612.12269](https://arxiv.org/abs/2612.12269)
  - 摘要：將主動推論（Active inference）與大規模基於採樣的機率推論相結合，直接在粒子表示的多模態位姿分佈上進行移動機器人導航規劃。

- **EnRoute3D: Active 3D Exploration in Occluded Spaces with Mobile Manipulators**
  - 作者：Jiamei Ren, Zihao Mao, Peng Qiu, Chao Wang, Wenjie Song
  - 連結：[arXiv:2612.13083](https://arxiv.org/abs/2612.13083)
  - 摘要：設計結合能見度與幾何可達性約束的路線導引框架，協調移動機械臂對狹窄凹槽與盲點進行主動 3D 探索。

- **ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies**
  - 作者：Chence Yang, Yuhao Lei, Xiaomeng Yang, Jingwu Luo, Yi Gao
  - 連結：[arXiv:2612.12375](https://arxiv.org/abs/2612.12375)
  - 摘要：探討針對視覺語言動作模型（VLA）與世界動作模型的渲染感知實體對抗性貼片（Adversarial patches），對提升具身安全防護具參考價值。

- **Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning**
  - 作者：Bastien Dussard, Guillaume Sarthou
  - 連結：[arXiv:2612.13060](https://arxiv.org/abs/2612.13060)
  - 摘要：結合本體論與神經符號學架構，提供一種具備可解釋性的機器人可用性（Affordance）推理方法。

## Idea Sparks

1. **從「權重直接編輯」走向「動態外掛適應」**
   - **觀察**：本期論文如 *AgentMimic* 展示了透過智慧編輯網路權重來達成跨人形形態的零樣本轉移，跳過了耗時的梯度訓練；同時 *Kinex* 則透過結構化層級讓基礎模型適應多種機器人。這顯示出具身智能正在擺脫對「全量重新訓練」的依賴。
   - **具體後續問題**：當我們直接對基礎策略模型進行權重編輯（Weight Editing）以適應新形態機器人時，如何確保模型在原有任務上的能力不會發生災難性遺忘（Catastrophic Forgetting）？

2. **世界模型中的記憶結構：從版本化場景圖到視觸覺連續閉環**
   - **觀察**：*GraphGit* 引入了版本化場景圖來處理長期記憶與狀態驗證，而 *TouchCompass* 則透過分層視觸覺模型在多個時間尺度上閉合觸覺回饋。這兩者分別從「符號/邏輯記憶」與「高頻物理感測記憶」切入，解決傳統 VLA 僅看當前畫面的盲點。
   - **具體後續問題**：是否能將版本化場景圖（Scene Graph Memory）與視觸覺世界動作模型（Visuo-Tactile WAM）進行融合，讓具身代理在面對動態環境時同時具備語義級的長期追蹤與接觸級的即時反應能力？
