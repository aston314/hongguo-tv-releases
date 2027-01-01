<p align="center">
  <img src="https://raw.githubusercontent.com/aston314/hongguo-tv/main/assets/branding/hongguo-icon-circle.svg" width="88" height="88" alt="红果短剧 TV">
</p>

<h1 align="center">红果短剧 TV</h1>

<p align="center">Android TV · webOS · macOS · Windows · Linux</p>

<p align="center">
  <a href="https://github.com/aston314/hongguo-tv-releases/releases/latest"><img src="https://img.shields.io/github/v/release/aston314/hongguo-tv-releases?filter=v*&amp;sort=semver&amp;display_name=tag&amp;label=%E6%9C%80%E6%96%B0%E6%AD%A3%E5%BC%8F%E7%89%88&amp;style=flat&amp;color=DB411E" alt="最新正式版"></a>
  <a href="https://github.com/aston314/hongguo-tv-releases/releases"><img src="https://img.shields.io/github/downloads/aston314/hongguo-tv-releases/total?label=%E5%8E%86%E5%8F%B2%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&amp;style=flat&amp;color=2E7D32" alt="所有历史 Release 发布附件累计下载次数"></a>
  <a href="https://github.com/aston314/hongguo-tv-releases/issues/new/choose"><img src="https://img.shields.io/badge/%E9%97%AE%E9%A2%98%E5%8F%8D%E9%A6%88-%E6%8F%90%E4%BA%A4%E5%BB%BA%E8%AE%AE-555?style=flat&amp;logo=github&amp;logoColor=white" alt="问题反馈 / 功能建议"></a>
</p>

此仓库提供各平台安装包、版本说明和校验文件。

## 当前版本

- [Android TV 最新正式版本](https://github.com/aston314/hongguo-tv-releases/releases/tag/v0.2.215)
- [LG webOS 测试版 `.ipk`](https://github.com/aston314/hongguo-tv-releases/releases/tag/webos-v0.2.215-test.27)
- [Linux x86_64 AppImage 测试版](https://github.com/aston314/hongguo-tv-releases/releases/tag/linux-v0.2.215-test.1)
- [桌面版下载（macOS / Windows）](https://github.com/aston314/hongguo-tv-releases/releases/tag/desktop-v0.2.215)

Android TV 和 webOS 的“找剧”支持收藏手机扫码页。手机与电视在同一局域网时，可以重复发送剧名。

本版 Android TV / webOS 新增非全屏中央播放与全屏快捷键，可在设置中切回经典方式；缩窄图标模式侧栏，并修复 Android 全屏返回桌面再进入后缓冲时的遥控确认键问题。桌面播放操作保持原样。

默认播放规则会自动更新，也可在“设置 → 播放保障”手动检查，无需重启应用。保留原有可选 JS 修复与原生兜底；繁体界面新增剧名、简介的本地转换。

## Android TV

标准版和 MPV 版最低支持 Android 6，Android 5.0/5.1 请使用兼容版；支持 ARM64、ARMv7 和 x86_64。首次安装或标准版播放正常时，选择标准版；标准版无法播放时再试 MPV 版。

| 版本 | 下载文件 | 播放方式 |
| --- | --- | --- |
| 标准版 | `hongguo-tv-0.2.215.apk` | 默认原生 Media3 优先，可手动选择 HTML5 优先；失败尝试另一方式 |
| MPV 版 | `hongguo-tv-mpv-0.2.215.apk` | MPV 自动解码，可手动选择软件解码 |
| Android 5 兼容版 | `hongguo-tv-android5-0.2.215.apk` | 默认 HTML5 播放，可在设置中选择原生播放器优先 |

三个 APK 支持同一组 Android ABI，使用独立包名，可以同时安装，但账号、历史和设置分别保存。

Android 5 兼容版适用 Android 5.0/5.1，保留 HTML5 优先及可选 Media3 的旧默认策略。已安装旧 Android 5 测试包的用户首次需手动覆盖安装，此后可使用独立在线更新；不承诺适配所有老电视固件与解码器。

## 桌面版

[桌面版 0.2.215](https://github.com/aston314/hongguo-tv-releases/releases/tag/desktop-v0.2.215) 提供 macOS 通用 ZIP 和 Windows x64 ZIP，并支持小窗播放，横竖屏自动适配，拖动缩放保持视频比例。本版自动清晰度优先 1080P（无合适档位时回退），保留手动清晰度选择。macOS 需要 11 或更高版本；Windows 需要 Microsoft Edge WebView2 Runtime，默认播放 HEVC 依赖系统 HEVC Video Extensions；如仍无法播放，可在“设置 → 播放解码”选择“CPU 软解（WASM）”，下次播放或切集生效。软解支持 HEVC/H.264，不支持 ByteVC2，流畅度取决于 CPU，倍速暂时会改变音调。

## webOS

[webOS 0.2.215 测试版](https://github.com/aston314/hongguo-tv-releases/releases/tag/webos-v0.2.215-test.27) 需要 LG Developer Mode 和 webOS 开发工具安装。它是同一应用版本的独立测试构建，新增实验性单播放器连续播放及预下载选项，保留 HTML5 安全回退，属于测试版渠道。

## Linux

[Linux x86_64 AppImage 0.2.215 测试版](https://github.com/aston314/hongguo-tv-releases/releases/tag/linux-v0.2.215-test.1) 依赖系统 WebKitGTK、GTK 3、GStreamer 及 HEVC/AAC 解码插件。下载后为文件增加执行权限，再运行 AppImage。

## 更新与反馈

Android 标准版使用 `update.json`，MPV 版使用 `update-mpv.json`，Android 5 兼容版使用 `update-android5.json`。普通用户只需下载 APK；更新清单和校验文件用于应用内更新或核对文件完整性。

播放异常请附设备型号、Android/webOS/桌面系统版本、使用的安装包，以及应用内“播放诊断”截图。Windows 请注明使用默认播放还是 CPU 软解，并附清晰度和 CPU 型号。
