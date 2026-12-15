---
layout: post
title: "从单次执行到持续在线：Persistent Agent 的工程解构"
subtitle: "解读阿里云智能体工程白皮书 v2 与 AgentScope Durable 的分层架构"
date: 2026-12-15 10:12:13 +0800
tags: [Persistent Agent, AgentScope, Durable Execution, Agent 工程, 智能体架构]
keywords: "森林有鱼, 有鱼智界, CK·黄, 终身学习, AI员工, AI, 人工智能, 技术分享, Persistent Agent, AgentScope, Durable Execution, Agent 工程, 智能体架构"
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
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> 写一个能跑一次 Demo 的 Agent 不难，难的是让它 7×24 小时在线、断线能续、崩溃能恢复、还会从反馈里改自己 <span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
    </div>
</div>

过去两年，我们见过太多“惊艳但短命”的 Agent 演示：一次对话里规划得头头是道，一旦涉及长耗时工具调用、进程重启、用户中途插话、多端协作，整个链路立刻原形毕露。问题的根源不在于模型不够聪明，而在于我们把 Agent 当成了“一次请求”，而不是“一段持续运行的服务”。

阿里云智能体工程白皮书 v2 的升级方向，恰好切中了这个转折点：Agent 正从**单次任务执行**走向**持续承担目标**的 **Persistent Agent**。这篇文章结合白皮书的最新思路与 AgentScope Durable 的工程实践，聊清楚三件事：

- Persistent Agent 到底“持久”在哪里，和传统 Workflow / 单轮 Agent 的本质差异是什么；
- 为什么“推理循环 + 上下文管理 + 持久执行”必须分三层解耦；
- 从框架能力走向完整持续服务链路，还差哪几块拼图。

## 一、什么是 Persistent Agent：从“执行一次”到“承担目标”

白皮书给出的演进判断非常克制但精准。所谓 Persistent Agent，并不是给 Agent 加个定时器，而是同时具备五个特征：

1. **持续在线**：进程可以休眠、重启、迁移，但会话状态不丢；
2. **围绕目标行动**：不是响应一次输入就结束，而是围绕一个长期目标反复推进；
3. **从反馈中改进**：能吸收执行结果、人工反馈、审查意见，动态调整后续行动；
4. **多人多端协作**：同一个任务可以被多人、多端接入，而不是绑定在某一个客户端连接上；
5. **可控的运行身份**：以明确的身份与权限执行，权限检查贯穿工具调用链路。

这几个特征叠加起来，一个显而易见的结论是：**Human-in-the-loop 的比重会持续下降**，但对工程系统的要求会被进一步放大。短期 Demo 可以靠“模型自己记住”，长期运行必须靠“系统可靠存储、可靠恢复、可靠重放”。

白皮书提到的 GPT 6.3 Astra Persistent Mode（Beta 版允许模型 24 小时不间断地自主推进任务、优化结果）是一个信号：一旦模型侧原生支持持久化模式，开源模型跟进只是时间问题，企业侧的工程挑战会从“模型能力问题”彻底变成“系统工程问题”。

```mermaid
graph LR
    A[单次任务 Agent] -->|长耗时 / 断线 / 需要人工介入| B[任务中断即失败]
    A -->|持久执行能力| C[Persistent Agent]
    C --> D[持续在线]
    C --> E[围绕目标推进]
    C --> F[反馈驱动改进]
    C --> G[多人多端协作]
    C --> H[可控运行身份]
    D --> I[Human-in-the-loop 比重下降]
    E --> I
    F --> I
    G --> I
```

## 二、三层解耦：推理循环、上下文管理、持久执行

AgentScope Durable 的核心设计思想，是把容易混为一谈的三件事拆成三层职责，应用按需组合：

| 层级 | 组件 | 核心职责 | 一句话理解 |
| --- | --- | --- | --- |
| 推理循环 | `ReActAgent` | 自主推理 → 行动 → 根据结果继续推理 | Agent 的“思考节奏” |
| 上下文管理 | `HarnessAgent` | 上下文压缩、长期记忆、工作区、Skills、子 Agent | Agent 的“工作记忆与装备” |
| 持久执行 | `Durable` | 任务受理、跨实例恢复、异步工具调用、持久等待、结果交付、事件重放与持久存储 | Agent 的“生命维持系统” |

这个拆法为什么重要？因为在单机 Demo 里，这三层往往糊在一起，看起来也能跑；但一旦遇到进程重启、网络抖动、长耗时任务，糊在一起的代码就会产生大量隐性状态耦合，几乎无法恢复到一致状态。**推理是纯逻辑，上下文是组织问题，持久化是分布式系统问题**——三者的失败语义、扩展方式和测试手段完全不同，理应采用不同的抽象。

```mermaid
graph TD
    subgraph 推理侧 Brain
        A[HarnessAgent<br/>上下文压缩 / 长期记忆 / 工作区 / Skills / 子 Agent]
        B[ReActAgent<br/>推理 → 行动 → 再推理]
        A --> B
    end
    subgraph 执行侧 Hands
        C[Durable<br/>受理 / 恢复 / 异步 / 持久等待 / 重放]
        D[Executor<br/>Sandbox 或外部系统]
        C --> D
    end
    B -->|工具绑定选择 Executor| C
    C -->|状态与输出| B
    D -->|事件 / 结果| A
```

白皮书对 Brain / Hands 的划分也很有启发：Durable 把推理侧称为 **Brain**，把工具执行侧称为 **Hands**。Brain 保留 Harness、上下文与决策过程，通过工具绑定选择 Executor；Hands 接收调用，管理原执行的状态与输出，并在对应的 Sandbox 或外部系统中完成工作。更关键的一点是：**模型发起工具调用前，仍然经过原生权限检查**——持久化不能让安全边界失效。

## 三、持久执行到底提供了哪些硬能力

抽象讲完，看具体能力项更实在。AgentScope Durable 在上述架构之上提供了几类能力，每一项对应的都是生产环境的真实痛点：

- **请求排队与执行中插话**：用户不必等当前步骤结束才能追加意图；
- **Session 断线重连与会话重放**：客户端断线不等于任务失败，重连后可恢复现场；
- **长耗时工具异步执行与精准恢复**：慢工具不再阻塞推理循环，中断后能精确定位恢复点；
- **长任务中断后的事件唤醒与自动认领**：任务不会因为某一个实例挂掉而“无人认领”；
- **用 Thread 同时推进修复与独立审查**：同一目标下拆分并行线程，修复与审查互不干扰。

这些能力背后的共同思想，其实在分布式系统领域早已成熟：**状态外置、事件溯源（Event Sourcing）、幂等重放、租约与认领**。我一直在强调一个观点：构建 Agent 能长期运行的骨架，本质上就是把“工作流引擎 + 状态机 + 消息队列”那套确定性工程手段，迁移到非确定性的模型推理之上。模型负责不确定性，框架负责把不确定性“框”在可恢复的边界内。

```mermaid
sequenceDiagram
    participant U as 用户 / 多端
    participant D as Durable
    participant B as Brain (ReAct + Harness)
    participant X as Hands / Executor
    U->>D: 提交任务 / 中途插话
    D->>B: 受理并排队
    B->>D: 发起长耗时工具调用
    D->>X: 异步执行
    X-->>D: 结果 / 中途状态
    Note over D: 进程重启或断线<br/>事件重放 + 精准恢复
    D-->>B: 唤醒并交付结果
    B->>B: 结合上下文与反馈继续推理
    B-->>U: 通过会话重放交付进展
```

## 四、框架只是开始：完整服务链路还缺什么

白皮书有一句非常清醒的判断：**仅仅从框架侧实现持久执行还远远不够**。一个完整的持续服务链路，至少还需要：

1. **推理能力**——模型本身的规划、工具使用与长期目标保持能力；
2. **上下文能力**——压缩、记忆、工作区与 Skills 的持续维护；
3. **应用提供的事件接入**——业务系统产生的信号要能唤醒 Agent；
4. **业务调度**——任务优先级、并发与资源隔离；
5. **消息交付**——面向多端、多人的可靠推送与回放。

也正是在这个意义上，Harness 的使命变得更加清晰：它不只是给模型套一根“缰绳”，而是要和 Model 一起相向而行。模型越强，系统对上下文组织、权限边界、持久状态的要求反而越高，而不是越低。

## 五、白皮书 v2 的框架：Build → Run → Observe → Govern

白皮书 v2 将按照 **Build → Run → Observe → Govern** 四个阶段展开，完整覆盖 Persistent Agent 的工程实践：

```mermaid
mindmap
  root((Persistent Agent 工程))
    Build
      推理循环
      上下文与记忆
      Skills 与子 Agent
    Run
      持久执行
      异步工具
      断线重连与事件重放
    Observe
      执行追踪
      状态与指标
      反馈闭环
    Govern
      运行身份
      权限检查
      审计与合规
```

值得注意的是开源白皮书本身的做法：发布两个多月，章节从 43 篇扩展到 76 篇，字数净增 21.8 万字，新增决策模型、Personal Agent、FDE 等专题。这种以开源方式快速迭代工程认知的做法，本身就呼应了主题——白皮书不是一套固定答案，而是一套可以随实践不断演进的工程共识。

## 六、一点经验与判断

从分布式架构和大数据系统的演进经验来看，新技术的成熟往往遵循同一条曲线：先是单点能力惊艳，然后靠工程体系补齐可靠性，最后沉淀为基础设施。Agent 领域正在从第一阶段跨入第二阶段，标志就是“持久执行”开始成为核心议题。

我的几点判断：

- **状态管理是分水岭**：能正确处理“中断—恢复—重放”的 Agent 系统，和只能跑一次的 Demo，是两个物种；
- **分层比框架重要**：把推理、上下文、持久执行解耦，才能在模型快速迭代时保持系统稳定；
- **安全边界不能因持久化而妥协**：原生权限检查必须贯穿工具调用，运行身份要可控可审计；
- **Observe 和 Govern 别留到最后**：可观测与治理不是上线后的补丁，而是 Persistent Agent 能否进入生产的前提。

<div style="text-align: center; font-size: 1.2em; font-style: italic; color: #008AFF; margin: 40px 0 20px; padding: 20px; border-top: 1px dashed #ccc; border-bottom: 1px dashed #ccc;">
    “模型负责不确定性，工程负责把不确定性关进可恢复的边界里。” —— CK·黄
</div>

## 总结

Persistent Agent 的意义，不只是让 Agent 跑得更久，而是重新定义了智能体工程的关注点：从提示词与单次编排，转向持久执行、上下文治理、可观测与权限控制。AgentScope Durable 的三层职责划分（ReActAgent / HarnessAgent / Durable）和 Brain-Hands 模型，给出了一个清晰可落地的参考解；而白皮书 v2 的 Build → Run → Observe → Govern 框架，则把这条路径拉成了完整的工程地图。

领域仍在快速变化，真正值得积累的不是某个版本的答案，而是那套能随实践持续演进的工程认知。

> 参考：阿里云智能体工程白皮书（开源仓库 `aliyun/ai-agent-handbook`）及原文《AgentScope Durable 与 Persistent Agent 工程实践》。
