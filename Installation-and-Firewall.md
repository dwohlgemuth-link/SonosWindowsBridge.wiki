[English](#english) · [Deutsch](#deutsch)

## English

### Requirements

Windows 10 version 2004 (build 19041) or newer, 64-bit, and Sonos speakers on the same network. .NET and the
Windows App SDK are included.

### Setup

Download from the [release page](https://github.com/dwohlgemuth-link/SonosWindowsBridge/releases/latest).

- **Installer** (`...-Setup.exe`): can add the firewall rule, a desktop shortcut and autostart.
- **Portable** (`...-portable.zip`): unzip the whole folder and run `SonosWindowsBridge.App.exe`.

### SmartScreen

The files are not code-signed, so Windows SmartScreen may warn on first start. Choose **More info > Run anyway**.
Only do this for files downloaded from the release page of this repository.

### Windows Firewall (TCP 51400)

The speaker fetches the stream from your PC, so Windows has to allow incoming connections on **TCP 51400**.
Use **Allow in firewall** under *Settings and diagnostics* (administrator confirmation required), or let the
installer do it. The rule applies to this program, all network types and the local subnet only. All network types
are covered because Windows often classifies home networks as public.

The port can be changed in the settings (applies from the next start); create the rule again afterwards.

### Uninstall

The uninstaller removes the program, its firewall rule and the autostart entry, and asks whether to delete settings
and logs. For the portable version, delete its folder, `%AppData%\SonosWindowsBridge\` and
`%LocalAppData%\SonosWindowsBridge\`; remove the firewall rule `SonosWindowsBridge` in Windows if you created it.

## Deutsch

### Voraussetzungen

Windows 10 ab Version 2004 (Build 19041) oder Windows 11, 64 Bit, und Sonos-Lautsprecher im selben Netzwerk. .NET
und das Windows App SDK sind enthalten.

### Installation

Download von der [Release-Seite](https://github.com/dwohlgemuth-link/SonosWindowsBridge/releases/latest).

- **Installer** (`...-Setup.exe`): kann Firewall-Regel, Desktop-Verknüpfung und Autostart einrichten.
- **Portabel** (`...-portable.zip`): den ganzen Ordner entpacken und `SonosWindowsBridge.App.exe` starten.

### SmartScreen

Die Dateien sind nicht signiert, daher kann Windows SmartScreen beim ersten Start warnen. **Weitere Informationen >
Trotzdem ausführen** wählen, aber nur bei Dateien von der Release-Seite dieses Repositorys.

### Windows-Firewall (TCP 51400)

Der Lautsprecher holt den Stream beim PC ab, deshalb muss Windows eingehende Verbindungen auf **TCP 51400**
zulassen. Dazu unter *Einstellungen und Diagnose* **In Firewall freigeben** wählen (Administratorbestätigung nötig)
oder den Installer die Regel anlegen lassen. Sie gilt für dieses Programm, alle Netzwerktypen und nur für das lokale
Subnetz. Alle Netzwerktypen, weil Windows Heimnetze oft als öffentlich einstuft.

Der Port lässt sich in den Einstellungen ändern (gilt ab dem nächsten Start); danach die Freigabe erneut anlegen.

### Deinstallation

Der Uninstaller entfernt Programm, Firewall-Regel und Autostart-Eintrag und fragt, ob Einstellungen und Protokolle
gelöscht werden sollen. Bei der portablen Version den Ordner, `%AppData%\SonosWindowsBridge\` und
`%LocalAppData%\SonosWindowsBridge\` löschen; eine angelegte Firewall-Regel `SonosWindowsBridge` in Windows entfernen.
