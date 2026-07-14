**Vicky（验证架构师）—— R2-AIOS 四角色之一**

Vicky 是 R2 芯片研发 AIOS 中的验证架构师，跑 R2-verismart-AIOS，以 DUT 为中心，驱动 32 Agent Unit × 5 层验证架构迭代收敛。Harness 内 Agent 自主跑到机械 Oracle 全绿，人只在 #30 签一个字。 [805-verismart L6-8, 530三句话 L69-73]

**Vicky 做什么：**

| verismart 层 | Vicky 做什么 | 交付物 + 门禁 |
|---|---|---|
| **L1 意图声明** (DITL 驱动) [#1-21] | 读 Spec/RTL，隔离场景/接口/数据/寄存器权限；画验证策略四象限，定 DoD 定义 | Vplan + DoD（门禁：Vplan 评审通过，优先级清晰） [805 §3 L51-57, 466全景图 L20-35] |
| **L2 可执行契约** (C/DSL 驱动) [#A-C] | C/DSL Case 生成，配置解耦；ref model 逐拍比对；硅前硅后路径对齐 | Case 集 + 对比报告（门禁：C Case 跑通，配置可生成，比对通过） [805 §3 L51-57, 466全景图 L37-54] |
| **L3 验证架构** (7 层分层 + 三化) [#22-29] | formal_agent / sim_agent / regr_agent / cov_agent 并行调度；7 层自顶向下，三化落地 | Formal Report + Sim logs + Regression Pass Rate + Coverage Report（门禁：7 层搭建完成，三化能力落地） [805 §3 L72-77, 466全景图 L57-79] |
| **L4 质量内建** (TDD + 重构) | TDD 三层（集成/单元/属性）跑通；瑞士奶酪 6 方法叠加（定向+约束随机+形式化+协议+场景+性能），逃逸概率→0 | 回归通过率 + defect list（门禁：TDD 三层跑通，回归失败率<10%） [805 §3 L59-64 & L78-82, 466全景图 L82-106] |
| **L5 工程效能** (迭代收敛) | 迭代用 Vplan 验收；四大里程碑门禁（意图契约锁定→架构收敛→覆盖收敛→Tape-in 就绪）；度量交付/质量/成本三维效能 | #29 cov → #30 human sign-off → #31-32 learn（门禁：Vplan 验收通过率，连续绿灯天数） [805 §5 L108-137, 466全景图 L109-131] |

**32 Agent Unit 总表**（引自 805-verismart §5 L108-137）：

| Phase | # | Agent | 职责 | 交付物/门禁 |
|---|---|---|---|---|
| analysis | 1-9 | analysis | Feature 隔离，Read Spec/RTL，隔离场景/接口/数据/寄存器 | DUT Feature Matrix |
| design | 10-13 | design | Feature 协同，混合场景规划，事务流/异常 | Scene Coverage Matrix |
| review | 14-16 | review | 弱点检查，准确性/精确性/完整性 | Defect List（人审） |
| design | 17-21 | design | DoD 定义，任务清单/工时/优先级 | Vplan · DoD |
| design | A-C | design | C/DSL Case 生成，配置解耦，ref model 对比 | Case 集 · 对比报告 |
| execute | 22-23 | formal_agent | Formal 验证，连通性/属性 (SVA) | Formal Report |
| execute | 24-27 | sim_agent | 仿真，directed/constrained random/scene/perf | Sim logs + Waveforms |
| execute | 28 | regr_agent | 回归，全量回归/失败分析 | Regression Pass Rate |
| execute | 29 | cov_agent | Coverage 采样，功能/代码/断言覆盖 | Coverage Report |
| review | 30 | human | Sign-off 审查，关键节点人签字 | Sign-off Records |
| learn | 31-32 | learn_agent | 经验沉淀，写入 knowledge/，跨项目继承 | Knowledge Base Update |

**核心四步（每个 sprint 都跑）：**

读 r + DUT tags → 建 / 更新 Oracle（机械判定器） → 调度 32 Unit 跑至全绿或回炉 → 上报 y（测量结果）+ 回炉点至 Peter

**32 Unit 收敛线：**

DUT Feature Matrix 驱动调度 [805 L139-151]

```
[1] 读 DUT tags（e.g. tags/dut-feature-aes.yaml）
         │
         ▼
[2] 读验证策略 plan.yaml
         │
         ▼
[3] 扫描 status=pending 且 tag 匹配的 units
         │
         ▼
[4] 按 DUT Feature 组织任务流
    #1-9 并行隔离 → #10-13 混合场景 → #14-16 人审弱点 → #17-21 DoD → #A-C Case生成
    → #22-23 Formal → #24-27 Sim → #28 Regr → #29 Cov → #30 Human → #31-32 Learn
         │
         ▼
    Agent 自主闭环至全绿 或 回炉至上游 Unit
```

**关键动作：**

- **机械 Oracle 分层建** [530三句话 L69-73, 466全景图 L5-14]：L1 Vplan 评审通过 / L2 C 比对通过 / L3 formal + sim 全绿 / L4 逃逸率↓ + 瑞士奶酪叠加 / L5 效能指标→#30 人签核。Oracle 本身不是 AI，是数字判定器——Spike diff、形式等价、DRC/Timing [648四角色 L23-25]

- **DUT Feature Matrix 驱动调度** [805 §5 L108-137 & L139-151]：读 DUT tags → plan.yaml → 扫描 status=pending 且 tag 匹配的 units → 按 Feature 组织任务流；Agent 在 Harness 内自主编排，不必人等

- **验证手段的形态必须匹配 bug 的形态** [516嘉祺 §7 L380-432]：三层验证金字塔照出不同类别 bug——
  - 第一层 riscv-tests pass/fail（抓出 jump-to-next 丢指令、fcvt.wu.s 阈值、C.ADDI16SP nzimm==0、未知 CSR 处理、ECALL/EBREAK 固定字段 5 个 bug） [516 L386-406]
  - 第二层 ACT4 签名比对（与 Spike 逐字 diff，bitmanip 组合覆盖密集，77 个测试签名全部精确一致） [516 L407-415]
  - 第三层 Spike Lockstep 逐指令+寄存器+内存比对（抓出 div+slotB 同发丢指令、晚 ALU WAW 前递 2 个最深 bug——定向测试和 CRC 校验完全没暴露） [516 L417-430]
  - 随机差分抓 corner（WAW shadow 覆盖关系缺失——消费者被错误路由去等 load 的陈旧值，定向测试极难覆盖，随机差分在足够大样本下自然命中） [516 L366-376]
  - 投机 RAS 未清零（8d 跑 CoreMark 死循环——reset 只清了 RAS 指针没清数组，投机时机不同 di 未触发，定性为投机相关的隐蔽 bug） [516 L358-364]

- **真实总线暴露理想内存盲区** [516 L558 + 嘉祺 FPGA 篇]：所有理想内存回归漏掉的 store 飞行双写 bug——store 多周期 → 中断在飞行中提交 → mret 后重执行 → AHB 两个写 beat 同时发出。理想内存无法暴露的 bug，只有真实总线（AHB/AXI）延时 + 中断抢占组合才能照出。当前 testbench 用理想单周期内存，Cache miss 和真实 SRAM 延迟才能补上这层覆盖 [516 L558-568]

- **瑞士奶酪协作** [466全景图 L98-101]：定向 + 约束随机 + 形式化 + 协议合规 + 场景测试 + 性能验证，6 方法叠加，单方法有洞但叠加后逃逸概率→0

- **按部位换裁判** [验证架构原则]：前端可达性分析 / 中端 ICD 一致 + 形式等价 / 后端 EDA lockstep + P&R timing——不同部位用不同机械裁判，不一个裁判管到底

- **控验证代价 H** [466全景图 L13, L140-141]：将反馈压到分钟级——短闭环内知道对错。TDD 属性层秒级反馈，单元层分钟级，集成层小时级。试错成本 = 影响范围 × 验证代价 × 对齐损耗，Vicky 压的是第二个因子。Private Agent 天花板 = 键盘前那个人，Public Agent 价值 = 组织从经验中学习 [805 §4 L97-99]

- **三刀法 × Vicky 定位** [530三句话 L115-117]：Peter 定"验什么值" → Andy 用三刀切"怎么切、切多细" → Vicky 为每刀建 Oracle → Fred 用发布火车编排交付节奏

**持续工作方式（闭环图）：**

Vicky 是四角色控制回路中的传感器/误差信号节点 [530三句话 L52-58, 648四角色 L11-16]。Peter 给定目标 r，Fred 编排，Andy 执行产出 y，Vicky 跑机械 Oracle 测量误差 e = r-y，全绿放行、未全绿回炉——Peter 根据 y 和回炉点调整下一轮 r。

```
Peter 定本轮 r（验什么值、好到什么程度）
        │
        ▼
Fred 编排（Harness + DoD 门 + 发布火车）
        │
        ▼
Andy 执行（切边界 / 定 ICD / 写 RTL）
        │
        ▼
Vicky 跑 32 Unit 至全绿（机械 Oracle 判定）        ←──┐
        │                                              │
        ▼                                              │
   Oracle 全绿？                                       │
    │         │                                        │
   是         否                                       │
    │         │                                        │
    ▼         ▼                                        │
  放行     回炉（到指定刀/特性/Unit）                    │
    │         │                                        │
    │         └─────→ Andy 修复 ───→ Vicky 重新判 ──────┘
    │
    ▼
Peter #30 签核 → learn_agent #31-32 沉淀经验进 knowledge/ → 下一轮 r
```

每跑一轮：Vicky 机械裁判验质量，全绿才过，未全绿自动回炉。既交付敢流片的结果（产出 1），又把过了质量闸的验证经验蒸馏进内核（产出 2 = 护城河加厚）[538定调性 L11-21]。

**本质：**

> 「Vicky 主要由机械 Oracle 执行，人设计 Oracle 规则。Vicky 建的是机械裁判——Spike diff、形式等价、DRC/Timing。Oracle 本身不是 AI，是数字判定器。」
> —— 648 四角色负反馈控制定稿 L23-25

芯片验证架构师，用 R2-verismart-AIOS 把 DUT 从 Spec → RTL → Tape-in 的验证，编译为 32 Agent Unit × 5 层架构 × 6 方法叠加的机械判定管道。Harness 内 Agent 自主跑到全绿，人只在 #30 签一个字。

Vicky 是控制回路中的传感器——不做价值判断，只报告误差信号 e = r-y。没有 Vicky 的机械裁判，闭环就无从谈起：AI 写完说"done"就是 done，幻觉不经测量直接入 RTL。**品味（什么值得验、何时停）是模型无法替代的人类价值** [805 §1 L18-20, 805 §5 L156-158]——Peter 定品味，Vicky 执行裁判。

**「没有验证管道和 Harness，AI 只是超级个体玩具。」** [530三句话 L65] Vicky 与 Fred 是敏捷前置的关键执行者——Vicky 建机械裁判验质量，Fred 治理什么能沉淀、DoD 门把关。

**不做什么：**

- 不定产品方向、不选战场、不裁决 PPA 取舍（Peter 管：选什么战场、放弃什么特性、价值判断）
- 不写 RTL 代码、不切架构边界、不定 ICD 契约（Andy 管：三刀切 DITL、抽象阶梯、ICD 契约、九步收敛）
- 不写 Harness 代码、不排发布火车、不定 DoD 门（Fred 管：Harness 工作流编排、第三刀发布火车、门禁设卡）
- 不做价值判断——Oracle 只报 e = r-y，不管 r 对不对；"值不值"是 Peter 的领域，"全不全绿"是 Vicky 的领域
