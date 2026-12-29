# Replay Clipper

[**Download for Windows x64**](https://github.com/Kais80r/Replay-Clipper/releases/latest/download/ReplayClipper-Setup-x64.exe) · [Release notes](https://github.com/Kais80r/Replay-Clipper/releases)

Press **Ctrl+Shift+F8** to save the last 60 seconds of your screen and audio. Open the clip in Replay Studio to trim the video and edit game audio, voice chat and your microphone on separate tracks.

## Installation

1. Download and run **ReplayClipper-Setup-x64.exe**. This one file includes Replay Clipper, FFmpeg and FFprobe. Setup works offline.
2. On a new installation, launch at sign-in, automatic buffering and microphone recording are selected by default. You can turn each option off. If you’re upgrading from 1.0.3 or earlier, leave the recording option checked to capture your screen, microphone and separate app tracks where supported. Clear it to keep your current recording mode.
3. Open Replay Clipper. If you have more than one display, choose the one to record in **Settings**.

Requires 64-bit Windows 10 version 1809 or later and .NET Framework 4.8. Separate app audio tracks require Windows build 20348 or later. The installer does not have a Windows code-signing certificate. You can compare the SHA-256 hash of your download with the one in the release notes.

## Your first replay

A green dot on the system tray icon means the buffer is running. The sidebar shows your current save shortcut. With separate app tracks enabled, each app that produces sound during a replay gets its own track. Open the original clip with **Ctrl+E** to edit the tracks.

| Action | How to do it |
| --- | --- |
| Save a replay | Press **Ctrl+Shift+F8** on a new profile, or use **Save clip**. |
| Find your files | Click **Recordings** to open the library folder. Video and audio files are stored in **Videos** and **Audio**. |
| Play a clip | Double-click it in the library. |
| Edit a clip | Select it and press **Ctrl+E**. Select a track to work with its waveform. |
| Zoom into video | Scroll over the video in the library, fullscreen or Replay Studio. Drag to pan and press **Ctrl+0** to fit the frame. Double-click the player to toggle fullscreen. In Replay Studio, choose **Use as crop** to apply the view to the export. |
| Export your edits | Press **Ctrl+S** to save a new copy. Keep the original for its individual audio tracks. |
| Pause recording | Choose **Stop** to keep the current buffer, or **Clear** to discard it. |

Closing the window normally leaves Replay Clipper running in the system tray. To quit, right-click its tray icon and choose **Exit**. Recordings stay on your computer. Ask people for permission before recording or sharing a conversation.

## Updates and removal

Open **Settings → App behavior**. By default, Replay Clipper checks for updates at launch and lets you choose when to install them.

Turn on **Automatic updates** in the installed app to download new versions in the background. Replay Clipper checks at launch and every six hours, then verifies the signed release information and the installer checksum. A ready update installs when you exit the app. If Windows shuts down first, it installs the next time you open Replay Clipper.

Closing the window to the system tray keeps recording. To update right away, save your replay and choose **Exit** from the tray menu once the download is ready. Turning off **Automatic updates** cancels a pending installation. You can still select **Check for updates** to update manually.

If you are using 1.0.0 and cannot connect to GitHub, exit Replay Clipper and run the [latest installer](https://github.com/Kais80r/Replay-Clipper/releases/latest/download/ReplayClipper-Setup-x64.exe) once.

To uninstall, exit Replay Clipper and remove it under **Windows Settings → Apps**. This removes the bundled media tools. Your clips, settings and any separate FFmpeg installation are kept.

## Third-party software

This download includes unmodified FFmpeg and FFprobe 9.1 for Windows x64 and their shared libraries under the GNU GPL v3. Source and build details are also available in the installation folder.

[FFmpeg source](https://github.com/FFmpeg/FFmpeg/tree/97bfcd7fe358ea076d7a52b2dcd623df140bcfb6) · [Build scripts and dependencies](https://github.com/FFmpeg-Builds/FFmpeg-Builds/tree/a205323295fe2ab7b3b7c459c73cd5b025fdce48/scripts.d) · [License](https://github.com/FFmpeg/FFmpeg/blob/97bfcd7fe358ea076d7a52b2dcd623df140bcfb6/COPYING.GPLv3)