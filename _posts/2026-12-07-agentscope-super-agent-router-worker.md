---
layout: post
title: 'Super-agent 架构：让主 Agent 管协作，让运行时管连续性'
subtitle: '从多会话切换的注意力税，到 Router / Worker / Job 的分工，再到 AgentScope Durable 的检查点、等待记录与结果投递——一次把"派活"从对话里拆出来的工程拆解'
date: 2026-12-07 09:54:48 +0800
tags: [AI Agent, Super-agent, 多智能体协作, AgentScope, Durable Execution]
keywords: '森林有鱼, 有鱼智界, CK·黄, 终身学习, AI员工, AI, 人工智能, 技术分享, AI Agent, Super-agent, 多智能体协作, AgentScope, Durable Execution'
comments: true
---

<div style="background-color: #1e1e1e; color: #00ff00; font-family: 'Courier New', Courier, monospace; border-radius: 8px; padding: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.3); margin-bottom: 30px; margin-top: 20px; position: relative; overflow: hidden;">
    <div style="display: flex; align-items: center; margin-bottom: 15px; padding-bottom: 10px; border-bottom: 1px solid #333;">
        <div style="display: flex; gap: 8px; margin-right: 15px;">
            <div style="width: 12px; height: 12px; border-radius: 50%; background-color: #ff5f56;"></div>
            <div style="width: 12px; height: 12px; border-radius: 50%; background-color: #ffbd2e;"></div>
            <div style="width: 12px; height: 12px; border-radius: 50%; background-color: #27c93f;"></div>
        </div>
        <div style="color: #ccc; font-size: 0.9em;">bash</div>
    </div>
    <div>
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> 你开了三个窗口：一个改代码、一个查文档、一个做 Review。Review 说方案的前提错了，然后你开始表演人类最昂贵的一项操作——在三个窗口之间搬运上下文，并且努力记住自己刚才在等什么。<span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
    </div>
</div>

多会话能带来**上下文隔离**的好处，这个我们做后端的人太熟了：隔离从来不是免费的，代价是**协调**。

查文档的 Agent 可以吞下几十页资料，写代码的 Agent 可以反复跑测试，各自的工作记录都完整。但 Review 会话里的一条纠正，默认只存在于那个会话。改代码的人要不要马上知道？手里的测试要不要停？切换窗口时还得回忆上次在等什么。**并行任务越多，花在协调上的注意力就越多。**

把活全塞回一个会话行不行？不行。大段测试日志会挤占上下文，一个耗时二十分钟的工具调用会拖住后面的所有对话。

这篇文章只回答一个问题：**怎样让"派活"这件事从对话里拆出去，同时保证结果一定回得来？**

读完之后，你应该能拿到三样东西：

1. 一套可复用的 **Super-agent 角色划分**：谁对业务负责、谁去执行、谁保存状态；
2. 一张 **跨会话 / 跨实例交接的检查清单**：任务身份、等待条件、外部副作用回执；
3. 一个真实企业工单案例的完整链路拆解，以及 AgentScope Durable 在其中的具体落点。

---

## 一、多会话的账：省下的是上下文，付出的是协调

先把这个痛点说透，因为它决定了架构该往哪边长。

我见过太多团队把多 Agent 做成了"多开一个对话框"。表面上并行，实际上所有协调工作都压回给了人：人得判断哪条结论过期、哪个窗口该停、哪份材料该转给谁。

原文举的 Coding Agent 例子非常典型：改代码、查文档、Review 三个会话并行。这其实已经是**分布式系统**了，只不过调度器是人的大脑，消息总线是剪贴板。

分布式系统里，协调靠三样东西：

- **任务身份**：这件事叫什么、归谁、做到哪一步；
- **消息投递语义**：结果发出去没有、重复了怎么办、丢了怎么补；
- **失败恢复**：执行者挂了，谁来接、从哪儿接。

人的大脑这三样都没有。所以窗口一多，注意力税就爆炸。

<pre style="background:#f6f8fa;padding:16px;border-radius:6px;overflow:auto;font-size:13px;line-height:1.6;">
[会话 A: 改代码]        [会话 B: 查文档]        [会话 C: Review]
      │                       │                       │
      │                       │                  发现前提有误
      │                       │                       │
      └────────── 谁来协调？消息怎么传？过期结论怎么废？ ──────▶ 人（大脑调度器）
</pre>

Super-agent 要做的，就是把这套协调逻辑从人脑搬进架构里：**一个 Router 对业务负责，多个 Worker 各自干活，运行时负责让结果回得来。**

<div style="text-align: center; font-size: 1.2em; font-style: italic; color: #008AFF; margin: 40px 0 20px; padding: 20px; border-top: 1px dashed #ccc; border-bottom: 1px dashed #ccc;">
    “多会话不是把对话框变多，而是把协调问题显性化。谁承担协调，谁就必须有状态。” —— CK·黄
</div>

---

## 二、Super-agent 的三个角色：Router、Worker、运行时

原文的组件架构图把边界画得很清楚，这里我按自己的理解重新组织一下。

```mermaid
graph TD
    subgraph 企业业务入口
        U["业务人员<br/>项目群 / 业务工单"]
        E["业务事件源<br/>业务系统 / 定时器"]
    end

    subgraph Super-agent 主服务
        G["业务接入<br/>鉴权 / 关联业务事项"]
        R["Router（主 Agent）<br/>主会话 · 目标与约束"]
        T["任务运行时<br/>Job 调度 · 结果投递"]
        S[("持久化存储<br/>会话 · Job · 收件箱")]
    end

    subgraph Worker 执行环境
        W1["调查 Worker<br/>独立会话 · 只读取证"]
        W2["执行 Worker<br/>独立会话 · 工具与工作区"]
    end

    subgraph 独立部署的 Agent 服务
        W3["远端 Worker<br/>独立端点 · 专业评审"]
    end

    U -->|"用户要求"| G
    E -->|"回调 / 到期"| G
    G -->|"事项消息"| R
    R -->|"答复 / 待办"| G
    R -->|"派工 / 控制"| T
    T -->|"通知 / 唤醒"| R
    T -->|"任务 / 约束"| W1
    T -->|"任务 / 约束"| W2
    T -->|"远端委派"| W3
    W1 -->|"结果"| T
    W2 -->|"结果"| T
    W3 -->|"状态 / 结果"| T
    T -->|"提交进度"| S
    S -->|"已存状态"| T
```

三个角色的职责，用一句话各自概括：

- **Router**：直接与用户交互的主 Agent。它记住**目标、验收条件、已委派的任务**，负责判断下一步该干什么。它不亲自搬砖。
- **Worker**：执行一项具体委派的 Agent。有自己的会话、工具和工作区，交回的是**结论、证据与产物位置**，完整日志留在自己的会话里。
- **任务运行时**：负责派工、调度、结果投递。它不是大模型，是**确定性的基础设施**。

这三者的分工，本质是把"**判断**"和"**确定性的状态流转**"分开了。

派活出来之后，Router 只提供必要的约束和材料；Worker 干完交回证据；日志不进主会话，需要时沿引用去追。这样既保住了上下文隔离，又有人负责让一项工作的新发现去影响下一项工作。

### 2.1 一次派工，必须在任务受理时就返回

这一条是整个架构的命门：

> 如果主 Agent 调用子 Agent 之后一直等到工具返回，即便几个子 Agent 同时开工，主 Agent 也可能被**最慢的那一项**占住。

AgentScope 的异步子 Agent（async subagent）由运行时独立调度。任务一经受理，Router 立刻拿到**可查询的任务 ID**，然后可以答复用户、继续派活、或者结束本轮。Worker 完成后交付结果，哪份先回来就先用哪份——只有下一步确实依赖两份证据，才有必要等齐。

注意最后半句：**不是所有场景都该异步**。如果你下一步马上就要用这个结果做判断，同步等待反而更简单。异步的价值在于"用户可以在这段时间里干别的"。

<pre style="background:#f6f8fa;padding:16px;border-radius:6px;overflow:auto;font-size:13px;line-height:1.6;">
同步委派：父 Turn ──发起委派──▶ 等子 Agent 返回 ──▶ 从工具调用处继续
                                 （期间用户新消息只能排队）

异步 Job：父 Turn ──start_job──▶ 拿到 Job ID ──▶ 结束本轮 / 答复用户 / 继续派活
                    │
                    └──▶ 子 Thread 独立执行 ──▶ 结果投递回父 Thread
</pre>

这个差别在原文的对比图里体现得非常直观：同步委派时，父 Turn 卡在工具调用处，新用户消息只能排队；异步 Job 时，父 Thread 中间出现两段空档，都可以接新的用户 Turn，后台再按唤醒策略处理结果。

### 2.2 行业里其实已经在收敛

原文提到几种实践，指向的原则是同一个：

| 产品 / 方案 | 表现层做的事 | 架构层的共同点 |
| --- | --- | --- |
| Grok Bot | 在日常沟通工具里派活，需要授权时回来找人 | 派活与主对话解耦 |
| OpenAI Dots | 主对话改要求，也可单独打开后台任务看进展 | 后台任务有独立生命周期 |
| DeepSeek Super-agent 原型 | Router 为独立工作的 Worker 分配任务 | 角色分工 + 任务身份 |
| Anthropic always-on agent | 任务过夜，事件和定时器唤醒 | 持久状态 + 事件驱动接续 |

一句话：**把派活与主对话解耦，让确定的事件、等待与状态流转由应用和运行时兜底，大模型只在真正需要判断时接续工作。**

注意这句话的落点——不是"让模型记得更多"，而是"**让模型少记一点，把确定性交给代码**"。这一点我在做分布式任务调度时反复验证过：把状态交给数据库，把判断交给业务逻辑，系统才稳。

---

## 三、把架构放进企业：一张工单 CS-0317 的完整链路

抽象讲完，必须落到业务上。原文用订单客服 Agent 讲跨团队协作，我觉得这个例子挑得极好：它同时包含**并行取证、条件变更、外部系统回调、服务重启**四种麻烦。

背景很朴素：

> 商户做月结时问客服："后台有 1,001 笔订单，导出的表里却只有 1,000 笔。少的那笔还在吗？我什么时候能重新导出对账？"

客服把反馈记在工单 **CS-0317**。订单客服 Agent 担任 Router，替客服跟进这张工单。要回答商户，它得先向研发查清订单去了哪里，再确认修好的文件确实能供财务对账。

### 3.1 第一问：少的是一笔订单，还是一行导出？

Router 把订单号和导出文件交给**复现 Worker**，同时请另一个 **兼容性 Worker** 去找财务平时对账的旧样表。

这两件事没有依赖关系，可以并行。

复现结果很快出来：导出程序**每页取 1,000 笔，读完第一页就停了**。第 1,001 笔还在订单系统里，只是没写进文件。

到这里，客服已经可以先回答商户第一问："订单还在，先别用这份文件结账。"

```mermaid
sequenceDiagram
    autonumber
    participant U as 商户 / 客服
    participant R as Router（主 Thread）
    participant W1 as 复现 Worker
    participant W2 as 兼容性 Worker
    participant W3 as 修复 Worker
    participant CI as 研发 CI
    participant G as 工单接入服务

    U->>R: 1001 笔订单，导出只有 1000 行
    R->>W1: start_job 复现漏行
    R->>W2: start_job 找财务旧样表
    W1-->>R: 分页只读了第一页，订单仍在
    R-->>U: 先答复：订单还在，别用这份文件结账
    W2-->>R: 旧样表（对账格式基线）
    R->>W3: 派修复任务（附旧样表）
    U->>R: 财务补充：按列号取值，列名顺序别动
    R->>W3: update_job（STEER / ENQUEUE）
    W3-->>R: 第二版提交 + 回归检查名
    R->>G: 写入等待记录（提交标识 + 检查名）
    Note over R: Router 结束本轮，服务重启
    CI-->>G: 第二版回归通过（验签、比对提交与检查名）
    G->>R: 提交结果，唤醒主 Thread
    R->>W3: 派评审 Worker 重跑导出
    W3-->>R: 1001 笔齐全、表头一致
    R-->>U: 可重新导出对账（待上线通知）
```

### 3.2 第二问：为什么非要等第二版修复？

这里有个特别容易被做错的地方。

修复 Worker 刚把翻页修复送去测试，财务就在项目群里补了一句："**月结脚本按列号取值，列名和顺序都别动。**"

Router 把这条要求交给**原来的修复 Worker**。Worker 用旧样表补上表头检查，提交第二版补丁。

于是出现了一个反直觉的结论：

> 第一版即使通过测试，也只验证了订单能导全。财务真正关心的**列名和顺序是否仍与旧表一致**，必须等第二版的结果。

这就是我一直强调的"**验收条件要前置**"。如果你只盯着"功能对不对"，很容易通过一版"技术上正确、业务上不可用"的修复。翻页修好了，字段顺序变了，月结脚本直接按列号取错值——这种事故在数据平台里一点都不稀奇。

工单接入服务把 CS-0317 与第二版提交及其回归检查关联起来。Router 可以告诉客服"正在等新版测试"，然后结束本轮。研发的 CI 在后台继续跑，接入服务负责接收通知。到了复查时间还没消息，接入服务就按工单里记下的版本去 CI 核实。

### 3.3 服务重启：接班的实例凭什么接着办？

测试排队时，运行 Router 的服务重启了。

接班实例做的事非常"分布式系统"：从工单的**等待记录**里读到"等第二版的回归检查"。先到的通过通知属于第一版，与等待记录不符，工单继续等。等到第二版通过，Router 才请评审 Worker 对着这次提交重跑导出，并把核实结果写回 CS-0317。

```mermaid
flowchart LR
    A["原 Router 实例<br/>登记等待条件后重启"] -->|"写入"| B[("共享工单记录 CS-0317<br/>等待第二版提交的订单导出回归结果")]
    B -->|"读回"| C["接班 Router 实例<br/>等到匹配的测试结果再委派评审"]
    C --> D["评审 Worker<br/>按指定提交重跑导出"]
    D --> E["结果写回 CS-0317"]
```

两条通知都是"通过"，处理却完全不同。**判据不是通知的内容，而是工单里记录的期望**：提交标识 + 检查名。

这一段是整个案例里我最欣赏的设计。它把"什么算完成"从模型的判断，变成了可持久化、可校验的**等待条件**。

### 3.4 什么时候算办结？

客服终于能回答商户第二问："新版本已经能导出全部 1,001 笔，列名和顺序也跟旧表一致。修复还在等维护者批准，正式上线后我会通知您重新导出。"

注意，这时研发的评审已经结束，但**客服的工单仍然开着**。要等商户收到上线通知、重新导出并确认对账成功，才算办结。

这个细节很真实：**技术任务的完成 ≠ 业务目标的完成**。很多 Agent 系统在这里翻车，是因为它把"工具返回成功"当成了"业务闭环"。

---

## 四、AgentScope Durable：三层对象，把"接着办"变成机制

前面的协作里有一个容易被忽略的间隔：主 Agent 已经答复用户，它派出去的工作才刚开始。过一会儿，另一个 Agent 交回结果，主 Agent 要能找到当初的目标，接着做决定。

在 AgentScope 里，职责是这么分的：

- **Harness**：定义一个 Agent 怎么工作、能调用哪些工具和子 Agent；
- **Durable**：把任务归属、执行进度和等待条件保存下来，让下一轮能接着上一轮的结果继续。

### 4.1 Session / Thread / Turn / Job：四种生命周期

原文这张表值得逐字读。我按自己的理解补了"为什么需要这一层"：

| 对象 | 在运行中负责什么 | 为什么必须有它 |
| --- | --- | --- |
| **Session** | 应用用命名空间 + 业务标识找回同一次业务会话；创建时创建主 Thread；同一 Session 可容纳多条 Thread，并提供统一的事件时间线 | 让工单号成为跨轮次、跨实例的**稳定入口** |
| **Thread** | 保存一个 Agent 能接着用的对话历史、检查点和**有序任务队列**；同一 Thread 依次推进各个 Turn，不同 Thread 可并行 | 上下文隔离的边界，也是并行度的单位 |
| **Turn** | 一次提交后可追踪的执行；可包含多次推理和工具调用，也可能停下来等审批；恢复后仍是原来的 Turn | 让"这一轮做到哪"有身份、可检查点 |
| **Job** | 一次异步委派的登记记录，绑定子 Thread 和受理的首个子 Turn | 让父 Agent 可以先走，结果还能找回来 |

这里有个很关键的设计判断：**Turn 属于 Thread，Thread 属于 Session，而 Job 是跨层的"委派凭据"。**

同一 Thread 内 Turn 串行；不同 Thread 并行。这一个约束就解决了很多并发问题——你不需要在同一个对话历史里同时处理两条推理链，因为那本来就不该发生。

```mermaid
graph TD
    S["Session<br/>命名空间 + 业务标识（如 customer-service / CS-0317）"]
    S --> MT["主 Thread<br/>Router：目标、验收条件、已派任务"]
    S --> ST1["子 Thread<br/>复现 Worker"]
    S --> ST2["子 Thread<br/>修复 Worker"]
    S --> ST3["子 Thread<br/>评审 Worker"]
    MT --> T1["Turn 1"]
    MT --> T2["Turn 2（可能是后台 Turn）"]
    ST1 --> J1["Job：复现导出漏行"]
    ST2 --> J2["Job：修复翻页并核对表头"]
    ST3 --> J3["Job：按指定提交重跑导出"]
    J2 --> ST2T1["子 Turn 1：第一版"]
    J2 --> ST2T2["子 Turn 2：第二版（ENQUEUE 续办）"]
```

### 4.2 平时的调用长什么样

正常对话走 `session.submit(...)`，输入进入主 Thread。

如果当前 Turn 还没结束，运行时可以先收下新消息，排到当前 Turn 之后。要给正在运行的这一轮补充条件，可以显式发出**指导（steer）**，让 Agent 在下一次推理时读到它。

这个"排队 vs 插话"的区分非常实用。业务里经常遇到：用户刚发完需求，立刻补一句"对了，别动表头"。这两句话的语义不同——前者是一个新 Turn，后者是对当前 Turn 的约束。

### 4.3 同步与异步子 Agent 的差别，落在执行顺序上

- **同步委派**：父 Turn 留在工具调用处等子 Agent 答复。
- **异步委派**：Durable 登记一份 **Job**，创建子 Thread 并受理首个子 Turn，然后把 Job ID 交还父 Agent。

此时子任务可能还在排队，父 Agent 已经可以答复用户、结束本轮。

两个容易被忽略的细节：

1. **子 Agent 的角色可以重复使用**，每次新派工都有自己的 Job；
2. 给同一份工作追加一步，可以**沿用原 Job 和子 Thread**，再开一个子 Turn。

第 2 点就是 CS-0317 里"财务补充列名要求后交给原来的修复 Worker"的机制基础。不是重新派一个活，而是在同一份工作需要追加约束时，续办原 Job。

### 4.4 主 Thread 上的 Router，如何与 Worker 配合

先定下来的是**谁对业务方负责**：Router 使用主 Thread，记住用户目标、已派任务和仍欠缺的证据。

开发者用 `SubagentDeclaration.async` 声明各个 Worker 的职责，用 `.subagents(...)` 挂在 Router 上，各角色分别配置模型、工具、权限和工作区。宿主只需注册一次 Router 根定义，再调用 `runtime.start()` 启动调度。

> 原文的代码片段，我整理成可读的 Java 形式（原文为连载式排版，逻辑不变）：

```java
Supplier<HarnessAgent.Builder> reproduce = () -> HarnessAgent.builder()
        .name("reproduce")
        .model(model)
        .toolkit(exportTools.get());   // 查验导出的工具集

// orderSupport / compatibility / fix / review 四个工厂同类型，
// 分别配置各自的提示词、工具和权限
var router = HarnessAgent.definition("orders-router", "v1", orderSupport)
        .subagents(List.of(
                SubagentDeclaration.async("reproduce", "复现导出漏行", reproduce),
                SubagentDeclaration.async("compatibility", "找财务对账旧样表", compatibility),
                SubagentDeclaration.async("fix", "修复翻页并核对表头", fix),
                SubagentDeclaration.async("review", "按指定提交重跑导出", review)));

DurableRuntime runtime = DurableRuntime.builder()
        .backend(backend)   // 共享持久后端
        .harness(AgentScopeAdapter.forHarness(router))
        .build();
runtime.start();
```

Router 通过一组工具管理 Job，这套语义我觉得比很多框架都完整：

| 工具 | 语义 | 使用场景 |
| --- | --- | --- |
| `start_job` | 派工，立即返回 Job ID | 并行取证、耗时任务 |
| `list_jobs` | 找回已派任务 | 团队问进度 |
| `get_job` | 读某项任务的状态或完整结果 | 需要细节证据 |
| `update_job` | 指导活动子 Turn / 同子 Thread 续办 / 中断并安排替代任务 | 需求变更 |
| `cancel_job` | 显式停止对应 Job | 业务方撤回委派 |
| `await_job` | 带时限等待某个结果 | 下一步确实依赖它 |

几个设计要点值得记下来：

- 可以独立取证的 Worker 各拿一个 Job，**谁先做完谁的证据先可用**；
- 即使派工的父 Turn 已经结束或被取消，**已受理的子任务仍有自己的生命周期**；
- `update_job` 对运行中的子 Turn 用 `STEER`，对已结束的用 `ENQUEUE` 在同一子 Thread 续办，必要时中断当前轮并安排替代任务。

"父 Turn 结束了，子任务还活着"这一条，正是异步架构与"假异步"的分水岭。很多实现只是把工具调用丢进线程池，父流程一取消，子任务就被连带杀掉，结果永远回不来。

### 4.5 结果怎么回来：先持久化，再决定给谁看

这一节是全文技术含量最高的部分，也是原文图 4 想表达的核心。

子 Turn 结束时，Durable **一起提交终态和待投递的完成通知**。父收件箱按**子 Turn ID 去重**，保存成功后才确认投递。

Router 收到的不是一坨日志，而是：任务身份、状态、简短预览。详细日志留在子 Thread，按需取回。

```mermaid
flowchart TD
    A["子 Turn 提交终态<br/>+ 待投递完成通知"] --> B["父 Thread 收件箱<br/>按子 Turn ID 去重<br/>保存成功后才确认投递"]
    B --> C{"父 Thread 当前状态"}
    C -->|"执行中"| D["通知进入待处理输入<br/>下一次模型推理读取"]
    C -->|"空闲 · 宿主允许唤醒 · 队列为空"| E["在原主 Thread 受理一个后台 Turn"]
    C -->|"等待人工审批"| F["保留通知<br/>审批回应后恢复原 Turn"]
    D --> G["本轮即可使用子任务结论"]
    E --> H["无需用户再发消息"]
    F --> I["下一次推理边界读取结果"]
```

三种状态的差异，本质上是在回答：**这份结果应该打断谁？**

- Router 正忙：当前 Turn 在下一次推理前读到通知，不额外开轮次；
- Router 已答复、队列也空了：如果 Job 请求了完成唤醒且宿主允许，Durable 会在原主 Thread 上受理一个**后台 Turn**；
- 队列里已有用户请求：**用户 Turn 优先**；
- 父 Turn 正等人工审批：结果先保留，原审批仍由有权的人回应。

一个很容易被误读的点：**两轮之间可以没有任何模型调用。** 宿主继续接收用户输入和任务通知，只有出现需要 Router 判断的新情况，才再次运行它。这不是"Agent 一直在思考"，而是"基础设施一直在值守，模型按需上工"。

这也解释了为什么我一直不建议把 Agent 做成"永远在跑的循环"。**常驻的应该是事件驱动的运行时，不是模型的推理调用。**

### 4.6 谁能接手下一轮：状态放在哪，决定恢复能力

| 部署形态 | 可用的机制 | 边界 |
| --- | --- | --- |
| Standalone Harness | `agent_spawn(timeout_seconds=0)` 在进程内启动后台子任务 | 随进程退出失效 |
| 单机宿主 + 消息总线 | `MessageBus` + `WakeupDispatcher`，任务可请求通过 Gateway 唤醒本机父会话 | 仍受单机范围限制 |
| 分布式 | `DistributedStore` 装配共享状态、任务仓库和消息组件 | 本地执行句柄仍随进程退出失效 |
| 跨机接管 | Durable 保存执行与投递进度，副本共享持久后端，加载任务绑定的定义版本，并能访问工作区和产物 | 远端已受理任务需保存任务 ID 才能再查 |

原文的 Brain / Hands 分离拓扑值得单独说一句：

```mermaid
flowchart TD
    subgraph Brain 副本池
        A["节点 A<br/>修复子 Agent"]
        C["节点 C<br/>接管父或子 Turn"]
        B["节点 B<br/>Router"]
    end
    subgraph 共享 PostgreSQL
        S1[("子 Thread 发件箱")]
        S2[("父 Thread 收件箱")]
    end

    A -->|"提交 Job 结果"| S1
    S1 -->|"Durable 投递 / 补投"| S2
    S2 -->|"主动唤醒父 Turn"| B
    C -.->|"从检查点恢复"| S1
```

- **Brain** 副本按 Turn 领取工作，运行 Router 或 Worker 的模型推理，推进执行状态；
- **Hands** 承接耗时工具操作（沙箱改代码、跑测试），再把输出交还 Brain；
- 节点 A 收到 Hands 的结果并提交子 Turn 时，最初运行 Router 的机器可能已经下线；
- 只要子结果已提交，其他副本就能继续投递；后台 Turn 已开始执行的，接管者从该父 Turn 的**检查点**继续；
- 生产部署可由 Brain 从 PostgreSQL 发现就绪工作，也可以用 RocketMQ 通知 Brain 领取；
- Worker 由另一团队独立部署时，可把同一个 Worker 名称绑定到远端 Agent，父端凭持久记录中的远端任务身份取回结果。

看到 PostgreSQL 和 RocketMQ 这两个名字，我反而踏实了。这说明它没有发明一套新的分布式原语，而是把成熟的**事务性发件箱、租约、检查点、幂等消费**搬到了 Agent 领域。这套东西在生产环境里被验证了十几年。

---

## 五、把 CS-0317 接进来：一张工单可以接收多次输入

接入的关键是**用工单号标识同一个 Session**，让这些相隔几轮、甚至跨过一次服务重启的消息都回到同一个 Router。

```java
var key = new SessionKey("customer-service", "CS-0317");
DurableSession ticket = runtime.createSession(key, "orders-router");

// requestId 由应用指定（1～256 个字符），可直接用来源系统的事件 ID。
// 冒号分段只是本例的写法。同一 Thread 内，新事件用新 ID，重试沿用原 ID 和原内容。
DurableTurn opened = ticket.submit("support:CS-0317:opened",
        "后台有 1,001 笔订单，导出表只有 1,000 笔。少的那笔还在吗？");

// 稍后，项目群收到财务消息，按工单号找回同一个 Session
runtime.getSession(key).submit("finance:msg-1755",
        "月结按列号取值，请保留原来的列名和顺序。");
```

这段代码里藏着两个非常重要的工程约定：

1. **Session 的 key 是业务标识**，不是随机 UUID。这样才能"按工单号找回来"。
2. **requestId 由应用指定且可重放**。同一事件重投时，能取回原 Turn，而不是又开一轮。

第 2 点就是标准的**幂等键**。做消息系统的同学应该很熟：上游重试是常态，Agent 侧必须能识别"这不是新需求，是同一条消息又来了"。

### 5.1 外部测试通过后，谁来唤醒 Router？

Worker 的完成通知由 Durable 投递。但**研发 CI 的通知不归 Durable 管**，它由工单接入服务接收。

修复 Worker 交回第二版提交后，接入服务把**提交标识和回归检查名**写进 CS-0317 的持久等待记录，Router 就可以结束本轮。

接入服务先验签，再按仓库和变更单找到对应工单。期望的提交和检查名来自工单，实际值和通过状态来自 CI：

```java
if (passed && expectedCommit.equals(commit) && expectedCheck.equals(checkName)) {
    runtime.getSession(key).submit("ci:" + checkRunId,
            "提交 " + commit + " 已通过订单导出回归，请评审这一版。");
}
```

第一版即使通过，也不会产生评审 Turn。服务重启后，接班实例从共享存储读回这条等待记录。如果通知迟到，接入服务按记录向 CI 复查，仍用**同一个检查运行 ID** 提交结果。

这段逻辑我建议每个做 Agent 接入的人都抄一遍。它同时做到了四件事：

- **验签**：确认回调来源可信；
- **关联**：按仓库和变更单找回工单，而不是靠猜；
- **比对**：期望值来自持久记录，不是模型记忆；
- **幂等**：重放用同一个检查运行 ID。

### 5.2 离线示例验证了什么

原文提到仓库里的离线示例可以用**两个 JVM** 体验交接：

- 第一个进程派出两个调查 Job、接收财务补充后退出；
- 第二个进程从同一个 SQLite 后端恢复，Worker 的完成通知唤醒 Router；
- 评审 Worker 核对候选 SQL 的摘要，并实际导出 1,001 行；
- 示例运行到"**候选修复已验证，等待批准**"为止。

之所以停在这里，是因为后面的 CI 回调、发布通知、客服工单写回，要由接入应用提供。这个边界划得很克制——**框架负责执行连续性，业务负责外部世界的对接。**

---

## 六、我的判断：Super-agent 适合什么，不适合什么

聊完架构，说点实战里更值钱的东西。

### 6.1 适合上 Super-agent 的三个信号

1. **任务天然可切分**：复现、找基线、修复、评审，各自有独立工具和上下文；
2. **等待是常态**：测试要跑、审批要等、外部系统回调要等，且等待期间用户还想干别的；
3. **证据链要留痕**：出了问题得能说清"哪份结论支撑了哪个决定"，日志和证据不能混在主对话里。

### 6.2 不该上 Super-agent 的三个场景

1. **强串行、无等待的短任务**：一步接一步几秒钟跑完，加一层 Job 只是增加调试成本；
2. **结果必须立刻用于下一句回答**：那就同步等，别为了"异步"而异步；
3. **没有持久化后端的团队**：异步一旦跨进程，就必须有地方存 Job、等待条件和收件箱。没有这个，异步只会变成"结果随机丢失"。

### 6.3 三本必须持久化的账

不管用不用 AgentScope，只要你想做跨会话、跨实例的 Agent，这三本账必须落库：

| 账本 | 记什么 | 丢了会怎样 |
| --- | --- | --- |
| **任务归属账** | 哪个 Job、哪个子 Thread、绑定的 Agent 定义版本 | 重启后不知道活派给谁了 |
| **等待条件账** | 在等什么事件、期望的提交/检查/版本号 | 收到通知也判断不了是不是自己要等的那个 |
| **副作用回执账** | 已经发到外部系统的写操作及其业务标识 | 恢复后重复提交，或者永远悬空 |

第三本账最容易被忽略。原文说得很明确：对于**已经发到外部系统、却来不及记下回执的写操作，接班者还要凭业务标识核实外部结果**。这就是分布式事务里经典的"先查后写"，只不过对象从数据库变成了 CI、工单系统、发布平台。

<pre style="background:#f6f8fa;padding:16px;border-radius:6px;overflow:auto;font-size:13px;line-height:1.6;">
[Turn 领取] ──▶ [执行边界提交检查点] ──▶ [调用外部系统] ──▶ [记录回执]
                        │                      │
                        │                      └─ 跨实例恢复时：凭业务标识核实
                        └─ 进程退出后：租约到期，其他实例加载定义版本后接管
</pre>

### 6.4 一个被低估的收益：主会话变干净了

做 Agent 久了会发现，**上下文被污染比上下文不够更致命**。

Worker 的几十页资料、几百行测试日志，不该进主会话。Router 只需要知道"这个任务在跑、证据在哪、什么条件下算完成"。原文说"完整的日志留在各自会话里，遇到疑问再沿引用追查"，这句话背后的成本模型是：

- 主会话 token 少 → Router 判断更稳、更便宜；
- 证据在子 Thread → 需要时精确定位，不需要时不占上下文。

这和我们做微服务治理的逻辑一模一样：**服务之间传引用，不传大对象。**

---

## 七、总结

回到开头那个问题：多会话切换的注意力税，怎么解？

AgentScope 的答案是三层：

1. **角色层**：Router 对业务负责，Worker 各自执行，各自保留上下文；
2. **调度层**：异步 Job 让 Router 在任务受理时就能返回，不必被最慢的子任务占住；
3. **状态层**：Session / Thread / Turn 提供身份与检查点，Durable 把任务状态、执行进度和待投递通知存在共享后端，实例退出后由接班人从最近一次已提交的检查点继续。

CS-0317 这张工单把三层的价值都演了一遍：

- 复现结果一回来，客服就能先回答"订单还在"；
- 财务补充验收条件，Router 交给原来的修复 Worker 续办，第二版同时验证订单数、列名和顺序；
- 服务重启，接班实例凭等待记录继续等第二版结果，商户无需重新报障；
- 技术评审结束不等于工单办结，业务闭环才算。

<div style="background-color: #1e1e1e; color: #00ff00; font-family: 'Courier New', Courier, monospace; border-radius: 8px; padding: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.3); margin-bottom: 30px; margin-top: 20px; position: relative; overflow: hidden;">
    <div style="display: flex; align-items: center; margin-bottom: 15px; padding-bottom: 10px; border-bottom: 1px solid #333;">
        <div style="display: flex; gap: 8px; margin-right: 15px;">
            <div style="width: 12px; height: 12px; border-radius: 50%; background-color: #ff5f56;"></div>
            <div style="width: 12px; height: 12px; border-radius: 50%; background-color: #ffbd2e;"></div>
            <div style="width: 12px; height: 12px; border-radius: 50%; background-color: #27c93f;"></div>
        </div>
        <div style="color: #ccc; font-size: 0.9em;">bash</div>
    </div>
    <div>
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> 判断交给模型，状态交给存储，投递交给运行时。三件事混在一起，Agent 就永远只能"演示"；拆开之后，它才敢接生产流量。<span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
    </div>
</div>

原文提到 AgentScope 2.1.0-beta2 已可试用。我给的建议是：**先从一张"需要跨轮次、会重启、要等外部回调"的真实工单开始**，别从演示 Demo 开始。因为这类场景会把三本账的问题一次性暴露出来，改完就是一套能上生产的地基。

相关问题可以继续读官方这几篇：

- 《AgentScope Durable：让企业 Agent 持续、可靠地运行》
- 《Durable Agent 详解：如何让 Agent 在云端长期稳定运行》
- 《从 Personal Agent 到企业智能体：AgentScope 的 Agent as a Service 架构》
- AgentScope Java 官网：<https://java.agentscope.io/v2/en/intro>
- GitHub 仓库：<https://github.com/agentscope-ai/agentscope-java>
- Super Agent 示例：<https://github.com/agentscope-ai/agentscope-java/blob/main/agentscope-examples/super-agent/README.md>
- Durable 部署架构的三种拓扑：<https://github.com/agentscope-ai/agentscope-java/blob/main/docs/dev/zh/docs/harness/durable-deployment.md>
