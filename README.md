# Velo

极速、沉浸式、100% 纯 Rust 编写的 macOS 原生照片与常规视频查看器。

像 Win11 之前的经典照片查看器一样顺手：双击任意图片秒开，左右键连贯翻阅同目录所有照片与常见视频（`.mp4` / `.mov` / `.m4v`），零白闪、低内存、多窗对比与程序坞切换顺滑流畅。

![Velo 沉浸式照片浏览与悬浮磨砂 HUD](screenshots/01-photo-viewer.jpg)

## 核心亮点

- **打开即连贯翻图**：自然排序扫描同目录，后台多线程预解码相邻图片，切图零白闪。
- **原生色彩与硬件解码**：直连 macOS `ImageIO`（HEIC / RAW / P3 / GIF 动图 / WebP / PNG / JPG）与 `AVFoundation`（`.mp4` / `.mov` / `.m4v` 切到默认暂停首帧，手动播放，播放中左右键快进/快退 5 秒）。
- **多窗对比与程序坞切换**：默认双击新文件错位开新窗（同文件自动前置去重），支持菜单栏切换单窗口模式；右键程序坞 Velo 图标或顶部「窗口」菜单即可切换已打开文件。
- **极致轻量化与原生自动更新**：零遥测、默认不后台联网；菜单栏支持 **「检查更新…」**（及可选每周检查），内置 Ed25519 签名与 SHA-256 双重校验，支持应用内一键原子升级并自动重启（自动识别 Homebrew / DMG 安装来源）。

## 界面预览

### 照片与常见视频一站式预览

在同一文件夹内左右翻阅照片与 `.mp4` / `.mov` / `.m4v` 视频，无需来回切换 QuickTime。切到视频时默认停在首帧不打扰，点击中央磨砂播放键或按 `Space` 即可硬解播放，播放中支持左右键 `±5 秒` 快进快退。

![Velo 原生视频预览](screenshots/02-video-preview.jpg)

### 多窗并行对比与像素级缩放检视

支持同时打开多个错位窗口并排对比不同照片（共享进程级解码缓存池，低内存占用），通过 `Control + 滚轮` 或触控板双指捏合自由无级缩放，并支持双击在「适应窗口」与「100% 原图」之间快速切换。

![Velo 多窗并行对比与缩放检视](screenshots/03-multi-window.jpg)

### 极致轻量，拖入即看

启动即呈现简洁原生暗色欢迎卡片，支持直接拖入图片、视频或整个文件夹，也可作为系统默认看图工具，在访达双击秒开。

![Velo 极简欢迎页](screenshots/04-welcome-lightweight.jpg)

## 安装与升级

**macOS 13 及以上 · Apple Silicon 和 Intel**

[下载 Velo 0.1.10 通用安装包](https://github.com/MistRipple/velo-releases/releases/download/v0.1.10/Velo-v0.1.10-universal.dmg) · [版本说明与校验和](https://github.com/MistRipple/velo-releases/releases/tag/v0.1.10) · [查看最新版](https://github.com/MistRipple/velo-releases/releases/latest)

两种芯片共用一个 Universal 2 安装包，macOS 会自动选择原生版本。打开 DMG，将 `Velo.app` 拖入「应用程序」。从旧版 arm64 安装包首次升级时，请先退出应用，再使用新版 DMG 或 Homebrew。此版本使用 MistRipple 自签名，未经 Apple 公证。macOS 可能限制首次启动。

**使用 Homebrew 安装**

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/velo
brew install --cask mistripple/tap/velo
```

升级用 `brew upgrade --cask mistripple/tap/velo`，卸载用 `brew uninstall --cask mistripple/tap/velo`。

## 常用快捷键

| 操作 | 快捷键 / 手势 |
| :--- | :--- |
| 上一张 / 下一张 | `←` / `→`（照片或视频暂停时）、`⌘←` / `⌘→`、`PageUp` / `PageDown` |
| 放大 / 缩小 | `Control + 滚轮`、触控板双指捏合、`+` / `-`、`↑` / `↓` |
| 适应窗口 / 100% 原图 | `0` 或 `Space`（照片） / `1` / 双击画面切换 |
| 播放 / 暂停（视频） | `Space` 或点击中央播放按钮 |
| 快退 / 快进 5 秒（视频播放中） | `←` / `→` |
| 静音 / 旋转 / 移到废纸篓 | `M` / `R`（`⇧R`） / `Delete` |
| 新建窗口 / 切换窗口策略 | `⌘N` / 顶部菜单栏 `Velo → 打开文件时新建窗口` |
| 复制图片 / 路径 / 访达定位 | `⌘C` / `⌘⇧C` / `⌘R` |
| 全屏 / 退出 | `F` / `Esc` |

## 问题反馈与建议

欢迎直接在本仓库提交 [Issue](https://github.com/MistRipple/velo-releases/issues/new/choose) 反馈 Bug 或提出体验建议！

---

## English

Open a photo or video, browse nearby files with the arrow keys and compare images in separate windows.

### Installation

[Download Velo 0.1.10 for macOS](https://github.com/MistRipple/velo-releases/releases/download/v0.1.10/Velo-v0.1.10-universal.dmg) · [Release notes and checksums](https://github.com/MistRipple/velo-releases/releases/tag/v0.1.10) · [Latest release](https://github.com/MistRipple/velo-releases/releases/latest)

The Universal 2 DMG runs natively on Apple Silicon and Intel Macs with macOS 13 or later. Open the disk image and drag `Velo.app` to Applications. To upgrade from the arm64-only version, quit the app and use the new DMG or Homebrew. This release is self-signed by MistRipple and has not been notarized by Apple. macOS may restrict first launch.

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/velo
brew install --cask mistripple/tap/velo
```

To upgrade, run `brew upgrade --cask mistripple/tap/velo`. To uninstall, run `brew uninstall --cask mistripple/tap/velo`.
