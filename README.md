# Fracture Tide · 断潮冰原

An icequake has cut the supply route to West Cape Mine. Fly KITE-07 through the rift, recover a fragile ice core and help evacuate the settlements before the last ferry leaves.

[**Download 0.90**](https://github.com/FreeDuckQ/Fracture-Tide/releases/tag/v0.90) · [Pilot’s guide](PLAY.txt) · English and 简体中文

![KITE-07 leaving West Cape Mine, with the planned flight path visible through the mountain pass](flight.png)

## Play offline

Choose one package and extract the entire folder. Keep the data files beside the game.

| Computer | Download | Launch |
| --- | --- | --- |
| Windows, Intel or AMD 64-bit | [Windows x64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.90/KITE-090-Public-Windows-x64.zip) | `kite.exe` |
| Windows on Arm | [Windows ARM64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.90/KITE-090-Public-Windows-arm64.zip) | `kite.exe` |
| Mac, Apple Silicon or Intel | [macOS Universal](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.90/KITE-090-Public-macOS-universal.zip) | `Kite.app` |
| Linux, x86-64 | [Linux x64](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.90/KITE-090-Public-Linux-x64.zip) | `./kite` |
| Windows, 32-bit only | [Windows x86](https://github.com/FreeDuckQ/Fracture-Tide/releases/download/v0.90/KITE-090-Public-Windows-x86.zip) | `kite.exe` |

Windows and Linux need a Vulkan driver for the selected architecture. Linux also requires glibc 2.27 or later and X11 or XWayland. Windows builds are unsigned. These builds have been cross-compiled and checked for dependencies. Testing on Windows and Linux hardware is still pending.

The Mac build includes MoltenVK. It is locally signed and has no Apple notarization. Both Mac architectures were tested on Apple Silicon, with Rosetta for the Intel build.

## First delivery

1. Start **New journey**. Press **M** to read the mission and **Z** to open the chart.
2. Click between West Cape Mine and Rift Drill to add a waypoint. Press **B** to compare the three curves. Check the altitude profile and minimum clearance.
3. Select a safe route and press **Enter** to engage guidance. **C** switches to the cockpit. Hold **Space** to take over and brake.

Press **F8** at any time to switch languages.

## 首次飞行

下载对应系统的压缩包，完整解压后运行游戏。按 **F8** 切换中文。选择「新的航程」，按 **M** 阅读简报，按 **Z** 打开航图。在西岬矿场和裂谷钻站之间添加航点，按 **B** 比较三条曲线的高度和净空。选好航线并通过检查后，按回车出发。按 **C** 切入座舱，长按空格接管制动。

## Flight science

A waypoint can shorten the flight and still put the ship too close to the ice. Compare three curves through the same points on the chart and watch how minimum clearance changes. At the drill, the shape of the cut and the density of the ice determine the sample’s mass and the ship’s balance. Later, the gas-density gradient helps you choose which side of the route to explore.

## Credits

The game uses C++17, C17 and Vulkan. Terrain materials come from Poly Haven. The packages include notices for Noto Sans CJK, GLFW, cgltf and Vulkan components. Flight alerts are synthesized.
