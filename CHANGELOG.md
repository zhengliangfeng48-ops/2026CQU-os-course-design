# 改动记录（CHANGELOG）

## 基线说明
- 源码来自课程基线压缩包 `os2024_exp_redo_kp-master`；仓库初始提交 `8a39f21` 为占位，
  压缩包未携带可追溯的上游 `.git` 历史，故不引用上游 commit 号。
- 各 lab 的业务逻辑、任务调度、信号量、Shell 解析等基线行为未做功能修改；
  下列改动仅为工具链适配与面向 QEMU `virt` 机型的板级参数重定向。

## 工具链适配（本组改动）
1. 各 `lab*/src/CMakeLists.txt`：
   - `TOOLCHAIN_PATH` 由基线镜像内的 none-elf 工具链目录改为系统 `/usr`；
     交叉编译器前缀由 `aarch64-none-elf-` 改为 `aarch64-linux-gnu-`。
   - 链接选项增加 `-static -Wl,-no-dynamic-linker`，生成无 INTERP/DYNAMIC 段的静态裸机 ELF。
2. `lab8/src/bsp/mmu.c`、`lab10/src/bsp/mmu.c`：为 `os_asm_invalidate_dcache_all`、
   `os_asm_invalidate_icache_all`、`os_asm_invalidate_tlb_all` 三个汇编函数补 `extern` 原型，
   避免较新 GCC 对隐式声明报错。

## QEMU virt 板级参数重定向（本组改动）
基线面向鲲鹏开发板，下列常量在 `include/cpu_config.h`、链接脚本 `aarch64-kp.ld`、
`bsp/print.c`、`bsp/pl011.c` 中重定向到 QEMU `virt` 机型；内核调度、同步、异常处理逻辑未改。

| 项目 | 开发板基线 | QEMU virt |
| --- | --- | --- |
| 链接加载地址 IMU_SRAM | `0x29000000` | `0x40000000` |
| MMU 页表区 MMU_MEM | `0x29800000` | `0x40800000` |
| PL011 串口基址 | `0xC4010000` / `0x82230000` | `0x09000000` |
| GIC 分发器 GICD | `0xd0000000` | `0x08000000` |
| GICR 重分发器偏移 | `0x100000` | `0xa0000`（redistributor `0x080a0000`） |
| GICR 核间步长 | `0x40000` | `0x20000` |
| UART 中断号 | `0xcb`（203） | SPI 33 |
| PL011 输入时钟 | `150000000`（150 MHz） | `24000000`（24 MHz） |
| 物理定时器中断 | PPI 30 | PPI 30（保持不变） |

- `lab10/src/bsp/pl011.c`：`PRT_UartInit` 中面向开发板的 GPIO 复用写（`0x82320040/0x82320044`）
  已移除；`virt` 机型 PL011 独占串口，无引脚复用配置。对应宏在 `cpu_config.h` 中保留但未被引用。
- `lab10/src/bsp/prt_exc.c`：UART 中断分发分支由 `case 0xcb` 改为 `case 33`。

## 未改动项（基线边界）
- 启动汇编、异常向量表、GIC/定时器驱动、任务调度器、信号量、Shell 命令解析逻辑。
- `PRT_TaskDelay` 仅有声明、未定义；有限超时路径、任务资源回收、Shell 边界检查与环形缓冲
  满检测等基线未完善能力，本组未在基线上擅自扩展。
- 计数信号量不具备互斥锁的所有权与优先级继承语义；`lab10` 启动汇编中 `BL mmu_init` 仍为注释，
  Shell 不在 MMU 开启状态下运行。
