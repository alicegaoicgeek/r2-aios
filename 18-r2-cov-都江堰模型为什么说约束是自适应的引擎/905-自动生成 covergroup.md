
  本地深度检索结果：自动生成 covergroup 有方案，且 DVCon 里有多条量产/半量产路线；但多数论文做的是闭合/采样/检测，不是「从 spec 一键吐 covergroup」。真正「生成 covergroup 代码」的可落地方案，按成熟度分五类。

  ────────────────────────────────────────

  总判断

  ┌─────────────────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────────┐
  │ 问题                                    │ 答案                                                                                             │
  ├─────────────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ 有没有自动生成 covergroup？             │ 有 — 寄存器、协议状态机、结构化 VPlan 三条主路已验证                                             │
  │ 能不能靠 LLM 直接从自然语言 spec 生成？ │ 研究阶段 — DVCon Europe 2025 论文明确：直接喂 spec 不成功，改喂 verification requirements 才有效 │
  │ 工业界主流做法？                        │ 机器可读 spec → 确定性生成器 → SV covergroup，不是手写 400 个 coverpoint                         │
  └─────────────────────────────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────────┘

  Paper #7（Black Hole, Verilab 2015）的底线仍成立：

  │ 「在机器能够解读 spec 之前，覆盖率点的定义本质上只能是手动过程。」

  所以关键不是「有没有 AI」，而是先把 spec 变成机器可读中间表示（表格 / regmap / IP-XACT / 状态表），再生成。

  ────────────────────────────────────────

  方案一：协议状态表 → SpecGen → covergroup（最完整，已量产）

  论文：Table-based Functional Coverage Management for SOC Protocols（Cavium/Marvell，DVCon US 2015）
  PDF：/Users/gaoyuan/Projects/r2-dvcon/US/2015/Table-based Functional Coverage Management for SOC Protocols.pdf
  本地笔记：r2-note-2604-4/35-32号论文…md、18-DVCon 论文方法卡片与金句.md §16

  怎么做

  ASCII 扩展状态表（协议真相源）
          ↓ SpecGen 遍历合法事务路径
          ├── Formal Model
          ├── SVA cover property
          ├── Reference Model
          ├── SV Package
          └── SV Covergroup  ← 自动生成
          ↓
  形式验证可达性列表 × 仿真覆盖率列表 → 四诊法找洞

  生成逻辑（论文原文）：
  1. 协议写成 (当前状态 + 输入) → (下一状态 + 输出) 表格
  2. SpecGen 从 idle 状态 DFS 枚举所有合法事务序列
  3. 同一表格同时输出 SVA 和 SystemVerilog covergroup
  4. transition bin 从 SVA 序列克隆：A=>B、A[*n]=>B 等
  5. 实际代码通过 #include "HOME_TRANS_COV.sv" 注入数千条 auto-generated bins

  论文数据：OCI 缓存一致性协议，Chip-1 发现 15 协议 bug + 20 覆盖空洞 + 45 RTL bug；协议改 20% 可快速重生成。

  R2 映射：regmap.json / 状态表 JSON → gen_covergroup.py — 与 49-r2-cov能力全景图.md L1 结构层一致。

  ────────────────────────────────────────

  方案二：寄存器元数据 → covergroup（APB/IP 最实用）

  2a. UVM RAL 内置（DVCon 2012/2017）

  论文：Functional Coverage Sampling in UVM RAL（Mark Litterick）
  PDF：coverage-resources/papers/functional-coverage-sampling-in-uvm-ral…pdf

  • Register Assistant / RAL 生成器自动为寄存器模型生成 covergroup
  • 预定义类型：UVM_CVR_REG_BITS（读写数据）、UVM_CVR_ADDR_MAP（地址）、UVM_CVR_FIELD_VALS（字段值）
  • 关键在 采样：uvm_reg::sample() vs sample_values() 两种模式

  局限：复杂 SPI 位级访问、电源/时钟场景不够用 → 需 External Coverage Subscriber 扩展（2017 SPI 论文）。

  2b. IP-XACT 动态生成（DVCon 2020，5000 字段规模）

  论文：A Dynamic Approach Towards Register Coverage Generation…
  PDF：/Users/gaoyuan/Projects/r2-dvcon/US/2020/A Dynamic Approach…pdf

  IP-XACT → RegDB.txt → 运行时 BuildCov() → 动态创建 covergroup

  • 传统 UVM-RAL：编译期 per-field covergroup → 5000 字段 ≈ 25000 行 SV，编译 +17 分钟
  • 新方案：仿真运行时动态创建，一个 covergroup 复用所有 register/field/value
  • 可扩展到 register cross coverage（spreadsheet 驱动）

  2c. 商用：Agnisys IDesignSpec / reggen

  本地：06-UVM 自动覆盖率生成研究.md — Automating Register Verification with 100% Functional Coverage
  从 SystemRDL/IP-XACT → RAL + covergroup + UVM env，寄存器级自动生成已是成熟商业路径。

  2d. R2 路线（本地已定义）

  0407-r2-tdd r2-cov…md：

  specx --tdd → regmap.json → r2-cov → covergroup / pattern TB

  字段名、位宽、R/W/W1C/RO 从 JSON 映射，不经人手抄写 — 对应 Paper #7 痛点 + Paper #1030 元数据驱动思路。

  ────────────────────────────────────────

  方案三：结构化 VPlan / Excel → 脚本生成 covergroup

  论文：Fully Automated Functional Coverage Closure（Nvidia，DVCon US 2019）
  PDF：/Users/gaoyuan/Projects/r2-dvcon/US/2019/Fully Automated Functional Coverage Closure.pdf

  怎么做

  6. 验证工程师在 Excel 定义：covergroup / coverpoint / bins
  7. 脚本读 Excel → 生成 SV covergroup 代码
  8. 设计约束：每个 bin = 独立 coverpoint（便于 $coverage 系统任务逐 bin 查命中）
  9. 回归中读 merged coverage DB → 自动删已覆盖 bin → 重随机约束 → 直到 100%

  这篇重点是 closure 自动化，但第 2 步就是 covergroup 代码生成 — 半自动、工业可用。

  ────────────────────────────────────────

  方案四：设计元数据 + LLM（SoC 通用任务，非直接吐 SV）

  论文：An Early Stage Coverage Measurement… Using Design Metadata And LLM（Samsung，DVCon US 2025）
  PDF：/Users/gaoyuan/Projects/r2-dvcon/US/2025/An Early Stage Coverage…LLM.pdf

  怎么做（CTC 三步骤）

  10. Coverage bins 从设计元数据定义（Register map、NoC spec、Power spec）— 前移到 VPlan 阶段，不等仿真
  11. Common Tasks（CT）在验证计划里量化：clock/reset/security/power 等占 SoC UVM 工作量 40%+
  12. LLM 用于测量 UVM TB 是否正确实现了 CT，不是直接从 PDF spec 生成 covergroup SV

  效果方向：审查 7 天 → 1–2 天；覆盖率漏洞率 4.99%（Paper #1030 口径）。

  ────────────────────────────────────────

  方案五：LLM 从 Verification Requirements 生成（研究期）

  论文：LLM-based Functional Coverage Generation and Auto-Evaluation Framework（DVCon Europe 2025）
  PDF：/Users/gaoyuan/Projects/r2-dvcon/Europe/2025/LLM-based Functional Coverage Generation…pdf
  开源：github.com/Northeus/coge

  怎么做 / 不怎么做

  ┌──────────────────────────────────────────────────────────────┬──────────────────┐
  │ 输入                                                         │ 结果             │
  ├──────────────────────────────────────────────────────────────┼──────────────────┤
  │ 自然语言 spec                                                │ ❌ 不成功        │
  │ Verification requirements（专家从 spec 提炼 16 条 ALU 需求） │ ✅ 可行          │
  │ 直接生成 SystemVerilog                                       │ 小模型语法错误多 │
  │ 生成 Python Coverage API（CoCoTB 第三方包模拟 SV）           │ LLM 更擅长       │
  └──────────────────────────────────────────────────────────────┴──────────────────┘

  测试：DeepSeek-R1 / Gemma3 / Qwen3，≤14B；常见问题：bins 过多、cross coverage 爆炸。

  未来计划：扩充开源数据集 → 再评估 SV 生成 → 合成数据预训练/微调。

  结论：LLM 适合「需求 → 覆盖率模型草稿 + 自动评估」，不适合端到端从 PDF 直接出 production covergroup。

  ────────────────────────────────────────

  明确「不生成 covergroup」但常被误读的论文

  ┌──────────────────────────────┬───────────────────────────────────────────────────────┐
  │ 论文                         │ 实际做什么                                            │
  ├──────────────────────────────┼───────────────────────────────────────────────────────┤
  │ #1 DQN / #3 CDG4CDG / #6 ICO │ 刺激生成 / 约束调优，covergroup 仍人手定义            │
  │ #1062 Missing Bins           │ 检测已有模型里的遗漏 bin；引用 SpecGen 但自己不做生成 │
  │ #7 Black Hole                │ 覆盖率建模方法论 + checker 配对，不生成代码           │
  │ Nvidia 2019                  │ 生成 + closure 一体，但输入仍是 Excel 人工规划        │
  └──────────────────────────────┴───────────────────────────────────────────────────────┘

  ────────────────────────────────────────

  方案对比（怎么选）

  ┌─────────────────────────────┬────────────────────────────────┬─────────────────────────┬──────────────────────────────────────────┐
  │ 场景                        │ 推荐路线                       │ 输入                    │ 输出                                     │
  ├─────────────────────────────┼────────────────────────────────┼─────────────────────────┼──────────────────────────────────────────┤
  │ APB/GPIO/UART 等寄存器 IP   │ regmap / IP-XACT / SystemRDL   │ 字段、地址、访问属性    │ field-level covergroup + walking pattern │
  │ 总线/一致性协议             │ 扩展状态表 + SpecGen           │ ASCII 状态转移表        │ transition covergroup + SVA              │
  │ SoC 通用任务（clk/rst/pwr） │ CTC 元数据 + VPlan             │ 设计 metadata + CT 清单 │ bins 定义 + LLM 审 TB 实现               │
  │ 已有 covergroup 闭合慢      │ CDG4CDG / DQN / Nvidia closure │ 已有 coverage model     │ 定向 stimulus，不改 model                │
  │ 探索性 / 新 IP              │ LLM + 专家 requirements        │ 16 条验证需求           │ Python/SV 草稿 + 人工审                  │
  └─────────────────────────────┴────────────────────────────────┴─────────────────────────┴──────────────────────────────────────────┘

  ────────────────────────────────────────

  推荐落地流水线（综合 DVCon + R2 本地定稿）

  与 Paper #32 + #7 + r2-cov 咬合：

  13. 机器可读 spec（regmap.json / 状态表 / IP-XACT）
          ↓
  14. 确定性生成器（gen_covergroup.py / reggen / SpecGen）
     → covergroup + checker 同源（同一 VPlan 派生）
          ↓
  15. UVM RAL sample() 或 C++ pattern TB 采样
          ↓
  16. 缺口分析（#1062 missing bin / 形式×仿真四诊法）
          ↓
  17. 补洞 stimulus（#1/#3/#6 或 r2-cov pattern 库）
          ↓
  18. LLM 仅辅助：审查 CT 实现、解释缺口报告（#1030 口径）

  Checker-Coverage 配对铁律（Paper #7 / 829-vplan.md）：

  │ 仅收集统计数据而无对应正确性检查是无用的。

  自动生成 covergroup 必须和 checker/assertion 同源生成，否则只是「数车不查货」。

  ────────────────────────────────────────

  本地资料入口

  ┌────────────────────────┬──────────────────────────────────────────────────────┐
  │ 类型                   │ 路径                                                 │
  ├────────────────────────┼──────────────────────────────────────────────────────┤
  │ 26 篇 PDF + 方法卡片   │ /Users/gaoyuan/Projects/r2-video/coverage-resources/ │
  │ 方法卡片全集           │ r2-note-2604-4/18-DVCon 论文方法卡片与金句.md        │
  │ r2-cov 能力 ↔ 论文映射  │ r2-note-2604-4/49-r2-cov能力全景图.md                │
  │ SpecGen 精读           │ r2-note-2604-4/35-32号论文…md                        │
  │ 完整 DVCon 库          │ /Users/gaoyuan/Projects/r2-dvcon/                    │
  └────────────────────────┴──────────────────────────────────────────────────────┘

  ────────────────────────────────────────

  一句话：DVCon 里自动生成 covergroup 不是幻想 — Cavium SpecGen（协议表）、UVM RAL/IP-XACT（寄存器）、Nvidia Excel→脚本（结构化 VPlan）都已量产；LLM 路线（2025）还在「verification requirements → 草稿 + 评估」阶段。正确做法是先把 spec
  编译成机器可读中间表示，再确定性生成 covergroup，LLM 负责审查和补洞，不负责从 PDF 直接签核。

