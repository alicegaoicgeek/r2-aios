# xwave：一个让 AI 能直接查波形的命令行工具

原创 摸鱼执行者 摸鱼范式II芯片验证之路

 _2026年5月9日 08:12_ _四川_

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/icjKiap8eiaLQxrGKOyMQWLzpI2X6YhmHOKKETu6sPUCxnkOAhFRwUiaFV8icth67ibNXS2hhy36eun8ibfibYFSVFvtGscda16liaZfjictxGCBPZpicQ/640?wx_fmt=jpeg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=0)

  

xwave：一个让 AI 能直接查波形的命令行工具

  

  

上一篇文章我们聊到了一个核心观点：工程师不应该再为每一次 debug 需求手写胶水脚本。理想的模式是“工程师定意图，AI 写执行”——工程师用自然语言描述“我想看什么”，AI 自己去规划步骤、调用底层能力、组织输出。

  

但这里有一个前提：那些被调用的底层能力，必须是面向机器设计的——结构化、边界清晰、能在命令行里一行搞定。图形界面的按钮和菜单对 AI 来说没有意义，它需要的是工具。

  

xwave 就是在解决这件事。

  

是什么

  

xwave（GitHub: BLANK2077/xwave）是一个基于 Synopsys NPI 的 FSDB 波形命令行查询工具。不需要启动 Verdi 图形界面，在终端里就能查询信号值、管理信号列表、定位波形差异、统计分析 APB/AXI 接口事务、按表达式查询 valid/ready/backpressure 风格的事件。

  

用一句话概括：它把原本需要打开 Verdi、点鼠标、拖波形窗口才能做的事，变成了终端里的一条条命令。

  

为什么做成这样

  

eda 工具长期存在一个痼疾：交互方式太重了。查一个信号值需要启动图形界面、加载设计、打开波形窗口、缩放时间轴——这个过程至少半分钟起步。对 AI Agent 来说，这种延迟是不可接受的。

  

xwave 的设计从根上解决了这个问题。

  

第一个设计选择：单二进制双模式。 同一个 xwave 可执行文件，既是 CLI 客户端，也是后台 Daemon 服务端。通过 --server 启动后，它就在后台静默运行，等待客户端的查询请求。

  

第二个设计选择：多 Session 管理，每个 Session 独立加载一个 FSDB 文件，拥有独立的 NPI 上下文和 Unix Domain Socket。 这意味着你可以同时打开多个 FSDB，每个都是一个独立的、保持活跃的查询上下文。

  

第三个设计选择：Session 持久化。 Daemon 在后台长期运行，终端关了也不受影响。你今天查了一半的信号列表，明天打开终端还能接着查，因为 Daemon 还活着，FSDB 还挂着。

  

这三个设计选择加在一起，指向同一个目标：让重的东西启动一次以后就永远醒着，让轻的查询可以随时钻进去。 这也正是我们在上一篇文章里讨论过的持久化上下文——它是 AI Agent 愿意去动态生成查询逻辑的基础设施级前提。

  

能做什么

  

一次典型的回归失败 debug，工程师通常需要做这几件事：找到关键信号在某个时间点的值、批量对比一组信号的行踪、定位波形差异的起始时间、分析总线接口的事务数据。xwave 为每件事都准备了对应的命令。

  

单信号值查询是最基础的操作。xwave value <signal> <time> 一行命令拿到结果，支持十六进制、二进制、十进制三种输出格式。

  

信号列表（List）管理解决了批量查询的需求。你可以创建一个信号列表，往里添加需要关注的信号，然后批量查询所有信号在某一时刻的值，输出 JSON 方便自动化处理。

  

波形差异定位尤其实用。xwave list diff 会在时间轴上扫描信号列表里所有信号，找出它们不全相等的最早时间点。至少需要 2 个信号参与对比，可以指定时间范围。

  

APB 接口统计需要先准备一份 JSON 配置文件，描述 APB 接口的信号映射（paddr、pwdata、prdata、pwrite、penable、psel、时钟和复位）。加载配置后，可以统计读写次数、按地址过滤结果、以及游标式遍历事务。

  

AXI 接口统计支持读写事务统计、按地址或 ID 过滤，还额外提供了延迟分析和 outstanding 分析。

  

通用事件查询适用于 valid/ready/backpressure 风格的接口。通过一个 event JSON 配置文件描述信号映射和时钟边沿，支持按表达式过滤事件，比如查找“vld && rdy 同时满足”或“vld && rdy && data != 0”的时刻。

  

架构怎么跑起来的

  

xwave 的架构很清晰，分三层：

  

· Client 层：处理命令行解析、Session 注册表管理，以及 List/APB/AXI/Event 配置的本地持久化存储

· Server 层：每个 Session fork 出一个独立 Daemon，加载 FSDB，通过 NPI 接口读取信号值

· Protocol 层：基于 Unix Domain Socket 的轻量级文本协议

  

数据持久化也考虑到了。~/.xwave.registry 记录所有 Session 的持久化信息，~/.xwave.lists 记录各 Session 下的信号列表。Session 不会因为终端关闭而丢失。

  

环境依赖很简单：Linux 64 位、GCC 支持 C++11、Synopsys Verdi（需要设置 VERDI_HOME 环境变量）。推荐用自带的 tools/xwave-env 脚本来自动配置 LD_LIBRARY_PATH。

  

编译就是标准的 make clean && make。

  

让 AI 能调得动

  

回到开头的问题：xwave 在做一件什么事？

  

它把 Verdi 的 NPI 能力——波形查询、信号统计、接口分析——封装成了一个一个边界清晰的命令行操作。每条命令做一件事，输入和输出都结构化。这正是大模型调用工具的理想形态：不需要理解 Verdi 怎么操作，只需要知道“有个工具能查信号值，有个工具能对比波形差异，有个工具能分析 AXI 事务延迟”。

  

当你把几十条这样的命令扔进 AI Agent 的 system prompt，Agent 就能自己编排它们。工程师说一句“找出回归失败时间窗内 AXI 读延迟超过 20 个周期的所有事务”，Agent 会自己规划：先用 diff 锁定差异时间点，再用 AXI 延迟分析在该窗口内过滤，最后把结果整理成表格。工程师不需要写一行脚本。

  

这就是我们在上一篇文章里设想的那个路径——“工程师定意图，AI 在执行时动态构造工具”。xwave 所提供的，正是这条路径底层所依赖的原子化调试能力池。

  

项目地址：github.com/BLANK2077/xwave

喜欢作者

 天若有情天亦老，点个在看好不好 

阅读 2204

​

[](javacript:;)

![](https://mmbiz.qpic.cn/mmbiz_png/sHZ1LbTtzwmkZafcCkbwh4YTNwlbYxBJQ1tUhK5cicKUicJ5icxUaSwfJwm5kHHRb7P8ezcd8oCvm1ibwfD3pEn34Q/300?wx_fmt=png&wxfrom=18)

摸鱼范式II芯片验证之路

45

193

15

写留言

![](https://wx.qlogo.cn/mmopen/Q3auHgzwzM6U2OhmkcmfjIaib3jAReZOgmk3c1W2vVbEHF2zvPzTUuSqO0gseZicJVVwXhMcktaIAg9Zeiclcfx8DmZx0Cib0eGy7xBzfkpBwnw/96)![](https://wx.qlogo.cn/mmopen/DhduwiaBa7ldeC7iaxnDNYgbWRTDcKnfp1YAQY68saxzDibMU507aFHhiaqxfeQEAVkK2iaOKojfPDwtZSRcDBZYU0MN70yUm3JEM/96)

Danica🥝

复制搜一搜

复制搜一搜

暂无评论