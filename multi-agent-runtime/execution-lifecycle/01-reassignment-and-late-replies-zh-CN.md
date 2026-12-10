# Task 已改派给 B，A 的完成报告还算数吗？

[English](./01-reassignment-and-late-replies.md) | [繁體中文](./01-reassignment-and-late-replies-zh-TW.md) | [简体中文](./01-reassignment-and-late-replies-zh-CN.md)

协调者请 Worker A 检查地址验证函数，等了一段时间还没收到答复，便把同一项 Task 改派给 Worker B。账本上的负责人刚换成 B，A 的回信就到了：“我在 R1 版本上跑过台湾地址测试用例，报告见附件。”值班人员可以先把回信记在 A 的原指派记录下。这份报告能不能用来结案，还得看 B 接手时要验证哪个版本、哪个用例。

## A 回复的是哪一封指派消息？

假设两封指派消息的任务编号都是 T17。发给 A 的原消息编号是 M1，改派给 B 的新消息是 M2。A 的回复标为 `done`，`in_reply_to` 指向 M1。沿着这个字段找到原消息，再核对发件人是 A，就能把报告归到第一次指派下。如果回信只提到 T17，找不到对应的原消息，值班人员可以先保留附件，请 A 补充原消息或测试记录的位置。

![T17 改派给 B 后，A 的 done 回复才到达。回复指向原指派 M1，B 在 M2 上的进度仍需另查。](../../assets/multi-agent-runtime/execution-lifecycle/01-reassignment-and-late-replies/late-reply-after-reassignment-en.svg)

Munder Difflin 的 Hive 协议用 `in_reply_to` 记录回复与原消息的关系，`done` 可以结束这次消息往来。在下方链接所指的版本中，Task 卡单独保存 `assignee` 和 `status`，派工指南要求协调者在分派任务时登记负责人。A 的回复表明 A 已就原指派提交报告，Task 卡上登记的 T17 负责人是 B。至于 B 是否已读 M2，还得查 B 的收件和执行记录。[Hive 消息协议](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/HIVE.md#L96-L119) · [Task 卡字段](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L193-L210) · [派工指南](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L2695-L2697)

## A 的报告还能用在哪些地方？

| A 的报告说明了什么 | 这项 Task 该怎么记录 |
|---|---|
| M2 仍要求在 R1 上验证同一个地址。A 的报告列出了输入、预期值和实际结果，符合当前的验收条件。 | 有验收权限的人可以采用 A 的结果，记下由 A 执行测试，以及验收依据的是哪份报告。如果据此结案，协调者还要通知 B 收尾，并核实 B 是否已经开始执行 M2。 |
| A 验证的是 R1，M2 指定的交付版本已改为 R2。 | 把通过结果记在 R1 名下，B 可以沿用测试输入。R2 的结果仍待 B 报告。 |
| A 写了“通过”，但附件打不开，或报告里缺少测试版本。 | 在 M1 下记明已收到回复、还缺哪些证据，保留 M2 的当前状态。等 A 补齐材料，再与当时有效的指派要求核对。 |

## 改派与结案同时写回时

如果 A 的回复先到，协调者可以先验收结果，再决定是否还要派给 B。更难排查的是，处理回复的一方读取 T17 时，当前指派还是 M1，但在核对报告期间，另一方已把 T17 改派到 M2。如果前者只凭先前读到的负责人把 T17 标为“完成”，就会把后来的指派也一起关闭。

![协调者读取 T17 时，M1 仍然有效。核对 A 的报告期间，T17 已改派给 B。写入完成状态的条件是当前指派仍为 M1，因此 M2 保持原状。](../../assets/multi-agent-runtime/execution-lifecycle/01-reassignment-and-late-replies/conditional-task-completion-en.svg)

在这个教学案例中，可以把“T17 仍对应刚才验收的那次指派”作为写回条件，让条件检查和状态更新在同一次操作中生效。如果当前指派已换成 M2，就保留 M1 的报告，重新读取 M2 的要求再做决定。只核对 Worker 名称仍有漏洞。假如任务从 A 转给 B，又转回 A，两次派给 A 的工作可能要求不同的版本，范围也可能不同。

**待实测**　在同一项测试 Task 上，分别让 A 的回复在改派前和改派后到达，再安排第三种时序，让改派发生在读取 M1 之后、写回之前。每次都核对原消息和回复的 ID、Task 卡最终的负责人和状态，并检查能否找回 A 的产物。上述写回条件是这个案例的设计选择，Munder Difflin 在这三种时序下的实际表现仍待验证。

[返回 Multi-Agent Runtime（繁体中文）](../README-zh-TW.md)
