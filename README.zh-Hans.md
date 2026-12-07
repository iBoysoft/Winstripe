# Winstripe

[English](README.md) | [简体中文](README.zh-Hans.md)

一款适用于 macOS 的复古任务栏，风格覆盖 Windows 95 到 Windows 11，使用纯 Swift 编写。灵感来自 Windows 上的
[RetroBar](https://github.com/dremin/RetroBar)。界面全部由代码绘制，不包含位图或受版权保护的素材。

Winstripe 是 macOS 桌面工具，不会安装 Windows，也不能运行 Windows 程序。

## 下载

也可以从官网下载 Winstripe：[https://aibotech.cn/utilities/winstripe.html](https://aibotech.cn/utilities/winstripe.html)。

推荐通过官网获取打包好的应用。本仓库是开源项目；如需自行编译，请见[构建](#构建)。

## 功能

- **任务栏**可放在屏幕任意边缘，包含开始按钮、每个正在运行的应用按钮，以及带时钟的通知区域。
- **十套主题：** Winstripe 95、98、ME、2000、XP、Vista、7、8、10 和 11，各有对应的任务栏和开始菜单。
- **开始菜单**可打开本机应用；较新主题提供搜索，另有 *Run…* 和 *Shut Down…*。其中 *Shut Down…* 只会退出 Winstripe。
- **固定与排序：** 可固定应用、将 `.app` 拖到任务栏，并拖动按钮调整顺序。
- **窗口预览：** 将指针悬停在任务按钮上即可预览窗口；在 macOS 14 或更高版本上可显示实时缩略图。
- **快速启动**可指向任意文件夹中的项目。
- **全屏：** 任务栏默认隐藏，将指针移到屏幕边缘即可显示。
- **属性窗口**带实时预览，支持 English、简体中文等语言。右键点击任务栏即可打开。
- **[用户主题](docs/theme-format.zh-Hans.md)** 使用 JSON，可导入和导出。也提供 [English](docs/theme-format.md) 说明。

## 安装

如果下载的是官方应用，请将 `Winstripe.app` 移到“应用程序”文件夹后再打开。

Winstripe 没有程序坞图标，也没有自己的菜单栏。退出请使用 **Start → Shut Down…**。这只会退出 Winstripe，不会关闭你的 Mac。

它会叠在程序坞上方。如果程序坞在屏幕底部，每次启动都会打开程序坞自动隐藏并重启程序坞；左侧或右侧的程序坞不受影响。退出后该设置仍会保留。若要重新关闭自动隐藏：

```bash
defaults write com.apple.dock autohide -bool false; killall Dock
```

如果你是自己编译的应用，且被 macOS 拦截，可以执行：

```bash
xattr -dr com.apple.quarantine /Applications/Winstripe.app
```

## 构建

运行需要 macOS 11 或更高版本，构建需要 Xcode 15.3 或更高版本。无需证书。

```bash
git clone https://github.com/iBoysoft/Winstripe.git
```

```bash
cd Winstripe && ./scripts/bundle.sh
```

```bash
open dist/Winstripe.app
```

也可以打开 `Winstripe.xcodeproj` 并运行 `Winstripe` scheme。Xcode 27 不再接受 macOS 11.0 的部署目标，用它构建时请加上 `MACOSX_DEPLOYMENT_TARGET=12.0`。

开发说明、签名和调试参数见 [AGENTS.md](AGENTS.md)。

## 权限

两项权限都是可选的。

- **辅助功能：** 用于按窗口显示任务按钮、还原最小化窗口、可靠地将窗口前置、从菜单关闭窗口，以及徽章。未授权时，每个应用只显示一个按钮。Ad-hoc 构建在每次重新编译后可能需要再次授权。
- **屏幕录制：** 用于实时预览缩略图和窗口标题。未授权时，预览会变成可点击的窗口标题列表。

## 限制

- 不会预留屏幕空间，因此最大化窗口可能会伸到任务栏下面。
- Vista 和 7 的 Aero 玻璃效果由代码绘制；Winstripe 11 使用的是 macOS 亚克力效果，而不是 Mica。
- 其他空间中的窗口如何激活或捕获，取决于 macOS 的处理方式。

## 许可

MIT © 2026 iBoysoft。Windows 是 Microsoft 的商标；本项目与 Microsoft 没有任何关联。
