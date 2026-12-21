# Fracture Tide · 断潮冰原

An icequake has cut the supply route to West Cape Mine. Fly KITE-07 through the rift, recover a fragile ice core and help evacuate the settlements before the last ferry leaves.

[**Download 0.91.1**](https://github.com/FreeDuckQ/Fracture-Tide/releases/tag/v0.91.1) · [Pilot’s guide](PLAY.txt) · English and 简体中文

![KITE-07 leaving West Cape Mine, with the planned flight path visible through the mountain pass](flight.png)

## Play offline

Windows 0.91.1 keeps speech and engine audio playing when the frame rate drops. Already on Windows 0.91? Use the [small patch](https://github.com/FreeDuckQ/Fracture-Tide/releases/tag/v0.91.1) for your architecture. The Mac and Linux builds are unchanged at 0.91.

For a fresh install, choose one package and extract the entire folder. Keep the data files beside the game.

| Computer | Download | Launch |
| --- | --- | --- |
| Windows, Intel or AMD 64-bit | [Windows x64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.91.1/KITE-0911-Public-Windows-x64.zip) | `kite.exe` |
| Windows on Arm | [Windows ARM64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.91.1/KITE-0911-Public-Windows-arm64.zip) | `kite.exe` |
| Mac, Apple Silicon or Intel | [macOS Universal](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.91.1/KITE-091-Public-macOS-universal.zip) | `Kite.app` |
| Linux, x86-64 | [Linux x64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.91.1/KITE-091-Public-Linux-x64.zip) | `./kite` |
| Windows, 32-bit only | [Windows x86](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.91.1/KITE-0911-Public-Windows-x86.zip) | `kite.exe` |

Windows and Linux need a Vulkan driver for the selected architecture. Linux also requires glibc 2.27 or later and X11 or XWayland. Windows builds are unsigned. These builds have been cross-compiled and checked for dependencies. Testing on Windows and Linux hardware is still pending.

The Mac build includes MoltenVK. It is locally signed and has no Apple notarization. Both Mac architectures were tested on Apple Silicon, with Rosetta for the Intel build.

## Flight audio

Version 0.91 adds eight recorded flight alerts and 24 commander lines to the public build. On approach, the spoken heights of 40, 20 and 10 are in feet. The instruments show metres.

In **Settings**, choose a German, British or American commander. Use **Play sample** to hear each line. **Voice volume** and **Frequency** control the commander independently of **Flight alerts**. Set voice volume to zero to mute the commander while keeping flight warnings.

The [0.90 release](https://github.com/FreeDuckQ/Fracture-Tide/releases/tag/v0.90) uses synthesized alerts without recorded voices.

## First delivery

1. Start **New journey**. Press **M** to read the mission and **Z** to open the chart.
2. Click between West Cape Mine and Rift Drill to add a waypoint. Press **B** to compare the three curves. Check the altitude profile and minimum clearance.
3. Select a safe route and press **Enter** to engage guidance. **C** switches to the cockpit. Hold **Space** to take over and brake.

Press **F8** at any time to switch languages.

## 首次飞行

Windows 0.91.1 修复了画面卡顿引起的断音。已有 Windows 0.91 的玩家可在发布页下载小补丁，仅替换同架构的 `kite.exe`。Mac 和 Linux 仍为 0.91。

首次安装请下载对应系统的压缩包，完整解压后运行游戏。按 **F8** 切换中文。选择「新的航程」，按 **M** 阅读简报，按 **Z** 打开航图。在西岬矿场和裂谷钻站之间添加航点，按 **B** 比较三条曲线的高度和净空。选好航线并通过检查后，按回车出发。按 **C** 切入座舱，长按空格接管制动。

0.91 加入 8 条民航提示和 24 句车长语音。在「设置」中切换德系、英系或美系车长，可试听并调节发言频率。车长音量调至零后，飞行告警仍然有效。进近时的 40、20、10 报高使用英尺，仪表显示米。

## Flight science

A waypoint can shorten the flight and still put the ship too close to the ice. Compare three curves through the same points on the chart and watch how minimum clearance changes. At the drill, the shape of the cut and the density of the ice determine the sample’s mass and the ship’s balance. Later, the gas-density gradient helps you choose which side of the route to explore.

## Credits

The game uses C++17, C17 and Vulkan. Terrain materials come from Poly Haven. The packages include notices for Noto Sans CJK, GLFW, cgltf and Vulkan components. Recorded flight calls are excerpts from a Boeing alert compilation supplied by the team. Commander voices come from World of Tanks Blitz recordings. Other flight tones are synthesized.
