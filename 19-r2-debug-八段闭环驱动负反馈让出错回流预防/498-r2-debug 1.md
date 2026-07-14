r2-debug :  r2-xpattern, r2-xfail, r2-xindex, r2-triage, r2-xwave, r2-xtrace, r2-fix, r2-xsign针对出错模式进行预防 检测 分诊  定位  根因  修复 签核 的持续沉淀，持续闭环

```

精确定义（指令体）

r2-debug: r2-xpattern, r2-xfail, r2-xindex, r2-triage, r2-xwave, r2-xtrace, r2-fix, r2-xsign

一句话：验证/Debug 负反馈闭环工厂——对出错模式做 预防→检测→分诊→定位→根因→修复→签核→沉淀 八段流水线，证据结构化、模式可复用、闭环可度量。

核心模式（控制论）：

出错 → 证据链(JSON) → 根因假设 → 修复 → 签核 → 模式入库 → 下轮预防增强（负反馈）

上游预防（跨产品线）：r2-verismart/cov/tdd 少出 bug；r2-debug 只管 FAIL 后与反模式回灌。

八段 ↔ 子 skill 映射

┌────────┬──────────────────────────────┬───────────────────────────────────────────────┬─────────────────────────────────────────────────┐
│ 阶段   │ 子 skill                     │ 输入 → 输出                                   │ 职责边界                                        │
├────────┼──────────────────────────────┼───────────────────────────────────────────────┼─────────────────────────────────────────────────┤
│ ① 预防 │ r2-xpattern                  │ 历史 debug 案例 → 出错模式库/规则/Linter 规则 │ 反模式回灌；与 r2-learn、r2-specx lint 共享资产 │
│ ② 检测 │ r2-xfail + r2-xindex.stats   │ 编译/仿真 log → 结构化 FAIL 事件              │ xfail=前置失败；xindex=UVM log 压缩+loc_id 索引 │
│ ③ 分诊 │ r2-triage                    │ N 个 FAIL → 优先级/聚类/归属                  │ N>1 才启用；1000 回归先看哪个；不做根因         │
│ ④ 定位 │ r2-xindex.resolve + r2-xwave │ loc_id/@time → 源码锚点+时间窗证据            │ 多源证据：哪一行/checker + 何时/何值            │
│ ⑤ 根因 │ r2-xtrace ⇄ r2-xwave         │ daidir/FSDB → 因果链+假设验证                 │ 结构因果；与 xwave 迭代（观察→假设→验证→精化）  │
│ ⑥ 修复 │ r2-fix                       │ 根因报告 → 修复建议/patch 草案                │ 大块 RTL 重构归 r2-designsmart；fix 出可审计草案│
│ ⑦ 签核 │ r2-xsign                     │ 修复后 → 重跑+对比 spec/断言                  │ 对比 r2-specx 契约；确认不回归                  │
│ ⑧ 沉淀 │ r2-xpattern                  │ 已签核案例 → 模式入库                         │ 闭合负反馈；提升①预防                           │
└────────┴──────────────────────────────┴───────────────────────────────────────────────┴─────────────────────────────────────────────────┘

492–496 映射：492→r2-xindex；493/496→r2-xtrace；494→xtrace/xwave 共享 NPI 运行时；495/496→r2-xwave；496 假设循环→r2-xtrace 内部编排（不单独外露 skill）。

标准流水线

单次 FAIL：
r2-xfail? → r2-xindex(stats) → r2-xindex(resolve) + r2-xwave(时间窗)
→ (r2-xwave ⇄ r2-xtrace)* → r2-fix → r2-xsign → r2-xpattern(入库)

回归 FAIL（N>1）：
r2-xfail? → r2-xindex(批量索引) → r2-triage(选 Top-1) → 走上面「单次」路径

API 范式（492–496）：{"action":"...","args":{...}} → {"ok":true/false,"data":{...}}

三权分立：xindex/xwave/xtrace=司法(确定性 CLI)；xtrace 编排 + xfix=行政(AI 推理)；人 + xsign=立法(签核)

边界：不做 Spec 提取(specx)、不做 UVM 工厂(verismart)、不做综合 log(edawiki)、不做 PR 物理 debug(r2-pr)

────────────────────────────────────────

完整 skill-hub 树（更新版）

R2-skill-hub 11类skill
r2-productsmart: r2-deepresearch, r2-deepanalysis, r2-lean, r2-yc, r2-reqtsmart
r2-specx: r2-pdf2md, r2-fpext, r2-regext, r2-icd, r2-fsmgen, r2-lintx, r2-wave, r2-specdiff
r2-designsmart: r2-3wayslice, r2-tdd, r2-c2rtl, r2-topgen, r2-reggen, r2-cbbrtl, r2-buildsoc
r2-verismart: r2-vplan, r2-uvmgen, r2-cov, r2-dom, r2-qemu, r2-reuse, r2-vmgt, r2-metrics
r2-metrics:
r2-eda: r2-tclgen
r2-ip: r2-ip-wiki, r2-ipqa
r2-debug: r2-xpattern, r2-xfail, r2-xindex, r2-triage, r2-xwave, r2-xtrace, r2-fix, r2-xsign
r2-pr: r2-quant, r2-fp, r2-cts, r2-route, r2-sta, r2-pwr, r2-pv, r2-signoff, r2-pm
r2-skillgen:
r2-learn:

────────────────────────────────────────

与其他产品线的控制论分工

┌──────────────────┬───────────────────────────────────────────────┬──────────────────────────────────┐
│ 回路             │ 产品                                          │ 反馈类型                         │
├──────────────────┼───────────────────────────────────────────────┼──────────────────────────────────┤
│ 负反馈（稳态）   │ r2-specx SSOT、r2-tdd 棘轮、r2-debug 八段闭环 │ 偏差→纠偏→沉淀→预防              │
│ 正反馈（需约束） │ AI 自由生成 RTL/UVM                           │ 必须有 xindex/xsign 兜底，否则振荡│
└──────────────────┴───────────────────────────────────────────────┴──────────────────────────────────┘

────────────────────────────────────────

MVP 分期

┌──────┬───────────────────────────────────────────────┬─────────────────────────────┐
│ 期   │ 交付                                          │ 覆盖阶段                    │
├──────┼───────────────────────────────────────────────┼─────────────────────────────┤
│ MVP1 │ r2-xindex, r2-xwave, r2-xtrace                │ 检测②④⑤（492–496 已有素材） │
│ MVP2 │ r2-triage, r2-xfail                           │ 分诊③ + 前置检测            │
│ MVP3 │ r2-fix, r2-xsign, r2-xpattern                 │ 修复⑥ + 签核⑦ + 沉淀⑧闭环   │
└──────┴───────────────────────────────────────────────┴─────────────────────────────┘

```
