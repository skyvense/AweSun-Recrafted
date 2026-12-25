# Install and troubleshoot

[Home](../README.md) · [简体中文](HELP.zh-CN.md)

## Install the host

Download your host package from [Releases](https://github.com/skyvense/AweSun-Recrafted/releases). Use the standard Sunlogin viewer on the device you connect from.

### macOS

Open the ARM64 DMG on a Mac with Apple silicon. Drag **AweSun Remote Host** into **Applications** and open it from there. In the app's **Settings**, use **Grant** for **Screen Recording** to share your screen and **Accessibility** to receive keyboard and mouse input. If macOS asks you to reopen the app after granting access, quit and open it again.

### Windows

Download the portable ZIP for your Windows version, extract it to a folder, and run `awesun-rust.exe`.

- **Windows 10/11 x64:** Use the x64 ZIP. Use **Get permissions** and approve the Windows prompt locally if you need to interact with applications running as administrator. Reconnect after the host restarts.
- **Windows 7 SP1:** Use the x64 or x86 ZIP matching the system architecture. The package uses static CRT and built-in GDI rendering, so it requires no VC/UCRT runtime, OpenGL, or Mesa. WebView2/SMS sign-in is unavailable; account password sign-in and existing-device verification remain available.
- **Windows XP x86:** Use the x86 ZIP. Software H.264 uses static x264. WebView2/SMS sign-in, audio, camera, hardware encoding, and secure desktop are unavailable.

### Linux

Download the package matching the distribution and CPU architecture. Linux packages require glibc 2.27 or newer.

**Debian / Ubuntu (DEB):** Open a terminal in the download directory and run the command matching the host's architecture.

```bash
sudo apt install ./awesun-host_0.1.38_amd64.deb
# For ARM64
sudo apt install ./awesun-host_0.1.38_arm64.deb
```

Use `dpkg --print-architecture` if you are unsure. APT resolves package dependencies, and the DEB configures the systemd service. Open **AweSun Remote Host** from the application menu to see the access code.

**Fedora / RHEL / CentOS (RPM):**

```bash
sudo dnf install ./awesun-host-0.1.38-1.x86_64.rpm
# For aarch64
sudo dnf install ./awesun-host-0.1.38-1.aarch64.rpm
```

**Arch Linux:**

```bash
sudo pacman -U ./awesun-host-0.1.38-1-x86_64.pkg.tar.zst
# For aarch64
sudo pacman -U ./awesun-host-0.1.38-1-aarch64.pkg.tar.zst
```

For GNOME Wayland capture, choose **Whole machine** in **Settings**, then use **Grant** under **Wayland screen sharing** to select the physical display and allow remote input. **DRM/KMS** uses an active display output. If there is no usable display and you need a separate application session, choose **Xvfb application**.

## Use Remote Workspace

In **Settings**, **Open Remote Workspace first** controls what the viewer sees after connecting. On the Workspace **Desktop** page, select a screen and click **Open desktop**, or double-click its thumbnail. Use **Control preview** to interact without leaving the page. Press **Esc** or click **Release control** to restore normal Workspace navigation. **Back to Workspace** returns to the Workspace from the remote desktop.

## Read connection diagnostics

Use **Remote History** in the host window to review a finished session. Use **Settings → Connection Log** to watch current activity. On Windows, **Open Log Folder** opens the log directory under AppData.

## Troubleshoot

| Symptom | What to check |
| --- | --- |
| The host shows as offline | Open **Settings → Connection Log** and check whether the host has registered. On Linux, check the service with `systemctl status awesun-host.service`. |
| The viewer connects with a blank screen | Check Screen Recording on macOS. On Linux, verify the selected display and capture mode. For GNOME Wayland, renew the display grant if necessary. |
| The picture is visible but input fails | Check Accessibility on macOS, the local permissions prompt on Windows, or remote input authorization on Wayland. |
| The app says “This access code is not associated with this PC.” | The host couldn't match its saved registration with a usable local network adapter. Check that an adapter is available. If you migrated the configuration, check before resetting it. A new registration can change the access code. |

To stop an active connection, use **Disconnect** in the host window. On service-based Linux installs, closing the window leaves the host online. Use `sudo systemctl stop awesun-host.service` to take it offline until the service starts again.

When reporting a problem, include the app version, operating system, architecture, viewer version, and steps to reproduce it. Remove access codes, passwords, and account information from logs and screenshots. [Report an issue](https://github.com/skyvense/AweSun-Recrafted/issues)
