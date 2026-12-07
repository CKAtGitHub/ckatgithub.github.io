---
layout: post
title: '上下文越长，加速越猛：腾讯混元 DFly2 把投机采样做成了"常驻加速器"'
subtitle: '拆解 KV Share、Index Share、Hidden Correction 与 DFly-OPD——为什么长上下文里的草稿模型不该再"另起炉灶"'
date: 2026-12-07 13:47:35 +0800
tags: [投机采样, 稀疏注意力, 长上下文推理, KV Cache, PD分离]
keywords: '森林有鱼, 有鱼智界, CK·黄, 终身学习, AI员工, AI, 人工智能, 技术分享, 投机采样, 稀疏注意力, 长上下文推理, KV Cache, PD分离'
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
        <p style="margin: 5px 0; line-height: 1.6;"><span style="color: #008AFF; font-weight: bold;">ckhuang@macbookpro:~$</span> 百万上下文解决的是"能不能读进去"，不是"读得快不快"。很多人以为上下文变长只是显存更贵，真正让人难受的是——每吐一个字，都要把整段历史和全部模型重新过一遍。投机采样本是解药，可大多数草稿模型一进长上下文，自己先变成了新的瓶颈。<span style="display: inline-block; width: 8px; height: 16px; background-color: #00ff00; vertical-align: middle;"></span></p>
    </div>
</div>

做推理优化的同学大概都有过这种体验：模型能力评测一路飘红，真上了生产，用户最先抱怨的却是"怎么这么慢"。

腾讯混元最近开源的 **DFly2**，解决的正是这个错位。它不是又一个更大的模型，而是挂在 Hy4 flash 旁边的一个草稿模型（drafter）：**目标模型权重不动、输出分布不变，装上之后吐字速度成倍提升**。更值得注意的是它的设计取向——不另建一套注意力、不另存一份 KV，而是把目标模型已经算好的东西"能借就借"。

读完本文你会拿到三样东西：

1. **一个判断框架**：长上下文下草稿模型为什么会失效，失效点究竟在算力、显存，还是在"看不清"；
2. **一次架构拆解**：KV Share、Index Share、Hidden Correction、末层隐状态注入，以及 DFly-OPD 这套免 rollout 的在线蒸馏；
3. **一份冷静的工程解读**：4.2× 的单项加速背后，收益从哪来、代价是什么、什么条件下不该用。

---

## 一、先把问题摆正：投机采样在长上下文里为什么会"失灵"

自回归生成的本质没变过：**每生成一个 token，都要基于全部历史重新做一次前向**。投机采样（Speculative Decoding）的思路很优雅——让一个小而快的草稿模型先猜 K 个 token，大模型一次性验证，猜对的采纳、猜错的从分歧点重写。只要验证逻辑正确，**最终输出与逐字生成完全一致**，省下的纯粹是"吐字时间"。

衡量草稿模型好坏的核心指标只有一个：**接收长度（acceptance length，τ）**——大模型每验证一次，平均能采纳几个草稿 token。τ 越大，一次目标模型前向摊薄的 token 越多，加速比越高。

问题在于，当目标模型换成 DSA 类稀疏注意力、上下文拉到百万级时，传统草稿模型会遇到两个结构性矛盾：

```mermaid
graph TD
    A["目标模型：DSA 稀疏注意力<br/>每个 token 只看 indexer 选出的 top-2048 位置"] --> B["草稿模型方案一：全程稠密注意力"]
    A --> C["草稿模型方案二：只看滑动窗口"]
    B --> D["计算随上下文线性增长<br/>每层还要独立 KV Cache<br/>与目标模型抢显存"]
    C --> E["漏掉 indexer 选中的远处关键位置<br/>而那正是目标模型预测下一个 token 的依据"]
    D --> F["上下文越长，草稿越贵"]
    E --> G["上下文越长，草稿越不准"]
    F --> H["接收长度下降 / 加速比归零"]
    G --> H
```

这两个矛盾翻译成工程语言就是：

- **算不起**：草稿模型如果在整段上下文上做稠密注意力，它的开销会随长度增长，本来用来省时间的组件，最后自己成了耗时大户；
- **存不起**：草稿模型每层都要维护一份 KV Cache，在 PD 分离、长上下文高并发的场景里，这部分显存是和目标模型直接抢的；
- **看不准**：目标模型只关注 indexer 挑出来的关键位置，草稿模型如果只看滑窗，就相当于"用局部视野去猜一个全局视野模型的下一步"，接收长度自然上不去。

一句话总结：**长上下文里的草稿模型，不该复制目标模型的工作，而应该复用它的成果。**

这也是 DFly2 全部设计的出发点。

---

## 二、DFly2 的三层复用：把"借用"做到极致

DFly2 的定位很克制：**不替换 Hy4 flash，而是作为一个旁挂的加速组件**，专为 DSA 类稀疏注意力与长上下文场景设计。它复用目标模型的东西，按"由外到内"可以分成三层。

### 2.1 第一层：KV Share + Index Share，看得远还算得省

这是 DFly2 最核心的设计。每个 draft 层直接读取目标模型**对应稀疏注意力层**的两样东西：

- **KV Share**：共享目标模型该层的 KV Cache，不再为 drafter 单独维护一份；
- **Index Share**：复用目标模型 indexer 在验证时选出的至多 **2,048 个位置**（top-k 稀疏索引），草稿 token 只在这些位置上做注意力。

带来的收益是结构性的，而不是调参调出来的：

| 维度 | 传统 drafter | DFly2 |
| :--- | :--- | :--- |
| 注意力计算量 | 随上下文长度增长 | **固定**：每个 draft token 至多关注约 2K 个 key，与上下文长度无关 |
| 额外 KV 显存 | 每层一份独立 KV Cache | **零额外 KV 显存** |
| PD 分离 | 需要单独搬运/维护草稿侧缓存 | **不参与 prefill**，P→D 仅额外传一个末层隐状态 |
| 远景信息 | 全量注意力太贵，滑窗又看不到 | 直接继承目标模型 indexer 的全局选择结果 |

这里有个容易被忽略的巧妙之处：**indexer 的选择本身就是目标模型"认为重要"的显式表达**。草稿模型不需要自己再学一遍"该看哪里"，而是直接继承这份判断。这比让 drafter 自己学稀疏选择要稳定得多——毕竟它只需要猜对接下来几个 token，没必要重新发明一套注意力路由。

```mermaid
graph LR
    subgraph T["目标模型 Hy4 flash（DSA 稀疏注意力）"]
        K1["DSA 层 k<br/>KV Cache + Index"] --> S1["top-2048 稀疏位置"]
        K2["DSA 层 m<br/>KV Cache + Index"] --> S2["top-2048 稀疏位置"]
        K3["DSA 层 l<br/>KV Cache + Index"] --> S3["top-2048 稀疏位置"]
        H["末层隐状态 h(last)<br/>最后一个被采纳的 token 处"]
    end
    subgraph D["DFly2 草稿侧（5 个起草层）"]
        B1["Transformer Block<br/>以目标层权重初始化<br/>causal attn · reuse target KV"]
        B2["Transformer Block"]
        B3["Transformer Block"]
        G["Gated Fusion"]
        C["Hidden Correction"]
    end
    S1 --> B1
    S2 --> B2
    S3 --> B3
    H --> G
    G --> B1
    B1 --> B2 --> B3
    B3 --> C
    C --> O["草稿 token t6 / t7 / t8 …"]
```

（图中 5 个起草层分别映射到目标模型的对应层，此处为示意简化。）

### 2.2 第二层：Hidden Correction + 末层隐状态，补上唯一缺失的信号

只复用 KV 和索引还不够。目标模型预测下一个 token 时，除了历史 KV，还依赖**当前位置的隐状态**——这是最直接的预测信号，而草稿模型恰恰没有。

DFly2 的做法是两层补齐：

- **末层隐状态注入**：把目标模型在"最后一个被采纳 token"处的末层隐状态，通过 **Gated Fusion** 注入 draft block 的首位；
- **Hidden Correction**：沿用 DFly 的轻量修正头，用前一个 token 的预测逐位修正当前位置，缓解草稿模型"一步错、步步错"的误差累积。

这个组合解决了复用 KV 的最大副作用：**KV 是历史的，隐状态是当下的**。只借历史不借当下，草稿模型就像一个只看档案、不看现场的人，猜得再努力也差一口气。

### 2.3 第三层：权重初始化也来自目标模型

原文用了一句很关键的话：**"连权重和末层隐状态也取自目标模型，drafter 只学自己必须学的部分。"**

具体到实现，起草层的 Transformer Block 以目标模型对应层**初始化**，草稿侧真正需要训练的，是 Gated Fusion、Hidden Correction 这类轻量适配结构。这背后的工程哲学值得所有做推理优化的人记下来：

> **加速组件的自由度不是越多越好。每多一个独立参数、每多一份独立缓存，都是在给部署复杂度做加法。**

草稿模型本来就是个"辅助角色"，让它长得和目标模型越像、依赖越少，长期维护成本越低。

---

## 三、训练侧：DFly-OPD，把 rollout 从蒸馏里拿掉

架构之外，DFly2 在训练方法上做了一次很务实的减法。

常规的在线蒸馏（如 Draft-OPD）需要让草稿模型完整 rollout 一段轨迹，再交给目标模型打分。问题是：**rollout 本身就要消耗推理算力，而且训练与推理的分布容易错位**。

DFly2 提出的 **DFly-OPD** 是"免 rollout"的轻量在线蒸馏：

1. 让 drafter 在自己起草的候选 token 上直接接收目标模型的打分；
2. 训练目标与推理时的"起草—验证"流程保持一致；
3. 相比 Draft-OPD 省去整段 rollout，**只比普通 SFT 多一次目标模型前向**。

用一句大白话概括：**不让学生先自己写一整篇作文再批改，而是写一句批一句。** 批改成本从"一整篇"降到"一句"，但打分信号反而更贴近真实推理时遇到的分布。

这一步对工程团队的意义不小——它意味着草稿模型的迭代可以放在现有训练体系里跑，而不必再搭一套昂贵的 rollout 集群。

---

## 四、实测：长文与 Agentic 场景，优势随长度放大

先看官方在 19 个公开评测集上的统一口径。**同等训练数据与步数**下，对比 DFlash 与 DSpark：

| 场景 | 代表评测 | 接收长度 τ（Hy4 flash A12B） | 相对更优基线 | 相对 AR 加速比 |
| :--- | :--- | :--- | :--- | :--- |
| 短文（12 项平均） | — | 3.66 | +2.8% | 2.88× |
| 长文 32K | longspec | 2.74 | +3.8% | 2.14× |
| 长文 64K | codespan | 4.09 | +14.4% | 3.19× |
| 长文 128K | longwse | 4.16 | +17.8% | 3.25× |
| Agentic 64K | agentlongbench | 5.43 | **+68.5%** | **4.20×** |
| Agentic 长文 | bfcl_v3 | 4.03 | +7.9% | 3.09× |
| Agentic 记忆 | memoryagentbench | 3.11 | +19.2% | 2.29× |
| Agentic 代码 | swebench 64K | 4.45 | +10.8% | 3.47× |

几个值得细读的信号：

- **趋势比绝对值更有说服力**：相对基线的接收长度提升，从短文约 4% 一路扩大到 128K 的约 18%，长上下文上仍有约 3.2× 加速。这说明 DFly2 的收益不是"某个 benchmark 碰巧对了"，而是**随上下文变长而放大**的结构性优势；
- **Agentic 是最大受益场景**：agentlongbench 上 4.20×、接收长度 +68.5%，4 项平均加速约 3.2×，比 DSpark 高约 25%。原因不难理解——多轮 Agent 轨迹的上下文极长、局部可预测性又强，正是"草稿猜得准、验证摊得薄"的理想土壤；
- **A49B 大模型同样受益**：更大的 Hy4 上，长文与 Agentic 的提升幅度与 A12B 同向，说明这套复用机制不依赖某个特定模型尺寸。

第二组对比更有现实意义：把 Hy4 flash 自带的 DFly2，与**主流开源模型**（DeepSeek-V4.1-Flash）自带的 DSpark 放在同一批评测集上比接收长度：

| 场景 | DeepSeek-V4.1-Flash + DSpark | Hy4 flash + DFly2 | Hy4 + DFly2 |
| :--- | :--- | :--- | :--- |
| WorkBuddy 真实任务（T=0） | 4.37 | 4.47 | **4.59（+5.2%）** |
| WorkBuddy 真实任务（T=0.9 + RS） | 4.21 | 4.31 | **4.55（+8.1%）** |
| Agentic 4 项平均（T=0） | 3.86 | 4.26 | **4.30（+11.4%）** |
| Agentic 4 项平均（T=0.9 + RS） | 3.72 | 4.10 | **4.11（+10.4%）** |

注意这里的对比方式是"各自官方 drafter + 各自目标模型"，并且接收长度同时取决于目标模型与 drafter。即便如此，在 Agentic 与真实任务上领先 **10.4%**，已经能说明问题：**复用目标模型稀疏结构的路线，在长上下文场景里确实比通用草稿模型更划算。**

---

## 五、部署侧：PD 分离下的"零冗余"才是真功夫

如果只看架构图，很容易低估 DFly2 在部署层面的价值。真正做过 PD 分离（Prefill / Decode 分离）的人会盯着一个数字：**跨节点到底多传了多少东西。**

先看单层 MTP 的老路：它需要在 Prefill 端为新处理的 Prompt 位置额外计算一层 KV 和索引缓存，再传到 Decode 端。而 DFly2 在 Decode 端起草，直接复用主模型的历史 KV 与稀疏索引：

- **Prefill 端只跑主模型**，复用主模型的前缀缓存，不存在"MTP 前缀末端依赖下一个 token、命中后还要退回重算"的问题；
- **P→D 只传主模型的历史缓存**，不用为 drafter 单独搬运。

以 Hy4 的 FP8 MLA 配置为例，完整传输 128K 上下文时：

| 指标 | 结果 |
| :--- | :--- |
| DFly2 相比 MTP 少传 | **98.5 MiB** |
| 占原历史缓存总载荷 | 约 **1.44%** |
| 两端各少存 | **98.5 MiB** |
| 端到端输出吞吐（32K 输入 / 512 输出 / 并发 512） | 比 MTP 高 **26%** |

这组数字里，1.44% 的传输占比看起来不大，但它的意义在于**方向正确**：在长上下文推理里，KV Cache 的搬运和存储是比 FLOPs 更硬的瓶颈。一个加速组件如果让跨节点流量继续膨胀，那它省下的计算时间很快会被网络和显存带宽吃回去。DFly2 把 drafter 做成"只读主模型缓存"的消费者，才让它在 PD 分离架构里真正站得住。

```mermaid
sequenceDiagram
    participant P as Prefill 节点
    participant D as Decode 节点
    participant T as 目标模型 KV/索引
    Note over P: 只运行主模型，复用前缀缓存
    P->>D: 传输主模型历史 KV + 首 token（不含草稿侧缓存）
    Note over D: DFly2 在 Decode 端起草
    T-->>D: KV Share（对应层 KV Cache）
    T-->>D: Index Share（top-2048 稀疏位置）
    D->>D: 草稿 4 token → 目标模型一次验证
    Note over D: 额外传输仅一个末层隐状态
```

---

## 六、AngelSpec：加速组件背后的训练基建

DFly2 不是孤立产物，它依托腾讯的 **AngelSpec** 训练框架完成。从公开的架构图看，这是一套典型的**推训分离**体系：

```mermaid
graph LR
    subgraph I["Inference 集群"]
        TP["Target Plugins<br/>Hy3 / Hy4 / Hy4 flash"]
        IE["Inference Engines<br/>vLLM / SGLang / HF"]
        WE["Worker Extension<br/>隐状态捕获 · MLA latents · DSA picks"]
        EE["Eval Engines<br/>真实投机解码 · 草稿打分"]
    end
    subgraph C["控制层"]
        CT["Inference + Training Controllers<br/>Ray · batching · dispatch · backpressure"]
    end
    subgraph S["隐状态存储"]
        ON["在线：Mooncake Hidden-State Storage<br/>RDMA / TCP 直送训练侧"]
        OFF["离线 / 混合：Dump + Frozen Target Assets<br/>在线 epoch 无损落盘，后续 epoch 回放"]
    end
    subgraph T["Training 集群"]
        TR["AngelSpec Trainer（FSDP2）<br/>DFly2 / DFlash 家族 / MTP+TTT<br/>可插拔目标 · 256k 长上下文"]
    end
    I <--> CT
    CT <--> S
    S --> T
```

围绕训练效率，这次有三个升级值得注意：

1. **在线、离线混合训练**：首个 epoch 在线训练时把隐状态无损落盘，后续 epoch 直接回放缓存，不再依赖推理引擎。训练吞吐不再受隐状态生产速度制约，推理算力也能释放出来；
2. **DFly-OPD 训练基建**：为 OPD 单独拉起 Hy4 flash 打分引擎，每步先把主干预填进前缀缓存，再把每条草稿分支作为独立请求复用前缀批量打分。MTP、DFly2 均已接入；
3. **更大规模长上下文训练**：通过优化通信与显存瓶颈，配合序列并行策略，支持 256k 上下文下的更大规模训练。

从架构师的视角看，这套设计的价值不在某个单点技术，而在于**把"隐状态"当成一等公民的数据资产**：在线生产、落盘复用、跨集群流转、按需回放。草稿模型训练最贵的就是目标模型前向，而 AngelSpec 做的所有事，本质上都是在把这份昂贵产出的边际成本压到最低。

---

## 七、冷静一点：这套方案适合谁，不适合谁

技术文章最怕只讲收益不讲边界。DFly2 很强，但它的强是有前提的：

- **强耦合目标模型内部结构**。KV Share 和 Index Share 依赖目标模型是 DSA 类稀疏注意力，且草稿层要能映射到目标层。换成稠密注意力模型，或者目标模型不暴露 indexer 选择结果，这套方案就得改写。它是"深度定制"，不是"即插即用的通用 drafter"；
- **收益依赖目标模型本身的稀疏质量**。草稿模型继承的是 indexer 的判断——indexer 选得准，草稿就看得准；indexer 本身有偏，误差也会被继承。这相当于把一部分质量责任交给了目标模型的稀疏路由；
- **2,048 的 top-k 是硬上限**。它保证了计算恒定，也意味着草稿模型的"视野"被锁死在这个预算里。对需要跨越极远距离做精确引用的任务，仍要评估接收长度是否够用；
- **加速比要按端到端算，不是按论文算**。4.2× 是特定评测集上的单项峰值；生产环境里还要扣除调度、批处理、网络传输和验证开销。原文给出的并发 512、32K 输入场景下比 MTP 高 26%，这个数字反而更接近真实体感。

我在分布式系统里踩过太多次"局部最优、全局更慢"的坑：缓存加了一层又一层，单机 benchmark 很漂亮，一上跨机房就原形毕露。判断一个推理加速方案，永远要看**端到端链路里它把成本挪到了哪里**，而不是只看它省了哪一步。

---

## 八、给做推理优化的团队的三点启示

抛开 DFly2 本身，这套工作有三个方法论层面的启发：

1. **先找"已经算过的东西"，再谈优化**。目标模型前向里产生的 KV、稀疏索引、末层隐状态，都是沉没成本。能复用就别重算——这是比"把算子写得更快"高一个维度的优化；
2. **加速组件的复杂度要反向设计**。DFly2 只让 drafter 学必须学的部分，把其余全部锚定到目标模型。组件越轻，部署、升级、排障的成本越低；
3. **训练与推理必须同分布**。DFly-OPD 免 rollout 的价值，不只是省算力，更是让训练时看到的候选分布，尽量贴近推理时真正会遇到的候选分布。很多加速方案上线后效果打折，根子都在这里。

<div style="text-align: center; font-size: 1.2em; font-style: italic; color: #008AFF; margin: 40px 0 20px; padding: 20px; border-top: 1px dashed #ccc; border-bottom: 1px dashed #ccc;">
    “长上下文推理的硬通货不是 FLOPs，而是 KV Cache 的搬运与复用效率。谁能让加速组件只读不写，谁就赢了一半。” —— CK·黄
</div>

## 结语

DFly2 的意义，不只是一个"更快的草稿模型"。它代表了一种越来越清晰的工程共识：**在超长上下文与稀疏注意力的时代，推理优化不再是单点组件的比拼，而是对整个数据通路的重新组织。**

- 对算法团队：草稿模型的设计目标，从"猜得准"升级为"在固定预算下猜得准"；
- 对架构团队：PD 分离、KV 复用、隐状态流转，三者必须一起设计；
- 对业务团队：Agent 场景的延迟收益，可能比通用对话更明显，值得优先试点。

DFly2 的权重已随 Hy4、Hy4 flash 开源，训练代码集成进了 AngelSpec。如果你正在为长上下文推理的成本和延迟发愁，这套"极致复用"的思路，比任何一个具体数字都更值得借鉴。

- GitHub：<https://github.com/Tencent/AngelSpec>
- HuggingFace：<https://huggingface.co/AngelSlim>
- Paper：<https://arxiv.org/abs/2611.34776>
