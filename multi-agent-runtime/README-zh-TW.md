# Multi-Agent Runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

Worker 重啟後仍出現在同一個終端視窗，舊程序的退出事件卻可能這時才到。要保住新程序的輸入通道，主程序得認出回呼屬於哪個程序實例。若還要接回上一件工作，就得再查原 Task、信件及 CLI 對話。

[Foundations 基礎篇](./foundations/README-zh-TW.md) 從程序身分開始，接著追信件投遞、CLI 回合與重啟恢復。委派的授權、範圍與交付條件見 [Multi-Agent Harness](../multi-agent-harness/README-zh-TW.md)。

## Execution Lifecycle 執行生命週期

[Task 已改派給 B，A 的完成回報還算數嗎？](./execution-lifecycle/01-reassignment-and-late-replies-zh-TW.md)　沿著原交辦找回晚到的完成回信，核對報告適用的版本，以及哪一次交辦可以更新 Task 狀態。

## Model and Tool Execution 模型與工具執行

[模型與工具執行](./model-and-tool-execution/README-zh-TW.md) 從 Worker 的「測試通過」回信追到 CLI 實際執行的命令，核對測試選中了哪些案例、跑的是哪一版。

## Effects and Recovery 副作用與恢復

[副作用與恢復](./effects-and-recovery/README-zh-TW.md) 從兩位 Worker 接手同一份共享測試檔談起。原交辦缺少回信時，接手者怎麼查出前一次寫入的結果，再決定是否補做？

## Events and Operations 事件與維運

[事件與維運](./events-and-operations/README-zh-TW.md) 從 T17 的兩封 `done` 回信追查交辦與交付版本，說明值班時如何核對回信數、實際寫入次數與交付筆數。

## 實作參照

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[回到知識庫首頁](../README-zh-TW.md)
