---
title: "ARM SIMD 教程"
date: 2026-04-15T21:30:00+08:00
lastmod: 2026-04-15T21:30:00+08:00
draft: true
description: "面向手机 CPU 的 ARM SIMD / NEON 初版教程"
slug: "arm-simd-tutorial"
tags: ["arm", "simd", "neon", "cpu-optimization"]
categories: ["arm"]
build:
  list: never
comments: true
math: true
---

# ARM SIMD 教程

这组内容聚焦手机 CPU 上最现实的一条 SIMD 路线：`ARMv8-A + NEON`。它不追求覆盖所有 ISA，而是先把移动端 CPU 优化里真正常用的几个主题讲清楚：寄存器结构、内在函数、GEMM 微内核和基准测试。

- 🚧 **TODO**：系列仍在整理中，当前先整体保持 `draft`，后续会继续补实验、补图和统一结构。

## 系列目录

| 文章 | 说明 | 状态 |
|------|------|------|
| [ARM SIMD / NEON 基础](/p/arm-simd-intro/) | 为什么移动端主要看 NEON、寄存器宽度、lane 组织和常见数据类型 | 🚧 TODO |
| [NEON 内在函数与数据搬运](/p/neon-intrinsics/) | load/store、widen/narrow、lane 操作和常见写法 | 🚧 TODO |
| [NEON GEMM 微内核思路](/p/neon-gemm/) | 为什么卷积和矩阵乘法最终都在拼 micro-kernel | 🚧 TODO |
| [Android 端基准与调优](/p/arm-simd-benchmark/) | 编译选项、feature detection、线程绑核和测量方法 | 🚧 TODO |
