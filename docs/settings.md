<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Settings

# Settings

**How videos are re-encoded, when you ask for that under New post.** The same choice saves edits under
[Edit](edit.md). Leaving it alone is always fine: Windows' own tools do the work, and there's nothing to install.

![Settings, using Windows' own tools](settings.png)

## Re-encoding

The line under **Re-encoding** says which is in use:

| | |
|---|---|
| **Re-encoding uses Windows' own tools. There's nothing to install.** | the start, and after **Use Windows' tools** |
| **Re-encoding uses FFmpeg 9.0.2, downloaded by this app.** | after **Download FFmpeg** |
| **Re-encoding uses your own copy of FFmpeg, from the program below.** | after **Use this copy** |

## FFmpeg (optional)

Nothing needs FFmpeg. It reads more formats than Windows does, and aims at a quality rather than a bitrate. It isn't part
of this program and never ships with it: it arrives only when you ask for it here. **FFmpeg's download page** opens
[ffmpeg.org's own page](https://ffmpeg.org/download.html), which offers only source code and points Windows users to
outside builders.

| | |
|---|---|
| **Download FFmpeg** | fetches the stable Windows build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), one of the two builders FFmpeg's site links to, about 115 MB, under the GPLv3 licence, and starts using it. Greyed out while a downloaded copy is in use |
| **Cancel** | while it downloads: stops, and keeps nothing. **Download cancelled.** |
| **Or use a copy you already have** | the path to an `ffmpeg.exe` of your own. **Choose…** opens **Choose ffmpeg.exe** |
| **Use this copy** | checks that the program is FFmpeg and can make H.264, and only then uses it. **Using** and its version |
| **Use Windows' tools** | goes back to Windows' own tools. **Back to Windows' own tools.** |

![Settings while FFmpeg downloads](settings-download.png)

## How the download works

1. It asks gyan.dev for the newest version number, **Asking for the newest version…**
2. It fetches that version's published checksum, then its zip, by name, showing **Downloading: 94 MB of 115 MB**.
3. It checks the zip against the checksum, and uses nothing that doesn't match.
4. **Unpacking and checking…**: it unpacks only `ffmpeg.exe` and its licence, into its own folder under the program's
   data folder, and checks that it runs and can make H.264.
5. **Using FFmpeg 9.0.2.**

The checksum comes from the same site, so it catches a damaged download, not a tampered site. A download that's far
bigger than expected, or sent somewhere other than gyan.dev, isn't used.

## Updates to a downloaded copy

**While a downloaded copy is in use, this app asks gyan.dev for the newest version number about once a day, and offers
an update here. It never installs one until you press Update. Going back to Windows' tools removes the downloaded
copy.**

When there's a newer one, a dot appears beside **Settings** down the side, and this page says, for example,
**FFmpeg 9.1 is available. You have 9.0.2.**, with **Update FFmpeg**, which fetches it the same way. The old copy goes
once the new one is in use.

Nothing is asked if you use your own copy or Windows' tools. Choosing your own copy, or going back to Windows' tools,
removes the downloaded one.

## Messages

| | |
|---|---|
| **The download from gyan.dev doesn't match its published checksum, so it wasn't used. Try again.** | it was damaged on the way |
| **Couldn't reach gyan.dev. Check your connection and try again.**, **The connection to gyan.dev failed. Check your connection and try again.** | no connection, or it dropped |
| **gyan.dev answered with an error (HTTP 503). Try again later.** | the site is having trouble |
| **gyan.dev sent an unexpected version number.** | its answer wasn't a version, so nothing was fetched |
| **The build from gyan.dev has no H.264 encoder, so it can't make the MP4s this app sends.** | the build isn't what was expected, and isn't used |
| **The download from gyan.dev isn't laid out as expected, so it wasn't used.** | the zip didn't hold one `ffmpeg.exe` |
| **The download from gyan.dev is far bigger than expected, so it wasn't fetched.** (or **used**) | more than 2 GB, where about 115 MB is expected |
| **The download was sent somewhere other than gyan.dev, so it wasn't used.** | the address it was sent to wasn't gyan.dev's |
| **FFmpeg couldn't be saved:** and why | the folder couldn't be written |
| **That program doesn't say it's FFmpeg.** | the file chosen under **Or use a copy you already have** isn't FFmpeg |
| **This FFmpeg has no H.264 encoder (libx264), so it can't make the MP4s this app sends. Choose a build that has one.** | a build without H.264 |
| **FFmpeg couldn't be run from ... Choose it again under Settings, or stop using it to go back to Windows' tools.** | while re-encoding or saving an edit: the chosen copy has moved or won't start |

← [Accounts](accounts.md) · [Contents](README.md) · [About](about.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
