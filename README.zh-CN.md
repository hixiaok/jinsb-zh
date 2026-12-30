# jinsb（简体中文汉化版）

适用于 **iOS 27.0 – 27.2.1**。

这是 [34306/jinsb](https://github.com/34306/jinsb) v1.0（提交 `78fddd2`）的非官方简体中文汉化副本。
原作者：34306（Little_34306 / Huy）。

![iPhone Duo 主屏幕上的 Atria、NetHUD 和 2nd](docs/duo_home.jpg)

![iPhone Duo 上的状态栏效果](docs/duo_cluster.png)

![iPad 上的 MilkyWay](docs/milkyway_ipad.jpg)

![iPad 上的 NetHUD](docs/nethud_ipad_zoom.png)

## 汉化范围

已汉化：

- 应用本体界面：底部标签页（日志 / 插件 / 插件源）、按钮、设置页、弹窗、错误提示、恢复默认、移除等。
- 内置插件的设置页：2nd、NetHUD、DuoMirror、Cylinder 的设置标题、选项和说明。
- 内置插件源：ClearDock、LabelFade、NoPageDots 的名称描述、分类、设置项说明。
- 应用在主屏幕上的显示名称：`jinsb 汉化版`。
- 隐私权限提示文字。

未改动的部分：

- 日志页的英文技术日志（便于对照排错，也避免影响日志分析）。
- 插件名、效果名（如 Cylinder 的效果列表）、脚本代码和包标识符。
- 第三方插件源服务器返回的内容，以及插件自带界面（如 Atria 的编辑界面）。

## 内置的插件

| 插件 | 作用 |
|---|---|
| NetHUD | 在状态栏显示上传、下载网速 |
| 2nd | 在状态栏时钟下方显示日期 |
| MilkyWay | 点击应用切换器中的卡片并长按，可把应用以悬浮窗打开 |
| Atria | 主屏幕布局（默认关闭） |
| Dock5 | 在 iPhone Duo 的程序坞中显示 5 个图标 |
| DuoMirror | 为左手使用而镜像 iPhone Duo：程序坞放在左边缘，并提供便捷访问 |
| Cylinder | 主屏幕翻页特效 |

## 内置插件源中的插件

| 插件 | 作用 |
|---|---|
| ClearDock | 移除程序坞后面的毛玻璃背景 |
| LabelFade | 让图标下方的名称淡出或隐藏 |
| NoPageDots | 隐藏页面指示点 |

也可以制作自己的插件源：见 `source_template/`。

## 构建

原版构建脚本（需要 Mac、Xcode 26.5+ 以及你自己的开发团队）：

    TEAM=<team id> BID=<bundle id> ./build.sh

本仓库附带 `.github/workflows/build.yml`，会生成**未签名**的 `jinsb-zh-unsigned.ipa`。和原版发布包一样，安装前必须用你自己的证书/Apple ID 重新签名（AltStore、SideStore、Sideloadly 等）。

## 许可

terminus 为 GPL-3.0。其第三方部分与各插件源码保留各自的许可。`jinsb/Cylinder` 来自 [ios-cylinder](https://github.com/vishalvinjapuri/ios-cylinder)（AGPL-3.0），并包含 Lua（MIT）以及 Cylinder 和 Cylinder Reborn 的特效脚本（MIT）；许可文本在该目录中。
