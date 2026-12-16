# KPlayer

**A clean, free video player for Windows and macOS, with no ads.**

English · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2011%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/kplayer?lang=en)

![KPlayer screenshot](images/kplayer-en.webp)

## Overview

KPlayer is a video and music player with no ads and no clutter. It is built on the open-source media engine **libmpv**, so it plays 38 formats out of the box — 23 video, 12 audio and 3 playlist formats — without installing any codecs.

The window shows only the video; the controls appear at the bottom only when you move the mouse. Drop a file on the window and it starts playing, and when you open one episode of a series, the following episodes in the same folder are queued up in order.

Every keyboard shortcut and mouse action can be changed, and subtitles can be styled in detail, down to the font, color, outline and position.

## Features

- **38 formats** — 23 video formats including MP4, MKV, AVI, MOV, WMV, WebM, TS, M2TS, VOB and RM/RMVB; 12 audio formats including MP3, FLAC, AAC, M4A, WAV, OGG, Opus, WMA, APE and DSF; and 3 playlist formats (M3U, M3U8, PLS).
- **No codecs to install** — everything needed for playback is included.
- **Hardware acceleration** — keeps high-resolution video smooth.
- **Drag and drop** — drop on the main window to replace the list and play right away, or on the playlist window to add to the list. Drop a folder and only its media files are added.
- **Next episodes added automatically** — opening a file queues the related files in the same folder (Episode 1, Episode 2…) in order.
- **Playlist** — drag to reorder, repeat (all or one), shuffle, and the list is remembered after you close the program.
- **Subtitles** — reads SMI, SRT, ASS, SSA, VTT, SUB/IDX and SUP subtitles and loads subtitle files containing the video's name automatically. Show/hide, track switching, font, size, color, bold, outline, shadow, position and alignment, and automatic subtitle language selection based on the interface language. Drop a subtitle file on the window to add it to the current video right away.
- **Automatic subtitles** — transcribes the speech in videos and music that have no subtitles and saves it as a subtitle file (SRT). Sign in with a ChatGPT account and it can also translate them into the language you want.
- **Playback control** — chapter skipping, frame stepping, speed (0.25×–4.0×, adjustable step, can carry over to the next file), video rotation, screenshots (JPG/PNG).
- **Resume** — remembers your position in each file, so opening it again picks up where you left off. The file you were last watching is also selected when you start KPlayer again.
- **A-B repeat** — press `[` at the start and `]` at the end to loop just that section. The section is marked on the progress bar, and you can move its start and end one frame at a time.
- **Play backward** — turn it on from the right-click menu and the video runs in reverse.
- **Keyboard media keys** — the play/pause, stop, next and previous keys work even while you use another program.
- **Info panel** — press `TAB` to see file, codec, resolution, frame and audio details at a glance.
- **Volume normalization** — narrows the gap between quiet and loud sounds (adjustable strength). You can also choose the audio output device.
- **Music playback** — music without cover art is shown as a spinning record with the track title.
- **Super resolution (VSR)** — on NVIDIA RTX and Intel graphics, sharpens small videos as they are scaled up to the window size.
- **Custom shortcuts and mouse** — assign keys for 36 actions, add your own shortcuts that seek or change the volume or speed by the amount you want, and choose what click, double-click, middle button, wheel and the back/forward buttons do.
- **File associations** — register file types one by one in Settings and open the Windows default app picker directly.
- **Clean look** — borderless dark window, always on top, remembers window position and size. You can choose how quickly the top bar and the control bar disappear, keep them always visible, or hide them completely.
- **23 languages** — available in 23 languages including Korean, English, Japanese and Chinese (Simplified and Traditional); in Arabic the layout switches to right-to-left.

## Download / Installation

| Package | Link |
|---|---|
| Installer | [Download](https://down.kilho.net/kplayer?lang=en) |
| Portable (ZIP) | [Download](https://down.kilho.net/kplayer?lang=en&nosetup) |
| macOS (dmg) | [Download](https://down.kilho.net/kplayer?lang=en&mac) |

For the portable version, extract the ZIP anywhere and run `KPlayer.exe`. For macOS, open the dmg and drag KPlayer to the Applications folder. The screens and menus in this document are based on the Windows version.

After installation, the installer associates common files such as MP4, MKV, AVI, MOV, WMV, WebM, TS, MP3, FLAC, M4A and WAV with KPlayer. The portable version leaves associations alone; register the ones you want under Settings → **File types**.

## Usage

### Getting started

1. When you start KPlayer, the start screen shows the **KPlayer logo** in the middle.
2. Drag a video or music file onto the window. You can also click the logo or press `Ctrl+O` to pick a file.
3. Playback starts right away. Move the mouse and the controls appear at the bottom; leave it still for a moment and they fade out.
4. `Space` pauses, `←` `→` skip 5 seconds, `↑` `↓` change the volume. `Enter` or a double-click goes full screen, and `ESC` brings you back.
5. The playlist button at the bottom right opens the playlist window, and the gear button next to it opens Settings.

### The window

**Player window**

| Element | What it does |
|---|---|
| Top bar | The file playing, as `folder name > file name [position/total]`. On the right: pin (always on top) · minimize · full screen · close |
| Progress bar | Click or drag to seek. Hover to see a preview of the scene and the time at that point; chapter marks appear if the file has chapters |
| ⏮ ▶ ⏭ | Previous file / play-pause / next file |
| Speaker | Click to mute. Hover to slide out the volume bar |
| Time | Current position / total length |
| Subtitles | Show/hide subtitles. Dimmed for files without subtitles; click it and KPlayer asks whether to generate them |
| Gear | Settings |
| List | Open/close the playlist window |

Drag anywhere on the window to move it, and drag an edge to resize it. Hold `Shift` while dragging an edge to resize while keeping the video's aspect ratio. When you change the volume or speed, the new value shows briefly in the middle of the screen.

**Right-click menu**

| Menu | What it does |
|---|---|
| Open file / Open folder | Pick a file or folder, add it to the list and play |
| Screen size | 50% · 100% · 150% · 200% of the video size, Full screen, Full screen (stretched) |
| A-B repeat | Set A-B start · Set A-B end · Clear A-B repeat |
| Rotate video | Turns the video 90° clockwise |
| Play backward (experimental) | Plays the current file in reverse (choose it again to return to normal) |
| Playlist / Settings | Opens the playlist window or the Settings window |
| Created by Kilho | Opens the website |
| Exit | Closes the program |

**Playlist window**

| Button | What it does |
|---|---|
| Repeat | Cycles No repeat → Repeat all → Repeat one |
| Shuffle | Turns shuffle on/off |
| + | Add — File / Folder |
| − | Remove — Selected files / Unselected files / All items / Missing files |
| Magnifier | Search playlist — shows only the items containing what you type |

Double-click an item to play it; the `Delete` key removes the selected items from the list (the files themselves are not deleted). The item that is playing is shown in a different color. As soon as the playlist window opens, you can pick an item with the arrow keys and play it with `Enter`.

### How to…

**Watch a series from episode 1 in order**
Just open one episode. KPlayer looks in the same folder for files whose names continue with a number (`Episode 1`·`Episode 2`, `S01E01`·`S01E02` and so on) and adds them to the list in numeric order — `2` comes before `10`. If you open episode 3, the list starts at episode 1 but playback starts at episode 3.
- Files that share the beginning of the name, such as `Movie` and `Movie 2`, come along even without episode numbers.
- Opening a video does not pull in music files from the same folder, and opening music does not pull in videos.
- To add every file of the same kind in the folder, set Settings → **General → Auto-add files in folder** to **All files**; to add only the file you opened, set it to **Off**.

**Start a fresh list / add to the end of the list**
Drop files on the **main window** and the current list is cleared and replaced with the dropped files, which start playing right away. Drop them on the **playlist window** and they are added after the existing list while the current video keeps playing. If nothing is open, playback starts from the first one added. A file already in the list is never added twice.

**Add a whole folder**
Drag a folder onto the window, or right-click → **Open folder**. KPlayer searches subfolders too and adds only the files it can play; images, documents and other files are skipped automatically.

**Open several files from File Explorer**
Select several files in File Explorer and press Enter: they all go to a single KPlayer window, the first file plays and the rest are added to the list. What happens when KPlayer is already open is set under Settings → **General → If already running**.
- **Play in running player** (default) — the newly opened file plays in the window that is already open.
- **Add to running playlist** — keeps playing what you were watching and only adds to the list. Handy for collecting songs while you listen.
- **Allow multiple** — opens a new window for each file. Use it to compare two videos side by side.

**Open M3U or PLS playlist files**
Open or drop a playlist file and the tracks listed inside are added to the list and play from the first one. Paths written relative to the playlist file's location work, and so do playlists saved in Notepad with non-English names.

**Shuffle your music**
Turn on the **Shuffle** button in the playlist window. No track repeats until the whole list has played; after a full cycle the list is reshuffled and playback continues. The previous button (⏮) goes back through the order you actually listened to. Hover over the button to see a description of the current mode.

**Repeat one track / loop the whole list**
Click the **Repeat** button in the playlist window to switch to **Repeat one** or **Repeat all**. Repeat one takes priority even when shuffle is on. With No repeat, playback stops at the end of the list, keeping the last frame on screen.

**Tidy up files you have finished watching**
Right-click an item in the playlist window → **Remove**. **Remove selected from list**, **Clear list** and **Remove missing files from list** only take items off the list, while **Delete file** moves the file itself to the Recycle Bin. **Delete file (with subtitles)** also moves the subtitle files with the same name. A confirmation appears first.
To clear away the file you are watching, press `Delete` in the player window. Once you confirm, the file moves to the Recycle Bin and the next file plays. Its subtitle files are left in place.

**Reorder the list**
Grab an item and drag it up or down. Select several items with `Ctrl` or `Shift` to move them together. Drag to the top or bottom edge and the list scrolls by itself.

**Keep files from a USB stick or network drive in the list**
Unplugging the drive does not remove its files from the list; those items are shown with their full path instead. When one comes up, a brief "File not found" notice appears on screen and KPlayer moves on to the next file. Reconnect the drive and the items return to normal on their own. To clear out files that are really gone, use **− → Missing files** in the playlist window.

**Keep the list for next time**
With Settings → **General → Save playlist** set to **Playlist + last file** (default), the list you had when you closed KPlayer comes back the next time, with the file you were watching selected. Even if you start KPlayer by double-clicking a file in File Explorer, that file plays, not the first track of the old list. To keep only the list, choose **Playlist only**; to start with an empty list every time, set it to **Off**.

**Pick up a video where you left off**
Just open the file again. KPlayer remembers your position in each file, plays from there and briefly shows a notice such as "Resuming at 12:34". You can switch between several videos and each one resumes on its own. A file you watched to the end starts from the beginning, and files shorter than 3 minutes are not remembered. To always start from the beginning, set Settings → **General → Resume where you left off** to **Off**.

**Turn subtitles on and off**
When a file has subtitles, they show from the start. Click the **subtitles button** at the bottom or press `V` to turn them off and on. Subtitle files in the same folder whose names contain the video's name (`movie.srt`, `movie.en.srt` and so on) are loaded automatically.
- To start with subtitles off, set Settings → **Subtitles → Show subtitles by default** to **Off**.
- Choose which subtitle files are loaded automatically under **Auto-load external subtitles** — **Same name only** · **Names containing the video name** (default) · **All subtitles in the folder** · **Off**.
- To use a subtitle file with a different name, drop it on the player window or the playlist window and it is added to the current video right away.
- If there are several subtitle tracks, switch with `J` / `Shift+J`.
- For MKV files with several tracks, KPlayer picks subtitles in the interface language first, then English. To prefer other languages, list them in order in **Preferred subtitle languages**, for example `ja,jpn,en,eng`.

**Create subtitles for a video that has none (automatic subtitles)**
When you play a file without subtitles, the subtitles button at the bottom is dimmed. Click it and choose **Yes**, and KPlayer transcribes the speech into subtitles. They appear on screen as they are made, so there is no need to wait for the end, and they are saved next to the video as `video-name.srt`, ready for next time.
- The first time, data files (2.4 GB) are downloaded once. To get them in advance, set Settings → **Subtitles → Auto-generate subtitles** to **On**.
- To translate into another language, set **Auto-generate subtitles** to **On**, click the gear next to it to open **Subtitle settings**, choose a language under **Translate to**, and **Sign in** with your ChatGPT account. No sign-in is needed if you don't use translation.
- It also works with audio files such as music and lecture recordings.
- Click the progress notice to cancel partway.

**Make subtitles easier to read, or change their size and position**
Under Settings → **Subtitles**, change the size, font, bold, text color, outline width and color, shadow, position and alignment. Type part of a name in the font box to narrow the list of installed fonts. Changes show on the player right away, so you can adjust while you watch. To move subtitles down into the black bar below the video, adjust **Position**.
For styled subtitles with effects (ASS), such as karaoke subtitles, set **Prefer subtitle file style** to **On** so they look the way the subtitle file intends.

**Watch lectures and meetings faster**
`C` speeds up, `X` slows down, and `Z` returns to 1.0×. The range is 0.25× to 4×, and the current speed shows briefly in the middle of the screen each time you change it.
- Choose how much each press changes the speed under Settings → **General → Speed step**: 0.1x (default), 0.25x or 0.5x.
- When you watch several lectures in a row, set **Keep playback speed** to **On** and the next file plays at the same speed.

**Find the exact scene you want**
`←` / `→` move 5 seconds, and `,` / `.` step one frame backward or forward. In videos with chapters, `Ctrl+←` / `Ctrl+→` jump between chapters, and the chapters are marked on the progress bar. For other steps, such as 1 or 30 seconds, add your own shortcut (see "Make shortcuts that move by the amount you want" below).

**Replay one scene or one passage over and over (A-B repeat)**
Press `[` where the section starts and `]` where it ends, and just that section loops. The section is shown in color on the progress bar, and `\` clears the loop. If you set only the end, the loop runs from the beginning to that point. The right-click → **A-B repeat** menu does the same, and the loop clears by itself when you move to another file.
To place the points more precisely, `Ctrl+[` / `Ctrl+]` move the start or end one frame earlier, and `Alt+[` / `Alt+]` one frame later. While paused, the frame at the moved point is shown, so you can adjust while you look.
Handy for hearing one sentence many times when studying a language, or looping a passage when practicing an instrument.

**Watch a video backward**
Right-click → **Play backward (experimental)** and the video runs in reverse from the current position. Choose it again to return to the normal direction; the next file always starts playing forward.

**Save a scene as an image**
Press `S` and the current frame is saved to your **Desktop** with a number added to the file name, like `movie.mp4-0001.jpg`. Change the folder and format (JPG/PNG) under Settings → **General → Screenshot**. The button on the right switches between JPG and PNG each time you click it. Choose PNG for lossless images.

**Watch in a small window while you work**
Click the **pin** button in the top bar and the window stays on top of other windows (the playlist window too). Shrink it and park it in a corner of the screen. Right-click → **Screen size → 50%** halves it to half the video size in one step.

Press `1` · `2` · `3` · `4` to resize the window to 50% · 100% · 150% · 200% of the video size at once. For videos shot in portrait, each press of `R` rotates the picture 90 degrees clockwise, and the window shape follows.

**Choose the window size when a video opens**
Choose under Settings → **General → Window size on play**.
- **Keep last size** (default) — the size you always use.
- **Fit to video size** — sizes the window to each video's original size. If that is larger than the screen, it shrinks to fit while keeping the aspect ratio.
- **Full screen** — starts in full screen as soon as a video opens.

The window position and size are remembered after you close KPlayer, and if that monitor has been disconnected, the window opens on a screen you can see.

**Fill the screen with a video of a different aspect ratio**
Right-click → **Screen size → Full screen (stretched)** stretches the video over the whole monitor with no black bars. Leaving full screen restores the original ratio. If you use it often, set the double-click to **Stretched full screen / restore** under Settings → **Mouse**.

**Keep the top bar and control bar always visible, or hide them completely**
Under Settings → **General**, set **Title bar** (the top bar) and **Control bar** each to **Auto-hide** (2, 1, 0.5 or 0.3 seconds; default 2), **Never show** or **Always show**. The bars stay while the mouse is over them. Choose **Always show** to keep the folder name and playback time in view, or **Never show** to see only the video even when you move the mouse. Notices such as volume and speed still appear with Never show.
With Auto-hide, seeking with keys such as `←` `→` briefly shows both bars with the current position, with no need to move the mouse.

**Control playback with your keyboard's media keys**
Your keyboard's play/pause, stop, next track and previous track keys work right away, even while you are looking at another program's window. Stop halts playback and goes back to the beginning. The volume pop-up shows the name of the file that is playing.

**Even out volume that jumps between videos**
**Volume normalization** is on by default: it raises quiet dialogue and tames loud effects. To narrow the gap further, set Settings → **Audio → Normalization strength** to **Strong**; to hear the original sound, set **Use volume normalization** to **Off**. The starting volume is set with **Default volume**.
Raising the volume while muted unmutes automatically.

**Send the sound to other speakers or headphones**
Choose a device under Settings → **Audio → Output device** and the sound switches right away. The default is **Auto**, which follows the Windows default device.

**Seek with the wheel instead of changing the volume (change mouse actions)**
Under Settings → **Mouse**, pick a function for Left button single click, Left button double click, Middle button click, Wheel up, Wheel down, Back button and Forward button. For example, set the wheel to **Seek forward / Seek backward**, a single click to **Play/Pause**, and the middle button to **Play next file**.

**Use keys you are used to**
Under Settings → **Shortcuts**, click the key box next to the action you want to change and press the key (or key combination). `Esc` cancels, and `Backspace` restores that action's default key. If another action already uses the key, KPlayer tells you and leaves it unchanged. You can also assign keys to **Playlist**, **Settings** and **Always on top**, which have no key by default. The key you hold to resize the window while keeping the aspect ratio (`Shift` · `Ctrl` · `Alt`) is also chosen on this card, under **Resize keeping aspect ratio**. The default shortcuts are:

| Key | Action |
|---|---|
| `Space` | Play/Pause |
| `Enter` | Full screen (`ESC` to exit) |
| `←` / `→` | Back / Forward 5 s |
| `Ctrl+←` / `Ctrl+→` | Previous / Next chapter |
| `,` / `.` | Previous / Next frame |
| `↑` / `↓` | Volume +5 / −5 |
| `M` | Mute |
| `Page Up` / `Page Down` | Previous / Next file |
| `V` | Show/hide subtitles |
| `J` / `Shift+J` | Next / Previous subtitle track |
| `S` | Screenshot |
| `X` / `C` | Decrease / Increase speed (by the speed step) |
| `Z` | Speed 1.0x |
| `[` / `]` / `\` | Set A-B start / end / Clear A-B repeat |
| `Ctrl+[` / `Ctrl+]` | A-B start / end −1 frame |
| `Alt+[` / `Alt+]` | A-B start / end +1 frame |
| `1` / `2` / `3` / `4` | Screen size 50% / 100% / 150% / 200% |
| `R` | Rotate video |
| `Ctrl+O` | Open file |
| `Delete` | Move the playing file to the Recycle Bin (fixed) |
| `TAB` | Info panel (fixed) |
| Media keys | Play/pause · stop · next · previous (fixed) |

**Make shortcuts that move by the amount you want**
Under Settings → **Shortcuts**, hover over the **Back 5 s** · **Forward 5 s** · **Volume -5** · **Volume +5** · **Decrease speed** · **Increase speed** rows and a **+** appears. Click it to add a row, then set the amount and the key. For example, you can assign 30 seconds forward to `Shift+→` and volume +2 to `0`. Remove an added row with **×**.

**See file details (codec, resolution, bitrate)**
Press `TAB` during playback to see the file name, format and size, the video codec, resolution and frame rate, whether hardware decoding is in use, the audio codec, channels and sample rate, the subtitle track and the volume on one screen. It refreshes every second; press `TAB` again to close it.

**Open video files with KPlayer when you double-click them**
Under Settings → **File types**, tick the extensions you want. **Common types** ticks the most-used formats and **Select all** ticks all 38; each is registered the moment you tick it. Files registered by KPlayer get a per-extension icon.
On Windows 10 and 11 you have to choose the default app yourself, so extensions whose default app is another program show a **[Not applied]** badge. Click the badge to open the Windows default app picker directly and choose KPlayer. **Open Windows default apps settings** opens Windows Settings so you can change them all at once.
- If you move the portable folder elsewhere, the associations follow the new location the next time you run KPlayer.
- Uninstalling the installed version restores every association KPlayer registered to what it was before.

**Reset settings**
Click **Reset** at the bottom left of the Settings window to return all settings, shortcuts and mouse actions to their defaults. The interface language and file associations are not changed.

**Tune video output for your graphics card**
Under Settings → **Video**, choose **Hardware decoding** (Auto (safe) / Auto / Disabled), **Output driver**, **Graphics API** (Auto / Direct3D 11 / OpenGL / Vulkan), **Display sync**, **Upscaler** and **Deinterlace**. The defaults are best in most cases. Settings on this card take effect the next time you start KPlayer (super resolution applies right away).

**Watch small videos sharply in a large window (super resolution)**
If you have NVIDIA RTX or Intel graphics, pick your graphics card under Settings → **Video → Super resolution (VSR)**. When the video is smaller than the window, it is sharpened as it is scaled up to the window size, up to 4×. The matching feature must also be turned on in the graphics driver settings (for NVIDIA, "RTX Video Enhancement" in the control panel). The `TAB` info panel shows whether it is active.

## Configuration

Settings are changed on the cards of the Settings window and saved immediately (the **Video** card, apart from super resolution, takes effect after a restart).

| Card | Item | Default |
|---|---|---|
| General | Repeat mode · Shuffle | No repeat · Off |
| | Save playlist · Resume where you left off | Playlist + last file · On |
| | Keep playback speed · Speed step | Off · 0.1x |
| | Auto-add files in folder | Related files only |
| | If already running | Play in running player |
| | Screenshot (folder · format) | Desktop · JPG |
| | Window size on play · Always on top | Keep last size · Off |
| | Seek bar preview | On |
| | Title bar · Control bar | Auto-hide 2 s · Auto-hide 2 s |
| | Language | System (Windows regional format) |
| Video | Hardware decoding · Output driver · Graphics API · Display sync · Upscaler · Deinterlace | Auto (safe) · High quality · Auto · Display resample · Lanczos · Auto |
| | Super resolution (VSR) | Disabled |
| Audio | Output device · Default volume | Auto · 100 |
| | Use volume normalization · Normalization strength | On · Medium |
| Subtitles | Show subtitles by default · Auto-load external subtitles | On · Names containing the video name |
| | Preferred subtitle languages | Interface language + English |
| | Font · Bold | (Default) · Off |
| | Subtitles (size · text color) | 55 · White |
| | Outline (width · color) · Shadow | 3 · Black · 0 |
| | Position (vertical position · alignment) | 100 · Center |
| | Prefer subtitle file style | Off |
| | Auto-generate subtitles · Translate to | Off · Don't translate |
| File types | Register per extension · Default app picker | Installer registers common types |
| Shortcuts | Keys for 36 actions · your own seek, volume and speed keys · Resize keeping aspect ratio | Table above · Shift + drag |
| Mouse | Single click · Double click · Middle button · Wheel up/down · Back/Forward button | Do nothing · Full screen / restore · Do nothing · Volume up/down · Do nothing |

Settings and the playlist are stored in the same folder as the program, so moving the portable folder takes them along. The Settings window is always dark, like the player.

The interface language first follows your Windows regional format setting; change it under Settings → **General → Language** and it applies right away. Supported languages are Korean, English, German, Japanese, French, Chinese (Simplified and Traditional), Dutch, Swedish, Danish, Norwegian, Spanish, Italian, Portuguese (Brazil and Portugal), Arabic, Polish, Turkish, Indonesian, Vietnamese, Hindi, Russian and Thai; other languages show in English.

## Requirements

- Windows 10 or Windows 11, **64-bit**
- macOS 11 or later (Apple silicon · Intel)
- No codecs or other components to install.
- Automatic subtitles need an internet connection to download the data files (2.4 GB) once and, on Windows, a CPU that supports AVX2. Translation needs an internet connection and a ChatGPT account.

## Updates

KPlayer does **not** update itself. At startup it checks for a new version and shows a notice; if you choose to get it, the download page opens and the program closes. New versions are released manually after internal testing and announced on the [KPlayer page](https://kilho.net/kplayer). See the [update policy notice](https://en.kilho.net/archives/notice/2940).

## License

The KPlayer program is **freeware**. You can use it free of charge anywhere — at the office, at home, in government offices or at school — and redistribute it freely anywhere.

The open-source components used, including the playback engine libmpv (LGPL), and their licenses can be viewed under Settings → **About**.

## Links

- Website: <https://kilho.net/kplayer>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
