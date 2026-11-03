# Tea 架构

**当前 Profile**：`simple-layered`

产品阶段和业务入口见 [Tea 概览](../docs/product/tea/overview.md)，规则见[会话托管](../docs/product/constraints/session-hosting.md)；跨工程的消息接手、模型恢复、一次审核、可靠提交与失效见[Tea 处理与提交契约](../docs/architecture/business-submission.md#3-tea-审核提交与失效)。

## 1. 定位与边界

Tea 是消息处理业务 App，与 Mint 共用每渠道唯一的 ChannelApp 和企业安装实例；跨实例外部身份不打通。Tea 负责重点消息提醒、待办提取、账号问答及版本、托管设置、候选、草稿、审核记录、依据与只读结果关联。企业另行开通存档并配置凭据和密钥是 Tea 消息功能前置；Mud 负责存档拉取、解密与可靠同步，提供授权消息。Stem/Celt 执行发送；生成器不能自行产生外部副作用。当前知识是账号手工文字问答，不复用群发 Content/素材为知识，不引入通用 KB、策略优先级或自由 Workflow。

业务切片依总仓推进：先在 Sage 提供审核后发送的完整流程，关键词/检索、精确匹配直接回复和人工接手按各自主故事引入；Iris 后续接入时操作 Tea 中的同一份草稿。质量比较继续暂缓，内部测试不扩大产品能力。

提醒 US-090、待办提取 US-091 保持 draft，通知对象/渠道、提取与确认交互未定，不预建外发通知或新的任务管理产品。存档配置见 US-089；来源失效停止新处理及未开始自动发送，不默认终端读取兜底。

## 2. 模型与持久化

| 聚合/记录 | Tea 本地职责 |
|---|---|
| QA / QAVersion | 所属账号文字问答、固定知识版本及适用许可关联 |
| ReplyPolicy | 账号托管和已有排除配置，变更版本及生效关联 |
| ReplyCandidate | 触发消息引用、处理版本、业务去重及接手状态 |
| ReplyDraft | 当前有效稿、全文/版本、知识依据、起点及失效原因 |
| ReplyApproval | 一次审核决定、最终稿版本/文本与实际审核人 |
| Submission | 发送决定、稳定幂等键、原消息/稿/Task 关联与响应状态 |
| ReplyOutcome | Stem Task/Execution/Proof 引用、来源版本、水位和新鲜度 |

这些业务聚合按所属 Account 判定权限，不另保存独立 Owner 或使用范围。记录来源和审核过程所需的审计信息，不因此授予任何权限。Tea 经服务身份查询 Mud 的当前账号权限与授权消息，不冗余成员树；[Own/Use 及依据可见性](../docs/product/constraints/permission-model.md)只在总仓维护。ReplyOutcome 不复制或裁决执行终态。

本地 CAS/claim 保护并发编辑、审核和生成结果提交，claim 只是内部互斥，不增加用户“领取审核”功能；状态枚举实现[产品状态机](../docs/product/constraints/state-machines.md)，不另创建策略发布/审批平台的生命周期。

## 3. 生成、审核与提交

`可靠接手消息 → 按已定排除规则筛选 → 授权取问答与最小上下文 → 生成/需人工 → 固定当前稿 → 一次审核 → 持久 Submission → Stem 单目标任务 → 只读回执`。直接回复只在后续获准的具体问答版本条件下旁路人工审核，不旁路依赖校验、额度或发送幂等。

**输入与生成**

ContextBundle 记录实际问答、来源和必要版本关联，秘密及不获准正文不进模型或日志；模型输出须 Schema 校验，提示注入内容始终是数据。

GeneratorPort 强制超时、token/cost 预算及 Provider 数据政策，失败明确转人工，不静默选用未经许可内容。I/O 并发和 Provider 配额隔离，慢模型不阻塞接手水位；精确预算及实际固定模型随采用切片验证。

生成结果提交前重新核对触发消息、知识许可和有效稿；晚到结果不能覆盖当前稿。

**审核与稳定提交**

审核接受与稿版本/最终文本绑定，本地事务保存决定及稳定提交关联；Tea 以当前 Account Owner、服务 Creator 提交，实际审核人另记。审核不是 Stem 第二次 Confirmation 的前置审批，不新增额外确认或另一位审批人；跨域可靠衔接按总仓提交契约设计。

业务去重绑定原客户消息，不能靠 policy version、新 `reply_purpose` 或换 command ID 再发一次。提交响应未知时，保留原键并查询 Stem 是否已经接受。执行结果未知时，以 Stem 的执行记录为依据，由有权人员核实；旧操作尚未核清时，不能换稿创建第二个发送。

### 3.1 业务模块

| 模块 | 本地职责 |
|---|---|
| Inbox / Candidate | 按实例与消息引用保存 MessageCursor、持久接手、来源去重和处理状态；与 Mud 存档检查点分开 |
| Knowledge / Policy | 问答版本、托管配置与当前业务排除规则 |
| Context | ContextBundle、Citation、Redaction；授权取数、裁剪和依据 |
| Generation | GeneratorPort、PromptVersion、DraftVersion；窄模型适配与结构化校验 |
| Review | 稿版本校验、编辑/发送/不发、并发及实际审核人 |
| Delivery | Submission、Stem 引用、稳定键和响应对账 |
| Outcome | 原消息→知识/稿→审核→Task/Proof 关联与有权投影 |

### 3.2 版本与失效

草稿有效期和发送任务未开始期限分别从各自原业务起算点继续计算，恢复或锁释放不延长期限；起算规则见[审核与失效](../docs/product/constraints/session-hosting.md#4-审核与失效)及[发送、关闭与任务](../docs/product/constraints/session-hosting.md#5-发送关闭与任务)。

同会话发送上限按[会话托管 §2](../docs/product/constraints/session-hosting.md#2-哪些消息会起草)的滚动窗口计算，审核发送与直接回复合计。恢复或锁释放不能清空已发送、发送中或结果未知的名额占用；只有证实未开始就取消的发送才释放相应名额，不以草稿起草时间另建固定额度窗口。

知识变化、客户追加、人工回复、关闭、排除规则变更等各按[会话托管](../docs/product/constraints/session-hosting.md)的具体规则失效或取消，不用统一“策略变更”信号全部追溯。无 Task 的稿不能被强造为 Task `needs_attention`；已有发送意图/Task 的替代稿，须先核清旧操作，并确认其未开始且已取消。

### 3.3 接口与非功能

按问答/托管配置、稿编辑/一次审核、授权查询划分应用 API，写操作带适用的版本与幂等关联。接口不暴露通用 policy studio、claim 分配、样本评估或任意起草产品。

### 3.4 BullMQ 异步节点

| 工作 | 本地队列组织 | 完成与恢复依据 |
|---|---|---|
| 消息接手 | `tea-inbox` Worker 保存 Candidate/水位及必要 Outbox | 不等待生成，重复来源不重复接手 |
| 生成 | `tea-generation` 有界模型调用，固定输入版本与 deadline | 受控有限重试、超时转人工；晚到结果重验有效性 |
| 到期检查 | delay/Job Scheduler 唤醒已有业务期限检查 | 重验当前稿/权限/取消，不重置期限或从 Job 直接发送 |
| 发送提交 | `tea-submission` 使用持久 Submission key | 超时原键对账，不创建第二次回复 |
| 结果投影 | `tea-outcome` 按 Stem 来源版本更新 | 断档有权补查，未知先可见、核实后更新 |

同一候选允许替换的计算可防抖，不合并丢弃不同客户消息。业务决定、Outbox 与阶段接手的原子性由本地事务保证，Worker/Redis 恢复不等同重新起草或发送；具体故障窗口遵守总仓异步契约。

## 4. 依赖与验证

采用[技术栈基线](../docs/architecture/technology-stack.md)的 TS/Node.js/Fastify、TiDB/Drizzle 和原生 BullMQ；Seed 只提供真实需要的技术原语，知识/候选/审核/发送与 SQL 留在 Tea。资源与运行配置见[部署设计](../docs/DEPLOYMENT.md)。

按[观测规范](../docs/architecture/observability.md)关联消息、Candidate、Draft、Submission 和 Stem，区分接手积压、生成/审核/回执等待、拒绝与重复抑制，不导出上下文正文。[真实模型验收](../docs/product/constraints/acceptance.md)覆盖有/无知识、并发审核、局部撤权、知识失效、取消竞争、晚到生成、提交未知和每消息最多一次成功；受控替身仅用于离线回归与故障注入。
