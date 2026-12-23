<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Messages

# Messages

What a job on the [Queue](queue.md) can say under its state, and what happens next. Each page lists its own messages
too:

| | |
|---|---|
| What stops a video being queued | [New post](new-post.md#what-stops-it-being-queued) |
| Saving an edit | [Edit](edit.md#saving) |
| Re-encoding | [Compressing and re-encoding](compressing-and-re-encoding.md#when-it-cant) |
| Signing in, keys and Windows Credential Manager | [Accounts](accounts.md#messages) |
| Downloading or choosing FFmpeg | [Settings](settings.md#messages) |
| Checking for and installing updates | [About](about.md#when-it-cant) |

What happens next is one of four things:

| | |
|---|---|
| Tries again | the job waits, then tries again, up to 5 times for YouTube and 3 for TikTok, and then fails. See [Queue](queue.md#when-things-go-wrong) |
| Waits | the platform's whole line waits until its limit is over. **Try now** asks straight away |
| Paused | the platform's line waits until the account is connected again under [Accounts](accounts.md) |
| Fails | the job is **Failed**. **Try again** or **Check again** if what was wrong has been put right |

## The file

| | |
|---|---|
| **The video file has changed since it was queued. Queue it again to post the new version.** | fails. Its size or the time it was last changed differs from when it was queued, so an upload could mix old and new |
| **The video file is gone.** | fails. It was moved, renamed or deleted |
| **Windows won't allow reading the video file.** | fails. This Windows account isn't allowed to read it |
| **The video file is in use by another program.** | tries again |

## Connections

| | |
|---|---|
| **Couldn't reach YouTube.**, **Couldn't reach TikTok.** | tries again |
| **YouTube took too long to respond.**, **TikTok took too long to respond.** | tries again |
| **The connection to YouTube failed during the upload.**, **The connection to TikTok failed during the upload.** | tries again. YouTube carries on from where it got to |
| **YouTube stopped responding during the upload.**, **TikTok stopped responding during the upload.** | tries again |
| **YouTube is temporarily unavailable (HTTP 503).**, **TikTok is temporarily unavailable.** | tries again |
| **YouTube is limiting requests. Trying again shortly.**, **TikTok is limiting requests. Trying again shortly.** | tries again, after as long as the platform asks |
| **Something unexpected went wrong (...).** | tries again. The name in brackets says what kind of fault it was |

## Limits

| | |
|---|---|
| **Your Google project has used up its YouTube quota for today. This will wait until midnight Pacific time.** | waits until midnight Pacific time, when the quota resets |
| **This channel reached YouTube's daily limit on uploads. This video will wait.** | waits 24 hours |
| **TikTok allows at most 5 pending shares in 24 hours. This video will wait.** | waits 24 hours |
| **This account reached TikTok's limit on posts in 24 hours. This video will wait.** | waits 24 hours |

## Sign-ins

| | |
|---|---|
| **YouTube refused this account's sign-in. Connect the account again.**, **TikTok refused this account's sign-in. Connect the account again.** | paused |
| **This account's sign-in doesn't allow this. Connect the account again.** | paused. The sign-in is missing a permission |
| **The YouTube sign-in has expired or was revoked. Connect the account again.** (or TikTok) | paused. For Google, this adds that a Google app in **Testing** ends its sign-ins after 7 days |
| **The YouTube sign-in has expired. Connect the account again.**, **Connect your YouTube account first.**, **Enter your YouTube app keys first.** (or TikTok) | paused. The account isn't connected, its sign-in has run its time, or its keys were removed |

## YouTube

| | |
|---|---|
| **YouTube refused the request (...)** | fails, with YouTube's own reason and words |
| **YouTube's upload session ended before the file was sent.** | tries again, with a new session |
| **YouTube sent an unexpected reply to the upload request.**, **YouTube sent an unexpected reply during the upload.**, **YouTube sent an unexpected reply when the upload finished.** | tries again |
| **YouTube has the file but hasn't confirmed the upload.**, **YouTube didn't take part of the upload.**, **YouTube asked to wait before continuing the upload.** | tries again |
| **The scheduled time must be in the future.** | fails, rather than start an upload YouTube would publish at once. Queue it again with a new time |
| **The scheduled time passed before this upload could finish. Choose a new time and queue it again.** | fails, for the same reason |
| **You asked for Private, but YouTube says this video is public. Google may limit uploads from projects it hasn't verified. Check the video in YouTube Studio.** | the video arrived, at a privacy other than the one chosen. The job carries on, and the note stays in red |
| **YouTube says the upload was cut off.** | tries again: it's sent again |
| **YouTube doesn't support this video's codec.**, **YouTube couldn't convert this video.**, **YouTube says this file is empty.**, **YouTube says this isn't a video file it can read.**, **YouTube says this file is too small.**, **YouTube couldn't process this video, and didn't say why.** | fails. YouTube couldn't process it. Re-encoding it to MP4 under **Before sending** may help with the codec |
| **YouTube rejected this video as a duplicate of one already on the channel.**, **... over a copyright claim.**, **... for its length.**, **... because the account is closed or suspended.**, **YouTube rejected this video, and didn't say why.** | fails |
| **This video was deleted from YouTube.** | fails |
| **YouTube still hasn't finished processing this video after 3 days. Check on it there.** | fails. **Check again** asks again |

Playlist trouble never touches the video, which is safely on YouTube. It's tried up to 5 times, then the job finishes
with **The video is fine, but it wasn't added to the playlist:** and one of:

| | |
|---|---|
| **That playlist no longer exists.** | it was deleted |
| **That playlist is full.** | YouTube's limit on a playlist |
| **YouTube can't find the new video yet.** | tried again a minute later, until the tries run out |

## TikTok

| | |
|---|---|
| **TikTok takes MP4, MOV and WebM files.**, **TikTok takes videos up to 4 GB.**, **The file is empty.** | fails. Checked again just before sending, on the file that's really sent |
| **TikTok refused the upload (...)** | fails, with TikTok's own code and words |
| **TikTok has banned this account from making new posts.** | fails |
| **TikTok sent an unexpected reply to the upload request.**, **TikTok didn't confirm the upload finished.** | tries again |
| **TikTok's upload link ran out. It lasts one hour, so a very slow upload may not fit.**, **TikTok lost track of the upload.**, **TikTok no longer knows this upload.**, **TikTok's record of the upload doesn't match what was sent.** | tries again, from the start. TikTok has no way to pick an upload up again |
| **TikTok refused part of the upload (HTTP ...).** | fails |
| **TikTok couldn't take part of the upload (HTTP ...).** | tries again |
| **TikTok couldn't report on the upload (...).** | fails |
| **TikTok had a problem processing the video.** | tries again: it's sent again |
| **TikTok doesn't support this video's format.**, **This video's length is outside TikTok's limits.**, **TikTok doesn't support this video's frame rate.**, **TikTok doesn't support this video's picture size.** | fails. The same file would fail the same way |
| **The creator removed this app's access to TikTok during processing.** | fails |
| **TikTok flagged this upload as risky.** | fails |
| **TikTok couldn't process the video, and didn't say why.**, **TikTok couldn't process the video (...).** | fails |

## Re-encoding

| | |
|---|---|
| **Re-encoding wouldn't have made this smaller, so the original was sent.** | not a fault: the original MP4 was sent |
| **This video already fits that size, so the original was sent.** | not a fault: the original MP4 was sent |

Re-encoding faults are listed in [Compressing and re-encoding](compressing-and-re-encoding.md#when-it-cant).

← [The command line](command-line.md) · [Contents](README.md) · [Your data](your-data.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
