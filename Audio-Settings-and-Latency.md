[English](#english) · [Deutsch](#deutsch)

## English

### Format

| Format | When to use it |
| --- | --- |
| WAV 24-bit (default) | Lossless, highest bandwidth. A stream ends after about 2 hours and has to be started again. |
| WAV 16-bit | Lossless at 16 bit, less bandwidth. Ends after about 3 hours. |
| AAC (128 to 320 kbps, default 320) | Lossy, much less bandwidth; the choice for weak Wi-Fi. |

WAV is bit-perfect only with EQ off, output gain 0 dB, preamp 0 dB and centred balance. With the default gains it
is not. The status line says *Bit-perfect WAV* only when this has been measured.

### Output gain and limiter

Defaults: **+8 dB** for all Windows sound and running apps, **+19 dB** for a playback device (meant for quiet
virtual devices). Range 0 to +24 dB, stored separately for the two. The look-ahead limiter catches anything above
full scale, which reduces dynamics. Lower the gain for loud sources, or set 0 dB for an unaltered signal.

### Equalizer

Bass, mids and treble (±12 dB), balance and pre-amp gain (-24 to +12 dB). **Reset sound** restores the defaults.

### Buffer and latency

The buffer ranges from 100 to 1500 ms (default 300 ms). A larger buffer is more tolerant of network hiccups and
adds delay; the speaker also buffers on its own. Latency is fine for music, not for games or lip-synced video.

## Deutsch

### Format

| Format | Wofür |
| --- | --- |
| WAV 24 Bit (Standard) | Verlustfrei, höchste Bandbreite. Ein Stream endet nach etwa 2 Stunden und muss neu gestartet werden. |
| WAV 16 Bit | Verlustfrei mit 16 Bit, weniger Bandbreite. Endet nach etwa 3 Stunden. |
| AAC (128 bis 320 kbps, Standard 320) | Verlustbehaftet, deutlich weniger Bandbreite; die Wahl bei schwachem WLAN. |

WAV ist nur bit-perfekt bei ausgeschaltetem EQ, Output-Gain 0 dB, Pre-Amp 0 dB und mittiger Balance. Mit den
Standard-Gains also nicht. Die Statuszeile zeigt *Bit-Perfect WAV* nur, wenn das gemessen wurde.

### Output-Gain und Limiter

Vorgaben: **+8 dB** für Systemsound und laufende App, **+19 dB** für ein Wiedergabegerät (gedacht für leise
virtuelle Geräte). Bereich 0 bis +24 dB, für beide getrennt gespeichert. Der Look-Ahead-Limiter fängt alles über
Vollaussteuerung ab, was die Dynamik verringert. Bei lauten Quellen den Gain senken, für ein unverändertes Signal
0 dB einstellen.

### Equalizer

Bass, Mitten und Höhen (±12 dB), Balance und Pre-Amp Gain (-24 bis +12 dB). **Klang zurücksetzen** stellt die
Vorgaben wieder her.

### Puffer und Latenz

Der Puffer reicht von 100 bis 1500 ms (Standard 300 ms). Ein größerer Puffer verträgt Netzschwankungen besser und
erhöht die Verzögerung; der Lautsprecher puffert zusätzlich selbst. Die Latenz passt für Musik, nicht für Spiele
oder lippensynchrones Video.
