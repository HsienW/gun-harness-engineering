# 协调者要求停止，Worker 真的停了吗？

[English](./02-worker-cancellation.md) | [繁體中文](./02-worker-cancellation-zh-TW.md) | [简体中文](./02-worker-cancellation-zh-CN.md)

操作人员说“先停”时，A 刚把地址验证函数写入文件，B 正在跑测试，C 还没收到整理报告的指派消息。协调者暂停了这项 Task 的后续派工，也请 B 停下来。几秒后，协调者收到 B 的 `done` 回复，信里说“12-1號”测试通过。值班人员该把这次测试记为完成，还是中止？

在[《用户说“先停”，平台能承诺停到哪里？》（繁体中文）](../../multi-agent-harness/interaction-and-feedback/01-stop-across-workers-zh-TW.md)中，协调者先告诉用户“已请求停止，等待确认”。要更新这条回复，得逐项查清发出停止请求时，哪些工作还在进行。

| 当时的进度 | 值班人员要查的记录 | 能确认什么 |
|---|---|---|
| A 已写入文件 | 打开 A 的工作区，核对版本和 diff。 | 可以看出文件里还保留着哪些改动。要确认 A 已停止后续修改，还得查这次指派下是否仍有写入操作在执行。 |
| B 正在跑测试 | 从指派消息查到这次测试的运行编号，再查测试工具的终止记录。 | 可以判断这次测试是正常结束还是中途停止。如果只有停止请求的回执，结果仍待确认。 |
| C 尚未收到消息 | 核对同一条指派消息的撤回和投递记录。 | 确认消息在派发前已撤回，才能记为“未派出”。如果消息已进入收件箱，还得查 C 是否已经开工。 |

## B 的状态更新了，停止请求传到哪里了？

假设 B 收到的指派消息是 M2，要求验证版本 R2。B 第一次跑测试时没有选中任何用例，第二次才选中“12-1號”。沿用[模型与工具执行篇的编号](../model-and-tool-execution/01-tracing-worker-test-runs-zh-CN.md)，这两次运行分别记为 E1、E2。协调者要求停止时，B 正在跑 E2。

以 Munder Difflin 的操作界面为例，操作人员要求 B 停止时，主进程收到 `control:halt`，根据 Agent ID 设置 `halted`，随即返回控制状态。这份回执能确认平台登记了针对 B 的停止请求。调用时没有指定 M2 或 E2，如果 B 已经换了任务，就得再查请求生效时 B 正在做什么。[主进程接收停止请求](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/index.ts#L5793-L5797) · [控制状态的读写](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/control.ts#L91-L108)

B 的状态栏又更新了一次，测试可能还在跑。HookServer 处理 `Status` 时会提前返回，跳过停止检查。等到下一个适用的 hook 触发，HookServer 查到 B 的 `halted` 仍为真，才会返回 `continue: false`。如果这个 hook 在工具返回结果后才触发，E2 可能早就跑完了。[HookServer 如何处理状态更新和停止请求](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/core/hookServer.ts#L630-L659)

![主进程登记针对 B 的停止请求后，HookServer 处理 Status 时跳过停止检查。E2 正常跑完并返回结果，下一个适用的 hook 触发时，HookServer 才返回 continue: false。](../../assets/multi-agent-runtime/execution-lifecycle/02-worker-cancellation/halt-request-and-test-completion-en.svg)

## CLI 已退出，还要查 E2 吗？

假设值班人员一直没等到 hook 响应，后来查到有人关闭了 B 的终端。这里还有一段时间差。Munder Difflin 的 `kill(id)` 调用 `s.proc.kill()` 后，会通过 `ensureKilled` 安排后续清理。主进程可以先移除这个 PTY 的登记记录并返回成功，稍后才清理进程树。[PTY 关闭流程](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/pty.ts#L1081-L1097) · [延迟清理进程的条件](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/procKill.ts#L89-L108)

如果测试工具另起了子进程，值班人员还得核对该进程的退出记录。如果 B 把测试提交到远端执行，就要拿 E2 对应的作业编号去执行服务查询。即使 B 的 CLI 已退出，远端作业仍可能显示“运行中”。这时交班记录可以写“B 的 CLI 已退出，E2 仍在运行”，并留下作业编号供下一班追查。

## 停止请求先发出，测试通过的报告后到

回到开头那封 `done` 回复。沿着 `in_reply_to` 找到 M2，只能确定 B 回复了哪条消息。如果附件显示 E2 在 R2 上跑过“12-1號”，预期结果和实际结果都是“接受”，测试工具也记录了 E2 正常结束，值班人员就可以写下“E2 已跑完，用例通过”。回信来得晚，并不能说明 B 收到停止请求后又跑了一次测试。

另一种情况是执行服务已把 E2 记为中止，附件里却有一行写着“通过”。先查这一行属于哪次运行。即使它确实来自 E2，也可能只是某条用例在中止前已经跑完了。值班人员可以保留这条用例的结果，整次运行的状态仍按服务的终止记录登记。

假设平台原本会在收到 B 的 `done` 回复后，指派 C 整理报告。协调者读到“允许派工”后，正准备把消息放进队列。如果操作人员在这段时间里暂停了任务，协调者刚读到的状态就过期了。[改派与结案同时写回时](./01-reassignment-and-late-replies-zh-CN.md#改派与结案同时写回时)

在这个教学案例中，平台把“M2 仍然有效、Task 仍允许派工”作为入队条件，让条件检查和消息入队在同一次操作中生效。如果暂停请求先一步生效，平台只把测试报告保存在 M2 名下。如果指派消息先入队，协调者还得查能否在投递前撤回。消息已经送达时，就要向 C 确认进度。

## 到了交班时仍查不到结果

假设协调者等了 30 秒，既没收到 E2 的终止记录，也连不上执行服务。这 30 秒是本例中协调者的等待时限。值班人员可以先结束等待，留下这份交班记录。

> 已暂停后续派工。A 的改动仍保留在 R2 中，发给 C 的指派消息已在派发前撤回。平台已登记针对 B 的停止请求。等了 30 秒，仍查不到 B 执行 M2 时那次测试（E2）的结果。请下一班先向执行服务查询 E2，再决定是否需要重跑。

**待实测**　在 Munder Difflin 的测试工作区，让 B 跑一项能记录开始时间、结束时间和中止原因的测试。分别在测试进行中、测试跑完但尚未回信时请求停止，再试一次让 CLI 退出、远端作业继续运行。每一轮都核对停止请求的回执、hook 响应、测试服务的最终记录和 C 的收件箱。各个 CLI 能否中止正在运行的工具，以及暂停后能否拦下发给 C 的指派消息，仍需逐一验证。

[返回执行生命周期](./README-zh-CN.md)
