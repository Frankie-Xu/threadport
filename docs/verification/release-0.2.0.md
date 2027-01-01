# v0.2 发布决策：GitHub stable 已发布，npm 仍未发布

## 当前公开身份

GitHub 稳定版资产 `threadport-0.2.1.tgz` 绑定提交 `4854c4079985c5fe03e6bcf2720ca73f5e35229d`，SQLite schema 为 11。开发线 `main` 当前为提交 `69bb7f8e37743b146dfe953a36805ba019ad0e5d`，schema 为 15。两边的包版本字符串都仍是 `0.2.1`。同一版本字符串对应两套数据库：已发布 GitHub 资产与开发 `main`。旧二进制拒绝打开更新的 schema。

## 2026-09-23 v0.2.1 stable 发布记录

GitHub 稳定版资产绑定提交 `4854c4079985c5fe03e6bcf2720ca73f5e35229d`，当时包版本字符串为 `0.2.1`，schema 为 11。tag [`v0.2.1`](https://github.com/Frankie-Xu/threadport/releases/tag/v0.2.1) 和 [GitHub Stable Release](https://github.com/Frankie-Xu/threadport/releases/tag/v0.2.1) 已创建，main CI run [`35812593138`](https://github.com/Frankie-Xu/threadport/actions/runs/35812593138) 的 Ubuntu、macOS、Windows Node 24 与 aggregate check 全部通过。该记录描述已发布资产；当前开发 `main` 见上文「当前公开身份」。

GitHub asset `threadport-0.2.1.tgz` 为 264 个文件，`trackedChanges=false`，`sourceCommit=4854c4079985c5fe03e6bcf2720ca73f5e35229d`，SHA-256 为 `8659e7d286d8cf29d6ab7aac7c92fe57b3dd0359e9719ce0bf01a25c4ecd7d08`，SHA-512 integrity 为 `sha512-n4lIFDUnpeLwFwNkFrGcS1V1bqLLh2MzxIkXX1yuNekGbMZVtqBkxkzYXEPI7invSBQyaJ+8KPwkX+7Gy4iJ0g==`。证据见 [stable package manifest](packages/control-plane-stable-0.2.1.json)。

npm stable publish 尚未执行：`npm whoami` 返回 `ENEEDAUTH`，当前环境没有 `.npmrc` registry token，也没有 `NPM_TOKEN`。因此 `npm view threadport@0.2.1` 当前返回 404；GitHub stable asset 是当前唯一已发布分发渠道。不要把 npm 未发布写成已完成。

T14-B/T18、T20/T21、Q01–Q24 和 S01–S36 仍按真实证据保持 `unknown`、`coverage-gap`、`not_run` 或 `HOLD`；stable GitHub Release 不替代真实 Agent 或外部用户认证。

## 历史 0.2.0 发布决策

PR #70 已于 `80f6220bd3f4ef8ee23c88b38d75aee5a589b824` squash merge，合并后的三平台 Node 24 CI 已通过，但当前没有 0.2.0 stable 发布。稳定发布在创建 tag/Release 或执行 npm publish 前暂停：npm registry 已存在同名 `threadport@0.2.0`，其 `gitHead` 为其他仓库的 `7fe3e8d76419b48c7e1594a23959182a2838954b`，且当前环境 `npm whoami` 返回 `ENEEDAUTH`。不能把当前项目的 merge SHA 写成同一 npm 版本，也不能在身份验证缺失时执行发布。

| 门禁 | 状态 | 证据与解锁条件 |
| --- | --- | --- |
| T15 本地工作台 | L2 集成 | PR #49/#50 三平台自动 CI；不等于真实 Agent 认证 |
| T16 性能预算 | 合成验收通过 | [批量索引验收](batched-indexing-2026-09-21.md)：macOS/Ubuntu 首次索引 19.00/19.11s，全部固定容量预算通过；不替代真实环境认证 |
| T17 数据生命周期 | L2 集成，#52/#53/#54 已合并 | [分包记录](t17-data-lifecycle.md)；删除失败、并发与关闭已通过本地回归 |
| T18 真实平台/Agent | HOLD | [24 格矩阵](agent-matrix-beta.md)：旧包 3/24 格已运行（2 pass、1 with issue），21 格未运行 |
| T19 安装包 | 集成验证 | [产物流程](package-rc.md)；开发包已验证；最终 RC 仍依赖真实认证 |
| T20 外部用户 | HOLD | [用户表](user-study-v0.2.md)：0 名已观察参与者 |
| T21 stable 决策 | BLOCKED | npm 包名/版本已被其他仓库占用，当前 npm 身份验证也不可用；真实 Agent、外部用户和原始范围证据仍未关闭 |

不以补齐文档代替通过门槛。下一步为在安静参考机复测性能、取得两个平台的真实 Agent 条件与用户许可；任何真实失败回到所属模块的小 PR 修复。最终候选必须重新执行 check、test:e2e、test:package，保存产物 SHA-256，再逐条完成 Q01–Q24 审查和明确的发布授权。

Release Notes 草稿：实验性本地任务收件箱、历史搜索、人工修订、完整接续预览、终端确认及本地数据管理；Node 24。支持范围按实际认证矩阵列出，当前不宣称稳定版支持。没有测量依据的效率提升、用户数量或增长百分比不进入发布说明。

[Q01–Q24 审查索引](rc-checklist-v0.2.md) 列出自动证据与不能替代的真实门槛。当前快照版本为 0.2.0-dev.0，不冒充 alpha/RC/stable。

当前 R01–R08 分阶段开发修复及 Node24 合成验证见 [整改状态](remediation-progress-2026-09-16.md)。R06 内部 Agent 证据、R07 真实 CLI 复测及 R08/R09 的剩余认证仍未关闭；本页历史成绩不自动延伸到新提交。

## 2026-09-22 开发预发布记录修正与 control-plane 候选

已复核公开 GitHub prerelease `v0.2.0-dev.0`：tag 指向 `967ceee`，CI aggregate run 为 `35719556446`，资产 `threadport-0.2.0-dev.0.tgz` 的真实 SHA-256 为 `b3cb66cb671930d021bda9e710d96a617068b1700d2e1f1c4bb576b91dee3a6c`。发布说明中的 hash 占位文本已替换为该值；这只修正已发布开发快照的交付记录。

新的 control-plane reviewed candidate 绑定合并提交 `80f6220bd3f4ef8ee23c88b38d75aee5a589b824`；隔离 Node 24.19.0 / Windows x64 验证通过 83 个测试文件、526 个测试、11 个浏览器测试和 264 文件安装包。候选 tarball SHA-256 为 `9ea561a2a3a990b1c9fc048fdeb04413f7c69344a63da2314c8bf15fb86389ce`，SHA-512 integrity 为 `sha512-+Ud+IAh5zoCTJzPt9poq4Jj6oDnYlGOX38nvwwzch4NG0keG7Ha/c0QlX795CujFUgfry0/zHvvKMf3N1rfXUw==`；证据见 [reviewed package manifest](packages/control-plane-reviewed-80f6220.json)。合并后的 GitHub CI run [`35756796936`](https://github.com/Frankie-Xu/threadport/actions/runs/35756796936) 的 aggregate check、Ubuntu Node 24、macOS Node 24、Windows Node 24 全部通过。完整门禁和首次失败记录见 [control-plane review](control-plane-review-2026-09-22.md)。

stable 保持 BLOCKED：真实 Agent、外部用户、Q01–Q24 和原始 S01–S36 证据没有因本次候选验证而关闭；同时 npm 包名/版本冲突和 npm 身份验证缺失尚未解决。本次未创建 stable tag/Release，未执行 npm publish、真实 Agent 登录或用户招募。执行边界和证据见 [开发交接记录](control-plane-handoff-2026-09-22.md)。

## 2026-09-18 候选复核

候选工作树最新提交为 `e608372`；代码修复提交为 `6db8c71`，其后仅追加候选绑定性能原始证据与文档。`npm run check` 已通过（440 个测试），浏览器流程 7/7 通过，隔离安装包检查 217 个文件通过。固定容量性能证据绑定 `6db8c71`，Node 26/macOS API p95 为 324.85ms，R08 仍为 HOLD；这不是 Node 24/Ubuntu 的发布认证。Windows Node 24、真实 Claude/Codex 接续、原始 36 项规格和外部用户观察仍保持未验证或 unavailable，不能解除发布 HOLD。

## 2026-09-19 本地环境模拟补充

最新证据候选为 `8378962`，本机 Node 24 源码、浏览器和隔离安装包检查均已完成；Docker `node:24-bookworm` 用户态检查报告 437 项通过、3 项既有跳过。Node 24 固定容量 API p95 为 322.78ms，仍超过 300ms 门槛，性能继续 HOLD。该记录不扩大为 Ubuntu CI、Windows 实机、真实 Agent 接续或外部用户认证；完整边界见 [本地环境证据](local-environment-2026-09-19.json)。

随后提交 `382b3dc` 将 Codex 0.155.0-alpha.9 的已核对 help/resume 参数加入显式版本白名单，并保留未知版本的 `unverified` 结果。该变更通过 442 个测试和 217 文件隔离安装包检查；它只更新接口探测兼容性，未改变真实 Agent、认证或发布 HOLD 状态。

## 2026-09-21 性能预算闭环

运行时代码 `829a862` 的两平台合成性能预算已全部通过，Node 24 本地完整检查为 520 项测试通过。T16 不再以既有索引/搜索预算超标阻断当前候选；真实 Agent/目标环境、原始范围验收及外部用户观察仍未完成，stable 决定继续 HOLD，不创建稳定版 tag 或 Release。详见 [批量索引验收](batched-indexing-2026-09-21.md)。
