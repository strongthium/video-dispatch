<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Queue

# Queue

Every video queued under [New post](new-post.md), as one job for each platform, newest first. Uploads run while the
program is open. If you close it, they carry on the next time you open it.

![The queue: one video uploading, one waiting out YouTube's daily quota, and one in the creator's TikTok inbox](queue.png)

## How the queue runs

Each platform has its own line, which sends one video at a time, oldest first. So one stuck platform never holds up the
other, and a video going to both is sent to each in its own time.

Before a video is sent, it's re-encoded if [**Before sending**](compressing-and-re-encoding.md) asked for that. Then
it's uploaded, and the platform is asked how it's getting on until it's done:

- YouTube is asked every 5 minutes while it processes the video. If it still hasn't finished after 3 days, the job
  fails with **YouTube still hasn't finished processing this video after 3 days. Check on it there.**
- TikTok is asked every 15 minutes whether the draft in your inbox has been posted. After 7 days it stops asking, and
  the job stays, for you to mark it posted.
- A video with a playlist is added to it once YouTube has it. If that fails, the video is still fine, and the job says
  **The video is fine, but it wasn't added to the playlist:** and why.

## Each job

| | |
|---|---|
| The title | the YouTube title, or the file's name for TikTok |
| The line under it | the platform and the file, such as **YouTube · summit.mp4** |
| The state | what it's doing now. See below |
| The bar | how far the upload or the re-encoding has got. It moves back and forth while the platform is processing the video |
| The note under it | why it's waiting or failed, or anything else worth knowing, in red when something's wrong. See [Messages](messages.md) |
| **Caption to paste in TikTok** and **Copy** | while a TikTok draft waits in your inbox. **Copy** puts the caption on the clipboard |
| **Open in YouTube Studio** | once YouTube has the video: opens it in YouTube Studio, in your browser |

## Every state

| | |
|---|---|
| **Waiting its turn** | queued, and waiting for its platform's line |
| **Re-encoding: 40%** | being made into an MP4 before it's sent |
| **Getting it ready** | about to be sent, with nothing to re-encode. It passes at once |
| **Uploading: 266.0 MB of 700.0 MB** | being sent |
| **YouTube is processing it**, **TikTok is processing it** | the platform has the whole file, and is working on it |
| **Waiting in your TikTok inbox. Open TikTok to finish the post.** | the draft is in your TikTok inbox. Open TikTok, finish the post, and paste the caption |
| **Trying again at 14:05**, **Trying again on 2026-11-20 03:00** | waiting out a dropped connection or a platform's limit. **at** for today, **on** with the date for another day |
| **Waiting to try again** | the same, with no time to show |
| **Connect your YouTube account again, under Accounts** | the sign-in ended. The platform's line is paused until it's connected again |
| **Uploaded and processed** | YouTube has finished with it |
| **Posted** | the TikTok draft was posted, by you in TikTok, or marked with **I've posted it** |
| **Failed** | it can't go any further as it is. The note under it says why |
| **Cancelled** | stopped before the platform had it. Nothing was posted |
| **No longer followed. The video is still on YouTube.** | stopped after the platform had it. The video is still there |

![The rest of the queue: a TikTok draft waiting, a job that failed, and one that's finished](queue-more.png)

## Every button

Only the buttons that fit a job's state are shown.

| | |
|---|---|
| **I've posted it** | while a TikTok draft waits in your inbox: you've finished the post in TikTok, so the job is **Posted** |
| **Try now** | while it's waiting to try again: tries now, and its platform's line stops waiting out a limit |
| **Check now** | while the platform is processing it, or a TikTok draft waits: asks the platform now rather than at the next check |
| **Try again** | after it failed or was cancelled before the platform had it: queues it again, with its tries counted from nothing |
| **Check again** | after it failed or was cancelled once the platform had it: asks the platform about the video it has. It's never sent again |
| **Cancel** | stops a job the platform doesn't have yet, even mid-upload. Its tip says **Stops this job. Nothing has been posted.** |
| **Stop following** | the same, once the platform has the video. Its tip says **The video stays on YouTube. This only stops following it.** Stopping can't take the video back, so the button doesn't say **Cancel** |
| **Remove** | once a job has ended (posted, uploaded, failed or cancelled): takes it off the list, along with anything kept for it, such as a re-encoded copy |

## When things go wrong

| | |
|---|---|
| **A connection that drops** | the job waits and tries again, after 1 minute, then 2, 4 and so on up to an hour, and up to a quarter more each time. It fails after 5 tries for YouTube, and 3 for TikTok, whose every new try may count against its limit. A YouTube upload carries on from where it got to |
| **A platform's limit** | that platform's line waits it out: until midnight Pacific time for YouTube's daily quota, and 24 hours for YouTube's daily limit on a channel's uploads, TikTok's 5 pending shares in 24 hours and its limit on an account's posts in 24 hours. **Try now** asks straight away |
| **A sign-in that ended** | that platform's line pauses, and a red note at the top says **YouTube uploads are paused until the account is connected again, under Accounts.** Connecting it again under [Accounts](accounts.md) starts it again where it was |
| **A file that changed after queueing** | the job fails with **The video file has changed since it was queued. Queue it again to post the new version.**, rather than upload a mix of old and new |
| **A video the platform already has** | is never sent again by hand. **Check again** only asks about it, and **Stop following** says plainly that it stays there |

All the notes a job can show are listed in [Messages](messages.md).

## Closing the program

Closing while a video is uploading asks first: **A video is uploading. If you close now, YouTube uploads carry on from
where they were the next time you open this, and TikTok uploads start over. Close anyway?** TikTok has no way to pick an
upload up again.

Jobs are kept as they are. The next time the program starts, an upload or re-encoding that was cut off starts its turn
again, and counts as a try. YouTube picks up its own upload where it was, and a platform that already had the video is
asked about it.

## At the top

A red note at the top of the page tells of anything wrong with the queue as a whole:

| | |
|---|---|
| **TikTok uploads are paused until the account is connected again, under Accounts.** | see above |
| **A change to the queue couldn't be saved, so it may be lost if the app closes:** and why | a job's file couldn't be written. See [Your data](your-data.md) |
| **1 saved job couldn't be read, and were set aside. The rest are fine.** | a job's file was damaged. It's renamed to end in `.damaged`, and left where it was |

With nothing queued: **Nothing here yet. Videos you queue under New post show up here.**

![The queue, in the dark theme](queue-dark.png)

← [Edit](edit.md) · [Contents](README.md) · [Presets](presets.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
