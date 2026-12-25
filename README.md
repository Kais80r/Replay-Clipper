# Replay Clipper

[**Windows-Setup herunterladen**](https://github.com/Kais80r/Replay-Clipper/releases/latest/download/ReplayClipper-Setup-x64.exe) · [Alle Versionen](https://github.com/Kais80r/Replay-Clipper/releases)

Mit Replay Clipper speicherst du per Tastenkürzel die letzten Sekunden von Bildschirm und Ton. Im Editor kannst du Spiel, Sprachchat und Mikrofon getrennt schneiden, stummschalten und als neue Datei exportieren.

## Installation

1. Lade **ReplayClipper-Setup-x64.exe** über den Link oben herunter. Du brauchst ein 64-Bit-Windows mit .NET Framework 4.8. Für einzelne App-Tonspuren ist Windows ab Build 20348 erforderlich.
2. Prüfe die drei vorausgewählten Optionen. Die App startet bei der Windows-Anmeldung, beginnt beim Öffnen mit der Aufnahme in den Puffer und bezieht das Mikrofon ein. Du kannst jede Option abwählen.
3. Für Video und getrennte Tonspuren brauchst du **FFmpeg und FFprobe**. Fehlen sie, bietet das Setup die Installation über WinGet an. Warte, bis sie abgeschlossen ist, und klicke auf **Erneut prüfen**. Alternativ kannst du [FFmpeg für Windows](https://ffmpeg.org/download.html) selbst installieren und unter **Settings** die Datei `ffmpeg.exe` wählen. `ffprobe.exe` gehört in denselben Ordner.

## Erster Clip

Der grüne Punkt am Symbol im Infobereich zeigt den laufenden Puffer an. Bei mehreren Bildschirmen wählst du zuerst den gewünschten Monitor in den Einstellungen. **Strg+Umschalt+F8** speichert bei neuen Profilen die letzten 60 Sekunden. Das aktuelle Kürzel steht in der Seitenleiste.

- **Recordings** öffnet den Speicherordner mit den Unterordnern **Videos** und **Audio**.
- **Strg+E** öffnet den ausgewählten Clip im Editor. **Strg+S** exportiert eine Kopie.
- **Stop** hält die Aufnahme an. **Clear** verwirft den Puffer. Beim Schließen des Fensters läuft die App normalerweise im Hintergrund weiter. Zum Beenden im Infobereich mit der rechten Maustaste auf Replay Clipper klicken und **Exit** wählen.

Die Aufnahmen bleiben lokal. Bitte kläre vor dem Aufnehmen und Teilen mit den Beteiligten, ob sie einverstanden sind.

## Updates und Deinstallation

Unter **Settings → App behavior** kannst du die Updateprüfung beim Start ausschalten oder selbst nach Updates suchen. Die App prüft die Signatur der Versionsdatei und die Prüfsumme des Installers. Du bestätigst die Installation. Speichere vorher deinen letzten Clip.

Für die Deinstallation beendest du Replay Clipper über **Exit** und entfernst es in den Windows-Einstellungen unter **Apps**. Gespeicherte Clips, Einstellungen und separat installierte Videowerkzeuge bleiben erhalten.

Dieses Repository enthält die Downloads und die signierte Versionsdatei. Für die Installation brauchst du nur die Setup-Datei.