[English](#english) · [Deutsch](#deutsch)

## English

### No sound

- Does the level meter move? If not, check the capture source and the per-app output device in Windows.
- "The speaker did not fetch the stream": check the [firewall rule](Installation-and-Firewall) for TCP 51400, and
  make sure no VPN or guest Wi-Fi separates PC and speaker.
- No speakers found: same subnet, multicast not blocked by the router.

### Soundbar on the TV input

If the TV takes over the speaker, streaming ends; press **Start streaming** again. Pause is not available while the
speaker plays the TV input. On stop, the speaker returns to the TV input if it was active before.

### Dropouts on Wi-Fi

Increase the buffer, or switch to WAV 16-bit or AAC. After three disturbances of a WAV stream within five minutes
the app offers this with one click. A wired connection for PC or speaker helps too.

### Weak surround speakers

In the Sonos app, set music playback under *Surround Audio* to **Full**.

### Multiroom groups

Under *Rooms and groups*, use **Add to group** and **Leave group**. Group volume changes all rooms together;
*Individual rooms* sets each one.

### Volume stays raised

If the app was force-quit while the start volume compensation was active, lower the volume once.

### Still stuck?

Open a [discussion](https://github.com/dwohlgemuth-link/SonosWindowsBridge/discussions) or a
[bug report](https://github.com/dwohlgemuth-link/SonosWindowsBridge/issues/new/choose). Logs are in
`%AppData%\SonosWindowsBridge\logs\`; they contain IP addresses and room names, so review them first.

## Deutsch

### Kein Ton

- Schlägt der Pegelmesser aus? Falls nicht: Quelle und das Ausgabegerät der App in Windows prüfen.
- „Der Lautsprecher hat den Stream nicht abgeholt“: [Firewall-Regel](Installation-and-Firewall) für TCP 51400
  prüfen; kein VPN oder Gast-WLAN zwischen PC und Lautsprecher.
- Keine Lautsprecher gefunden: gleiches Subnetz, Multicast im Router nicht blockiert.

### Soundbar am TV-Eingang

Übernimmt der Fernseher den Lautsprecher, endet die Übertragung; **Übertragung starten** erneut drücken. Pause ist
nicht möglich, solange der Lautsprecher den TV-Eingang spielt. Beim Stoppen kehrt er zum TV-Eingang zurück, wenn
dieser vorher aktiv war.

### Aussetzer im WLAN

Puffer erhöhen oder auf WAV 16 Bit bzw. AAC wechseln. Nach drei Störungen eines WAV-Streams innerhalb von fünf
Minuten bietet die App das mit einem Klick an. Auch eine Kabelverbindung für PC oder Lautsprecher hilft.

### Leise Surround-Lautsprecher

In der Sonos-App unter *Surround-Audio* die Musikwiedergabe auf **Voll** stellen.

### Multiroom-Gruppen

Unter *Räume und Gruppen* **Zu Gruppe hinzufügen** und **Aus Gruppe lösen** verwenden. Die Gruppenlautstärke ändert
alle Räume gemeinsam, *Einzelne Räume* jeden für sich.

### Lautstärke bleibt angehoben

Wurde die App bei aktivem Lautstärke-Ausgleich hart beendet, die Lautstärke einmal herunterregeln.

### Noch Fragen?

Eine [Discussion](https://github.com/dwohlgemuth-link/SonosWindowsBridge/discussions) oder einen
[Fehlerbericht](https://github.com/dwohlgemuth-link/SonosWindowsBridge/issues/new/choose) eröffnen. Die Protokolle
liegen unter `%AppData%\SonosWindowsBridge\logs\`; sie enthalten IP-Adressen und Raumnamen, also vorher prüfen.
