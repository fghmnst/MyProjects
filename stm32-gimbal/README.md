# STM32 双舵机云台

2026 年暑假，我用一块 STM32F103C8T6 开发板和两只 SG90 舵机以及网购的SG90支架制作了一个简单的云台，实现了键盘wasd控制云台上下左右移动。
复刻目标[STM32+OpenCV+PID 打造“视觉追踪火控云台” (附源码) - 知乎](https://zhuanlan.zhihu.com/p/1992580909858305860)。

我先从亮一盏 LED 开始，逐步尝试定时器、串口通信和双舵机控制。后来我也尝试了用摄像头识别橙色小球，相关脚本一并保留。**实物验证的成果是键盘控制双轴转动，视觉跟踪仍是实验。**

## 我的工作与 AI 的参与

我负责搭建开发环境、配置 STM32CubeMX 工程、连接开发板和外设，以及编译、烧录和实物的调整。

**除 STM32CubeMX 自动生成的工程框架和厂商提供的驱动库外，大部分应用代码由我使用 opencode 配合 DeepSeek V4 Flash 生成。** 这包括 STM32 端的控制逻辑和电脑端的 Python 脚本。我提出功能需求，在实物上验证结果，再根据观察到的现象调整配置。

## 从按键到转动

1. 电脑上的 [servo_test.py](fire_control/servo_test.py) 读取按键，把两个方向的调整量通过 CH340 USB 转串口模块发给开发板。
2. STM32 上的 [main.c](DDM_test/Core/Src/main.c) 通过 USART1 接收数据，更新两个通道的 PWM 脉宽。
3. 两只舵机分别带动水平轴和俯仰轴。程序能改变舵机的目标位置，但没有把云台的实际角度传回电脑。终端显示的数值是根据指令推算的，实际转动方向需要在实物上确认。

## 当时的开发环境

| 环节 | 2026 年暑假使用的工具 |
| --- | --- |
| 系统与编辑器 | Windows 上的 WSL 2，Linux 发行版为 Ubuntu 24.04。在 VS Code 中连接 WSL 开发 |
| 工程配置 | 在 WSL 中通过 WSLg 运行 Linux 版 STM32CubeMX，配置时钟、定时器和串口，生成 CMake 工程 |
| 编译与调试 | VS Code 的 STM32 扩展、CMake、Ninja、Arm GNU 工具链 |
| 设备连接 | 用 usbipd-win 将 USB 设备共享给 WSL，日常通过 WSL Dashboard 挂接设备 |
| 烧录与通信 | ST-Link V2 通过 SWD 烧录和调试，CH340 负责电脑与开发板之间的串口通信 |
| 电脑端程序 | Python 3、pySerial。视觉实验另用 OpenCV 和 NumPy |

## 源码导览

保留暑假时的两个工程目录名，便于对照当时的文件和配置。

| 文件 | 内容 |
| --- | --- |
| [DDM_test.ioc](DDM_test/DDM_test.ioc) | STM32CubeMX 工程配置 |
| [Core/Src/main.c](DDM_test/Core/Src/main.c) | 串口接收、指令解析和双通道 PWM 输出 |
| [CMakePresets.json](DDM_test/CMakePresets.json) | 固件的 Debug 和 Release 构建配置 |
| [servo_test.py](fire_control/servo_test.py) · [servo_calib.py](fire_control/servo_calib.py) | 键盘控制和舵机标定 |
| [camera_test.py](fire_control/camera_test.py) · [color_picker.py](fire_control/color_picker.py) · [ball_detect.py](fire_control/ball_detect.py) | 摄像头测试、颜色选择和小球识别实验 |
| [ball_track.py](fire_control/ball_track.py) · [pid.py](fire_control/pid.py) | 视觉跟踪与控制算法实验 |

## 构建固件

工程中已包含 CubeMX 生成的源文件。在具备 CMake 3.22 或更高版本、Ninja 和 Arm GNU 嵌入式工具链（含 Newlib Nano）的 Linux 或 WSL 环境中，从本项目目录执行以下命令。

```bash
cd DDM_test
cmake --preset Debug
cmake --build --preset Debug
```

构建成功后，固件位于 `DDM_test/build/Debug/DDM_test.elf`。原始工程中的 HAL、CMSIS 等第三方代码保留了各自的版权和许可文件，见 [Drivers](DDM_test/Drivers/)。
