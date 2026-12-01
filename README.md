# Squadron Commander – Releases

Download-Seite für **Squadron Commander**, eine nicht kommerzielle Hobby-Mod für DCS World,
aufgebaut auf [Digital Crew Chief](https://digitalcrewchief.at). Die Installer liegen unter
[Releases](../../releases).

*Download page for **Squadron Commander**, a non-commercial hobby mod for DCS World based on
Digital Crew Chief. Installers are under [Releases](../../releases).*

## Lizenz / License

- Der Code steht unter der **MIT-Lizenz**, siehe [`LICENSE`](LICENSE). Sie enthält den
  Copyright-Hinweis von Digital Crew Chief (Originalcode) und von Squadron Commander.
- Fremde Daten, Skripte und deren Lizenzen (Skynet IADS – Apache 2.0, MIST – GPL 3.0 u. a.)
  stehen in [`NOTICE.md`](NOTICE.md) und im Ordner [`licenses/`](licenses).
- Dieselben Dateien liegen nach der Installation im Programmordner unter
  `resources/licenses`.

*The code is MIT-licensed (see `LICENSE`, including the original Digital Crew Chief copyright).
Third-party data and scripts and their licenses are listed in `NOTICE.md` and `licenses/`.*

## Windows-Warnung / Windows SmartScreen

Der Installer ist nicht digital signiert. Windows zeigt deshalb beim ersten Start
„Der Computer wurde durch Windows geschützt“ an. Weiter geht es über
**Weitere Informationen → Trotzdem ausführen**.

Wer die Datei vorher prüfen will:

1. Prüfsumme vergleichen (PowerShell): `Get-FileHash .\dcc-<version>-setup.exe -Algorithm SHA256`
   und mit dem Wert in den Release-Notizen abgleichen.
2. Die Datei bei [VirusTotal](https://www.virustotal.com) hochladen.

*The installer is not code-signed, so SmartScreen warns on first launch ("More info → Run
anyway"). Compare the SHA-256 hash from the release notes and/or check the file on VirusTotal.*
