# Linux 6.17.7 网络协议栈实战学习方案

适用对象：具备操作系统原理基础（进程/线程、内存管理、同步原语、I/O、多级缓存与NUMA）并希望系统掌握 Linux 网络协议栈实现与调优的方法论与实操路径的工程师与研究者。  
版本范围：基于本地源码树 linux-6.17.7（路径锚点见文末“附录A”）。

---

## 1. 学习目标

- 能从“用户态→socket层→协议栈→路由/qdisc→驱动/NAPI→硬件”的端到端路径定位问题，准确说出关键上下文与锁策略。
- 能围绕 skb 生命周期与数据路径（GRO/GSO、qdisc、NAPI）建立可复现的观测与验证实验，理解高频热点与延迟来源。
- 能阅读与修改关键函数（函数级走读），并用 trace/selftests/pktgen 验证结论。
- 能在 8 周内完成一份结构完备、可复现、可维护的“项目手册”，作为个人知识资产与团队共享材料。

---

## 2. 方法原则与落地方式（与八项优秀原则对齐）

- 双向并进（Hybrid Strategy）
  - 每周固定“双段式”节拍：上半周自顶向下（文档/架构/接口），下半周自底向上（函数级走读/调试验证）。
  - 每个主题都以“宏观→微观→回到宏观”的闭环收敛整体认知。
- 抓大放小（Macro→Micro）
  - 先识别目录边界与抽象接口，再深入3–5个关键函数；避免过早陷入长函数细节泥潭。
- 概念显性化（Concept Mapping）
  - 持续绘制“概念→模块→结构体/函数”的映射图；为每个组件写“职责/协作关系”句子，纳入项目手册。
- 认知负荷管理（Chunking & Focus）
  - 以“函数”为最小学习单元；单次聚焦不超过3–5个相关模块；阅读不超过45分钟即切实验/画图/写卡片。
- 实践驱动（Learning by Doing）
  - 每周至少完成1个微改动或实验（trace/selftests/pktgen），以测试验证理解，而非仅靠阅读。
- 迭代深化（Spiral Learning）
  - 第一轮“能用”（建立粗地图）→第二轮“看懂”（深化关键路径）→第三轮“精通”（重构/优化/小贡献）。
- 工具增强（AI-Augmented）
  - 用 AI 生成初稿（摘要/关系图/调用栈假设），务必人工用 `rg`/注释核验；将不确定性显性记录。
- 系统化记录（Build Your Manual）
  - 笔记即资产：架构草图、职责表、调用序列、实验脚本与结论、疑问清单、被证伪记录，做到“学完即总结”。

---

## 3. 环境准备（1–2 天）

- 构建与运行环境
  - 建议 QEMU/KVM 可快照回滚；备用稳定内核；启用 `CONFIG_FUNCTION_TRACER`、`CONFIG_BPF`、`CONFIG_KALLSYMS`。
- 索引与跳转
  - 生成 `cscope/ctags/clangd` 索引；配合 `rg` 快速检索；准备小型“路径锚点”清单（附录A）。
- 观测与实验工具
  - ftrace/perf/bpftrace、tcpdump、pktgen（`CONFIG_NET_PKTGEN`）、`tools/testing/selftests/net`。
- 项目手册（知识库）初始化
  - 目录：架构草图、核心抽象、关键调用序列、函数学习卡片、实验脚本与结果、疑问清单、变更记录。
  - 模板：见“附录C、附录D”。

---

## 4. 学习节拍与时间管理

- 每日节拍
  - 45–60 分钟专注块：1个函数卡片（职责/输入输出/锁与上下文/调用关系/验证要点）。
  - 30–60 分钟实验块：跑一次 trace/自测/流量，收集证据对齐预期。
  - 15 分钟复盘块：更新概念图与项目手册，提出2–3个下一步问题。
- 周节拍
  - 周前半：文档/接口/宏观地图；周后半：函数级走读与实验。
  - 周末：汇总产出、更新地图、评估偏差与下周重点。

---

## 5. 8 周路线图（可执行）

说明：每周结构统一为“目标｜自顶向下阅读｜自底向上走读｜实验｜产出”。每周至少选1个实践任务（第6节）。

### 周0（定向与地标）
- 目标：建立端到端鸟瞰图与首条调用序列。
- 自顶向下
  - 文档：`Documentation/networking/index.rst:1`、`Documentation/networking/napi.rst:5`、`Documentation/networking/skbuff.rst:3`。
  - 目录：`net/`, `include/net`, `include/linux` 网络相关头文件层级。
  - 抽象锚点：`net/socket.c:1`、`net/core/sock.c:1`、`include/net/sock.h:352`、`include/linux/skbuff.h:770`、`net/core/skbuff.c:1`、`net/core/dev.c:4632`、`include/linux/netdevice.h:1054`。
- 自底向上
  - 函数卡片×3：`sock_sendmsg`、`tcp_sendmsg`（`net/ipv4/tcp_output.c`）、`__dev_queue_xmit`（`net/core/dev.c:4632`）。
- 实验
  - 回环TCP发送一段数据；用 ftrace 跟踪以上3个函数（样例见附录E）。
- 产出
  - 第一版“鸟瞰图”与“send路径调用序列”，3张函数卡片。

### 周1（SKB 与生命周期）
- 目标：理解 skb 结构、共享/克隆、扩展与释放时机。
- 自顶向下
  - 文档+头文件：`Documentation/networking/skbuff.rst:3`、`include/linux/skbuff.h:770`（关注 users/refcount、GSO/GRO 标志）。
- 自底向上
  - 函数卡片×3：`alloc_skb`、`skb_clone`、`kfree_skb`（补读 `pskb_expand_head`、`skb_cow_data`）。
  - 入站骨架：驱动 → NAPI poll → `napi_gro_receive`/`netif_receive_skb` → L3 分发（记主干函数名）。
- 实验
  - 用 pktgen 发送固定长度 UDP；perf 采样“skb 分配/释放”火焰图；记录热点。
- 产出
  - “SKB几何与所有权”图谱；入站主干调用序列初稿；微型 trace 打点（skb->len、protocol）。

### 周2（网设备与 NAPI）
- 目标：掌握收发路径的上下文、预算与软中断机制。
- 自顶向下
  - 文档：`Documentation/networking/napi.rst:5`；接口合同：`include/linux/netdevice.h:1054`（ndo）。
  - 代码骨架：`net/core/dev.c:1`（接收 `netif_receive_skb` / GRO；发送 `__dev_queue_xmit`）。
- 自底向上
  - 函数卡片×3：`napi_schedule`、典型驱动 `napi_poll`（任选 e1000/ixgbe 的 poll 轮廓）、`napi_complete_done`。
- 实验
  - 对比中断驱动 vs. busy-poll/线程化 NAPI；记录 budget 对吞吐/延迟的影响。
- 产出
  - “队列与上下文”关系图（软中断、NAPI、per-CPU 队列、qdisc）。

### 周3（IPv4 与路由骨架）
- 目标：搞清 L3 输入/输出/路由路径与邻居交互。
- 自顶向下
  - 文档：`Documentation/networking/ip-sysctl.rst:1`；目录 `net/ipv4/` 文件分工。
- 自底向上
  - 函数卡片×3：`ip_rcv`、`ip_local_deliver`、`ip_queue_xmit`。
- 实验
  - 两个 netns 间发包；用 tcpdump/bpftrace 观察 TOS/TTL 与路由选择；记录邻居/路由路径调用点。
- 产出
  - “L2/L3 边界职责”表；L3 数据路径序列图。

### 周4（TCP 快速通道）
- 目标：建立 TCP 数据/ACK 处理与拥塞控制的函数映射。
- 自顶向下
  - 阅读 TCP 文件分工（输入/输出/定时器/拥塞控制）；挑一份 RFC 摘要对照校验概念。
- 自底向上
  - 函数卡片×3：`tcp_v4_rcv`（`net/ipv4/tcp_input.c:1`）、`tcp_data_queue`、`tcp_write_xmit`。
- 实验
  - pktgen/iperf 生成大流；对比小包/大包、GSO on/off；perf 采样 fast path。
- 产出
  - “TCP 状态机→函数映射”图；拥塞控制/定时器交互要点。

### 周5（Qdisc/GSO/GRO 与发送面）
- 目标：理解分片/分段与队列调度对吞吐与时延的影响。
- 自顶向下
  - 文档：`Documentation/networking/segmentation-offloads.rst:1`、`Documentation/networking/multiqueue.rst:1`；qdisc 位置与 `__dev_queue_xmit` 衔接。
- 自底向上
  - 函数卡片×3：`dev_queue_xmit_nit`、`__dev_queue_xmit`、一个典型 qdisc 的 `enqueue/dequeue`。
- 实验
  - 切换 fq/codel 等 qdisc；采集时延尾部数据；比较不同队列策略。
- 产出
  - “GSO/GRO 与 qdisc 交互”草图；qdisc 适用性速记。

### 周6（可编程数据面：XDP/BPF 或 Netfilter）
- 目标：理解可编程插桩点对数据路径的改变。
- 自顶向下
  - 选 XDP（`net/bpf`, `net/core/xdp*`）或 netfilter（`net/netfilter/`）；读主要接口文档。
- 自底向上
  - 函数卡片×3：XDP attach/运行关键函数或 conntrack 主入口。
- 实验
  - 写一个最小 XDP 程序或 nft 规则；对比路径变化与性能。
- 产出
  - “可编程数据面切入点”图与实验报告。

### 周7（Netns/VRF 与资源隔离）
- 目标：掌握 per-netns 状态、生命周期与隔离边界。
- 自顶向下
  - 头文件：`include/net/net_namespace.h:1`；识别 per-netns 全局与共享。
- 自底向上
  - 函数卡片×3：netns 创建/注册/销毁关键路径（pernet ops）。
- 实验
  - 3 个 netns 独立路由/设备配置；验证隔离；对比 VRF。
- 产出
  - “命名空间→数据结构映射”图；生命周期表（init→use→teardown）。

### 周8（整合与小贡献）
- 目标：形成闭环、沉淀手册、产出小而可测的改动。
- 自顶向下
  - 回顾地图与职责边界；挑选能上游接受的小改动方向（文档/注释/tracepoint/自测/微优化）。
- 自底向上
  - 实现一个“可测微功能”（见第6节）并跑自测。
- 产出
  - 第二版项目手册：总览图、≥5条端到端序列、≥12张函数卡片、实验脚本与报告、Top10未解问题。

---

## 6. 实践任务菜单（每周至少选 1 项）

- 观测增强
  - 在 `__dev_queue_xmit`（`net/core/dev.c:4632`）与 `tcp_v4_rcv`（`net/ipv4/tcp_input.c:1`）周边加临时 tracepoint（仅调试可见），记录 `skb->len`/`protocol`/队列长度；用 ftrace 验证路径与频率。
  - 统计 `kfree_skb_reason` 的 Drop 分布（依据 `include/net/dropreason.h`），输出 Top N 理由。
- 小功能/可测改动
  - 增加一个仅调试可见的 sysctl，控制是否打印某类包元数据（对齐 `ip-sysctl` 文档与命名规范）；配 `selftests`。
  - 在 `/proc/net/` 暴露一个只读统计（如每CPU backlog 快照），对比 `ss`/`ethtool -S`。
- 实验对照
  - 设计3个 pktgen 场景（固定包长、突发/平滑、不同 qdisc），记录吞吐/时延/CPU 分解；用于后续对照。

---

## 7. 概念映射与记录要求（强制执行）

- 三列映射（每主题一页）
  - 概念：socket、skb、netdev、qdisc、NAPI、GSO/GRO、路由、拥塞控制、netns 等。
  - 模块：目录与文件（例如发送快路径 `net/socket.c:1`→`net/core/sock.c:1`→协议→`net/core/dev.c:4632`）。
  - 结构体/函数：`struct sock`（`include/net/sock.h:352`）、`struct sk_buff`（`include/linux/skbuff.h:770`）、`struct net_device`/ndo（`include/linux/netdevice.h:1054`）等。
- 函数学习卡片（≤1页/函数）
  - 内容：职责、输入/输出、锁与上下文（软中断/进程/RCU）、主要调用者/被调者、关键分支与错误处理、验证脚本链接（模板见附录C）。
- 调用序列（≥5条）
  - 示例：connect+write→TCP send；NIC RX→NAPI→TCP input；每条配一份 ftrace 日志与标注版对照。

---

## 8. AI-Augmented 使用规范

- 用途：模块摘要、关系图/调用栈假设、注释翻译、脚本雏形；不可直接作证。
- 流程：AI 初稿 → 人工用 `rg`/注释/trace 核验 → 标注“不确定/已验证/被否证” → 纳入项目手册。
- 推荐提示模板
  - “按职责/输入输出/锁上下文/主要调用列出函数 X 的摘要，并给出可能调用栈（标注不确定性）。”
  - “按项目手册格式总结文件 Y 的导出符号与协作关系，列出需要代码验证的点。”

---

## 9. 里程碑与完成标准

- 2 周：鸟瞰图、3 条调用序列、6 张函数卡片、1 个可复现实验脚本。
- 4 周：补齐 L3/L4 骨架与 NAPI/队列图谱，累计 ≥12 张函数卡片，2 个对照实验（如 qdisc 或 GSO/GRO on/off）。
- 6 周：完成一个小功能或调试增强，配自测或脚本，形成一份实验报告。
- 8 周：第二版项目手册完整可复现；可口述一条 send 与一条 receive 的关键路径与上下文/锁切换点。

---

## 10. 风险与常见陷阱

- 过早沉迷细节：超 45 分钟未形成卡片或图谱，立即切到实验或总结。
- 缺少验证：所有推断都必须以 trace/自测/对照实验收敛。
- 忽略上下文：混淆软中断、进程上下文、RCU 临界区会导致理解偏差。
- AI 过信：AI 给出“看似合理”的错误路径并不罕见，严禁跳过核验环节。

---

## 附录A：核心文件与行号锚点（阅读入口）

- 套接字入口与通用层
  - `net/socket.c:1`、`net/core/sock.c:1`、`include/net/sock.h:352`
- skb 结构与内存管理
  - `include/linux/skbuff.h:770`、`net/core/skbuff.c:1`、`Documentation/networking/skbuff.rst:3`
- 设备与收发主干
  - `net/core/dev.c:4632`（`__dev_queue_xmit`）、`include/linux/netdevice.h:1054`
- NAPI 机制
  - `Documentation/networking/napi.rst:5`
- IPv4/TCP 典型路径
  - `net/ipv4/tcp_input.c:1`、`Documentation/networking/ip-sysctl.rst:1`

---

## 附录B：每周检查清单（示例）

- 是否完成本周“自顶向下”的接口/结构阅读并形成地图更新？
- 是否完成 3 张函数卡片、1 个最小可复现实验？
- 是否用 trace/自测验证了至少 2 条关键假设？
- 项目手册是否更新（新增/被否证/待确认项均有记录）？

---

## 附录C：函数学习卡片模板

```
函数名：<name>  文件：<path:line>  上下文：<进程/软中断/RCU/锁>
职责：一句话描述该函数存在的目的与边界。

输入/输出：
- 输入：<主要参数/关键结构体字段>
- 输出：<返回值/副作用>

锁与并发：
- 需要持有/获取的锁；RCU 使用；可能的竞态点。

调用关系：
- 主要调用者（上游关键入口）：
- 主要被调者（下游关键函数）：

关键分支与错误处理：
- 常见分支/fast path 标志；失败路径与资源回收。

验证要点：
- 触发条件与流量模式；期望事件（tracepoint/日志/计数器）；脚本链接。
```

---

## 附录D：项目手册结构模板（Markdown）

```
# Linux 网络栈学习手册

## 1. 架构总览（最新）
- 分层结构图与端到端路径图（send/receive）

## 2. 核心抽象与接口
- socket/sock、skb、net_device/ndo、qdisc、NAPI、路由、netns

## 3. 关键调用序列
- 序列1：用户态 write → TCP send → qdisc → 驱动
- 序列2：NIC RX → NAPI → GRO → L4 分发
...

## 4. 函数学习卡片
- <卡片列表>

## 5. 实验与脚本
- pktgen 场景、ftrace/perf/bpftrace 脚本、结果与分析

## 6. 疑问清单与被否证记录
- 未解决问题、待验证假设、冲突结论

## 7. 变更记录
- 周度进展与关键结论的演进
```

---

## 附录E：首批观测脚本样例

- ftrace：跟踪发送路径关键函数（root 权限）

```bash
# 启用 function tracer 并筛选目标函数
echo function > /sys/kernel/debug/tracing/current_tracer
echo ':mod:net' > /sys/kernel/debug/tracing/set_ftrace_notrace
echo 'tcp_sendmsg' > /sys/kernel/debug/tracing/set_ftrace_filter
echo '__dev_queue_xmit' >> /sys/kernel/debug/tracing/set_ftrace_filter

# 开始与停止
echo 1 > /sys/kernel/debug/tracing/tracing_on
# ...运行你的回环TCP发送程序或 pktgen...
echo 0 > /sys/kernel/debug/tracing/tracing_on

# 查看结果
cat /sys/kernel/debug/tracing/trace | head -n 200
```

- bpftrace：统计 TCP 接收次数（示例，按需调整内核符号）

```bash
bpftrace -e 'kprobe:tcp_v4_rcv { @hits[comm] = count(); } interval:s:5 { print(@hits); clear(@hits); }'
```

- perf：观察 skb 分配/释放热点（示例）

```bash
perf record -g -a -- \
  sh -c 'sleep 1; # 发起流量或运行测试; sleep 10'
perf report
```

- pktgen：最小配置（参考 `Documentation/networking/pktgen.rst:3`）

```bash
# modprobe pktgen
echo "rem_device_all" > /proc/net/pktgen/kpktgend_0
echo "add_device eth0@0" > /proc/net/pktgen/kpktgend_0
echo "dst 192.0.2.1" > /proc/net/pktgen/eth0@0
echo "pkt_size 512" > /proc/net/pktgen/eth0@0
echo "count 100000" > /proc/net/pktgen/eth0@0
echo "start" > /proc/net/pktgen/pgctrl
```

---

## 结束语

请严格执行“宏观→微观→再回到宏观”的节拍与“函数级”学习单元设计，所有推断都以实验与观测作为闭环。坚持每周产出“地图+卡片+实验”的三件套，8 周即可完成从“理论理解”到“实战掌握”的跃迁。

