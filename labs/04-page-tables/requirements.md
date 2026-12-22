# 第 4 次课：页表打印（vmprint）

> 本文是对 [MIT 6.S081 2020 Lab: page tables](https://pdos.csail.mit.edu/6.S081/2020/labs/pgtbl.html) 中 “Print a page table” 部分的中文整理；[2020 课程安排](https://pdos.csail.mit.edu/6.S081/2020/schedule.html) 将页表主题列为第 4 次课。完整实验还包含其他任务，请以课程原文为准。

## 目标

实现 `void vmprint(pagetable_t pagetable)`，以树形结构输出传入的 RISC-V 页表，帮助观察页表各级的有效映射。

## 要求

1. 首行输出 `page table` 和传入页表的地址。
2. 遍历三级页表，只输出有效的页表项（`PTE_V` 已设置），包括指向下一级页表的非叶子项。
3. 每行显示该项在当前页表页中的索引、完整 PTE 值，以及由 PTE 提取的物理地址；按层级缩进，例如 `..0: pte ... pa ...`。
4. 在 `kernel/defs.h` 声明函数；课程原要求在 `kernel/exec.c` 中、`return argc` 之前，对 `pid == 1` 的进程调用 `vmprint(p->pagetable)`，打印首次执行 `init` 后的用户页表。
5. 使用 `make grade` 的 `pte printout` 测试验证输出。实际物理地址可能与示例不同。

## 预期输出形式

```text
page table 0x...
..0: pte 0x... pa 0x...
.. ..0: pte 0x... pa 0x...
.. .. ..0: pte 0x... pa 0x...
```

课程还要求结合教材图 3-4 解释输出，包括第 0、1、2 页的内容与访问权限；本目录的实现记录可逐步补充分析。
