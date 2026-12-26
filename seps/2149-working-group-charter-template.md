# SEP-2149：MCP 组治理与章程模板

- **状态**：最终版
- **类型**：流程
- **创建时间**：2025-01-15
- **作者**：David Soria Parra (@dsp-ant), Sarah Novotny (@sarahnovotny)
- **赞助者**：David Soria Parra (@dsp-ant)
- **PR**: https://github.com/modelcontextprotocol/specification/pull/2149

## 摘要

<a id="abstract"></a>


本 SEP 为 MCP 的两类协作组制定了治理规则和标准化章程模板：**工作组（WGs）** 与 **兴趣组（IGs）**。工作组产出具体交付物——SEPs、实现和代码。兴趣组促进围绕主题的讨论与知识共享，以识别问题并收集需求。治理规则定义了所有组都必须遵循的要求，并在适当情况下为 IG 提供更轻量的期望。章程模板定义了每个组用于记录其具体使命、范围、领导结构和工作方式的结构。二者共同回应了社区关于权限委派不清和跨组流程不一致的反馈。

本 SEP 是 [SEP-2148: MCP Contributor Ladder](./2148-contributor-ladder.md) 的配套文件，该文件定义了本文档中引用的组织级贡献者角色（Member、Maintainer、Core Maintainer、Lead Maintainer）。组领导角色与贡献者阶梯相交：WG Leads 和 IG Facilitators 至少必须拥有阶梯中的 Member 身份，且组参与被视为迈向阶梯晋升的认可路径。

<a id="motivation"></a>

## 动机

社区访谈和反馈揭示了当前组结构中的若干挑战：

1. **权限不清**：并不总是清楚工作组可以自主做出哪些决定，以及哪些决定需要 Core Maintainer 批准。这会导致犹豫和瓶颈。

2. **决策不一致**：不同组采用不同规范。在一次会议中做出的决定，可能会在另一次会议中被否定，而没有明确的解决流程。

3. **参与困惑**：社区成员不确定应由谁参与各组、参与层级有哪些，以及如何更深度地参与。

4. **范围蔓延**：如果没有明确边界，组可能会逐渐扩展到其他组负责的领域，或超出其授权范围。

5. **缺少升级路径**：当组陷入僵局时，没有清晰的解决路径，导致长期争议或项目被搁置。

6. **WG/IG 区分不清**：工作组与兴趣组之间的差异对参与者来说并不总是明确，导致对产出和投入承诺的预期不一致。

标准化章程模板和共享治理规则通过在所有组之间建立一致流程，同时要求每个组明确界定其具体范围和边界，来解决这些问题。

<a id="specification"></a>

## 规范

MCP 维护两类协作组：

- **工作组（WGs）** 产出具体交付物——SEPs、参考实现和代码。预期有积极贡献。
- **兴趣组（IGs）** 围绕某一主题领域促进讨论和知识共享。它们产出问题陈述、用例和建议。预期有积极贡献。

本规范分为两部分：

1. **组治理** — 适用于所有 MCP 组（WGs 和 IGs）的规则，并在适用处注明差异
2. **章程模板** — 每个组填写的结构，用于定义其特定使命、范围和运作方式

---

<a id="part-1-group-governance"></a>

### 第 1 部分：组治理

以下规则适用于所有 MCP 工作组和兴趣组。各组章程不能覆盖这些要求。若 WGs 和 IGs 的规则不同，会明确注明。

<a id="1-1-leadership"></a>

<a id="11-leadership"></a>

#### 1.1 领导层

每个组都有一个或多个 **Leads**（对兴趣组称为 **Facilitators**）。

**所有 Leads 和 Facilitators 的要求：**

- 至少拥有 [MCP Contributor Ladder](./2148-contributor-ladder.md) 中的 Member 身份
- 能证明在该组范围领域内有持续投入
- 能够跨组织边界进行协调
- 承诺负责该组的运作
- 该组及其领导层需获得至少两位 Core Maintainers 或一位 Lead Maintainer 的赞助

**WG Leads 的额外要求：**

- 每周为 WG 活动投入 2-3 小时

<a id="1-2-leadership-responsibilities"></a>

<a id="12-leadership-responsibilities"></a>

#### 1.2 领导职责

**所有 Leads 负责：**

- 安排并主持定期会议
- 与参与者协作制定议程，并提前发布
- 确保会议纪要在 48 小时内发布
- 维护组文档
- 在 https://github.com/modelcontextprotocol/access 维护成员名单及相应访问列表
- 主动招募并留住来自不同组织和视角、具有代表性的广泛成员

**WG Leads 还需负责：**

- 推动提案通过 [SEP](https://modelcontextprotocol.io/community/sep-guidelines)（Specification Enhancement Proposal）流程直至完成
- 对 WG 范围内的 SEPs 进行分流和初审，包括关闭不符合路线图的 SEPs（需记录理由；作者可向 Core Maintainers 提出申诉）
- 将受阻的决策连同清晰背景上报给 Core Maintainers
- 维护工作组路线图
- 持续就组的总体方向向一位或多位 Core Maintainers 征求反馈
- 按季度向 Community 和 Core Maintainer Group 提交状态更新

<a id="1-3-participation-levels"></a>

<a id="13-participation-levels"></a>

#### 1.3 参与层级

所有组使用以下参与层级。注意，**WG Member** 是组内特有的参与级别，区别于 [Contributor Ladder](./2148-contributor-ladder.md) 中定义的组织级 **Member** 角色——个人可以在特定组中成为 WG Member，而无需拥有组织级 Member 身份，反之亦然。

| 层级                 | 描述                                            | 权限                                                           |
| -------------------- | ------------------------------------------------- | ------------------------------------------------------------------ |
| **Observer**         | 任何希望关注该组工作的人                        | 只读访问，可参加会议，有限度参与讨论                           |
| **Participant**      | 该组讨论的积极贡献者                            | 可提议议程项，参与异步投票                                       |
| **WG Member**       | 具有持续贡献并展示专业能力的成员                | 计入法定人数（仅限 WGs）                                         |
| **Lead/Facilitator** | 组的运营领导者                                  | 制定议程、主持会议、上报问题                                     |

兴趣组主要采用 Observers、Participants 和 Facilitators。若其工作需要正式决策，IG 可采用 WG Member 层级，但并非必须。

**成为 WG Member（适用于 WGs，以及采用 WG Member 层级的 IGs）：**

- 持续参与满 3 个月
- 有实质性贡献（代码、规范文本、评审或文档）
- 由现有 WG Member 或 Lead 提名
- 在 7 天内未收到 Leads、Core Maintainers 或 Lead Maintainers 的反对意见

**WG Member 的职责：**

- 继续本着善意作出贡献
- 在相应组的成员列表中维护姓名、组织和 Discord 名称

**Active 与 Emeritus：** 连续 3 个月未参与的 WG Members 会转为 emeritus 状态，并可通过重新证明参与度返回。

<a id="1-4-decision-making-process"></a>

<a id="14-decision-making-process"></a>

#### 1.4 决策流程

本节主要适用于会作出有约束力决策的工作组（技术设计共识、规范变更等）。兴趣组通常通过讨论中的粗略共识开展工作，不作出有约束力的决策——其输出是建议、问题陈述和用例。采用 WG Member 层级的 IG 可将此流程用于内部决策。

**WG 共识** 通过以下流程达成。每一步都会先尝试，再进入下一步：

**步骤 1：懒惰共识（默认）**

- 提案需提前公告并明确截止日期（小事项至少 5 天，重要事项至少 10 天）
- 沉默即表示同意
- 任何 WG Member 均可提交有记录的反对意见并阻止通过
- 阻止意见必须提出替代方案或明确的解决标准
- 截止日期前若无阻止意见，则提案通过

**步骤 2：正式投票（当懒惰共识被阻止时）**

在以下情况会触发正式投票：

- 在懒惰共识期间有 WG Member 阻止
- Lead 或三名及以上 WG Members 请求正式投票

投票规则：

- 法定人数：50% 的活跃 WG Members
- 通过门槛：常规事项简单多数；范围变更需 2/3 多数
- 除非明确说明具有约束力，否则 Core Maintainer 的反馈仅供参考
- 所有投票均需记录理由

**步骤 3：升级处理（当投票仍无法解决时）**

如果投票未能解决问题（未达到法定人数、未通过，或结果存在争议），Lead 按下述升级路径将问题上报给 Core Maintainers。

<a id="1-5-escalation-path"></a>

<a id="15-escalation-path"></a>

#### 1.5 升级路径

对于组范围内的技术和设计分歧，组应先在本地解决，再涉及 Core Maintainers。对于 WGs，这意味着使用决策流程（懒惰共识 → 投票 → 升级）。对于 IGs，Facilitator 应先尝试找到粗略共识，再进行升级。

某些分歧不适合在组级别解决，应直接升级到 Core Maintainers：

- 范围争议（某主题是否属于该组章程范围）
- 权限争议（该组是否有权决定某事项）
- 跨组冲突（涉及多个 WGs 或 IGs 的分歧）
- 行为准则或行为问题
- 成员资格或参与争议

当需要升级时：

1. Lead 记录决策、所考虑的选项及分歧点
2. Lead 向 Core Maintainer group 提出升级请求，并明确说明诉求
3. Core Maintainer group 指定一位 CM——该 CM 不应与相关方共享组织隶属关系——来解决问题并向组反馈
4. 指定的 CM 将：(a) 提供有约束力的指引，(b) 要求提供更多信息，或 (c) 建议由完整 Core Maintainer group 进行审议
5. 时间线：升级事项应在 5 个工作日内收到初步响应

<a id="1-6-meeting-requirements"></a>

<a id="16-meeting-requirements"></a>

#### 1.6 会议要求

Leads 根据组当前需求和生命周期阶段决定会议频率、形式和时长。没有固定的节奏要求——接近规范发布的 WG 可能每周开会，而处于早期探索阶段的 IG 可能每月开会，或主要异步工作。

无论形式或频率如何，所有组会议都必须：

- 对所有社区参与者开放（不得关闭或仅限组织内部）
- 至少提前 7 天发布到 [meet.modelcontextprotocol.io](https://meet.modelcontextprotocol.io)
- 已发布并公开可见议程。议程或议程链接应作为 [GitHub Discussion 中 Meeting Notes 类别的帖子](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/)发布
- 会议纪要应在 48 小时内发布到同一讨论帖

Leads 应积极让 WG Members 和 Participants 参与运营工作，例如准备议程、记录会议纪要和主持讨论。

<a id="1-7-communication-channels"></a>

<a id="17-communication-channels"></a>

#### 1.7 沟通渠道

所有组使用以下渠道：

| 渠道                                | 用途                         | 响应期望       |
| ------------------------------------ | ------------------------------ | -------------------- |
| Discord `#{name}-wg` 或 `#{name}-ig` | 快速问题、协调                | 尽力而为       |
| GitHub Discussions                  | 长篇技术讨论                  | 每周分流处理   |

除 Discord 外，组还可以在 [GitHub Discussions](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/) 中建立一个讨论分类。Leads 将获得相应角色以管理和主持讨论。

<a id="1-8-reporting"></a>

<a id="18-reporting"></a>

#### 1.8 报告

**工作组** 按季度提供更新（1 月、4 月、7 月、10 月末），包括：

- 交付物进展
- 阻塞事项和升级事项
- 成员变动
- 下一步优先事项
- 资源需求

季度更新以文档形式发布在工作组的 [GitHub Discussions](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/) 分类中。也可选择在 core maintainer 会议中与 Core Maintainers 讨论。

**兴趣组** 没有正式报告要求，但应保持其章程和成员名单为最新状态。

<a id="1-9-lifecycle"></a>

<a id="19-lifecycle"></a>

#### 1.9 生命周期

**工作组成立：**

- 必须存在一个广泛认可、需要协调处理的问题
- 在 `docs/community/<name>/overview.mdx` 中提交创建 WG 的 PR，并由 CODEOWNERS 规则要求 Maintainers 批准
- 在 `docs/community/<name>/charter.mdx` 中提交章程 PR，并由 CODEOWNERS 规则要求单一 Core Maintainer 批准（该 Core Maintainer 应通知所有 Core Maintainers）
- 初始成员名单由 WG Lead 批准

**兴趣组成立：**

- 请在 [Discord](https://discord.gg/modelcontextprotocol) 的 `#wg-ig-group-creation` 频道填写创建模板
- 由一位 Core Maintainer 审查该提案；该 IG 及其 Facilitator(s) 必须获得至少两位 Core Maintainers 或一位 Lead Maintainer 的赞助
- 获得赞助后，Facilitator(s) 组织该 IG 并创建章程

**退役：**

- **WGs**：WG Lead 或 Core Maintainer 可提出退役并给出理由；需要 Core Maintainer 或 Lead Maintainer 批准。若 WG 在持续一段时间内没有活跃工作，或已完成所有计划交付物，也会被退役。
- **IGs**：Core Maintainers 或 Lead Maintainers 可退役不再活跃或不再需要的 IG。
- 在这两种情况下，文档都会归档，频道会标记为不活跃。

<a id="1-10-charter-amendments"></a>

<a id="110-charter-amendments"></a>

#### 1.10 章程修订

对组章程（WG 或 IG）的修改需要：

- 由 Lead/Facilitator 或 Core Maintainer 提出
- 经 Core Maintainers 批准

---

<a id="part-2-charter-template"></a>

### 第 2 部分：章程模板

每个 MCP 工作组和兴趣组都必须维护一份遵循此模板结构的章程文档。章程以 MDX 文件形式存放在 modelcontextprotocol 仓库的 `docs/community/<group-name>/charter.mdx`，并加入 `docs/docs.json` 文件。该模板的可复制版本发布于 [`docs/community/charter-template.mdx`](/community/charter-template)。

章程记录每个组特有的信息。第 1 部分中的治理规则会自动生效，无需在章程中重复。标注为 **（仅限 WG）** 的章节对工作组是必需的，但对兴趣组是可选的。

<a id="1-group-type"></a>

#### 1. 组类型

说明这是 **工作组** 还是 **兴趣组**。

<a id="2-mission-statement"></a>

#### 2. 使命声明

用 2-3 句话总结该组的目的，说明：

- 所要解决的问题空间
- 为什么需要跨领域协作
- 对于 WGs：该组将产出的具体交付物
- 对于 IGs：该组将促进哪些讨论和知识共享

_WG 示例：_

> Transport Working Group 的存在是为了演进 MCP 的传输机制，以支持多样化的部署场景——从本地子进程通信到横向扩展的云部署——同时保持协议一致性和向后兼容性。

_IG 示例：_

> Enterprise IG 探索在企业环境中部署 MCP 的挑战，收集用例和需求，以为未来的规范工作提供信息。

<a id="3-scope"></a>

#### 3. 范围

**范围内**：枚举职责。

对于 WGs，这包括：

- 规范工作：所负责的具体规范章节或 SEPs
- 参考实现：SDK 组件或参考实现
- 跨领域关注点：需要与其他组协调的领域
- 文档：文档职责

对于 IGs，这包括：

- 讨论主题领域
- 输出类型（问题陈述、用例、建议）

**范围外**：明确说明不属于该组权限范围的内容，以防止使命蔓延。

**相关组**：列出其他存在交叉工作的 WGs 或 IGs，以及重叠性质。

<a id="4-leadership"></a>

#### 4. 领导层

**Leads/Facilitators** 表格包括：

- 角色、姓名、组织、GitHub 账号、任期

领导要求和职责在治理规则（第 1.1 节和第 1.2 节）中定义。

<a id="5-authority--decision-rights-wg-only"></a>

#### 5. 权限与决策权（仅限 WG）

每个 WG 都必须明确界定其决策权限。决策流程和升级路径在治理规则（第 1.4 节和第 1.5 节）中定义。本节记录 WG 在何种权限级别下可以做出哪些决策。

_示例：_

| 决策类型                            | 权限级别                                           |
| ----------------------------------- | ------------------------------------------------------ |
| 会议后勤与排期                    | WG Leads（自主）                                    |
| WG 内提案优先级排序              | WG Leads（自主）                                    |
| SEP 分流与关闭（范围内）         | WG Leads（自主，需记录理由）                        |
| 范围内的技术设计                  | WG 共识                                             |
| 规范变更（增量）                  | WG 共识 → Core Maintainer 批准                      |
| 规范变更（破坏性/基础性）        | WG 共识 → Core Maintainer 批准 + 更广泛审查         |
| 范围扩展                        | 需要 Core Maintainer 批准                            |
| WG Member 批准                  | WG Member 赞助者                                    |

IGs 不作有约束力的决策，因此不需要此部分。

<a id="6-membership"></a>

#### 6. 成员资格

列出当前组成员及其参与层级，如有。若尚无成员可留空。
参与层级和成员资格标准在治理规则（第 1.3 节）中定义。

<a id="7-operations"></a>

#### 7. 运作

记录该组当前的会议方式。会议要求和沟通渠道在治理规则（第 1.6 节和第 1.7 节）中定义。

_示例：_

| 会议            | 频率            | 时长    | 目的                               |
| --------------- | --------------- | -------- | ------------------------------------- |
| 工作会议        | 每周/每两周      | 60 分钟 | 技术讨论、提案审查                 |
| 办公时间        | 每月            | 30 分钟 | 面向新成员和观察者的开放问答        |

<a id="8-deliverables--success-metrics-wg-only"></a>

#### 8. 交付物与成功指标（仅限 WG）

**当前工作项：**

| 项目           | 状态                  | 目标日期 | 负责人 |
| ------------- | --------------------- | ----------- | -------- |
| SEP-XXX: 名称 | 草案/审查中/已批准     | 日期      | 姓名   |

**成功标准：** 衡量 WG 成功的可量化结果。

季度报告要求在治理规则（第 1.8 节）中定义。

IGs 不跟踪正式交付物，但可以在章程中列出当前讨论主题或计划输出（问题陈述、建议等）。

<a id="9-changelog"></a>

#### 9. 更新日志

记录章程版本、日期和变更。

<a id="rationale"></a>

## 理由

<a id="why-separate-governance-from-charter-template"></a>

### 为什么要将治理与章程模板分开？

将固定的治理规则与按组定制的章程模板分开，可以清楚地表明哪些内容在所有组之间是一致的（决策制定、成员层级、升级机制），以及哪些内容由各组自行定义（范围、领导名单、交付成果）。这可以防止各组在流程上无意中偏离，同时在关键之处保留灵活性。

<a id="why-cover-both-wgs-and-igs"></a>

### 为什么同时覆盖 WG 和 IG？

工作组和兴趣组用途不同，但共享共同的运营需求——领导、会议要求、沟通渠道和升级路径。统一的治理框架既能确保一致性，又能清楚说明 IG 适用更轻量的要求（没有正式决策权、没有交付成果跟踪、没有季度报告）。

<a id="why-a-standardized-template"></a>

### 为什么需要标准化模板？

标准化：

- 确保所有组都回应关键治理问题
- 让社区成员更容易理解任何一个组的运作方式
- 降低组建新组的管理开销
- 通过明确文档建立问责

<a id="why-explicit-authority-tables"></a>

### 为什么要显式的权限表？

权限表直接回应了“权限不清晰”的反馈。通过枚举决策类型和所需批准，WG 和社区成员可以准确知道哪些事项可以自主决定，哪些需要升级处理。IG 不适用于这一点，因为它们产出的是建议，而不是具有约束力的决定。

<a id="why-tiered-participation"></a>

### 为什么采用分层参与？

不同的参与层级满足不同的社区需求：

- **观察者** 可以在没有承诺的情况下学习
- **参与者** 可以贡献，而无需承担 WG 成员的全部责任
- **WG 成员** 承担问责，并获得决策权（主要适用于 WG）
- **负责人/协调人** 提供运营连续性

<a id="why-lazy-consensus-as-default"></a>

### 为什么默认采用懒惰共识？

懒惰共识：

- 使例行事项的决策更高效
- 减少会议负担
- 通过公告/截止日期结构记录决策
- 为实质性关切保留阻断权

投票仅保留给有争议或高影响的决策。

<a id="model-inspiration"></a>

### 模型灵感

此模板改编自 Kubernetes 的治理结构，并根据通过社区访谈识别出的 MCP 特定需求进行了定制。

<a id="backward-compatibility"></a>

## 向后兼容性

<a id="transition-for-existing-groups"></a>

### 现有组的过渡

在本 SEP 被接受时已经存在的工作组和兴趣组将被保留——它们被视为有效的组，无需通过 1.9 节中定义的组建流程重新申请。

不过，现有组必须在本 SEP 被接受后的 **8 周** 内创建符合第 2 部分模板的章程。在此过渡期间：

- 现有组继续按照当前流程运作
- 负责人/协调人负责起草章程
- Core Maintainers 将审查并批准 WG 和 IG 章程
- 未能在 8 周内产出章程的组将被视为非活跃，并进入退役流程

<a id="security-implications"></a>

## 安全影响

没有直接的安全影响。然而，清晰的权限分配和决策流程通过确保决策在适当层级并带有适当问责，间接支持了安全性。

<a id="reference-implementation"></a>

## 参考实现

该 SEP 的实现包括：

1. `docs/community/working-interest-groups.mdx` — 治理规则（第 1 部分），作为 modelcontextprotocol.io 上的 Working and Interest Groups 页面发布
2. `docs/community/charter-template.mdx` — 可复制的章程模板（第 2 部分），由上述页面链接
3. 这两个页面都已添加到 `docs/docs.json` 中的 Community → Governance 导航组下
4. 现有的 WG 和 IG 必须在接受后 8 周内于 `docs/community/<name>/charter.mdx` 创建符合规范的章程
