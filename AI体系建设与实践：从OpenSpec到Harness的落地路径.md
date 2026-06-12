# AI 体系建设与实践：从 OpenSpec 到 Harness 的落地路径

> 基于部门「SDD + Harness + Superpowers」培训与算法组 5 个项目全量落地的实践总结。  
> 目标读者：正在推进 AI Coding 工程化的技术负责人与一线开发者。

---

## 一、文章结构概览

| 章节 | 核心问题 |
|------|----------|
| 认知框架 | AI Coding 的本质矛盾是什么？ |
| 问题与前提 | 提效从哪里来？前提是什么？ |
| 阶段一实践 | OpenSpec + Superpowers 如何跑通？ |
| 阶段二演进 | Harness 带来了什么？代价是什么？ |
| 问题边界 | 真实踩坑与能力天花板 |
| 可复用资产 | 文档、流程、检查清单 |
| 演进方向 | 下一步该补什么短板？ |

---

## 二、认知框架：从「写代码」到「管意图」

### 2.1 范式转移

行业共识（Microsoft、Allegro、Augment Code 等）指向同一结论：**AI 擅长执行明确指令，不擅长猜测意图**。Vibe Coding（对话式即兴编程）在小工具场景有效，但在生产系统中会暴露三类失效：

| 失效模式 | 表现 | 根因 |
|----------|------|------|
| 意图漂移 | 越做越偏，偏离原始需求 | 隐性约束未显性化 |
| 幻觉实现 | 调用不存在的 API、重复造轮子 | 缺乏项目上下文锚点 |
| 维护退化 | 改一处坏三处（SWE-CI 评测：多数模型零退化率 < 25%） | 缺乏规格约束与回归验证 |

**Spec-Driven Development（SDD）** 的解法：将**可版本化的规格文档**设为单一事实来源（Single Source of Truth），代码视为规格的派生物。生命周期简化为：

```
定义意图 → 消除歧义 → 约束下规划 → AI 实现 → 对照规格验证
```

这与传统瀑布的区别在于：规格是**迭代演进**的活文档，而非一次性冻结的需求说明书。

### 2.2 三层工具体系

本实践涉及的三层工具各司其职，不可互相替代：

```mermaid
graph TB
    subgraph 意图层
        SP[Superpowers / 苏格拉底式问答]
    end
    subgraph 规格层
        OS[OpenSpec SDD]
    end
    subgraph 执行层
        HS[Harness 任务编排]
    end

    SP -->|需求收敛| OS
    OS -->|propose / apply| HS
    HS -->|原子任务执行| CODE[代码产出]
    CODE -->|人工验证 + 归档| OS
```

| 层级 | 工具 | 职责 |
|------|------|------|
| 意图层 | Superpowers、苏格拉底式问答 | 将模糊业务需求收敛为可执行的技术意图 |
| 规格层 | OpenSpec | 规格编写、变更提案（propose）、应用（apply）、归档 |
| 执行层 | Harness | 任务拆解、逐步执行、上下文隔离、失败重试 |

**关键认知**：提效的主战场不在「写代码」，而在**需求收敛**——开发过程中耗时最多的是把实现细节梳理清晰，而非编码本身。

---

## 三、AI Coding 提效：问题、前提与杠杆点

### 3.1 主要问题点（行业共性 + 本地实证）

| 问题域 | 具体表现 | 本团队实证 |
|--------|----------|------------|
| 需求翻译损耗 | 产品语言 → 技术语言的信息丢失 | 返工主因是收敛阶段未与产品确认，非代码问题 |
| 长程任务漂移 | Agent 丢失早期约束，越做越偏 | 未做收敛时 propose 文档问题多；收敛充分则修改点极少 |
| 全 AI 编码的可理解性 | 开发者对代码缺乏「肌肉记忆」 | 排查问题仍需回问 AI，存在「诊断税」 |
| Token 成本失控 | 多 Agent / 细粒度拆解导致指数级消耗 | Harness 加入后 token 成倍增加 |
| 维护能力短板 | 写代码 ≠ 维护代码 | 需依赖规格文档 + 人工验证兜底 |

### 3.2 提效前提（缺一不可）

```mermaid
flowchart LR
    A[项目代码可索引] --> E[提效成立]
    B[规格模板与规范] --> E
    C[阶段边界人工审查] --> E
    D[可运行的验证手段] --> E
```

1. **代码上下文可达**：Agent 能读取项目代码，Superpowers / 苏格拉底式问答才有锚点。
2. **规格先行纪律**：未收敛的需求不进入 propose；propose 未审查不执行 apply。
3. **阶段门控（Phase Gate）**：每个阶段产出物经人工确认后才流转——行业最佳实践强调「never skip from spec to code」。
4. **验证闭环**：apply 后必须人工验证，不能假设 AI 输出即正确。
5. **Negative Space 意识**：明确「不做什么」与「做什么」同等重要，防止 scope creep。

### 3.3 杠杆点排序

按本团队实测提效贡献（约 80%）的来源排序：

| 优先级 | 杠杆点 | 机制 |
|--------|--------|------|
| P0 | 需求收敛 | Superpowers / 苏格拉底式问答 + 代码上下文 → 消除实现歧义 |
| P1 | 规格门控 | propose 审查 → 在编码前拦截设计缺陷 |
| P2 | 流程标准化 | propose → 审查 → apply → 验证 → 归档，5 项目 100% 覆盖 |
| P3 | 任务编排 | Harness 细粒度拆解 → 可控性提升，但 token 成本上升 |

---

## 四、阶段一：OpenSpec + Superpowers 落地（培训前）

### 4.1 背景

培训启动前，算法组已在全部 5 个开发项目中使用 OpenSpec（SDD 工具链），聚焦**需求文档编写**——不仅覆盖业务需求，更覆盖技术实现细节的规格化。

### 4.2 核心流程

```mermaid
flowchart TD
    START([业务需求输入]) --> CONV[需求收敛]
    CONV --> |Superpowers / 苏格拉底式问答| CONV
    CONV --> |Agent 结合项目代码| SPEC[技术意图清晰]
    SPEC --> PROPOSE[OpenSpec propose]
    PROPOSE --> REVIEW{人工审查<br/>每一个文档}
    REVIEW -->|修改点少| APPLY[OpenSpec apply]
    REVIEW -->|问题多| CONV
    APPLY --> VERIFY[人工验证]
    VERIFY --> ARCHIVE[归档]
    ARCHIVE --> END([完成])
```

### 4.3 关键实践细节

**需求收敛（最耗时、最高价值环节）**

- 输入：产品/业务的自然语言需求。
- 方法：Superpowers 或苏格拉底式问答，引导 Agent 基于**现有项目代码**追问边界、依赖、异常路径。
- 产出：实现细节梳理清晰的技术意图，作为 propose 的输入。
- 判断标准：收敛充分时，propose 生成的文档**基本无问题、修改点很少**；收敛不足时，问题在文档阶段暴露，而非代码阶段。

**阶段门控**

| 阶段 | 动作 | 审查要点 |
|------|------|----------|
| propose | 生成变更规格文档 | 逐文档检查：范围、约束、验收标准、影响面 |
| apply | 按规格生成代码 | 不跳过 propose 审查 |
| 验证 | 人工功能验证 | 对照规格验收，非仅「能跑」 |
| 归档 | 规格入库 | 保持规格与代码同步 |

### 4.4 量化结果

| 指标 | 数据 |
|------|------|
| 项目覆盖率 | 5/5（100%） |
| 提效估算 | ~80% |
| 需求实现 | 正常交付 |
| propose 文档质量 | 收敛充分时修改点极少 |

### 4.5 沉淀文档

- 《SDD 实施规范-算法》
- 《OpenSpec 实践手册》

---

## 五、阶段二：OpenSpec + Harness 演进（培训后）

### 5.1 背景与改造

参加「SDD + Harness + Superpowers」培训后，基于培训 zip 包，将原有 **SpecKit + Harness** 方案适配为 **OpenSpec + Harness**，形成团队自用的安装与使用指南。

### 5.2 架构变化

```mermaid
flowchart LR
    subgraph 培训前
        OS1[OpenSpec] --> CODE1[代码]
    end
    subgraph 培训后
        OS2[OpenSpec] --> HS[Harness]
        HS --> T1[Task 1]
        HS --> T2[Task 2]
        HS --> T3[Task N]
        T1 --> CODE2[代码]
        T2 --> CODE2
        T3 --> CODE2
    end
```

### 5.3 使用感受对比

| 维度 | OpenSpec only | OpenSpec + Harness |
|------|---------------|---------------------|
| 任务粒度 | 较粗，一次 apply 范围较大 | 更细，逐步执行 |
| 可控性 | 依赖 propose 质量 | 每步可介入、可中断 |
| 失败恢复 | 整体回滚成本高 | 单任务级别重试 |
| Token 消耗 | 基准 | **成倍增加** |
| 适用场景 | 收敛充分的中等需求 | 复杂、多步骤、需强管控的需求 |

**Harness 的价值**：按 MindStudio、Anthropic 等机构描述，Harness 是包裹 LLM 的**基础设施层**——管理上下文注入、工具调用、输出校验、失败重试与执行追踪。它将「粘贴代码到聊天框」的不可靠模式，替换为「结构化子任务 + 逐步验证」的可靠模式。

**Harness 的代价**：多 Agent 成本呈非线性复合增长（Augment Code 研究：3 个 Agent 的实际成本可达单 Agent 的 10x）。细粒度拆解意味着更多 LLM 调用、更多上下文传递与更多阶段门控开销。这是**用成本换可控性**的显式权衡。

### 5.4 沉淀文档

| 文档 | 来源 |
|------|------|
| HARNESS-安装与使用指南.md | 培训配套 |
| OpenSpec+Harness 安装与使用 | 团队适配版 |

---

## 六、问题边界与深度思考

### 6.1 已验证的边界

| 问题 | 性质 | 应对 |
|------|------|------|
| 需求收敛返工 | 流程问题，非代码问题 | 收敛阶段引入产品/相关方确认 |
| 全 AI 代码排查 | 能力问题 | 规格文档作为「可读源码」；关键路径人工走读 |
| Harness token 膨胀 | 成本问题 | 按任务复杂度选择性启用；简单需求走 OpenSpec only |

### 6.2 「诊断税」：被低估的长期成本

当所有代码由 AI 生成，开发者对系统缺乏直觉性理解。遇到问题时的排查路径变为：

```
现象 → 问 AI → AI 读代码 → 给出解释 → 验证 → 可能再追问
```

SWE-CI 基准测试揭示：**写代码与维护代码是两种截然不同的能力**。多数模型在长期维护中零退化率低于 25%。这意味着：

- 短期交付提效显著（本团队 ~80%）。
- 长期维护成本可能被低估，需要通过**规格持久化**和**意图审查**（而非仅代码审查）来对冲。

### 6.3 规格即资产

Allegro 工程博客的核心观点：**规格是活的、持久的文档，比生成的代码更长寿**。未来的人类和 Agent 都会以规格为权威参考。本团队的归档实践正是在积累这类资产——算法组的 SDD 规范与 OpenSpec 手册，本质上是将个人对话经验转化为组织可复用的工程知识。

---

## 七、可复用方法论

### 7.1 最小可行流程（可直接复制）

```
1. 需求收敛（Superpowers / 苏格拉底式问答 + 代码上下文）
   └─ 产出：技术意图清晰、边界明确的输入

2. OpenSpec propose
   └─ 产出：变更规格文档集

3. 人工审查（逐文档，不可跳过）
   └─ 通过标准：范围、约束、验收标准、影响面无歧义

4. OpenSpec apply
   └─ 产出：代码变更

5. 人工验证
   └─ 对照规格验收

6. 归档
   └─ 规格与代码同步入库
```

### 7.2 何时引入 Harness

| 场景 | 建议 |
|------|------|
| 需求简单、收敛充分 | OpenSpec only，控制 token |
| 多模块联动、步骤 > 5 | 引入 Harness 拆解 |
| 需要中途介入/暂停 | 引入 Harness |
| 预算敏感 | 优先优化收敛质量，而非盲目细拆 |

### 7.3 检查清单（Propose 审查）

- [ ] 需求范围与 **Out of Scope** 均已明确
- [ ] 验收标准可测试、无歧义
- [ ] 技术约束（性能、兼容性、依赖）已列出
- [ ] 影响面分析完整（哪些模块/接口受影响）
- [ ] 与产品/相关方在收敛阶段的确认点已关闭
- [ ] 异常路径与边界条件已覆盖

### 7.4 组织层面建议

1. **先规范、后工具**：SDD 实施规范比工具选型更重要。
2. **先收敛、后编码**：在 converge 上投入的时间，会在 propose 阶段成倍返还。
3. **先试点、后推广**：本团队从算法组 5 个项目全量覆盖中验证了可复制性。
4. **规格与代码同步更新**：直接改代码而不更新规格，下一次 Agent 会话会将代码「纠正」回旧版本（Vishal Mysore / SDD 最佳实践）。

---

## 八、演进方向

| 方向 | 目标 | 当前状态 |
|------|------|----------|
| 收敛阶段协作 | 收敛时自动标记需产品确认项 | 已识别问题，待流程化 |
| Harness 成本控制 | 按任务复杂度动态选择拆解粒度 | 已识别 trade-off |
| 维护能力建设 | 关键模块人工走读 + 规格意图审查 | 待体系化 |
| 规格资产复用 | 跨项目规格模板与 Negative Space 库 | 初步沉淀 |

---

## 九、总结

本实践的核心结论：

1. **AI Coding 的提效本质是让 AI 管执行、让人管意图**——规格是指挥棒，代码是派生物。
2. **需求收敛是 ROI 最高的环节**——Superpowers / 苏格拉底式问答 + 代码上下文，决定了后续 propose 的质量与返工率。
3. **流程门控不可省略**——propose 审查、人工验证、归档，是 80% 提效可持续的保障。
4. **Harness 是可控性的进阶选项，不是默认配置**——细粒度拆解提升可控性，但 token 成本成倍增加，需按场景选用。
5. **全 AI 编码的隐性成本在维护与排查**——规格持久化是对冲「诊断税」的关键资产。

---

## 附录：文档资产清单

| 文档 | 阶段 | 说明 |
|------|------|------|
| SDD 实施规范-算法 | 培训前 | 算法组 SDD 落地规范 |
| OpenSpec 实践手册 | 培训前 | OpenSpec 操作与流程 |
| HARNESS-安装与使用指南.md | 培训后 | 培训配套 Harness 指南 |
| OpenSpec+Harness 安装与使用 | 培训后 | 团队适配版（SpecKit → OpenSpec） |

---

## 参考资料

- [Microsoft: Spec-Driven Development - AI-Native Engineering](https://developer.microsoft.com/blog/spec-driven-development-ai-native-engineering)
- [Allegro: SDD Best Practices (2026)](https://blog.allegro.tech/2026/06/spec-driven-development-best-practices.html)
- [Augment Code: What Is Spec-Driven Development](https://www.augmentcode.com/guides/what-is-spec-driven-development)
- [Augment Code: Multi-Agent Cost Compounding](https://www.augmentcode.com/guides/multi-agent-cost-compounding)
- [MindStudio: AI Coding Agent Harness](https://www.mindstudio.ai/blog/ai-coding-agent-harness-stripe-shopify-airbnb/)
- [SWE-CI: Evaluating Agent Capabilities in Maintaining Codebases](https://news.qq.com/rain/a/20260317A07HA700)
- [腾讯云: AI Coding 落地困局与 8 步实施法](https://cloud.tencent.com/developer/article/2610688)
