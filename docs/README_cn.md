# <img src="./logo_bronze.svg" alt="BeamEdge logo" width="24" height="24" /> BeamEdge FPGA

**声学波束形成与识别一体化平台 · FPGA**

<img src="https://img.shields.io/badge/Verilog-2001-00599C.svg?style=flat-square" alt="Verilog" /> <img src="https://img.shields.io/badge/Vivado-2022-064F8C.svg?style=flat-square" alt="Vivado 2022" /> <img src="https://img.shields.io/badge/platform-Artix--7%20XC7A100T-lightgrey.svg?style=flat-square" alt="Platform" />

<a href="../README.md">English</a> &nbsp;|&nbsp; <b>简体中文</b>

BeamEdge 的 FPGA 工程与逻辑设计, 负责 16 通道声学数据采集, 预延迟, 时域宽带 FIR 波束形成与 DMA 数据通路, 通过 PCIe 2.0 XDMA 与 RK3568 交互. 属于 [BeamEdge](https://github.com/ShixuanLiu9527/beamedge) 项目.

- **ADC 采集** - AD7606 双通道 ADC, 16 路模拟输入, AXI-Stream 输出.
- **硬件波束形成** - 预延迟单元与 FIR 滤波器组, 时域宽带波束形成.
- **循环缓冲** - AXI-Stream BRAM 循环缓冲区, 供 ARM 侧读取原始信号.
- **高速互联** - AXI DMA + XDMA, 支持寄存器配置与批量数据传输.

## Block Design

<div align="center">
  <img src="./image/fpga_structure.png" alt="FPGA 系统架构" width="1000" />
  <br/>
  <em>FPGA 系统架构</em>
</div>

<div align="center">
  <img src="./image/block_design.png" alt="Vivado Block Design" width="1000" />
  <br/>
  <em>Vivado Block Design</em>
</div>

[[ 查看 Block Design 详细设计 ]](./vbd.pdf)

## 地址分配

地址分配与服务端 `configs/hardware/fpga_config.json` 保持一致.

> [!NOTE]
> Vivado 工程使用独立仓库 [beamedge-fpga-ip-hdl](https://github.com/ShixuanLiu9527/beamedge-fpga-ip-hdl) 中的 IP 核; 打开工程前请将该仓库下的 `vadc_1.0`, `vcbuffer_1.0`, `vpdelay_1.0`, `vfir_1.0` 目录加入 Vivado 的 IP 仓库路径.

| 区域 | 基地址 | 大小 |
| :--- | :--- | :--- |
| DDR3 (MIG) | `0x0000_0000` | 512 MB |
| FIR 系数 BRAM | `0x2001_0000` | 32 KB |
| SG 描述符 BRAM | `0x2002_0000` | 16 KB |
| 循环缓冲 BRAM | `0x2003_0000` | 32 KB |
| AXI DMA 寄存器 | `0x4000_0000` | 64 KB |
| ADC Controller | `0x4001_0000` | 64 KB |
| Circular Buffer | `0x4002_0000` | 64 KB |
| FIR Filter Bank | `0x4003_0000` | 64 KB |
| Pre-delay Unit | `0x4004_0000` | 64 KB |

## 波束形成链路

<div align="center">
  <img src="./image/fir_filter_bank.png" alt="时域宽带 FIR 波束形成" width="1000" />
  <br/>
  <em>时域宽带 FIR 波束形成</em>
</div>

## IP 核与手册

| IP 核 | 功能 | 手册 |
| :--- | :--- | :--- |
| AXI-Stream ADC Controller | 16 通道 ADC 采集, AXI-Lite 寄存器控制 | [Programming Manual](./m_adc_controller_cn.md) |
| AXI-Stream BRAM Circular Buffer | 原始信号环形缓冲, AXI-Full 读取 | [Programming Manual](./m_circular_buffer_cn.md) |
| AXI-Stream Beamforming Pre-delay Unit | 时域整数周期预延迟 | [Programming Manual](./m_predelay_cn.md) |
| AXI-Stream FIR Filter Bank | 时域宽带 FIR 波束形成 | [Programming Manual](./m_fir_cn.md) |

## 源码与使用

- IP 核 RTL 位于独立仓库 [beamedge-fpga-ip-hdl](https://github.com/ShixuanLiu9527/beamedge-fpga-ip-hdl); 克隆到本地后, 将其中的 `vadc_1.0`, `vcbuffer_1.0`, `vpdelay_1.0`, `vfir_1.0` 目录加入 Vivado 的 IP 仓库路径.

- 预编译产物位于 `mcs/`: `beamedge_mcs.mcs` 用于 SPI Flash 烧录, `vbd_wrapper.bit` 用于 JTAG 调试.

## JTAG

[`jtag/`](../jtag/README.md) 下为 `FT2232` `EEPROM` 配置工具与烧写说明; 使用 `VIVADO` 通过 `TYPE-C` JTAG 口识别板卡前, 需要先配置 `EEPROM`.

> [!TIP]
> 首次使用 JTAG 前配置一次 `FT2232` `EEPROM` 即可, 之后 `VIVADO` 可通过 `TYPE-C` JTAG 口识别板卡.

## 仓库结构

| 路径 | 内容 |
| :--- | :--- |
| `constrs/` | 引脚与时序约束 (`pins.xdc`, `timing.xdc`, `beamedge_ddr3_pinout.ucf`) |
| `docs/` | Block Design PDF, IP 手册与设计框图 |
| `jtag/` | JTAG 接口的 FT2232 EEPROM 配置工具 |
| `mcs/` | 预编译 `bit` / `MCS` 文件 |
| `rtl/` | Vivado 工程源码 (IP 核位于 [beamedge-fpga-ip-hdl](https://github.com/ShixuanLiu9527/beamedge-fpga-ip-hdl)) |

---

_Shixuan Liu 2025_
