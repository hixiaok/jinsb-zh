# jinsb

[简体中文汉化版说明 / 简体中文 README](README.zh-CN.md)

iOS 27.0 - 27.2.1.

<img src="docs/duo_home.jpg" width="320" alt="iPhone Duo home screen with Atria, NetHUD and 2nd">

![status cluster on the iPhone Duo](docs/duo_cluster.png)

![MilkyWay on the iPad](docs/milkyway_ipad.jpg)

![NetHUD on the iPad](docs/nethud_ipad_zoom.png)

## Tweaks included

| tweak | what it does |
|---|---|
| NetHUD | upload and download speed in the status bar |
| 2nd | date under the status bar clock |
| MilkyWay | apps in floating windows, opened by a long press in the app switcher |
| Atria | home screen layout; off by default |
| Dock5 | five icons in the iPhone Duo's dock |
| DuoMirror | the iPhone Duo for the left hand: dock on the left edge, and Reachability |
| Cylinder | page effects on the home screen |

## Tweaks in the built-in source

| tweak | what it does |
|---|---|
| ClearDock | removes the glass behind the dock |
| LabelFade | fades or hides the names under the icons |
| NoPageDots | hides the page dots |

A source of your own: `source_template/`.

## Build

    TEAM=<team id> BID=<bundle id> ./build.sh

## Licence

terminus is GPL-3.0. Its third-party parts and the tweak sources keep their own licences. `jinsb/Cylinder` is from [ios-cylinder](https://github.com/vishalvinjapuri/ios-cylinder) (AGPL-3.0), with Lua (MIT) and the effect scripts of Cylinder and Cylinder Reborn (MIT); the licence texts are in that folder.
