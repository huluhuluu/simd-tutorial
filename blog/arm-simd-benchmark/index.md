---
title: "Android 端基准与调优"
date: 2026-04-15T21:30:00+08:00
lastmod: 2026-04-15T21:30:00+08:00
draft: true
description: "ARM SIMD / NEON 在 Android 手机上的编译、feature detection 与基准测试方法"
slug: "arm-simd-benchmark"
tags: ["arm", "simd", "neon", "benchmark"]
categories: ["arm"]
comments: true
math: true
---

# Android 端基准与调优

写 SIMD 内核只是第一步。真正麻烦的是：你怎么确认它真的更快，而且不是偶然快了一次。

## 1. 先分清编译优化和运行优化

编译阶段你至少要关心：

- 编译器版本。
- `-O3` 之类的优化等级。
- 目标架构和 feature 开关。

运行阶段则更关心：

- 线程绑核。
- CPU 频率波动。
- 热状态。
- 输入规模是否稳定。

## 2. 为什么手机上的 benchmark 特别容易失真

因为手机不是一个稳定的实验平台：

- 温度上来会降频。
- 系统后台任务会抢核。
- 大小核调度会让结果抖动。

所以如果只跑一次，然后记一个耗时，这个数字通常价值不大。

## 3. 我建议的最小测试原则

- 固定输入尺寸。
- 先做预热。
- 至少做多次重复测量。
- 区分平均值和最好值。
- 记录设备型号与 CPU feature。

## 4. feature detection 为什么不能省

因为你写的 SIMD 路径可能依赖：

- 基础 NEON
- dotprod
- i8mm

如果不做 feature detection，就会出现两类问题：

- 程序在某些设备上根本跑不起来。
- 你以为自己测的是同一条 kernel，实际上不同机器走了不同路径。

## 5. 如何更靠谱地解读结果

不要只看一个“总耗时”，最好至少拆成：

- 标量基线。
- 基础 NEON 版本。
- 更强 feature 版本。

这样你才能知道：

- 收益到底来自 SIMD 本身。
- 还是来自更激进的 ISA 扩展。

## 6. 这一篇的结论

手机 CPU 上做 SIMD 优化，测量和实现同样重要。

如果没有稳定的 benchmark 习惯，你很容易陷入一种错觉：代码看起来更“底层”，所以一定更快。实际上，只有把编译选项、feature、热状态和重复测量都管住，结果才有参考价值。
