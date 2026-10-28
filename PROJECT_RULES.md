# Tea 工程规则

本工程遵守[总仓项目规则](../PROJECT_RULES.md)；本文只补充本工程适用差异。技术栈为 TypeScript / Node.js / Fastify，版本及边界以[本工程架构](ARCHITECTURE.md)和[技术栈基线](../docs/architecture/technology-stack.md)为准。

## 本工程约束

- 问答/托管、Candidate、Draft、审核、Submission 和 Outcome 各有本地职责；模型只能形成受控建议，不能越过业务用例直接发送。采用范围见[Tea 架构](ARCHITECTURE.md)。
- 稿版本 CAS/claim 仅是内部并发机制，不新增用户领取功能；审核与发送关联按[Tea 提交契约](../docs/architecture/business-submission.md#3-tea-审核提交与失效)验证，不叠加第二次确认或以新 purpose 绕过单消息幂等。
- 生成与接手隔离，验证晚到结果、局部撤权、知识失效、原期限和未知响应；真实模型验收与离线替身按总仓交付约束区分，不留完整敏感上下文日志。

## 检查要求

当前文档变更须检查结构、链接/锚点、语义及 diff。实现建立后，本工程在真实清单/CI 中登记问答、托管、草稿与审核所需的静态、行为、契约检查及必要的环境验证。只运行已配置且适用于本次变更的检查，不使用占位命令，不宣称尚未验证的门槛已通过。
