# 测试记录（TESTS）

## 1. 交叉编译（板级目标，静态检查）
- 环境：Ubuntu 26.04 x86_64，aarch64-linux-gnu-gcc 15.2.0，binutils 2.46，cmake 4.2.3。
- 闭环：阅读源码 -> 预测现象 -> cmake 配置 -> 交叉编译 -> readelf/objdump 静态分析。
- 结果：lab1/2/4/5/6/7/8/10 共 8 个 lab 均链接成功，`nm -u` 无未定义符号；
  产物 `build/miniEuler.elf`（带段与符号）与 `build/miniEuler.bin`（裸二进制）。
  段规模、入口地址见 `logs/lab*-readelf-h.txt` 与 `logs/build-summary.txt`。

## 2. QEMU virt 适配运行（同一份 ELF）
- 命令：`qemu-system-aarch64 -M virt,gic-version=3 -cpu cortex-a72 -nographic -kernel miniEuler.elf`。
- 已验证：
  - lab1：串口输出 `AArch64 Bare Metal`。
  - lab2：横幅 + `Test PRT_Printf int format 10`。
  - lab4：SVC 触发，输出 `Catch a SVC call.`、`syscall number: 1`、字符串 `Hello, my first system call!`。
  - lab5：物理定时器中断 30 路由成功，tick 计数在 10 次循环中由 5 递增到 51。
  - lab6：task1（优先级 30）十轮退出 -> task2（35）十轮退出 -> IDLE，符合优先级调度推演。
  - lab7：信号量 P/V 同步，task2、task1 依次进入临界区，最后回到 IDLE。
- 待验证（适配后 QEMU 未出现预期输出，不写成实测通过）：
  - lab8：开启 MMU 后无串口输出，需进一步定位页表基址、TTBR0 与设备内存映射。
  - lab10：UART 中断 Shell 未出现横幅，初始化阶段（UART/GPIO 配置或任务/信号量初始化）需 GDB 定位。
- 串口文本日志见 `logs/lab*-qemu-serial.txt`；反汇编见 `logs/lab*-objdump.txt`。
