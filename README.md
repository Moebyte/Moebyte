<div align="center">

<img src="assets/moebyte-m.svg" width="80" alt="Moebyte">

# Moebyte · 萌佰特

**轻量、原生的 Windows 桌面工具** —— Rust + Win32 + Tauri v2，MIT 开源

Lightweight, native Windows desktop tools — Rust + Win32 + Tauri v2.

短链 [lib.cx/mb](https://lib.cx/mb) · 本页是 Moebyte 在 GitHub 上的项目索引

</div>

## 桌面应用

四个应用出自同一套**单文件双进程**架构：常驻后台的只是纯 Win32 守护进程，打开面板时才拉起 Tauri 界面，关掉就全部释放——**空闲时零 WebView2 内存**。均面向 Windows 10 / 11（x64），提供安装版与绿色便携版。

- [<img src="assets/flowbar.png" width="32" alt="">](https://github.com/Moebyte/FlowBar) **[FlowBar](https://github.com/Moebyte/FlowBar)** · 任务栏系统与网络监控<br>
  嵌在任务栏的网速、CPU、内存、磁盘读写、GPU 占用与温度监控，带历史流量统计；可一键迁移 TrafficMonitor 配置。<br>
  [![最新版](https://img.shields.io/github/v/release/Moebyte/FlowBar?style=flat-square&color=2459da&label=%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/Moebyte/FlowBar/releases/latest)

- [<img src="assets/moeflyout.png" width="32" alt="">](https://github.com/Moebyte/MoeFlyout) **[MoeFlyout](https://github.com/Moebyte/MoeFlyout)** · Fluent 2 系统弹窗<br>
  音量、锁定键、麦克风静音、屏幕亮度弹窗；接管音量键，右键即可切换输出设备。<br>
  [![最新版](https://img.shields.io/github/v/release/Moebyte/MoeFlyout?style=flat-square&color=2459da&label=%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/Moebyte/MoeFlyout/releases/latest)

- [<img src="assets/rustsearch.png" width="32" alt="">](https://github.com/Moebyte/RustSearch) **[RustSearch](https://github.com/Moebyte/RustSearch)** · 全盘搜索与启动器<br>
  直接读 NTFS MFT + USN Journal，双击 `Ctrl` 毫秒级搜全盘；附带增强的文件打开/保存对话框和终端 `Ctrl+G`。<br>
  [![最新版](https://img.shields.io/github/v/release/Moebyte/RustSearch?style=flat-square&color=2459da&label=%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/Moebyte/RustSearch/releases/latest)

- [<img src="assets/moeclone.png" width="32" alt="">](https://github.com/Moebyte/MoeClone) **[MoeClone](https://github.com/Moebyte/MoeClone)** · 云盘挂载为本地磁盘<br>
  rclone 内核，70+ 协议，零知识透明加密盘与四向定时同步；Mountain Duck / RaiDrive 的免费替代。<br>
  [![最新版](https://img.shields.io/github/v/release/Moebyte/MoeClone?style=flat-square&color=2459da&label=%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/Moebyte/MoeClone/releases/latest)

## 文字冒险游戏

浏览器里打开就能玩。

- **[雾锁迷踪](https://github.com/Moebyte/mist-locked-trail)** · Mist-Locked Trail<br>
  1948 年深秋的上海法租界，一桩女学生失踪案：分支选择、线索举证、人物信任，11 个结局。<br>
  [在线游玩](https://moebyte.github.io/mist-locked-trail/)

- **[无尽雪夜](https://github.com/Moebyte/endless-snowy-night)** · Endless Snow Night<br>
  十二个陌生人被困在暴风雪中的落雁山庄，七日一轮回——只有陈默记得一切。Twine 2 + SugarCube 2。<br>
  [在线游玩](https://moebyte.github.io/endless-snowy-night/)

## 脚本与小工具

早期的小项目，按需更新。

- **[VPS-Scripts](https://github.com/Moebyte/VPS-Scripts)** —— 各类 VPS 脚本（仅适用于 Debian）：网络重装、DNS 配置、BBR、镜像源、Docker 等。
- **[QQ-Web-Redirect](https://github.com/Moebyte/QQ-Web-Redirect)** —— 解决 QQ 内页面跳转问题。

---

<div align="center"><sub>桌面应用均以 <a href="https://opensource.org/license/mit">MIT</a> 协议开源 · © 2026 Moebyte</sub></div>
