# AI4EDA · LLM→SVA / LLM4CHIP 论文地图

> 用途：跟踪公众号「麒芯」类每日 arXiv 线索，以及 AI+EDA 里 **LLM 生成 SystemVerilog Assertions（SVA）** 主线。 滤镜（与 arXiv:2607.07444 一致）：**能生成 ≠ 能签核** 建档：2026-07-10 · 可随 arXiv 更新追加

---

## 0. 阅读滤镜（每篇只问四件事）

1. **意图源**：Spec 还是 RTL？（RTL 易把 bug 固化进 property）
    
2. **信号映射**：是否强制合法 RTL 信号名？
    
3. **闭环**：是否有 FPV / 仿真 log 回流修正？
    
4. **质量**：是否查 vacuity、冗余/强弱断言、functional coverage（非仅条数）？
    

---

## 1. 主线入口（综述 / 总纲）

|角色|标题|链接|一句话|
|---|---|---|---|
|挑战综述（公众号常用入口）|LLM Assisted Verification Assertion Generation: Challenges and Future Directions|[https://arxiv.org/abs/2607.07444](https://arxiv.org/abs/2607.07444)|五关：规格结构化、信号映射、FPV 闭环、vacuity、断言集收敛|
|验证全景 survey|LLM-Assisted Circuit Verification: A Comprehensive Survey|ASP-DAC 2026 相关（检索同名）|assertion / testbench / debug / 协作框架|
|LLM4EDA 总纲|LLM4EDA: Emerging Progress in Large Language Models for Electronic Design Automation|[https://arxiv.org/abs/2401.12224](https://arxiv.org/abs/2401.12224)|助手 / HDL / 脚本 / 代码分析分类|
|维护清单|Awesome-LLM4EDA|[https://github.com/Thinklab-SJTU/Awesome-LLM4EDA](https://github.com/Thinklab-SJTU/Awesome-LLM4EDA)|持续更新链接池|
|AI4EDA 维护清单|Awesome AI4EDA|[https://github.com/Thinklab-SJTU/awesome-ai4eda](https://github.com/Thinklab-SJTU/awesome-ai4eda)|更广 AI for EDA|
|NSF 路线图|Report for NSF Workshop on AI for Electronic Design…|[https://arxiv.org/abs/2601.14541](https://arxiv.org/abs/2601.14541)|含 AI for test & verification 方向|

**核心判断（2607.07444）：** SVA 应从 **design specification** 生成；RTL 可参与 signal mapping、refinement、FPV，**不应**作为 intended behavior 主来源。

---

## 2. SVA / ABV 生成谱系

### 2.1 早期 / 奠基（2023–2024）

|论文|arXiv|方法特征|滤镜备注|
|---|---|---|---|
|From RTL to SVA / Using LLMs to Facilitate Formal Verification of RTL|[https://arxiv.org/abs/2309.09437](https://arxiv.org/abs/2309.09437)|RTL→SVA、形式验证辅助|反面教材：意图若绑 RTL，易学坏实现|
|NL2SVA 线（NL→SVA, circuit-aware）|DAV 2023 等|人机协作 NL→SVA|早期生产力叙事|
|LLM-assisted Generation of Hardware Assertions|2023 安全向系列|安全 property|安全子线|
|**ChIRAAG**|[https://arxiv.org/abs/2402.00093](https://arxiv.org/abs/2402.00093)|Spec→JSON→SVA；仿真反馈|仿真闭环早期范式|
|**LAAG-RV**|[https://arxiv.org/abs/2409.15281](https://arxiv.org/abs/2409.15281)|NL spec→SVA；仿真精炼|与 ChIRAAG 同代|

### 2.2 规格驱动 · 结构化 SOTA（文章重点三家）

|论文|arXiv / 代码|规格表示|闭环|评测注意|
|---|---|---|---|---|
|**AssertLLM**|[https://arxiv.org/abs/2411.14436](https://arxiv.org/abs/2411.14436)|Signal-wise 结构化 + multi-LLM / RAG|多为 one-shot + FPV 评测|条数多 ≠ coverage 高|
|**SANGAM**|[https://arxiv.org/abs/2506.13983](https://arxiv.org/abs/2506.13983)|多模态 + signal-wise；**MCTS/MCTSr**|Jasper 语法/日志进环|proven 多；可能 timeout；vacuity|
|**AssertionForge**|[https://arxiv.org/abs/2503.19174](https://arxiv.org/abs/2503.19174) · [https://github.com/NVlabs/AssertionForge](https://github.com/NVlabs/AssertionForge)|**Knowledge Graph**（spec±RTL）|结构化检索/合成|FC 可更高；同样 vacuity 风险|

### 2.3 2025–2026 延伸（日更选题候选）

|论文|arXiv|看点|
|---|---|---|
|**STELLAR**|[https://arxiv.org/abs/2601.19903](https://arxiv.org/abs/2601.19903)|结构相似度引导检索+生成；工业 FV|
|ProofLoop 线|[https://arxiv.org/abs/2604.23100](https://arxiv.org/abs/2604.23100)|LLM + Jasper 推理环；agent 调工具|
|**SpecAlign**|[https://arxiv.org/abs/2605.25181](https://arxiv.org/abs/2605.25181)|Spec–RTL–SVA 语义对齐|
|**HierSVA**|[https://arxiv.org/abs/2606.13706](https://arxiv.org/abs/2606.13706)|层次化：管线 + 数据集 + benchmark|
|**AssertGen**|[https://arxiv.org/abs/2509.23674](https://arxiv.org/abs/2509.23674)|LLM-aided assertion 增强|
|**QiMeng-CodeV-SVA**|[https://arxiv.org/abs/2603.14239](https://arxiv.org/abs/2603.14239)|专用 LLM 训练做 SVA|
|LASSO|MLCAD 2025（会议，见 survey 引用）|安全 property + coverage 反馈|
|FVEval / AssertionBench 等|评测向（检索同名）|质量基准，非生成器本身|

---

## 3. 更大地图：AI4EDA / LLM4CHIP

LLM4EDA  
├── ① Assertion / ABV / FPV     ← 本文主线  
├── ② Testbench / Stimulus  
├── ③ RTL / NL2RTL  
├── ④ Debug / Bug localization  
├── ⑤ EDA scripts / Tool agents  
├── ⑥ Physical / Signoff / Analog  
└── ⑦ Agentic multi-agent SoC flow

其它可挂节点（非 SVA 主线，供横向扩展）：

- NL2GDS 等端到端开源流：[https://arxiv.org/abs/2603.05489](https://arxiv.org/abs/2603.05489)
    
- RTL education / prompt coding：[https://arxiv.org/abs/2601.13815](https://arxiv.org/abs/2601.13815)
    
- Agents for Chip Design Automation workshop：[https://ai4eda-workshop.github.io/2026/](https://ai4eda-workshop.github.io/2026/)
    

---

## 4. 推荐阅读顺序（公众号同款）

1. [2607.07444](https://arxiv.org/abs/2607.07444) — 立框架
    
2. [2606.13706](https://arxiv.org/abs/2606.13706) HierSVA — 数据与基准
    
3. [2605.25181](https://arxiv.org/abs/2605.25181) SpecAlign — 对齐
    
4. [2604.23100](https://arxiv.org/abs/2604.23100) ProofLoop 线 — 工具闭环
    
5. [2601.19903](https://arxiv.org/abs/2601.19903) STELLAR — 结构引导
    
6. [2506.13983](https://arxiv.org/abs/2506.13983) SANGAM — MCTS 精炼
    
7. [2503.19174](https://arxiv.org/abs/2503.19174) AssertionForge — KG
    
8. [2411.14436](https://arxiv.org/abs/2411.14436) AssertLLM — multi-LLM 文档生成
    
9. [2409.15281](https://arxiv.org/abs/2409.15281) LAAG-RV · [2402.00093](https://arxiv.org/abs/2402.00093) ChIRAAG — 仿真反馈早期
    
10. [2309.09437](https://arxiv.org/abs/2309.09437) — RTL→SVA（意图源反例）
    

---

## 5. arXiv 日更检索

高级检索示例：

all:(SystemVerilog assertion OR SVA) AND (LLM OR "large language")

all:(assertion generation) AND (RTL OR verification) AND (LLM)

ti:"assertion" AND abs:LLM AND cat:cs.AR

分类建议：`cs.AR` · `cs.LG` · `cs.SE` · 偶发 `cs.ET`

API / RSS 思路：

http://export.arxiv.org/api/query?search_query=all:LLM+assertion+SystemVerilog&sortBy=submittedDate&sortOrder=descending

---

## 6. 与 R2「配置即代码 / 模块化 VIP」的挂接（可选叙事）

|LLM-SVA 结论|R2 / 模块化验证对照|
|---|---|
|生成 ≠ 签核|配置即代码：声明要被框架校验，不是吐一次性源码|
|Spec 结构化|IP-XACT / 元数据 SSOT|
|信号映射硬门槛|宏连接四角色 + 合法端口表|
|FPV/仿真闭环|Harness × Oracle；日志回流|
|Vacuity / 冗余治理|资产要可 review、可收敛，不是堆条数|
|工程师签核|人机决策点；AI 产候选，流程收结果|

可写的一句钉： **LLM 产 SVA 候选；结构化 Spec + 工具闭环 + 质量门（vacuity/冗余）才谈签核资产。**

---

## 7. 更新日志

|日期|变更|
|---|---|
|2026-07-10|初建：主线 + 三家 SOTA + 2026 延伸 + 检索式|

好的，我帮你系统地搜了一圈 arXiv 上 AI4EDA / LLM4CHIP 主题的论文。下面按方向整理，覆盖了那篇公众号文章里提到的论文以及更多相关的最新工作。

---

## 一、综述类（Survey）

| arXiv ID | 标题 | 日期 |
|---|---|---|
| [2512.23189](https://arxiv.org/abs/2512.23189) | **The Dawn of Agentic EDA: A Survey of Autonomous Digital Chip Design** | 2025.12 |
| [2501.09655](https://arxiv.org/abs/2501.09655) | **A Survey of Research in LLMs for Electronic Design Automation** | 2025.01 |
| [2401.12224](https://arxiv.org/abs/2401.12224) | **LLM4EDA: Emerging Progress in Large Language Models for Electronic Design Automation** | 2023.12 |
| ASPDAC 2026 | **LLM-Assisted Circuit Verification: A Comprehensive Survey** (CUHK) | 2026.01 |

---

## 二、Assertion 生成 & 形式验证（文章核心主题）

这是那篇公众号文章聚焦的方向，论文密度最高。

| arXiv ID | 标题 | 日期 |
|---|---|---|
| **[2607.07444](https://arxiv.org/abs/2607.07444)** | **LLM Assisted Verification Assertion Generation: Challenges and Future Directions** (Bhabesh Mali, Chandan Karfa) | **2026.07.08** |
| [2605.27472](https://arxiv.org/abs/2605.27472) | **AssertLLM2: A Comprehensive LLM Benchmark for Assertion Generation from Design Specifications** | 2026.05 |
| [2506.13983](https://arxiv.org/abs/2506.13983) | **SANGAM: SystemVerilog Assertion Generation via Monte Carlo Tree Search** | 2025.06 |
| [2503.19174](https://arxiv.org/abs/2503.19174) | **AssertionForge: Enhancing Formal Verification Assertion Generation with Structured Representation of Specs and RTL** (NVIDIA) | 2025.03 |
| [2604.23100](https://arxiv.org/abs/2604.23100) | **From Language to Logic: Bridging LLMs & Formal Representations for RTL Assertion Generation** | 2026.04 |
| [2604.11044](https://arxiv.org/abs/2604.11044) | **Automated SVA Generation with LLMs** | 2026.04 |
| [2604.02811](https://arxiv.org/abs/2604.02811) | **ChatSVA: Bridging SVA Generation for Hardware Verification via Task-Specific LLMs** | 2026.04 |
| [2604.01583](https://arxiv.org/abs/2604.01583) | **Assertain: Automated Security Assertion Generation Using LLMs** | 2026.04 |
| [2601.19903](https://arxiv.org/abs/2601.19903) | **STELLAR: Structure-guided LLM Assertion Retrieval and Generation for Formal Verification** | 2025.11 |
| [2509.23674](https://arxiv.org/abs/2509.23674) | **AssertGen: Enhancement of LLM-aided Assertion Generation through Cross-Layer Signal Bridging** | 2025.09 |
| [2504.17226](https://arxiv.org/abs/2504.17226) | **FLAG: Formal and LLM-assisted SVA Generation for On-Chip Communication Protocols** | 2025.04 |
| [2402.00386](https://arxiv.org/abs/2402.00386) | **AssertLLM: Generating and Evaluating Hardware Verification Assertions from Design Specs via Multi-LLMs** (HKUST) | 2024.02 |
| [2402.00093](https://arxiv.org/abs/2402.00093) | **ChIRAAG: ChatGPT Informed Rapid and Automated Assertion Generation** | 2024.02 |
| [2411.15442](https://arxiv.org/abs/2411.15442) | **Automatic High-quality Verilog Assertion Generation through Subtask-Focused Fine-Tuned LLMs and Iterative Prompting** | 2024.11 |
| [2506.17865](https://arxiv.org/abs/2506.17865) | **LASA: Enhancing SoC Security Verification with LLM-Aided Property Generation** | 2025.06 |
| [2606.13706](https://arxiv.org/abs/2606.13706) | **HierSVA: A Data Synthesis Pipeline, Dataset, and Benchmark for LLM-Driven Hierarchical Hardware Formal Verification** | 2026.06 |
| [2605.25181](https://arxiv.org/abs/2605.25181) | **SpecAlign: A Semantic Alignment Framework for SystemVerilog Assertion Generation** | 2026.05 |
| [2605.06434](https://arxiv.org/abs/2605.06434) | **Knowledge Graphs, the Missing Link in Agentic AI-based Formal Verification** | 2026.05 |
| [2605.00058](https://arxiv.org/abs/2605.00058) | **Autoformalizing Memory Specifications with Agents** | 2026.04 |
| [2410.23299](https://arxiv.org/abs/2410.23299) | **FVEval: Understanding Language Model Capabilities in Formal Verification of Digital Hardware** | 2024.10 |
| [2309.09437](https://arxiv.org/abs/2309.09437) | **Using LLMs to Facilitate Formal Verification of RTL** | 2023.09 |

---

## 三、RTL 代码生成

| arXiv ID | 标题 | 日期 |
|---|---|---|
| [2507.04736](https://arxiv.org/abs/2507.04736) | **ChipSeek: Optimizing Verilog Generation via EDA-Integrated Reinforcement Learning** (ACL 2026) | 2025.07 |
| [2504.15659](https://arxiv.org/abs/2504.15659) | **VeriCoder: Enhancing LLM-Based RTL Code Generation through Functional Correctness Validation** | 2025.04 |
| [2503.15112](https://arxiv.org/abs/2503.15112) | **OpenLLM-RTL: Open Dataset and Benchmark for LLM-Aided Design RTL Generation** | 2025.03 |
| [2409.11411](https://arxiv.org/abs/2409.11411) | **AIvril: AI-Driven RTL Generation with Verification In-The-Loop** | 2024.09 |
| [2312.08617](https://arxiv.org/abs/2312.08617) | **RTLCoder: Outperforming GPT-3.5 in Design RTL Generation with Open-Source Dataset** | 2023.12 |
| [2311.00176](https://arxiv.org/abs/2311.00176) | **ChipNeMo: Domain-Adapted LLMs for Chip Design** (NVIDIA) | 2023.11 |
| [2407.18271](https://arxiv.org/abs/2407.18271) | **Large Language Model for Verilog Generation with Golden Code Feedback** | 2024.07 |

---

## 四、Agentic EDA（多智能体芯片设计）

| arXiv ID | 标题 | 日期 |
|---|---|---|
| **[2607.04758](https://arxiv.org/abs/2607.04758)** | **AgenticPD: A Stage-Aware Agentic Framework for Physical Design QoR Optimization** | **2026.07.06** |
| [2507.21694](https://arxiv.org/abs/2507.21694) | **A Multi-Agent Generative AI Framework for IC Module-Level Verification Automation** (DVCon China 2025) | 2025.07 |
| [2512.23189](https://arxiv.org/abs/2512.23189) | **The Dawn of Agentic EDA** (survey, also listed above) | 2025.12 |

---

## 五、Benchmark & 评测

| arXiv ID | 标题 | 日期 |
|---|---|---|
| [2601.21448](https://arxiv.org/abs/2601.21448) | **ChipBench: A Next-Step Benchmark for Evaluating LLM Performance in AI-Aided Chip Design** | 2026.01 |
| [2503.15112](https://arxiv.org/abs/2503.15112) | **OpenLLM-RTL** (also listed above) | 2025.03 |
| [2410.23299](https://arxiv.org/abs/2410.23299) | **FVEval** (also listed above) | 2024.10 |

---

## 总结

这篇文章关注的 arXiv:2607.07444 确实是 2026 年 7 月 8 日刚上 arXiv 的新论文。从上面的论文列表可以清晰看到，这个方向的论文积累在过去一年半里急剧加速——尤其是 2025 Q2 到 2026 Q2，几乎每个月都有新的 assertion generation / SVA 相关工作出现。

几个值得注意的趋势：

1. **从 one-shot 到闭环**：SANGAM（MCTS）、AssertionForge（knowledge graph + RTL）、ChatSVA（task-specific LLM）都在强调「生成→验证→反馈修正」的闭环，而非一次性输出。
2. **从纯 NL spec 到结构化 spec**：AssertionForge 用 knowledge graph，SpecAlign 用 semantic alignment，都在解决「自然语言歧义」这个核心问题。
3. **Agent 化**：AgenticPD（刚刚 7 月 6 日）和 Agentic EDA survey 代表了这个方向的最新范式——不是 LLM 单独干活，而是多 agent 协作 + EDA 工具链嵌入。
4. **benchmark 成熟化**：ChipBench、AssertLLM2、FVEval 都在试图建立可量化、可复现的评测标准。

如果你需要我把这个列表导出成一个文件方便查阅，或者深入某篇论文的细节，随时说。

以下是 Agentic EDA 方向的核心论文，标题和 arXiv ID 都核实过了：

---

## 综述

| arXiv ID | 标题 | 作者 | 日期 |
|---|---|---|---|
| **[2512.23189](https://arxiv.org/abs/2512.23189)** | **The Dawn of Agentic EDA: A Survey of Autonomous Digital Chip Design** | Zelin Zang, Yuhang Song, Aili Wang, Bingo Wing-Kuen Ling, Qi Sun, Zhen Lei, Fuji Yang, Cheng Zhuo, Jiebo Luo | 2025.12.29 (v2: 2026.02.07) |

这篇是 Agentic EDA 的第一篇系统性综述。它把范式演进分成三层：AI4EDA (L2) → Agentic EDA (L3) → 未来 L4 自主设计。提出了 Cognitive Stack 分类法（Perception / Cognition / Action），覆盖前端 RTL 生成、后端物理设计、安全性和可信度。

---

## 后端物理设计

| arXiv ID | 标题 | 作者 | 日期 |
|---|---|---|---|
| **[2607.04758](https://arxiv.org/abs/2607.04758)** | **AgenticPD: A Stage-Aware Agentic Framework for Physical Design QoR Optimization** | Shuo Ren, Zijin Cheng, Yaohui Han, Libo Shen, Leilei Jin, Wanting Tian, Rongliang Fu, Chao Wang, Bei Yu, Tsung-Yi Ho | 2026.07.06 (v2: 2026.07.08) |

7 月 6 日刚上 arXiv。核心思路：按物理设计阶段（floorplan → placement → CTS → routing）组织搜索，Judge Agent 统筹 + Stage-specialized Agents 局部决策，复用中间 checkpoint 分支探索，最终以 post-route signoff QoR 结算。

---

## 前端 RTL 生成（Multi-Agent）

| arXiv ID | 标题 | 作者 | 日期 |
|---|---|---|---|
| **[2604.19856](https://arxiv.org/abs/2604.19856)** | **ChipCraftBrain: Validation-First RTL Generation via Multi-Agent Orchestration** | Cagri Eryilmaz | 2026.04.21 |
| **[2605.12857](https://arxiv.org/abs/2605.12857)** | **ChipMATE: Multi-Agent Training via Reinforcement Learning for Enhanced RTL Generation** | Zhongkai Yu, Yichen Lin, Chenyang Zhou 等 15 人 | 2026.05.13 |
| **[2506.13905](https://arxiv.org/abs/2506.13905)** | **Spec2RTL-Agent: Automated Hardware Code Generation from Complex Specifications Using LLM Agent Systems** | — | 2025.06 |
| **[2308.10204](https://arxiv.org/abs/2308.10204)** | **ChatEDA: A Large Language Model Powered Autonomous Agent for EDA** | He, Wu, Zhang 等 | 2023.08 (TCAD 2024) |

- **ChipCraftBrain**：6 个专用 agent + PPO 策略编排，VerilogEval-Human 达 97.2% pass@1，在 NVIDIA CVDP 上达 94.7%。
- **ChipMATE**：首个自训练多 agent 框架，Verilog agent 配 Python reference-model agent 互相验证，4B 模型在 VerilogEval V2 达 75.0%，超过 DeepSeek V4 (1600B)。
- **ChatEDA**：最早期的 agentic EDA 工作之一，AutoMage + EDA tools 做 RTL→GDSII 自动化。

---

## 验证方向（Multi-Agent）

| arXiv ID | 标题 | 作者 | 日期 |
|---|---|---|---|
| **[2507.21694](https://arxiv.org/abs/2507.21694)** | **A Multi-Agent Generative AI Framework for IC Module-Level Verification Automation** (MAVF) | Wenbo Liu, Forbes Hou, Jon Zhang, Hong Liu, Allen Lei | 2025.07.29 (DVCon China 2025) |

多 agent 协作完成 spec 解析 → 验证策略生成 → testbench 代码实现的全链路自动化。

---

## TCAD / 器件级

| arXiv ID | 标题 | 作者 | 日期 |
|---|---|---|---|
| **[2512.23742](https://arxiv.org/abs/2512.23742)** | **AgenticTCAD: A LLM-based Multi-Agent Framework for Automated TCAD Code Generation and Device Optimization** | Guangxi Fan, Tianliang Ma, Xuguang Sun, Xun Wang, Kain Lu Low, Leilai Shao | 2025.12.26 (v2: 2026.01.13) |

2nm NS-FET 设计，AgenticTCAD 4.2 小时完成（人类专家需 7.1 天）。

---

简单梳理一下这个方向的时间线：

```
2023.08  ChatEDA          ← 最早提出 agent + EDA tools 协作
2025.07  MAVF             ← 多 agent 验证自动化
2025.12  Agentic EDA Survey ← 第一篇系统性综述，定义 L2→L3→L4 范式
2025.12  AgenticTCAD      ← agent 扩展到器件级
2026.04  ChipCraftBrain   ← 6-agent 编排，VerilogEval 97.2%
2026.05  ChipMATE         ← 首个自训练多 agent，超越 DeepSeek V4
2026.07  AgenticPD        ← agent 进入后端物理设计 QoR 优化
```

可以看到，Agent 化的演进路径很清晰：从前端 RTL 生成 → 验证 → 后端物理设计，逐步覆盖芯片设计全流程。AgenticPD 的意义在于它把 agent 推进了**最贵、最难、跨阶段耦合最强**的后端 QoR 优化环节。