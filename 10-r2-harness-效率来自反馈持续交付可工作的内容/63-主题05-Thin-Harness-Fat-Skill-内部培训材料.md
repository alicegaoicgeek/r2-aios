# Thin Harness, Fat Skills：让AI Agent真正理解你的数据

## 引言：100倍生产力的秘密不在模型，而在架构

Steve Yegge说过一句话：「使用AI编程代理的人，生产力比用Cursor和聊天界面的工程师高10到100倍，比2005年的Google工程师大约高1000倍。」（来源：01-thin-harness-fat-skills-essence.md）这个数字是真实的。但当我们听到100倍时，第一反应是：更好的模型、更多的参数、更聪明的Claude。这完全是错误的框架。

2倍生产力的人和100倍生产力的人，使用的是**同一个模型**。真正的差距在于五个可以写在索引卡上的概念。2026年3月31日，Anthropic意外将Claude Code的完整源代码发布到了npm registry——51.2万行代码。读完它之后，一切都被证实了：秘密武器不是模型本身，而是**包裹模型的那个东西：Harness（挽具/框架）**。（来源：01-thin-harness-fat-skills-essence.md）

Live repo context（实时仓库上下文）、Prompt caching（提示缓存）、Purpose-built tools（专用工具）、Context bloat minimization（上下文膨胀最小化）、Structured session memory（结构化会话内存）、Parallel sub-agents（并行子代理）——这些都不是让模型更聪明，而是**在正确的时间给模型正确的上下文，同时不把它淹没在噪音中**。这才是唯一重要的问题。而答案有一个特定的形状，我们称之为 **Thin Harness, Fat Skills**。

本文将系统讲解这一架构的五大核心定义、三层架构设计、实践落地方法，以及通过GBrain和Karpathy LLM Wiki两个真实案例，帮助团队建立可复利积累的智能体技能体系。

---

## 一、核心概念：五大定义

瓶颈从来不是模型的智能，而是模型是否理解你的schema（数据模式）。模型已经知道如何推理、综合和编写代码，它们失败是因为不了解你的数据。五个定义修复了这个问题。（来源：01-thin-harness-fat-skills-essence.md）

### 定义1：技能文件（Skill File）——教会模型HOW，不是WHAT

技能文件是一个可复用的Markdown过程文档，它教模型**如何做某事**，而不是**做什么**。用户供给具体信息，技能供给处理流程。

**Markdown实际上就是代码。** 技能文件是比刚性源代码更完美的能力封装，因为它用模型已经习惯思考的语言来描述过程、判断和上下文。（来源：01-thin-harness-fat-skills-essence.md）

以`/investigate`技能为例：七个步骤——确定数据集范围、构建时间线、为每个文档写日志、综合、论证正反两面、引用来源。它接受TARGET、QUESTION和DATASET三个参数。同一个技能文件，两次完全不同的调用：一次指向Dr. Sarah Chen和210万封邮件，询问安全科学家是否被噤声；另一次指向Pacific Corporate Services和FEC申报文件，询问壳公司是否在协调捐款。**技能描述判断过程，调用供给世界。**（来源：01-thin-harness-fat-skills-essence.md）

大多数人错过的关键洞察是：**技能文件像一个方法调用（method call）**。它接受参数，你用不同参数调用它。同一个过程根据传入的内容产生完全不同的能力。这不是提示工程，这是软件设计——以Markdown为编程语言，以人类判断为运行时。（来源：01-thin-harness-fat-skills-essence.md）

### 定义2：Harness（挽具/框架）——保持精简

Harness是运行LLM的程序，只做四件事：循环运行模型、读写文件、管理上下文、强制执行安全。这就是"thin"（瘦）的含义。

反面模式是胖Harness配瘦技能：40多个工具定义吃掉一半上下文窗口；上帝工具（God tools）带来2-5秒的MCP往返延迟；REST API包装器把每个端点变成一个工具。3倍token、3倍延迟、3倍失败率。（来源：01-thin-harness-fat-skills-essence.md）

你应该构建的是：一个Playwright CLI，每个浏览器操作100毫秒。对比来看：Chrome MCP需要15秒完成截图+查找+点击+等待+读取；Playwright CLI只需要200毫秒完成截图+断言。**75倍速度差异。**软件不必再珍贵了，构建你恰好需要的东西。（来源：01-thin-harness-fat-skills-essence.md）

### 定义3：Resolver（解析器/路由表）——在正确时间加载正确上下文

Resolver是上下文的路由表。当任务类型X出现时，先加载文档Y。

技能说HOW，Resolver说**WHAT to load WHEN（何时加载什么）**。一个开发者修改了prompt。没有Resolver，他直接发布。有了Resolver，模型先读取`docs/EVALS.md`，上面写着：运行eval套件，比较分数，如果准确率下降超过2%，回滚并调查。开发者不知道eval套件存在，Resolver在关键时刻加载了正确的上下文。（来源：01-thin-harness-fat-skills-essence.md）

Claude Code有一个内置Resolver。每个技能都有一个description字段，模型自动将用户意图匹配到技能描述。你不需要记住`/ship`存在——description就是Resolver。它像Clippy，只是它真的管用。（来源：01-thin-harness-fat-skills-essence.md）

Garry Tan的CLAUDE.md曾经长达20,000行，模型注意力严重退化，Claude Code直接告诉他要删减。解决方案：约200行指针，Resolver在关键时刻加载正确的那一个。（来源：01-thin-harness-fat-skills-essence.md）

在我们的系统中，这映射为**三级缓存层级**：**L1缓存**（每会话加载）：AGENTS.md，约200行指针。**L2缓存**（按需查询）：Skills\\INDEX.md和Axioms\\INDEX.md。**L3缓存**（匹配时加载）：实际的skill文件。（来源：02-lean-harness-fat-skill-pattern.txt）

### 定义4：潜空间 vs 确定性（Latent vs. Deterministic）

系统中的每一步都属于这两者之一。

**潜空间（Latent space）**是智能所在的地方。模型读取、解释、决定。判断、综合、模式识别。**确定性（Deterministic）**是信任所在的地方。相同输入，相同输出，每次如此。SQL、代码、数字。（来源：01-thin-harness-fat-skills-essence.md）

一个LLM可以给8个人安排晚餐座位。让它安排800个人，它会幻觉出一个看起来合理但完全错误的座位图。这是一个**被强迫塞进潜空间的确定性问题**。最糟糕的系统把错误的工作放在了错误的一侧。（来源：01-thin-harness-fat-skills-essence.md）

**Agent决策指南：用Skill还是Code？**（来源：01-thin-harness-fat-skills-essence.md）

| 问题 | 如果YES → Skill | 如果NO → Code |
|------|----------------|--------------|
| Agent需要思考、适应或提问？ | **Skill**（Markdown配方） | Code |
| 相同输入总是产生相同输出？ | Code（CLI命令） | **Skill** |
| 需要对用户环境做判断？ | **Skill** | Code |
| 是查找、列表或状态检查？ | Code | 可能是Skill |
| 行为随对话上下文改变？ | **Skill** | Code |

规则很简单：如果是查找表，用Code；如果Agent需要思考，用Skill。（来源：01-thin-harness-fat-skills-essence.md）

### 定义5：日志化（Diarization）——从50份文档到1页判断

模型读取关于某个主题的所有内容，写出一份结构化档案。读50份文档，产出1页判断。

没有SQL查询能做到这一点，没有RAG流水线能做到这一点。模型必须实际阅读、在脑中持有矛盾、注意到什么在何时改变，然后写出结构化智能。这就是让AI对真正的知识工作有用的东西。（来源：01-thin-harness-fat-skills-essence.md）

一个真实的日志化输出案例：「创始人Maria Santos，公司Contrail，自称'Datadog for AI agents'，**实际在做**的是80%提交在计费模块。她正在构建一个伪装成可观察性的FinOps工具。」这种"说 vs 实际做"的对比，需要同时阅读GitHub提交历史、申请表和顾问访谈记录，并一次性在脑中持有这三者。（来源：01-thin-harness-fat-skills-essence.md）

---

## 二、三层架构与技能体系

### 2.1 三层架构：一个原则，三个层次

**顶层：Fat Skills（厚技能）**——Markdown过程文档，编码判断、流程和领域知识。90%的价值在这里。**中间层：Thin CLI Harness（瘦命令行框架）**——约200行，JSON输入文本输出，默认只读，CLI优先，后续加MCP。**底层：你的应用（Your App）**——QueryDB、ReadDoc、Search、Timeline，确定性的基础。（来源：01-thin-harness-fat-skills-essence.md）

核心原则：**将智能向上推入技能，将执行向下推入确定性工具，保持Harness精简。**（来源：01-thin-harness-fat-skills-essence.md）

### 2.2 技能作为分类体系（Skill-as-Taxonomy）

从学术视角看，Agent Skill可以被形式化定义为一个三元组：**S = (M, R, C)**。其中M是主指令文档（做什么、怎么做），R是辅助资源（代码、模板、参考文档），C是适用条件（何时使用、在哪些场景适用）。Skill解决的是"过程缺口"（Procedural Gap）问题——Tool只指示**能做什么**，Skill则规定**何时使用**、如何一步步执行、失败时怎么办、如何判断任务完成。（来源：05-skill-as-taxonomy.md）

一个有效的技能分类体系应该是多维度的：
- **表示维度**：自然语言指令、可执行代码、策略结构、混合形式
- **功能范围维度**：Web界面、操作系统、软件工程工作流、机器人
- **抽象层次维度**：原子技能 → 功能技能 → 战略技能
- **获取来源维度**：人类编写、轨迹蒸馏、强化学习、自主探索、外部导入
- **检索可见性维度**：仅元数据路由 vs  richer skill body 检查（来源：05-skill-as-taxonomy.md）

### 2.3 技能IP的三条路径

在GBrain系统中，技能的形成遵循三条核心路径，对应**三级缓存架构**：

**第一条路径：AGENTS.md（L1缓存）**——每会话加载，约200行，只包含指针和核心行为定义。这是agent的"肌肉记忆"，定义了读写顺序、信任边界和常见任务模式。（来源：03-harness-elements.md）

**第二条路径：RESOLVER.md + INDEX.md（L2缓存）**——按需查询的索引层。Resolver是技能分发器，告诉agent任何任务应该读取哪个技能。Index.md是全局目录，每页一行摘要+链接+更新日期。模型知道有哪些能力可用，无需加载完整内容。（来源：03-harness-elements.md）

**第三条路径：SKILL.md 文件本身（L3缓存）**——仅在模型匹配用户意图时加载的实际技能文件。每个文件有description字段和触发词，路由是自动的。这是真正的"厚技能"层，90%价值所在。（来源：03-harness-elements.md）

---

## 三、实践方法：从安装到自进化

### 3.1 GBrain安装：30分钟构建一个工作大脑

GBrain是Garry Tan构建的开源AI代理记忆层，一个markdown优先、Postgres支撑的知识系统，摄取会议、邮件、推文和笔记，自动连接类型化知识图谱——**零LLM调用**。生产环境：146,646页、24,585人、5,339公司、66个cron任务。BrainBench基准上达**P@5 49.1%和R@5 97.9%**，比禁用图谱层高出**+31.4个P@5百分点**。（来源：07-gbrain-install-handbook.md）

安装流程被设计为AI代理可执行的形式，核心9步：
1. 安装：`bun install -g github:garrytan/gbrain`
2. 配置API Keys
3. 创建Brain：`gbrain init`（PGLite，零配置）
4. 导入和索引Markdown文件
5. 连接知识图谱
6. 加载技能包（43个技能+RESOLVER.md）
7. 配置身份
8. 设置定时任务
9. 验证（来源：07-gbrain-install-handbook.md）

### 3.2 Markdown作为代码：技能的四种形态

技能文件同时是四种事物：**人类可读的文档**、**代理的实现规范**、**分发系统的软件包**、**最终能力的源代码**。四个产物压缩成一个。这就是为什么这与之前的所有包管理器都不同。（来源：02-lean-harness-fat-skill-pattern.txt）

一个优秀的技能配方包含五个部分：**架构**（组件图、数据流）、**路由逻辑**（决策树、领域知识）、**集成点**（外部系统连接方式）、**判断调用**（何时做什么决策）、**失败模式**（什么会出错及如何处理）。（来源：02-lean-harness-fat-skill-pattern.txt）

以语音代理技能为例，它是一个工作规范，Claude Opus 4.6可以阅读并实现：架构图告诉它组件，路由表告诉它逻辑，安全模型告诉它约束。代理读取后构建Twilio集成、WebSocket服务器——全部根据用户现有基础设施量身定制。（来源：02-lean-harness-fat-skill-pattern.txt）

这一切现在才可能，因为两个条件已满足：**上下文窗口达百万token**（同时持有完整配方+环境+约束），**模型跨过了判断阈值**（能理解LinkedIn抓取和情报档案的区别）。（来源：02-lean-harness-fat-skill-pattern.txt）

### 3.3 自进化技能：skillopt与/improve循环

技能文件可以重写自己。这就是**自进化技能**的核心机制。

在YC Startup School案例中，事件结束后，`/improve`技能读取NPS调查，对"OK"响应（不是差评，是中等评价）进行日志化，提取模式，然后提出新规则并写回匹配的技能：「当参会者说'AI基础设施'但创业公司80%+是计费代码时→分类为FinTech，不是AI Infra」。这些规则被写回技能文件，下次运行自动使用。7月活动：12%"OK"评分。下次活动：4%。**技能文件学会了"OK"实际意味着什么。**（来源：01-thin-harness-fat-skills-essence.md）

GBrain的`gbrain skillopt`命令将SKILL.md视为**可训练参数**。生成初始基准测试（`--bootstrap-from-skill`），强化判断标准，然后观察优化器提出编辑并只保留那些可测量得分更高的改动。约20分钟，约1美元API调用费用。（来源：07-gbrain-install-handbook.md）

这个模式适用于每个领域：检索→阅读→日志化→计数→综合。然后：调查→调查→日志化→重写技能。它到处适用。这就是**复利系统**——构建一次，永远运行。（来源：01-thin-harness-fat-skills-essence.md）

---

## 四、两大知识架构的碰撞：GBrain vs Karpathy LLM Wiki

### 4.1 Karpathy LLM Wiki：知识的编译器

Andrej Karpathy在2026年4月发布了一个GitHub gist，描述了一个简单但强大的模式：你的个人笔记和文档，以结构化Markdown组织，可以成为LLM能够实际推理的知识库。核心洞见：与其在每次查询时从原始文档重新检索（RAG模式），不如在摄取时就将知识编译成结构化的Wiki页面。（来源：09-gbrain-vs-karpathy-llmwiki.md）

LLM Wiki的三个核心操作：**Ingest（摄取）**——将源材料收集到raw/目录并编译到wiki中，产出新的或更新的wiki页面。**Query（查询）**——搜索wiki并用引用回答问题，好的答案可以被归档回wiki作为新页面。**Lint（清理）**——检查索引完整性、链接和wiki健康状况，自动修复+报告问题。（来源：12-karpathy-llm-wiki.md）

LLM Wiki vs RAG的关键区别：（来源：09-gbrain-vs-karpathy-llmwiki.md）

| 维度 | 传统RAG | LLM Wiki |
|------|---------|----------|
| 综合何时发生 | 查询时 | 摄取时 |
| 知识状态 | 无状态——每次查询重建 | 持久——复利产物 |
| 交叉引用 | 隐式（嵌入相似度） | 显式（Markdown页面间链接） |
| 矛盾处理 | 无——冲突随机浮现 | 主动——agent在摄取时标记冲突 |
| 所需基础设施 | 向量DB+嵌入模型+检索流水线 | Markdown文件夹+LLM代理 |

Karpathy的架构也是三层：**raw/**（不可变源材料）、**wiki/**（LLM维护的编译知识页面）、**SKILL.md**（模式层，定义结构和工作流规则）。核心理念："LLM写和维护wiki；人类阅读和提问。""Wiki是一个持久、复利的产物。"（来源：12-karpathy-llm-wiki.md）

### 4.2 GBrain：自连接的记忆层

GBrain在Karpathy模式基础上增加了关键的一层：**自连接知识图谱**。每次页面写入都会提取实体引用并创建类型化边（`attended`、`works_at`、`invested_in`、`founded`、`advises`）——**零LLM调用**。问"谁在Acme AI工作？"或"Bob本季度投资了什么？"——向量搜索单独做不到的答案。（来源：07-gbrain-install-handbook.md）

GBrain的混合搜索（向量+BM25+RRF+ZeroEntropy重排序）在BrainBench上达到**P@5 49.1% / R@5 97.9%**，比其图谱禁用变体高出**+31.4个P@5百分点**。合成层给出实际答案——不是"这里有10个提到你查询的块"，而是带有引用和明确标注大脑还不知道什么的综合分析。**差距分析是改变你使用大脑方式的部分。**（来源：07-gbrain-install-handbook.md）

### 4.3 关键差异：何时使用哪个

两者不是竞争关系，而是**不同抽象层次的互补工具**。Karpathy的LLM Wiki是知识的**编译器**——将原始源材料编译成持久的、相互链接的Markdown文件，适合个人/团队知识库和研究。GBrain是记忆的**运行时**——给AI代理一个持久的、自维护的记忆层，带有类型化知识图谱和混合搜索，适合作为代理的"第二大脑"。（来源：09-gbrain-vs-karpathy-llmwiki.md）

Karpathy模式的限制在于上下文窗口：wiki超过约200文件时，大多数代理无法容纳完整图谱。修复方案是index.md主索引，列出每页+一行摘要，容量可扩展到300+页面。（来源：18-llm-wiki-enterprise-boundary.md）

GBrain通过**检索反射（Retrieval Reflex）**解决了这个问题：零LLM的上下文组装，每轮自动提取候选实体、解析为指针、注入Live Context块。系统在每轮自动推送正确上下文。（来源：08-gbrain-cc-hermes-memory.md）

---

## 五、总结与行动指南

### 5.1 核心要点回顾

Thin Harness, Fat Skills不是一组提示技巧，而是一种**软件架构哲学**。五大定义构成了这个架构的基石：

1. **Skill File**是可复用的Markdown过程文档，像方法调用一样接受参数，同一个过程产生不同能力
2. **Harness**保持精简（~200行），只做运行模型、读写文件、管理上下文、强制执行安全四件事
3. **Resolver**是上下文路由表，在正确时间加载正确文档，从20,000行缩减到200行指针
4. **Latent vs Deterministic**区分智能所在（模型判断）和信任所在（相同输入相同输出）
5. **Diarization**让模型从50份文档中提取1页结构化判断，这是真正知识工作的价值所在

三层架构——**Fat Skills在上、Thin Harness在中、确定性应用在底**——将90%的价值推入可分发、可进化、可复用的Markdown技能文件中。（来源：01-thin-harness-fat-skills-essence.md）

### 5.2 团队落地清单

**第一周：建立基础Harness**
- 安装Claude Code或等效AI编程代理
- 创建项目的CLAUDE.md（约200行指针，不是百科全书）
- 建立项目级settings.json，配置权限allow/deny列表
- 设置tmux多面板工作流（左面板Claude Code，右面板编辑+shell）

**第二周：编写前5个Skill**
- 识别团队最高频的重复工作流（代码审查、部署、数据迁移等）
- 为每个工作流编写SKILL.md，包含：架构图、路由逻辑、判断调用、失败模式
- 在RESOLVER.md中注册技能，确保description字段能自动匹配用户意图
- 遵循Agent决策指南：需要思考用Skill，相同输入相同输出用Code

**第三周：连接记忆层**
- 部署GBrain作为团队共享记忆（`gbrain init --pglite` + `claude mcp add gbrain -- gbrain serve`）
- 导入现有Markdown笔记和文档
- 运行知识图谱连接：`gbrain extract links --source db`
- 配置每日dream cycle定时任务（`gbrain dream`）

**第四周：建立进化循环**
- 为关键技能建立eval基准（`gbrain skillopt --bootstrap-from-skill`）
- 设置/improve技能，从用户反馈和运行日志中提取模式
- 实施"不做一次性工作"规则：任何会发生两次的事必须编码为Skill
- 每周运行`gbrain doctor`健康检查和`gbrain skillopt`优化（来源：07-gbrain-install-handbook.md）

### 5.3 最后的话

Garry Tan说过一条被2500人收藏的规则：「你不允许做一次性工作。如果我让你做某事，而它是那种会再次发生的事，你必须：第一次在3到10个项目上手动执行，给我看输出，如果我批准，将其编码为技能文件。如果它应该自动运行，放到cron上。测试标准：如果我必须向你要两次某样东西，你就失败了。」（来源：01-thin-harness-fat-skills-essence.md）

每一个你编写的技能都是**永久升级**。它从不退化，从不遗忘，它在你睡觉时凌晨3点运行。当下一个模型发布时，每个技能立即变得更好——因为潜空间步骤中的判断改善了，而确定性步骤保持完美可靠。这就是如何获得Yegge的10倍到100倍生产力：**不是更聪明的模型，而是Fat Skills、Thin Harness，以及将一切编码为技能的纪律。**（来源：01-thin-harness-fat-skills-essence.md）

系统会复利。构建一次，永远运行。

---

**参考来源索引**

| 来源文件名 | 核心内容 |
|-----------|---------|
| 01-thin-harness-fat-skills-essence.md | 五大定义、三层架构、YC案例、Agent决策指南 |
| 02-lean-harness-fat-skill-pattern.txt | Markdown作为代码、技能分发机制、配方结构 |
| 03-harness-elements.md | Harness组成要素、三级缓存架构 |
| 04-skill-ip-three-paths.md | 技能IP化的三条路径（AGENTS/RESOLVER/SKILL） |
| 05-skill-as-taxonomy.md | 技能分类学、形式化定义S=(M,R,C)、多维分类 |
| 07-gbrain-install-handbook.md | GBrain安装9步、混合搜索指标、知识图谱 |
| 08-gbrain-cc-hermes-memory.md | Claude Code/Hermes记忆层集成、确定性上下文引擎 |
| 09-gbrain-vs-karpathy-llmwiki.md | GBrain与Karpathy LLM Wiki对比分析 |
| 12-karpathy-llm-wiki.md | Karpathy LLM Wiki三操作（Ingest/Query/Lint） |
| 13-karpathy-kb-scheme.md | Karpathy知识库模式三层架构（raw/wiki/schema） |
| 15-karpathy-self-improving.md | 自进化技能机制、/improve循环 |
| 18-llm-wiki-enterprise-boundary.md | LLM Wiki企业级边界、规模限制与修复 |
| 21-kb-more-slower-dumber.md | 知识库"更慢更笨"原则、上下文最小化 |
