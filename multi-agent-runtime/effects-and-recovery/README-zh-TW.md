# Multi-Agent Runtime 的副作用與恢復

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

Worker 寫完檔案還沒回信，接手者就收到同一份交辦。協調者重啟後，也可能看到兩張停在 `doing` 的 Task 卡，其中一組測試早已跑完，另一組仍在執行。要決定哪些操作需要補做，得回到共享檔案與測試服務，查清楚前一次執行留下了什麼。

查到操作已經成功，有時反而得設法撤銷。若一筆本該遭拒的地址已經建立訂單，值班者還得查訂單流向、保留測試證據，才能判斷要補償到哪一步。

1. [A 已經寫入，卻沒回信，B 接手後能再做一次嗎？](./01-retry-after-worker-handoff-zh-TW.md)　從一筆地址測試案例判斷何時可以補寫、何時能沿用現有結果，以及何時要先請協調者釐清。
2. [三位 Worker 完成了兩份工作，平台重啟後從哪裡繼續？](./02-partial-recovery-after-restart-zh-TW.md)　找回 A 的建置產物與 B 的測試報告，追蹤 C 的遠端作業，判斷何時只需補跑缺少結果的案例。
3. [一位 Worker 執行失敗，其他人已完成的操作要撤銷嗎？](./03-compensation-after-worker-failure-zh-TW.md)　從 E4 意外建立的訂單，判斷哪些成果要保留、誰能接手取消，以及取消成功後為什麼仍得記下驗收失敗。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
