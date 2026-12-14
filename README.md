# RC-CRSF-Router-RP2350 („CRSF-Router 8“)

CRSF-Verteiler für ELRS-Empfänger auf einem **Waveshare RP2350-Zero**. Der große Bruder des [RC-CRSF-Router-ESP32-S3](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3): gleiche Weiterleitungsregeln, gleiche Bedienung über das Lua-Menü, aber bis zu 7 statt 2 Ports und **kein WLAN**.

| Ports | Pins am RP2350-Zero | Im Sender | Platine |
|---|---|---|---|
| Eingang + 7 Ports | alle, auch die 5 Pads an der Unterkante | `CRSF-Router8@15` | [hardware/Router](hardware/Router/) |

> Stand: Firmware **v0.5.0** (Werkseinstellung), alle Versionen in [CHANGELOG.md](CHANGELOG.md). Fertige Firmware: [PiperPilot Web-Flasher](https://mnorden81.github.io/PiperPilot-Web-Flasher/), Modul „CRSF-Router8“. v0.4.1 lief am 14.11.2026 auf dem Steckbrett: Router im Sender sichtbar, ein S3-Router an Port 1 wird erkannt. Seit v0.4.6 läuft er stabil ohne Neustarts, die Status-LED wurde am 09.12.2026 auf einem neuen Board getestet. Die Router-Platine ist seit 11.11.2026 fertig geroutet (DRC ohne Fehler), aber noch nicht bestellt.

| Testaufbau | RP2350-Zero auf dem Steckbrett |
|---|---|
| ![Testaufbau: TX16S zeigt CRSF-Router8@14, CRSF-Router@15 und zwei Sound-Minis](docs/bilder/testaufbau-sender.jpg) | ![RP2350-Zero mit Stiftleisten auf dem Steckbrett](docs/bilder/rp2350-zero-steckbrett.jpg) |

## Projektvideo

[![Projektvideo: CRSF-Ökosystem für RC-Modelle (zum Abspielen anklicken)](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3/raw/main/docs/video/projektvideo-vorschau.jpg)](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3/blob/main/docs/video/CRSF-Oekosystem_Projektvorstellung.mp4)

Rund zwei Minuten Überblick über das ganze CRSF-Ökosystem: CRSF-Router, Multiswitch, Soundmodule, der ESP-NOW-CRSF-Link mit Funk in den Modulen und die Prüfstände für WebUI und Lua-Menü. Bild anklicken, dann startet das Video auf GitHub. Das Video liegt im Repo [RC-CRSF-Router-ESP32-S3](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3/tree/main/docs/video), weil es alle Module gemeinsam zeigt.

## Firmware-Video

[![Firmware-Video Teil 4: CRSF-Router (zum Abspielen anklicken)](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3/raw/main/docs/video/firmware/vorschau-teil4.jpg)](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3/blob/main/docs/video/firmware/PiperPilot_Firmware_Teil4_CRSF-Router.mp4)

Teil 4 zeigt den CRSF-Router S3 und den CRSF-Router8 mit Sprecher (ca. 2 Minuten): Ports, Filter, Geräteliste und Lua. Alle sechs Teile der Reihe „PiperPilot Firmware im Überblick“ liegen im Repo [RC-CRSF-Router-ESP32-S3](https://github.com/mnorden81/RC-CRSF-Router-ESP32-S3/tree/main/docs/video/firmware).

## Testaufbau

[![Testaufbau: ELRS-Empfänger mit CRSF-Link, dazu vier Module drahtlos per ESP-NOW, alle im ELRS-Lua des Senders sichtbar](https://github.com/mnorden81/ESP32_ESP-NOW_CRSF-Link/raw/main/docs/testaufbau-funk.jpg)](https://github.com/mnorden81/ESP32_ESP-NOW_CRSF-Link#testaufbau)

Das ganze System auf dem Tisch: Am ELRS-Empfänger hängt ein [ESP32_ESP-NOW_CRSF-Link](https://github.com/mnorden81/ESP32_ESP-NOW_CRSF-Link) per Kabel. Zwei Multiswitch, ein Sound Mini und ein Multiswitch-Sound S3 empfangen per ESP-NOW-Funk, und alle fünf Geräte erscheinen im ELRS-Lua des Senders. Getestet am 01.12.2026.

## Was er macht

Der Router hängt an einem freien CRSF-Port des Empfängers und verteilt CRSF auf bis zu 7 Geräte: Multiswitche (auch die Ziege-One-Module), Soundmodule, Sensoren oder weitere Router.

- Vom Empfänger nach unten geht alles, außer Anfragen an die eigene Adresse. Anfragen an ein Gerät, dessen Port der Router schon kennt, gehen nur an diesen Port.
- Von unten nach oben geht alles (Telemetrie, Lua-Antworten, DEVICE_INFO).
- Zwischen den Ports geht nichts, so entstehen keine Schleifen.
- Weitergegeben werden nur vollständige Frames mit gültiger CRC, unverändert.
- Jeder Port hat eine eigene Warteschlange und sendet nicht blockierend. Ein langsamer Port bremst die anderen nicht aus. Wird es eng, fällt zuerst ein alter RC-Frame weg, dann Telemetrie, Lua-Antworten zuletzt.

### Filter, Telemetrie-Bremse und Geräteliste

Die Ideen stammen aus dem Vergleich mit dem CRSF-Switch von Wilhelm Meier (wmucpp). In der Grundeinstellung leitet der Router alles weiter.

| Funktion | Was sie macht | Wirkt |
|---|---|---|
| **Filter je Port** | RC-Kanäle (0x16/0x17) und LinkStats (0x14/0x1C/0x1D) nach unten je Port an oder aus. Ping, Lua und Schaltbefehle gehen immer durch. | sofort |
| **Telemetrie-Bremse je Port** | Telemetrie von unten nach oben: alle, höchstens 50/20/10/5/2/1 Frames pro Sekunde **je Sensor-Art**, oder aus. Bei RPM, Temperatur und Zellen zählt jede Quelle einzeln. DEVICE_INFO und Lua-Antworten gehen immer hoch. | sofort |
| **Geräteliste** | Der Router fragt 2 s und 6 s nach dem Start alle Ports per Ping ab und merkt sich die Antworten (bis 4 Geräte je Port, auch hinter einem weiteren Router). Lua-Ordner „Geräte“ zeigt sie, „Geräte suchen“ fragt neu ab. Antworten auf den eigenen Ping bleiben im Router. Die USB-Konsole listet jede Änderung. | sofort |

### Gezielte Zustellung und Lua-Vorrang (Ideen aus dem ELRS-Empfänger)

Der ELRS-Empfänger hat seit Version 4.0 selbst einen kleinen CRSF-Router (Funkstrecke, CRSF-Port und auf ESP32-Empfängern ein zweiter UART). Drei seiner Regeln hat der Router übernommen, sie laufen ohne Einstellung.

| Funktion | Was sie macht |
|---|---|
| **Adress-Lernen + gezielte Zustellung** | Der Router merkt sich, hinter welchem Port welche Adresse sitzt (aus jedem Lua-, Ping- oder Befehls-Frame von unten und aus Heartbeats 0x0B). Lua-Anfragen und Schaltbefehle an ein bekanntes Gerät gehen nur noch an diesen Port. Unbekannte Ziele, Broadcasts (0x00) und 0xC8 gehen weiter an alle. Steckt man ein Gerät um, gilt der Port, von dem es sich zuletzt gemeldet hat. „Geräte suchen“ vergisst alle gelernten Adressen. |
| **Überschreiben statt Verwerfen** | Wartet noch ein Telemetrie-Frame gleicher Art (bei RPM/Temperatur/Zellen gleicher Quelle) vom selben Port, ersetzt der neue ihn an seinem Platz. So geht immer der neueste Wert hoch, die Schlange läuft nicht voll. |
| **Lua-Vorrang nach oben** | Ping-Antworten und Lua-Frames (0x28–0x2D) überholen wartende Telemetrie. Das Lua-Menü bleibt flüssig, auch wenn viele Module Telemetrie schicken. |

Die USB-Konsole zeigt dazu „gezielt“ und „ersetzt“ in der Statuszeile.

Zum Merken: Schaltet man an einem Port die RC-Kanäle ab, sieht ein Gerät dort (auch ein weiterer Router) kein RC-Signal mehr und geht in Failsafe.

## Status-LED (RGB-LED auf dem Board)

Gleiches Schema in allen Modulen (seit v0.4.4 / RC_Common 1.4.0):

| LED | Bedeutung |
|---|---|
| grün langsam | RC-Signal in Ordnung |
| rot schnell | Frames kommen, aber Failsafe / kein RC-Link |
| rot Aufblitzen (kurz alle 1 s) | kein Signal am Eingang |
| blau Doppelblitz | Adresskonflikt: ein Gerät an einem Port hat dieselbe Adresse wie der Router (Lua „Geraete“ zeigt den Port) |
| gelb Doppelblitz | ein Port ließ sich nicht starten |
| BOOT gehalten: rot blinkend / rot | 2–10 s weiter halten / 10–15 s = jetzt loslassen für Werkseinstellung (ab v0.5.0) |

Seit v0.4.5 ist **RGB** die Vorgabe (passt zum RP2350-Zero; ältere Einstellungen werden beim ersten Start einmal umgestellt). Sind Rot und Grün trotzdem vertauscht, im Lua-Menü „LED Farbfolge“ auf GRB stellen.

## Lua-Menü (ELRS Lua / TBS Agent)

Ab v0.4.0 werden die Feld-IDs fortlaufend vergeben, sie haben sich gegenüber v0.3.0 verschoben (nur wichtig für eigene Skripte). Die Einstellungen aus v0.3.0 übernimmt der Router beim ersten Start.

| Eintrag | Werte |
|---|---|
| Version | z. B. „0.5.0 Router“ |
| Ordner **Ports (nach Neustart)** | |
| ↳ Port 1 … Port 7 | Aus, 57600, 115200, 400000, **420000**, 921600 |
| Ordner **Filter** → je Port ein Ordner | |
| ↳ RC-Kanaele runter | Aus, **Ein** |
| ↳ LinkStats runter | Aus, **Ein** |
| ↳ Telemetrie hoch | **Alle**, 50/s, 20/s, 10/s, 5/s, 2/s, 1/s, Aus |
| Ordner **Geraete** | |
| ↳ Geraete suchen | Nein, Jetzt |
| ↳ Port 1 … Port 7 | Anzeige, z. B. „Multiswitch@3, Sound@2“, „kein Geraet“, „aus“, „Adresskonflikt! CRSF-Router8@14“ |
| Modul Adresse | 0–15, Vorgabe **15** |
| Ordner **Telemetrie** | |
| ↳ Spannung senden | **Aus**, als RxBt, als Zellen |
| ↳ Spannung Korrektur | −0,5 … +0,5 V |
| ↳ Spannung | Anzeige |
| ↳ Temperatur senden | **Aus**, Ein |
| ↳ Chiptemperatur | Anzeige |
| Ordner **Status** | |
| ↳ Frames runter / hoch / Verworfen / Gefiltert / CRC-Fehler unten | Zähler |
| ↳ Adresskonflikt | ja/nein |
| ↳ Ports aktiv | je Port: Nummer = Gerät antwortet, `.` still, `-` aus, `!` Fehler |
| LED Farbfolge | GRB, **RGB** |
| Neustart | Nein, Jetzt |
| Geraetename | „CRSF-Router8“ |
| Ordner **Werkseinstellung** (ab v0.5.0) | |
| ↳ Zuruecksetzen | **Nein**, Sicher?, JA, jetzt (erst „Sicher?“, dann innerhalb von 10 s „JA, jetzt“) |
| ↳ Reset rueckgaengig | Nein, Ja (nur sichtbar, wenn es eine Rückhol-Kopie gibt) |

69 Felder. Im Sender erscheint der Router als **CRSF-Router8@15** (Name@Adresse).

## Werkseinstellung (ab v0.5.0)

Setzt alle Einstellungen zurück (Port-Baudraten, Filter, Modul-Adresse, Spannung, Temperatur, LED-Farbfolge) und startet neu. Auslöser:

- **Lua-Menü:** Ordner „Werkseinstellung“ → „Zuruecksetzen“ erst auf „Sicher?“, dann innerhalb von 10 s auf „JA, jetzt“.
- **BOOT-Taste im Betrieb:** 10–15 s halten (LED blinkt rot, ab 10 s Dauer-Rot) und loslassen. Länger als 15 s = abgebrochen. BOOT beim Einstecken bleibt der USB-Flashmodus.

Vorher legt der Router eine **Rückhol-Kopie** in der zweiten Hälfte seines Einstellungsbereichs an. Lua „Reset rueckgaengig“ holt die alten Einstellungen zurück. Der Router hat kein WLAN, deshalb keine Weboberfläche.

## Brauche ich den Router überhaupt? (ELRS 4.x)

Ab ELRS 4.0 haben **ESP32-Empfänger** einen zweiten seriellen Port („Serial 2“, im ELRS-Lua oder WebUI auf „CRSF“ stellen; bei PWM-Empfängern lassen sich dafür PWM-Pins umstellen). Der Empfänger verteilt CRSF dann selbst zwischen beiden Ports.

- **Bis zu 2 Module** an einem ESP32-Empfänger: kein Router nötig.
- **Mehr als 2 Module**, **ESP8285-Empfänger** (nur ein CRSF-Port, z. B. EP1/EP2, RP1–RP3) oder Bedarf an Filtern, Telemetrie-Bremse und Geräteliste: Router verwenden.
- Mit Serial 2 kann der Router auch dort hängen, dann bleibt der erste Port für ein anderes Gerät frei.

## Mehrere Router

Jeder Router hat eine eigene WM-Adresse (0–15 → CRSF 0xC0 + Adresse). Mehrere Router im Modell (auch gemischt mit dem S3-Router) bekommen verschiedene Adressen, z. B. 15, 14, 13. Meldet ein Gerät weiter hinten dieselbe Adresse, blinkt die LED blau, und im Lua-Ordner „Geraete“ steht beim Port „Adresskonflikt!“. Nach dem Umstellen der Adresse „Geraete suchen“ → „Jetzt“ (oder Neustart), dann ist die Meldung weg. Typischer Fall: zwei Router mit derselben Adresse, dann zeigt der Sender keinen von beiden richtig an. Router lassen sich verketten; mehr als 3 Router hintereinander sind nicht sinnvoll (je ca. 0,6 ms Verzögerung).

## Anschlüsse (Kurzfassung)

| Port | TX | RX | Art |
|---|---|---|---|
| Uplink (Empfänger) | GP0 | GP1 | Hardware-UART, fest 420000 Baud |
| Port 1 | GP2 | GP3 | PIO-UART |
| Port 2 | GP4 | GP5 | Hardware-UART |
| Port 3 | GP6 | GP7 | PIO-UART |
| Port 4 | GP8 | GP9 | PIO-UART |
| Port 5 | GP10 | GP11 | PIO-UART |
| Port 6 | GP12 | GP13 | PIO-UART |
| Port 7 | GP14 | GP15 | PIO-UART |
| Spannung | GP26 | | nur mit externem Teiler 33k/10k, auf der Platine nicht vorhanden |

Lage am Board (Oberseite, USB oben): rechte Leiste GP0–GP8, untere Kante GP9–GP13 (nur Lötpads), linke Leiste 5V, GND, 3V3, GP29, GP28, GP27, GP26, GP15, GP14. Der Router braucht auch die Pads unten (5er-Stiftleiste einlöten). Mehr als 8 UARTs (2 Hardware + 6 PIO) schafft der RP2350 nicht, deshalb sind 7 Ports das Maximum.

TX des Routers an RX des Geräts und umgekehrt, GND gemeinsam. Details und Schaltplan: [hardware/README.md](hardware/README.md).

## Firmware flashen

Der RP2350 hat kein WLAN, Updates gehen immer über USB. Am einfachsten ist Weg 1, dafür braucht man keine Software.

### Weg 1: Fertige Datei (ohne Arduino IDE)

1. Die Datei holen, am einfachsten im [PiperPilot Web-Flasher](https://mnorden81.github.io/PiperPilot-Web-Flasher/): bei **CRSF-Router8** auf **Anleitung & Download** klicken und `rp2350.uf2` herunterladen. Das ist das [neueste freigegebene Release](https://github.com/mnorden81/RC-CRSF-Router-RP2350/releases/latest).
2. Nur falls ein ungetesteter Stand aus `main` gebraucht wird: angemeldet in diesem Repo auf **Actions** klicken, den Workflow **Firmware bauen** wählen, den obersten Lauf mit grünem Haken öffnen.
3. Dort ganz unten unter **Artifacts** **crsf-router8-rp2350** herunterladen und entpacken (Datei `CRSF-Router8.uf2`).
4. Steht dort nichts (Artefakte werden nach 90 Tagen gelöscht): rechts oben **Run workflow** → **Run workflow** klicken, nach ca. 3 Minuten ist ein neuer Lauf fertig.
5. Am RP2350-Zero die Taste **BOOT** gedrückt halten und dabei das USB-C-**Datenkabel** einstecken, dann loslassen.
6. Am PC erscheint ein neues Laufwerk **RP2350** (wie ein USB-Stick).
7. Die `.uf2`-Datei mit der Maus auf dieses Laufwerk ziehen. Das Laufwerk verschwindet, der Router startet von selbst neu. Fertig.

### Weg 2: Arduino IDE

**Einmalig einrichten**

1. Arduino IDE 2.x installieren (https://www.arduino.cc/en/software).
2. **Datei → Einstellungen → Zusätzliche Boardverwalter-URLs**:
   `https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json`
3. **Werkzeuge → Board → Boardverwalter**: „pico“ suchen, **Raspberry Pi Pico/RP2040/RP2350** (von Earle F. Philhower) in Version **6.3.2** installieren (damit baut GitHub).
4. Weitere Bibliotheken sind nicht nötig.

**Flashen**

1. Repo herunterladen: oben auf GitHub **Code → Download ZIP**, entpacken (oder den vorhandenen Ordner nehmen).
2. **Datei → Öffnen** und `firmware/RC_CRSF_Router_RP2350/RC_CRSF_Router_RP2350.ino` wählen.
3. **Werkzeuge → Board → Raspberry Pi Pico/RP2040/RP2350 → Waveshare RP2350 Zero** wählen. Die übrigen Einstellungen unter Werkzeuge bleiben auf Standard.
4. Beim **allerersten Mal**: BOOT-Taste gedrückt halten, USB einstecken, loslassen. Unter **Werkzeuge → Port** „UF2 Board“ wählen.
   Ab dem zweiten Mal: einfach einstecken und unter **Werkzeuge → Port** den COM-Port wählen.
5. Auf den Pfeil **Hochladen** klicken. Der Router startet danach von selbst neu.

**Wenn das Hochladen nicht klappt** (kein Port oder „No drive to deploy“): USB abziehen, BOOT gedrückt halten, wieder einstecken und mit Port „UF2 Board“ erneut hochladen.

Der serielle Monitor (115200) zeigt alle 10 s eine Statuszeile.

## Aufbau des Repos

| Ordner | Inhalt |
|---|---|
| `firmware/RC_CRSF_Router_RP2350/` | Arduino-Sketch (siehe [firmware/README.md](firmware/README.md)) |
| `archiv/` | alte Test-Firmware v0.4.8 (6 Ports, Steckbrett), nicht mehr gepflegt |
| `tests/` | Host-Tests des Routers (`sh tests/run_tests.sh`) |
| `hardware/Router/` | KiCad-Projekt der Router-Platine (geroutet, DRC ohne Fehler), nur THT-Bauteile, plus 3D-Modell `hardware/3d-modell.html` (siehe [hardware/README.md](hardware/README.md)) |
| `hardware/gehaeuse/` | 3D-Druck-Gehäuse (STL/STEP, CadQuery-Quelle, 3D-Vorschau), siehe [hardware/gehaeuse/README.md](hardware/gehaeuse/README.md) |
| `docs/` | Projektbeschreibung (DOCX), Fotos unter `docs/bilder/` |
| `CHANGELOG.md` | alle Versionen mit Änderungen |

## Herkunft

Die CRSF-Bibliothek stammt aus RC_Common (CRSF_ESP32 1.1.0), Basis ist [CRSF_ESP32 von Ziege-One](https://github.com/Ziege-One/CRSF_ESP32) (GPL-3.0).

## Prüfstand (WebUI und Lua im Browser)

In [`pruefstand/`](pruefstand/) liegt eine Seite, die die echte Weboberfläche und das Lua-Menü dieser Firmware im Browser zeigt (alle Varianten, Modul simuliert): [Prüfstand öffnen](https://raw.githack.com/mnorden81/RC-CRSF-Router-RP2350/main/pruefstand/pruefstand.html). Sie wird bei jeder Firmware-Änderung neu gebaut, die GitHub-Prüfung „Prüfstand" achtet darauf.
