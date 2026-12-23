<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Installing

# Installing

`video-dispatch` is one program, `video-dispatch.exe`, with nothing to install. It runs on Windows 10 (version 2004 or
later) and Windows 11, on x64 PCs.

## What it needs

| | |
|---|---|
| **The .NET 10 Desktop Runtime or a later one** | from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0). Microsoft Update keeps it patched. Without it, Windows offers to download it when the program starts |
| **Windows' media tools** | part of Windows, and used to read videos, re-encode them and save edits. Editions without them, such as the N editions, need Microsoft's Media Feature Pack, or [FFmpeg](settings.md) instead |
| **Your own TikTok app and Google project** | see [Registering your apps](registering-your-apps.md). There's no server of ours in between, so each user has their own |

FFmpeg is never needed. Nothing in posting or editing depends on it.

## Getting it

Download `video-dispatch-<version>-win-x64-needs-dotnet.zip` from
[Releases](https://github.com/strongthium/video-dispatch/releases/latest) and take `video-dispatch.exe` out of it, or
take the `.exe` straight from [`public/`](../public), which always holds the latest build.

Put it in any folder. If it's a folder you can change without being an administrator, such as one in your own user
folder, [About](about.md) can update it in place. In `C:\Program Files` it can't, and says so.

## The first start

The window opens on **New post**, with the pages down the side:

| | |
|---|---|
| **New post** | choose a video, write what goes with it, and queue it |
| **Edit** | cut, trim and join videos, add music and words, and save one new video |
| **Queue** | the uploads, and what each is doing |
| **Presets** | text you use again and again |
| **Accounts** | your apps' keys, and connecting each platform |
| **Settings** | Windows' own tools or FFmpeg, for re-encoding and saving edits. A dot beside it means a newer FFmpeg is ready to fetch |
| **About** (at the bottom) | the version, updates, and who makes it |

It looks like Windows 11's own programs, light or dark as Windows is set, in your accent colour.
[`--theme`](command-line.md) chooses one instead.

Nothing can be posted until an account is connected: **New post** says **Connect your TikTok account first.** and
**Connect your YouTube account first.** under the form. [Register your apps](registering-your-apps.md), then enter their
keys under [Accounts](accounts.md).

## One copy at a time

Two copies would each run the same queue. So starting `video-dispatch` while it's already running brings the running
copy to the front instead, restored if it was minimized. Only the [sample](command-line.md) can run beside it.

## Removing it

Delete the program. What it keeps, and how to remove that too, is in [Your data](your-data.md).

[Contents](README.md) · [Registering your apps](registering-your-apps.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
