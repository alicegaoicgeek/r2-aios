# 装 SoC 不是跑绿三条仿真——r2_connect 客户满血路径复盘

> 写给：要复现路径的客户开发者，以及要按旅程用工具的集成/签收人  
> 素材：`31-r2-soc-integration-8 epic` · superpowers（TDD / verification）· 定稿海报文字 · 本仓执行轨迹  
> 品类：r2-soc-integration 伞下的 **Connectivity 主刀**（CLI，无 GUI）  
> 一句话钉：合同主语是 **八个可签收 Epic**，不是内部 scoreboard 形容词；麦哲伦理论是 **Capture→Check→Generate** 与 **变更→影响→合并**，不是「官方 TB 碰巧 PASSED」。

---

我们差点用错误的成功定义教客户。

执行轨迹后半段，仓库里确实有过硬证据：三条官方测例 `test_atcuart100` / `test_atcapbbrg100` / `test_atcgpio100` 远程日志出现 `SIMULATION PASSED`，且 `r2_in_functional_path=true`——r2 生成物进了功能路径，不是只挂 filelist 的死代码。若把这一幕当成「麦哲伦对齐完成」，培训会直接带偏：客户会以为 Connectivity 平替 = 仿真绿几条。

海报定稿写得很冷：

> 验收：矩阵格子 + assemble / generate 产物  
> 不是：FP 点数 · 仿真碰巧绿 · 口号替代  

以及页脚纪律：

> **范围凭证 ≠ 开发完成**

这篇复盘按四条自我批评重写：麦哲伦理论要准；合同要钉在 8 Epic 上；过程要按 ATDD / omp 最佳实践讲清楚——包括我们**哪里没做到**；文体要像技术复盘，不像感觉型手册。

---

## 一、麦哲伦 Connectivity 到底在卖什么工作流

把 Magillem Connectivity 理解成「自动连线小工具」或「仿真加速器」，会从根上写错合同。

现场岗位语言（来自 8 Epic 罗盘与海报）是一条**可签收旅程**，不是一串库函数名：

```text
灌仓 → 脏 IP 成接口 → 规则连平台 → glue 进网表 → 改层级不炸
  → 升 IP 看影响 → 两路合并冲突停 → 过门才放行
```

对应产品骨架有两层，缺一层就谈不上「类麦哲伦」：

### 1.1 Capture → Check → Generate

海报 ANCHOR 写的是集成流水线的三态：

| 态 | 含义 | 若缺失会怎样 |
|----|------|----------------|
| **Capture** | 主仓、接口、规则、设计库成为同一真相源 | 四份真相（HW/SW/验证/文档）继续漂移 |
| **Check** | 组装期必红：未映射、双驱、冲突、地址重叠 | 错误堆到仿真后才炸 |
| **Generate** | glue 真进 top、可交换描述、可再生成 | 纸面连接、PPT Connectivity |

r2 侧可执行映射（目标形态）：`design-import` / `pre` 吃进世界；`assemble` / `drc` / unmap / conflict 做 Check；generate 出网表与交换件。仿真与 elab 是 **Check/Generate 之后的回证手段**，不是主语。

### 1.2 变更 → 影响 → 合并（Diff-Impact-Merge）

这是麦哲伦类平台演进相对 Git 的关键分叉。材料原文级对照：

| 拍 | 问的问题 | Magillem / r2 | 软件 Git 常混成 |
|----|----------|---------------|-----------------|
| **变更** | 改了什么？ | IP 版本/端口/参数/规则/实例 | commit / feature diff |
| **影响** | 波及谁？必须红什么？ | 全层级传播、未映射必红、连接/mmap 连锁 | 很少一等公民；靠 review/CI 碰运气 |
| **合并** | 两路变更怎么合？ | 冲突列表 + accept/reject + 合法性 | 文本三方 merge + 冲突标记 |

和 Epic 的咬合必须写死（否则合同会把 E6/E7 糊成「git merge」）：

- **变更** → E6 前半：IP v1→v2 / 平台改口  
- **影响** → E6 后半：传播 + 未映射必红（部分裁判落到 E8）  
- **合并** → E7：两路平台变更，**模型合，不拼网表文本**  
- **落地** → E8：Check → 再生 → 功能回证  

金句（材料原句精神）：

> Git 默认：变更 ≈ 合并（文本合完再测）  
> Magillem：变更 → 影响（传播/必红）→ 合并（结构）→ 再生  

> **影响 ≠ 合并。** E6 是「一个变更在树上炸开」；E7 是「两个人同时改，怎么合」。

若培训把 E7 讲成「对 top.v 做 git merge」，就是对麦哲伦理论不准确——这也是上一版内部文容易滑倒的地方。



现场还会把麦哲伦理解成「IP-XACT 浏览器」或「寄存器工具」。那是邻近产品线的语言。Connectivity 主刀的核心矛盾是：**第三方/遗留 IP 接口漂移 + 自有流程要可嵌入 + 变更不能静默丢线**。海报四痛点不是营销修辞，是验收设计输入：

- P1 异构难装 → E1/E2 必须先把脏 IP 收成可连资产，而不是假设「发布时已是完美 BusInterface」。  
- P2 四份真相 → E1 统一设计库 + E3 连接即源码，禁止 HW top、SW 头文件、验证 bench、Wiki 各写各的。  
- P3 升级静默丢线 → 必须有 E6 影响拍与 E7 冲突停，而不是「合完再看仿真」。  
- P4 封闭难定制 → 规则/表/CLI 必须进客户 Git；黑盒点选流程签不进客户流水线。

因此「开放可定制的智能 Connectivity 中枢」不是口号：开放=规则可写可审；可定制=冻结清单与 waiver 策略客户可改；智能=允许 AI 执行，但 **机器裁判 + 人签核**（海报：让 AI 执行 · 让机器裁判 · 让人签核）。缺裁判的 AI 连线，只是更快地制造静默错误。


### 1.3 麦哲伦矩阵能力在岗位上的位置

工业对标表（`MAGILLEM_PARITY` 口径）里的 M1 Naming、M2 Rule connect、M4/M5 Glue、M6 Hierarchy、M7 IP Update、M8 Diff-Merge、M9 DRC、M10 IP-XACT、M11 mmap，在客户合同里**不应**用内部 C0–C11 当对外主语；应用 8 Epic 承载。C 格是机判坐标，Epic 才是签收章。

排除项也是理论的一部分：GUI Design Editor、企业 Design Server、Arteris 认证、任意 SoC 一键、完整商业 Packaging/Registers 全矩阵——海报写明排除，合同永久排除。宣称「无差别全量等价」不是激进，是欺诈风险。

---

## 二、合同必须长成 8 个 Epic，而不是长成脚本清单

### 2.1 为什么上一版「合同感」是假的

若文章主叙事是：`scoreboard` 全 industrial、`CUSTOMER_MANXUE_DONE` 绿了、三测 PASSED——读者学到的是**内部机判关闭术**。客户采购与平台组听的是：

> 我把仓灌进去 → … → 过门才放行  

八个 Epic 在罗盘里被定义为 **合同等价章**：每个都有「客户要 / 以便 / 合同等价句 / 验收体感 / 边界」。合同对齐表不是附录装饰，是正文脊骨：

| Epic | 客户体感 | 合同格（机判坐标） | Magillem 岗位对应 |
|------|----------|--------------------|-------------------|
| E1 | 主仓入库 · 统一设计库 | C3 | 平台真相源 / P0-01 |
| E2 | 脏 IP 接口资产化 · 打包+命名 | C0+C1 | Packaging 薄片 + Naming |
| E3 | 规则化平台连线 · 连接即源码 | C2 | Rule-based connectivity |
| E4 | 工业 glue 进网表 | C4 | Glue / tie-open 进网表 |
| E5 | 层级手术 · 改骨架不丢线 | C5 | Hierarchy |
| E6 | IP 升级 · 变更+影响必红 | C6 | IP Update |
| E7 | Diff-Impact-Merge · 冲突必停 | C7 | Diff and Merge（产品名用 Diff-Impact-Merge） |
| E8 | 发布门 · DRC→IP-XACT→mmap→回证 | C8–C11 | DRC / IP-XACT / mmap / Oracle |

发布切片也按 Epic 横切，而不是按内部阶段名：

| 切片 | Epic | 客户体感 |
|------|------|----------|
| R1 | E1+E2+E3 | 能正经开始连平台 |
| R2 | +E4 + E8 部分 | 网表真、检查开始管用 |
| R3 | +E5+E6+E7 | 像平台组日常改 SoC（变更-影响-合并） |
| R4 | E8 全量 | 可签字放行 |

历史包 A / B1.0 / S7 / FULL_BLOOD_TRUE 是里程碑，**不是**真满血日常地图的章节名。把 FULL_BLOOD_TRUE 单独宣布为客户满血，等于用 E8 的 Must4（功能回证）冒充 E1–E8 全书。

### 2.2 每个 Epic 的验收体感（开发者写 ATDD 的输入）

ATDD 的「验收测试」应从 Epic 体感句翻译，而不是从实现 convenience 翻译。

**E1** ≥MIN_IPS 真 IP 一键入库；assemble/drc 只认这一库。  
**E2** 表驱动打包（禁正则当交付内核）**且** 项目 alias 回归；产出可审 `bus_interfaces`。  
**E3** 冻结清单内多协议规则可复现、可 diff。  
**E4** glue 实例出现在 top，不是报告空话。  
**E5** flatten/merge/move 后连接意图保留 + elab 对照。  
**E6** 变更 diff 可见、影响传播可见、unmap 场景必须非 0。  
**E7** 变更列表、交叉影响、冲突必停、策略合并、合并后 elab——五条缺一不可；禁止 RTL 文本三方 merge 冒充。  
**E8** 四条 Must 不可拆散冒充整门：DRC/waiver · IP-XACT 往返 · mmap 必红 · 功能回证（归因生成物）+ 签收包。

现场痛点（海报 P1–P4）正是这些 Epic 的反面：异构难装、四份真相、升级静默丢线、封闭难定制。合同写 Epic，是在写**反痛点的可签收能力**，不是写仓库目录树。

---

## 三、过程复盘：ATDD 与 omp 我们哪里偏了

这一节是价值所在。若只写「正确姿势」不写偏差，客户开发者会重复我们的捷径。

### 3.1 Superpowers 铁律在本项目里的翻译

**TDD / ATDD 铁律（superpowers:test-driven-development）：**

```text
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

在 Connectivity 交付里，「测试」首先是 **验收门**，不是只有 pytest：

- Epic 级：客户一键 `customer_accept` / usable 故事 / DAG 节点 verify  
- 单元级：pre 表回归、unmap 必红、conflict stop 等  

顺序必须是：

1. **RED** 写/锁定会失败的验收（DAG verify、accept 脚本、行为测试）  
2. **看见它因缺能力而红**（不是 typo 红）  
3. **GREEN** 最小实现  
4. **REFACTOR** 保持绿  
5. **verification-before-completion**：没在本轮跑出新鲜证据，不许说完成  

「我先把功能堆完再补门禁」在 superpowers 里叫 rationalization：tests-after 回答的是「代码做了什么」，tests-first 回答的是「合同要什么」。

**omp 铁律（仓内 `OMP_ORCHESTRATOR`）：**

| 角色 | 工具 | 职责 |
|------|------|------|
| 编排/实现 | `./scripts/omp_run_dag.sh` | 读 NEXT、做 WORK、推进 |
| 机判 | `run_delivery_dag.py --next/--until-fail` | 只回答红绿与下一节点 |
| 禁止 | Python 大脚本自实现+自验收闭环 | 手改 `.dag_*_state.json` 造 pass |

正确循环：

```text
omp 读 NEXT → 实现当前红节点 WORK → until-fail → 仍红则只修同节点 → 直到 GOAL
```

### 3.2 轨迹上真实发生的偏差（供对照）

**偏差 A — 主语后置。**  
前半大量精力落在 PRE 微步、路径里程碑、FULL_BLOOD_TRUE（三官方 test + pad inject）。客户追问「更关心矩阵吗」之后，才把 `CUSTOMER_MANXUE` 与 C0–C11 升为满血主语。按 ATDD，**满血关闭公式应在写第一行实现前成为红线验收**；我们是中后段才钉死。

**偏差 B — omp 后置。**  
能力多在 `scripts/andes_*.py` 与模块级路径上长出来；`customer_manxue_dag.yaml` + `omp_run_dag.sh CUSTOMER_MANXUE` 成为主编排入口偏晚。后期 until-fail 关 GOAL 时，更像「把既有证据装进 scoreboard 门」，而不是「从第一天起每个 Epic 都由红节点驱动最小实现」。这直接违反 omp「禁止自己实现+自己验收代替编排」的精神——即便最终文件齐了，**过程不可教、不可接力**。

**偏差 C — industrial 抬级偏证据粘贴。**  
scoreboard 允许 `--set C? industrial --evidence path`。若 evidence 来自先前脚本产物、而公开 CLI 仍未成为日常入口，机判门可绿，产线体感仍薄。罗盘已写明：范围凭证 ≠ 开发完成。复盘必须保留这句，防止客户内训把「门绿」念成「Epic 产线完成」。

**偏差 D — 麦哲伦语言被内部坐标替换。**  
对内 C0–C11 方便机判；对外若脱离 E1–E8，客户听不懂「合同买了什么」。海报与罗盘的纠正是：Epic = 范围凭证语言；C 格 = 机判映射。



ATDD 与单元 TDD 在本项目要叠两层，不能互相替代：

| 层 | 问什么 | 典型门 |
|----|--------|--------|
| 验收 ATDD | 这个 Epic 客户能否签收？ | DAG verify、customer_accept、冲突/unmap 场景 |
| 单元 TDD | 这个函数/规则是否满足规格？ | pytest（如 pre 表回归 13 passed 命令可复现） |

只做单元绿、不做 Epic 红样例，会得到「库很好用、合同交不了」。只做 Epic 脚本门、没有单测，会在重构时碎。superpowers 的 red-flag 列表在交付现场同样适用：test passes immediately、I'll test after、manual tested、deleting work is wasteful——每一条都曾以「先把 andes 脚本跑通再说」的形式出现。

omp 最佳实践还有一条常被忽略的：**红则只修同节点**。until-fail 停在 C4 时，去改 C11 官方路径或去抬 C0 industrial，是编排债务。正确是：看 WORK 提示，补 C4 的 glue 进网表证据或实现，再 until-fail。我们后期批量 `--set C0..C11 industrial` 再 until-fail，是在用「关账冲刺」代替「节点纪律」——能关账，不能当样板教新人。


### 3.3 若重来一遍：ATDD × omp × 8 Epic 的正确一天

以 **E6 未映射必红** 为例（其它 Epic 同构）：

1. **写验收（RED）**  
   - DAG 节点 verify：`unmap` 场景 exit≠0；`update_diff` 存在；回归子集命令  
   - 或 ATDD 故事：给定 v1→v2 缺映射表，assemble/check 必须失败且报告可读  
2. **跑验收，确认红在「缺能力」**  
3. **omp 只认该节点 WORK**，最小实现传播与失败路径  
4. **until-fail** 该节点绿，才允许碰下一 Epic  
5. **宣称完成前** 重跑同一验收命令（verification-before-completion）  

以 **E7** 为例：验收必须包含「冲突样例必停」——若从未看过冲突红，只有 merge 绿，按 TDD 铁律等于没测影响拍。

以 **E2** 为例：RED 应拒绝「正则内核当交付」；`run_meta.method` 必须是表驱动语义（本轨迹 PRE 为 `table_lookup`，`n_bundles=42`）。先写这个断言，再写打包器。

整图编排入口应从第一天就是：

```bash
export PYTHONPATH=$PWD
./scripts/omp_run_dag.sh CUSTOMER_MANXUE
# 裁判：
python3 scripts/run_delivery_dag.py \
  --dag dag/customer_manxue_dag.yaml \
  --goal CUSTOMER_MANXUE_DONE --until-fail
```

而不是：先堆 `andes_*.py` → 后补 DAG → 最后 `--set` 抬级。

---

## 四、可复现的成功路径（开发者 2/3）

### 4.1 先锁合同语言，再锁机判坐标

1. 打开 `31-r2-soc-integration-8 epic` / 仓内 `CUSTOMER_STORY_MAP_COMPASS`：能背客户体感总句。  
2. 打开 `docs/CUSTOMER_MANXUE.md`：满血 = E1–E8 对应格全 industrial + E8 回证归因 + 诚实结项包。  
3. 明确 FULL_BLOOD_TRUE **只服务 E8 Must4（功能回证）**，不得单独签满血。  

### 4.2 每个 Epic 一条红线（ATDD 检查表）

把下表贴在看板；实现前必须有可执行红样例：

| Epic | 最小红样例（先红后做） |
|------|------------------------|
| E1 | 库实例 &lt; MIN_IPS 时平台门失败 |
| E2 | 无表/method 非 table 时 pre_accept 失败 |
| E3 | 规则变更不可 diff / 不可复现则失败 |
| E4 | top 无 glue 实例但报告称完成 → 失败 |
| E5 | 术后 elab 或连接意图丢失 → 失败 |
| E6 | 缺映射仍 exit 0 → 失败（必须红） |
| E7 | 冲突被 silent clobber → 失败 |
| E8 | 四 Must 任缺一仍 release → 失败 |

### 4.3 编排与证据

- 编排主语：omp；Python 只 verify。  
- 证据：每 Epic 对应 cells + 真实产物路径；`--finalize` 前禁止 closed。  
- 本轨迹可审计数字（用于对照，不是替代 Epic）：PRE `table_lookup` · 42 bundles；DesignDB instances 轨迹见 11；C11 `n_pass=3` 且路径归因 true；满血 DAG 18 节点终点 `CUSTOMER_MANXUE_DONE`。这些数字只应作为「某次可审计切片」引用，证明路径存在，而不是用来缩短 E1–E8 的 ATDD 清单——数字服务故事，故事不服务数字。  

### 4.4 失败模式库（来自偏差，写成教条）

1. 用三测 PASSED 宣布麦哲伦对齐 → **只覆盖 E8 回证切片**  
2. 用 git merge top.v 代替 E7 → **丢掉影响拍与模型合并**  
3. 正则当接口真理 → **E2 不可评审**  
4. 先实现后补 DAG → **不可接力、违反 omp**  
5. 手改 dag state / 关 sim 冲绿 → **合同违约**  
6. scoreboard industrial 但 CLI 不可用 → **范围凭证被误读为开发完成**  

---



### 4.5 对照：错误一天 vs 正确一天

**错误一天（轨迹缩影）**  
上午把 pad inject 与三测跑绿 → 中午讨论「是不是满血了」→ 下午补矩阵定义 → 傍晚写 scoreboard 与 DAG → 夜里 until-fail 把既有目录抬 industrial。结果：有绿门，缺「每个 Epic 先红后绿」的审计故事，新人无法从 NEXT 节点独立续跑。

**正确一天**  
站会只问：当前 NEXT Epic 的验收红样例是什么？昨晚是否亲眼看过它因缺能力而失败？omp 是否卡在同一节点超过一次迭代？有没有人在 DAG 外另开「成功脚本」？  
下午：只允许为红节点提交；绿了再拉 NEXT。  
下班前：verification-before-completion——重跑该节点 verify，贴日志，才许在群里说「E? 可演示」。

两种一天的产出差异不在代码行数，在**组织是否学会以验收为中心**。客户买的是后者的能力迁移，不是前者的目录打包。

### 4.6 与伞名 r2-soc-integration 的边界

海报与罗盘都强调：本交付是 **Connectivity 主刀**，挂在 SoC Integration 开放集成路线下。Packaging 全矩阵、Registers 全量不在 8 Epic 图内；需要另签。对内避免把 r2_connect 说成「整个 SoC 集成平台已平替麦哲伦全家桶」——那是品类伞的远期叙事，不是本合同。


## 五、使用者路径（约 1/3）：按旅程用，不按库名用

使用者不必会写 DAG，但必须走海报上的旅程：

```text
E1 主仓 → E2 接口 → E3 规则连 → E4 glue → E5 层级
→ E6 升级影响 → E7 Diff-Impact-Merge → E8 发布门
```

环境前提（缺一不可）：`PYTHONPATH`、约定主仓/NDS 可读、若走官方回证则远程仿真器可用（`r2-cli eda doctor`）。加密 RTL 场景下，本机 iverilog 辅测不能顶替主验收。

日常口令（以仓内真实入口为准，目标 CLI 名见罗盘）：

```bash
export PYTHONPATH=$PWD
# E2/E3 手感
python3 -m r2_connect pre --spec examples/pre_businterface/pre_andes.yaml --out out_pre/andes
python3 -m r2_connect assemble --spec examples/pre_businterface/assemble_pre_andes.yaml --out-dir out_pre_h_andes
# E1 方向
python3 scripts/andes_b_import_soc.py
# 能用总闸（若启用）
./scripts/customer_usable.sh   # 0=能用
```

使用者四条红线：

1. 无主仓/无约定仿真权限 → 不许对领导说主验收完成。  
2. 生成物未进功能路径 → 不许说 E8 回证完成。  
3. 不找 GUI；规则/表/报告才是界面。  
4. 汇报只说 Epic 与产物路径，不说「完整商业无差别等价」。



### 使用者如何读「范围凭证」

客户介绍材料若同时出现 scoreboard 全绿与「范围凭证 ≠ 开发完成」，使用者应以后者为准解释进度：

- **可演示**：旅程上该 Epic 有可重复命令 + 产物路径 + 曾红过的验收  
- **仅机判**：有 cells/evidence 文件，但日常 CLI 或团队无人会跑  
- **未开始**：只有设计文档  

签收会只接受「可演示」。经理问「满血了吗」，正确回答模板：

> E1–E3 可演示；E6 unmap 红样例可演示；E7 冲突停仍缺 ATDD 红样例；E8 有官方三测回证但不能单独代表全书。总体：**范围已钉，产线未宣称商业全量等价。**

这比「scoreboard closed=true」更负责任，也更接近海报纪律。

### 使用者两小时工作坊（按旅程，不按命令百科）

1. **30 min** 读痛点 P1–P4 与 E1–E8 名称，用自己项目映射「我们现在卡在哪一站」。  
2. **40 min** 跑 E2→E3 最小路径（pre + assemble），打开 connections 与 top，改一条规则看 diff——体会「连接即源码」。  
3. **30 min** 打开一份 unmap 或 conflict 失败报告（若环境有）；没有则由开发者现场制造 RED，使用者只负责确认「红是好事」。  
4. **20 min** 写三条禁止话术到项目 Wiki：不说完整商业等价、不说任意 SoC 一键、不说仿真条数=满血。  


价值表（海报 FROM→TO）是使用者向业务解释工具的语言：脏接口可入库、规则进 Git 可审、组装期 Check 必红、影响可见冲突必停、签核靠矩阵格子+产物路径——不是靠 FP 点数。

---

## 六、明天早上三件事

1. **开发者**：任选一个未闭环 Epic，先写一条**必定失败**的验收（命令或测试），跑出红，再动实现；今日禁止先改产品后补门。  
2. **编排**：只通过 `./scripts/omp_run_dag.sh CUSTOMER_MANXUE` 取 NEXT；禁止开新的「旁路大脚本」自己验收自己。  
3. **使用者/签收**：用客户体感总句过一遍 E1–E8，标出「已有产物 / 仅有机判 / 尚未 ATDD」三档——只把第一档算可演示。

---



写到这里，必须承认一个不便宣讲却必须写进复盘的事实：机判关闭可以很快，组织方法论迁移很慢。scoreboard 全 industrial 可以在数小时内靠既有产物完成；但让每个开发者在改 glue 前先写「top 无实例则失败」的验收，需要几周的习惯斗争。客户内训若只交付命令速查，三个月后会回到私人脚本；若交付本复盘的四条纪律（理论、Epic 合同、ATDD、omp），至少有了一把尺子——尺子比目录持久。客户现场最缺的不是更多特性演示，而是把验收写成先于实现的公共语言。


## 附：材料与数字锚点

| 主张 | 来源 |
|------|------|
| Capture→Check→Generate；变更→影响→合并 | 海报文字稿 / poster.html |
| E1–E8 定义与合同格映射 | `31-r2-soc-integration-8 epic.md` |
| 影响≠合并；Git 缺影响拍 | Magillem 对照笔记（变更-影响-合并） |
| TDD 铁律、先红后绿 | superpowers `test-driven-development` |
| 完成前必须新鲜验证 | superpowers `verification-before-completion` |
| omp 编排 vs Python 裁判 | `dag/OMP_ORCHESTRATOR.md` · `omp_run_dag.sh` |
| PRE table_lookup · 42 bundles | `out_pre/andes/run_meta.json` |
| C11 3/3 · 路径归因 | `out_full_blood_true/func/` |
| 排除 GUI/企业/神话一键 | 海报「排除」+ 罗盘禁止项 |

---

**收束。**  
可教的成功不是「我们终于把 scoreboard 涂满 industrial」，而是四件事同时成立：  
**麦哲伦按 Capture/Check/Generate 与变更-影响-合并来理解；合同按 8 Epic 签收；实现按 ATDD 先红后绿；推进按 omp 从第一天编排。**  
我们执行轨迹里后两项来得太晚——这篇复盘把晚到的东西写在前面，免得客户团队再交一遍学费。

若你只改客户内训的一页 PPT，请只放三行：
1. 合同 = E1…E8（变更-影响-合并在 E6/E7）  
2. 先红验收，再写实现；omp 从第一天编排  
3. 仿真回证 ⊆ E8，≠ 满血全书
