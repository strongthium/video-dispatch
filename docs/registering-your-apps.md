<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Registering your apps

# Registering your apps

`video-dispatch` has no server to hold a shared key, and a client secret can't be kept secret in open source. So each
user registers their own TikTok app and Google project, and enters their keys under [Accounts](accounts.md). Your
videos then go from your PC straight to TikTok and Google, under your own apps.

These steps come from each platform's documents, read on 2026-11-01. Their consoles change, and the steps haven't
been walked through on a real account yet. What the program relies on from those documents is in
[Platform notes](platform-notes.md).

## TikTok

1. Sign up at [TikTok for Developers](https://developers.tiktok.com/). Click your profile icon, then **Manage apps**,
   then **Connect an app**, and choose the app's owner. TikTok advises an organization rather than an individual for
   real integrations.
2. Fill in the app icon (1024 x 1024), name, category and description. Under **Platforms**, choose **Desktop**, which
   asks for a website address.
3. Under **Products**, click **Add products**, and add **Login Kit** and the **Content Posting API**.
4. In Login Kit, add this redirect URI exactly. The `*` is a wildcard port, because the program listens on a random
   one each time you connect:

   ```
   http://127.0.0.1:*/callback/
   ```

   The TikTok card under **Accounts** shows it too, in a box to copy from.
5. Under **Scopes**, add `user.info.basic` and `video.upload`.
6. Copy the **Client key** and **Client secret** from **Credentials** into the TikTok card under **Accounts**. TikTok
   needs both.
7. Apps created since September 2024 must verify their website, terms of service and privacy policy addresses. That's
   under **URL properties**, then **Verify properties**.
8. Under **App review**, explain how you use each product and scope, upload a demo video, and click
   **Submit for review**. An app must be approved for `video.upload`.

**Open TikTok for Developers** on the TikTok card opens `https://developers.tiktok.com/apps/`.

**TikTok may refuse this.** Its [Content Sharing Guidelines](https://developers.tiktok.com/doc/content-sharing-guidelines)
say a utility tool for accounts you or your team manage isn't acceptable, and they don't cover apps that each user
registers. If yours is refused, untick **Post to TikTok** on [New post](new-post.md) and use YouTube alone.

TikTok also has a **Sandbox** mode, switched at the top of the app page, for trying things without review, on up to 10
accounts you own. Its documents say it offers no Content Posting API access for public videos, and don't say whether
inbox uploads work. So it's worth trying, but it isn't known to work.

## Google (YouTube)

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project or choose one.
2. In the [API Library](https://console.cloud.google.com/apis/library), find **YouTube Data API v3** and enable it.
3. Set up the OAuth consent screen, with an external audience if you're asked. While the app's status is **Testing**,
   add your own Google account as a test user on the **Audience** page.
4. On the [Clients](https://console.cloud.google.com/auth/clients) page, click **Create client**, choose
   **Desktop app**, name it, and click **Create**. There's no redirect address to enter: a desktop client signs in
   through a local address on a random port.
5. Copy the client ID, and the secret if you like, into the YouTube card under **Accounts**. Google lists the secret as
   optional for desktop clients, and so does the card: **Client secret (optional)**.

**Open Google Cloud credentials** on the YouTube card opens `https://console.cloud.google.com/apis/credentials`.

The program asks Google for `youtube.upload` and `youtube.readonly`, and for `youtube.force-ssl` only when
**Add videos to playlists** is ticked under [Accounts](accounts.md).

**Move it out of Testing.** While it's in Testing, Google ends your sign-in after 7 days, and you'd have to connect
again each week. To stop that, click **Publish app** on the Audience page. Google's rules for a published app then
apply:

- An app that hasn't been verified shows an "unverified app" warning at sign-in, and at most 100 people can ever sign
  in to it.
- Google says verification is optional for an app for your personal use with under 100 users, who may click through
  the warning.
- Google's documents conflict on whether uploads from an unverified project stay private. So the program compares the
  privacy YouTube reports with the one you chose, and the job says so if they differ (see [Messages](messages.md)).

A Google project gets 100 video uploads a day through YouTube's API, and its quotas reset at midnight Pacific time.
Your channel may have a daily limit of its own. The [Queue](queue.md) waits out either.

← [Installing](installing.md) · [Contents](README.md) · [New post](new-post.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
