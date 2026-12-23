<p align="center">
  <a href="https://strongthium.com" title="Strongthium Labs"><img src="https://raw.githubusercontent.com/strongthium/.github/main/profile/banner-2200x440.png" alt="Strongthium Labs: Take back control of your internet."></a>
</p>

[video-dispatch](../README.md) › [Manual](README.md) › Edit

# Edit

Cut videos into clips, trim them, put them in order, fade and zoom them, slow them down or speed them up, lay music and
other sounds over them, put words on top, and save it all as one new MP4. The files in an edit are only ever read: what
you make is a new file.

![Edit, with the second clip chosen, slowed to 50% and its sound turned up](edit.png)

It all works with Windows' own media tools, unless FFmpeg is chosen under [Settings](settings.md).

## The page

| | |
|---|---|
| The preview | the edit at the playhead, in the shape it's saved at. **Drop videos here, or choose Add videos.** while it's empty |
| The settings beside it | what can be set for the clip, sound or words chosen on the timeline. **Nothing chosen** and **Choose a clip, sound or words on the timeline to change it.** until one is |
| **Play** (Space) | plays the edit with its sounds, or pauses it |
| The time | where the playhead is, and how long the edit is, such as **0:13.0 / 0:44.6** |
| **Undo** (Ctrl+Z), **Redo** (Ctrl+Y or Ctrl+Shift+Z) | every change, up to 100 back. Dragging a slider, or typing in a box, is one change |
| **Split** (S) | cuts the clip under the playhead in two, and chooses the second half |
| **Delete** (Delete or Backspace) | takes out what's chosen. Its file isn't touched |
| The timeline | a ruler, then three lines: the clips, the sounds, and the words |
| **Videos** | adds videos at the end, from **Add videos**, which takes several at once |
| **Sound** | lays music or another sound over the edit from the playhead, from **Add sound** |
| **Words** | puts words over the picture from the playhead, for three seconds |
| The line beside them | what's chosen: for a clip, which part of its video it uses (**ridge-walk.mp4: 0:02.0 to 0:09.0 of its 0:47.0**), for a sound, which part and where it starts in the edit, for words, when they show. With nothing chosen: **Click a clip, sound or words to choose it. Drag to move it, or drag its edges to trim it.** |
| The magnifier and slider | how close the timeline is, from about 8 to 400 pixels a second. The first time an edit is shown, all of it fits |
| **Save video…** | saves the edit as one new MP4. See below |

## The timeline

Each clip shows its pictures, its name, how long it lasts in the edit, and **zoom 160%**, **speed 50%** or **muted**
when it's been changed that way. A fade is a shaded corner whose slope is the fade, and a crossfade is a pale band where
the clip overlaps the one before. Each sound shows its name and volume, with a line for how loud it is along its length,
fades included. Any part of a sound past the end of the edit is darker, because it isn't heard.

| | |
|---|---|
| Click a clip, sound or words | chooses it, and its settings show beside the preview. Clicking away from its edges also moves the playhead there |
| Click anywhere else on the timeline | moves the playhead there. Drag to move it along |
| Drag a clip | moves it among the others. A line shows where it will land |
| Drag a sound or words | moves it along the timeline |
| Drag the edge of a clip, sound or words | trims it. The pointer becomes a double arrow over an edge, and the chosen one has grips on its edges. The preview shows the picture at a clip's edge as you drag |
| Drag the preview | moves what's in view of the chosen clip, when it's zoomed in |

Nothing is shorter than a tenth of a second: trimming stops there, and a split that would leave less isn't made.

## Adding videos, sounds and words

| | |
|---|---|
| Videos dropped on the page from Explorer | go among the clips where they're let go, or at the end if they're let go off the timeline |
| Sound files dropped on the page (MP3, WAV, M4A, AAC, WMA and FLAC) | go where they're let go on the timeline, or at the playhead |
| Videos dropped on the sounds' line | go there for their sound |
| **Sound** | lists **Sounds**, **The sound of a video** (MP4, MOV, M4V and WMV) and **All files**. Several sounds go one after another, from the playhead, or from the start if the playhead is at the end |
| **Words** | adds **Your words here**, chosen and ready to type over, at the bottom in white. With less than three seconds left after the playhead, they end where the edit does |
| **Edit**, on [New post](new-post.md) | starts again with that one video. **Undo** brings back the edit there was |

A file Windows can't read says so: **holiday.xyz couldn't be read as a video. Windows may not know its format.**, or
**as a sound**.

## A clip

![Edit, with words chosen](edit-words.png)

| | |
|---|---|
| **Its sound** | how loud the clip's own sound is, from silent to 400% |
| The list under it | how its sound is evened out first. See below |
| **Speed** | from 25% to 400%. **Normal** until it's changed |
| **Lasts** | how long the clip lasts in the edit. Type a length, such as `60`, `12.5` or `1:00`, and press Enter or leave the box, and the speed changes to fit. A 30-second clip set to last a minute plays at 50%, each frame shown twice |
| **Its sound changes speed with it**, **Its sound keeps its own speed** | show once the speed has been changed. See below |
| **Fade in from black**, **Fade out to black** | up to 3 seconds each, picture and sound together. **Off** at nothing |
| **Crossfade from the clip before** | up to 3 seconds, for every clip but the first. It plays the two clips at once, so it makes the edit that much shorter, and it's never more than half the shorter of the two |
| **Zoom** | from 100% to 400%. Once it's past 100%: **Drag the picture to choose what's in view.** |

**Changing a clip's speed.** Once the speed has been changed, by the slider or **Lasts**, a question titled
**Its sound** asks whether the clip's sound should change with it, if it has sound to hear and you haven't said yet:

| | |
|---|---|
| **Yes** | the sound stays in step with the picture, and sounds deeper when it's slowed and higher when it's sped up |
| **No** | the sound plays at its own speed from the start of the clip, so it ends before the picture does when the clip is slowed, and is cut off where the picture ends when it's sped up |

The choice stays beside the speed, to change later.

With Windows' tools, only MP4 and MOV videos can change speed. Saving an edit that changes another kind's speed says
so, and that FFmpeg can do it.

## A sound

| | |
|---|---|
| **Volume** | from silent to 400% |
| The list under it | how it's evened out first. See below |
| **Fade in**, **Fade out** | up to 10 seconds each |

**To hear only this, turn the clips' own sound down. Above 100% is heard in the saved video; the preview stops at
100%.**

## Words

| | |
|---|---|
| The box | the words. Enter starts a new line |
| **Top**, **Middle**, **Bottom** | where they go |
| **Small**, **Medium**, **Large** | how big they are |
| **White**, **Yellow**, **Black** | their colour |
| **Box behind the words** | a box behind them: dark behind white or yellow words, light behind black ones |
| **Shown for** | from half a second to 15 seconds |

## Louder and quieter

Volume goes from silent to four times as loud. Each clip's and sound's sound can be evened out first:

| | |
|---|---|
| **As recorded** | left as it is |
| **As loud as it can be** | the whole of it turned up or down until its loudest moment is just under full. Nothing is made more than 20 times louder, so near-silence doesn't become hiss |
| **Evened out, as for speech** | its loud parts turned down and then the whole of it turned up, so quiet and loud parts end up closer together |

Whatever is turned up, the finished mix goes through a limiter: sound louder than there's room for is held just under
full instead of clipping into distortion.

## The preview

Paused, the preview is the exact frame from the video, with zoom, fades, crossfades and words drawn as saving draws
them. Frames come from Windows' own player, so dragging the playhead keeps up.

Playing, it plays the clips one after another at their speeds, and opens the next video a moment before a cut to it. A
crossfade shows the next clip's first picture fading in, rather than that clip moving. The preview can't play sound
louder than it was recorded, or a clip's sound at its own speed while its picture plays at another, so those are heard
only in the saved video.

Keys work while the page has the keyboard, and not while you're typing in a box:

| | |
|---|---|
| Space | play or pause |
| ← and → | a frame back or on. With Shift, a second |
| Home, End | the start, the end |
| S | split |
| Delete, Backspace | take out what's chosen |
| Ctrl+Z | undo |
| Ctrl+Y, Ctrl+Shift+Z | redo |

A slider or list that has the keyboard keeps the arrows, Home and End for itself.

## Saving

**Save video…** asks where, in **Save the edit as a video**. It suggests the first clip's folder, and its name with
` edited` added, such as `ridge-walk edited.mp4`, and asks before it replaces a file that's there.

| | |
|---|---|
| The new file | an MP4 at the first clip's picture size and frame rate. A clip of another shape fits inside it, with black bars. If the first clip's size can't be read, it's 1920 x 1080 |
| Its quality | high, since it may well be compressed again before it's sent. A key frame every two seconds lets players jump about in it |
| While it saves | a bar shows how far it's got, and **Stop** stops it. Nothing on the page can be changed until it's done |
| Done | **Saved as ridge-walk edited.mp4.**, with **Use in New post**, which takes it to [New post](new-post.md), and **Show in folder**, which opens Explorer on it |
| Stopped | **Stopped. Nothing was saved.** |

It's written as `<name>.part.mp4` beside its final name first, so a stop leaves nothing half made. While it saves, a
folder named `<name>.part-files` beside it holds the sound and the pictures of words it's working from, and it's removed
when it's done.

It won't save over one of the edit's own files: **That's one of the files in this edit. Choose another name, so it
isn't written over.** If a file in the edit has gone: **ridge-walk.mp4 can't be found. Put it back, or take it out.**
Windows' tools and FFmpeg say in words what stopped them, such as a format Windows doesn't read, and suggest the other.

## Kept for next time

The edit is kept as it is after every change, and is there the next time the program starts. It holds where its files
are, which parts are used, their settings and the words, never the videos themselves. If a file has gone by then:
**ridge-walk.mp4 can't be found. Put it back, or take it out, before saving.**

← [New post](new-post.md) · [Contents](README.md) · [Queue](queue.md) →

<!-- strongthium-links -->

---

<p align="center"><sub>
<b>Strongthium open-source tools:</b> <a href="https://github.com/strongthium/cd-keeper">CD Keeper</a> · <a href="https://github.com/strongthium/emudhra-security-patch">eMudhra Security Patch</a> · <a href="https://github.com/strongthium/folder-size">Folder Size</a> · <a href="https://github.com/strongthium/health-reminder">Health Reminder</a> · <a href="https://github.com/strongthium/host-dossier">Host Dossier</a> · <a href="https://github.com/strongthium/music-id">Music ID</a> · <a href="https://github.com/strongthium/outbound-watch">Outbound Watch</a> · <a href="https://github.com/strongthium/paste-file">Paste File</a> · <a href="https://github.com/strongthium/raw-convert">RAW Convert</a> · <b>Video Dispatch</b> · <a href="https://github.com/strongthium/webdav-server">WebDAV Server</a> · <a href="https://github.com/strongthium/which-windows">Which Windows</a> · <a href="https://github.com/strongthium/word-link">Word Link</a><br>
<b>More from Strongthium:</b> <a href="https://strongthium.com/linux-server-firewall">Guard</a> · <a href="https://strongthium.com/self-hosted-mail-server">Mail</a> · <a href="https://strongthium.com/self-hosted-live-chat">Chat</a> · <a href="https://strongthium.com/windows-ssh-client">Remote</a> · <a href="https://strongthium.com/twilio-sms-desktop-app">SMS</a> · <a href="https://strongthium.com/time-tracking-invoicing-software">Work</a> · <a href="https://strongthium.com/windows-registry-editor">Registry</a> · <a href="https://strongthium.com/cfml-server">DotCF</a> · <a href="https://strongthium.com/self-hosted-music-server">Music</a> · <a href="https://strongthium.com/video-conferencing-dial-up-modem">Convey</a><br>
<a href="https://strongthium.com">Strongthium Labs</a> · Take back control of your internet.
</sub></p>
