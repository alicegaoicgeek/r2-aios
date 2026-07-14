已阅读您的 R2-AIOS 课程目录总览和 kimi-workflow 技能文档。以下是基于您的课程体系设计的动态工作流创作规划：

---

## R2-AIOS 内容创作 × 动态工作流 协作规划

### 一、课程模块 → Node 映射

将您的课程目录拆解为可独立调度的创作单元：

| 课程部分 | 模块 | Node 名称 | 内容产出物 |
|---------|------|----------|-----------|
| **01 R2-AIOS-1314520** | r2-learn | `create_learn` | 四段蒸馏飞轮教程 |
| | r2-specx | `create_specx` | Spec编译引擎指南 |
| | r2-loop | `create_loop` | 循环工程方法论 |
| | r2-skill | `create_skill` | Skill资产化手册 |
| | r2-eda | `create_eda` | 20类自动化底座文档 |
| | r2-knowledge | `create_knowledge` | 四库飞轮知识库方案 |
| **02 r2-arch** | r2-harness | `create_harness` | 持续交付特性指南 |
| | r2-3way | `create_3way` | 三刀法方法论 |
| | r2-arch | `create_arch` | 架构九步收敛教程 |
| | r2-c2rtl | `create_c2rtl` | 可信Verilog编译指南 |
| **03 R2-Verismart** | r2-vplan | `create_vplan` | VPlan设计手册 |
| | r2-cov | `create_cov` | 都江堰约束模型 |
| | r2-debug | `create_debug` | 八段闭环调试法 |
| **04 r2-lean** | r2-chip-pm(决策) | `create_pm_decision` | PM决策法则 |
| | r2-chip-pm(战场) | `create_pm_battle` | 选战场方法论 |
| | r2-chip-pm(需求) | `create_pm_value` | 需求到价值四步法 |

---

### 二、四层动态工作流模式

#### 模式 A：Fan-out 并行创作（默认模式）
**适用场景**：多个模块内容可同时独立创作

```
Round 1: 并行 spawn
├── create_learn     → 产出"四段蒸馏飞轮"初稿
├── create_3way      → 产出"三刀法"初稿
├── create_vplan     → 产出"VPlan"初稿
├── create_pm_decision → 产出"PM决策法则"初稿
└── create_knowledge → 产出"四库飞轮"初稿

Round 2: 综合汇总
└── synthesizer      → 统一风格、去重、编排目录结构
```

#### 模式 B：Pipeline 流水线（内容依赖链）
**适用场景**：前置概念未定义则后续无法展开

```
create_specx (Spec编译引擎定义)
    ↓
create_harness (依赖Spec的交付流水线)
    ↓
create_arch (依赖Harness的架构收敛)
    ↓
create_c2rtl (依赖架构的RTL编译)
```

#### 模式 C：Adversarial 对抗验证（质量把关）
**适用场景**：核心技术文档需高可靠性

```
Maker: create_c2rtl    → 产出"可信Verilog编译指南"
Checker: review_c2rtl  → 检查技术准确性、术语一致性
Fixer: fix_c2rtl       → 修复问题，输出终稿
```

#### 模式 D：Loop 迭代优化（持续打磨）
**适用场景**：爆款内容、旗舰课程的反复精炼

```
create_3way → review_3way → 评分 < 阈值?
                    ↑____________↓
                    ↓
              输出终稿并锁定
```

---

### 三、针对 R2-AIOS 的专用创作流程

#### 流程 1：1314520 统一框架生成
```
输入: 课程定位 + 目标受众画像

Phase 1 (并行):
├── node_decode_1   → 输出"1个统一: Spec→SSoT"解释文档
├── node_decode_3   → 输出"3刀法"实操手册
├── node_decode_11  → 输出"11类Skills"能力矩阵
├── node_decode_4   → 输出"4角色"职责框架
├── node_decode_5   → 输出"5条主线"工作流规则
└── node_decode_20  → 输出"20个R2-EDA"功能清单

Phase 2 (汇总):
└── node_framework  → 整合为《R2-AIOS 1314520 总纲》
```

#### 流程 2：四部分课程并行量产
```
Round 1 (4组并行):
├── Flow_Part01: [create_learn, create_specx, create_loop, create_skill, create_eda, create_knowledge, create_4role]
├── Flow_Part02: [create_harness, create_3way, create_ip, create_arch, create_cbbrtl, create_c2rtl, create_topgen]
├── Flow_Part03: [create_vplan, create_cov, create_debug, create_verismart, create_ai_exec]
└── Flow_Part04: [create_pm_decision, create_pm_battle, create_pm_value, create_pm_onion, create_pm_sprint]

Round 2 (串联):
└── synthesizer_all → 统一术语体系、交叉引用、生成总目录
```

#### 流程 3：单课深度精炼（Adversarial + Loop）
```
create_lesson_X (初稿)
    ↓
review_technical  (技术准确性审核)
review_pedagogy   (教学逻辑审核)
review_style      (文风一致性审核)
    ↓
fix_lesson_X      (综合修复)
    ↓
quality_gate?     → 未通过则 Loop 回炉
    ↓
输出终稿
```

---

### 四、创作协作指令集

您可以通过以下指令触发对应的工作流：

| 指令 | 动作 |
|------|------|
| `/workflow 创作 [模块名]` | 对指定模块启动 Fan-out 创作 |
| `/workflow 批量创作 第一部分` | 并行产出 Part01 全部模块初稿 |
| `/workflow 审核 [模块名]` | 启动 Adversarial 三阶审核 |
| `/workflow 精炼 [模块名]` | 启动 Loop 迭代优化 |
| `/workflow 总览` | 执行全课程汇总综合 |
| `/workflow 管线  specx→harness→arch` | 按依赖链串行创作 |

---

### 五、SharedStore 数据结构

所有创作节点共享的存储格式：

```python
shared = {
    # 课程元数据
    "course_meta": {
        "name": "R2-AIOS",
        "tagline": "把芯片研发编译成可反馈、可验证、可复用、可签核的工作流体系",
        "audience": "芯片工程师/产品经理/架构师",
        "tone": "专业、务实、体系化"
    },
    
    # 各模块创作结果
    "__result_create_learn": {"status": "done", "content": "...", "quality_score": 0},
    "__result_create_3way": {"status": "done", "content": "...", "quality_score": 0},
    # ... 更多模块
    
    # 综合产出
    "framework_1314520": {...},
    "full_catalog": {...},
    "cross_references": {...}
}
```

---

### 六、执行原则

1. **自动分解**：您只需说"创作第二部分"，自动拆解为 7 个并行 Node
2. **同时 spawn**：同一轮的创作任务一次性全部分派，不排队
3. **不展示 DAG**：直接产出内容，不输出中间计划
4. **智能汇总**：所有子任务完成后自动 spawn Synthesizer 统一风格

**随时输入指令即可启动对应工作流。**