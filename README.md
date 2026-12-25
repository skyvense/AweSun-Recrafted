# AweSun Remote Host

AweSun Remote Host is a remote desktop host for Windows, macOS, and Linux. **All three editions work with the standard Sunlogin (向日葵) viewer.**

[简体中文](README.zh-CN.md) · [Downloads](https://github.com/skyvense/AweSun-Recrafted/releases) · [Installation & troubleshooting](docs/HELP.md)

Once connected, open the remote desktop directly or start in **Workspace** to see your displays, open a running window, use a terminal, or check system activity.

![Workspace Task Manager showing CPU, memory, process count, and network charts](assets/screenshots/workspace-task-manager.png)

*Workspace Task Manager in a remote session. Screenshots have been redacted for publication.*

## Download and connect

| Host platform | Package | Get started |
| --- | --- | --- |
| Windows 10/11 x64 | Portable ZIP | Extract it and run `awesun-rust.exe`. |
| Windows 7 SP1 x64/x86 | Portable ZIP | Extract it and run `awesun-rust.exe`. Uses built-in GDI rendering; WebView2/SMS sign-in is unavailable. |
| Windows XP x86 | Portable ZIP | Extract it and run `awesun-rust.exe`. Software H.264 uses static x264; WebView2/SMS sign-in, audio, camera, hardware encoding, and secure desktop are unavailable. |
| macOS on Apple silicon | ARM64 DMG | Move the app to **Applications**, then grant Screen Recording and Accessibility. |
| Linux x86-64 or ARM64 | DEB, RPM, or Arch package | Install the matching architecture package; requires glibc 2.27 or newer. |

1. Download the package for the computer you want to control and open **AweSun Remote Host**.
2. On the controlling device, enter the host's **Access Code** in the standard Sunlogin viewer, or select the host from your device list if it is linked to your account.
3. Enter the access password when prompted, or ask someone at the host to approve the connection if local confirmation is required.

## Remote desktop

- **WebRTC and legacy TCP** support connections from different generations of the Sunlogin viewer. Use the keyboard and mouse, switch displays, or open a separate file transfer session when the connection type supports it.
- **Standard, grayscale, and true color** offer different image options. Windows selects AV1, H.265, or H.264 based on the viewer's capabilities and the host's hardware. Software H.264 is available as a fallback.
- **Frame rate follows the viewer's limit.** On Windows, when the frame rate is unlocked, the host sends more frames as the screen changes and refreshes roughly once a second while the desktop is idle. WebRTC adapts its send rate to network conditions.
- **Built-in Windows encoding** includes VP9. The built-in encoding path requires no separate FFmpeg installation.

![Host window showing an active remote desktop session and live video statistics](assets/screenshots/active-session.png)

*The active session card shows the codec, encoder, resolution, frame rate, bitrate, and round-trip latency.*

<details>
<summary>See expanded session details</summary>

![Expanded host session card showing the viewer platform, transport, and stream details](assets/screenshots/session-details.png)

</details>

## Remote Workspace

- **Display previews are on by default.** Select a display, then enable **Control preview** to interact with it in place. Double-click a thumbnail to open that display directly. With previews turned off, you can still select a screen by name.
- **Open windows** at the bottom of the Desktop page takes you to running application windows on supported desktops. Use the sidebar to switch pages while keeping the session open.
- **Terminal, Applications, and Task Manager** let you run commands in tabbed shells, launch available apps, and monitor CPU, memory, processes, and network traffic from the same session. **Camera** is available on Windows and checks permission against the current access method.
- **Starline** is a built-in space shooter you can open from the sidebar.

![Workspace showing a landscape display, a portrait display, and open windows on a Windows host](assets/screenshots/workspace-windows.png)

*The standard viewer connected to a Windows host. Workspace keeps both displays at their original positions and aspect ratios.*

<details>
<summary>More Workspace screenshots</summary>

**macOS · Multi-display layout and open windows**

![macOS Workspace with two displays and a row of open application windows](assets/screenshots/workspace-macos.png)

**Linux · Desktop preview**

![Linux Workspace preview showing an Ubuntu desktop with a 4K display](assets/screenshots/workspace-linux.png)

**Terminal · Multiple shell tabs**

![Workspace Terminal with two shell tabs](assets/screenshots/workspace-terminal.png)

**Applications · Launchers on Linux**

![Workspace Applications with browser, terminal, and text editor launchers](assets/screenshots/workspace-applications.png)

**Starline · Built-in space shooter**

![Starline showing the playfield, score, shields, and keyboard controls](assets/screenshots/workspace-starline.png)

</details>

## Connection and access management

- Connect with an **access code and access password**, or sign in with an account password or SMS code to link the host to your Sunlogin account. You can set a separate password for connections from the device list.
- When a request requires local approval, the person at the host can accept or decline it. The host shows when a session is active and can disconnect it locally.
- On Windows, the host window shows whether the service is starting, connected, or reconnecting. It can restart the service after an unexpected exit.

<details>
<summary>See host settings</summary>

![Host Settings showing Workspace switches, the account section, and Linux desktop modes](assets/screenshots/host-settings.png)

</details>

## Remote History and diagnostics

- Open **Remote History** in the lower-right corner of the host window to see each session's start and end times, duration, transport, and the device, operating system, and client version reported by the viewer.
- Each session records total inbound and outbound traffic and plots both at **10-second intervals**. You can also inspect mouse clicks, estimated pointer travel, frames sent, average frame rate, and video bitrate.
- Logs and history use the host's local time zone. On Windows, **Settings → Open Log Folder** opens the log directory under AppData. Previous logs and session history are imported the first time the new location is used.

![Remote History with inbound and outbound traffic charts and viewer details](assets/screenshots/remote-history.png)

*Select a session on the left to see its traffic and connection details on the right.*

<details>
<summary>See the live connection log</summary>

![Connection Log window showing timestamped streaming and connection events](assets/screenshots/connection-log.png)

</details>

For setup and troubleshooting, see the [installation guide](docs/HELP.md). When reporting an issue, include the host and viewer versions, your operating system, and sanitized logs. [Report an issue](https://github.com/skyvense/AweSun-Recrafted/issues)
