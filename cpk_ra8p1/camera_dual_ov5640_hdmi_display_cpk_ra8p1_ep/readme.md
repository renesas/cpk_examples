**该示例工程由 李昌壕 提供，2026年10月16日**

### 工程概述

- 该示例工程演示了基于瑞萨 FSP ，在 RA8P1 MCU 上同时驱动两个 OV5640 摄像头，并通过 GLCDC 同时显示在屏幕上，GLCDC 的输出由 RGB 转 HDMI 芯片转为了 HDMI 输出，可直接在通用显示器上显示。
- 本目录下也存放了已经编译好的程序镜像文件（hex/srec/mot等格式），可以直接烧录到开发板上的MCU中运行，查看演示结果。
  - 有关如何烧录编译好的镜像文件，请参考[RA8 MCU的程序烧录](../../docs/ra8_nvm_programming.adoc)。  
- 如果您没有同步代码库及版本控制的需求，也可以[直接下载样例程序的ZIP压缩包](../_ep_archive/camera_dual_ov5640_hdmi_display_cpk_ra8p1_ep_rafsp6.4.0.zip)，其中包含了文档和代码。
  
### 支持的开发板 / 开发套件 / 演示板：

- CPKCOR-RA8P1 开发套件
  - 本开发套件由 CPKCOR-RA8P1 核心板 + CPKEXP-EK8x2 扩展板 组合而成
  
### 硬件要求：

- 1块 Renesas RA8 开发套件：CPK-RA8P1
- CPK-RA8P1附带的2个 OV5640 摄像头（亦可使用市售的24Pin FPC接口的OV5640摄像头）
- 1根 USB Type A->Type C 或 Type-C->Type C 线（支持Type-C 2.0 即可）
- 1根 HDMI 线缆和一台支持HDMI输入的显示器/采集卡


### 硬件连接：

- 调试主机通过 USB Type-C 线连接 CPKCOR-RA8P1 板上的 USB 调试端口 JDBG
- 两个 OV5640 摄像头分别接入扩展底板上的 MIPI CAM 和 DVP CAM FPC 插座
- 用 HDMI 线缆连接底板的 HDMI 接口和显示器/采集卡的 HDMI 接口

### 硬件设置注意事项：

- 拨码开关和功能选择开关设置

| **开关** | **功能**                  | **位置**      | **说明**                          |
|----------|-------------------------|-------------|---------------------------------|
| SW302-1  | MIPI开关芯片使能              | ON          | MIPI信号连接到扩展板                    |
| SW302-2  | MIPI连接选择                | OFF         | 使用MIPI接口连接MIPI-CSI摄像头           |
| SW302-3  | CEU/SSIE,PMOD x,y,z复用开关 | OFF         | 使用CEU接口连接DVP摄像头                 |
| SW302-4  | SSIE/GPIO复用开关           | 任意          | 不使用 I2S Codec和相关GPIO            |
| SW302-5  | OSPI0 / PMOD m,n,k 复用开关 | 任意          | 不使用 OSPI0和PMOD                  |
| SW302-6  | GPIO /PMOD m,n 复用开关     | 任意          | 不使用 相关GPIO和PMOD                 |
| SW302-7  | PDMCLK1 连接PDM麦克风        | 任意          | 本样例程序不使用 PDM                    |
| SW302-8  | PDMDAT1 连接PDM麦克风        | 任意          | 本样例程序不使用 PDM                    |
| SW300    | 选择OV772或OV5640 DVP摄像头   | 上-OV5640    | CEU接口连接OV5640摄像头                |
| SW301    | 选择OV772或OV5640 DVP摄像头   | 上-OV5640    | CEU接口连接OV5640摄像头                |
| SW400    | 选择Gyro接口，I2C或I3C选择      | 上-I2C       | I3C和CEU有管脚冲突                    |
| SW800    | PHY MDC/MDIO控制选择        | 左-PC11/PC12 | P414/P415和CEU复用，P806/P805和LCD复用 |
| SW100    | 扩展板JUSB口是否为系统供电         | 任意          | 本样例程序不使用 JUSB口供电        |

- 样例程序的主要运行参数： CPU0 - 1GHz, CPU1 - 不使用, NPU - 不使用，ICLK 250MHz
- 该运行参数是核心板实装的 RA8P1 MCU （Tj=95 摄氏度规格）可支持的最快运行速度，如果您的目标应用会使用其他温度规格的 MCU，请进行对应调整。

### 软件开发环境：

- FSP版本
  - FSP 6.4.0
- 集成开发环境和编译器：
  - e2studio v2025-12 + LLVM v21.1.1

**详细的样例程序配置和使用，请参考下面的说明文件。**

[双OV5640同时在HDMI上输出测试工程使用说明](camera_dual_ov5640_hdmi_display_cpk_ra8p1_ep.adoc)

----

### 在其他开发板上使用本样例程序

- 以下开发板上，样例程序所需要使用的硬件和本开发板配置基本一致，修改设置后即可运行：
  - [CPKHMI-RA8P1 + CPKEXP-EK8x2 套件](../cpkhmi_ra8p1_ek8x2/)
