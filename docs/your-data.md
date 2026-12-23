<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Your data

# Your data

There's no server and no telemetry. Your videos and what you write go from your PC to TikTok and Google, under your own
apps, and nowhere else.

## What's kept, and where

| | |
|---|---|
| **Your apps' keys, your sign-ins, and the addresses of unfinished YouTube uploads** | only in Windows Credential Manager, as generic entries whose names start with `video-dispatch/`, never in a plain file. A saved secret is never shown back. Access tokens are kept only in memory |
| **Jobs** | `%LOCALAPPDATA%\video-dispatch\jobs`, a JSON file each, with no secrets in them. A file that can't be read is renamed to end in `.damaged` and set aside |
| **Presets** | `%LOCALAPPDATA%\video-dispatch\presets-tiktok` and `presets-youtube`, a JSON file each |
| **Settings** | `%LOCALAPPDATA%\video-dispatch\settings.json`: which FFmpeg is in use, if any, and when gyan.dev was last asked about a newer one |
| **The edit** | `%LOCALAPPDATA%\video-dispatch\edit.json`: where its files are, which parts are used, their settings and the words. Never the videos themselves |
| **Re-encoded copies** | `%LOCALAPPDATA%\video-dispatch\rendered`, each kept only until the platforms have it |
| **A downloaded FFmpeg** | `%LOCALAPPDATA%\video-dispatch\ffmpeg`, a folder for its version with `ffmpeg.exe` and its `LICENSE`, if you asked for it |
| **Your videos and sounds** | read where they are, and never changed. A saved edit is a new file, where you chose to save it |

Files are written in full beside their final name first, then put in its place, so one cut off halfway never replaces a
good one.

## What's sent, and to whom

| | |
|---|---|
| **TikTok** | when you connect, your sign-in, through your browser. When a video is queued for it, the video, and questions about how it's getting on. Not the caption: TikTok's inbox upload has no field for one |
| **Google** | when you connect, your sign-in, through your browser. When a video is queued for YouTube, the video and what you wrote for it, then questions about how it's getting on, and adding it to its playlist. When **New post** or **Presets** is first shown, a question for your channel's categories (for your region) and playlists |
| **GitHub** | when **About** is shown or **Check again** is pressed: a question for the latest release, and, if you update, its download. See [About](about.md#what-github-sees) |
| **gyan.dev** | only if you choose **Download FFmpeg**: the version number, the checksum and the zip, then a question for the newest version number about once a day while that copy is in use. It sees your address and this program's name and version, never anything about your videos. See [Settings](settings.md) |

Each sees your address. Nothing else goes anywhere.

## Removing it all

1. Under [Accounts](accounts.md), press **Disconnect** on each card, which ends the sign-in at the platform too, then
   **Remove keys**.
2. Delete `%LOCALAPPDATA%\video-dispatch`.
3. Delete the program.

To end an app's access from the platform's side as well, remove it in
[TikTok's settings](https://www.tiktok.com/setting) or your
[Google account's permissions](https://myaccount.google.com/permissions).

← [Messages](messages.md) · [Contents](README.md) · [Platform notes](platform-notes.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
