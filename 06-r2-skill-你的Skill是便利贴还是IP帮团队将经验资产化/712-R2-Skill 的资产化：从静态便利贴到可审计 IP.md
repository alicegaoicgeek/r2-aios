R2-Skill 的资产化：从静态便利贴到可审计 IP

A 范式层脆弱性

Agent Skill 在工程实践中常以静态 Markdown（SKILL.md）封装专家判断。该范式运行于概率性模型之上：同一段 prompt 在不同模型版本下输出分布漂移；自然语言接口不可编译验证；Skill 间缺少结构化 I/O 契约；架构知识的有损压缩与 Token 预算进一步放大因果链丢失。

Karpathy：LLM 能力表面呈锯齿状；静态文本 Skill 假设平滑能力面，该假设在范式层即不成立。

Taleb：Skill 可被模型升级「默默打折」；无审计与风控则交付链资产价值趋零。

资产化判据：「Skill 到 IP 的距离，就是从『跑通一次』到『持续跑通』的距离。」

方法卡片 · 三线激活

**前提条件**：单点 Skill 已在隔离任务上跑通，但模型升级或条件变化后输出不可持续复现。

**操作步骤**：

1. **线一·结构约束**：Harness 在新条件下对 Skill 输出做分布/验收重检，类比 RTL 变更后 regression re-run。
2. **线二·反馈回路**：人的修正行为作为归因 ground truth；修正写回 Skill 定义，版本号绑定判断迭代。
3. **线三·组织背书**：记录验证项目、条件与签核人，形成可追溯决策图谱。

**验证方式**：「三线俱在，Skill 即 IP；缺一以上，Skill 即便利贴。」资产化三要件：接口契约、版本语义、退化检测。数据：自造技能准确率 87.94% vs 人类技能 68.40%——编写可自动化，三线设计与验收演化属人域。

「从大型设计空间自动提取可独立验证场景」——与 Skill 结构约束同构：能力单元需绑定可独立 closure 的验收场景，而非一次性 prompt 命中。

「不存在一次性买断一套 skill，可以一年不用改。」


R2-11 类垂域 Skill 全景：Harness 倒逼的能力地图

A 分类原则

11 类 Skill（productsmart、specx、designsmart、verismart、metrics、eda、ip、debug、pr、ams、learn）并非学科分类学产物，而是 **Harness 编排调用时序与功能角色** 倒逼出的能力地图。编排先产生调用需求，Skill 类别随后稳定——逆向规划无法复现该全景。

B specx 作为 SSoT 心脏

r2-specx 将 Spec PDF 编译为 SSoT JSON：「LLM 只 Parse/Draft，六条产线同源喂粮，结构上不可能不一致」。变更经 SSoT 统一回灌。

**验证方式（实测）**：GPIO 80p+APB 桥 50p——25 min 交付，177 FP/1130 断言，成本约 8 USD，功能覆盖率 100%，Toggle 97.7%，FP55 上捕获经人工确认的真实 Bug。

C 颗粒度与演化纪律

| 原则 | 内容 |
|:---|:---|
| 高频 Skill 化 | 日均 >1 次则 skill/命令化 |
| 颗粒度下限 | 管业务流转/审批/组织原则，非单函数 |
| 减法演化 | Harness/Skill 持续减法；编排上收 Harness |
| Loop 沉淀 | /loop → skill → 3–5 Loop 组合 → Routine |

「系统行为分解为独立 系统意图 action，action 间 dependency graph 编排」——与 11 类 Skill 按调用序分类的工业逻辑同构。

**结论**：稳定编排单元由产线运行沉淀，非 upfront 分类设计。11 类回答「何种 Skill 存在」；下一节回答「如何组织为产线」。