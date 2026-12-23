<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Compressing and re-encoding

# Compressing and re-encoding

Each platform on [New post](new-post.md) has its own **Before sending** choice. It starts on sending the file as it is,
and nothing is re-encoded unless you ask. Your original is never changed.

The platforms compress everything again, so re-encoding is mainly for fitting their limits, or for sending a format a
platform won't take, not for making a video look better.

## The choices

| | |
|---|---|
| **Send the file as it is** | the file goes as it is |
| **Re-encode to MP4: high quality** | an H.264 MP4 at the same picture size, with 192 kbps sound |
| **Re-encode to MP4: balanced, up to 1080p** | the same, made smaller to fit 1920 pixels on its longest side if it's bigger, with 160 kbps sound |
| **Re-encode to MP4: smaller file, up to 720p** | the same, made smaller to fit 1280 pixels on its longest side, with 128 kbps sound |
| **Re-encode to MP4: fit a size** | as many megabytes as you type in the **MB** box beside it, with the picture made smaller too if the size calls for it |

None of them makes the picture bigger, and the first three never aim at a higher bitrate than the source has. A phone
video turned on its side stays the right way up, and sizes are made even, because H.264 needs that.

**Fit a size** keeps 3% in hand, because encoders overshoot, and gives the sound 128 kbps. If that leaves the picture
less than 5 megabits a second, it's made to fit 1920 pixels on its longest side, under 2.5 megabits 1280 pixels, and
under 1 megabit 854 pixels. Too small a size for the video's length is refused on New post, such as for a ten-minute
video: **20 MB is too small for a video this long. It needs at least 21 MB.** It needs the video's length, so a video
whose length can't be read can't be fitted to a size.

A megabyte here is 1,048,576 bytes.

## What New post shows

The **Preview** starts with what re-encoding will make, as far as can be told:

| | |
|---|---|
| **Re-encoded to MP4 (H.264) first, 1080 × 1920, about 17 MB. Your original isn't changed.** | **fit a size**, here of 18 MB |
| **Re-encoded to MP4 (H.264) first, 1080 × 1920, around 20 MB, from 20 MB. Your original isn't changed.** | the first three choices, with a guess at the size and the original's size beside it. FFmpeg aims at a quality for these, so it may come out quite different |
| **Re-encoded to MP4 (H.264) first. Your original isn't changed.** | **fit a size** without a size it can use yet |

A video is checked against TikTok's limits as what it will be. So a video too big, or in a format TikTok refuses, can be
queued if it's being made into something TikTok takes.

## On the Queue

The job shows **Re-encoding:** and how far it's got, then uploads the new file. Its note may say:

| | |
|---|---|
| **Re-encoding wouldn't have made this smaller, so the original was sent.** | an MP4 that came out no smaller. The new file is thrown away |
| **This video already fits that size, so the original was sent.** | an MP4 already within the size asked for. Nothing was re-encoded |

A video that isn't an MP4 is always sent re-encoded, whatever its size, since that's what was asked for.

The new file stays in the program's own folder (see [Your data](your-data.md)) until the platforms have it. Two
platforms asking for the same thing from the same video share one file, so it isn't encoded twice. It's deleted once
neither needs it, when its job is removed, or, if something was left behind, the next time the program starts.

Before re-encoding, the file is checked to be the one that was queued. A file changed since then fails the job.

## Windows' tools and FFmpeg

Windows' own media tools do the work unless FFmpeg is chosen under [Settings](settings.md):

| | |
|---|---|
| Windows' tools | aim at a bitrate, worked out from the picture size and frame rate, and land on it. There's nothing to install. They refuse a source of an odd picture size, such as 641 x 361 |
| FFmpeg | aims at a quality for **high quality**, **balanced** and **smaller file**, so a busy video can come out bigger than the guess, up to twice it. For **fit a size** it aims at the size, as Windows' tools do. It reads more formats than Windows does |

**Fit a size** stayed under its limit every time it was tried, with both. A video that's busy all the way through comes
close to the limit. One with calm stretches comes out smaller, because those don't use their share.

## When it can't

These end the job as **Failed**, with the reason under it:

| | |
|---|---|
| **Windows' tools couldn't re-encode this video (...). Its format may not be one Windows reads. Choose FFmpeg under Settings to try that instead, or send the file as it is.** | Windows couldn't read it, or refused it, such as at an odd picture size |
| **This edition of Windows doesn't have the media tools. Install its Media Feature Pack, or choose FFmpeg under Settings.** | an N edition of Windows, or one without the media tools |
| **FFmpeg couldn't re-encode this video:** and FFmpeg's own first line about why | FFmpeg stopped |
| **This FFmpeg has no H.264 encoder (libx264). Choose a build that has one under Settings.** | the chosen FFmpeg can't make H.264 |
| **FFmpeg couldn't be run from ... Choose it again under Settings, or stop using it to go back to Windows' tools.** | the chosen FFmpeg has moved, or won't start |
| **Re-encoding finished without making a file.** | the engine said it was done, but there was nothing |

**Try again** queues it again, after you've chosen the other engine, for example. To send the file as it is, queue it
again with **Send the file as it is**.

← [About](about.md) · [Contents](README.md) · [The command line](command-line.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
