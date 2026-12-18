# Multi-Agent Runtime 的事件與維運

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

同一筆 Task 收到兩封完成回信，交付檔案裡卻只多了一筆。另一筆 Task 的終端不斷印出新訊息，排在第一順位的測試卻一直沒開跑。值班者沿著訊息 ID 找回交辦，再查交付版本、工具回傳與測試服務的紀錄，才能向下一班交代工作走到了哪一步。

1. [同一個 Task 出現兩封 `done`，到底完成了幾次？](./01-tracing-completion-replies-zh-TW.md)　查明畫面上的兩筆紀錄來自幾封信、各自回覆哪次交辦，以及檔案裡的一筆案例能證明什麼。
2. [所有 Worker 都還活著，為什麼整個 Task 沒有進展？](./02-diagnosing-stalled-tasks-zh-TW.md)　從 B 等待的回信和 C 排隊的原因，查出兩人為何互相等待，以及更正交辦後要看哪筆紀錄才能確認測試已經開始。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
