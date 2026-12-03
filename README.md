# KRM – Knuspis Remote Manager

Ein Windows-Programm, das RDP-, SSH-, Web- und VMware-Verbindungen als Tabs in einem Fenster öffnet. Zugangsdaten werden gespeichert, damit du dich nicht jedes Mal neu anmelden musst.

KRM ist mit **WPF** und einem **Menüband (Ribbon)** gebaut, mit Hell/Dunkel-Design. Aktuelle Version: **1.2.2**. Der frühere Windows-Forms-Prototyp liegt in `_alt-winforms\`.

> **Hinweis zum internen Namen:** Das Produkt heißt „KRM – Knuspis Remote Manager". Der Projektordner (`D:\RDM`), der Code-Namensraum (`namespace RDM`) und der DPAPI-Schlüssel heißen aus Kompatibilitätsgründen weiter „RDM" — das ist nicht sichtbar und darf nicht geändert werden (sonst sind gespeicherte Passwörter nicht mehr lesbar).

## Installieren

GitHub: **https://github.com/knuspi1205/KRM** — die Setups liegen unter **Releases**:

| Datei | Für |
|---|---|
| `KRM-Setup-x64-<Version>.exe` | normale Intel/AMD-PCs und Notebooks |
| `KRM-Setup-arm64-<Version>.exe` | Windows auf ARM (z. B. Snapdragon-Notebooks) |
| `KRM-Setup-x64-<Version>.msi` / `KRM-Setup-arm64-<Version>.msi` | dasselbe als MSI-Paket, z. B. für Software-Verteilung/GPO (`msiexec /i KRM-Setup-x64-<Version>.msi /qn`) |

Entweder EXE **oder** MSI verwenden, nicht beides auf demselben PC. „Nach Updates suchen“ in KRM nutzt immer die EXE.

- Das Setup installiert KRM für alle Benutzer nach `C:\Programme\KRM` und fragt dafür nach Administratorrechten. (Beim Update einer alten RDM-1.0.0-Installation bleibt der Ordner `C:\Programme\RDM`, enthält dann aber KRM.)
- .NET ist bereits enthalten, es muss nichts extra installiert werden. Nur die Microsoft Edge WebView2 Runtime wird gebraucht, die ist bei Windows 10/11 vorhanden.
- Ein SSH-Programm wie PuTTY ist nicht nötig.
- Die Setups sind nicht digital signiert. Windows zeigt deshalb beim ersten Start evtl. „Der Computer wurde durch Windows geschützt“ → **Weitere Informationen** → **Trotzdem ausführen**. (Unter AppLocker/WDAC muss die IT den Herausgeber bzw. die Dateien freigeben.)
- Deinstallieren über Windows-Einstellungen → Apps. Deine Verbindungen in `%APPDATA%\KRM` bleiben dabei erhalten.

## Updates

KRM prüft beim Start (und über **Ansicht → Nach Updates suchen**), ob auf GitHub eine neuere Version liegt:
- Gibt es eine, zeigt KRM die Neuerungen an und installiert sie per Klick.
- Dabei fragt Windows einmal nach Administratorrechten, danach startet KRM von selbst neu.
- Die Update-Quelle `knuspi1205/KRM` ist im Programm bereits eingetragen (Ansicht → Einstellungen → Updates).

### Neue Version veröffentlichen

1. Neue Version bauen (Versionsnummer anpassen):
   ```powershell
   .\build-release.ps1 -Version 1.0.2
   ```
   Voraussetzungen auf dem Build-PC: .NET 10 SDK und Inno Setup 6 (`winget install JRSoftware.InnoSetup`); für die zusätzliche MSI WiX v4 (`dotnet tool install --global wix --version 4.0.6`). Ergebnis in `dist\`: `KRM-Setup-x64-1.0.2.exe`, `KRM-Setup-arm64-1.0.2.exe` und (mit WiX) die beiden `.msi`.
2. Release auf GitHub veröffentlichen (mit installierter GitHub CLI `gh`):
   ```powershell
   gh release create v1.0.2 dist\KRM-Setup-x64-1.0.2.exe dist\KRM-Setup-arm64-1.0.2.exe --repo knuspi1205/KRM --title "KRM 1.0.2" --notes "Neuerungen ..." --latest
   ```
   Alternativ auf github.com: **Releases → Draft a new release**, Tag `v1.0.2`, beide Dateien aus `dist\` anhängen, **Publish**.

Die Dateinamen müssen mit `KRM-Setup-<arch>-` (oder `RDM-Setup-<arch>-`) beginnen. KRM sucht das Setup für seinen Prozessor anhand des Namens und prüft beim Download die SHA-256-Prüfsumme, die GitHub mitliefert.

## Bedienung

**Menüband:**
- **Start**: neue Verbindungen (RDP, SSH, Webseite) und Ordner, Verbinden/Bearbeiten/Duplizieren/Löschen, Anmeldeprofile, Benutzer bzw. Passwort kopieren.
- **Sitzung**: für den aktiven Tab neu verbinden, Vollbild (RDP), Tab schließen; bei Webseiten „Anmeldedaten einfügen“ und „Im Browser öffnen“, beim Terminal „Einfügen“.
- **Ansicht**: Design Hell, Dunkel oder „Wie Windows“; Einstellungen, Nach Updates suchen, Datenordner, Info.

**Baum und Tabs:**
- **Doppelklick** oder **Enter** öffnet eine Verbindung als Tab. **F2** bearbeitet sie, **Entf** löscht sie.
- Verbindungen lassen sich per Drag & Drop in Ordner verschieben.
- KRM merkt sich, welche Ordner beim Beenden auf- bzw. zugeklappt waren, und stellt das beim nächsten Start wieder her.
- Ein Tab wird mit dem **×** oder der mittleren Maustaste geschlossen.

## Wie die Anmeldung funktioniert

| Typ | Technik | Anmeldung |
|-----|---------|-----------|
| RDP | Windows-Remotedesktop-Komponente (mstscax), im Tab eingebettet | Benutzer, Domäne und Passwort werden direkt übergeben. Die Auflösung passt sich der Tab-Größe an. Windows-Tastenkürzel (Win+E, Win+R, Alt+Tab …) gehen an die Sitzung, solange sie den Fokus hat (pro Verbindung abschaltbar; Win+L und Strg+Alt+Entf bleiben lokal, in der Sitzung gilt Strg+Alt+Ende). |
| SSH | Eingebautes Terminal: SSH.NET für die Verbindung, xterm.js (wie in VS Code) für die Anzeige | Passwort, Schlüsseldatei (OpenSSH oder PuTTY .ppk, das Passwort gilt dann als Passphrase) oder Abfrage beim Verbinden. |
| Web | Eingebauter Edge-Browser (WebView2) | Das Login-Formular wird automatisch ausgefüllt, auf Wunsch auch abgeschickt. Auch HTTP-Basic-Auth wird unterstützt. Funktioniert HTTPS beim Öffnen nicht, wird automatisch HTTP versucht (pro Verbindung abschaltbar). |
| VMware | vCenter (vSphere-API) + eingebettete WebMKS-Konsole (WebView2) | Server, Benutzer und Passwort eingeben; KRM holt alle VMs in den Baum (frei verschieb- und umbenennbar, „VMs laden" aktualisiert). Eine VM öffnet die Konsole als Tab. „Einfügen" tippt die Zwischenablage als Tastatureingabe in die VM (ohne VMware Tools, Richtung PC → VM). Die Konsolen-Komponente (VMware WebMKS SDK) ist in KRM enthalten; eine VM öffnet die Konsole direkt im Tab, ohne weitere Anmeldung. Tippen, Einfügen und Strg+Alt+Entf senden echte Tastencodes (deutsches Tastaturlayout, VM mit deutschem Layout), daher kommen auch #, @, {}, ß usw. richtig an. |

**Im SSH-Terminal:**
- Markierter Text wird automatisch kopiert (wie bei PuTTY).
- **Rechtsklick**, **Strg+Umschalt+V** oder **Umschalt+Einfg** fügt ein.
- Nach einer Trennung verbindet **Enter** neu.
- Die Schriftgröße lässt sich unter Ansicht → Einstellungen ändern.

## Sicherheit

- Die Daten liegen in `%APPDATA%\KRM\krm-data.json`. Beim ersten Start von 1.0.1 ziehen vorhandene Daten aus dem alten `%APPDATA%\RDM\rdm-data.json` automatisch um (die alte Datei bleibt als Sicherung liegen).
- Passwörter sind mit DPAPI an dein Windows-Konto gebunden verschlüsselt. Nur du kannst sie auf diesem PC entschlüsseln.
- **SSH-Server-Schlüssel** werden wie bei OpenSSH (`known_hosts`) geprüft:
  - Beim ersten Verbinden fragt KRM nach, ob der Fingerabdruck stimmt, und speichert ihn.
  - Ändert er sich später, kommt eine deutliche Warnung. „Nein“ ist dort voreingestellt.
- Web-Zugangsdaten werden nur auf genau dem Host eingetragen, der in der Verbindung hinterlegt ist.
- Wann KRM beim Öffnen von HTTPS auf HTTP wechselt:
  - wenn der Server per HTTPS nicht erreichbar ist,
  - wenn HTTPS nur eine Fehlerseite liefert (z. B. 404 oder 5xx),
  - bei einem Zertifikatsfehler, aber **nur bei Adressen im lokalen Netz**: private IPs (10.x, 172.16–31.x, 192.168.x), Namen ohne Punkt (z. B. `nas`) sowie `.local`, `.lan`, `.home.arpa`, `.internal`. Bei Internetseiten bleibt die Zertifikatswarnung stehen.
- Läuft eine Seite über HTTP, zeigt die Statusleiste „unverschlüsselt (HTTP)“.

## Grenzen

- Bei Logins über Microsoft, Google oder mit Zwei-Faktor-Abfrage sowie bei Formularen in iframes klappt das automatische Ausfüllen meist nicht. Dann hilft „Passwort kopieren“.
- Das SSH-Terminal ist immer dunkel, auch im hellen Design.
- Weil RDP, Webseiten und das Terminal eigene Fenster im Tab sind, liegen sie technisch bedingt immer über anderen Elementen. Aufklappmenüs des Menübands funktionieren trotzdem.

## Verwendete Bibliotheken

- [Fluent.Ribbon](https://github.com/fluentribbon/Fluent.Ribbon) (MIT)
- [SSH.NET](https://github.com/sshnet/SSH.NET) (MIT)
- [xterm.js](https://github.com/xtermjs/xterm.js) (MIT, liegt in `Assets\terminal`)
- Microsoft Edge WebView2
