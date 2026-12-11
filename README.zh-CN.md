[English](README.md) | **中文**

# News Clipper

把 Apple News 里正在看的文章导出为 PDF、Markdown 或纯文本：只保留标题、正文和插图，去掉推广、相关文章链接和版权声明。它是一个菜单栏小工具，按 ⌃⌥S 导出。

这个仓库只放安装包和更新清单，不含源代码。

## 系统要求

- Apple 芯片（M 系列）的 Mac
- macOS 14 Sonoma 或更高版本

## 安装

1. 下载最新版安装包：[NewsClipper.dmg](https://github.com/jeffchuwa/news-clipper/releases/latest/download/NewsClipper.dmg)
2. 打开 DMG，把 **News Clipper** 拖进"应用程序"（Applications）。
3. 从"应用程序"里打开 News Clipper。macOS 会问一次是否打开从网上下载的 App，点"打开"（Open）。这个 App 用 Developer ID 签名，并经过 Apple 公证。
4. 在"系统设置 › 隐私与安全性"（System Settings › Privacy & Security）里授予两项权限：
   - **辅助功能**（Accessibility）：读取 News 窗口里的文章。
   - **完全磁盘访问**（Full Disk Access）：读取 News 缓存里的文章结构和插图。点 **+**，选"应用程序 › News Clipper"。
5. 从菜单栏图标退出 News Clipper，再重新打开。菜单里没有 ⚠︎ 提示，就说明设置好了。

## 使用

在 Apple News 里打开一篇文章，按 **⌃⌥S**，或在菜单栏图标里选"导出 News 当前文章"（Export Current News Article）。文件按年份分文件夹保存。

在菜单栏图标里还可以设置：

- **导出格式**：PDF、Markdown 或纯文本
- **存放位置**：导出文件保存在哪里
- **Language / 语言**：中文或英文。默认跟随 Mac 的系统语言。

## 更新

News Clipper 每天自动检查一次更新，也可以在菜单栏图标里点"检查更新…"（Check for Updates…）。有新版本时点"安装更新"（Install Update），下载、校验、安装和重启都会自动完成。

## 隐私

文章的读取和保存都在你的 Mac 上完成。News Clipper 唯一的联网行为，是每天到 GitHub 检查一次更新。
