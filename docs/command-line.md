<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › The command line

# The command line

`video-dispatch` is a window, but it takes a few things from the command line, or from a shortcut's **Target**.

```
video-dispatch D:\Videos\walk.mp4     # opens New post on that video
video-dispatch --sample               # made-up accounts and jobs, no browser, no network, nothing saved
video-dispatch --theme dark           # light or dark, rather than following Windows
video-dispatch --page queue           # opens on new, edit, queue, presets, accounts, settings or about
```

They can be put together, such as `video-dispatch --sample --theme dark --page queue`.

| | |
|---|---|
| A video's path | opens [New post](new-post.md) with that video chosen, once the window has started. A path that doesn't lead to a file is passed over. Put it in quotation marks if it has a space in it |
| `--sample` | runs on made-up data: see below |
| `--theme light`, `--theme dark` | the look to use, rather than following Windows' own setting. Anything else follows Windows |
| `--page` and a page | the page to open on: `new`, `edit`, `queue`, `presets`, `accounts`, `settings` or `about`. Anything else opens on **New post** |

Anything else on the command line is taken as a video's path. One more switch, `--wait-for` and a process number, is
how an [update](about.md) starts the new program; it isn't for use by hand.

If `video-dispatch` is already running, starting it again with any of these brings the running copy to the front and
does nothing more. A video given that way isn't opened in it.

## The sample

`--sample` starts a copy that works on made-up data, to look round without accounts of your own. It can run beside the
real one.

| | |
|---|---|
| **Accounts** | a TikTok account, **Sample Creator**, and a YouTube channel, **Sample Channel**, both connected, with playlists. Connecting and disconnecting work, against a made-up platform |
| **Queue** | five jobs: one uploading, one waiting out YouTube's daily quota, a TikTok draft in the inbox, one that failed and one that's finished. The upload moves, and new ones can be queued, but nothing is sent |
| **New post** | any file can be chosen. Each reads as a 47-second vertical video, 1080 × 1920 at 30 fps |
| **Edit** | a made-up edit of four clips, a sound and two lots of words, with made-up pictures. Saving runs, then says **In the sample, nothing is really saved.** |
| **Presets** | **Trail clips** for TikTok and **Weekly vlog** for YouTube |
| **Settings** | **Download FFmpeg** shows a download, and fetches nothing |
| **About** | **Not checked**: **This is the sample, so GitHub isn't asked.** |

Nothing in the sample is saved, and nothing it does goes beyond your PC: its browser sign-in goes to the program itself,
on `127.0.0.1`. The pictures in this manual are of the sample.

← [Compressing and re-encoding](compressing-and-re-encoding.md) · [Contents](README.md) · [Messages](messages.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
