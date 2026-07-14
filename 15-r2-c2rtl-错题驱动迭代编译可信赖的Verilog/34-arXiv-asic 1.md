我来帮你搜索这些论文中提到的 GitHub链接，先查看文档中已列出的仓库，再深入搜索各篇论文的代码资源。
找到了不少，让我继续搜索更多论文的GitHub链接。
找到了更多，继续搜索剩余论文的GitHub链接。
已经收集到大量信息，让我再搜索几个遗漏的重要仓库，然后给你完整汇总。
现在我已经把所有论文中提到的GitHub链接都搜出来了，下面是完整汇总：

---

## 完整GitHub链接汇总（按类别）

### 一、Awesome 维护清单（导航入口）

| 仓库 | 链接 | Stars | 说明 |
|------|------|-------|------|
| **Awesome-LLM4EDA** | https://github.com/Thinklab-SJTU/Awesome-LLM4EDA | 290⭐ | SJTU Thinklab维护，LLM4EDA论文资源列表 |
| **Awesome AI4EDA** | https://github.com/Thinklab-SJTU/awesome-ai4eda | 215⭐ | 更广的AI for EDA资源列表 |

---

### 二、Assertion Generation / SVA 生成（主线）

| 论文 | 仓库 | Stars | 说明 |
|------|------|-------|------|
| **AssertionForge** (NVIDIA, 2025) | https://github.com/NVlabs/AssertionForge | 27⭐ | Knowledge Graph + Spec→SVA，两阶段工作流 |
| **ChIRAAG** (IIT Guwahati, 2024) | https://github.com/karthikmaddala/ChIRAAG | - | GPT-4驱动，Spec→JSON→SVA，仿真反馈闭环 |
| **AssertLLM** (HKUST, ASPDAC'25) | https://github.com/hkust-zhiyao/AssertLLM | - | Multi-LLM + 波形图，完整spec文档生成断言 |
| **AssertLLM2** (HKUST, 2026) | 同上 | - | AssertLLM的扩展benchmark版本 |
| **CodeV-SVA** (DAC'26) | https://github.com/wyt2000/CodeV-SVA | - | 专用LLM训练做SVA，模型/代码已开源 |
| **SANGAM** (IIT Guwahati, 2025) | 暂无公开仓库 | - | MCTSr自精炼，Jasper闭环 |
| **STELLAR** (U. Delaware, DAC'26) | 暂无公开仓库 | - | 结构相似度引导RAG |
| **SpecAlign** (2026) | 暂无公开仓库 | - | 语义对齐评估框架 |
| **HierSVA** (2026) | 暂无公开仓库 | - | 层次化数据集+benchmark，artifact将发布 |
| **AssertGen** (2025) | 暂无公开仓库 | - | 跨层信号桥接 |
| **QiMeng-CodeV-SVA** (DAC'26) | https://github.com/wyt2000/CodeV-SVA | - | 与CodeV-SVA为同一项目 |
| **LAAG-RV** (2024) | 暂无公开仓库 | - | NL spec→SVA，仿真精炼 |
| **ProofLoop线** (2026) | 暂无公开仓库 | - | LLM+Jasper推理环 |
| **Assertain** (2026) | 暂无公开仓库 | - | 安全断言生成 |
| **ChatSVA** (2026) | 暂无公开仓库 | - | Task-specific LLM for SVA |
| **LASA** (2025) | 暂无公开仓库 | - | SoC安全验证 |
| **FLAG** (2025) | 暂无公开仓库 | - | Formal + LLM辅助协议SVA |

---

### 三、RTL 代码生成

| 论文 | 仓库 | Stars | 说明 |
|------|------|-------|------|
| **RTLCoder** (HKUST, TCAD'24) | https://github.com/hkust-zhiyao/RTL-Coder | - | 首个超越GPT-3.5的开源RTL生成模型，7B参数 |
| **ChipSeek** (ICT/CAS, ACL'26) | https://github.com/rong-hash/chipseek | - | EDA集成RL，PPA优化 |
| **VeriCoder** (Stanford, 2025) | 论文提到将开源 | - | 功能正确性验证的微调数据集 |
| **Dr.RTL** (HKUST, 2026) | https://github.com/hkust-zhiyao/Dr_RTL | - | Agentic RTL时序优化，47条skill library |
| **ChipCraftBrain** (2026) | 论文提到将开源 | - | 6-agent编排，VerilogEval 97.2% |
| **ChipMATE** (UCSD, 2026) | https://github.com/zhongkaiyu/ChipMATE | - | 自训练多agent，4B模型超DeepSeek V4 |
| **ChatEDA** (TCAD'24/NAACL'25) | https://github.com/wuhy68/ChatEDA | - | 最早Agentic EDA之一，AutoMage工具调度 |

---

### 四、Benchmark / 评测

| 仓库/论文 | 链接 | 说明 |
|-----------|------|------|
| **VerilogEval** (NVIDIA) | https://github.com/NVlabs/verilog-eval | RTL生成标准评测benchmark |
| **FVEval** (NVIDIA) | https://github.com/NVlabs/FVEval | 形式验证LLM能力评测 |
| **PDAGENT-BENCH** (GWU/NVIDIA, 2026) | 即将开源 | 物理设计Agent评测，353题 |
| **ChipBench** (2026) | 暂无 | 芯片设计LLM评测 |

---

### 五、Agentic EDA / 多智能体

| 论文 | 仓库 | 说明 |
|------|------|------|
| **AgenticPD** (2026) | 暂无 | Stage-aware物理设计QoR优化 |
| **Retrieve-Schedule-Reflect** (2026) | https://github.com/YiKangOY/Open-LLM-ECO | LLM Agent调度EDA工具做QoR优化 |
| **AgenticTCAD** (2025) | 论文提到在github发布 | TCAD多agent代码生成 |
| **Spec2RTL-Agent** (2025) | 暂无 | LLM Agent复杂规格→RTL |

---

### 六、其他相关工具

| 仓库 | 链接 | 说明 |
|------|------|------|
| **VerilogCoder** (NVIDIA) | https://github.com/NVlabs/VerilogCoder | 自主Verilog编码Agent，图规划 |
| **OpenTitan** (lowRISC) | https://github.com/lowRISC/opentitan | ChIRAAG等论文使用的验证基准 |

---

## 关键发现

**有代码开源的（13个）：**
- AssertionForge、ChIRAAG、AssertLLM、CodeV-SVA、RTLCoder、ChipSeek、Dr.RTL、ChipMATE、ChatEDA、VerilogEval、FVEval、Retrieve-Schedule-Reflect、OpenTitan

**论文说即将开源但还没找到的（6个）：**
- ChipCraftBrain、AgenticTCAD、HierSVA、PDAGENT-BENCH、VeriCoder、Spec2RTL-Agent

**暂未发现公开仓库的（其余大部分）：**
- SANGAM、STELLAR、SpecAlign、LAAG-RV、ProofLoop、AssertGen、ChatSVA、Assertain、LASA、FLAG 等

一个明显的趋势：2025年之前的论文（ChIRAAG、RTLCoder、ChatEDA）开源比例更高；2025-2026年的SOTA论文（SANGAM、STELLAR、SpecAlign、ChipCraftBrain）很多还没有公开代码，可能是刚投稿或工业界保密原因。