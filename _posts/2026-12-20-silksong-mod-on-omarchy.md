---
layout: post
title:  "在 Omarchy 上给《丝之歌》安装 Mod"
date:   2026-12-20 11:35:00 +0800
categories: game
---

# 在 Omarchy 上给《丝之歌》安装 Mod

最近在 Omarchy（Arch Linux + Hyprland）上玩《空洞骑士：丝之歌》，想找个减伤或者无敌的补丁。Windows 上的 Cheat Engine 表、Nexus 的 `.exe` 修改器在这里都用不了，最后走的是 **BepInEx + DebugMod** 这条原生 Linux 路线。把安装和使用过程整理一下。

## 先确认游戏版本

Steam 上的《丝之歌》有原生 Linux 版，而且这版是 Unity 的 **Mono 后端**（游戏目录下有 `Managed/Assembly-CSharp.dll`，没有 il2cpp），所以 BepInEx 5 的 Linux 版可以直接注入。游戏目录一般在：

```bash
~/.local/share/Steam/steamapps/common/Hollow Knight Silksong
```

如果打开目录看到的是 `UnityPlayer.so` 和 ELF 启动器，而不是 `.exe`，就是原生 Linux 版，下面的方法适用。

## 需要下载的文件

核心是 BepInEx，Mod 本身用 Thunderstore 上的 DebugMod（带无敌、无限血、命令面板等功能）。DebugMod 依赖了几个基础库，需要一并装上：

| 文件 | 来源 |
| --- | --- |
| BepInEx 5.4.23.6（linux_x64） | [BepInEx GitHub Releases](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) |
| DebugMod 1.2.2 | [Thunderstore](https://thunderstore.io/c/hollow-knight-silksong/p/hk_speedrunning/DebugMod/) |
| ModMenu 0.8.0 | Thunderstore（DebugMod 依赖） |
| I18N 1.1.1 | Thunderstore（DebugMod 依赖） |
| Modlist 0.3.1 | Thunderstore（DebugMod 依赖） |
| MonoDetour_BepInEx_5 0.7.1900 / MonoDetour 0.7.1900 | Thunderstore（ModMenu 依赖） |
| UnityHelper 1.2.0 / WavLib 1.1.1 | Thunderstore（ModMenu 依赖） |

版本号会随游戏更新变化，下载时选与当前游戏版本匹配的最新版即可。国内网络如果直连 GitHub 或 Thunderstore 很慢，可以临时开一下代理再下；我在实际安装时就遇到过 BepInEx 压缩包下载不完整的情况，后面会讲怎么校验。

## 备份存档

装 Mod 之前先把存档打包备份：

```bash
SRC=~/.config/unity3d/"Team Cherry"/"Hollow Knight Silksong"
DEST=~/hkss-backup
mkdir -p "$DEST"
tar -czf "$DEST/silksong-saves-$(date +%Y%m%d-%H%M%S).tar.gz" -C "$SRC" .
```

需要回滚时：

```bash
tar -xzf ~/hkss-backup/silksong-saves-你的时间戳.tar.gz \
  -C ~/.config/unity3d/"Team Cherry"/"Hollow Knight Silksong"
```

## 安装 BepInEx

1. 把 BepInEx 压缩包解压到游戏根目录。解压后游戏目录里会多出 `BepInEx/`、`run_bepinex.sh`、`libdoorstop.so` 等文件。
2. 编辑 `run_bepinex.sh`，把可执行文件名改成游戏本体：

```bash
executable_name="Hollow Knight Silksong"
```

3. 给启动脚本加上执行权限：

```bash
chmod +x ~/.local/share/Steam/steamapps/common/"Hollow Knight Silksong"/run_bepinex.sh
```

下载完压缩包最好先 `unzip -t` 校验一下。我第一次下载的 `BepInEx_linux_x64_5.4.23.6.zip` 就只有 310 KB，解压报错，重新下载后是 646 KB。

## 安装 DebugMod 及依赖

Thunderstore 上的 Mod 压缩包内部是 `BepInEx/plugins/...` 的结构，所以把每个 zip 都解压到游戏根目录，覆盖合并即可，最终 `BepInEx/plugins/` 下应该能看到：

```text
DebugMod/
ModMenu/
I18N/
Modlist/
UnityHelper/
WavLib/
```

DebugMod 自身的 DLL 在 `BepInEx/plugins/DebugMod/DebugMod.dll`。依赖缺一个都可能导致插件加载失败，可以看 `BepInEx/LogOutput.log` 里的报错逐个补齐——我装的时候就先后补了 MonoDetour、UnityHelper 和 WavLib。

## 设置 Steam 启动选项

要让 Steam 启动游戏时走 BepInEx 的启动脚本，需要加启动选项：

```text
./run_bepinex.sh %command%
```

**一定要在 Steam 界面里设置**：库 → 右键《Hollow Knight: Silksong》→ 属性 → 通用 → 启动选项。

我一开始图省事，在 Steam 还运行的时候直接改了 `localconfig.vdf`，结果 Steam 退出/重启时把文件重写，修改被覆盖掉了，游戏启动后完全没有加载 BepInEx。后来从 Steam 界面里填进去才生效。改完启动选项后，退出游戏再重新启动。

## 验证是否安装成功

正常启动游戏后，检查日志：

```bash
tail -n 30 ~/.local/share/Steam/steamapps/common/"Hollow Knight Silksong"/BepInEx/LogOutput.log
```

能看到 `Chainloader startup complete` 以及 DebugMod 相关记录就说明加载成功了。如果日志文件的时间还停留在安装时手动测试的时间，说明 Steam 没有从 `run_bepinex.sh` 启动，检查启动选项是否还在。

## 如何使用 DebugMod

进入存档、可以操作角色之后：

- **`F2`**：显示/隐藏 DebugMod 的全部 UI 面板。主面板默认在 **GAMEPLAY** 标签页，里面有 `Invincibility`（无敌）、`Infinite HP`（无限血）、`Infinite Silk`（无限丝）、`Noclip` 等开关，直接用鼠标点击勾选。
- **`Ctrl+P`**：打开命令面板，纯键盘操作，输入对应命令回车即可执行，比如 `invincible`、`infinite hp` 之类。
- **绑定快捷键**：DebugMod 的按键绑定存在 `~/.config/unity3d/"Team Cherry"/"Hollow Knight Silksong"/DebugModData/Settings.json` 的 `binds` 字段里。要修改的话必须**先完全退出游戏**，改完再启动，否则游戏会用内存里的设置把文件覆盖回去。已有绑定示例：

```json
"binds": {
  "CHEATS_NOCLIPSPEEDINCREASE": "LeftShift",
  "MODUI_TOGGLEALLUI": "F2",
  "MODUI_TOGGLECOMMANDPALETTE": "Ctrl+P"
}
```

按这个格式加上开关无敌/无限血的动作即可，以后进游戏直接按键切换，不用打开面板。

### Omarchy 下的鼠标问题

在 Omarchy / Hyprland 上，游戏全屏运行时鼠标指针可能会被独占，导致 DebugMod 面板虽然显示出来了却点不了。几个办法：

1. 用 **`Ctrl+P` 命令面板**，全程键盘操作；
2. 在 `Settings.json` 里给常用作弊项绑定快捷键；
3. 把游戏改成**无边框窗口（borderless / windowed）**模式，通常就能正常看到并使用鼠标了。

## 注意事项

- DebugMod 的 **Savestate** 功能会直接覆盖存档且不可撤销，练习时可以用，但主存档上别乱按；`LoadSavestateOnDeath` 默认是关的，保持关闭。
- 游戏更新后 BepInEx 一般还能用，但 DebugMod 可能需要等作者更新到对应版本。
- 想卸载 Mod：删除游戏目录里的 `BepInEx/`、`libdoorstop.so`、`run_bepinex.sh`、`.doorstop_version`、`changelog.txt`，然后把 Steam 启动选项清空即可；存档备份仍保留在 `~/hkss-backup/`。
