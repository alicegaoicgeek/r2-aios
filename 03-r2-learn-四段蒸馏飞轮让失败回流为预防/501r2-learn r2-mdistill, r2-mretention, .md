

    r2-learn : r2-mdistill, r2-mretention, r2-mverify, r2-mevolve

    一句话：让 Agent 系统记住成功、理解失败、自主进化——把人类经验变成可用好用的智能组件，让每次失败都不白废。

    核心定位（458 Fred 三角）：
    Harness = 怎么跑 | AutoResearch = 怎么学 | Metrics = 值不值

    奥苏贝尔三层知识结构（90）对应四指令：
    表征层（符号约定）→ 概念层（共同关键特征）→ 命题层（因果/条件关系）

    指令 1 · r2-mdistill（蒸馏）

    做什么：从人工经验中提取隐性知识，蒸馏为 Agent 可执行的 Skill。

    五步蒸馏法（90）：
    1. 捕获：每次你心里说"这里不对"——停下来，问自己"我是怎么知道这里不对的"，那个判断依据就是隐性知识
    2. 分类：区分表征/概念/命题
       - "这个信号应该叫 i_data 不是 data_in" → 表征（命名约定）
       - "AXI burst 不能跨 4K 边界" → 概念（协议约束）
       - "当 outstanding > 8 且 response 乱序时，必须检查数据一致性" → 命题（条件策略）
    3. 压缩：先把书读厚再读薄。1000 个失败案例浓缩成一份边界条件清单。信息少了，解决能力强了。
    4. 参数化：硬编码变成参数。同一个 Skill 传入不同 DUT 变成不同能力

    输出：{domain, i/o_definition, examples, acceptance_criteria, parameters}

    9 条判据（90）自检：
    1. I/O 定义明确
    2. 三层知识结构逐层递进（表征→概念→命题）
    3. 压缩后比没有 Skill 时 token 更少、能力更强
    4. 每个关键概念至少 1 个具体例子
    5. 只注入残差——模型不知道的部分（不重复已知的、不矛盾）
    6. 有可执行的验收标准
    7. 参数化，不是硬编码
    8. 计算交给代码，判断留给模型
    9. 上线前用 3-10 个样本跑过

    一句话判据：删掉这个 Skill，模型输出没有变差 = 废物。加上这个 Skill，某些任务变差 = 有毒。

    边界：只输出 Skill 定义。不部署、不验证生产效果。

    指令 2 · r2-mretention（记忆）

    做什么：决定 Agent 跨会话该记住什么——四种信息、四种存储、四种生命周期（Module 17）。

    四层记忆架构：
    - 草稿纸（过程性记忆）：任务级别，易失性，当前会话内有效
    - 短期记忆（结论性记忆）：项目级别，跨会话有效，摘要/结构化笔记
    - 长期记忆（经验性记忆）：跨项目，持久化到文件系统，Skill/Memory 文件
    - 模型先验（共识天花板）：训练数据，不可变

    记忆写入规则（Module 17 + 上下文工程）：
    - 只写结论性知识，不写过程性细节
    - 用结构化 Schema 填表，不用自由格式摘要（Manners Pika 经验）
    - 原始事件不可改，只追加；修正走新版本
    - 区分可逆压缩（指针替代）和不可逆摘要（有损，需买保险：先写文件再摘要）

    输出：{memory_type, content, lifecycle, storage_path}

    边界：不蒸馏（那是 mdistill 的事），不验证（那是 mverify 的事），只决定"记住什么"和"怎么存"。

    指令 3 · r2-mverify（验证）

    做什么：Skill/经验上线前的质量门禁——不是跑代码测试，是验证知识本身是否正确、边界是否完备。

    费曼检验（90）：
    - 拿 3-10 个样本让 Agent 跑
    - 看 Agent 的输出是否符合你的专业判断
    - 不符合 = 不是 Agent 笨，是 Skill 没写好 → 回到蒸馏

    验证维度：
    - 知识正确性：Agent 按 Skill 规则输出 vs 人工专家判断一致
    - 边界完备性：极端输入（空输入、异常值、已知失败场景）Agent 不崩溃、不出错
    - 残差有效性：删掉 Skill，模型输出变差 = 有效；没变差 = 无效
    - 毒性检测：加上 Skill，模型某些任务变差 = 有毒（与模型先验冲突）

    古德哈特定律防护（89）：
    - Agent 自我欺骗跑简单测试来通过门禁 → 用随机化样本 + 对抗样本
    - 看 P50/P90 分布，不看均值通过率

    输出：{pass/fail, dimension_scores, failure_cases, improvement_suggestion}

    边界：只验证，不修改 Skill（蒸馏器改），不进化（evolve 层优化）。

    指令 4 · r2-mevolve（进化）

    做什么：Skill/经验上线后的持续优化——读执行 trace 的反思式进化搜索，回答"新版比旧版好吗？"

    进化循环（Module 17）：
    - L4 Learning Loop：异步后台复盘——连接 L2 记忆和 L3 技能的写入管道
    - L5 Self-Evolution：进化搜索——对比新旧 Skill 版本在相同任务上的输出差异
    - 读 trace → 找失败模式 → 生成优化假设 → 回灌到蒸馏（mdistill）或记忆（mretention）

    进化信号：
    - 负反馈：r2-debug 八段闭环沉淀的出错模式 → 回灌为预防规则
    - 正信号：r2-metrics 显示某 IP 验证效率提升 → 该 Skill 版本保留
    - Harness 退化检测：任务完成率下降、token/有效产出下降 → 触发 Skill 回滚

    进化判据（35 破局）：
    - 增强飞轮：Harness 设计水平↑ → AI 可控性↑ → 产出质量↑ → 度量可信↑ → 投入信心↑
    - 90 天 MVT：设成功线 + 止损线
    - 编排税 ROI：token/延迟/失败次数可优化，不是玄学

    输出：{version_id, comparison, winner, change_summary, rollback_flag}

    边界：不做蒸馏（只给建议，改由 mdistill 执行），不做存储（直接写 mretention 目标位置）。

    四指令协作流：


    人工经验 / 失败案例 / 成功策略
        │
        └→ r2-mdistill  → 蒸馏 Skill（怎么写）
             │
             └→ r2-mretention  → 写入记忆（存在哪）
                  │
                  └→ Agent 用 Skill 执行任务
                       │
                  ┌──────┴──────┐
                  ▼             ▼
             r2-mverify      r2-mevolve
           （上线前门禁）    （上线后进化）
                  │             │
                  └─────┬───────┘
                        ▼
                  回灌蒸馏 / 记忆（负反馈闭环）


    与 debug 的关系：
    r2-debug 八段闭环第 8 阶段"沉淀" → r2-learn 的 mdistill/mretention/mevolve 执行层
    r2-debug 输出出错模式 → r2-mevolve 消费进化信号 → r2-mdistill 蒸馏为新预防 Skill

    与 metrics 的关系：
    r2-metrics 回答"值不值" → r2-mevolve 决定"怎么变好"
    r2-meffect 的交付率趋势 → r2-mverify 的验证信号
    r2-mtrust 的 AI 可信度 → r2-mevolve 的退化检测输入

    与 harness 的关系：
    Harness = 怎么跑 | r2-learn = 怎么学
    Harness 是 Agent 的运行环境，r2-learn 是 Agent 的学习引擎

    与 skill-hub 的关系：
    r2-learn 是所有 Skill 的"制造工厂"——不生产具体验证/设计/调试 Skill，只生产"如何制造和进化 Skill"的方法论和自动化能力。具体领域 Skill 由 mdistill 蒸馏，r2-learn 是元 Skill。