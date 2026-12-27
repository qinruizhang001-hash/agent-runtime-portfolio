# Agent Runtime Portfolio

这里记录我在 Agent 工作流恢复、多智能体调度和持久化一致性上的实验与开源贡献。

## 网络分区与检查点接管

在单台物理机的隔离容器中运行 **3 个 etcd 成员、3 个 PostgreSQL 实例和 3 个执行进程**。etcd 负责协调层选举，Patroni 负责数据库主备切换，实验任务用 PostgreSQL 条件更新竞争租约并校验任务代次。

- **提交前断连与提交后确认丢失。** 接手者用同一个执行 ID 读取新主库中的检查点。读到 `running` 就重建审批点，读到 `suspended` 就直接恢复审批。
- **多数派丢失与恢复。** 隔离超过 36 秒后逐一查询，三个数据库都处于只读状态。恢复两个 etcd 成员连通后，两次实验分别在 37.943 秒和 38.563 秒完成任务。
- **连续两次接管。** 首个接手进程在审批前或最终结果写入后退出，另一进程等租约自然到期后取得第 3 代所有权，分别恢复审批或读取已持久化结果。旧执行者用过期代次写入测试值时更新 0 行。

[技术报告](reports/agent-failover.md) · [离线交互时间线 HTML](reports/recovery-timeline.html) · [28 组实验观测 JSON](evidence/observations.json)

将 HTML 下载后用浏览器打开，可切换八种场景，查看选主、主库切换、旧写入判定及任务完成的时间。时间来自本机实验，业务输入为合成数据。两次接管实验检验了指定的退出时点与任务表写入。

## 代表开源贡献

| 项目 | 改动 | 状态与证据 |
| --- | --- | --- |
| Google ADK Go | 恢复人工审批后等待节点的原始输入，沿历史触发边重建多前驱输入 | 已合并 [#2960](https://github.com/google/adk-go/pull/2960) |
| OpenMultiAgent | 保留二次重启时仍在排队的工具续跑任务，取得接管租约后复读快照以拒绝旧状态 | 已合并 [#797](https://github.com/open-multi-agent/open-multi-agent/pull/797) · [#806](https://github.com/open-multi-agent/open-multi-agent/pull/806) |
| GoClaw | 将等待执行槽移出会话锁，用队列失效检查解决批次交接时的消息丢失 | 已合并 [#1772](https://github.com/nextlevelbuilder/goclaw/pull/1772) · [#1785](https://github.com/nextlevelbuilder/goclaw/pull/1785) |
| Paperclip | 插件任务执行和结果待落库时继续续租，接管后拒绝迟到结果推进调度时间 | 提交 [#27379](https://github.com/paperclipai/paperclip/pull/27379) · [#27387](https://github.com/paperclipai/paperclip/pull/27387) |
| VoltAgent | 保留 PostgreSQL 主备切换的原始写入异常，在落库确认后发布暂停事件 | 提交 [#1642](https://github.com/VoltAgent/voltagent/pull/1642) · [#1643](https://github.com/VoltAgent/voltagent/pull/1643) |

## English overview

This portfolio documents an Agent workflow failover experiment with three etcd members, three Patroni-managed PostgreSQL instances, and three worker processes on one physical host. The lab covers quorum loss, PostgreSQL promotion, ownership fencing, and two consecutive worker takeovers. Recovery uses the persisted execution state to choose between rebuilding an approval point, resuming an existing approval, and publishing a previously committed result. The table above links to the upstream contributions, with merge status recorded separately from test results in the [report](reports/agent-failover.md).

Implementation and test work used AI assistance, as disclosed in the linked PRs.
