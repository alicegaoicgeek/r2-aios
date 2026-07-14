我来把这份技术文档整理成规整、易读的文字稿，去除多余的 ASCII 边框和排版符号，保留清晰的 Markdown 结构。

---

# 波形都正常，仿真却死了九天 —— 从 VIP 连线到配置即代码

> 蒸馏自「萌新来啦」模块化验证系列（2021–2026，8 篇公众号长文）  
> 阅读约 45–60 分钟 · 6 个核心方法论 · 面向有 UVM 基础的验证工程师

**主题（一句话）**

面向 SoC 的模块化验证环境：以声明式配置与可替换适配器，把 VIP 集成从「手写连线/生成代码」升级为「配置即装配」。

更偏工程方法学，不是新算法、也不是纯 VIP 协议实现。

---

## 关键词（投稿/检索用）

| 层级 | 关键词 |
|:---|:---|
| 主关键词 | Modular Verification Environment, Configuration-as-Code, VIP Integration, UVM Reuse |
| 架构 | Hexagonal Architecture / Ports & Adapters, Plug-and-Play VIP, Dynamic Component Registry |
| 手段 | Module-wrapped VIP, Macro-based Bus Connectivity, Bind-based Non-intrusive Integration |
| 标准/数据 | IP-XACT (IEEE 1685), Single Source of Truth, Metadata-driven TB Generation |
| 问题域 | SoC Testbench Assembly, VIP Configuration Debug, Cross-hierarchy Scenario Reuse |
| 可选加分 | AI-ready Verification Interfaces（若强调结构化配置面，别喧宾夺主） |

**英文标题可参考：**

- From Wiring to Configuration-as-Code: A Modular VIP Integration Framework for SoC Verification
- Config-as-Code for UVM Environments: Hexagonal Ports, Module-level VIP Packaging, and IP-XACT-driven Assembly

---

## 投 DVCon 哪个板块？

**首选（最贴）**

Verification & Validation / Verification Methodologies & Testbenches  
（有的列表写作 UVM design patterns · reuse strategies · SoC testbenches）

**理由：** 全文核心是 UVM 环境搭建、复用、VIP 集成方法，不是 formal/CDC/覆盖率算法。DVCon 近年也有同类向，例如配置复杂度、IP 级验证环境等。

**次选（有 IP-XACT 实数据时）**

Standards & Interoperability（UVM / SystemVerilog / IP-XACT / 互操作）

**条件：** 论文里要有可复现的 IP-XACT 流水线（端口→Interface、memoryMap→RAL、参数→VIP cfg），并给前后对比数据。否则评审会觉得「口号多于标准落地」。

**可作交叉叙事，不宜当主板块：**

| 板块 | 是否适合 | 说明 |
|:---|:---|:---|
| Design & Modeling | 弱 | 几乎不涉及 RTL/建模创新 |
| Formal / Assertion | 否 | 非主线 |
| Coverage | 否 | 除非专写覆盖自动化 |
| Functional Safety | 否 | 无安全论证 |
| AI/ML in Verification | 仅附录 | 「AI 读配置清单」可作 outlook，当主赛道证据不足 |

---

## 投稿策略建议

1. **主投：** Verification Methodology / SoC Testbench Reuse

2. **副标签勾选：** IP-XACT / Standards（若有落地数据）

3. **故事线压成 DVCon 爱听的三板斧：**
   - **Problem：** 环境搭建占 30%+、复制粘贴、VIP cfg 静默故障
   - **Method：** module 化 VIP + Port/Adapter + 注册表 + 配置即代码（± IP-XACT SSOT）
   - **Result：** 可量化（集成人天、代码重复率、IP 变更重构时间、cfg 类 bug 复发率）

4. **避雷：** 少写「我们提出了 VMF 哲学」；多写 before/after 环境结构图、配置 schema、一个真实协议（I2C/AXI）案例。

5. 若材料偏「踩坑指南」：可先投 Poster；有完整框架 + 数据再冲 Lecture paper。

---

**一句话定位：**

主题 = 声明式、可复用的模块化 VIP/SoC 验证环境方法学  
关键词 = Config-as-Code · Modular VIP · UVM Reuse · Ports/Adapters · IP-XACT  
板块 = 优先 Verification Methodologies / Testbench Reuse，有 XACT 实证再叠 Standards & Interoperability

---

## 冷开场

某天下午，regression 里一个 case timeout 了。你 rerun，开波形：AXI 传输全部正常结束。你翻 sim.log：VIP 没有 warning，也没有 error。你改了一点时序，错误消失；换个 seed，它又回来。

九个工作日之后，凶手被揪出来——不是 DUT，不是协议理解错了，而是 system 级配置在地址 overlap 时把 transaction 永久 block：既不发出，也不丢弃。VIP 认为自己完全正确，所以它不报错。

如果你觉得这只是「Synopsys AMBA 的八卦」，那你可能错过了整条方法学演进的起点：在复杂 SoC 验证里，环境不是背景，环境是系统；配置不是边角，配置是第一类公民。

从连线宏，到六边形解耦，再到「配置即代码」，作者用五年把同一句话写深——工程师应该写场景，而不是写连线。

这篇文档不是八篇文章的摘要拼接。它按一条认知弧线重排：先让你在「干净的失败」里建立敬畏，再给你物理积木与逻辑边界，然后把冲突推到「焊死的用例与散落的生命周期」，在「配置即代码」处翻转范式，最后用 IP-XACT 把工业化落地，并提醒你——自动化之后，第一节的 cfg 仍能杀人。

---

## 当「干净」变成陷阱

默认排障路径几乎写进肌肉记忆：看 log → 看波形 → 怀疑 DUT。这条路径在**静默故障**上会系统性失效。商业 VIP 的「正确」不只活在协议检查器里，还活在 system / port / transaction 三级配置的语义里——它们可以合法改变 driver 行为、仲裁与阻塞、interface 如何下发。VIP 按配置工作，于是无 error；波形上已发出的传输可以全部好看，仿真却在等一个永远不会发生的恢复。

更狡猾的是「假随机」：任何与时序相关的小改动都会让错误消失，于是团队开始讨论 timing、seed、仿真器版本，唯独不讨论**哪个 system 参数在多 master 共享地址时被触发**。作者自己也在 port_configuration 长表里耗掉几十个小时——那是错误搜索空间。真正推进发生在他改变实验单位：不再问「哪个 port 字段」，而问「把拓扑拆开之后，故障是否还在」。

因此第一条方法论不是「学更多协议」，而是**配置第一公民**：

1. **先对齐 DUT 能力与 VIP 行为 cfg**（DUT 不支持写数据超前，就别让 VIP 随机到 data_before_addr 一类握手，否则 wready/awvalid 互锁是配置制造的合法死锁）；
2. **先怀疑 system 级语义，再深挖 port 长表**（组合爆炸时，用拆 system、缩拓扑做隔离实验，而不是在 configuration 迷宫里盲翻）；
3. **把踩过的坑固化进公共 package**，禁止同一坑九天两遍。

作者在第二周周五把 6 master + 4 slave 从「一个 system」拆开时，才让那个 overlap 配置暴露在余光里。当晚九点 case pass。它还顺便解释了 same-addr case 里传输为何异常稀疏——不是 bus 真的那么闲，是 pending 被悄悄掐死。成果进了公共 amba package——这比「我懂 AXI」更可交付。

旁边还有一条常被当作「协议题」的配置题：common_clock_mode 用 system cfg 统一下发 interface 时钟模式，而不是用 interface parameter 制造一堆不可互换的类型。细节不同，原则相同——**可变属性进 runtime cfg，才能和统一配置级联**。

> 「对 log 分析一番发现没有任何问题，vip 也没有报奇怪的 warning 或者 error，波形上发的所有 axi 传输也都正常结束。……当多 port 地址出现 overlap，该配置就会生效……被 block 的传输……既不扔也不发。」
> —— 萌新来啦，文14

**你会在这些时刻用到它：** 偶发 timeout 且 VIP 沉默；写通道死锁读通道正常；same-addr 压力下传输异常稀疏。

**你会不用它的时候也要记住：** VIP 已明确 protocol violation 时，别用「先查 cfg」逃避 DUT bug；配置优先只服务静默类故障。

至于「加密难懂不如自研全协议 VIP」——作者亲历过：有商业 VIP 后自研「分分钟被放弃」；可作学习，不可当交付策略。

**现在就做：** 下一次 timeout，先写一句判定——是否「timeout + 无 VIP error + 波形看似正常」？若是，画出 system/port/transaction 三级 cfg 地图，做一次拓扑隔离对比 run，再决定是否沉进 DUT。

---

## 物理层：宏与 Module

物理层还没谈。配置决定「行为对不对」，但你首先得把 VIP 接对、接全、接成可复用的零件。很多人在 cfg 迷宫里受伤之后，反应是「我要把 top 写得更仔细」——仔细手写一百根 AXI 线，只会把错误从行为层换到连接层。

AXI/ACE 信号成片，同一组线可以是 master、slave、monitor，不需要时还要 tie0；IP 一升版清单还变。厂商也给 connect 模块，作者仍觉得「总不是那么方便」——因为真正缺的不是又一个黑盒，而是**团队可读、可改、可按角色复用**的连接规范。手写 assign 的真实成本不是打字，是**角色 × 方向 × 完整性**的组合爆炸。

作者的答案分两层：

**宏连接按角色，不按信号名。** 任意端口落入四角色之一：master / slave / monitor / 不接。宏的价值不是少敲键盘，而是完整性约束——一类角色对应一组必连信号；disable 显式跳过；define/undef 让同总线多端口切换定义而不复制粘贴整段。Code review 可以问一个硬问题：「这个角色的必连集合是否闭合？」而不是「这行 assign 有没有打错」。

**VIP module 化，用 bind 寄生。** 把 VIP、virtualcpu、三态处理封进 SV module，对外只露 clk/rst/总线；bind 到 DUT 层次，不改 DUT 源码，却共享时钟复位域。基础 configuration 随 module 注入；新约束走注入/DOM，而不是凿开内核。搭环境变成：架构图 → 例化积木 → 宏互联 → 声明增量约束。文10 把这套叫做「快速却不简单、可复用却不复杂」——快来自积木，不简单来自规范，可复用来自边界，不复杂来自增量约束不进内核。

> 「使用宏进行分类连接可以起到比较强的复用效果，且能保证信号连接的完整性，对……master、slave、monitor、不接四种情况都可以有很好的兼容性。」
> —— 萌新来啦，文15

文16 的 Mvirtuali2c 是同一思想的落地：内部装 VIP 与 virtualcpu，外部 bind 到 DUT.i2c_scl/sda。virtualcpu 在这里不是「再模拟一颗 CPU」的炫技，而是让 C 路径与 SV 路径尽早对齐，好把一部分 SoC 工作前移到 IP 阶段。GPIO 两根线不必上四角色宏——过度设计也是债。

更重要的是：连线正确之后，配置仍能静默杀你——上一节与这一节并行，不能互相替代。

**现在就做：** 给当前 DUT 每张总线口填角色表（M/S/Mon/Off），再决定要不要动宏；至少把一个 VIP 收到 Mvirtual_* 边界里，禁止 top 穿透内部路径。

---

## 连上了，却焊死了

积木能搭起来，不等于用例能活下去。你已经能在一周内挂上两路 AXI master 和一个 monitor——然后采购换成另一家 VIP，或者同一套功能要从 IP bench 抬到 SoC bench。如果你的 300 个 sequence 几乎都要改，问题不在供应商，而在于**场景写进了适配器的肚子里**。

软件世界管这叫六边形 / 端口与适配器。作者做的贡献不是再讲一遍 DDD 教科书，而是给出 IC 验证四元映射，并坚持：**最贵的资产是验证意图，不是某次 env 的 hierarchy 字符串**。

| 概念 | 映射 | 稳定性 |
|:---|:---|:---|
| 核心 | 验证场景（要验证什么） | 应最稳定 |
| 外围 | VIP、物理接口、虚实 CPU | 常变 |
| Port | 事务方法契约（read_data/write_data） | 需共识 |
| Adapter | Port → 具体 VIP/BFM/总线 | 可替换 |

换协议、换 VIP、换层次——**只换 Adapter，不改场景**。Port 上禁止出现 VIP 类型名和 virtual interface；没有真实 VIP 时，用 Mock Adapter 先把场景本身测通。配套的是组织解耦：env 与 test 解耦，case 与 UVM 解耦，写 case 的人与做环境的人解耦——文10 把它写成多人协作与 IP→子系统→SoC 复用的前提。

作者留言里有一句近乎方法论总纲：「软件体系是个巨大的宝库……ic 要映射到软件体系」——前提是思想一致、结构一致，而不是只借几个类名。

> 「核心业务逻辑……就是你的验证场景……专注于预期行为和验收标准，而不关心具体如何驱动或监测 DUT。……端口……用方法定义交互，而非具体的信号时序。……适配器……转换抽象的端口调用为具体 VIP 或 BFM 能理解的激励。」
> —— 萌新来啦，文11

模块级 BFM、SoC 级 APB 访问同一组寄存器：场景只写「配置并检查」；两套 Adapter 切换即可。

三人三月、单协议一次性项目不必先上完整六边形——初始开销与共识成本是真实的。六边形也不解决物理连线，那是上一节的 module/宏；它解决的是**意图层会不会被手段层绑票**。

**现在就做：** 挑一条现有 sequence，标出所有「点名 VIP 路径/类型」的语句；为它草拟 5–15 个 Port 方法；至少做一个 Mock Adapter 让场景能空跑。

---

## 散落的生命周期：VMF

场景契约有了，组件仍可能在 module 的 initial 里各自 new——并行出生，不受 test_top 统一调度。环境「起来了」，phase、reset、查找路径却像一地零件。作者把这种不可治理状态，用框架语言收成 **VMF（Verification Modularization Framework）** 四组件：

1. **接口 API 标准化** — Interface Adapter、动态约束注入，场景层与实现层分离；
2. **VIP 动态注册** — 组件入库、统一生命周期、正则/规则检索（文16 的 `RepositoryGetByRegrexSF(".*i2c.*sequencer")` 是同一思想的代码现身）；
3. **统一配置接口** — DOM 级联：cfg_update_event → signal_update_event，避免改一处漏三处（注意：这里的 DOM 不是浏览器模型，而是作者体系里的配置传播机制）；
4. **结构化数据 / 统一 API** — 事务粒度交互；SV/UVM/C case 走同一调用面。

**目标句很硬：** 组件像 module 一样例化；集成方好用，IP 方规范。

工程上最小改动往往是：把 `tb.env.i2c_agent.sequencer` 换成注册表查询，失败则 fatal。

注意：UVM factory 管类型创建，不等于动态注册——它不自动给你统一生命周期和按能力检索。两三个固定组件的玩具环境不必上完整 VMF，可只采用注册查找子集。注册表若无命名规范，正则匹配到错误组件，会从一种混乱换成另一种——**约束要伴随规范**。

> 「我们提出了 VIP 动态注册方案……实现组件的 plug-and-play 式集成，并统一生命周期。……可以正则表达式的检索、获取与使用。」
> —— 萌新来啦，文9

到这里，冲突面已经清楚：一边是焊死的场景与散落的生命周期，一边是 Port 契约与注册库。你已经有了排障敬畏、物理积木、场景边界、组件治理。缺的是把「系统如何被搭起来」的知识，从人脑和注释里搬出去——不是再雇一个人专职「会搭环境」，而是让搭环境本身变成可执行结构。

---

## 别再生成一堆代码

验证环境搭建吃掉项目 30% 以上时间时，行业常见解药是脚本：生成 env、agent、connect。生成器很性感：一次按钮，二十个 agent 文件落盘，git 里 agenta_1 到 agenta_20 整齐排列。作者说：别。你要的不是更多源码，而是**配置即代码**——不是 yaml 文件本身，而是一种架构哲学：把构建知识固化在框架里，描述「要什么」，框架完成「如何实现」。

**对照一张表就够：**

| | 代码生成 | 配置即代码 |
|:---|:---|:---|
| 产出 | 一次性 .sv | 可复用、可自省的结构 |
| 变更 | 重生成 + diff 地狱 | 改声明，框架重装配 |
| 知识在哪 | 生成器 + 散落注释 | 配置类 / 注册表 / 能力清单 |
| AI 接口 | 让 AI 写整棵 env | 让 AI 只填结构化配置 |

文16 的 I2C 例子：Map 类里一行 `RegisterAddrRangeF`，使用者只需知道地址范围；不必知道 sequencer 完整路径、桥接细节、寄存器访问协议。框架用回调与注册表完成装配——还记得 VMF 的注册库吗？没有它，「使用者不必知道路径」只是口号。还记得 module 积木吗？没有标准化组件，声明装配无处落脚。还记得六边形吗？场景继续走 Port，环境侧用声明配置装配 Adapter 背后的零件——两边合拢。还记得开篇的 timeout 吗？声明式世界并不废除 cfg 语义；它只是让「环境构建」不再依赖某位老师傅脑子里的三行特殊 get。

> 「『配置即代码』不是简单的配置文件，而是一种架构哲学：将系统构建知识固化在框架中，而非散落在每次手写代码的随机性里。……我们不生成一次性代码，而是构建可复用、可自省的工程结构。」
> —— 萌新来啦，文16

作者注里的那句，值得单独挂在墙上：

> 「通过约束创造自由——看似严格的框架限制，反而解放了工程师的创造力，让他们专注于真正的验证挑战而非环境搭建。」

角色变迁写得很直：从代码编写者到**系统配置者**。向「验证操作系统」演进的方向——注册表、依赖管理、能力协商、运行时自省——是同一逻辑的延长线：给 AI 和自动化的不是「随便写 SV 的许可证」，而是结构化操作面与可校验配置。量化收益（集成人天→小时、重复率下降、新人上手缩短）应作方向性证据——测量协议未公开——但机制链条是自洽的。

**小心两种假冒：**
- 把「Python dump 全套 SV」叫做配置即代码；
- 把商业 VIP 的行为 cfg 与环境装配配置揉成一个大文件。

前者是债务换皮；后者让你在排障时失去第一公民的焦点——那是建场第一节的事，不是这一节的同义词。

**现在就做：** 在现有 test/env 标出至少三处硬编码路径或注释依赖；为一个真实组件写最小声明（地址/能力，尽量无 hierarchy 字符串）；删掉一处手动 get，改为注册 + Initialize。若你正准备 check-in 二十份生成出来的 env，先停一秒：这是配置，还是债务换皮？

---

## 知道了，然后怎么工业化

声明式世界若没有与设计侧同源的数据，仍会在 IP 升版时崩盘：端口加两根，DATA_WIDTH 64→128，Perl 解析挂掉，RAL 是上周手改的，VIP 位宽写死在 top。你刚学会的「配置即代码」会变成「配置即猜测」——因为声明所依据的真相有三份，且互不一致。

作者把 **IP-XACT（IEEE 1685）** 从「reggen 的输入」抬成验证侧**单一数据源（SSOT）**，覆盖三块：

| 痛点 | 从 XACT 流出 |
|:---|:---|
| 第三方端口 | Interface、绑定、断言端口、连接检查 |
| 寄存器黑洞 | RAL、C 头、CSR 序列、文档 |
| VIP 集成脆弱 | 连接、vif 路径、参数注入与位宽自适应 |

**变更协议只有一条：** 换 XACT → 重跑生成 → 同步更新。禁止长期手维第二份端口表。只做 reggen 只拿到约三分之一；战略是端口 + 寄存器 + VIP 连接闭环。生成物应尽量少手改，否则第二次流水线即失效。

作者举例 Xilinx 连线 GUI 也吃 XACT——说明这不是验证自嗨，而是芯片集成的通用元数据层。没有 XACT 且设计侧产不出时，不要伪造 SSOT——硬解析 RTL 可能是次优但唯一路径。XACT 过期仍当真相，生成物与 RTL 静默不一致，比手写更危险。

> 「IP-XACT 不仅是一种 IP 描述格式，更是验证自动化的基础设施。通过将其作为单一数据源……IP 升级后验证环境分钟级重构。」
> —— 萌新来啦，文12

**这里回调开篇：** 自动化不取消对行为 cfg 的敬畏。构建时元数据对齐了，运行时 system 级 overlap 仍能让你再死九天。配置第一公民与配置即代码，一个守运行，一个守构建——收束时两线并在手里。宏与 module 则是生成物落地的物理壳；六边形保证重生 Interface 之后场景不必重写。整条弧线第一次合拢。

**现在就做：** 盘点端口表 / RAL / 软件头 / VIP 参数各从哪来；选一个 IP 打通一条生成链；把一处硬编码位宽改为读生成物或 XACT 参数；做一次假想升版演练，列出仍须手改的文件——清单越短越好。

---

## 陷阱清单

1. **静默卡死** — 波形正常、VIP 无错、trans 被 block 既不发也不扔。信号：timeout 飘、consume 未发出、改时序就「好」。机制：system 级 cfg 语义 + 错误默认排查路径。

2. **行为 cfg 与 DUT 不对齐** — 如 data_before_addr 制造写通道互锁。信号：仅写路径死锁。

3. **手写总线连线** — 四角色组合爆炸，漏线很晚才爆。

4. **场景焊死 VIP** — 换商/换层次=重写用例；Mock 无法并行。

5. **initial 并行 new + 路径硬编码** — 生命周期无主，hierarchy 一变全挂。

6. **生成一次性 env** — 把复制粘贴自动化，债务换皮；AI 直接写整棵环境更难校验。

7. **假 SSOT** — XACT 过期或只跑 reggen，三份真相仍在。

每一条陷阱都对应前面某一节的「现在就做」：你不是在收集恐吓故事，而是在给自己的环境做差分诊断。

---

## 作者的局限（打的折扣）

- 效率数字（30% 时间、90% 错误下降等）缺公开测法，宜作案例不宜当 KPI 承诺。
- 「virtualcpu 可行则 real 可行」忽略 real CPU 的 cache/中断/OS 语义差。
- IP-XACT 全链路依赖脚本与供应商文件质量；产业里「只有 reggen」仍常见；评论区也有人泼冷水，作者承认推动不易。
- DOM/完整框架未开源（作者自述），读者常需自建子集——学的是结构，不是拷贝仓库。
- 最强反对：三人三月小项目，复制粘贴 + 官方 connect 可能更快——这是局部最优，不是银弹。方法学的正确性，不等于每个项目阶段的优先级。

---

## 如果只带走三句话

1. **波形干净不等于配置无辜** —— 静默故障，先审 cfg。
2. **场景写意图，Adapter 写手段；组件进注册表，装配靠声明** —— 换 VIP 不该换验收标准。
3. **描述要什么，别生成一堆怎么做** —— 配置是可执行的设计意图；XACT 尽量当与设计同源的真相。

---

## Monday Morning

明天上班，不要先「规划重构」，不要先画一张完美 VMF 架构图。做这三件最小的事：

1. **打开最近一次诡异 timeout 或不稳定 case**，用一张便签写判定：是否静默故障？若是，列出 system 级可疑 cfg（地址 overlap / outstanding / data_before_addr / clock mode），安排一次「缩拓扑」对比仿真。

2. **在代码库搜三处 `tb.` 深层 get 或注释写着的 sequencer 路径**，标成债；挑一处改成注册名/规则查找（即使注册表很土）。

3. **开一个半页设计备忘**：当前有没有 XACT？RAL/端口/VIP 参数是否同源？若否，本周只推动「一个 IP 的一条生成链」，不谈大而全平台。

**可选第四步：** 把上述三件事的结果丢进团队群，只问一个问题——「我们下一个要消灭的，是静默 cfg、硬编码路径，还是三份真相？」让优先级从口号变成队列。

做完这些，你已经同时站在了排障现场、声明式立场、和工业化入口——不必等「完整 VMF」装好才开始。工程师的自由，往往来自愿意先接受那一点约束。

**若你只能推进一件事：** 先让下一次静默 timeout 不再靠「感觉」收场——那一件事，就够把整篇文章的弧线钉进真实项目里。

---

## 关键术语速查

| 术语 | 含义 | 和你想的不一样在哪 |
|:---|:---|:---|
| 配置第一公民 | 运行/排障时 cfg 语义优先 | ≠ 边角调参 |
| 配置即代码 | 构建知识的声明式可执行结构 | ≠ 代码生成；≠ 普通配置文件 |
| module 化 VIP | SV module 物理积木 + bind | ≠ 仅 class 封装 |
| 宏连接 | 四角色完整性模板 | ≠ 少打字 |
| Port / Adapter | 场景契约 / 可替换实现 | ≠ 场景绑死 VIP API |
| VMF | 接口·注册·配置·数据四组件 | ≠ 空泛模块化 |
| DOM（作者义） | cfg→signal 事件级联 | ≠ 浏览器 DOM |
| IP-XACT SSOT | 端口/RAL/VIP 连接同源 | ≠ 只用 reggen |

完整词典见 GLOSSARY.md。模块分镜与检验记录见各子目录 MODULE.md / test-results.md；大纲见 COURSE_OUTLINE.md。

> 流水线：cangjie-doc · slug: mengxin-vmf-config-as-code · 阶段 0–5 完成

---