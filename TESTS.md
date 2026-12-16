# 测试记录（TESTS）

## 1. 交叉编译（静态检查）
- 环境：Ubuntu 22.04.5 x86_64，aarch64-linux-gnu-gcc 11.4.0，binutils 2.38，cmake 3.22.1。
- 闭环：阅读源码 -> 预测现象 -> cmake 配置 -> 交叉编译 -> readelf/objdump 静态分析。
- 结果：lab1/2/4/5/6/7/8/10 共 8 个 lab 均链接成功，`nm -u` 无未定义符号；
  产物 `build/miniEuler.elf`（带段与符号）与 `build/miniEuler.bin`（裸二进制）。
  段规模、入口地址见 `logs/lab*-qemu-readelf-h.txt` 与 `logs/build-summary.txt`。

## 2. QEMU virt 运行（同一份 ELF）
- 命令：`qemu-system-aarch64 -M virt,gic-version=3 -cpu cortex-a72 -nographic -kernel miniEuler.elf`。
- 已验证（串口观测到预期输出，记录于 `logs/lab*-qemu-serial.txt`）：
  - lab1：串口输出 `AArch64 Bare Metal`。
  - lab2：启动横幅 + `Test PRT_Printf int format 10`。
  - lab4：SVC 触发，依次输出 `Catch a SVC call.`、`syscall number: 1`、`Hello, my first system call!`。
  - lab5：物理定时器 PPI 30 路由成功，本次运行 10 次循环记录到的 tick 依次为
    2、4、6、8、9、14、16、17、19、21；相邻增量受中断调度影响，不同运行不固定。
  - lab6：高优先级 task1 十轮退出 -> task2 十轮退出 -> IDLE，符合优先级调度推演。
  - lab7：信号量 P/V 同步，task2、task1 依次进入临界区，最后回到 IDLE。
  - lab8：MMU 开启状态下完成任务调度，task2、task1 先后运行五轮后退出，回到 IDLE。
  - lab10：UART 中断驱动 Shell 输出横幅与提示符；输入 `top` 列出两个任务（IDLE 优先级 63、
    Shell 优先级 9），输入 `tick` 输出当前节拍 `Current Tick`。
- 说明：
  - lab10 的 UART 输入需在交互终端（或串口 socket）中送达；Shell 仅识别回车（CR），
    命令按前 3 个字符匹配，`cmd[idx]` 无边界检查，环形缓冲无满检测。
  - lab10 启动汇编中 `BL mmu_init` 仍为注释，Shell 不在 MMU 开启状态下运行。
- 反汇编见 `logs/lab*-objdump.txt`；ELF 程序头见 `logs/lab*-readelf-l.txt`。
