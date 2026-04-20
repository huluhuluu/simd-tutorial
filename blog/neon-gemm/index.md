---
title: "NEON GEMM 微内核思路"
date: 2026-04-15T21:30:00+08:00
lastmod: 2026-04-15T21:30:00+08:00
draft: true
description: "理解手机 CPU 上 SIMD 优化的核心目标：把计算组织成稳定的 micro-kernel"
slug: "neon-gemm"
tags: ["arm", "simd", "neon", "gemm"]
categories: ["arm"]
comments: true
math: true
---

# NEON GEMM 微内核思路

如果说前两篇还在讲“工具箱”，那这一篇开始讲“为什么真正重要的 CPU 优化都在写 micro-kernel”。

## 1. 为什么 GEMM 是核心

因为很多上层算子最后都会转成矩阵块乘：

- 全连接层。
- 卷积的某些实现路径。
- attention 里的线性映射。

所以只要你理解了 GEMM micro-kernel 的设计逻辑，很多 CPU 优化会突然变得有共性。

## 2. micro-kernel 本质上在解决什么

它解决的是：如何让一小块计算在寄存器里尽量待得更久、搬得更少、算得更连续。

你可以把它理解成三件事的折中：

- 寄存器块大小。
- 输入块打包方式。
- 累加路径的展开方式。

## 3. 为什么不能只写一个三重循环

朴素三重循环的问题通常不是“数学错”，而是：

- cache 命中差。
- 向量化粒度低。
- 寄存器复用差。

而 micro-kernel 的目标正好相反：

- 让一个小输出块在寄存器里持续累加。
- 让输入数据按块加载。
- 尽量减少中间写回。

## 4. INT8 路线和 FP 路线思路会不一样

在手机推理里，经常会同时遇到：

- `FP32 / FP16` 路线。
- `INT8` 路线。

两者共通点是都在做块乘累加，但侧重点不同：

- 浮点路线更关心 FMA 和寄存器布局。
- `INT8` 路线更关心 dot-product、widen 和累加精度。

所以写 micro-kernel 时，一定要先明确你面对的是哪条数值路径。

## 5. 为什么 feature detection 很重要

不是所有手机 CPU 都支持同样的 SIMD 能力。

所以一个实用的 kernel 设计，往往不是“只写一个最强版本”，而是：

- 基础 NEON 版本。
- dotprod 版本。
- i8mm 版本。

然后在运行时或编译时按 feature 分流。

## 6. 这一篇的结论

手机 CPU 上的 SIMD 优化，最终都会指向同一个核心问题：

- 你的计算块怎么映射到寄存器。
- 你的输入怎么打包。
- 你的累加怎么保持在向量寄存器里。

这就是为什么真正的 CPU kernel 优化，最后看起来都像是在写 micro-kernel。
