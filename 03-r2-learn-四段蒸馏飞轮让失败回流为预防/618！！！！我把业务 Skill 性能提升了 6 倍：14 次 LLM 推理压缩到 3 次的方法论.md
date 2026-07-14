https://www.kimi.com/chat/19ed8097-b652-81aa-8000-094bffd13d6c?chat_enter_method=home
# 我把业务 Skill 性能提升了 6 倍：14 次 LLM 推理压到 2 次的蒸馏实战

原创 AI纪元说 AI 纪元说

 _2026年6月6日 13:56_ _湖北_

上周一个同事拿着他的日报 skill 来问我：跑一次要 2 分钟，token 一次烧十几块还能接受，但最难受的是每次执行链路不一样——同样的 query，今天调 4 个工具，明天调 7 个，今天给完整数据，明天少了 TR 评审节。团队里没人敢拿它做对外汇报。

  

我看了下他的实现：标准 ReAct，每步让 LLM 决定下一步。我说这不是模型问题，也不是 prompt 问题，是推理范式选错了。

这就是业务 Skill 在生产里栽跟头的典型场景——慢、贵、飘。下面是怎么把这种 skill 改造的又快又稳的实战记录。

一、业务 Skill 的三大病灶：同一个根因

B 端用 Agent 做 skill 化最常见的 3 个吐槽，你大概率全中过：

| 病灶     | 具体症状                    | 业务后果                 |
| ------ | ----------------------- | -------------------- |
| 性能差    | 跑一次 1-3 分钟，用户等到失去耐心     | 没法做交互式工具，只能跑 batch   |
| Token贵 | 单次调用消耗几十 K token，每月账单失控 | 推不动规模化使用，账单比人的工资还高.. |
| 执行不稳定  | 同一 query 每次链路不同，结果不稳定   | 不能做合规/审计/重放，没法对外     |

  

这 3 个症状看起来是 3 个问题，根因只有一个：你让 LLM 每步都自由发挥。具体到机制层面：

- 性能差，因为每个工具结果回来都要走一轮 LLM 推理才出下一步指令——串行 thinking 累加
    

- Token 贵，因为 ReAct 模式把整个对话历史塞回 prompt，14 轮下来 token 几何级增长
    

- 执行不稳定，因为 plan 不固化，同一 query 在 LLM 决策点上可能选不同分支——这就是"看天吃饭"
    

  

这三件事的共同根因是 ReAct（Thought→Action→Observation 循环）——通用 Agent 的标准范式。Claude Code、Openclaw、Manus 全是 ReAct，所以很多人把 skill 默认照着 ReAct 写。但业务 skill 90% 不该用 ReAct。理由后面展开，先看具体案例。

二、案例：一个跑得慢、不确定的项目日报 Skill

这个慢/贵/飘的典型样本：一个跑 121 秒、每次链路都不同的项目日报 skill。我手头有个 skill 叫 `project-daily-report`，业务背景是：

输入：研发项目代号（可多选，例如 A、B 两个项目）

输出：每日项目日报，含 5 大块——项目概览、DI 指标快照、高优问题（Blocker/Critical）、TR 评审节点、例会风险与建议

  

要拿到这些数据，skill 得调内部业务 CLI 6 类命令：

|命令类型|用途|
|---|---|
|`bi-today-hw`|硬件 DI 指标|
|`bi-today-sw`|软件 DI 指标（含 open / close / pending）|
|`bi-today-mfg`|制造 DI 指标|
|`bi-problems`|Blocker / Critical 问题列表|
|`review-list`|TR 评审节点|
|`journey-report`|例会状态 + 下一节点|

  

每个命令对每个项目要单独调一次。2 个项目就是 12 次底层调用。原版 ReAct 实测（同事报的数）：

- wall-clock：121 秒（subagent 实现，单 LLM 主导调度）
    

- LLM 推理轮次：14
    

- 工具调用次数：14
    

- 同 query 跑两次，链路差异：第一次先查 DI 再查问题，第二次先查问题再查 TR——链路顺序、最终段落数量都不一样
    

  

关于本文三个基准数：后文会出现 3 个 wall-clock 基准——193s 是更早的多轮人工 session（人 + LLM 互动跑通的原始链路）；121s 是同事把它收敛成单 subagent 实现后的稳定基线；30s 是蒸馏后的 ReWOO 实现。本文核心对比是 121s → 30s（×4）和 193s → 30s（×6.4），分别对应"已收敛的 LLM 主导实现"和"未收敛的人机混合实现"两种对照基线。

  

数据保真度也是个问题：偶尔某项目的 TR 评审节点漏报，因为 LLM 觉得"另一项目数据已够"就停了。

三、诊断：3 个痛点的根因都指向 ReAct

3 个痛点指向同一根因：ReAct 在每个工具调用之间都夹了一轮 LLM thinking。把执行轨迹画出来一目了然：

```
[Query] → LLM(thinking) → [Tool1] → LLM(thinking) → [Tool2] → ... → [TooN] → LLM(回答)
         ↑               ↑                ↑
         每一步都串行    历史全塞回 prompt    每个决策点都可能漂
```

  

|痛点|ReAct 机制层面的来源|
|---|---|
|性能差|每个 Action 之间夹 1 轮 LLM thinking（5-8s）→ 14 轮叠加 80-100s|
|Token 飙|每轮 LLM 调用都把全部历史 Observation 塞回 → token 滚雪球|
|执行飘|LLM 在决策点（"接下来查什么"）每次自由发挥，无固定 DAG|

  

根因一句话：ReAct 的灵活性是优点也是病灶——通用 Agent（Claude Code、Cursor）需要灵活，因为任务不可预测；但业务 skill 流程是固化的，灵活反而是负担。到这里答案已经呼之欲出：把"灵活但飘"的 ReAct 换成"固定但稳"的执行范式。这就是 ReWOO（Reasoning WithOut Observation）。

四、改造：从 ReAct 蒸馏成 ReWOO 三段流水线

ReWOO 的核心机制：一次性规划完整步骤，再批量执行，把 N 次 LLM 推理压到 2 次。

|阶段|LLM 调用|干什么|
|---|---|---|
|Planner|1×LLM|从 query 抽出槽位（slot），如 `{projects: "A,B"}`|
|Worker|0 LLM|`run.js` 读 plan.yaml，按 DAG 拓扑序跑命令，并行扇出|
|Solver|1×LLM|拿结果数据渲染最终日报|

  

关键设计是 plan.yaml——把"该调什么命令、参数怎么填、依赖谁"全部固化成 YAML：

```
steps:
  - id: E1
    command: bi-today-hw
    params: { projects: "{{projects}}" }
    fan_out: per_project   # 项目维度内层并行

  - id: E2
    command: bi-today-sw
    params: { projects: "{{projects}}" }
    fan_out: per_project

  # ... E3-E6 同结构（DI / 问题 / TR / 例会）

# 6 个 step 全独立，run.js 一次性 Promise.all 6 个外层
# 每个 step 内部对项目再 Promise.all 内层
# 2 项目 × 6 类 = 12 进程同飞
```

  

`run.js` 是固定的编排器——拓扑排序 + 并行 spawn + JSON 拼装，约 200 行 Node.js，所有蒸馏出来的 skill 共享一份。Planner Prompt 退化成纯抽槽位（不需要 LLM 判断业务逻辑）：

```
你的任务是从 query 抽出 projects 槽位，输出 JSON。
- 直接命中：query 中显式提到的项目代号
- 单项目：只填一个
- 缺失：标记 <MISSING:projects> 反问用户
输出：{"projects": "<代号列表>"}
```

  

Solver Prompt 拿到结果后只做"按模板渲染"——没有决策，只有展示：

```
你拿到结果数据：
{ "结果": { "E1": HW_DI, "E2": SW_DI, ..., "E6": meeting }, ... }
按 7 段结构（项目概览/DI/问题/TR/例会/风险/行动）逐项目渲染
失败 step 在报告里显式提示，不要静默吞掉
```

  

蒸馏后整个 skill 的 LLM 调用从 14 次降到 2 次，且 2 次 LLM 干的活都是"读取 + 格式化"，没有任何"决策"。

4.1 一个真实踩坑：spawn ENOENT

第一轮跑通的时候直接报错：`spawn bus-cli ENOENT`。排查发现：内部 CLI 是 shell 脚本包装（如 `~/.local/bin/xxx-cli` 或 `npm` 全局 bin 下的 `.sh`/`.ps1`），Node `child_process.spawn` 默认不会通过 PATH 解析非 ELF 可执行的脚本文件。修法：spawn options 必须加 `shell: true`，让登录 shell（bash / pwsh）来解析：

```
spawn(cmd, args, { shell: true, ...otherOpts })
```

  

第二轮跑通，再加 `-f json` 让 CLI 输出结构化 JSON（默认是表格）。这种坑只有真跑过才知道——纯 LLM 写的 run.js 骨架不会自带 `shell: true`，也不知道某些 CLI 默认 table 输出。蒸馏不是写 prompt，是工程。

五、效果实测：6.4× 加速 + 13/13 事实保真

核心数据对比：

  

|指标|原 session（ReAct）|LLM 主导 subagent|ReWOO 化|
|---|---|---|---|
|wall-clock|193 秒|121 秒|30 秒|
|LLM 推理轮次|~14|14|2|
|工具调用|—|14|2|
|加速倍数（vs ReWOO 30s）|6.4× 慢|4.0× 慢|1×|

  

Token 账（同样 query，同样输出长度）：

|维度|ReAct|ReWOO|节省|
|---|---|---|---|
|LLM 调用次数|14|2|7×|
|单次平均 token（含历史塞回）|4-8K（雪球）|1.5-3K|—|
|总 token 估算|60-100K|3-6K|~10-30×|

  

执行链路稳定性：跑 5 次同 query，原 ReAct 出现 3 次链路差异（不同工具调用顺序、有时漏 1 个命令）；蒸馏后 5 次完全一致——因为 plan.yaml 是固定 DAG，没有决策点。

数据保真度：跑完抽样核对 13 个关键字段（2 项目 × 项目代号 / TR ID / Blocker ID / Critical ID / 处理人），13/13 与原始 ReAct session 逐字一致。蒸馏没偷工减料——Worker 阶段没 LLM，不存在"模型截断/总结"。

加速来源拆解：

|耗时构成|LLM 主导|ReWOO|
|---|---|---|
|LLM thinking|14 轮，~80-100s|2 轮，~15-25s|
|工具执行（含网络/RTT/渲染）|12 次串行，~30-40s|12 进程并行，~10-15s|

  

核心收益不是"工具变快了"，是"消除了 LLM 在每个工具调用之间的分析-决策循环"——把决策固化到 plan.yaml 里，run.js 不需要 thinking token 也能并行 spawn 12 个进程。

六、什么样的 skill 该蒸馏？什么不该？

不是所有 skill 都适合蒸馏。我踩过一个反例：把"单步 LLM 处理"的 skill（如 word-stats 类纯计算）强行 ReWOO 化反而变慢——原本 1 次 LLM 调用变成 2 次 LLM + 4 次进程 spawn，开销大于收益。适合蒸馏的 skill，满足下面任一条：

- 流程固化型：业务 SOP 已跑多年、步骤可枚举（日报/周报/审计/对账）
    

- 结果确定型：业务方要"每次跑都一样"（合规、报表、监控告警汇总）
    

- 多步系统调用型：要串起 ≥3 个内部系统/CLI/API 才能产出结果
    

  

不适合蒸馏的 3 类反例：

- 单步 LLM 处理（蒸馏成 2 步反而慢）
    

- 步骤数 1-2 且无并行机会（无收益）
    

- 中间需要 LLM 做语义判断、内容生成、自由对话（这是 Plan-and-Execute 场景，不是 ReWOO）
    

  

落到具体业务 skill：

|业务 Skill 类型|是否适合蒸馏|加速预估|
|---|---|---|
|项目/产品日报、周报、月报|✅ 强适用|5-10×|
|客户/订单 360 视图聚合|✅ 强适用|4-8×|
|监控告警根因汇总|✅ 适用|3-6×|
|合规审计报告生成|✅ 强适用|5-10×|
|智能客服自由对话|❌ 不适用|走 ReAct|
|代码 review / 调试助手|❌ 不适用|走 ReAct|
|单步翻译 / 摘要|❌ 不适用|直接 LLM 一次调用|

  

怎么 30 秒判断你的 skill 该不该蒸馏？ 跑 3 次同 query，看 3 个信号：工具调用次数 ≥ 5？每次链路不同？总耗时 > 30s？3 个全中，强烈建议蒸馏。

七、写在最后：3 条判断 + 一个反直觉的本质

3 条可执行判断：

1. 业务 skill 的"慢/贵/飘"3 个问题，根因都是 ReAct 范式选错了——不是模型问题，不是 prompt 问题，先验范式
    

2. 看 3 个数：工具调用次数 ≥ 5、每次链路不同、总耗时 > 30s——3 全中就该蒸馏

3. 蒸馏不是写 prompt，是工程——plan.yaml + run.js + 真跑 + 数据保真核对，每一步都不能偷懒

  

反直觉的本质：这件事真正的价值不是"6 倍加速"，是蒸馏把决策权从运行时迁移到了设计时。ReAct 把"下一步调什么、参数填什么、什么时候停"全部交给运行时的 LLM——灵活，但不可预测。ReWOO 把这些决策提前固化到 plan.yaml——失去了运行时的随机应变，换来了可重放、可审计、可并行。LLM 越是被允许在运行时决策，业务越是失去可预测性。

B 端工程师真正的能力升级，不是更会写 prompt、更会调模型，而是学会判断哪些决策必须固化、哪些必须保留给 LLM。

下一篇会展开讲：怎么让 AI 自己看历史对话反向蒸馏出 plan——传统 Skill 还是人写的，下一步是 AI 蒸馏业务和用户。这套范式正在微软等 AI 行业头部公司内部探索落地（参考 Microsoft Copilot Studio 的 agent flow 设计），方向已清晰。

  

如果大家对蒸馏感兴趣，可以看这篇：[Karpathy 的 LLM Wiki 模式——会自我进化的知识库](https://mp.weixin.qq.com/s?__biz=MzYzODg5NjU2OA==&mid=2247483718&idx=1&sn=7fcc80e0332dcef57634f64fb8df02fb&scene=21#wechat_redirect)

  

感谢阅读。

觉得有用可以点个**点赞 + 在看**，转发给有需要的朋友。

关注公众号，后台回复 **【rewoo】** 即可获取REWOO 蒸馏Skill。

有任何问题或想看的内容，欢迎在评论区留言，我会一一回复

  

skill · 目录

上一篇顶级Agent Skill 和普通 Skill 的差距，就在这 10 行 description 里

阅读 408

​

[](javacript:;)

![](https://mmbiz.qpic.cn/mmbiz_png/Mv4t2tdr3hib0vZNcd8HffkF3NM1n2FTsiaCJf68BhJOWgu7pKOzEicmkeMKf5RkCaJ4eTz0Lt3JXSibNffJtBwOhNc0IpX1jic7x2vW8y2XgsyQ/300?wx_fmt=png&wxfrom=18)

AI 纪元说

关注

11

47

9

2

![](https://wx.qlogo.cn/mmopen/DhduwiaBa7ldeC7iaxnDNYgbWRTDcKnfp1YAQY68saxzDibMU507aFHhiaqxfeQEAVkK2iaOKojfPDwtZSRcDBZYU0MN70yUm3JEM/96)

复制搜一搜

复制搜一搜

暂无评论