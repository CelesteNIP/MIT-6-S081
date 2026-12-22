# 第 4 次课：实现记录

## 当前实现

- `kernel/vm.c`：增加 `vmprint_level()` 递归遍历有效页表项，并由 `vmprint()` 输出页表根地址。
- `kernel/defs.h`：增加 `vmprint(pagetable_t)` 声明。
- 当前调用点位于 `kernel/vm.c` 的 `kvmmake()`，因此目前输出的是**内核页表**。

## 与 2020 年课程要求的差异

官方的 “Print a page table” 任务要求在 `kernel/exec.c` 中打印 `pid == 1` 的**用户页表**。目前调用点不同，不能据此认定已经通过官方 `pte printout` 测试。

## 后续检查

- 将调用点按课程要求放到 `kernel/exec.c`，观察首个进程执行 `init` 后的页表。
- 在具备 RISC-V 工具链与 QEMU 的环境中运行 `make qemu` 和 `make grade`，核对输出及测试结果。
- 对照 xv6 教材图 3-4，记录各叶子页的用途和权限。
