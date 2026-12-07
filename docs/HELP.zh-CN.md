# 安装和故障排查

[首页](../README.zh-CN.md) · [English](HELP.md)

## 安装被控端

从[发布页](https://github.com/skyvense/AweSun-Recrafted/releases)下载对应安装包。发起连接的设备使用标准版向日葵主控。

### macOS

在 Apple 芯片 Mac 上打开 ARM64 DMG，把 **AweSun Remote Host** 拖进 **应用程序**后打开。在应用的 **Settings** 里，点击 **Screen Recording** 对应的 **Grant** 授权共享屏幕，点击 **Accessibility** 对应的 **Grant** 授权接收键鼠输入。如果 macOS 提示重新打开应用，请按提示退出再打开。

### Windows

把 x64 ZIP 解压到一个文件夹，然后运行 `awesun-rust.exe`。如果需要操作以管理员身份运行的程序，请在被控电脑上点 **Get permissions**，并通过 Windows 本地确认。被控端重启后重新连接。

### Debian 系 Linux

在下载目录打开终端，运行与被控电脑架构对应的命令。

```bash
sudo apt install ./awesun-host_0.1.6_amd64.deb
# ARM64 使用这一条
sudo apt install ./awesun-host_0.1.6_arm64.deb
```

可以用 `dpkg --print-architecture` 查询系统架构。APT 会安装依赖，DEB 会配置 systemd 服务。安装后从应用菜单打开 **AweSun Remote Host** 查看访问码。

在 GNOME Wayland 上，进入 **Settings** 选择 **Whole machine**。在 **Wayland screen sharing** 点 **Grant**，选择物理屏并授权远程输入。**DRM/KMS** 使用当前有输出的显示器。如果没有可用的显示器，需要一个独立的应用会话，可以选 **Xvfb application**。

## 使用 Remote Workspace

**Settings** 里的 **Open Remote Workspace first** 决定连接后是否先进入工作台。在工作台的 **Desktop** 页面选中屏幕后点击 **Open desktop**，也可以双击缩略图直接打开。用 **Control preview** 可以留在当前页面操作屏幕，按 **Esc** 或点击 **Release control** 恢复工作台操作。通过 **Back to Workspace** 可以从远程桌面返回工作台。

## 查看连接诊断

在被控主界面打开 **Remote History** 回看已经结束的会话，通过 **Settings → Connection Log** 查看正在发生的连接事件。Windows 的 **Open Log Folder** 可以打开 AppData 下的日志目录。

## 故障排查

| 现象 | 检查方法 |
| --- | --- |
| 被控端显示离线 | 在 **Settings → Connection Log** 检查被控端是否注册上线。Linux 可运行 `systemctl status awesun-host.service` 查看服务状态。 |
| 主控已连接但没有画面 | macOS 检查屏幕录制权限。Linux 检查选中的显示器和采集模式。GNOME Wayland 必要时重新授予物理屏权限。 |
| 有画面但键鼠无法操作 | macOS 检查辅助功能权限，Windows 检查是否完成本地权限确认，Wayland 检查是否允许远程输入。 |
| 提示 “This access code is not associated with this PC.” | 被控端无法将保存的注册身份匹配到可用的本机网卡。先检查网卡是否可用。如果迁移过配置，重置前请先确认，重新注册可能改变访问码。 |

点击主界面里的 **Disconnect** 可以结束当前远控。Linux 通过 DEB 安装服务后，关闭界面仍会保持在线。需要暂时下线时，运行 `sudo systemctl stop awesun-host.service`。

反馈问题时，请附上被控端版本、系统、架构、主控版本和复现步骤。分享日志或截图前请移除访问码、密码和账号信息。 [反馈问题](https://github.com/skyvense/AweSun-Recrafted/issues)
