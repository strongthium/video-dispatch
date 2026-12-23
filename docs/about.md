<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › About

# About

**About**, at the bottom of the side, says who makes `video-dispatch`, which version this is, and whether there's a
newer one, and installs it if you ask.

![About](about.png)

## What's on it

| | |
|---|---|
| The banner | opens [strongthium.com](https://strongthium.com) |
| **Strongthium Video Dispatch** | its icon, the version that's running, in four numbers (**Version 1.0.0.1**), what it does, and its license |
| The update check | whether there's a newer version. See below |
| **What we do** | who makes it, with links to **strongthium.com**, **About us** and **All our free tools** |
| **More from Strongthium** | Strongthium's other software, each with its page on strongthium.com: Guard, Mail, Chat, Remote, SMS, Work, Registry, DotCF and Convey |
| The links at the foot | **Source code**, **License**, **Report a vulnerability**, **Dev.to**, **X**, **YouTube** and **Bluesky** |

Links open in your browser.

![More from Strongthium, at the foot of About](about-more.png)

## The update check

GitHub is asked for the latest release when **About** is first shown, again if it's shown an hour or more later, and when
**Check again** is pressed. At no other time.

| | |
|---|---|
| **Asking GitHub for the latest version…** | while it asks |
| **You have the latest version.** | nothing more to do |
| **This is newer than the latest release, ...** | a build newer than any release, such as one built from the source |
| **Version ... is out. You have ....** | with **Update to ... and restart**, and **What's new**, which opens the release's page |
| **Couldn't ask GitHub for the latest version** | and why: **GitHub took too long to answer.** (after 20 seconds), **GitHub has had too many questions from this address for now. Try again in an hour.**, **There's no release on GitHub yet.** or **GitHub's answer couldn't be read.** |
| **Not checked** | in the [sample](command-line.md): **This is the sample, so GitHub isn't asked.** |

## Updating

**Update to ... and restart**:

1. downloads the release's `SHA256SUMS`, then its zip, `video-dispatch-<version>-win-x64-needs-dotnet.zip`, into a new
   folder in your temporary folder, showing **Downloading version ...**. Only files of `video-dispatch`'s own releases
   on GitHub are taken;
2. checks the zip against the checksum `SHA256SUMS` gives it. If they differ, nothing is changed;
3. takes `video-dispatch.exe`, and nothing else, out of the zip;
4. renames the running program `video-dispatch.exe.old`, since Windows lets a running program be renamed but not
   overwritten, and puts the new one in its place. If that fails, the old one gets its name back;
5. says **Starting version ...**, starts the new one and closes. The new one waits for the old to close, then deletes
   `video-dispatch.exe.old`. If the new one won't start, the old one is put back.

The temporary folder is deleted either way. The checksums come with the release, so they catch a damaged download, not a
tampered release.

Jobs on the [Queue](queue.md) are kept through an update, as through any restart: a YouTube upload carries on where it
was, and a TikTok upload starts over.

## When it can't

**The update wasn't installed**, then why, then **You can download it from the release's page instead: What's new.**

| | |
|---|---|
| **This program can't be replaced from here: ... needs an administrator to change it.** | the program is in a folder, such as `C:\Program Files`, that only an administrator can change. Download it with **What's new** and replace it by hand |
| **The download of ... doesn't match the release's SHA256SUMS, so nothing was changed.** | it was damaged on the way. Try again |
| **The release has no ...**, **The release has no SHA256SUMS to check it against.**, **SHA256SUMS doesn't list ...**, **The download doesn't hold video-dispatch.exe.** | the release isn't laid out as expected, so nothing was changed |

## What GitHub sees

`api.github.com` sees that the question came from your address, and which program and version asked
(`video-dispatch/1.0.0.1`). Nothing else is sent: nothing about your videos, accounts or queue.

← [Settings](settings.md) · [Contents](README.md) · [Compressing and re-encoding](compressing-and-re-encoding.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
