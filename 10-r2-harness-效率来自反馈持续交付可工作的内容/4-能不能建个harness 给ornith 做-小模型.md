/Users/gaoyuan/tmp/0528/t25/ornith_run/E轮团队复盘300字.md

claude --resume 8b4132bc-2988-4bae-a656-224967c1dbf8

  同一个模型、同一道题：chat 单发烧掉 16,000 token、88 秒、零答案；换成 agentic 回路（写脚本→执行→回喂结果）——8 秒收敛，答案正确（PASS-identical，与我们 A/B 实证一致）。你的理解是对的，我第一轮的测试设计错了。

  我错在哪：用无工具的单发问答去考一个 RL 训练来"自建 harness、靠执行验证"的模型，然后按 chat 表现把它分进了 r2-glm 杂活档。这在方法上和"拿验证侧证据考设计侧 TDD"是同一类错误——测的不是它被设计来做的事。

  修正后的档位和用法：

  ┌──────────────────────────────┬──────────────────────────────────────────────────┬──────────────────────────────────────────────────────────┐
  │             模式             │                     实测表现                     │                           结论                           │
  ├──────────────────────────────┼──────────────────────────────────────────────────┼──────────────────────────────────────────────────────────┤
  │ chat 单发（ornith 直接问答） │ 快杂活 2-4s 稳；硬分析题无界沉思、空输出 exit 0  │ 只当问答工具用就停在杂活                                 │
  ├──────────────────────────────┼──────────────────────────────────────────────────┼──────────────────────────────────────────────────────────┤
  │ agentic 回路（执行反馈）     │ 写 18 行验证脚本 4.0s，回喂后一句话正确判定 4.1s │ coding 执行者档（r2-codex/r2-cursor 层），这才是它的本职 │
  └──────────────────────────────┴──────────────────────────────────────────────────┴──────────────────────────────────────────────────────────┘

  接入 r2 产线要包一层薄 harness，两条实测护栏：① 它说了 no fences 还是包了 markdown 围栏——harness 要做代码块提取；② 思考截断时空输出 + exit 0——要查 stdout 非空。

  顺带一个不小的发现：这轮 A/B 就是你海报第 04 节"方法论 > 参数量"的活例证——35B 没变，harness 一换，从不可用到 8 秒正确。而我刚才手工做的"剥围栏→执行→回喂"三步，就是海报结尾说的那种 coding harness trace。你们的 r2-harness 和这套东西是同一个赛道的两端：他们把 harness
  内化进模型，你们把 harness 编译成产线——中间的 trace 都是资产。

✻ Brewed for 2m 6s

❯ 你试试看你刚才做的uart ，能不能建个harness 给ornith 做，你会给它建harness 吗？需要pocketflow pi-flow 之类的吗，还是你的dynamic workflow 可以指定agent 绑定ornith

⏺ 会建，而且不用任何框架——这个回路是确定性的（生成→Oracle 判决→回喂），105 行 stdlib Python 就是完整 harness。先把你问的三个问题一次说清，然后直接开跑：

  1. pocketflow/pi-flow？不需要。 那类框架解决"流程本身要动态决策"的编排；UART 这个是固定的 RED-GREEN 反馈环，脚本即 harness。
  2. Dynamic Workflow 能绑 ornith 吗？不能直绑——agent() 的 model 参数只有 Claude 系。间接绑 = 薄壳 agent 模式（像你的 r2-codex：Claude 壳通过 Bash 调 CLI），但那是每轮烧 Claude token 当保姆。正确分层：确定性内环用纯脚本（零 Claude token），Workflow 用在外层 fan-out（多 FP
  并行、N 候选竞争、多验证者投票）才值回票价。
  3. 你的 r2-harness skill 编译的是 Claude-agent harness；今天这个是"外部模型 CLI harness"，同一思想的另一半。

  建 harness：

⏺ Write(~/tmp/0528/t25/ornith_run/harness.py)
  ⎿  Wrote 108 lines to ../../../0528/t25/ornith_run/harness.py
       1 #!/usr/bin/env python3
       2 """ornith-uart harness: bind Ornith-1.0-35B into the UART7O2 TDD lab.
       3
       4 Deterministic loop, zero framework:
       5   round n: ornith generates full RTL -> read-only oracle (make check RTL=...)
       6            judges -> failure tail fed back -> next round.
       7 Guards (from live testing of this model):
       8   - fence stripping (it wraps code despite 'no fences')
       9   - empty-stdout detection (reasoning burnout exits 0 with no output)
      10   - per-call token cap + timeout
     … +98 lines (ctrl+o to expand)

⏺ Bash(eval "$(grep '^export DEEPINFRA_API_KEY=' ~/.zshrc)" && cd /Users/gaoyuan/tmp/0528/t25/ornith_run && python3 harness.py)