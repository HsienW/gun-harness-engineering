# 協調者要求停止，Worker 真的停了嗎？

[English](./02-worker-cancellation.md) | [繁體中文](./02-worker-cancellation-zh-TW.md) | [简体中文](./02-worker-cancellation-zh-CN.md)

操作人員說「先停」時，A 剛寫完地址驗證函式，B 正在測試，C 還沒收到整理報告的交辦。協調者暫停了這筆 Task 的新派工，也請 B 停下來。幾秒後，協調者收到 B 的 `done` 回信，信裡說「12-1號」測試通過。值班者該把這次測試記成完成，還是中止？

在〈[使用者說「先停」，平台能承諾停到哪裡？](../../multi-agent-harness/interaction-and-feedback/01-stop-across-workers-zh-TW.md)〉裡，協調者先告訴使用者「已要求停止，等待確認」。要更新這句話，得逐一查清楚停止要求送出時，哪些工作還在進行。

| 當時的進度 | 值班者要找的紀錄 | 可以確認到哪裡 |
|---|---|---|
| A 已寫檔 | 打開 A 的工作區，核對版本與 diff。 | 可以指出哪些修改還留在檔案裡。要確認 A 已停止後續修改，還得查這次交辦有沒有寫入操作仍在執行。 |
| B 正在測試 | 從交辦信找到這次測試的執行編號，再查測試工具的終止紀錄。 | 能分辨這次測試跑完或中途停止。只有停止要求的回執時，結果仍待確認。 |
| C 尚未收件 | 核對同一封交辦信的撤回與投遞結果。 | 確認在派送前撤下，才能記為「未派出」。若信已進入收件匣，還得查 C 是否已經開工。 |

## B 的狀態更新了，停止要求傳到哪裡？

假設 B 收到的交辦信是 M2，要求驗證版本 R2。B 先跑了一次測試，沒有選中任何案例，第二次才選到「12-1號」。沿用[模型與工具執行篇的編號](../model-and-tool-execution/01-tracing-worker-test-runs-zh-TW.md)，這兩次分別叫 E1、E2。協調者要求停止時，B 正在跑 E2。

以 Munder Difflin 的操作介面為例，操作人員要求 B 停止時，主程序收到 `control:halt`，依 Agent ID 設定 `halted`，隨即回傳控制狀態。這份回執能確認平台登記了對 B 的停止要求。呼叫時沒有指定 M2 或 E2，若 B 已換到下一件工作，就得再查要求生效時 B 正在做什麼。[主程序接收停止要求](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/index.ts#L5793-L5797) · [控制狀態的讀寫](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/control.ts#L91-L108)

B 的狀態列又更新了一次，測試可能還在跑。HookServer 處理 `Status` 時會提前返回，略過停止判斷。等到下一個適用的 hook 觸發，HookServer 查到 B 的 `halted` 仍為真，才會回傳 `continue: false`。假如這個 hook 在工具回傳結果後才觸發，E2 可能早已跑完。[HookServer 如何處理狀態更新與停止要求](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/core/hookServer.ts#L630-L659)

![主程序登記對 B 的停止要求後，Status 更新略過停止判斷。E2 正常跑完並回傳結果，下一個適用的 hook 才回傳 continue: false。](../../assets/multi-agent-runtime/execution-lifecycle/02-worker-cancellation/halt-request-and-test-completion.svg)

## CLI 已退出，還要查 E2 嗎？

假設值班者等不到 hook 回應，後來查到有人關閉了 B 的終端。這條路徑又多了一個時間差。Munder Difflin 的 `kill(id)` 呼叫 `s.proc.kill()` 後，會透過 `ensureKilled` 安排後續清理。主程序可以先移除這個 PTY 的登錄、回傳成功，清理程序樹的工作稍後才執行。[PTY 關閉流程](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/pty.ts#L1081-L1097) · [延後清理程序的條件](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/procKill.ts#L89-L108)

如果測試工具另開子程序，值班者還得核對該程序的退出紀錄。若 B 把測試送到遠端執行，則要拿 E2 對應的作業編號去查執行服務。即使 B 的 CLI 已退出，遠端作業仍可能顯示「執行中」。這時交班可以寫「B 的 CLI 已退出，E2 仍在執行」，並留下作業編號供下一班追查。

## 停止要求先送出，通過報告後到

回到開頭那封 `done`。沿著 `in_reply_to` 找到 M2，只能確定 B 回覆了哪一封信。若附件顯示 E2 在 R2 跑過「12-1號」，預期與實際結果都是「接受」，而測試工具也記下 E2 正常結束，值班者就能記下「E2 已跑完，案例通過」。回信晚到，並不表示 B 在收到停止要求後又跑了一次。

另一種情況是執行服務已把 E2 記為中止，附件裡卻有一列「通過」。先查那一列屬於哪一次執行。即使確實來自 E2，也可能是中止前已跑完的單一案例。值班者可以保留該列結果，整次執行仍依服務的終止紀錄登記。

假設平台原本會在收到 B 的 `done` 後，派 C 整理報告。協調者讀到「允許派工」後，正準備把信放進佇列。若操作人員在這段空檔暫停了任務，協調者剛讀到的狀態就過期了。[改派與結案同時寫回時](./01-reassignment-and-late-replies-zh-TW.md#改派與結案同時寫回時)

在這個教學案例裡，平台把「M2 仍有效、Task 仍允許派工」列為加入佇列的條件，讓檢查與入列在同一次操作生效。若暫停要求先一步生效，平台只把測試報告留在 M2 名下。若交辦先入列，協調者還得查能否在投遞前撤下。信已送達時，就要另向 C 確認進度。

## 等到交班仍查不到結果

假設協調者等了 30 秒，既沒收到 E2 的終止紀錄，也連不上執行服務。這 30 秒是本例給協調者的等待期限。值班者可以先結束等待，留下這份交班紀錄。

> 已暫停新派工。A 的修改仍在 R2，C 的交辦已在派送前撤下。已登記對 B 的停止要求。等了 30 秒，仍查不到 B 執行 M2 時那次測試（E2）的結果。下一班請先向執行服務查 E2，再決定是否需要重跑。

**待實測**　在 Munder Difflin 的測試工作區，讓 B 執行一個能記錄開始、結束與中止原因的測試。分別在測試進行中、測試跑完但尚未回信時要求停止，再試一次讓 CLI 退出而遠端作業繼續。每一輪都比對停止回執、hook 回應、測試服務的最終紀錄與 C 的收件匣。各 CLI 能否中止執行中的工具，以及暫停後能否攔下 C 的交辦，仍須逐一驗證。

[回到執行生命週期](./README-zh-TW.md)
