---
title: "NEON 内在函数与数据搬运"
date: 2026-04-15T21:30:00+08:00
lastmod: 2026-04-15T21:30:00+08:00
draft: true
description: "NEON intrinsics 的第一层用法：load/store、widen、narrow 与 lane 操作"
slug: "neon-intrinsics"
tags: ["arm", "simd", "neon", "intrinsics"]
categories: ["arm"]
comments: true
math: true
---

# NEON 内在函数与数据搬运

真正开始写 NEON 代码时，第一步不是 FMA，而是数据怎么进寄存器、怎么在寄存器里变形、怎么再写回去。

## 1. 为什么先学数据搬运

因为很多 SIMD 优化失败，不是算得不够快，而是：

- 加载不规整。
- 类型转换太多。
- 重排开销太重。

所以 NEON 入门时，应该先把下面几类操作练熟：

- `load / store`
- `dup / lane extract`
- `widen / narrow`
- `zip / unzip / transpose`

## 2. 最常见的第一组内在函数

如果先只保留一组最常用的，可以记成：

- `vld1*`：从内存加载。
- `vst1*`：写回内存。
- `vdup*`：把一个标量广播到所有 lane。
- `vadd* / vmul* / vfma*`：基础算术。

这些函数名看起来繁琐，但本质很简单：它们在描述“数据类型 + 操作形态”。

## 3. widen / narrow 为什么很关键

在移动端推理里，你经常会碰到：

- `int8 -> int16 -> int32`
- `fp16 -> fp32`

原因是：

- 输入存储想省带宽。
- 累加时又需要更高精度。

所以一条典型路径可能是：

```text
低精度加载
-> widen
-> 累加
-> 结果再压回较低精度
```

这就是为什么“类型转换”在 SIMD 优化里不是边角料，而是主流程的一部分。

## 4. lane 操作什么时候最常见

当你写 GEMM 或卷积微内核时，经常需要：

- 从一个向量里取某几个 lane。
- 把一个标量广播给整行/整列计算。
- 做寄存器级重排，让数据适配后续 FMA。

所以你不能只会 `vld1 + vadd`，还得会“为了下一步运算而调整寄存器布局”。

## 5. 一个初版学习策略

我建议按下面顺序掌握：

1. 先会 load/store。
2. 再会标量广播。
3. 再学 widen/narrow。
4. 最后再学复杂重排。

原因是大多数真实 kernel，都是在这四层基础上叠起来的。

## 6. 这一篇的结论

NEON 内在函数的第一关，不是追求“写出最复杂的 SIMD 技巧”，而是做到：

- 你知道数据怎么进寄存器。
- 你知道中间怎么变形。
- 你知道什么时候应该为后续计算提前重排。

这三件事一旦清楚，后面看 GEMM micro-kernel 会顺很多。
