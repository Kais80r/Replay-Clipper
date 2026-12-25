# Replay Clipper

[**Download for Windows x64**](https://github.com/Kais80r/Replay-Clipper/releases/latest/download/ReplayClipper-Setup-x64.exe) · [Release notes](https://github.com/Kais80r/Replay-Clipper/releases)

Press **Ctrl+Shift+F8** to save the last 60 seconds of your screen and audio. Open the clip in Replay Studio to trim the video and edit game audio, voice chat and your microphone on separate tracks.

## Installation

1. Download and run **ReplayClipper-Setup-x64.exe**. You only need the EXE. The app uses the JSON file for updates. The installer requires 64-bit Windows 10 version 1809 or later and .NET Framework 4.8. Separate app audio tracks require Windows build 20348 or later.
2. Review the three options selected by default. Replay Clipper starts when you sign in to Windows, starts buffering screen and audio when it opens, and includes your microphone. You can turn off each option independently. Setup preserves existing profiles.
3. For video and separate audio tracks, install **FFmpeg and FFprobe**. If the tools are missing, click **Install with WinGet**. Wait for the installation to finish, then click **Check again**. You can also [download FFmpeg for Windows](https://ffmpeg.org/download.html), put both tools in one folder and select `ffmpeg.exe` in **Settings**. Audio-only recording works without these tools.

The installer does not have a Windows code-signing certificate. You can compare the SHA-256 hash of your download with the one in the release notes.

## Your first replay

If you use multiple displays, choose the one to record in **Settings**. A green dot on the system tray icon means the buffer is running. The sidebar shows your current save shortcut.

| Action | How to do it |
| --- | --- |
| Save a replay | Press **Ctrl+Shift+F8** on a new profile, or use **Save clip**. |
| Find your files | Click **Recordings** to open the library folder. Video and audio files are stored in **Videos** and **Audio**. |
| Play a clip | Double-click it in the library. |
| Edit a clip | Select it and press **Ctrl+E**. Select a track to work with its waveform. |
| Export your edits | Press **Ctrl+S** to save a new copy. Keep the original for its individual audio tracks. |
| Pause recording | Choose **Stop** to keep the current buffer, or **Clear** to discard it. |

Closing the window normally leaves Replay Clipper running in the system tray. To quit, right-click its tray icon and choose **Exit**. Recordings stay on your computer. Ask people for permission before recording or sharing a conversation.

## Updates and removal

Go to **Settings → App behavior → Check for updates** to check manually. You can also turn off automatic checks at launch. Replay Clipper verifies the signed release information and the installer checksum before you choose **Install and exit**. Save any replay you want to keep before updating.

If you are using 1.0.0 and cannot connect to GitHub, exit Replay Clipper and run the [latest installer](https://github.com/Kais80r/Replay-Clipper/releases/latest/download/ReplayClipper-Setup-x64.exe) once.

To uninstall, exit Replay Clipper and remove it under **Windows Settings → Apps**. Your clips, settings and separately installed FFmpeg tools are kept.