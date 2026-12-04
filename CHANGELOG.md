# Changelog

## 1.6

- New: video length up to 3 minutes (was 1 minute) and speed down to 0.1x (was 0.25x). Long animations make big files, so check the size before you save.
- New: exact numbers for Size, Left / right and Up / down: a small box where you type the value, plus -1 / +1 and Centre buttons.
- New: text colour for the text on the animation (8 colours; a dark text gets a light glow so it stays readable).
- Fix: when no frame can be read, the message now names the video codec. Android 10 phones such as the Galaxy S9+ cannot decode VP9 or AV1 MP4 files; save the video as H.264 (AVC) MP4. The preview also shows this message, and no longer keeps showing the previous video (or its result on the Save page) when a new one cannot be read. A codec that Android 10 reports as unknown (VP9 in MP4) now gets its own clear message.
- New: a "QMG v15" chip next to the phone and decoder chips shows the format version and pixel type read from this phone's stock bootsamsung.qmg. It turns amber when the version is not 15 (QMG Studio writes version 15, RGB565); tap it for details.
- New: "Hold last frame" option for Boot (Create tab, step 2). It writes bootsamsungloop.qmg as a short loop of the last picture, so slow custom ROMs no longer replay the whole animation again and again. Convert again after switching it on.
- Fix: without root the app could still open the main screen (after the 500 ms check, or when root was denied). The full-screen "Root is needed" page now stays until root is granted, with a Try again button.
- Fix: frame reading now tries the other seek modes and retries a frame on its own before giving up.

## 1.5 (first clean version)

- Paper look with glass themes, line icons, no emoji, and a bottom bar with Create, Preview, Save and Tools.
- Live preview on a phone: drag with one finger, pinch to zoom, choose the background colour or "Match video".
- Friendly loading animation (two turning rings) on the start page and while the preview loads.
- Root is checked in at most 500 ms; the app opens even if root is still being asked.
- Bootloop guard: after 3 failed boots the module turns itself off.
- "Restore original animation" removes the module so your phone's own animation comes back.
- In-app update page (full screen, "Install now" / "Skip") from the GitHub Releases of `xBooM-SL/Qmg-studio`.
- Simple version numbers: 1.5, 1.6 ... 1.9, 2.0 ... 9.9, then 10.0.0.
- Safer root commands (file names are cleaned, installs are all-or-nothing, a stuck root command times out) and the updater only accepts https downloads from this repository's releases.
- The signing key lives only in GitHub Secrets, not in the project.
- The release page and the in-app update page show the notes from `RELEASE_NOTES.txt`.
- The Explore / gallery feature and the test repository are removed.
