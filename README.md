<div align="center">

<img src="assets/icon.png" width="112" alt="keetv2 icon">

# keetv2

**Peer-to-peer voice, chat, infinite file sharing and high quality screen sharing for Windows.**

No servers. No Electron. No slop.

[![Latest release](https://img.shields.io/github/v/release/ThrowTop/keetv2-releases?style=for-the-badge&label=latest&color=0a84ff)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ThrowTop/keetv2-releases/total?style=for-the-badge&color=30a14e)](../../releases)
[![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-6e7681?style=for-the-badge)](#install)
[![Released](https://img.shields.io/github/release-date/ThrowTop/keetv2-releases?style=for-the-badge&label=released&color=6e7681)](../../releases/latest)

<a href="../../releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-0a84ff?style=for-the-badge&logo=windows&logoColor=white" height="44" alt="Download for Windows"></a>

<br><br>

<img src="screenshots/call.png" width="900" alt="A voice call in a group with everyone speaking">

</div>

## Why

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Low latency voice
In our tests keetv2 arrives **256 ms ahead of Discord** and **90 ms ahead of TeamSpeak 3** on the same sound.

</td>
<td width="50%" valign="top">

### 🔒 No servers
Peers connect directly and every connection is encrypted. Your account lives on your devices.

</td>
</tr>
<tr>
<td valign="top">

### 🖥️ Native
C++ with its own retained UI framework on Direct3D 11. No Qt, not Electron slop.

</td>
<td valign="top">

### 🎮 Screen sharing on your GPU
NVENC, AMF or Quick Sync, H.264, HEVC or AV1, up to 120 fps.

</td>
</tr>
<tr>
<td valign="top">

### 📁 Infinite file sharing
Send an 18 GB file of clips. There is no size limit and nothing gets uploaded to anyone's cloud.

</td>
<td valign="top">

### 🎛️ Everything is a setting
Codec, bitrate, noise suppression, encoder, latency. (Including some you probably shouldn't touch unless you know what you are doing.)

</td>
</tr>
</table>

<div align="center">
<img src="assets/latency.svg" width="760" alt="Voice latency on the same sound: TeamSpeak 3 is 90 ms behind keetv2 and Discord 256 ms behind">
</div>

Not vibe-coded slop. Every part was built and measured with care: SIMD with compiler intrinsics for
the hot paths, no allocations on the audio thread for minimal latency, raw bytes for media between
processes.

## Familiar

Laid out like Discord, looks like a Mac app. Dark or light, your call.

<img src="screenshots/chat.png" alt="A group chat with an 18 GB file downloading">

<details>
<summary><b>☀️ Light mode</b></summary>
<br>
<img src="screenshots/chat-light.png" alt="The same chat in light mode">
</details>

## Settings for people who like settings

| | |
|---|---|
| ![Voice processing settings](screenshots/voice-processing.png) | ![Screen sharing settings](screenshots/screen-sharing.png) |

<img src="screenshots/voice-devices.png" alt="Voice input and output settings">

## Install

Download `keetv2-<version>-Setup.exe` from the [latest release](../../releases/latest) and run it.
No administrator rights needed. keetv2 updates itself (can be turned off in settings). Prefer no
installer? Grab the portable zip from the same release.

Windows 10 or 11, x64.
