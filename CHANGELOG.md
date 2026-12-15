# 改动记录（CHANGELOG）

## 基线说明
- 源码来自课程基线压缩包 `os2024_exp_redo_kp-master`；仓库初始提交 `8a39f21` 为占位，
  压缩包未携带可追溯的上游 `.git` 历史，故不引用上游 commit 号。
- 各 lab 的业务逻辑、任务/信号量/Shell 基线行为未做功能修改。

## 工具链适配（本组改动）
1. 各 `lab*/src/CMakeLists.txt`：
   - `TOOLCHAIN_PATH` 由基线镜像内的 `/opt/buildtools/gcc-arm-10.3-2021.07-x86_64-aarch64-none-elf`
     改为系统 `/usr`；交叉编译器前缀由 `aarch64-none-elf-` 改为 `aarch64-linux-gnu-`。
   - 移除 none-elf 工具链专有的 `--specs=nosys.specs`；链接选项增加 `-static -Wl,-no-dynamic-linker`，
     生成无 INTERP/DYNAMIC 段的静态裸机 ELF。
2. `lab8/src/bsp/mmu.c`、`lab10/src/bsp/mmu.c`：为 `os_asm_invalidate_dcache_all`、
   `os_asm_invalidate_icache_all`、`os_asm_invalidate_tlb_all` 三个汇编函数补 `extern` 原型。
   原因：GCC 15 将隐式函数声明提升为错误（基线 none-elf GCC 10 仅告警）。

## 未改动项
- 启动汇编、异常向量、GIC/定时器驱动、任务调度、信号量、Shell 解析等基线源码逻辑。
- 板级地址与中断号定义保留在 `include/cpu_config.h`；QEMU virt 的 BSP 重定向仅在
  临时适配副本上验证，未写回基线源码（映射关系见报告与 `docs/environment.md`）。
