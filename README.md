# MIT 6.S081 · Operating System Engineering (Fall 2020)

**最后更新日期 / Last updated：2026/12/22**

<details open>
<summary>简体中文</summary>

## 项目简介

这是我学习 MIT **6.S081: Operating System Engineering（2020 年秋季）** 的实践仓库。课程使用 RISC-V 版本的 xv6 教学操作系统，通过动手实验学习系统调用、进程、虚拟内存、文件系统和并发等概念。

本仓库记录了**由我完成的课堂 Lab 与个人扩展**。我负责理解题目、设计实现、修改代码并检查结果。在学习和开发过程中，**Claude 与 GPT 提供辅助**，包括概念讲解、思路讨论和代码审阅。这里的实现与扩展不代表 MIT 官方答案。

## 仓库内容

- `kernel/`：xv6 内核代码及实验修改。
- `user/`：用户态程序和实验示例。
- `mkfs/`：文件系统镜像制作工具。
- `Makefile`：构建与运行配置。

具体实验进度请查看分支和提交记录。本仓库包含页表打印及 `exec` 用户态示例等练习。

[查看按课程整理的 Lab 要求与实现记录](labs/README.md)。

## 构建与运行

准备 RISC-V GNU 工具链和支持 `riscv64` 的 QEMU 后，在仓库根目录运行：

```sh
make qemu
```

工具和实验要求请参考 [2020 年课程网站](https://pdos.csail.mit.edu/6.S081/2020/)。

## 来源与致谢

课程材料来自 [MIT 6.S081（2020）](https://pdos.csail.mit.edu/6.S081/2020/)；基础系统来自 [MIT xv6-riscv](https://github.com/mit-pdos/xv6-riscv)。感谢课程团队和 xv6 贡献者。本仓库沿用项目中的 [LICENSE](LICENSE)。

</details>

<details>
<summary>English</summary>

## About this repository

This repository documents my work on **MIT 6.S081: Operating System Engineering (Fall 2020)**. The course uses the RISC-V version of xv6, a teaching operating system, to explore system calls, processes, virtual memory, file systems, concurrency, and related concepts through hands-on labs.

It contains **course labs and personal extensions completed by me**. I am responsible for understanding the assignments, designing and implementing changes, and checking the results. **Claude and GPT assisted** with explanations, discussion of approaches, and code review. The implementations and extensions here are not official MIT solutions.

## Repository layout

- `kernel/`: xv6 kernel code and lab changes.
- `user/`: user-space programs and lab examples.
- `mkfs/`: file system image creation tool.
- `Makefile`: build and run configuration.

See the branches and commit history for individual exercises and progress. This repository includes page-table printing and a user-space `exec` example, among other exercises.

[Browse the lab requirements and notes by lecture](labs/README.md).

## Build and run

Install a RISC-V GNU toolchain and QEMU with `riscv64` support, then run this from the repository root:

```sh
make qemu
```

Refer to the [Fall 2020 course website](https://pdos.csail.mit.edu/6.S081/2020/) for lab requirements and tooling details.

## Sources and acknowledgments

Course materials are from [MIT 6.S081 (2020)](https://pdos.csail.mit.edu/6.S081/2020/), and the base system comes from [MIT xv6-riscv](https://github.com/mit-pdos/xv6-riscv). Thanks to the course staff and xv6 contributors. This repository retains the project's [LICENSE](LICENSE).

</details>
