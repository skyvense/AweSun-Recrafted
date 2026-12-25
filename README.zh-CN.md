# AweSun Remote Host

AweSun Remote Host 是一款支持 Windows、macOS 和 Linux 的远程被控端。**三个平台的被控端均可通过标准版向日葵主控连接。**

[English](README.md) · [下载](https://github.com/skyvense/AweSun-Recrafted/releases) · [安装与故障排查](docs/HELP.zh-CN.md)

连接后可以直接控制远程桌面，也可以先进入 **Workspace 远程工作台**，查看各块屏幕、打开正在运行的窗口，或使用终端和任务管理器。

![任务管理器显示 CPU、内存、进程数与网络流量曲线](assets/screenshots/workspace-task-manager.png)

*远控会话中的工作台任务管理器。文档截图均已脱敏。*

## 下载并连接

| 被控平台 | 安装包 | 上手方式 |
| --- | --- | --- |
| Windows 10/11 x64 | 免安装 ZIP | 解压后运行 `awesun-rust.exe`。 |
| Windows 7 SP1 x64/x86 | 免安装 ZIP | 解压后运行 `awesun-rust.exe`。使用内置 GDI 渲染，不提供 WebView2/SMS 登录。 |
| Windows XP x86 | 免安装 ZIP | 解压后运行 `awesun-rust.exe`。软件 H.264 使用静态 x264，不提供 WebView2/SMS 登录、音频、摄像头、硬件编码和安全桌面。 |
| Apple 芯片 Mac | ARM64 DMG | 把应用拖入**应用程序**，然后授予屏幕录制和辅助功能权限。 |
| Linux x86-64 或 ARM64 | DEB、RPM 或 Arch 安装包 | 安装对应架构的包，需要 glibc 2.27 及以上。 |

1. 为需要远控的电脑下载对应安装包，打开 **AweSun Remote Host**。
2. 在发起远控的设备上打开标准版向日葵主控，输入被控端的**快码（访问码）**。如果已绑定账号，也可以从设备列表选择主机。
3. 按主控提示输入访问密码，或在需要本机确认时，请被控电脑前的人同意连接。

## 远程桌面

- **WebRTC 和传统 TCP** 兼容不同版本的向日葵主控。远控时可以使用键盘和鼠标，也可以切换显示器。支持的连接方式还可以单独发起文件传输。
- **普通画质、黑白和真彩** 提供不同的画质选择。Windows 根据主控能力和本机硬件选择 AV1、H.265 或 H.264，硬编不可用时可回退到软件 H.264。
- **遵循主控设置的帧率上限。** Windows 未锁帧时，有画面更新才提高帧率，桌面静止时约每秒刷新一帧。WebRTC 会根据网络状态调整发送速率。
- **Windows 内置编码。** 打包版本内置 VP9，使用内置编码时无需另装 FFmpeg。

![被控主界面上的远控会话和实时视频数据](assets/screenshots/active-session.png)

*会话卡片实时显示编码格式、编码器、分辨率、帧率、码率和往返延时。*

<details>
<summary>查看展开后的连接详情</summary>

![展开的连接详情卡片显示主控系统、传输方式和视频数据](assets/screenshots/session-details.png)

</details>

## Workspace 远程工作台

- **多屏预览默认开启。** 每块屏幕保留自己的位置和宽高比。选中屏幕并打开 **Control preview** 后，可以在预览里操作。双击缩略图可直接打开对应显示器。关闭预览后，仍可通过显示器名称选择屏幕。
- **Open windows** 位于桌面页底部，在支持窗口切换的桌面上可直接打开正在运行的窗口。用左侧菜单切换功能，右侧显示对应页面。
- **终端、应用列表和任务管理器** 都在同一个会话里。终端可打开多个标签页，应用列表可启动当前平台可用的应用，任务管理器可以查看 CPU、内存、进程和网络流量。Windows 还支持**摄像头预览**，按当前访问方式验证权限。
- **Starline** 是工作台内置的太空射击小游戏，可从侧栏打开。

![标准版向日葵主控连接到 Windows 被控端，工作台显示横屏、竖屏和已打开的窗口](assets/screenshots/workspace-windows.png)

*通过标准版向日葵主控连接 Windows 被控端。工作台按原来的位置和宽高比排列两块屏幕。*

<details>
<summary>查看更多工作台截图</summary>

**macOS · 多屏布局与活动窗口**

![macOS 工作台中的两块显示器和底部活动窗口列表](assets/screenshots/workspace-macos.png)

**Linux · 桌面预览**

![Linux 工作台预览一块 4K Ubuntu 桌面](assets/screenshots/workspace-linux.png)

**终端 · 多个 Shell 标签页**

![工作台终端的两个 Shell 标签页](assets/screenshots/workspace-terminal.png)

**应用列表 · Linux 上的应用入口**

![Linux 工作台里的浏览器、终端和文字编辑器入口](assets/screenshots/workspace-applications.png)

**Starline · 内置太空射击游戏**

![Starline 游戏画面，包括分数、护盾与键盘操作](assets/screenshots/workspace-starline.png)

</details>

## 连接与访问管理

- 支持**快码与访问密码**。也可以使用账号密码或短信验证码登录并绑定主机，再为设备列表访问设置独立密码。
- 需要确认的远控请求，可以在被控电脑上同意或拒绝。会话进行中会显示提示，也可以从本机断开。
- Windows 主界面显示服务启动、连接和重连状态，服务异常退出后可自动恢复。

<details>
<summary>查看被控端设置</summary>

![被控端设置中的工作台开关、账号区域和 Linux 桌面模式](assets/screenshots/host-settings.png)

</details>

## 远控历史与诊断

- 点击主界面右下角的 **Remote History**，可查看每次连接的起止时间、时长、传输方式，以及主控上报的设备、系统和客户端版本。
- 会话记录入站和出站总流量，并以 **10 秒**为间隔绘制曲线。还可以查看鼠标点击次数、估算移动距离、发送帧数、平均帧率和视频码率。
- 日志和历史按被控电脑的本机时区显示。Windows 可从 **Settings → Open Log Folder** 打开 AppData 下的日志目录，首次使用新目录时会导入旧日志和历史记录。

![远控历史中的入站和出站流量曲线与主控信息](assets/screenshots/remote-history.png)

*在左侧选中会话，即可在右侧查看流量曲线和连接信息。*

<details>
<summary>查看实时连接日志</summary>

![连接日志窗口显示带时间戳的推流和连接事件](assets/screenshots/connection-log.png)

</details>

安装和排障请参阅[使用帮助](docs/HELP.zh-CN.md)。反馈问题时，请附上主被控版本、操作系统和脱敏日志。 [反馈问题](https://github.com/skyvense/AweSun-Recrafted/issues)
