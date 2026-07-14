r2-specx : r2-pdf2md, r2-specx-core, r2-regmap, r2-fp, r2-icd, r2-lintx, r2-wave, r2-specdiff, r2-trace

一句话：LLM 驱动的 Spec 到 SSoT 编译器，R2 芯片智能体 Pipeline 的唯一心脏。
把"人读 Spec"变成"机器读数据"——Spec PDF / Markdown / CSV / RTL 逆向 → 结构化 SSoT JSON → 六条同源产线 + 三种投影。

核心定位（458 Fred 三角）：
Harness = 怎么跑 | AutoResearch = 怎么学 | Metrics = 值不值 | SpecX = 怎么翻译

北极星：砍掉 specx 导致 6 条产线同时断粮。它是唯一翻译层，不是辅助工具。

═══════════════════════════════════════════════════════════════

架构总览

Spec PDF → r2-pdf2md（结构化 + 页码追溯）→ r2-specx-core（4-Agent × 3阶段 → SSoT JSON）
    → r2-lintx（HJSON 三级 Linter：语法 → Schema → 语义）→ 五层质量门禁 → 人审10min → SSoT 写入
    → r2-fp / r2-icd（12类元信息）→ 六条同源产线 + 三种投影
    → r2-wave（预期波形锚点，人看）←→ r2-trace（仿真事实回灌，闭环）
    → r2-specdiff（Spec 变更 diff，触发下游重生）

框架-知识分离原则：500 行 bash 框架（永远不动）+ concern 文件（<100 token/个，按需加载）

═══════════════════════════════════════════════════════════════

指令 1 · r2-pdf2md（PDF预处理）

做什么：将 Spec PDF 转换为带页码追溯的 Markdown。

核心功能：
- 表格结构化：PDF 表格 → 结构化数据
- 公式转 LaTeX：数学公式 → LaTeX 格式
- 图片提取标注：提取并标注文档图片
- 页眉页脚过滤：去除无关信息
- 段落页码追溯 ★（最关键）：保留段落与原始页码的映射关系

输入：Spec PDF
输出：带页码追溯的结构化 Markdown
性能：500页PDF 约30分钟

边界：不做语义理解（那是 specx-core 的事），只负责文档层面的结构化。

═══════════════════════════════════════════════════════════════

指令 2 · r2-specx-core（核心提取引擎）

做什么：4-Agent × 3阶段 将 Markdown 转为 SSoT JSON（feature_points.json + regmap.json）。

三阶段提取：
- 阶段1：语义理解 —— 理解 Spec 自然语言的结构和意图
- 阶段2：FP/ICD 抽取 —— 提取 12 类元信息，生成 FeaturePoint 和跨模块 ICD
- 阶段3：断言生成 —— 每个 FP 生成 2~10 条可验证断言

支撑技术：
- 滑动窗口：大 PDF 分块处理
- concern 文件：按需加载领域知识（<100 token/个）
- HJSON 三级 Linter：语法检查 → Schema 校验 → 语义验证

输出：feature_points.json + regmap.json（SSoT）

特性：
- 每个 FeaturePoint 包含六件套：模块 + 驱动 + 预期 + 断言模板 + 追溯链（精确到页码/行号）+ FP分类(孤立/混合/非法)
- FP 优先级映射：MUST/SHALL→P1(60-70%)，SHOULD/RECOMMENDED→P2(20-25%)，隐含边界→P3(5-15%)
- 跨模块协作契约：FP 涉及多模块时自动升级为 ICD

边界：LLM 只 Parse/Draft，禁止直接 Build RTL。

═══════════════════════════════════════════════════════════════

指令 3 · r2-regmap（寄存器映射）

做什么：从寄存器表 CSV/Excel/SystemRDL 提取 → regmap.json。

输入：寄存器描述文件
输出：regmap.json（SSoT 的一部分）

边界：只处理寄存器相关内容，不处理功能 FP。

═══════════════════════════════════════════════════════════════

指令 4 · r2-fp（Feature Point 管理）

做什么：管理 12 类 Feature Point 元信息，驱动下游产线。

FP 分类决策树：
- 涉及 1 个模块 → isolated（正常/边界）
- 涉及多个模块 → mixed（数据路径/控制路径）→ 非法操作 → illegal

消费方：
- r2-tdd（测试驱动开发）
- r2-cov（覆盖率闭合）
- r2-qemu（QEMU 模拟）
- r2-dom（UVM DOM）
- topgen（顶层集成）
- reggen（寄存器生成）

边界：只管理和消费 FP 元信息，不生成测试/覆盖率/代码。

═══════════════════════════════════════════════════════════════

指令 5 · r2-icd（跨模块接口控制）

做什么：当 FP 涉及多个模块时，提取并管理跨模块协作契约（管道/阀门/接口约束）。

输入：涉及多模块的 FP
输出：ICD 文档（接口控制）

边界：与 r2-fp 并列——单模块走 FP，多模块走 ICD。

═══════════════════════════════════════════════════════════════

指令 6 · r2-lintx（三级 Linter）

做什么：HJSON 格式三级校验，确保 SSoT JSON 语法/结构/语义正确。

三级检查：
- 语法检查
- Schema 校验
- 语义验证

输出：pass/fail + 问题清单

边界：只做格式校验，不修改内容。

═══════════════════════════════════════════════════════════════

指令 7 · r2-wave（预期波形）

做什么：从 FP/ICD 生成预期波形锚点。

用途：供人看（人评审），AI 不直接读波形。
消费方：4方评审（软件-FPGA-设计-验证）

边界：只生成，不执行仿真。

═══════════════════════════════════════════════════════════════

指令 8 · r2-specdiff（Spec 变更 diff）

做什么：检测 Spec 变更 diff，触发下游重生。

触发条件：Spec 更新 → specdiff 对比旧版 SSoT → 识别受影响 FP/ICD → 重新触发下游产线

边界：只检测变更，不执行重建。

═══════════════════════════════════════════════════════════════

指令 9 · r2-trace（仿真事实回灌）

做什么：仿真事实 vs specx 预期的闭环回灌。

流程：
- r2-trace：FSDB 仿真结果 → 转 JSON → 提取实际行为
- 预期 JSON vs 事实 JSON：自动对比发现偏差
- tdd-state.json：跨迭代记忆，积累历史状态

闭环：
  事前锚定：specx → FP+ICD JSON → r2-wave 预期波形
     ↓
  事中执行：r2-tdd 六步法 → 仿真
     ↓
  事后回灌：r2-trace → 预期 vs 事实对比 → 偏差回灌 SSoT

边界：只读取仿真结果并对比，不执行仿真。

═══════════════════════════════════════════════════════════════

三条铁律

1. LLM 只 Parse/Draft，禁止直接 Build RTL
2. 改 SSoT = 改一切，禁止旁路修改下游
3. 每个产物必须 spec_reference 追溯到原文页码

═══════════════════════════════════════════════════════════════

与 specx 的关系

r2-specx 是技能域总称，包含上述 9 个指令。
其中 r2-specx-core 是核心引擎（4-Agent × 3 阶段），其他指令是围绕核心的预处理、校验、消费和闭环工具。

Pipeline 时间线：
  T+0  收到 Spec PDF
  T+2min  pdf2md 完成
  T+15min  specx-core 提取完成
  T+25min  人审通过
  T+30min  交付下游产线

实测成本：
  GPIO IP (80页)：$5 / 15分钟
  APB桥 IP (50页)：$3 / 10分钟
  177 FP + 1130 断言：$8 / 25分钟

═══════════════════════════════════════════════════════════════

可直接粘贴到 skill-hub：

r2-specx : r2-pdf2md, r2-specx-core, r2-regmap, r2-fp, r2-icd, r2-lintx, r2-wave, r2-specdiff, r2-trace
一句话：LLM 驱动的 Spec 到 SSoT 编译器——Spec PDF/Markdown/CSV/RTL逆向 → 结构化SSoT JSON → 六条同源产线零偏差。
铁律：LLM只Parse/Draft不改RTL | 改SSoT=改一切 | 每个产物必须追溯到原文页码。
流水线：pdf2md → specx-core → lintx → 五层质量门禁+人审 → SSoT → 六条产线 → trace回灌
边界：不做代码生成（设计smart管）、不执行仿真（verismart管）、不执行物理实现（pr管）。
