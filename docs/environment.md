# 环境与版本记录
采集时间: 2026-12-16

## 主机/内核
Ubuntu 22.04.5 LTS x86_64，内核 6.6.95.bck.4-rc6-amd64。

## 工具链版本
- aarch64-linux-gnu-gcc: 11.4.0 (Ubuntu 11.4.0-1ubuntu1~22.04.4)
- aarch64-linux-gnu-ld / objdump: GNU Binutils 2.38
- gdb-multiarch: GNU gdb 12.1
- qemu-system-aarch64: QEMU emulator version 6.2.0 (Debian 1:6.2+dfsg-2ubuntu6.32)
- cmake: 3.22.1
- gcc（原生）: 11.4.0
- python3: 3.12.11

## 仿真机型与参数
- 机型：`virt`，GICv3（`-M virt,gic-version=3`），CPU `cortex-a72`，`-nographic`，内核 `miniEuler.elf`。
- 外设地址（virt）：PL011 UART0 `0x09000000`（SPI 33）；GICD `0x08000000`；
  GICR redistributor `0x080a0000`；物理定时器 PPI 30；DRAM 加载基址 `0x40000000`。

## 源码版本
- 基线：课程压缩包 `os2024_exp_redo_kp-master`；本次适配与验证对应的提交哈希以仓库 `git log` 为准。
