# Fracture Tide · 断潮冰原

[**Download 0.92 · 下载进近版**](https://github.com/FreeDuckQ/Fracture-Tide/releases/tag/v0.92)　[Flight guide · 操作手册](PLAY.txt)　[SHA-256](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.92/SHA256SUMS.txt)

![KITE-07B on the landing pad at West Cape Mine, with a black hole rising above the ice cliffs](https://raw.githubusercontent.com/FreeDuckQ/Fracture-Tide/341af70164fe5d2603a2a4199c7d3d5032e0b5c9/flight.png)

An icequake has cut the cable at West Cape Mine. Fly the KITE-07B through the rift, recover an ice core and get six passengers to the last ferry.

冰震扯断了西岬矿场的吊索。驾驶 KITE-07B 穿过冰谷，取回冰芯，在末班渡船离港前接走六名乘客。

## Play offline · 离线游玩

Download one ZIP and extract it to a new folder. **0.92 uses a separate save.** Keep the previous version to finish an older journey.

选一个完整包，解压到新目录。**0.92 单独存档。** 想继续之前的航程，请保留旧版。按 **F8** 切换中英文。

| System · 系统 | Download · 下载 | Launch · 启动 |
| --- | --- | --- |
| Windows · Intel / AMD 64-bit | [Windows x64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.92/Fracture-Tide-0.92-Win-x64.zip) | `kite.exe` |
| Windows on Arm | [Windows ARM64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.92/Fracture-Tide-0.92-Win-arm64.zip) | `kite.exe` |
| Mac · Apple silicon / Intel | [macOS Universal](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.92/Fracture-Tide-0.92-Mac-Universal.zip) | `Approach.app` |
| Linux · x86-64 | [Linux x64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.92/Fracture-Tide-0.92-Linux-x64.zip) | `./kite` |
| Windows · 32-bit (x86) | [Windows x86](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.92/Fracture-Tide-0.92-Win-x86.zip) | `kite.exe` |

**Light mode · 轻量模式**　Use `Light.cmd` on Windows, `Light.command` on Mac or `./Light.sh` on Linux. 帧率较低时可用轻量模式，进度与标准模式共用。

## First delivery · 首次运输

1. Choose **New journey**. Press **M** for the brief and **Z** for the chart.
2. Click between West Cape Mine and Rift Drill to add a waypoint. Press **B** to compare three curves. Check the altitude profile and minimum clearance before choosing a route.
3. Press **Enter** to launch. **C** switches to the cockpit. Hold **Space** to take over and brake. **F8** switches languages.

选择「新的航程」，按 **M** 阅读任务，按 **Z** 展开航图。在西岬矿场与谷底钻站之间点一下，设定航点。按 **B** 对比三条曲线，检查高度剖面和最小净空。选好航线后按 **回车** 出发。按 **C** 切入座舱，长按 **空格** 接管制动。

## Approach 0.92 · 进近

**Rift crossing · 峡谷试飞**　Deliver 320 kg of drill collars to Rift Drill and line up with the unloading rig. 把 320 kg 的钻杆接头运到谷底钻站，对准工位卸货。

**Storm crossing · 风暴试飞**　Take over in a gust and use the arrow keys to trim the ship. 阵风袭来时接管飞船，用方向键调整配平，让座舱中屏的标记回到中心。

Both trials leave your eight-chapter journey untouched. 两项试飞都不会覆盖八章主线存档。

<details>
<summary>Flight science · 航行中的数学</summary>

Move one waypoint and compare the minimum clearance of three curves through the same points. At the drill, the shape of the cut and the ice density determine how heavy the sample is and where its centre of mass lies. In the gas field, use the density gradient to decide which way to shift the route.

移动一个航点，观察经过相同航点的三条曲线如何改变最小净空。到达钻站后，切割范围和冰层密度决定冰芯的质量与质心。进入气体区时，利用密度梯度判断航线往哪边偏移更合适。

</details>

<details>
<summary>System requirements and audio · 运行环境与语音</summary>

Play offline with a keyboard and mouse. Windows and Linux need a Vulkan driver for the selected architecture. Linux also requires glibc 2.27 or later and X11 or XWayland. The Mac app includes MoltenVK and requires macOS 12 or later.

The Mac build was tested on Apple silicon, with Rosetta for the Intel version. It is locally signed without Apple notarization. Windows builds are unsigned. Windows and Linux builds were cross-compiled and checked for dependencies. Hardware testing on those platforms is pending.

In **Settings**, choose a German, British or American commander. Set **Voice volume** to zero to keep **Flight alerts** on while muting the commander. Spoken approach heights are in feet. The instruments show metres.

游戏支持键鼠离线游玩。Windows 和 Linux 需要对应架构的 Vulkan 驱动。Mac 需要 macOS 12 或更新版本。可在「设置」中单独关闭车长语音，保留飞行告警。进近报高使用英尺，仪表显示米。

</details>

## Credits · 制作

Fracture Tide Team · C++17, C17 and Vulkan. Terrain materials by Poly Haven. The packages include notices for Noto Sans CJK, GLFW, cgltf and Vulkan components. Flight calls use a Boeing alert compilation supplied by the team. Commander lines come from World of Tanks Blitz recordings. Other flight tones are synthesized.
