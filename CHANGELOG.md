# Frosties update log

Every Frosties update, newest first. Numbered versions start at 1.0.0 (the first installer); the
updates in between were sent as new installers, so they're listed by date. Frosties updates itself
from 1.1.0 on, and What's new in Settings shows this same list.

Download the newest version:
https://github.com/Idkfeju/frosties-releases/releases/latest/download/FrostiesSetup.exe

## 1.2.2 (Dec 19, 2026)
Make a ZIP from files anywhere on your PC.

- New Make a ZIP page: drag clips in from your Desktop (or any folder), or press Choose files, then Save as ZIP. The files stay where they are
- Dragging files onto Frosties now shows two spots: drop on the left to add videos to Frosties, or on the right to put them on the ZIP list

## 1.2.1 (Dec 1, 2026)
A Record page like OBS, smooth recordings, separate settings and Save as ZIP.

- Record page: a sharp 60 fps preview (press its corner button for a bigger one), a sound mixer with level bars, volume sliders and mute buttons, and the time, file size and free space
- Status bar on the Record page, like OBS: fps, CPU use and dropped frames
- Pause recordings: Alt+F8, or Pause on the Record page. Paused parts aren't in the video
- Smooth recordings on busy PCs: recording with your processor now runs at normal priority with a bitrate limit, and rides out busy moments instead of freezing. In a test with every processor thread busy, frames went from over 90% repeated to none dropped
- Clips and recordings each have their own quality, frame rate, resolution, monitor, volumes and hotkeys. Settings now has Clips, Recording, Sound sources and General tabs
- Turn clipping or recording off. With clipping off, Frosties keeps nothing in RAM until you record or open the Record page
- Automatic updates can be turned off in Settings > General
- Save as ZIP: select clips, or right-click one, and save them as one ZIP file. Works for files over 4 GB
- Clip player: arrows (or Ctrl+Left / Ctrl+Right) go to the previous or next clip, and the play button fades away a second after you pause
- Mic noise removal now uses a voice AI that also takes out keyboard and mouse clicks. It's off by default: turn it on under Clips or Recording in Settings
- Send to phone is safer: only devices on your home network can open the link, it stops working after 15 minutes, Stop sharing ends it, and it uses a plain link by default, so phones shouldn't show a security warning. Save to camera roll works again
- Fixed: a recording could fail to save if you stopped it while a clip was still saving
- Fixed: sound in recordings longer than about 3 hours, a cut-off end on some recordings, and recordings of another monitor starting late

## 1.2.0 (Nov 28, 2026)
Screenshots, GIFs, a storage limit and a cleaner mic.

- Screenshots: press Alt+F11 (change it in Settings). The picture saves with your clips and is copied, so Ctrl+V pastes it in Discord
- GIFs: press GIF in the player to turn a clip (or the trimmed part) into a GIF under 10 MB, copied and ready to paste
- Storage limit: Settings > Saving can keep your clips folder under 25 to 250 GB. The oldest clips go to the Recycle Bin first and favourites are always kept
- Mic noise removal: fans, keyboard clicks and room hum are cut from your mic (on by default, under Microphone in Settings)
- Screenshots and GIFs show in your library with SHOT and GIF tags, and open in a viewer

## 1.1.2 (Nov 28, 2026)
Update logs.

- What's new in Settings > App shows every Frosties update, newest first
- After an update, Frosties shows what changed, once
- The full history of Frosties, all the way back to the first build, is in the app and on GitHub

## 1.1.1 (Nov 27, 2026)
New-look popups.

- Redesigned popups: metal badge tiles, a FROSTIES label, clearer title and details
- Long messages wrap onto two lines instead of being cut off
- A thin bar shows how long a popup stays, and how far a clip save has got
- "Recording saved" now shows the tick like "Clip saved"

## 1.1.0 (Nov 27, 2026)
Automatic updates.

- Frosties updates itself: a popup and an Update button when a new version is out
- Updates are checked against their SHA-256 before installing, then install and reopen by themselves
- Settings > App > Updates: your version, Check now, and an on/off switch
- Clips on video card engines (NVIDIA, AMD, Intel) are about 30% smaller at the same quality
- Sharper Shrink at small sizes (slower, game-tuned compression)
- The window gives back memory and redraws less while you're in a game

## Update: Nov 27, 2026 (1.0)
Shrink, rebuilt.

- Shrink to any size: 8, 10, 25, 50, 100, 500 MB or type your own
- See what you'll get before shrinking (like "720p 60 fps, Good")
- Shrink only the trimmed part: fewer seconds in the same size looks much sharper
- Two-pass compression lands just under the size, with a progress percentage
- The shrunk copy is copied when it's done: press Ctrl+V in Discord
- Picks resolution and frame rate for the size, instead of smearing a big picture
- Copy link and share links removed (Shrink + Ctrl+V does the job)
- Popups use the app's font

## Update: Nov 27, 2026 (1.0)
No yellow border on Windows 10, and the new font.

- Windows 10: screen capture with Desktop Duplication, so no yellow "being captured" border
- The mouse pointer is drawn into clips on Windows 10 too
- Arial Narrow 7 is the app's font, with sizes and spacing tuned for it
- Copy system info (Settings > App): PC, settings and live CPU / RAM use, ready to paste in Discord
- Top game tile removed

## Update: Nov 27, 2026 (1.0)
A livelier Clips page.

- Search clips by name or game, and sort by newest, oldest, biggest, smallest, game or name
- Stat tiles: clips, space used, this week
- Clips grouped under Today / Yesterday / This week (or by game)
- Hovering a clip plays a silent preview
- Each clip shows its game on the thumbnail
- A soft snowfall behind your clips (Settings > App > Snowfall)
- Animations pause when you click off Frosties, so it costs nothing while you play
- Black and white throughout

## Update: Nov 27, 2026 (1.0)
Faster at 120 fps, and desktop clips.

- Clipping the desktop works: a still screen no longer fails with "Nothing recorded yet"
- 120 fps clips save about twice as fast at the same quality
- Recordings at 120 fps use a lighter live setting
- Full app details in the exe, which helps against antivirus false positives

## Update: Nov 19-20, 2026 (1.0)
Right-click menu, and select to delete.

- Right-click a clip: open, select, favourite, show in folder, delete
- Select several clips (right-click > Select more, or Ctrl+click) and delete them together
- The game filter is one searchable dropdown instead of a long row
- Fixed: a UI update that hadn't reached the installed copy

## Update: Nov 18-19, 2026 (1.0)
Normal recording, like OBS.

- Record button and Alt+F9: record everything until you stop, saved with your clips
- Recordings keep the separate mic and Discord tracks; clipping still works while recording
- Audio editor sliders go up to 400%
- Searchable game list

## Update: Nov 18, 2026 (1.0)
1440p, 120 fps, and change the sound afterwards.

- 1440p and 120 fps recording (with warnings when your monitor can't show it)
- Audio button on every clip: turn your mic or Discord up, down or off after recording, preview it, save
- The audio editor is rebuilt to play smoothly (no dropouts, no ignored sliders)
- The clip header fits on one line at any window size

## Update: Nov 18, 2026 (1.0)
Recording audio, like Medal.

- Pick which headphones and speakers to record, and your mic
- PC audio volume, next to mic volume
- "Only game + voice chat" leaves music and videos out of your clips

## Update: Nov 18, 2026 (1.0)
Share links that play in Discord (later replaced by Shrink + Ctrl+V).

- Copy link uploads a copy made for Discord, 6-7x smaller
- Links moved to a host Discord can preview

## 1.0.0 (Nov 18, 2026)
The first installer.

- FrostiesSetup.exe: installs for you without admin, with Start menu and desktop shortcuts
- Uninstaller in Windows' apps list; your clips are always kept
- Clips go to your Videos folder by default
- Runs on PCs without the Visual C++ runtime
- The Discord status finds a game that's already open behind other windows

## Early build: Nov 17, 2026
Discord status, and recording engines.

- Your Discord profile shows "Playing Frosties: Clipping Roblox", like Medal
- Recording engines: Auto, Video card (NVIDIA / AMD / Intel), Processor, or RAM
- Video card recording keeps frames on the card (almost no CPU) with instant saves
- Clips start on the exact frame you asked for
- Two clips can save at once, with a progress percentage
- The clean snowflake logo

## Early builds: Nov 8-16, 2026
The library grows.

- Clips sorted into folders by game; move a clip to another game
- Separate audio tracks: everything, game, mic and Discord
- Favourites, rename, auto-clean old clips to the Recycle Bin
- Join clips into one montage
- Shrink a copy for Discord's upload limit
- Clip loud moments: save a clip by itself when you shout
- Drag videos in from anywhere
- Send to phone: scan a QR code to save a clip to your camera roll
- The black and white metal look

## Early builds: early November 2026
The first Frosties.

- Keeps the last 30 seconds of your screen in RAM, for video cards without an encoder
- Alt+F10 saves a clip, with an in-game "Clip saved" popup
- Game sound and your mic in every clip
- Clips page with thumbnails, a player and a trimmer
- Stays in the tray, can start with Windows
