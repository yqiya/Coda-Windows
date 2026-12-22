<p align="center">
  <img src="docs/assets/icon.png" width="104" alt="Coda">
</p>

<h1 align="center">Coda for Windows</h1>

<p align="center"><strong>把 Coda 的逐字歌词、流光封面和插件体验带到 Windows 桌面。</strong></p>
<p align="center">
  <a href="https://github.com/Wow-CaiCai/Coda">上游项目</a> ·
  <a href="PluginSDK/README.md">插件 SDK</a> ·
  <a href="https://github.com/yqiya/Coda-Windows/releases">版本发布</a>
</p>

> [!NOTE]
> **非官方移植 · 方案与技术验证阶段**<br>
> 目前没有可下载的 Windows 客户端，仓库中的 Swift 工程面向 Apple 平台。首个 Windows 测试版会在本仓库的 Releases 发布。

## 想在 Windows 上实现的体验

**专心听歌时，让歌词站到前面。** 展开播放页，背景随专辑封面变色，逐字歌词跟随音乐滚动。回到工作窗口后，可以只保留两行桌面歌词，用键盘控制播放。

**从本地音乐开始，按需安装插件。** 不装插件也能打开本地歌曲、整理队列、恢复上次的播放位置。在线搜索、歌单和音质选项由兼容的第三方插件提供，客户端不内置音乐平台。

**像 Windows 应用一样操作。** 计划支持系统媒体键、托盘、全局快捷键和音频输出设备切换，适配不同屏幕的缩放比例。

## 移植进度

| 阶段 | 目标 | 状态 |
| --- | --- | --- |
| 源码与协议梳理 | 核对插件接口，用模拟数据验证上游示例的行为 | 已完成首轮离线验证 |
| Windows 播放验证 | 不改动示例插件，完成搜索、试听、切歌和断点恢复 | 下一步 |
| 桌面客户端 | 音乐库、沉浸播放页、逐字歌词、动态背景与系统集成 | 计划中 |
| 测试版发布 | 在干净的 Windows 10 / 11 x64 环境验证安装与播放 | 计划中 |

示例插件的离线验证不代表 Windows 已经能播放音乐，也不代表第三方插件已兼容。第一版不包含 iCloud、CarPlay 或 AutoMix 智能混音。

## 项目来源

本项目由 [yqiya](https://github.com/yqiya) 独立维护，基于 [Wow-CaiCai/Coda](https://github.com/Wow-CaiCai/Coda) 移植。感谢原作者和所有上游贡献者。

`windows` 是 Windows 移植分支，`main` 保留[上游原版说明](https://github.com/yqiya/Coda-Windows/blob/main/README.md)。如需 Mac、iPhone 或 iPad 版本，请前往[原项目](https://github.com/Wow-CaiCai/Coda)。

沿用 [AGPL-3.0-or-later](LICENSE)。部分文件保留原有许可证，详见[第三方声明](ThirdPartyNotices/README.md)及文件头的 SPDX 标识。
