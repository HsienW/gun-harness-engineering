# Multi-Agent Runtime 的模型與工具執行

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

協調者把測試交給 Worker，Worker 的 CLI 再依模型提出的工具呼叫執行命令。收到「測試通過」的回信時，協調者得查出這次跑了哪些案例、用的是哪一版。若兩位 Worker 各自跑都會通過，一起跑卻失敗，還得把兩邊的執行紀錄放在一起，查誰在什麼時候改了共享資料。

測試跑完後，Worker 還可能在等模型整理報告。幾位 Worker 共用模型服務時，哪一份報告能先送出，得看還有多少併發名額，以及整筆 Task 還能用多少 Token。

1. [B 回報「測試通過」，平台看得到哪一次工具執行？](./01-tracing-worker-test-runs-zh-TW.md)　從 T17 的回信追到測試命令與逐案結果，核對 B 用的工作區、交付版本，以及「12-1號」是否真的跑過。
2. [三位 Worker 同時呼叫工具，誰決定執行順序？](./02-tool-scheduling-across-workers-zh-TW.md)　從一筆消失的測試訂單，查 A 交付的版本如何載入、B 和 C 何時可以並行，以及 B 中止後誰能把環境交給 C。
3. [多位 Worker 同時呼叫模型，誰來分配 Token 與併發額度？](./03-model-concurrency-and-token-budgets-zh-TW.md)　A 收到限流通知，B 和 C 都在等模型整理報告。從三筆請求的預留量與實際用量，看名額空出來時，下一筆請求能不能送出。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
