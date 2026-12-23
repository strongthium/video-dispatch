<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Accounts

# Accounts

One TikTok account and one YouTube channel, each signed in through an app of your own. **Video Dispatch has no server.
You register your own TikTok and Google apps, and your keys and sign-ins stay in Windows Credential Manager.**

![Accounts, with TikTok connected](accounts.png)

How to register the apps is in [Registering your apps](registering-your-apps.md).

## Each card

| | |
|---|---|
| The platform and its state | **Enter your app's keys to begin**, **Not connected**, **Connected as** and the TikTok name or YouTube channel, or **The sign-in has expired or was revoked. Connect again.** |
| **Connect** | opens your browser at the platform's sign-in, for you to approve. Once there are keys, and not before |
| **Connect again** | the same, for an account that's connected or whose sign-in ended |
| **Cancel sign-in** | while it waits for the browser: stops waiting. **Sign-in canceled.** |
| **Disconnect** | ends the sign-in at the platform too, and forgets it here |
| **Your app's keys** | what the platform needs, and a link to its console: **Open TikTok for Developers** or **Open Google Cloud credentials** |
| **Client key**, **Client secret** (TikTok) | both from your TikTok app's **Credentials** |
| **Client ID**, **Client secret (optional)** (YouTube) | from your Google project's desktop client. Google doesn't need the secret |
| **Save keys** | keeps them in Windows Credential Manager. **Keys saved in Windows Credential Manager.** |
| **Remove keys** | forgets them, once the account isn't connected. **Keys removed.** |
| **Add videos to playlists** (YouTube) | see below |

The TikTok card also shows the redirect URI to give TikTok, `http://127.0.0.1:*/callback/`, in a box to copy from.

**A saved secret is never shown back.** The secret box stays empty, with **A secret is saved. Leave this empty to keep
it.** under it. Leave it empty to keep the saved one when you save the keys again, or type a new one. Keys for a
different client ID don't keep the old secret.

**Keys can't be changed while connected**, because new keys would drop the sign-in without ending it at the platform:
**Disconnect to change the keys.**

## Connecting

1. Enter the keys and press **Save keys**.
2. Press **Connect**. Your browser opens at TikTok's or Google's sign-in, and the card shows **Finish signing in, in
   your browser.**
3. Approve it. The browser shows **Sign-in received. You can close this tab and return to video-dispatch.**, and the
   card shows **Connected as** and your name or channel.

The program waits for the browser on `127.0.0.1`, on a port of its own choosing, for 5 minutes. After that:
**Sign-in timed out. Try connecting again.** If you turn it down in the browser, the browser shows **Sign-in was not
completed. Return to video-dispatch for details.**, and the card **The TikTok sign-in was canceled or
denied.**

Uploads waiting for this account carry on as soon as it's connected.

## Playlists

**Add videos to playlists** is off unless you tick it. Adding a video to a playlist needs a broader YouTube permission
(`youtube.force-ssl`), which also allows deleting videos, comments and captions, so it's asked for only when it's
ticked. The text under it says so: **Adding videos to playlists needs a broader YouTube permission, which also allows
deleting videos, comments and captions. Leave this off if you don't use playlists. Turning it on later means connecting
again.**

![The YouTube card, connected with playlists](accounts-youtube.png)

| | |
|---|---|
| Ticked while connected without it | **Connect again to grant this permission.** Google can't add a permission to a sign-in from a desktop program, so it's a new sign-in |
| Unticked while connected with it | **To give up this permission, disconnect, which revokes it, then connect again.** **Connect again** is greyed out until you do, so the broader sign-in isn't left alive at Google |
| Not granted at the sign-in | **Connected, but the playlist permission wasn't granted, so playlists stay off.** |

## Disconnecting

**Disconnect** asks the platform to end the sign-in, then forgets it here. **Disconnected.** If the platform can't be
told: **Removed from this computer, but TikTok couldn't be told. To end its access fully, remove the app on TikTok's
site.**, with a link: **Open TikTok's settings** (`https://www.tiktok.com/setting`), or
**Open your Google account's permissions** (`https://myaccount.google.com/permissions`).

## When a sign-in ends

TikTok's sign-ins last up to a year. Google ends a sign-in after 7 days while your Google app is in
**Testing**, and after six months unused. When one ends, the card says **The sign-in has expired or was revoked.
Connect again.**, that platform's uploads pause on the [Queue](queue.md), and [New post](new-post.md) says
**Your YouTube sign-in has ended. Connect the account again.** Press **Connect again**.

## Messages

| | |
|---|---|
| **Enter the client ID from your app registration.** | **Save keys** with the first box empty |
| **TikTok requires a client secret.** | **Save keys** on the TikTok card with no secret, and none saved |
| **Windows couldn't open your browser for the sign-in.** | Windows didn't start a browser for the sign-in page |
| **Sign-in didn't grant every permission the app needs. Missing:** and the permissions | a permission was left out on the platform's consent page. Connect again to grant it |
| **This Google account has no YouTube channel. Create one on YouTube, then connect again.** | uploads need a channel |
| **Couldn't reach TikTok.**, **Couldn't reach YouTube.** | no connection to the platform |
| **Couldn't read the Windows Credential Manager entry.** (or write, or delete) | Windows wouldn't read, save or delete a key. See [Your data](your-data.md) |

← [Presets](presets.md) · [Contents](README.md) · [Settings](settings.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
