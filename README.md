# Velo

极速、沉浸式、100% 纯 Rust 编写的 macOS 原生照片与常规视频查看器。

像 Win11 之前的经典照片查看器一样顺手：双击任意图片秒开，左右键连贯翻阅同目录所有照片与常见视频（`.mp4` / `.mov` / `.m4v`），零白闪、低内存、多窗对比与程序坞切换顺滑流畅。

## 核心亮点

- **打开即连贯翻图**：自然排序扫描同目录，后台多线程预解码相邻图片，切图零白闪。
- **原生色彩与硬件解码**：直连 macOS `ImageIO`（HEIC / RAW / P3 / GIF 动图 / WebP / PNG / JPG）与 `AVFoundation`（`.mp4` / `.mov` / `.m4v` 切到默认暂停首帧，手动播放，播放中左右键快进/快退 5 秒）。
- **多窗对比与程序坞切换**：默认双击新文件错位开新窗（同文件自动前置去重），支持菜单栏切换单窗口模式；右键程序坞 Velo 图标或顶部「窗口」菜单即可切换已打开文件。
- **极致轻量化**：仅约 630 KB 原生二进制、仅链接 8 个纯核心系统框架，无网络、无遥测、无后台常驻。

## 安装方式（macOS 13+ / Apple Silicon）

### 方式一：Homebrew 安装（推荐，Homebrew 7+）

```bash
# 1. 添加 Tap 并按最小权限仅信任 velo
brew tap MistRipple/tap
brew trust --cask mistripple/tap/velo

# 2. 安装 Velo
brew install --cask MistRipple/tap/velo

# 3. 移除隔离标记（当前为免费本地签名，未购买 Apple 公证证书）
xattr -dr com.apple.quarantine /Applications/Velo.app
```

**升级：**
```bash
brew upgrade --cask velo && xattr -dr com.apple.quarantine /Applications/Velo.app
```

### 方式二：手动下载 DMG

前往 [Releases](https://github.com/MistRipple/velo-releases/releases/latest) 下载 `Velo-v*-arm64.dmg`，拖入「应用程序」后执行一次：
```bash
xattr -dr com.apple.quarantine /Applications/Velo.app
```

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
