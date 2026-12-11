# Multi-Agent Runtime 的副作用与恢复

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者把 Task 改派给另一位 Worker 时，接手的人打开共享文件，里面可能已经有前一位 Worker 写入的内容。如果写入已经完成，回信却没到，接手者该去哪里查结果？谁还可能改动同一份文件？

1. [A 已经写入文件，却没回信，B 接手后能再写一次吗？](./01-retry-after-worker-handoff-zh-CN.md)　以一条地址测试用例为例，判断何时可以补写、何时可以沿用现有结果，以及何时需要请协调者核实情况。

[返回 Multi-Agent Runtime（繁体中文）](../README-zh-TW.md)
