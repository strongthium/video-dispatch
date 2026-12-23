<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › New post

# New post

Choose a video, say where it goes, write what goes with it, and check exactly what will be sent. **Add to queue** then
hands it to the [Queue](queue.md), as one job for each platform.

![New post, with a video chosen and its TikTok caption written](new-post.png)

## The video

| | |
|---|---|
| **Choose video** | opens **Choose a video**, which lists MP4, MOV, WebM, M4V, MKV, AVI, WMV, MPG, MPEG and 3GP files, or **All files** |
| **Edit** | takes the chosen video to [Edit](edit.md), as a new edit of that video alone. The video itself isn't changed: an edit is saved as a new file |
| The file's name | **No video chosen** until there is one |
| The line under it | its size in MB, its picture size as it's shown (a phone video turned on its side counts as it's seen), its length, frame rate and codec, such as **20.0 MB, 1080 × 1920, 0:47, 30 fps, avc1**. If those can't be read: **Its size, length and frame rate couldn't be read.** |
| The Shorts line | whether YouTube will probably make it a Short. See below |
| **Post to TikTok**, **Post to YouTube** | where it goes. Both are ticked to begin with, and each one's fields show only while it's ticked |

A video can also be opened from the [command line](command-line.md), and a video saved under **Edit** comes back here
with **Use in New post**.

**Shorts.** YouTube decides what's a Short, and its API has no setting for it. Its help says a square or vertical video
of up to three minutes is one, so that's what the line predicts:

| | |
|---|---|
| **YouTube will probably make this a Short: it's square or vertical, and three minutes or less.** | not wider than it's tall, and three minutes or less |
| **YouTube will probably make this a regular video, not a Short.** | wider than it's tall, or longer than three minutes |
| **Couldn't tell whether YouTube will make this a Short.** | its size or length couldn't be read |

## TikTok

TikTok's inbox upload, which is what this uses, has no field for a caption. So the video arrives in your TikTok inbox as
a draft, you finish the post in TikTok, and the caption you write here waits on the [Queue](queue.md), with a **Copy**
button, to paste in.

| | |
|---|---|
| **Preset** | fills in **Caption** from a TikTok [preset](presets.md) |
| **Caption** | what you'll paste into TikTok |
| **Before sending** | send the file as it is, or re-encode it to MP4 first. **Re-encode to MP4: fit a size** adds a box for the size in **MB**. See [Compressing and re-encoding](compressing-and-re-encoding.md) |
| **Preview** | what will happen, built from the same values that are queued: the re-encoding, if any, then **The video goes to your TikTok inbox as a draft...** and the caption, or **(no caption)** |

Privacy, comments, Duet, Stitch and commercial content are set in TikTok when you finish the post. TikTok's rules say
they must be chosen for each post, so nothing here sets them.

## YouTube

![The YouTube part of New post, filled in, with its preview](new-post-youtube.png)

| | |
|---|---|
| **Preset** | fills in every field below from a YouTube [preset](presets.md) |
| **Title** | up to 100 characters, without `<` or `>`. It starts as the file's name, without its extension |
| **Description** | up to 5000 bytes, without `<` or `>` |
| **Tags, separated by commas** | up to 500 characters in all, counted as YouTube counts them: the commas count, and a tag with a space in it counts two more, as if it were in quotation marks. The same tag twice is sent once |
| **Privacy (you must choose)** | **Private**, **Unlisted** or **Public**. It starts on **Choose…**, because YouTube treats a missing privacy as public, so nothing is queued without one |
| **Made for kids (you must choose)** | **Yes** or **No**. It starts on **Choose…** too |
| **Category** | **People & Blogs (the default)**, which is what's sent when nothing else is chosen, or one of the categories YouTube lets videos have in your region |
| **Playlist** | **No playlist**, or one of your channel's playlists. They're listed only when the account was connected with **Add videos to playlists** ticked under [Accounts](accounts.md) |
| **Schedule when it goes public** | adds a date and a time, such as `18:30`. Ticking it starts on tomorrow at 09:00. A scheduled video must be **Private**: it stays private until then, even with this program closed, and YouTube makes it public at that time |
| **Before sending** | as for TikTok. **YouTube compresses everything again, so re-encoding is mainly for fitting limits. Your original isn't changed.** |
| **Preview** | exactly what YouTube gets: **Title**, **Description**, **Tags**, **Category**, **Privacy**, **Made for kids**, **Playlist** and **Publishes**, which is the scheduled time or **When it's uploaded, at the privacy above**. Anything left empty shows as **(none)** or **(not chosen)** |

The categories and playlists are asked of YouTube the first time **New post** or **Presets** is shown with the YouTube
account connected, and again after the account changes under **Accounts**. If YouTube can't be asked, the reason shows
under them, and **People & Blogs (the default)** and **No playlist** are still there.

If it hasn't started uploading by the scheduled time, it won't start, because YouTube publishes a time in the past at
once. The job fails instead, with **The scheduled time must be in the future.** An upload that was interrupted, and
picks up again after that time, fails with **The scheduled time passed before this upload could finish. Choose a new
time and queue it again.**

## Presets and your own changes

Choosing a preset fills in the fields, with `{title}`, `{filename}` and `{date}` filled in for the chosen video. Every
field stays yours to change. Choosing another video fills in a preset's text again for the new file, unless you've
written over it. A YouTube preset can also set privacy, made for kids, the category, the playlist and a schedule, such as
**1 day after queueing, at 18:00**.

## What stops it being queued

Anything that must be put right is listed in red above **Add to queue**, which stays greyed out until the list is
empty. Things worth knowing that don't stop it are listed under them in grey.

| | |
|---|---|
| **Choose where to post this video.** | neither **Post to TikTok** nor **Post to YouTube** is ticked |
| **Connect your TikTok account first.**, **Connect your YouTube account first.** | see [Accounts](accounts.md) |
| **Your TikTok sign-in has ended. Connect the account again.** (or YouTube) | the platform turned the sign-in down. Connect it again under **Accounts** |
| **Enter a title.** | YouTube needs one |
| **The title can be at most 100 characters.**, **The description can be at most 5000 bytes.**, **The tags can be at most 500 characters in total.** | YouTube's limits |
| **The title can't contain < or >.**, **The description can't contain < or >.** | YouTube refuses them |
| **Choose a privacy setting.**, **Choose whether the video is made for kids.** | these are never chosen for you |
| **Enter the scheduled date, and the time like 18:30.** | the schedule is ticked, and its date or time can't be read |
| **A scheduled video must be set to private until it publishes.** | choose **Private** |
| **The scheduled time must be in the future.** | YouTube would publish it at once |
| **{titel} isn't a variable this app can fill in, so it would be posted as written.** | a template's variable was misspelled, or typed by hand. Only `{title}`, `{filename}` and `{date}` are filled in, and only by a preset |
| **Adding to a playlist needs a permission this sign-in doesn't have. Turn on playlists under Accounts and connect again.** | a playlist is chosen, but the account was connected without **Add videos to playlists** |
| **TikTok takes MP4, MOV and WebM files.** | send another format by re-encoding it to MP4 under **Before sending** |
| **TikTok takes videos up to 4 GB.**, **TikTok takes videos up to 10 minutes long.**, **TikTok takes videos from 360 to 4096 pixels on each side.**, **TikTok takes videos from 23 to 60 frames per second.** | TikTok's limits. A file too big, or in a format TikTok refuses, can be queued if it's being re-encoded into something TikTok takes |
| **YouTube takes videos up to 256 GB.** | YouTube's limit |
| **The file is empty.** | it has no bytes |
| **Enter the size to fit, in megabytes.** | **fit a size** is chosen and its box is empty |
| **... MB is too small for a video this long. It needs at least ... MB.** | there isn't room for even the lowest quality |
| **This video's length couldn't be read, so it can't be fitted to a size. Choose another way to re-encode it.** | **fit a size** needs the length |

In grey, when the file's details couldn't be read: **Couldn't read this video's size, length or frame rate, so TikTok's
limits on them weren't checked.**, or the same for its length or frame rate alone. TikTok may still take it.

## Add to queue

Everything is checked once more as it's queued, and the file's size and the time it was last changed are noted. A file
that changes after that fails on the [Queue](queue.md) rather than send a mix of old and new.

Then the form empties, and **Queued. You can follow it under Queue.** shows beside the button. A video sent to both
platforms is two jobs, so one platform's trouble never holds up the other. If the file has gone by then, **The video
file is gone.** shows in red instead.

← [Registering your apps](registering-your-apps.md) · [Contents](README.md) · [Edit](edit.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
