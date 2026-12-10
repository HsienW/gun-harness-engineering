# Task 已改派給 B，A 的完成回報還算數嗎？

[English](./01-reassignment-and-late-replies.md) | [繁體中文](./01-reassignment-and-late-replies-zh-TW.md) | [简体中文](./01-reassignment-and-late-replies-zh-CN.md)

協調者請 Worker A 檢查地址驗證函式，過了一段時間還沒收到答覆，便把同一筆 Task 改派給 Worker B。帳本上的負責人剛換成 B，A 的回信就到了：「已在版本 R1 跑過台灣地址案例，報告隨信附上。」值班者可以先把回信記在 A 的原交辦下。這份報告能不能用來結案，得再看 B 接手時要驗哪一版、哪個案例。

## A 回的是哪一封交辦信？

假設兩封交辦都寫著任務編號 T17。給 A 的原信編號是 M1，改派給 B 的新信是 M2。A 的回信標為 `done`，`in_reply_to` 指向 M1。沿這個欄位找回原信，再核對發件者是 A，就能把報告歸到第一次交辦。若回信只提到 T17，找不到對應的原信，值班者可以先保留附件，請 A 補上原交辦或測試紀錄的位置。

![T17 改派給 B 後，A 的 done 才抵達。回信指向原交辦 M1，B 的交辦 M2 仍須另查。](../../assets/multi-agent-runtime/execution-lifecycle/01-reassignment-and-late-replies/late-reply-after-reassignment.svg)

Munder Difflin 的 Hive 設計用 `in_reply_to` 記錄回覆關聯，`done` 可以結束一次訊息往返。固定版本的 Task 卡另外保存 `assignee` 和 `status`，派工指引要求協調者在派出時登記負責人。這幾項紀錄回答不同問題：A 已回報原交辦，T17 目前登記由 B 負責，而 B 是否已讀取 M2 還要查 B 的收件與執行紀錄。[Hive 訊息協定](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/HIVE.md#L96-L119) · [Task 卡欄位](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L193-L210) · [派工指引](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L2695-L2697)

## A 的報告可以沿用到哪裡？

| 打開 A 的報告後查到什麼 | 這筆 Task 可以怎麼記 |
|---|---|
| M2 仍要求驗 R1 的同一筆地址。A 的報告列出了輸入、預期值與實際結果，符合現行驗收條件。 | 有驗收權的人可採用 A 的產物，記下由 A 執行、依哪份報告驗收。若據此結案，協調者還要通知 B 收束 M2，另查 B 是否已經開始工作。 |
| A 驗的是 R1，M2 已指定交付版本 R2。 | 將通過結果留在 R1 名下，讓 B 沿用測試輸入。R2 的結果仍待 B 回報。 |
| A 寫了「通過」，附件卻無法讀取，或報告缺少測試版本。 | 登記 M1 已收到回信與缺少的證據，維持 M2 的現況。待 A 補件後，再與當時有效的交辦比對。 |

## 改派與結案同時寫回時

若 A 的回信先到，協調者可以先驗收產物，再決定是否仍需派 B。更難查的是：處理回信的一方讀到 T17 還在 M1，正在核對報告，另一方已把 T17 改派到 M2。前者若只憑先前讀到的負責人寫入「完成」，就會把後來的改派一起結掉。

![協調者讀取 T17 時，M1 仍有效。核對 A 的報告期間，T17 已改派給 B。結案寫入要求當前交辦仍為 M1，因此 M2 維持原狀。](../../assets/multi-agent-runtime/execution-lifecycle/01-reassignment-and-late-replies/conditional-task-completion.svg)

在這個教學案例中，可以把「T17 仍對應剛才驗收的那次交辦」列為寫回條件，讓檢查與狀態更新在同一次操作生效。若目前交辦已換成 M2，保留 M1 的報告，重新讀取 M2 的要求後再決定。只比對 Worker 名稱仍有漏洞：假如任務從 A 轉給 B，又轉回 A，兩次交給 A 的工作也可能有不同版本或範圍。

**待實測**　在同一筆測試 Task 上，分別讓 A 的回信早於和晚於改派抵達，再安排一次「讀取 M1 後、寫回前改派」的交錯。逐次比對原信與回信 ID、Task 卡最後的負責人與狀態，以及 A 的產物能否找回。上述寫回條件是案例的設計選擇，Munder Difflin 在這三種時序下的實際結果仍待驗證。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
