---
layout: post
title: "阿里云 Kafka 推出 Streaming Agent：消息一到，AI 开工！"
subtitle: "从 Agent SQL 到 AI_RUN_AGENT：把大模型、MCP 与向量检索接进实时消息流，聊聊事件驱动 AI 的正确打开方式"
date: 2026-12-22 14:20:50 +0800
tags: [Kafka, Streaming Agent, Agent SQL, 实时流计算, 事件驱动AI]
keywords: "森林有鱼, 有鱼智界, CK·黄, 终身学习, AI员工, AI, 人工智能, 技术分享, Kafka, Streaming Agent, Agent SQL, 实时流计算, 事件驱动AI"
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
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> tail -f kafka://alerts <span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
        <p style="margin: 5px 0; line-height: 1.6; color: #ccc;">{"time":"10:00","line":"A","latency_ms":"12 -> 180"}   # 告警已经到了</p>
        <p style="margin: 5px 0; line-height: 1.6; color: #ffbd2e;">值班员：还在翻拓扑、查变更记录、找运维手册……</p>
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> 事件都在 Kafka 里了，为什么还要等人来问 AI？ <span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
    </div>
</div>

“告警已经到了，可研判才刚开始。”

这句话，做过值班和运维平台的同学大概都不陌生。一条网络告警进来，值班员要先判断影响范围、翻查最近的配置变更、再去运维手册里找排查步骤；哪怕旁边就摆着一个 AI 聊天助手，也得有人先把问题和上下文整理好“喂”给它。更麻烦的是，如果每个场景都想接 AI，就得各自再开发一套服务，把消息消费、模型调用、外部查询、结果回传统统实现一遍。

可现实是，**告警、订单、工单这些业务事件，早就已经在 Kafka 里实时流转了**。既然“业务已经变了”这件事本身就以消息的形式躺在那儿，为什么还要让 AI 一直等人提问？

阿里云云消息队列 Kafka 版新推出的 **Streaming Agent**，就是在回答这个问题：开发者可以用 SQL 把 AI Agent 直接接进已有的 Kafka 消息流，**由业务事件触发 AI 处理，再把有依据的结果写回业务系统**。

读完本文，你会拿到三样东西：

1. 对“事件驱动 AI”这件事的**架构级理解**：Streaming Agent 到底把 Agent 嵌在了哪一层；
2. 一套**完整可复用的处理链路**：SQL 筛选、Agent 推理、MCP 查业务、Milvus 查知识、结果回写与下游校验；
3. 一份来自一线视角的**落地建议与冷静边界**：哪些场景值得上，哪些坑必须提前想清楚。

## 一、为什么 AI 应该被“事件”驱动，而不是被“人”驱动

在聊新功能之前，先站在分布式系统的老本行上把问题看透一层。

过去两年，我们接入大模型的主流形态是 **请求—响应（Request-Response）**：人提问、模型回答。这个模式适合“人已经知道要问什么”的场景。但企业里的很多工作，恰恰是“**人还没意识到要问，事情就已经发生了**”：

- 一条线路延迟升高；
- 一个订单状态发生变化；
- 一张新工单被提交。

这些事件天然是 **流式、持续、事件驱动** 的，而聊天机器人是 **同步、人工触发、无状态** 的。两者之间有一道结构性的错配：

- **触发机制错配**：事件的源头是 Kafka Topic，而不是人的对话框；
- **上下文错配**：处理事件需要的上下文（拓扑、变更记录、手册）散落在多个系统里，靠人工搬运；
- **工程重复**：每个场景各写一套“消费 + 调模型 + 查外部系统 + 回写结果”的胶水服务，维护成本随场景数线性上涨。

我的判断是：**事件驱动是 AI 落地企业流程的更自然形态**。原因很简单——企业的实时性本来就建立在消息队列之上，Kafka 已经是事实上的“业务神经中枢”，让 AI 直接挂在这个中枢上“听消息干活”，比在每个业务系统前面再接一层聊天窗口要干净得多。

## 二、Streaming Agent 的架构：把 Agent 嵌进流任务的 SQL 里

先看整体链路。阿里云云消息队列 Kafka 版本身就提供内置流计算能力，可以在 Kafka 集群中直接运行流处理任务，对消息做实时过滤、转换和聚合。Streaming Agent 是在这层流计算能力之上，**引入了 Agent SQL**——复用已有的 Kafka Topic，用 SQL 筛选消息、调用 Agent 分析、再把结果写回 Kafka Topic。

<div style="text-align: center; font-size: 1.2em; font-style: italic; color: #008AFF; margin: 40px 0 20px; padding: 20px; border-top: 1px dashed #ccc; border-bottom: 1px dashed #ccc;">
    “能用规则确定的事，不要交给模型猜；能用 SQL 过滤的消息，不要送进模型烧 Token。” —— CK·黄
</div>

整条链路可以拆成三步，我把原文里的架构图重新用 Mermaid 画一遍，更便于对照理解：

```mermaid
graph TD
    A["Kafka 输入 Topic<br/>接收业务事件"] --> B["流式 SQL<br/>筛选事件、准备上下文"]
    B --> C["AI_RUN_AGENT<br/>结合上下文生成建议"]
    C --> D["Kafka 结果 Topic<br/>写回调用状态与结果"]
    D --> E["下游系统<br/>核对格式、依据、时效性"]
    E --> E1["直接交付"]
    E --> E2["降级处理"]
    E --> E3["转人工复核"]

    subgraph 外部能力（按需接入）
        M1["Milvus 向量库<br/>检索手册片段"]
        M2["大模型<br/>理解与生成"]
        M3["MCP 工具<br/>查询业务状态（只读）"]
    end

    B <-.-> M1
    C <-.-> M2
    C <-.-> M3
```

### 第一步：SQL 筛事件——先做减法，再做智能

流任务先用 SQL 按业务规则过滤掉低优先级、信息不完整的消息，**只把必要字段传给模型**。

这一步看起来朴素，实则是最重要的工程约束。我在很多项目里见过反过来的做法：把所有事件一股脑塞给大模型，指望它“全都能理解”。结果就是 Token 账单飞涨、延迟抖动、输出还不稳定。Streaming Agent 把筛选放在模型之前，本质上是把**确定性逻辑留在确定性的地方**：

- 字段转换、固定规则、指标聚合 → 流式 SQL 就够了；
- 需要理解自然语言、查业务状态、检索知识 → 再交给 Agent。

### 第二步：Agent 理解事件，按需补充信息

流任务通过 Agent SQL 逐条读取 Kafka 消息，用 `AI_RUN_AGENT` 调用 Agent，由大模型完成分类、生成摘要或回答问题。补充信息的路径有三档，**按需组合，并非必选**：

- **消息自带信息就够**：Agent 直接处理，不引入任何外部依赖；
- **需要最新业务状态**：Agent 通过**预先授权的 MCP 工具**查询业务系统中的实时数据；
- **需要根据知识库回答**：流任务先将文本向量化（Embedding），再从 **Milvus 向量数据库**检索相关文档，把检索结果一并交给 Agent。

这里有个设计细节值得点赞：MCP 是“预先授权”的，而且原文的示例场景中刻意使用了**只读 MCP 工具**。这不是保守，而是成熟——**让模型的输出只做“建议”，而不是直接触发高风险动作**。

### 第三步：结果回到业务流程，并且必须可核对

Agent 的调用状态（status）和处理结果（response）会写回 Kafka Topic，下游系统检查**结果格式、事实依据和时效性**，再决定直接交付、降级处理还是转人工复核。

原文特别强调了一点：**建议避免让模型输出直接触发高风险操作**。这句话我完全认同。AI 在流程里的位置应该是“辅助研判 + 给出带依据的建议”，最终的处置权仍然在人或确定性的业务规则手上。

## 三、一个具体案例：收到告警时，不用再从零查起

回到开头“线路 A 延迟升高”的场景。用 Streaming Agent 跑起来是这样一条链路：

1. **SQL 先筛**：从告警流里筛出需要研判的告警（比如延迟超过阈值的线路事件）；
2. **Milvus 检索**：流任务从知识库中检索相关的排障手册片段；
3. **只读 MCP 查询**：Agent 通过 MCP 工具查询网络拓扑和近期配置变更；
4. **Agent 汇总**：把查询结果和手册内容一起交给模型，生成带出处的研判建议。

原文给的输入样本非常典型，能清楚看出“证据分工”：

| 证据来源 | 内容 |
| --- | --- |
| 原始告警 | 10:00 线路 A 延迟 12 ms → 180 ms |
| 拓扑查询 | 订单等 3 个系统经过这条线路，实际影响仍需核实 |
| 变更记录 | 09:52 线路 A 调整了路由策略，距告警发生仅 8 分钟 |
| 手册依据 | 《网络延迟排查手册》第 3.2 节建议对比变更前后的流量分布 |

最终的研判输出大致是：

> 「告警发生前，该线路有一项配置变更。建议先对照变更记录核查受影响范围；现有证据不足以确认根因。」

注意最后那句——**“现有证据不足以确认根因”**。这恰恰是我最看重的部分：好的 Agent 不是永远给一个“看起来确定”的答案，而是能在**查不到数据或证据不足时，明确指出哪些信息还有待核查**。

两类证据的分工也很清晰：**手册告诉你“这类问题该怎么查”，业务系统告诉你“这条线路现在是什么状态”**。前者是经验（向量检索），后者是现场事实（MCP 查询），混在一起才会出问题。

从工程收益看，这个案例解决的是三件事：

- **值班员**不用在多个系统间来回切换，影响范围、相关变更、手册出处、下一步建议可以汇总在一起，把时间花在分析与验证上；
- **应用团队**不用再单独搭一套消息消费与回传服务，已经在用 Kafka 的团队可以直接在流任务里完成筛选、调用、回写；
- **结果可追溯**：可以把原始事件标识和相关证据引用随结果传给下游，AI 输出更容易核对。

## 四、哪些业务值得优先接入？

原文给出的判断标准很务实：**事件持续发生，且处理过程需要理解自然语言、查询业务状态或检索相关知识，现有流程靠人阅读、查找、整理信息**。满足这些条件再考虑上 Agent；如果只是字段转换、固定规则告警、指标聚合，流式 SQL 就够了。

原文列举了三类典型场景：

### 4.1 工单智能分流

新工单进入 Kafka 后，Agent 根据标题和描述给出**类别及理由**。已有标注的历史工单可用于验证分类效果；上线初期，先让 Agent 提供分流建议，客服复核后再派单。

### 4.2 给 AI 助手接入只读查询

以订票场景为例：旅客询问余票、报价和改签条件时，咨询请求作为消息进入 Kafka，Agent 通过 MCP 向业务系统查询最新信息，再组织回答。**价格和库存由业务系统核验，订票、支付等交易操作沿用原有流程**——AI 负责“查和说”，不碰“改和付”。

### 4.3 告警辅助研判

也就是上一节的场景：只读 MCP 查询 + Milvus 检索组合，生成带出处的排查建议，辅助值班员判断和处置。

一个很重要的方法论是：**先识别业务缺什么信息，再决定是否引入外部工具或知识库**。不要一上来就堆工具、堆向量库，很多时候 Agent 拿到消息本身的信息就足够了。

## 五、落地路径与 Agent SQL 示例

### 5.1 前置条件与操作路径

使用 Streaming Agent 之前需要确认：

- 已开通云消息队列 Kafka 版的**流计算能力**，计算实例处于可运行流任务的状态；
- 已准备好 Kafka 实例以及输入、输出 Topic；
- 当前作业环境已提供可用的 **Chat 模型**。

操作上：登录云消息队列 Kafka 版控制台 → 选择计算实例所在地域 → 进入已部署的计算实例 → 创建流任务 → 在 SQL 编辑器中编写 Agent SQL。

### 5.2 Agent SQL 调用示例

以工单智能分流为例，以下 SQL 演示如何把 Agent 的调用状态与处理结果写入独立的 Kafka Topic（为便于阅读，省略了表、连接、模型和 Agent 的资源声明）：

```sql
INSERT INTO result_topic
SELECT t.request_id,
       a.status, a.response
FROM input_events AS t,
LATERAL TABLE(
  AI_RUN_AGENT(
    'ticket_agent',
    t.prompt,
    t.request_id
  )
) AS a(status, response);
```

几个必须注意的工程细节：

- **`request_id`** 是非空的业务请求标识，用于关联输入消息与处理结果，**但它不代替业务侧去重**。下游消费时，幂等与去重该做还得做；
- **调试运行与正式运行行为不同**：流任务正式运行后才会向目标 Topic 写入结果，调试运行仅用于查看部分处理结果；
- `LATERAL TABLE(...)` 这种写法对熟悉 Flink SQL 的同学应该很亲切——本质上就是把 Agent 调用当成一个返回多列的**表函数**，对输入流的每一行做一次展开。这个抽象很聪明：**Agent 在 SQL 眼里就是一个算子，而不是一套独立系统**。

### 5.3 上线前建议：先并行，再接管

原文给的上线建议非常符合我的一贯做法：**选一个已有人工处理流程、且有脱敏样本的场景，先把 Agent 的处理结果写入独立 Topic**，与人工处理结果并行对照，重点观察三个指标：

| 观察指标 | 说明 |
| --- | --- |
| **准确性** | Agent 的分类/研判结果与人工结果的一致率 |
| **端到端耗时** | 从事件发生到获得结果的耗时 |
| **单条成本** | 每条有效结果的模型调用成本 |

这三个指标都达标之后，再决定是否接入正式业务。**先影子运行，再逐步接管**，不要一上来就让 AI 直接写生产。

## 六、老兵视角：几点冷静思考

作为一个在分布式系统和大数据里泡了十几年的老兵，我想补充几点原文没展开、但落地时一定会遇到的思考：

1. **Agent 不应该替代流计算，而是补上流计算的“语义层”**。SQL 擅长确定性规则，模型擅长非结构化的理解与生成，两者是分工关系。原文那句“能用规则确定的事，不交给模型猜”，本质上是在划边界，而不是在贬低模型。
2. **证据链比答案更重要**。流任务里把原始事件标识、手册出处、查询结果随结果一起传给下游，才能让下游做“格式、依据、时效性”的三重校验。AI 输出进入业务流程，**可核对性就是安全性**。
3. **成本要从架构上省，而不是从模型上省**。SQL 前置过滤能直接减少不必要的模型调用；如果过滤条件写得好，Token 成本能降一个数量级。这比事后去买更便宜的模型有效得多。
4. **流任务里的外部调用要控制好“慢依赖”**。MCP 查询和向量检索都是网络依赖，在流场景里要留意超时与背压；好在流任务天然是异步消费，只要做好超时与降级，不让一个慢工具拖垮整个 Topic 的消费进度。
5. **人仍在回路里**。原文反复强调只读 MCP、避免模型输出直接触发高风险操作、转人工复核，这不是能力不足的妥协，而是当前阶段最务实的工程选择。

从更大的视角看，Streaming Agent 代表了一个值得关注的方向：**AI 正在从“应用层的一个对话框”，下沉为“数据流里的一个算子”**。当 Agent 能以流任务的形式嵌进 Kafka，它就变成了数据管道的一部分——可以被监控、被重试、被限流、被灰度，也被下游校验。对习惯了用 Kafka 构建实时架构的团队来说，这条路径的迁移成本，可能比想象中低得多。

<div style="text-align: center; font-size: 1.2em; font-style: italic; color: #008AFF; margin: 40px 0 20px; padding: 20px; border-top: 1px dashed #ccc; border-bottom: 1px dashed #ccc;">
    “让 AI 从对话框里走出来，站到数据流里干活——这才是事件驱动架构的下一站。” —— CK·黄
</div>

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
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> 把 AI 当成流任务里的一个算子，把证据链带回去，把最后决定权留给人。 <span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
    </div>
</div>
