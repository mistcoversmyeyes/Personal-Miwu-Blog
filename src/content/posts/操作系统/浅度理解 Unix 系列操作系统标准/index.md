---
title: "浅度理解 Unix 系列操作系统标准"
published: 2026-08-27
description: "POSIX、XSI、SUS、System V 与 Linux UAPI 经常被放在一起讨论，却不属于同一层级。本文从历史系统、接口规范、一致性 Profile、认证与具体 ABI 五个层次梳理它们的关系。"
image: ""
tags: ["操作系统","UNIX","POSIX","Linux","ABI"]
category: "操作系统"
draft: true
lang: ""
---

## 文章结构建议

### 引言：一个 `semget()` 为什么有四种身份

- 从 DragonOS 实现 SysV semaphore 的经历切入。
- 提出核心困惑：同一组接口为什么同时出现 System V、XSI、POSIX/SUS 与 Linux ABI 等标签？
- 明确文章目标：建立关系地图，而不是罗列标准条文。

### 先看全图：系统、规范、Profile、认证与实现

- 历史系统与接口传统：Research Unix、System V、BSD。
- 接口规范：SVID、POSIX、XPG 与 The Open Group Base Specifications。
- 一致性 Profile：POSIX 基础与 XSI 选项。
- 品牌认证：SUS、UNIX Product Standard 与 Open Brand。
- 具体实现：libc、Linux UAPI、系统调用 ABI 与内核内部实现。

### System V 是系统，SVID 才是规范

- System V 是 AT&T 推出的 Unix 操作系统家族，不是一份标准。
- SVID 描述 System V 向应用提供的接口。
- “SysV IPC”表示接口的历史来源，不表示现代实现仍在复制古老内核。
- 简要对照 BSD 接口传统，但不展开完整 Unix 厂商史。

### Unix 为什么分裂，又为什么需要 POSIX

- Unix 源码授权如何产生多个系统分支与接口方言。
- 软件无法跨系统直接移植的问题。
- 标准化的目标是源代码级可移植性，而不是统一内核源码。
- POSIX 的出现早于 Linux；Linux 是受益者和后来的实践来源，不是 POSIX 的起因。

### POSIX 规定什么

- 规定应用可见的 API、类型、错误和行为。
- 不规定系统调用号、内核数据结构或具体实现机制。
- 区分 POSIX API、libc 接口、系统调用与 ABI。
- 说明源码可移植性不等于二进制兼容性。

### X/Open、XSI 与 SUS

- X/Open 与 XPG 所代表的另一条 Unix 标准化路线。
- XSI 是 X/Open System Interfaces，是共同规范中的一致性选项，不是 Linux 扩展。
- SUS 定义完整 Unix 应用环境；UNIX 认证由 The Open Group 的产品标准、测试和商标授权完成。
- 区分“Unix 血统”“Unix-like”“POSIX conforming”与“UNIX certified”。

### 两条标准化路线如何汇流

- POSIX 路线强调可移植接口，X/Open 路线强调完整、可采购的 Unix 环境。
- Austin Group 如何协调 IEEE、The Open Group 与 ISO 的共同规范。
- 从 POSIX.1-2001 / SUSv3 开始，共享核心规范文本。
- 现代 POSIX.1-2024、IEEE Std 1003.1-2024 与 Base Specifications Issue 8 的关系。

### Linux 处于哪一层

- Linux 没有 AT&T Unix 内核源码血统，但实现了大量 Unix/POSIX 接口。
- 完整 POSIX 环境由内核、libc、Shell 和用户态工具共同提供。
- Linux UAPI 与 syscall ABI 是具体平台契约，不是 POSIX 的下级标准。
- `futex`、`epoll` 等 Linux 专有接口说明实现可以超出 POSIX。

### 回到 DragonOS：SysV semaphore 究竟兼容了谁

- System V：解释接口的历史来源。
- SVID：解释早期接口定义。
- XSI/POSIX/SUS：约束现代应用可见语义。
- Linux 6.6 x86_64 ABI：约束系统调用入口、结构布局和 Linux 特有行为。
- DragonOS：选择内部实现方式，并兑现上述兼容目标。

### 结语：遇到标准标签时应该问什么

1. 这个名字指历史系统、规范、Profile、认证还是具体实现？
2. 它约束源码 API、可观察行为还是二进制 ABI？
3. 这个接口是基础要求、可选能力还是平台扩展？
4. 当前项目真正选择的兼容目标是什么？

## 避免的陷阱

❌ 不要把 System V 直接称为标准；需要区分 System V 与 SVID。

❌ 不要把 POSIX 写成内核系统调用标准；它约束的是应用接口与可观察行为。

❌ 不要写成“Linux 催生了 POSIX”；POSIX.1-1988 早于 1991 年出现的 Linux。

❌ 不要把 XSI 描述成专门兼容 SVR4 的附加层，也不要把它当作 Linux 扩展。

❌ 不要把 SUS 与 UNIX 商标认证完全等同；规范、产品标准、测试和授权属于不同环节。

❌ 不要把现代操作系统简单划分成 Windows 与 Unix 两类；这只能作为有限语境下的简化模型。

❌ 不要堆砌 Unix 厂商与标准版本；每段历史都必须服务于关系地图。

## 建议的写作风格

✅ 保留真实认知变化：从“这些都是内核标准”逐步修正为分层模型。

✅ 每个术语首次出现时立即标明类型：系统、规范、Profile、认证、API 或 ABI。

✅ 每一节都回扣 `semget()`，避免文章退化为百科词条。

✅ 明确区分事实、便于理解的简化模型和作者自己的判断。

✅ 优先使用“它约束什么”解释标准，而不是只给出组织名称和发布时间。

## 参考资料

- [The Open Group：UNIX](https://www.opengroup.org/membership/forums/platform/unix)
- [POSIX.1-2024：Conformance](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap02.html)
- [POSIX.1-2024：semget](https://pubs.opengroup.org/onlinepubs/9799919799/functions/semget.html)
- [Linux manual page：sem_overview(7)](https://man7.org/linux/man-pages/man7/sem_overview.7.html)
- [DragonOS PR #2172：System V semaphore support](https://github.com/DragonOS-Community/DragonOS/pull/2172)

## 迭代记录

| 日期       | 版本  | 更新说明     |
| ---------- | ----- | ------------ |
| 2026-08-27 | 0.0.1 | 创建文章骨架 |
