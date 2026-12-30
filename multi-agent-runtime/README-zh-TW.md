# Multi-Agent Runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

Worker 重啟後仍出現在同一個終端視窗，舊程序的退出事件卻可能這時才到。要保住新程序的輸入通道，主程序得認出回呼屬於哪個程序實例。若還要接回上一件工作，就得再查原 Task、信件及 CLI 對話。

[Foundations 基礎篇](./foundations/README-zh-TW.md) 從程序身分開始，接著追信件投遞、CLI 回合與重啟恢復。委派的授權、範圍與交付條件見 [Multi-Agent Harness](../multi-agent-harness/README-zh-TW.md)。

## Execution Lifecycle 執行生命週期

[執行生命週期](./execution-lifecycle/README-zh-TW.md) 從改派與停止後才收到的回信，追查哪一次交辦仍有效、執行中的測試如何結束，以及能否繼續派工。

## Model and Tool Execution 模型與工具執行

[模型與工具執行](./model-and-tool-execution/README-zh-TW.md) 從 Worker 的回信追到 CLI 實際執行的命令，核對測試案例與版本，再看多位 Worker 如何輪流使用測試環境，以及平台如何分配模型請求的併發名額與 Token 預算。

## Effects and Recovery 副作用與恢復

[副作用與恢復](./effects-and-recovery/README-zh-TW.md) 從改派後的共享檔案追到平台重啟後仍在執行的遠端測試，核對哪些成果可以沿用、哪些案例需要補跑。若測試意外建立訂單，再看誰能接手取消，以及如何分別確認補償與驗收結果。

## Events and Operations 事件與維運

[事件與維運](./events-and-operations/README-zh-TW.md) 從 T17 的兩封 `done` 回信追查實際寫入次數與交付筆數，再從交辦信與測試佇列查出工作卡在哪一步。核對 T18 的模型費用時，還要找回重啟前的用量，釐清跨 Task 的請求如何分攤。

## 實作參照

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[回到知識庫首頁](../README-zh-TW.md)
