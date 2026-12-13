# WS63 Magic Wand Controller（基于海思 WS63 与星闪技术的智能家居魔法棒控制器）

一套基于海思 **WS63 / WS63E** 芯片与 **星闪（SLE）** 通信的分布式智能家居控制器。项目将六轴姿态解算、空间轨迹状态机与星闪低时延组网结合，通过挥动魔法棒控制全屋家电，同时用红外感应底座提供接近迎宾反馈。

## 为什么做这个项目

传统的智能家居控制普遍依赖手机 App 或固定墙壁面板，老人和小孩面对多层菜单很容易无从下手，日常使用也缺少一点交互乐趣。

我们希望把控制动作回归到最自然的肢体直觉：**拿起魔法棒在空中划出对应轨迹，家电直接响应**。与此同时，我们把核心通信链路从常见的蓝牙/Wi-Fi 换成了海思 WS63 原生支持的星闪（SLE），解决多设备联动时的指令延迟和抗干扰问题。

## 设计思考

* **三节点职责拆解，通信、采集与迎宾互不阻塞**
  整套系统拆分为三个独立的 WS63 硬件节点：魔法棒主体负责高频陀螺仪采样与姿态解算，作为星闪 Server 端向外广播并发送指令；智能家居终端由两块 BearPi-Pico 组成星闪 Client 端，专门负责接收指令并驱动继电器/MOS 管、风扇、灯带和舵机；底座作为独立感知节点，专注处理人体靠近检测与舵机迎宾动作。各节点各司其职，避免单芯片同时处理高频姿态解算与多路外设控制带来的时序耦合。
* **互补滤波 + 航向角死区积分，兼顾轨迹精度与抗零漂**
  六轴 IMU（LSM6DSM）在手持挥动时容易受到线加速度干扰和陀螺仪零偏漂移影响。我们在 `spi_master_gyro.c` 中采用 PI 互补滤波融合加速度计与角速度计求解俯仰角（Pitch）和翻滚角（Roll），对偏航角（Yaw）引入角速度死区阈值过滤静止微小漂移，再通过多阶段角度阈值状态机把连续空间轨迹切分为离散动作，有效抑制了误触发。
* **自定义紧凑指令集，压缩星闪链路载荷**
  挥动手势解析完成后，魔法棒主体通过星闪 SSAP Notify 通道向终端发送短 ASCII 指令码（如 `CO`/`UCO`、`CT`/`UCT`、`TV`/`TVV`、`MO`/`MOO`、`PW`/`PWW`、`LE`/`LEE`），终端收到后直接映射为对应 GPIO 电平或 PWM 占空比变化，端到端响应控制在 0.3 秒以内。
* **底座感应方案的三次硬件迭代**
  为了让魔法棒在人走近时自动“跳动迎宾”，我们先后测试过雷达模块与超声波模块（HC-SR04）。实测发现超声波难以区分人体与周围静止杂物，且单一探头指向性过窄；最终改用 **HC-SR501 人体红外传感器** 配合双 SG92R 舵机支架，在 3 米范围内实现稳定的人体接近触发，同时规避了环境静态物体干扰。

## 系统架构与硬件配置

![系统整体框图](docs/images/01_architecture_and_flow/03_system_overall_architecture.jpg)

| 系统节点 | 主控与核心板 | 传感器与执行外设 | 主要引脚与总线（以源码为准） |
| :--- | :--- | :--- | :--- |
| **魔法棒主体（SLE Server）** | WS63E 核心板（自制 PCB） | • **LSM6DSM** 六轴陀螺仪<br>• **SSD1306** OLED 显示屏 | • **SPI0（陀螺仪）**：`CLK=GPIO7`, `CS=GPIO8`, `DO=GPIO9`, `DI=GPIO11`<br>• **I2C（OLED）**：`SCL=GPIO15`, `SDA=GPIO16` |
| **智能家居终端（SLE Client）** | 2 × BearPi-Pico H3863（自制双主控底板） | • 显示屏模块、直流风扇、LED 灯带、执行舵机 | • **多路负载控制**：`GPIO0~GPIO3`, `GPIO7~GPIO12`<br>• **舵机 PWM**：`GPIO2`（50 Hz） |
| **魔法棒底座（迎宾节点）** | BearPi-Pico H3863（自制扩展底板） | • **HC-SR501** 人体红外模块<br>• 2 × SG92R 微型舵机 | • **红外信号输入**：`GPIO7`<br>• **舵机控制输出**：`GPIO2`（50 Hz 脉冲） |

## 实测结果与实物演示

* **手势识别**：支持 13 种预设挥动轨迹（划动、旋转、点触、矩形、圆形等），实验室 300 次测试识别准确率 **≥ 98.7%**，支持 ±15° 轨迹偏移容错。
* **链路与功耗**：星闪指令传输延迟 **≤ 20 ms**，魔法棒待机电流 **0.1 mA**（典型工作电流 46 mA）。

### 1. 全套系统与硬件实物
![全套系统正面全局图](docs/images/03_hardware_and_demos/11_system_angle45_overview.jpg)

| 魔法棒主体细节（OLED 实时姿态） | 魔法棒迎宾底座（人体红外 + 双舵机） |
| :---: | :---: |
| ![魔法棒主体细节](docs/images/03_hardware_and_demos/13_wand_main_closeup.jpg) | ![魔法棒迎宾底座](docs/images/03_hardware_and_demos/12_wand_base_hardware.jpg) |

### 2. 单设备精准指向与轨迹控制

| 电视控制（指向唤醒 / 左滑换台 / 上抬关闭） | 风扇调速（画“1”一档 / 画“2”二档 / 上抬关闭） |
| :---: | :---: |
| ![电视控制](docs/gifs/01_tv_control.gif) | ![风扇调速](docs/gifs/02_fan_control.gif) |

| 舵机转向（左滑左转 / 右滑右转 / 上抬关闭） | 电灯开关（下滑点亮 / 上抬关闭） |
| :---: | :---: |
| ![舵机转向](docs/gifs/03_servo_control.gif) | ![电灯开关](docs/gifs/04_light_control.gif) |

### 3. 多设备场景切换（双机位实拍）

| 空中画矩形：同时开启风扇与电灯 | 空中画圆形：同时开启电视与舵机 |
| :---: | :---: |
| ![矩形场景联动](docs/gifs/05_scene_rectangle_fan_light.gif) | ![圆形场景联动](docs/gifs/06_scene_circle_tv_servo.gif) |

### 4. 自制硬件原理图与 PCB
* 魔法棒主体原理图与 PCB：`docs/images/02_pcb_and_schematics/04_wand_main_schematic.jpg` / `05_wand_main_pcb.jpg`
* 智能家居终端原理图与 PCB：`docs/images/02_pcb_and_schematics/06_smart_home_terminal_schematic.jpg` / `07_smart_home_terminal_pcb.jpg`
* 魔法棒底座原理图与 PCB：`docs/images/02_pcb_and_schematics/08_wand_base_schematic.jpg` / `09_wand_base_pcb.jpg`

## 仓库目录结构

```text
ws63_magic_wand_controller/
├── README.md                                       # 项目说明与硬件设计文档
├── docs/
│   └── images/                                     # 系统框图、原理图/PCB 与实物演示高清图
└── code/
    ├── magic_wand/
    │   └── peripheral/
    │       ├── gyro/                               # LSM6DSM SPI 驱动、姿态滤波与轨迹状态机
    │       │   ├── spi_master_gyro.c
    │       │   └── spi_master_gyro.h
    │       ├── SLE_LED_Server/                     # 星闪服务端（广播、SSAP 服务与指令下发）
    │       │   ├── inc/
    │       │   │   ├── SLE_LED_Server.h
    │       │   │   └── SLE_LED_Server_adv.h
    │       │   └── src/
    │       │       ├── SLE_LED_Server.c
    │       │       └── SLE_LED_Server_adv.c
    │       └── SLE_LED_Client/                     # 星闪客户端（扫描连接、指令解析与外设驱动）
    │           ├── inc/
    │           │   └── SLE_LED_Client.h
    │           └── src/
    │               └── SLE_LED_Client.c
    └── base_of_magic_wand/
        └── peripheral/
            └── infrared/
                └── infrared.c                      # 底座人体红外检测与双舵机迎宾控制