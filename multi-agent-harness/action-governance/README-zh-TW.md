# Multi-Agent Harness 的行動治理

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

協調者把地址驗證的修改交給另一位 Worker，或把同一份檔案分給兩人處理。要讓修改進入共用工作區，平台既要查誰獲准寫入，也要查這份修改是從哪個版本做出來的。

1. [A 獲准的操作，改派給 B 後還有效嗎？](./01-approval-after-reassignment-zh-TW.md)　換人接手前，核對批准涵蓋的執行者、目標與操作，再確認前一位 Worker 是否已經寫入。
2. [兩位 Worker 都獲准寫入同一份檔案，誰先動手？](./02-concurrent-writes-and-integration-zh-TW.md)　兩人從同一版開始修改，追查誰能更新共用分支，以及哪份測試能用於驗收整合結果。

[回到 Multi-Agent Harness](../README-zh-TW.md)
