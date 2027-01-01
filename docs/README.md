# ThreadPort documentation

- **[v0.2 首版开发文档](v0.2/README.md)** — 产品边界、架构、契约、阶段任务、验收、审查和发布。
- **[后续分阶段开发计划](superpowers/plans/2026-11-04-real-agent-certification-and-command-center.md)** — 真实 Agent 接续认证、多会话指挥台及后续五个方向的工作包、验收与独立会话协作约定。
- [CERT-01 隔离认证工具](verification/agent-certification-harness.md) — 固定任务、准备/只读产物判定、证据格式、退出码与待独立复核边界。
- **[分阶段实施计划](superpowers/plans/2026-09-14-threadport-v0.2.md)** — 6 个阶段、21 个交付任务，从 T01 开始。
- [本地开发环境](LOCAL-DEVELOPMENT.md) — 当前工作区的运行方式。
- [v0.1 历史开发手册](DEV-PLAYBOOK.md) — 已有适配器/CLI 的开发历史；不作为 v0.2 的执行顺序。

GitHub 稳定版资产是提交 `4854c4079985c5fe03e6bcf2720ca73f5e35229d`、schema 11 的 `threadport-0.2.1.tgz`。开发线 `main` 是提交 `69bb7f8e37743b146dfe953a36805ba019ad0e5d`、schema 15。两边的包版本字符串都是 `0.2.1`；同一版本字符串对应两套数据库。npm publication 仍待身份验证。已实现本地任务工作台、预览和终端接续。开发目标与实测状态以 [整改状态与证据](verification/remediation-progress-2026-09-16.md) 和 [发布验证记录](verification/release-0.2.0.md) 为入口；真实 Agent 认证和外部用户验收仍未完成。
