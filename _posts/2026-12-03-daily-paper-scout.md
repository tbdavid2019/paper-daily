---
layout: post
title: "每日論文雷達｜2026-12-03"
date: 2026-12-03 00:00:00 +0000
topic: "embodied_ai"
---
## 今日概況

- **日期**：2026-12-03
- **主題**：具身智能（Embodied Intelligence）
- **收錄數量**：本次爬取總數 1,521 篇，經去重與候選篩選後，涵蓋 60 篇選定論文，並評估了 250 篇核心決策模型判定。
- **資料統計**：涵蓋 Hugging Face、arXiv (`cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`) 等主要來源，聚焦於視覺-語言-動作模型（VLA）、機器人基礎模型、世界模型與空間智能、靈巧與移動操作，以及 Sim-to-Real 轉移等前沿議題。

---

## Must-Read

1. **Perceptive whole-body loco-manipulation in the wild**
   - **作者**：Aravind Elanjimattathil Vijayan, Emilio Palma, Andrei Cramariuc, Christian Gehring, Marco Hutter
   - **連結**：[arXiv:2612.00607](https://arxiv.org/abs/2612.00607)
   - **來源**：`arxiv_cs.RO`
   - **技術突破與啟發**：此篇論文針對野外環境中的四足機器人全身操作（loco-manipulation）提出突破性感知策略。透過將操作參考訊號表達在地形自適應控制框架中、結合 screw linear interpolation 的恆定 twist 軌跡訓練，以及補償基底干擾，實現了高精度的末端執行器 twist 追蹤。對研究者的啟發在於，結合地形適應性控制坐標系能大幅突破過往四足機器人受限於平地或低精度的瓶頸。

2. **LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation**
   - **作者**：Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu
   - **連結**：[arXiv:2612.01678](https://arxiv.org/abs/2612.01678)
   - **來源**：`arxiv_cs.RO`
   - **技術突破與啟發**：提出了大規模人形機器人全身全身協同操作（loco-manipulation）資料集與基準測試 LocoMan，包含 6 大類別共 121 項任務，特別強調下肢主動參與、協同操作與長序列（long-horizon）執行。這為具身智能社群提供了一個系統性評估人形機器人動態平衡與精細操作整合能力的標準化基石。

3. **Contact-WAM: Unifying Geometry and Touch in World Action Models**
   - **作者**：Arman Akbari, Fan Zhang, Christopher Hazard, Haoming Li, Mahimana Bhatt
   - **連結**：[arXiv:2612.01086](https://arxiv.org/abs/2612.01086)
   - **來源**：`huggingface`, `arxiv_cs.RO`, `arxiv_cs.CV`
   - **技術突破與啟發**：提出 10.5B 參數的統一世界動作模型（World Action Model），首度將未來視覺外觀、3D 幾何、語義特徵與「觸覺」和動作進行聯合預測。利用 Mixture-of-Experts 架構將觸覺專家模組與共享 Transformer 結合，解決了過往世界模型僅預測 2D 影像而忽略接觸物理與 3D 對齊的缺憾，對多模態具身智能模型具高度啟發性。

4. **GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation**
   - **作者**：Chengzhi Zhao, Hongbo Duan, Yueyang Weng, Xiaopeng Zhang, Yongjin Mu
   - **連結**：[arXiv:2612.01342](https://arxiv.org/abs/2612.01342)
   - **來源**：`arxiv_cs.RO`, `arxiv_cs.AI`, `arxiv_cs.CV`
   - **技術突破與啟發**：利用 3D Gaussian Splatting (3DGS) 建立 3D 空間中的統一世界動作模型（GSWAM），解決了 2D 影像世界模型無法妥善捕捉跨視角幾何一致性與三維場景動態的問題，有效提升機器人操作中視覺觀測與動作的空間對齊精確度。

---

## Highly Relevant

1. **PoolBot: A Humanoid Robot for Playing Complete Racks of Pool**
   - **作者**：Haotian Meng, Ting Huang, Mingju Gao, Hao Tang
   - **連結**：[arXiv:2612.01696](https://arxiv.org/abs/2612.01696)
   - **說明**：結合執行感知擊球規劃器與強化學習行走/擊球策略的分層框架，展示人形機器人在撞球桌場景下的全身精準工具操作。

2. **UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing**
   - **作者**：Haohua Que, Yishan Wang, Haojia Gao, Mingkai Liu, Qian Zhang
   - **連結**：[arXiv:2612.02100](https://arxiv.org/abs/2612.02100)
   - **說明**：推出首個無地面實況（ground-truth-free）、閉迴路的機器人卡車卸貨與拆棧基準測試，透過模擬器驗證實際執行結果與計分帳本。

3. **DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models**
   - **作者**：Dongting Li, Shilong Tao, Tianyi Zhang, Jie Hu, Zipeng Ye
   - **連結**：[arXiv:2612.01123](https://arxiv.org/abs/2612.01123)
   - **說明**：結合可微分機器人-手指-物件世界模型控制與 LLM 編寫的靜態檢查技能組合，實現人形機器人重置免費（reset-free）的長序列靈巧物件互動。

4. **GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots**
   - **作者**：Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov, Aleksei Staroverov, Anatoly Onishchenko
   - **連結**：[arXiv:2612.02290](https://arxiv.org/abs/2612.02290)
   - **說明**：提出代理式演化框架（agentic evolutionary framework），結合編碼代理與品質多樣性搜尋，將失敗的 rollout 轉化為可重複使用的閉迴路控制器技能。

5. **DiffSAM: Differentiable Simulation with Slack-Enabled Artificial Muscles for Co-Designing Musculoskeletal Robots**
   - **作者**：Hiroaki Tanaka, Tomohiko Jimbo, Yoshihiro Mizuno
   - **連結**：[arXiv:2612.00988](https://arxiv.org/abs/2612.00988)
   - **說明**：透過將肌肉鬆弛（muscle slack）視為設計自由度而非避開的條件，開發可微分肌肉骨骼機器人協同設計方法。

6. **PersonaRobotBench: A Benchmark for User-Preference Inference and Personalized Robot Execution**
   - **作者**：Haodi Hu, Haichao Zhang, Cong Wang, Zongtan Li, Qisen Cheng
   - **連結**：[arXiv:2612.01475](https://arxiv.org/abs/2612.01475)
   - **說明**：引入針對個人化機器人執行的基準測試，在 Isaac Sim 中配對多維度的使用者背景與習慣屬性，評估客製化身體行為。

7. **Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence**
   - **作者**：Xinghang Li, Jiahang Cao, Jun Guo, Jingen Qu, Jiaxi Song
   - **連結**：[arXiv:2612.01730](https://arxiv.org/abs/2612.01730)
   - **說明**：34B 參數的自迴歸模型，支援多視角影像的形狀保持轉移、替換、增減與空間移動，專為具身智能資料擴增與視覺控制設計。

8. **DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation**
   - **作者**：Xinyi Liao, Yibo Wang, Hongyi Chen, Kairan Yao, Jincheng Fu
   - **連結**：[arXiv:2612.01427](https://arxiv.org/abs/2612.01427)
   - **說明**：結合混合全身執行介面與深度監督視覺馬達策略（DQ-Flow），以解決人形全身協同操作中的視角與構型變換難題。

---

## Interesting

1. **Physical Coding for Brownfield Laboratory Automation with Multi-Modal Agentic Mobile AI Robot**
   - **作者**：Sung Yong Park, Minyu Huang, Atharva Naik, Hayoun Lee
   - **連結**：[arXiv:2612.00384](https://arxiv.org/abs/2612.00384)
   - **說明**：提出「物理編碼（physical coding）」三層架構（執行、戰術、認知），將現有實驗室中為人類設計的傳統設備與實體視為控制信號，不需全面更換硬體即可實現 Brownfield 實驗室自動化。

2. **AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation**
   - **作者**：Pingchuan Ma, Yifan Li, Zhi Tu, Mayank Darbari, Zhen Tan
   - **連結**：[arXiv:2612.00517](https://arxiv.org/abs/2612.00517)
   - **說明**：針對肌肉骨骼人形機器人高維度且過度約束（underdetermined）的控制問題，提出混合物理-神經伴隨矩陣（physics-neural adjoints）以提升動作模仿的泛化能力。

3. **TeamField: Reinforcement Learning for Humanoid Teams with Cooperative Motion Fields**
   - **作者**：Jinwoo Jang, Jaewon Lee, Mangyu Kong, Minsu Jeon, HyungGi Jo
   - **連結**：[arXiv:2612.01924](https://arxiv.org/abs/2612.01924)
   - **說明**：利用強化學習與協同運動場（cooperative motion fields）將多個具身人形機器人與物件塑模為單一剛體，解決人形機器人團隊在挑戰性環境中的群體合作問題。

---

## Idea Sparks

1. **多模態世界動作模型中的觸覺與 3D 幾何融合**：
   近期如 *Contact-WAM* 與 *GSWAM* 等研究顯示，世界動作模型（WAM）正從單純的 2D 影像預測，快速演進至包含 3D 幾何重建與觸覺回饋的 3D/多模態空間。這代表未來具身智能不只要「看見」世界，更要能預測接觸力學與空間動態。
   - **具體後續問題**：當模型同時預測 3D Gaussian Splatting 幾何與高頻觸覺信號時，計算延遲與即時控制頻率之間的權衡（Trade-off）該如何透過輕量化架構或混合專家模型（MoE）來解決？

2. **大型基準測試（Benchmarks）對具身策略泛化性的推動**：
   從 *LocoMan* 到 *UnloadBench* 與 *PersonaRobotBench*，近期大量湧現針對全身操作、卡車卸貨與個人化偏好的精細化 Benchmark。這反映出學界正試圖擺脫傳統單一任務成功率的限制，轉向評估長時間序列與動態適應能力。
   - **具體後續問題**：這些高度客製化的基準測試（如 PersonaRobotBench 的多維習慣屬性），能否反向指導基底模型（Foundation Models）在零樣本（Zero-shot）情境下對未知使用者的適應機制？
