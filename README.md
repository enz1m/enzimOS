<p align="center">
  <a href="https://enzim.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img src="assets/logo-light.png" alt="enzimOS" width="420">
    </picture>
  </a>
</p>

<p align="center">
  <b>An Arch-based Linux desktop with its own Rust UI framework, native apps and on-device AI.</b>
</p>

<p align="center">
  <a href="https://enzim.dev"><img alt="Website" src="https://img.shields.io/badge/website-enzim.dev-1f2328?style=flat-square"></a>
  <a href="https://enzim.dev/download"><img alt="Download" src="https://img.shields.io/badge/download-ISO-2563eb?style=flat-square"></a>
  <a href="https://enzim.dev/docs"><img alt="Docs" src="https://img.shields.io/badge/docs-enzim.dev%2Fdocs-1f2328?style=flat-square"></a>
  <a href="https://forum.enzim.dev"><img alt="Forum" src="https://img.shields.io/badge/community-Forum-22639c?style=flat-square&logo=discourse&logoColor=white"></a>
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-d97706?style=flat-square">
</p>

<p align="center">
  <img src="assets/screenshots/desktop-islands.webp" alt="The enzimOS desktop in the Islands layout, with Messages, Music and Calendar open" width="100%">
</p>

## About

enzimOS is a Linux desktop on a rolling Arch Linux base. The shell, Settings and core apps are built together on one Rust UI framework, [enzUI](https://github.com/enz1m/enzui), so the parts of the desktop know about each other: apps report what they're doing to the shell, share one on-device AI service, and follow the same permissions, theme and shortcuts.

> [!NOTE]
> enzimOS is in **beta**. Back up your files before [installing](https://enzim.dev/docs/os/installing). Read the [current release notes and known issues](https://enzim.dev/download#release-notes).

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="assets/screenshots/open-apps.webp" alt="Opening Photos, Files and Maps from Search while the windows arrange themselves"><br><sub><b>Tiling</b> · windows make room for each other as apps open</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="assets/screenshots/desktop-frame.webp" alt="Frame layout with Text and Terminal side by side"><br><sub><b>Frame layout</b> · Text and Terminal side by side</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/assistant.webp" alt="Assistant answering with a packing list beside Messages, Music and Calendar"><br><sub><b>Assistant</b> · answers with a model on your computer</sub></td>
    <td width="50%"><img src="assets/screenshots/colours-harbour.webp" alt="Photos and Files in deep green colours over sailing boats"><br><sub><b>Your colours</b> · one colour for the shell and every app</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/colours-lavender.webp" alt="Mail and Reader in lavender colours over a lake"><br><sub><b>Mail and Reader</b> · lavender colours</sub></td>
    <td width="50%"><img src="assets/screenshots/colours-rosewood.webp" alt="Music and Calculator in light rosewood colours"><br><sub><b>Music and Calculator</b> · light rosewood colours</sub></td>
  </tr>
</table>

More on [enzim.dev/desktop](https://enzim.dev/desktop) and [enzim.dev/apps](https://enzim.dev/apps).

## Features

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/features/apps.webp" alt="" width="100%"><br><b>Built as one desktop</b><br>The shell, Settings and apps share one framework, so controls, dialogs, keyboard navigation and accessibility work the same everywhere.</td>
    <td width="50%" valign="top"><img src="assets/features/control-center.webp" alt="" width="100%"><br><b>Apps and the shell work together</b><br>Copies, downloads and transfers show their progress in the shell. Apps running in the background are listed, so you can stop them, and a notification opens the right place in the app or in Settings.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/features/ai.webp" alt="" width="100%"><br><b>AI that apps can use</b><br>One on-device AI service is shared by the whole desktop: Writing Tools in text fields, dictation in supported text fields (<kbd>Super</kbd>+<kbd>H</kbd>), and an Assistant that suggests actions and uses your apps according to the permissions you grant. Cloud models are optional, and local requests never fall back to them.</td>
    <td width="50%" valign="top"><img src="assets/features/layouts.webp" alt="" width="100%"><br><b>Islands or Frame</b><br>Floating panels, or a bar, sidebar and dock joined into one frame. Each desktop can tile or float, and one accent colour carries across the shell and every app, in light and dark.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/features/permissions.webp" alt="" width="100%"><br><b>Permissions you can see</b><br>Store shows the access a Flatpak asks for before it installs, and you can turn items off first. Settings changes them per app later, and an update that wants more access waits for you.</td>
    <td width="50%" valign="top"><img src="assets/features/restore.webp" alt="" width="100%"><br><b>Updates you can undo</b><br>Updates install live from signed repositories, and system snapshots let you restore an earlier state. Home folder snapshots, encrypted backups and a separate recovery system cover the rest.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/features/phone-link.webp" alt="" width="100%"><br><b>Your phone on the desktop</b><br>Pair an Android phone to share files and clipboard text, see its notifications and control media. Open a desktop app on the phone, or stream the whole desktop.</td>
    <td width="50%" valign="top"><img src="assets/features/encryption.webp" alt="" width="100%"><br><b>Encrypted, with quick sign-in</b><br>Disk encryption is on by default, and Secure Boot installs can unlock it with the TPM. Supported fingerprint readers and infrared cameras can unlock the screen and sign you in; admin prompts always ask for your password.</td>
  </tr>
</table>

The [desktop ISO](https://enzim.dev/download) needs an x86-64 PC with UEFI and at least 4 GiB of RAM. Allow 40 GB of disk space. See the [installation guide](https://enzim.dev/docs/os/installing) for USB and Secure Boot instructions. The firewall is off by default; you can turn it on in Settings.

Drivers your hardware needs, such as a fingerprint reader or Wi-Fi chip, are offered in Settings. You can also add the desktop to an existing Arch Linux install with [enzimos-arch](https://github.com/enz1m/enzimos-arch).

## Apps

Files and Settings share a scan dialog. Mail and Calendar can work together through Assistant. Each app has its own repository.

On another x86-64 Linux desktop with Flatpak, you can try the apps without installing enzimOS. For example, to install Files:

```sh
flatpak remote-add --user --if-not-exists enzimos https://flatpak.enzim.dev/enzimos.flatpakrepo
flatpak install --user enzimos dev.enzim.Files
```

See the [app list and launcher troubleshooting](https://enzim.dev/docs/apps#install-with-flatpak). Store ships as a native enzimOS package. Some features, including scanning, need enzimOS services.

<table>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/enzim-browser"><img src="assets/icons/browser.png" width="56" alt=""><br><b>Browser</b></a><br><sub>Web browser on WPE WebKit</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/files"><img src="assets/icons/files.png" width="56" alt=""><br><b>Files</b></a><br><sub>Folders, drives and remote places</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/mail"><img src="assets/icons/mail.png" width="56" alt=""><br><b>Mail</b></a><br><sub>IMAP and SMTP mail</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/messages"><img src="assets/icons/messages.png" width="56" alt=""><br><b>Messages</b></a><br><sub>Signal, Matrix and WhatsApp</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/music"><img src="assets/icons/music.png" width="56" alt=""><br><b>Music</b></a><br><sub>Music, podcasts, radio and Spotify</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/photos"><img src="assets/icons/photos.png" width="56" alt=""><br><b>Photos</b></a><br><sub>Photo library and reversible editor</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/video"><img src="assets/icons/video.png" width="56" alt=""><br><b>Video</b></a><br><sub>Videos, Plex, Jellyfin and Emby</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/reader"><img src="assets/icons/reader.png" width="56" alt=""><br><b>Reader</b></a><br><sub>PDF, EPUB and CBZ</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/calendar"><img src="assets/icons/calendar.png" width="56" alt=""><br><b>Calendar</b></a><br><sub>Events and background reminders</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/terminal"><img src="assets/icons/terminal.png" width="56" alt=""><br><b>Terminal</b></a><br><sub>Local shells and SSH</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/text"><img src="assets/icons/text.png" width="56" alt=""><br><b>Text</b></a><br><sub>Text and code editor</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/store"><img src="assets/icons/store.png" width="56" alt=""><br><b>Store</b></a><br><sub>Flatpak app store</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/task-manager"><img src="assets/icons/taskmanager.png" width="56" alt=""><br><b>Task Manager</b></a><br><sub>Processes, services and performance</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/calculator"><img src="assets/icons/calculator.png" width="56" alt=""><br><b>Calculator</b></a><br><sub>Scientific, units and history</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/remote"><img src="assets/icons/remote.png" width="56" alt=""><br><b>Remote</b></a><br><sub>VNC, RDP, SPICE, RustDesk, Moonlight</sub></td>
  </tr>
</table>

## Parts

Each part lives in its own repository. Open one to read more, build it or file an issue.

### OS and desktop

| Repository | What it is |
|:---|:---|
| [enzimos-shell](https://github.com/enz1m/enzimos-shell) | The Wayland desktop, Settings, lock screen and greeter. |
| [enzimos-installer-ui](https://github.com/enz1m/enzimos-installer-ui) | Graphical installer: language, network, storage, encryption and account setup. |
| [enzimos-installer](https://github.com/enz1m/enzimos-installer) | Installer backend: prepares storage, installs packages and writes boot entries. |
| [enzimos-recovery](https://github.com/enz1m/enzimos-recovery) | Recovery app: rescue files, review snapshots, read boot logs and restore backups. |
| [enzimos-recovery-tools](https://github.com/enz1m/enzimos-recovery-tools) | Native helpers behind Recovery: file rescue, snapshot and backup restore. |
| [enzimos-packages](https://github.com/enz1m/enzimos-packages) | System packages and backend for updates, snapshots, backups, accounts and settings. |
| [enzimos-mount](https://github.com/enz1m/enzimos-mount) | Drives, phones and network shares, replacing GVfs. |
| [enzimos-phone-link](https://github.com/enz1m/enzimos-phone-link) | Pair an Android phone with the desktop for sharing and remote access. |
| [enzimos-phone-link-android](https://github.com/enz1m/enzimos-phone-link-android) | The Android companion app for Phone Link. |
| [enzimos-remote-access](https://github.com/enz1m/enzimos-remote-access) | Host SSH, SFTP and encrypted VNC desktop sharing. Off by default. |
| [enzimos-app-permissions](https://github.com/enz1m/enzimos-app-permissions) | Inspects and changes Flatpak app permissions for Store and Settings. |
| [enzimos-background-apps](https://github.com/enz1m/enzimos-background-apps) | Lists apps running in the background and how to stop them. |
| [enzimos-activity-service](https://github.com/enz1m/enzimos-activity-service) | Reports progress of background work, such as transfers, to the shell. |
| [enzimos-developer-tools](https://github.com/enz1m/enzimos-developer-tools) | Optional profiles for build tools, language runtimes, containers and VMs. |
| [enzimos-dev-monitor](https://github.com/enz1m/enzimos-dev-monitor) | Shows listening ports, development servers and containers. |
| [enzimos-icon-theme](https://github.com/enz1m/enzimos-icon-theme) | The `enzim` icon theme. |
| [enzwall](https://github.com/enz1m/enzwall) | Animated, parallax and live-information wallpapers for Wayland. |
| [enzim-hyprland](https://github.com/enz1m/enzim-hyprland)<br><sub>fork of <a href="https://github.com/hyprwm/Hyprland">hyprwm/Hyprland</a></sub> | The compositor. Releases its shader compiler and idle work buffers, and adds session lock, XWayland selection and Shell integration patches. |
| [enzim-aquamarine](https://github.com/enz1m/enzim-aquamarine)<br><sub>fork of <a href="https://github.com/hyprwm/aquamarine">hyprwm/aquamarine</a></sub> | Compositor rendering backend. Keeps the nested Wayland backend on its host display and keeps DRM connectors alive while outputs disconnect. |
| [enzim-xdg-desktop-portal-hyprland](https://github.com/enz1m/enzim-xdg-desktop-portal-hyprland)<br><sub>fork of <a href="https://github.com/hyprwm/xdg-desktop-portal-hyprland">hyprwm/xdg-desktop-portal-hyprland</a></sub> | Desktop portal. Adds the enzimOS RemoteDesktop portal and the enzUI share picker. |

### On-device AI

| Repository | What it is |
|:---|:---|
| [enzimos-inference-service](https://github.com/enz1m/enzimos-inference-service) | Runs local language and speech models (llama.cpp, whisper.cpp, sherpa-onnx). |
| [enzimos-ai-gateway](https://github.com/enz1m/enzimos-ai-gateway) | Routes AI requests to a local model or an optional cloud provider, with consent. |
| [enzimos-agent-harness](https://github.com/enz1m/enzimos-agent-harness) | Sessions, approvals and tools for the desktop assistant. |
| [enzimos-dictation](https://github.com/enz1m/enzimos-dictation) | Local speech-to-text: hold <kbd>Super</kbd>+<kbd>H</kbd>, speak, and your words are typed. |
| [enzui-mcp-center](https://github.com/enz1m/enzui-mcp-center) | Lets AI agents use app actions over MCP, with permissions you control. |

### Framework

| Repository | What it is |
|:---|:---|
| [enzui](https://github.com/enz1m/enzui) | **enzUI**, the Rust GUI framework: themed widgets, app shell, keyboard navigation and accessibility. |
| [enzim-iced](https://github.com/enz1m/enzim-iced)<br><sub>fork of <a href="https://github.com/iced-rs/iced">iced-rs/iced</a></sub> | Rendering, input and accessibility extensions for enzUI. Adds presentation-timed frame pacing, off-UI-thread SVG rasterization and touch scrolling. |
| [enzim-wgpu](https://github.com/enz1m/enzim-wgpu)<br><sub>fork of <a href="https://github.com/gfx-rs/wgpu">gfx-rs/wgpu</a></sub> | GPU graphics. Adds preserved Vulkan swapchain images on Wayland and skips transit command buffers for passes without barriers. |
| [enzim-winit](https://github.com/enz1m/enzim-winit)<br><sub>fork of <a href="https://github.com/iced-rs/winit">iced-rs/winit</a></sub> | Windowing. Adds Wayland popups, activation tokens, pipelined frame callbacks and tablet input. |
| [enzim-cosmic-text](https://github.com/enz1m/enzim-cosmic-text)<br><sub>fork of <a href="https://github.com/hecrj/cosmic-text">hecrj/cosmic-text</a></sub> | Text layout and fonts. Adds colour emoji fallback, bounded editor caches and text flow around exclusions. |
| [enzim-cryoglyph](https://github.com/enz1m/enzim-cryoglyph)<br><sub>fork of <a href="https://github.com/iced-rs/cryoglyph">iced-rs/cryoglyph</a></sub> | GPU text rendering. Bounds atlas growth, evicts stale glyphs and shrinks underused atlases. |
| [enzim-accesskit](https://github.com/enz1m/enzim-accesskit)<br><sub>fork of <a href="https://github.com/AccessKit/accesskit">AccessKit/accesskit</a></sub> | Accessibility through AT-SPI. Adds editable text operations and bounded virtual text providers. |
| [enzim-zbus](https://github.com/enz1m/enzim-zbus)<br><sub>fork of <a href="https://github.com/z-galaxy/zbus">z-galaxy/zbus</a></sub> | D-Bus. Receives file descriptors atomically with close-on-exec and bounds inbound method calls. |

**Engines used by apps**

| Repository | What it is |
|:---|:---|
| [enzim-webkit](https://github.com/enz1m/enzim-webkit)<br><sub>fork of <a href="https://github.com/WebKit/WebKit">WebKit/WebKit</a></sub> | WPE WebKit for Browser and other native apps. Changes rendering, font, canvas, network and memory handling. |
| [enzim-webkit-rs](https://github.com/enz1m/enzim-webkit-rs) | Rust API and enzUI widget for enzim-webkit. |
| [enzim-webkit-flatpak](https://github.com/enz1m/enzim-webkit-flatpak) | Shared WebKit Flatpak runtime and SDK for enzim apps. |
| [enzim-alacritty](https://github.com/enz1m/enzim-alacritty)<br><sub>fork of <a href="https://github.com/alacritty/alacritty">alacritty/alacritty</a></sub> | Terminal engine for Terminal. Writes printable ASCII in row-sized runs. |
| [enzim-vte](https://github.com/enz1m/enzim-vte)<br><sub>fork of <a href="https://github.com/alacritty/vte">alacritty/vte</a></sub> | Escape-sequence parser for Terminal. Parses string payloads and printable ASCII in runs. |
| [enzim-moonlight-common-rust](https://github.com/enz1m/enzim-moonlight-common-rust)<br><sub>fork of <a href="https://github.com/MrCreativ3001/moonlight-common-rust">MrCreativ3001/moonlight-common-rust</a></sub> | Moonlight streaming protocol for Remote. Keeps stream ownership through a synchronous shutdown. |

### Distribution

| Repository | What it is |
|:---|:---|
| [enzimos-build](https://github.com/enz1m/enzimos-build) | Builds the installation ISO from published packages, and runs VM checks. |
| [enzimos-manifests](https://github.com/enz1m/enzimos-manifests) | Distribution policy, app catalogue and release requirements. |
| [enzimos-updates](https://github.com/enz1m/enzimos-updates) | Signed update publishing and delivery. |
| [enzimos-arch](https://github.com/enz1m/enzimos-arch) | Adds the enzimOS desktop as an extra session on an existing Arch Linux install. |
| [enzim-app-submissions](https://github.com/enz1m/enzim-app-submissions) | Submit apps to enzim Apps for review and publishing. |

### Websites

| Site | What it is |
|:---|:---|
| [enzim.dev](https://enzim.dev) | Project site, downloads and documentation. |
| [flatpak.enzim.dev](https://flatpak.enzim.dev) | enzim Apps: the Flatpak repository and developer portal. |

<details>
<summary><b>Phones</b> (developer pre-alpha)</summary>
<br>

| Repository | What it is |
|:---|:---|
| [enzimos-mobile-installer](https://github.com/enz1m/enzimos-mobile-installer) | Install enzimOS on a rooted Android phone, and build it from source. |
| [enzimos-mobile-shell](https://github.com/enz1m/enzimos-mobile-shell) | The phone UI: Home, lock screen, Control Center, Settings, Phone and Clock. |
| [enzimos-mobile-host](https://github.com/enz1m/enzimos-mobile-host) | The Android side: compositor app, Magisk module and App Link. |
| [enzim-smithay](https://github.com/enz1m/enzim-smithay)<br><sub>fork of <a href="https://github.com/Smithay/smithay">Smithay/smithay</a></sub> | Wayland compositor building blocks. |
| [enzim-virglrenderer](https://github.com/enz1m/enzim-virglrenderer)<br><sub>fork of <a href="https://gitlab.freedesktop.org/virgl/virglrenderer">virgl/virglrenderer</a></sub> | virglrenderer with Venus on Android's own Vulkan drivers. |
| [enzimos-mobile-arch-release](https://github.com/enz1m/enzimos-mobile-arch-release) | Pacman channel for phone alpha builds. |
| [enzimos-mobile-flatpak-repo](https://github.com/enz1m/enzimos-mobile-flatpak-repo) | Flatpak channel for phone alpha builds. |

</details>

## Get involved

- **Publish an app:** submit it to [enzim Apps](https://flatpak.enzim.dev/developers) through [enzim-app-submissions](https://github.com/enz1m/enzim-app-submissions).
- **Report a bug:** open an issue in the repository for that part (see [Apps](#apps) and [Parts](#parts)).
- **Build from source:** [build the ISO or install on Arch](https://enzim.dev/docs/os/building), or [write your first enzUI app](https://enzim.dev/docs/enzui/first-app).

## Contact

Questions and chat: [forum.enzim.dev](https://forum.enzim.dev). Email: [hello@enzim.dev](mailto:hello@enzim.dev)

## License

Each repository has its own license. See the `LICENSE` file in that repository.
