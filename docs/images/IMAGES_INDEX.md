# WS63 魔法棒控制器高清图片资源清单（`docs/images/`）

本目录直接从设计文档《基于WS63的二次元魔法棒控制器与多模态手势交互优化》底层图像流无损提取，保留原始分辨率与原生格式，已自动过滤页眉横幅与重复插图。

| 编号 | 仓库相对路径 | 图片内容说明 | 分辨率 | 格式 | 文档来源 |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 01 | `docs/images/01_architecture_and_flow/01_gesture_trajectories.jpg` | 预设魔法手势轨迹示意图 | 1085×512 | JPEG | 图1-1 部分轨迹实例（P2） |
| 02 | `docs/images/01_architecture_and_flow/02_system_design_flow.jpg` | 系统整体设计流程图 | 986×453 | JPEG | 图1-2 系统设计流程（P5） |
| 03 | `docs/images/01_architecture_and_flow/03_system_overall_architecture.jpg` | 三端协同系统整体框图 | 1470×965 | JPEG | 图2-1 系统整体框图（P7） |
| 04 | `docs/images/02_pcb_and_schematics/04_wand_main_schematic.jpg` | 魔法棒主体（WS63E + LSM6DSM + OLED）原理图 | 1080×610 | JPEG | 图2-2 魔法棒主体原理图（P9） |
| 05 | `docs/images/02_pcb_and_schematics/05_wand_main_pcb.jpg` | 魔法棒主体自制 PCB 布线图 | 343×991 | JPEG | 图2-3 魔法棒主体 PCB 图（P9） |
| 06 | `docs/images/02_pcb_and_schematics/06_smart_home_terminal_schematic.jpg` | 智能家居双主控终端原理图 | 867×551 | JPEG | 图2-4 智能家居终端原理图（P10） |
| 07 | `docs/images/02_pcb_and_schematics/07_smart_home_terminal_pcb.jpg` | 智能家居双主控终端 PCB 布线图 | 1124×749 | JPEG | 图2-5 智能家居终端 PCB 图（P10） |
| 08 | `docs/images/02_pcb_and_schematics/08_wand_base_schematic.jpg` | 魔法棒迎宾底座（BearPi-Pico + 人体红外 + 双舵机）原理图 | 630×405 | JPEG | 图2-6 底座原理图（P11） |
| 09 | `docs/images/02_pcb_and_schematics/09_wand_base_pcb.jpg` | 魔法棒迎宾底座 PCB 布线图 | 1003×673 | JPEG | 图2-7 底座 PCB 图（P11） |
| 10 | `docs/images/03_hardware_and_demos/10_system_front_overview.jpg` | 全套系统正面全局实物图（底座、魔法棒与模拟家居沙盘） | 616×845 | JPEG | 图3-1 正面全局图（P12） |
| 11 | `docs/images/03_hardware_and_demos/11_system_angle45_overview.jpg` | 全套系统斜 45° 全局实物图 | 845×579 | JPEG | 图3-2 斜45°全局图（P12） |
| 12 | `docs/images/03_hardware_and_demos/12_wand_base_hardware.jpg` | 魔法棒迎宾底座实物细节图（HC-SR501 红外 + 双舵机支架） | 839×517 | JPEG | 图3-3 底座细节图（P13） |
| 13 | `docs/images/03_hardware_and_demos/13_wand_main_closeup.jpg` | 魔法棒主体手持实物细节图（WS63E + OLED 实时姿态显示） | 432×904 | JPEG | 图3-4 魔法棒主体细节图（P13） |
| 14 | `docs/images/03_hardware_and_demos/14_gesture_control_demo.jpg` | 挥动魔法棒控制智能家居终端联动实拍 | 2608×1956 | JPEG | 图3-5 轨迹识别控制功能展示（P14） |
| 15 | `docs/images/03_hardware_and_demos/15_smart_home_dual_ws63_board.jpg` | 智能家居终端双 BearPi-Pico 主控底板实物特写 | 546×728 | JPEG | 图3-6 智能家居终端电路展示（P14） |
| 16 | `docs/images/03_hardware_and_demos/16_wand_main_pcb_back.jpg` | 魔法棒主体自制 PCB 背面与 LSM6DSM 模块焊接特写 | 579×773 | JPEG | 图3-7 魔法棒主体电路展示（P15） |
| 17 | `docs/images/03_hardware_and_demos/17_wand_base_pcb_top.jpg` | 魔法棒底座 PCB 俯视实物图 | 603×804 | JPEG | 图3-8 魔法棒底座电路展示（P15） |

## GitHub `README.md` 引用示例

将 `docs/` 文件夹放入仓库根目录并推送后，在 `README.md` 中使用以下相对路径即可直接展示：

```markdown
![系统整体架构](docs/images/01_architecture_and_flow/03_system_overall_architecture.jpg)
![全套系统正面全局图](docs/images/03_hardware_and_demos/10_system_front_overview.jpg)
![魔法棒主体细节](docs/images/03_hardware_and_demos/13_wand_main_closeup.jpg)
![轨迹识别控制演示](docs/images/03_hardware_and_demos/14_gesture_control_demo.jpg)
```
