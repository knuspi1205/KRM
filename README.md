# RDM – Remote Desktop Manager

Ein Windows-Programm, das **RDP-**, **SSH-** und **Web-Verbindungen** als Tabs in einem Fenster öffnet. Die Zugangsdaten werden gespeichert, damit man sich nicht jedes Mal neu anmelden muss.

- **RDP:** Remotedesktop direkt im Tab, die Auflösung passt sich automatisch an.
- **SSH:** Eingebautes Terminal, kein PuTTY nötig.
- **Webseiten:** Eingebauter Browser, der Login-Formulare automatisch ausfüllt.
- **Anmeldeprofile:** Zugangsdaten einmal anlegen und für viele Verbindungen nutzen.
- **Sicherheit:** Passwörter sind mit dem Windows-Konto verschlüsselt (DPAPI).
- **Oberfläche:** Menüband (Ribbon), Hell/Dunkel-Design.

## Download

Die Setups liegen unter **[Releases](../../releases/latest)**:

| Datei | Für |
|---|---|
| `RDM-Setup-x64-<Version>.exe` | normale Intel/AMD-PCs und Notebooks |
| `RDM-Setup-arm64-<Version>.exe` | Windows auf ARM (z. B. Snapdragon-Notebooks) |

Das Setup installiert RDM für alle Benutzer nach `C:\Programme\RDM`. .NET ist bereits enthalten.

Die Setups sind nicht digital signiert. Windows zeigt beim ersten Start daher eventuell „Der Computer wurde durch Windows geschützt“ → **Weitere Informationen** → **Trotzdem ausführen**.

## Updates

RDM prüft beim Start, ob hier ein neueres Release liegt, und installiert es auf Wunsch per Klick. Dafür in RDM unter **Ansicht → Einstellungen → Updates** das Repository `knuspi1205/RDM` eintragen (ist ab Version 1.0.1 vorbelegt).

## Systemvoraussetzungen

- Windows 10 (ab 1809) oder Windows 11, x64 oder ARM64
- Microsoft Edge WebView2 Runtime (bei Windows 10/11 normalerweise vorhanden)
