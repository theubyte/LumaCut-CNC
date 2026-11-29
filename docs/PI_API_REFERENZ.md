# Pi 400: HTTP-API-Referenz (für Web-UI und Clients)

Diese Referenz beschreibt **jeden** HTTP-Endpunkt und **jedes** `op` von
`POST /api/action` des Pi-Dienstes (`pi400/marlin/web.py`, Flask). Alle
Angaben sind aus dem Code abgeleitet (`web.py`, `transport.py`,
`placement.py`, `smart_cam.py`, `camera_calibration.py`,
`firmware_flash.py`) und, wo ohne Hardware möglich, mit dem Flask-Testclient
nachgeprüft. Punkte, die nur an der echten Maschine prüfbar sind, tragen
**⚠ Hardware**.

`tests/test_pi_api_reference_doc.py` liest Routen, `op`-Namen und
Statusfelder aus dem Code und schlägt fehl, wenn hier einer fehlt. Wer einen
Endpunkt, ein `op` oder ein Statusfeld ergänzt, ergänzt es auch hier.

Verwandte Dokumente: [PI_BETRIEB.md](PI_BETRIEB.md) (Betrieb, Updates),
[PI_STATUS_UND_OFFENE_PUNKTE.md](PI_STATUS_UND_OFFENE_PUNKTE.md) (Stand,
offene Punkte), [MACHINE_API.md](../software/lumacut-studio-native/docs/MACHINE_API.md)
(wie Studio diese API nutzt).

---

## 1. Grundlagen

| Punkt | Wert |
| --- | --- |
| Basis-URL | `http://lumacut.local:8080` (Port aus `LUMACUT_HTTP`, Standard 8080). TCP 23 (`LUMACUT_TCP`) ist der LightBurn-Kanal, **kein** HTTP. |
| Server | Flask `threaded=True`: jede Anfrage in eigenem Thread. Lange Fahrten blockieren nur ihre eigene Anfrage. |
| Anfragen mit Formular | `POST /api/action`, `/api/settings`, `/api/commission`: `application/x-www-form-urlencoded` (oder `multipart/form-data`). Felder werden **nur** aus dem Formular gelesen (`request.form`), nicht aus Query-String oder JSON. |
| Datei-Uploads | `POST /api/upload`, `/api/firmware`: `multipart/form-data`, Feld `file`. |
| JSON-Body | `PUT /api/camera/calibration`, `PUT /api/camera/settings`, Materialien (`application/json`). |
| Antwortformat | JSON. Ausnahmen: `GET /` (HTML), `/api/jobs/<name>/content` (`text/plain`), `/api/camera/snapshot` (`image/jpeg`). |
| Header jeder Antwort | `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`. |
| Max. Anfragegröße | 32 MB (`MAX_CONTENT_LENGTH`). Größer → **413** (JSON). Über 1 MB muss danach noch 100 MB frei bleiben, sonst **507**. |
| Zahlen | Dezimalpunkt (`12.5`), nicht Komma. `float("abc")` scheitert mit 400 und englischem Python-Text (`could not convert string to float: 'abc'`). |

### 1.1 Erfolg und Fehler

- Erfolg: HTTP 200. Aktionen liefern immer `message` (deutscher Klartext, für
  den Nutzer gedacht), manche zusätzlich Daten (`queue`, `origin`,
  `placement`, `frame`, `position`, `detail`).
- Fehler aus dem Code: JSON `{"error": "<deutscher Text>"}`. Abbildung im
  Fehlerhandler (`handle_error`):

| Ausnahme auf dem Pi | HTTP | Typische Bedeutung |
| --- | --- | --- |
| `ValueError` (auch `FirmwareImageError`), `RuntimeError` (auch `MarlinCommandError`), `PermissionError` | **400** | Eingabe ungültig, Vorbedingung fehlt, Steuerung belegt, Firmware meldet Fehler |
| `TimeoutError`, `ConnectionError`, `serial.SerialException` | **503** | SKR nicht per USB identifiziert, USB-Gerät fehlt, Firmware-Antwort überfällig, Kamera fehlt, E-Stop ohne USB |
| `OSError` „kein Platz mehr“ | **507** | Speicherkarte voll, nichts gespeichert; die alte Datei bleibt |
| alles andere | **500** | `{"error": "Interner Fehler – Pi-Protokoll ansehen"}` |
| eigene Codes | 409 / 415 | `PUT /api/camera/calibration` (Abschnitt 4.13) |

- **Fremde Webseite: 403** bei jedem POST/PUT/DELETE, dessen `Origin` nicht zum
  `Host` passt (Abschnitt 7.2). **Speicher fast voll: 507** bei Anfragen über
  1 MB, wenn danach weniger als 100 MB frei blieben.
- Unter `/api/` sind auch 404 (unbekannter Pfad), 405 (falsche Methode) und 413
  (über 32 MB) JSON. Nur außerhalb von `/api/` kommen Werkzeug-Seiten als
  `text/html`. Ältere Pi-Stände senden auch dort HTML: ein Client liest erst den
  Text und versucht dann JSON (JS-Helfer in Abschnitt 9.2).
- Status 400 heißt „abgelehnt, nichts passiert“ **nur bei Vorbedingungen**.
  Scheitert eine bereits laufende Fahrt (z. B. Firmware-`Error:` mitten in
  `op=home`), kommt ebenfalls 400, aber die Maschine kann sich schon bewegt
  haben. Danach immer `/api/status` neu lesen.

### 1.2 Gemeinsame Vorbedingung „Steuerung frei“ (`local_owner()`)

Viele Operationen rufen zuerst `local_owner()` auf. Reihenfolge der Prüfungen
und Fehlertexte:

| Prüfung | Fehler |
| --- | --- |
| `owner == "frame"` | 400 `Rahmenfahrt läuft – abwarten oder abbrechen` |
| `owner` gesetzt (`web`, `job`, `lightburn`, `firmware`, `monitor`, `shutdown`) | 400 `Steuerung belegt durch <owner> – LightBurn zuerst trennen` (der Text nennt LightBurn auch bei `job`/`firmware`) |
| kein USB / keine LumaCut-Kennung | 503 `SKR noch nicht per USB identifiziert` |
| `state != "Idle"` (z. B. `Busy`) | 400 `SKR beschäftigt: Busy` |

`local_owner()` prüft den **E-Stop-Riegel nicht** selbst. Das erledigt der
nächste Befehl an die Firmware: `RuntimeError` `M112-Notstopp aktiv; keine weiteren
Bewegungen` bzw. bei Fahrroutinen `SKR nicht bereit / Notstopp aktiv` oder
`SKR USB nicht bereit oder Notstopp verriegelt` (503). `op=frame` prüft den
Riegel ausdrücklich.

Kurzzeichen in den Tabellen unten:

- **frei**: `local_owner()` muss bestehen.
- **referenziert**: `homed == true` (nach `op=home` bzw. G28 über LightBurn).
- **freigegeben**: Mechanik-Freigabe `config.validated == true`
  (`/api/commission`), intern `homing_verified`. Ohne sie lehnen Homing,
  Upload, Start, Rahmen und jede Fahrbewegung über den G-Code-Wächter ab
  (`Mechanik noch nicht freigegeben`,
  `Mechanik/Z-Endschalter nicht verifiziert`,
  `Fahrbewegung erst nach bestätigter Mechanik-Konfiguration freigeben`).

### 1.3 Besitzer (`owner`) und Sperren

| `owner` in `/api/status` | Wer hält die Steuerung | Ende |
| --- | --- | --- |
| `"Frei"` | niemand | – |
| `"web"` | kurz während einer synchronen Web-Aktion (`home`, `jog`, `probe`, `park`, `moveto`, …) | mit der HTTP-Antwort |
| `"job"` | Einzelauftrag (`start`/`autorun`) oder Warteschlange (`queue_run`) | Worker-Ende (fertig, Fehler, Abbruch) |
| `"frame"` | Rahmenfahrt (`op=frame`) | Worker-Ende |
| `"lightburn"` | LightBurn per TCP 23 verbunden | LightBurn trennt |
| `"firmware"` | Firmware-Update läuft | Update fertig oder Fehler |
| `"monitor"` / `"shutdown"` | Heartbeat (M114 alle 2 s, nur wenn frei) / Dienst-Ende | Sekundenbruchteile |

Zusätzlich gibt es `job_lock`: Auftrag, Warteschlange und Rahmen schließen
sich gegenseitig aus (`Ein Auftrag läuft bereits`, `Ein Auftrag oder Rahmen
läuft bereits`). Das Stopp-Signal `stop_job` ist für alle drei dasselbe
(`op=abort`, `op=estop`).

---

## 2. Endpunkt-Übersicht

| Methode | Pfad | Content-Type der Anfrage | Zweck |
| --- | --- | --- | --- |
| GET | `/` | – | Web-UI (`pi400/marlin/index.html`, Aufbau in `docs/PI_WEB_UI_REDESIGN.md`) |
| GET | `/api/status` | – | kompletter Maschinen-, Auftrags-, Rahmen-, Warteschlangenstatus |
| POST | `/api/action` | form | alle Maschinenaktionen über `op` (Abschnitt 4) |
| POST | `/api/settings` | form | Einstellungen dauerhaft speichern (jedes Feld optional, Abschnitt 4.9) |
| GET | `/api/system` | – | Softwarestand, Speicher und Temperatur des Pi, nur lesen (Abschnitt 4.9) |
| GET | `/api/backup` | – | alle Einstellungen, Materialien, Arbeitsstand und Kamera-Kalibrierung als JSON-Download (Abschnitt 4.9) |
| POST | `/api/commission` | form | Mechanik-Freigabe ein/aus |
| POST | `/api/firmware` | multipart | SKR-Firmware über USB flashen |
| POST | `/api/upload` | multipart | G-Code-Auftrag prüfen und speichern |
| GET | `/api/jobs` | – | gespeicherte Aufträge auflisten |
| GET | `/api/jobs/<name>/content` | – | G-Code eines Auftrags als Text |
| POST | `/api/jobs/<name>/delete` | – | Auftrag löschen |
| GET | `/api/jobs/<name>/geometry` | – | Motivgrenzen und Abtastkandidaten |
| GET | `/api/bedmap` | – | gespeicherte Bettkarte (Raster, Höhen relativ zu Z0) oder `bed_map: null` (Abschnitt 4.4) |
| GET | `/api/matcal` | – | letzter oder laufender Materialtest mit allen Feldern/Durchgängen (Abschnitt 4.4) |
| GET | `/api/camera/snapshot` | – | ein JPEG der Kopfkamera |
| GET | `/api/camera/captures/<name>` | – | ein Bild, das ein Auftrag während einer Laserlinie aufgenommen hat |
| DELETE | `/api/camera/captures` | – | diese Bilder löschen |
| GET | `/api/workspace` | – | Arbeitsstand lesen: Material, Bereiche, Höhenmesh, App-Einstellungen (Abschnitt 4.15) |
| PUT | `/api/workspace` | JSON | Arbeitsstand ändern (mit `base_revision`) |
| GET | `/api/workspace/project` | – | offenes Projekt (alle Platten) als JSON |
| PUT | `/api/workspace/project` | JSON | Projekt speichern (`?base_revision=n`) |
| GET | `/api/workspace/scan` | – | Scanbild (PNG) |
| PUT | `/api/workspace/scan` | PNG | Scanbild speichern (`?base_revision=n`) |
| DELETE | `/api/workspace/scan` | Query | Scanbild löschen (`?base_revision=n`) |
| GET | `/api/projects` | – | gespeicherte Projekte auf dem Pi (Abschnitt 4.17) |
| GET | `/api/projects/<name>` | – | ein gespeichertes Projekt als JSON |
| POST | `/api/projects` | JSON | Projekt unter `?name=` speichern (gleicher Name = ersetzt) |
| DELETE | `/api/projects/<name>` | – | gespeichertes Projekt löschen (`<name>` = id aus der Liste) |
| GET | `/api/camera/settings` | – | feste Belichtung/Weißabgleich/Licht lesen |
| PUT | `/api/camera/settings` | JSON | feste Belichtung/Weißabgleich/Licht speichern |
| GET | `/api/app/android` | – | neueste Android-App auf dem Pi (Version, Prüfsumme) – Abschnitt 4.15 |
| GET | `/api/app/android.apk` | – | die APK zum Installieren |
| GET | `/api/camera/calibration` | – | Kamera-Kalibrierung lesen |
| PUT | `/api/camera/calibration` | JSON | Kamera-Kalibrierung schreiben (mit Revision) |
| GET | `/api/materials` | – | Material-Datenbank lesen (Abschnitt 4.14) |
| POST | `/api/materials` | JSON | Material anlegen (mit `base_revision`) |
| PUT | `/api/materials/<name>` | JSON | Material ändern (`<name>` = Material-`id`) |
| DELETE | `/api/materials/<name>` | Query | Material löschen (`?base_revision=n`) |

`<name>` ist ein reiner Dateiname (`Path(name).name == name`, kein `/`, kein
`..`), in URLs mit `encodeURIComponent` kodieren.

Alle `op`-Werte von `POST /api/action`:

| Gruppe | `op` |
| --- | --- |
| Not-Aus | `estop`, `estop_reset` |
| Verbindung/Abfrage | `connect`, `info`, `position`, `endstops` |
| Bewegung | `home`, `jog`, `park`, `moveto`, `probe`, `motion_test`, `motion_limits` |
| Bettkarte | `bedmap`, `bedmap_clear` |
| Messen | `line_laser` |
| Zubehör | `light`, `exhaust` |
| Ursprung/Platzierung | `origin_set`, `origin_clear`, `place`, `place_clear` |
| Aufträge | `start`, `autorun`, `abort`, `frame` |
| Warteschlange | `queue_add`, `queue_run`, `queue_pause`, `queue_skip`, `queue_remove`, `queue_clear` |

Unbekanntes oder fehlendes `op` → 400 `Unbekannte Aktion: <op>`.

---

## 3. `GET /api/status`

Liefert immer HTTP 200 (auch ohne USB), außer der Dienst ist abgestürzt.

### 3.1 Sperrverhalten: `busy` und `stale_ms`

`machine_snapshot()` wartet **höchstens 0,25 s** (`STATUS_LOCK_WAIT_S`) auf
die Maschinensperre. Homing, Parken, Abtasten, `moveto`, `jog` und jede
Rahmenkante (M400) halten die Sperre für die ganze Fahrt.

- Sperre frei: vollständiger, konsistenter Status, `busy: false`,
  `stale_ms: 0`. Wird als Cache gemerkt.
- Sperre belegt: **letzter vollständiger Status aus dem Cache**, darüber
  live gelesen: `state`, `owner`, `homed`, `z_homed`, `emergency_latched`,
  `laser_armed`, `laser_cooling_fan_on`, `position`, `fault`,
  `workpiece_surface_z`, `connected`. Dazu `busy: true` und `stale_ms` = Alter
  des Cache-Anteils in ms.
- Sonderfall: Sperre belegt **und noch nie ein Cache** (direkt nach
  Dienststart): `stale_ms: null`, und **alle Transportfelder außer den
  Live-Feldern fehlen** (z. B. `identity`, `recent`, `stream_window`). Clients
  müssen fehlende Felder vertragen.
- Die Felder aus `web.py` (`job`, `frame`, `queue`, `activity`, `origin`,
  `config`, `camera`, …) sind immer aktuell, auch bei `busy: true`.
- `position` ist während einer Fahrt die **letzte von M114 gemeldete**
  Position, nicht die Live-Position (die Firmware meldet die geplante Endposition).
  ⚠ Hardware

### 3.2 Felder

Transportfelder (`MarlinTransport.status()` in `transport.py`):

| Feld | Typ | Bedeutung |
| --- | --- | --- |
| `connected` | bool | USB offen **und** LumaCut-Kennung per M115 bestätigt |
| `state` | string | `"Disconnected"`, `"Idle"`, `"Busy"` (Befehl unterwegs) |
| `owner` | string | `"Frei"` oder Besitzer (Abschnitt 1.3) |
| `identity` | string | M115-Kennung der SKR-Firmware (enthält den Build-Stempel), `""` ohne Verbindung |
| `homed` | bool | XYZ referenziert; fällt nach E-Stop, USB-Verlust, Firmware-Update auf `false` |
| `z_homed` | bool | Z referenziert |
| `z_probe_supported` | bool \| null | Firmware meldet `Cap:Z_PROBE` (null = noch unbekannt) |
| `emergency_latched` | bool | M112-Riegel aktiv: alles außer `estop`/`estop_reset` wird abgelehnt |
| `firmware_upload_supported` | bool | Firmware meldet `Cap:SELF_UPDATE:1` (Voraussetzung für `/api/firmware` mit `.bin`) |
| `firmware_avr_port` | string/null | CH340-Port (Anet-Board oder Atomstack) für `/api/firmware` mit `firmware.hex`; `null` = kein CH340 |
| `firmware_release` | object | Firmware-Update von GitHub (§4.16): `number`, `commit`, `board` (`skr`/`anet`/null), `board_name`, `running_build` (aus M115), `release_build`, `update_available`, `checked_at`, `error` |
| `panel` | object\|null | Bedienpanel am USB (§4.16, `panel.py`): `connected`, `port`, `version` (meldet das Panel), `available` (Firmware in `panel_fw/` auf dem Pi), `update_available`, `auto`, `esptool`, `state` (`idle`/`flashing`/`done`/`error`), `message`, `target`; null ohne Panel-Brücke |
| `firmware_update` | object | `{state, progress, message}`; `state` ∈ `idle`, `uploading`, `rebooting`, `done`, `error`; `progress` 0..100 |
| `homing_verified` | bool | = Mechanik-Freigabe (`config.validated`) |
| `reference` | object | `{switch_check, lost}`: Referenzprüfung über die X/Y-Endschalter. `switch_check` `true` = nach dem Referenzieren waren beide Schalter auf X0/Y0 gedrückt, die Prüfung ist aktiv (`false` = Schalter erreichen X0/Y0 nicht, Prüfung aus; `null` = noch nicht referenziert). Steht der Kopf laut Pi auf X0/Y0 (nach Referenzieren/Parken) und ein Schalter ist offen – geprüft nach dem Parken, alle 2 s im Leerlauf und vor `start`/`autorun`/`frame` –, fällt `homed` auf `false` und `lost` nennt den Grund (Kopf von Hand bewegt oder Schritte verloren); `autorun` referenziert dann zuerst. Nach jedem Referenzieren wieder `""`. Beim Verbinden sendet der Pi `M84 S0`: die Motoren halten auch im Leerlauf. |
| `position` | [x, y, z] \| null | letzte M114-Position in Maschinen-mm |
| `fault` | string | letzter Fehler (z. B. nach E-Stop), `""` wenn keiner |
| `lights` | bool | Licht (LED-Streifen an PC8) an |
| `light_brightness` | number | eingestellte Helligkeit 1..100 % (gilt, wenn `lights` an) |
| `light_dimmable` | bool \| null | `true` = `M355` beantwortet, `null` = seit dem Verbinden noch nicht geschaltet |
| `light_effects` | bool | Lichteffekte bei Referenzieren, Auftragsstart, Auftragsende, Fehler |
| `exhaust` | bool | Abluft (M8) an |
| `laser_armed` | bool | Laser per `M3 I` scharf; außerhalb eines Auftrags immer `false` |
| `laser_cooling_fan_on` | bool | Laserversorgung/Kühlung (FAN1/PC6) an |
| `service_laser_percent` | int | Service-Regler: aktuelle Leistung 0–100 % |
| `service_password_set` | bool | Service-Menü (Laser) hat ein Passwort (`op=service_password`) |
| `workpiece_surface_z` | number \| null | gemessene Werkstückoberfläche (Z, mm) nach `op=probe`/G30; kann bis −3 mm sein (das Bett liegt unter Z0) |
| `workpiece_above_bed_mm` | number \| null | gemessene Oberfläche über dem Bett an der angetasteten Stelle (= Werkstückdicke), nur mit Bettkarte |
| `material_calibration` | object \| null | letzter oder laufender Materialtest (`op=matcal`): `kind` (`engrave`/`cut`), `material`, `state` (`running`, `complete`, `error`, `aborted`), `steps` (Felder bzw. Durchgänge bisher), `last` (letztes Feld bzw. letzter Durchgang wie in `GET /api/matcal`), `result`, `saved` (`[{id, name, process}]` der gespeicherten Materialien), `error`; `null` = noch keiner |
| `bed_map` | object \| null | Zusammenfassung der Bettkarte: `measured_at`, `cols`, `rows`, `lowest`, `highest`, `range`, `mean` (mm relativ zu Z0), `missing` (Punkte ohne Bettkontakt); `null` = keine gemessen |
| `park_corner_mm` | object | `{x: 78, y: 35}`: Park-Ecke an X0/Y0 (Kopf v6 + 1 cm), dort wird nie gelasert; sonst ganze Fläche. Mit gesperrtem Streifen (`op=work_band`) ist `x` der ganze X-Fahrweg |
| `probe_xy_offset_mm` | [dx, dy] \| null | Versatz Taster ↔ Laserpunkt |
| `cutting_bounds` | object | `{x_min: 0, y_min: 0, x_max: travels.x, y_max: travels.y}` ohne die Park-Ecke |
| `probe_minimum_z` | number \| null | tiefstes erlaubtes Z über dem Werkstück |
| `laser_focus_z` | number \| null | Fokus-Z = Oberfläche + Fokusabstand − Schalter-zu-Spitze-Offset |
| `cooldown_remaining_s` | int \| null | Nachlauf der Laserkühlung in s |
| `serial_errors` | int | Zähler serieller Fehler |
| `command_count` | int | Zähler gesendeter Befehle |
| `stream_window` | int | Streaming-Fenster 1..16 (`LUMACUT_STREAM_WINDOW`, Standard 16 seit 29.11.2026, vorher 8) |
| `streamed_count` | int | Zähler gestreamter Auftragszeilen |
| `stream` | object | Datenfluss des laufenden bzw. letzten Auftrags, auch im Cache-Status live: `{lines, runs, planner_blocks, min_queued_blocks, mean_queued_blocks, half_empty, near_empty, first_near_empty_line, max_write_gap_ms, max_ack_wait_ms}`. `planner_blocks` = größtes gemeldetes `P` der Firmware (0.2.6: 127, ab 0.2.7: 319). Gezählt wird erst, wenn der Planer in einem Lauf einmal voll war (ein Lauf endet bei jedem einzeln gesendeten Befehl). `near_empty` > 0 = Zeilen kamen zu spät, der Kopf bremst dort mit brennendem Laser. `max_write_gap_ms` = längste Sendepause des Pi im vollen Lauf. |
| `lightburn_clients` | int | Zähler bisheriger LightBurn-Verbindungen (kein „gerade verbunden“; dafür `owner == "lightburn"`) |
| `recent` | string[] | letzte 25 Zeilen des seriellen Protokolls |

Felder aus `web.py` (`status()`):

| Feld | Typ | Bedeutung |
| --- | --- | --- |
| `busy` | bool | Status aus Cache (Abschnitt 3.1) |
| `stale_ms` | int \| null | Alter des Cache-Anteils |
| `activity` | string | `"framing"` (Rahmen läuft), `"job"` (Auftrag `homing`/`probing`/`running` oder Warteschlange `running`/`pausing`), sonst `"idle"`. Achtung: Firmware-Update, LightBurn und kurze Web-Fahrten erscheinen hier als `"idle"`; dafür `owner` lesen. |
| `job` | object | `{file, state, line, total, error, probe, phase, optimizer, stream}`; `stream` = `stream` (siehe Transport-Felder) am Ende des Auftrags, solange er läuft `null`; `optimizer` = Ergebnis der Auftragsplanung im automatischen Ablauf `{applied, reason, before_s, after_s, seconds, blocks}`, sonst `null`; `phase` = genauerer Schritt solange aktiv: `homing`, `probing`, `focusing` (Höhenkorrektur rechnen), `running`, `finishing` (letzte gepufferte Bahnen), `parking`; sonst `null`. Ein `autorun` beginnt direkt mit `homing`/`probing`, nie mit `running`/`line=0`. `error` ist ein deutscher Satz mit dem nächsten Schritt (Abbruch: `Abgebrochen`); `probe` = `{done, total}` der Abtastpunkte bei `autorun` (ab `probing`, bleibt danach stehen), sonst `null`; `state` ∈ `idle`, `homing`, `probing`, `running`, `complete`, `aborted`, `error`. Bleibt nach dem Ende auf `complete`/`aborted`/`error` stehen. |
| `frame` | object | `{state, mode, line, total, error}`; `state` ∈ `idle`, `running`, `complete`, `aborted`, `error`; `mode` ∈ `""`, `box`, `hull` |
| `queue` | object | `{items, state, current, max}` (siehe unten) |
| `origin` | object | `{modes, anchors, coord_convention, user, placement}` (siehe unten) |
| `features` | string[] | Merkmale des Pi-Stands: `autorun_mesh` = `op=autorun` tastet selbst ab und korrigiert den Fokus (Apps laden den Auftrag ohne Z hoch), `materials` = `/api/materials` vorhanden, `app_update` = `/api/app/android` (App-Updates über den Pi), `camera_settings` = `/api/camera/settings` und Snapshots in genau der angefragten Größe, `workspace` = `/api/workspace…`, `report` = `op=report`, `backup` = `GET /api/backup`, `exhaust_auto` = Abluft-Automatik und `machine_name` in `/api/settings`, `bed_map` = Bettkarte (`op=bedmap`, `GET /api/bedmap`), `material_calibration` = Materialtest mit Kamera (`op=matcal`, `GET /api/matcal`), `projects` = Projektablage `/api/projects`. Fehlt bei älteren Pi-Ständen. |
| `coord_convention` | string | `"origin_top_right"`: Bedeutung der Ankernamen (siehe `op=place`). Fehlt bei Pi-Ständen vor 2026-10-26; Studio tauscht dann links/rechts. |
| `estimated_tip_gap_mm` | number \| null | geschätzter Abstand Spitze ↔ Werkstück (nur wenn referenziert, Position und Oberfläche bekannt). Schätzung, keine Messung. |
| `estimated_focus_adjust_mm` | number \| null | Fokusabstand − `estimated_tip_gap_mm` (nur Anzeige) |
| `firmware` | string | immer `"marlin"` |
| `expected_pwm` | string | `"PA9 / M3 I / S0..255"` (Info) |
| `io` | object | Klartext-Belegung `laser_supply_switch`, `laser_pwm`, `fan_cooldown`, `exhaust`, `lights`, `aux` (Info) |
| `config` | object | gespeicherte Einstellungen: `scan_offset`, `blocked_band_y_mm`, `job_optimize`, `job_optimize_budget_s`, `travel_lift_always`, `validated`, `z_clearance_mm`, `focus_gap_mm`, `z_switch_tip_offset_mm`, `probe_offset_x_mm`, `probe_offset_y_mm`, `travels` `{x: 390, y: 370, z: 80}` (z wird beim Start auf höchstens 80 begrenzt), `user_origin`, `light_brightness`, `light_effects`, `camera` (wie `GET /api/camera/settings`), `motion` `{accel, speed}` (Bewegungs-Kalibrierung, `null` = Firmware; am Atomstack-Board höchstens dessen `$120`/`$110`, z. B. 1000 mm/s² / 100 mm/s), `thickness_tolerance_mm` (2,0: so weit darf die abgetastete Oberfläche von der Materialstärke abweichen), `line_laser_gpio` (BCM-Pin des Mess-Linienlasers oder `null`), `machine_name` (Gerätename, Standard „LumaCut“), `exhaust_auto` (Abluft beim Auftragsstart an), `exhaust_after_s` (Abluft-Nachlauf nach dem Auftrag, 0..900 s, Standard 60), `frame_power_pct` (Laserleistung beim Rahmen, 0..1 %, 0 = Laser aus), `park_z_mm` (Parkhöhe über dem Bett in der Park-Ecke nach Referenzieren und Parken, 0..20 mm, Standard 1, 0 = auf Fahrhöhe), `z_speed_mm_s` (Z-Höchsttempo `M203 Z`, 2..30 mm/s, Standard 9; Z-Fahrten fordern es an) |
| `line_laser` | object | `{gpio, on}`: roter Mess-Linienlaser am Kopf (3D-Höhe), geschaltet über einen Pi-GPIO (BCM); `gpio` `null` = nicht eingebaut |
| `sync` | object | `{workspace, project, scan}`: Revisionen des Arbeitsstands auf dem Pi (Abschnitt 4.15). Ändert sich eine, holt jedes Gerät nur diesen Teil neu. |
| `travel_z_mm` | number | Fahrhöhe über unbekanntem Gelände = Stärke des gewählten Materials + 20 mm, mindestens `z_clearance_mm`, höchstens 80. Alle Pi-Fahrten (moveto, Abtasten, Parken, nach dem Referenzieren, lange Leerfahrten im Auftrag) gehen mindestens so hoch. |
| `home_needs_confirm` | bool | `true`: die Firmware kennt Z nicht und der Pi hat keine gemerkte Höhe – `op=home` bzw. `op=autorun` brauchen `clear=1` (Bediener bestätigt, dass der Kopf frei über allem steht). |
| `disk_free_mb` | number | freier Platz auf der Speicherkarte in MB (Datenordner des Pi) |
| `camera` | object | `{device, available}`: Gerätepfad (`LUMACUT_CAMERA`, Standard `/dev/video0`) und ob er existiert (sagt nichts darüber, ob ffmpeg ein Bild bekommt) |

`job.line` / `job.total`: `total` = Zahl der Auftragszeilen; `line` zählt
Zeilen, die **an die Firmware übergeben** wurden. Durch das Streaming-Fenster
(`stream_window`) und die Warteschlange der Firmware läuft `line` der tatsächlichen
Bewegung voraus. Für eine Fortschrittsanzeige reicht das; für „jetzt fertig“
gilt nur `job.state == "complete"`. ⚠ Hardware

`queue`:

| Feld | Typ | Bedeutung |
| --- | --- | --- |
| `items` | array | Einträge in Reihenfolge (ohne internen `sha`) |
| `items[].id` | int | fortlaufend ab 1, für `queue_skip`/`queue_remove` |
| `items[].file` | string | Auftragsdatei |
| `items[].origin` | string | eingefrorener Ursprung (`absolute`, `current`, `user`) |
| `items[].anchor` | string | eingefrorener Bezugspunkt |
| `items[].dx` | number | eingefrorener Versatz X in mm |
| `items[].dy` | number | eingefrorener Versatz Y in mm |
| `items[].target` | [x, y] \| null | Zielpunkt des Bezugspunkts |
| `items[].bounds` | object \| null | Motivgrenzen nach Versatz `{xmin, ymin, xmax, ymax}` |
| `items[].state` | string | `queued`, `running`, `done`, `skipped`, `aborted`, `error` |
| `items[].error` | string | Fehlertext |
| `state` | string | `idle`, `running`, `pausing` (hält nach dem laufenden Auftrag), `paused`, `stopped` (Fehler/Abbruch), `complete` |
| `current` | int \| null | `id` des laufenden Eintrags |
| `max` | int | 50 |

`origin`:

| Feld | Typ | Bedeutung |
| --- | --- | --- |
| `modes` | string[] | `["absolute", "current", "user"]` |
| `anchors` | string[] | `["tl", "tr", "bl", "br", "center"]`, Ecken **wie von vorne gesehen**: X0/Y0 (Endschalter) liegt oben rechts, Maschinen-X wächst nach links, Y nach vorne. `tr` = (kleinstes X, kleinstes Y) = Schalterecke, `tl` = (größtes X, kleinstes Y), `br` = (kleinstes X, größtes Y), `bl` = (größtes X, größtes Y). Seit 2026-10-26, erkennbar an `coord_convention` = `origin_top_right`; davor bedeutete `l` kleines X. |
| `coord_convention` | string | wie oben im Status |
| `user` | [x, y] \| null | gespeicherter Benutzer-Ursprung |
| `placement` | object \| null | aktive Platzierung `{file, origin, anchor, dx, dy, target, bounds, travel}` |

---

## 4. Endpunkte im Detail

### 4.1 `GET /`

Liefert `index.html` aus `pi400/marlin/`. Die neue Web-UI ersetzt diese
Datei; weitere statische Dateien liefert der Dienst **nicht** aus
(`static_folder=None`). CSS/JS also inline einbetten oder eine Route
ergänzen lassen.

### 4.2 `POST /api/action` – Not-Aus

#### `op=estop`

| | |
| --- | --- |
| Parameter | keine |
| Vorbedingungen | **keine**: nimmt weder `local_owner()` noch die Maschinensperre; wirkt auch bei Besitzer `job`, `frame`, `lightburn`, `firmware` |
| Wirkung | setzt `stop_job` (Auftrag/Rahmen/Warteschlange brechen ab), schreibt `M112` direkt auf USB (die Firmware wertet es beim Empfang aus), setzt `emergency_latched`, `homed`/`z_homed`/`laser_armed` = false, `fault` |
| Erfolg | 200 `{"message": "M112 ausgelöst – physischen Not-Aus prüfen"}` |
| Fehler | 503 `Software-Notstopp NICHT übertragen: USB getrennt, physischen Not-Aus benutzen` (**Riegel wird trotzdem gesetzt**); 503/500 `Software-Notstopp fehlgeschlagen: …` bei Schreibfehler |
| Danach | SKR hängt in `kill()`; erst SKR-Reset (Taste oder 24 V/USB trennen), dann `op=estop_reset`, dann neu referenzieren. ⚠ Hardware |

Idempotent: mehrfaches Senden ist unschädlich. UI soll bei Netzfehler
wiederholen (Abschnitt 9.2).

#### `op=estop_reset`

| | |
| --- | --- |
| Parameter | keine |
| Vorbedingungen | Besitzer frei (`Steuerung belegt: <owner>`) |
| Wirkung | schließt USB, verbindet neu (M115 + Kennung), sendet `M999`; bei Erfolg Riegel und `fault` gelöscht. Die Firmware antwortet auch verriegelt auf M115, ein Reset ist nicht nötig. Danach nicht referenziert |
| Erfolg | 200 `Notstopp quittiert, bitte neu referenzieren`, oder `Kein Notstopp aktiv` wenn kein Riegel |
| Fehler | 400 `SKR antwortet nicht: USB prüfen, Reset-Taste am SKR drücken oder 24 V und USB kurz trennen (…)` – Riegel bleibt |
| Dauer | einige Sekunden (Port öffnen, M115) |

### 4.3 `POST /api/action` – Verbindung und Abfragen

#### `op=connect`

| | |
| --- | --- |
| Parameter | keine |
| Vorbedingungen | kein Riegel, kein Client verbunden (sonst 400 `M112-Notstopp verriegelt – erst Notstopp quittieren` bzw. `SKR noch nicht bereit, während Client verbunden ist`) |
| Wirkung | öffnet USB (falls zu), prüft M115 + LumaCut-Kennung. Der Heartbeat versucht das ohnehin alle 8 s. |
| Erfolg | 200 `M115 + LumaCut-Kennung bestätigt` |
| Fehler | 400 `Fremde oder alte Firmware: LumaCut-CNC-Kennung im M115 fehlt` (auch jedes Marlin-Abbild), Fehlermeldung `Emergency stop`, wenn die Firmware noch verriegelt ist (dann setzt auch der Pi den Riegel); 503 bei Timeout; **500** `Interner Fehler – Pi-Protokoll ansehen`, wenn das USB-Gerät fehlt (`SerialException` wird nicht abgebildet) |

#### `op=info` / `op=position` / `op=endstops`

| | |
| --- | --- |
| Parameter | keine |
| Vorbedingungen | **frei** |
| Wirkung | sendet `M115` / `M114` / `M119` (Timeout 12 s) |
| Erfolg | 200 `{"message": "<Antwortzeilen, mit \n getrennt>"}` |
| Fehler | Abschnitt 1.2; 503 `Keine Bestätigung der Firmware vor Fristablauf` |

#### `op=report`

| | |
| --- | --- |
| Parameter | `cmd`: genau eine der Abfragen `M114`, `M115`, `M119`, `M122` (nur lesen, ohne Parameter; `M122` = TMC-Treiberstatus, braucht 24 V) |
| Vorbedingungen | **frei** |
| Wirkung | sendet die Abfrage (Timeout 15 s); Diagnose-Seite der Web-UI |
| Erfolg | 200 `{message, cmd, lines: [<Antwortzeilen>]}` |
| Fehler | 400 `Nur Abfragen: M114, M115, M119, M122`; Abschnitt 1.2 |

### 4.4 `POST /api/action` – Bewegung

Alle Bewegungen sind **synchron**: die HTTP-Antwort kommt erst nach dem Ende
der Fahrt. Client-Timeout großzügig wählen (Abschnitt 8.3).

#### `op=home`

| | |
| --- | --- |
| Parameter | `clear=1` optional: Bediener bestätigt, dass der Kopf frei steht (nur nötig bei `home_needs_confirm`) |
| Vorbedingungen | **frei**, **freigegeben** (sonst 400 `Mechanik/Z-Endschalter nicht verifiziert`), kein Riegel |
| Wirkung | atomare sichere Referenzfahrt (dieselbe wie LightBurn-G28): erst auf die Fahrhöhe (`travel_z_mm`; bei unbekanntem Z relativ um Fahrhöhe − gemerkte letzte Höhe, mindestens 5 mm, nie über Z80; ohne gemerkte Höhe 400 `Kopfhöhe unbekannt: … bestätigen`, außer `clear=1`), dann `G28 X Y R0` in die leere 30-mm-Zone, dann Z auf Maschinenboden Z=0 und in der Ecke auf die Fahrhöhe. Verwirft eine Platzierung mit `origin=current`. Die letzte bekannte Z-Höhe hält der Pi in `/var/lib/lumacut/marlin/last_z.json`. |
| Erfolg | 200 `X/Y zuerst, danach Maschinenboden Z=0 und Z-Rückzug: referenziert.` |
| Fehler | Abschnitt 1.2; Firmware-Fehler 400; 503 bei Timeout (Teilschritte bis 150 s) |
| Hinweis | Die 30-mm-Bänder an X0 und Y0 müssen frei von Material sein. ⚠ Hardware |

#### `op=jog`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `axis` | string | `X`, `Y`, `Z` (Groß-/Kleinschreibung egal) |
| `distance` | number | genau `-10`, `-1`, `-0.1`, `0.1`, `1`, `10` (mm) |

| | |
| --- | --- |
| Vorbedingungen | **referenziert** (zuerst geprüft: 400 `Maschine muss zuerst referenziert werden`), dann **frei**, Fahrt nur mit **Freigabe** (Wächter) |
| Wirkung | `M5 I`, `G91`, `G0 <Achse><±d> F1800` (Z: F360), `M400`, `G90`, `M114`. Verwirft Platzierung `current`. Prüft **keine** Arbeitsraumgrenzen selbst; die Firmware lehnt mit `Error:Out of bounds` ab. ⚠ Hardware |
| Erfolg | 200 `Bewegung ausgeführt: X 1.0` |
| Fehler | 400 `Ungültige Achse oder Schrittweite` |

#### `op=supply_test`

| | |
| --- | --- |
| Parameter | `seconds`: 1..30 (Standard 15) |
| Vorbedingungen | **frei**, Referenz nicht nötig; kein Notstopp |
| Wirkung | `M5 I`, `M400`, `M106 P0 S255` (Laser-Relais an, kein Strahl), warten, `M5 I`, `M107 P0`. Zum Messen der 24-V-Laserversorgung. ⚠ Hardware |
| Erfolg | 200 `Laserversorgung 15 s an (ohne Strahl), wieder aus.` |

#### `op=service_password` / `op=service_unlock`

| | |
| --- | --- |
| Parameter | `service_password`: `new` (≥ 4 Zeichen), `old` (nötig, wenn schon gesetzt); `service_unlock`: `password` |
| Wirkung | Passwort des Service-Menüs setzen bzw. prüfen. Gespeichert nur als PBKDF2-Hash (`service_password.json`). Falsches Passwort: 400 nach 1 s; langsame Prüfungen laufen nacheinander, auch parallele Anfragen schaffen also höchstens etwa einen Versuch pro Sekunde. Ein richtiges Passwort merkt sich der Pi 60 s als HMAC mit einem zufälligen Schlüssel im Speicher (nie das Passwort), damit Regler und `op=service_laser_ping` nicht jedes Mal PBKDF2 rechnen. Beschädigte Datei: Menü bleibt gesperrt (400 „beschädigt“), `service_password_set` bleibt `true`; neu setzen erst nach Löschen der Datei auf dem Pi. Status: `service_password_set` |

#### `op=service_supply`

| | |
| --- | --- |
| Parameter | `password`, `state`: `on` / `off` |
| Wirkung | `M5 I`, `M400`, dann `M106 P0 S255` (an) bzw. `M107 P0` (aus). Strahl aus, bleibt wie gesetzt (kein Timer). Status: `laser_cooling_fan_on`. ⚠ Hardware |

#### `op=service_laser`

| | |
| --- | --- |
| Parameter | `password`, `percent`: 0..100 |
| Vorbedingungen | frei, Referenz nicht nötig; kein Notstopp; **Go des Besitzers, Material unter der Düse geprüft** |
| Wirkung | Beim Einschalten `M5 I`, `M400`, dann `M3 S<round(percent·2,55)>`; 0 = `M5`. Keine Zeitgrenze, 24 V bleiben wie gesetzt. Die Seite meldet sich alle 1,5 s mit `op=service_laser_ping` (`password`, ändert nie die Leistung); bleibt das 5 s aus, schaltet der Pi mit `M5` ab. Status: `service_laser_percent`. Laser im Stillstand! ⚠ Hardware |

#### `op=ttl_test`

| | |
| --- | --- |
| Parameter | `seconds`: 1..10 (Standard 10) |
| Vorbedingungen | **frei**, Referenz nicht nötig; kein Notstopp |
| Wirkung | `M5 I`, `M400`, `M107 P0` (Laser-Relais aus), `M3 S255`, `G4`, `M5`. TTL-Pin (PA9 an EXP3) ~5 V zum Messen, Laser ohne Versorgung. ⚠ Hardware |
| Erfolg | 200 `TTL-Pin 10 s auf S255 (Relais aus), wieder aus.` |

#### `op=axis_test`

| | |
| --- | --- |
| Parameter | `axis`: `X` oder `Y`; `distance`: genau `-10`, `-5`, `-1`, `1`, `5`, `10` (mm, Minus = zum Endschalter) |
| Vorbedingungen | **frei**, **nicht** referenziert nötig (Richtungsprüfung vor der ersten Referenz); kein Notstopp; **Go des Besitzers** |
| Wirkung | `M5 I`, `G92` auf Bereichsmitte, `G91`, `G0 ±d F300`, `M400`, `G90`, `M114`. Setzt `homed` zurück. ⚠ Hardware |

#### `op=z_test`

| | |
| --- | --- |
| Parameter | `distance`: genau `-10`, `-5`, `-1`, `1`, `5`, `10` (mm, + = hoch); optional `speed` 2..30 mm/s (Tempotest: hebt `M203 Z` nur für diese Fahrt an, Standard 2) |
| Vorbedingungen | **frei**, **nicht** referenziert nötig (Richtungsprüfung nach Antriebswechsel); kein Notstopp |
| Wirkung | `M5 I`, `G91`, `G0 Z±d F120` (bzw. `F<speed·60>`, davor/danach `M203 Z`), `M400`, `G90`, `M114`. Nur Z, Standard 2 mm/s. Setzt `homed`/`z_homed` zurück und verwirft Werkstückhöhe und Platzierung `current`. ⚠ Hardware, Go des Besitzers |
| Erfolg | 200 `{message: "Z-Test +10 mm gefahren …", lines}` |
| Fehler | 400 `Z-Test: Schrittweite ±1, ±5 oder ±10 mm`; Abschnitt 1.2 |

#### `op=park`

| | |
| --- | --- |
| Parameter | keine |
| Vorbedingungen | **frei**, **referenziert** (`Parken erst nach gültiger XYZ-Referenzfahrt`), kein Riegel (`SKR nicht bereit / Notstopp aktiv`) |
| Wirkung | wie LightBurn-M2/Auftragsende: Laser aus (`M5 I`), Z nur nach oben (max. aus aktueller Höhe, Rückzug, Oberfläche + Abstand; >80 mm → Fehler), dann `G0 X0 Y0 F9000`; startet Kühlungsnachlauf |
| Erfolg | 200 `Geparkt: Laser aus, Z-Rückzug, X0/Y0` |
| Fehler | 400 `Z-Position außerhalb konfiguriertem Z-Hub`, `Parkhöhe unbekannt: keine Fahrt` |

#### `op=moveto`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `x` | number | 0..390 (Maschinen-mm) |
| `y` | number | 0..370 |

| | |
| --- | --- |
| Vorbedingungen | **frei**, **referenziert** (`Fahren erst nach gültiger XYZ-Referenzfahrt`), kein Riegel, Laser nicht scharf (`Fahren bei aktivem Laser unzulässig`) |
| Wirkung | Laser-aus-Fahrt (für Kamera-Scan/Positionieren): `M5 I`, `M400`, Z nur anheben auf `z_clearance_mm`, `G0 X Y F9000`, `M400`, `M114`. Darf in die 30-mm-Zone (Laser aus). Verwirft Platzierung `current`. |
| Erfolg | 200 `{"message": "Kopf auf X120.0 Y80.0", "position": [x, y, z]}` |
| Fehler | 400 `Ziel außerhalb X0..390 / Y0..370` (auch bei fehlendem/NaN-Wert); nicht-numerisch → 400 Python-Text |

#### `op=line_laser`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `on` | `1`/`0` | an/aus |

| | |
| --- | --- |
| Vorbedingungen | Pin unter `POST /api/settings` (`line_laser_gpio`, 2..27, leer = keiner) eingetragen, sonst 400 `Linienlaser nicht eingerichtet …` |
| Wirkung | schaltet den roten Mess-Linienlaser (5 mW, brennt nichts) per `pinctrl set <pin> op dh/dl`; nach 120 s schaltet er sich selbst aus. Bewegt nichts. |
| Erfolg | 200 `{"message": "Linienlaser an", "line_laser": {"gpio": 17, "on": true}}` |
| Fehler | 400 `Linienlaser-Pin GPIO … nicht schaltbar: …` |

#### `op=motion_test`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `accel` | number | 100..20000 mm/s² (Testbeschleunigung X/Y) |
| `speed` | number | 10..500 mm/s (Testtempo X/Y) |
| `x`, `y` | number | Mitte der Fahrt (Maschinen-mm), `x ± span` in 0..390, `y ± span` in 0..370 |
| `span` | number, optional | 5..120 mm, Standard 40 |
| `cycles` | int, optional | 1..30, Standard 6 |

| | |
| --- | --- |
| Vorbedingungen | **frei**, **referenziert**, kein Riegel, Laser nicht scharf (wie `op=moveto`) |
| Wirkung | Bewegungs-Kalibrierung der App, Laser aus: `M5 I`, Z nur anheben, `G0` zur Mitte, dann nur für den Test `M201`/`M203`/`M204` mit `accel`/`speed`, je Zyklus von der Mitte aus ±X, ±Y und beide Diagonalen um `span` hin und zurück (endet genau in der Mitte), `M400`; danach die gespeicherten Grenzen zurück (auch bei Fehler). Ein Schrittverlust zeigt sich, wenn die App danach an derselben Stelle wieder lasert. Verwirft Platzierung `current`. |
| Erfolg | 200 `{"message": "Testfahrt … fertig", "position": [x, y, z]}` |
| Fehler | 400 `Beschleunigung 100..20000 mm/s², Tempo 10..500 mm/s`, `Testbewegung außerhalb X0..390 / Y0..370` |

#### `op=scan_offset`

Hin/Rück-Ausgleich für Rasterzeilen im automatischen Ablauf. `table=1000:-0.44,3000:-0.64`: Tempo in mm/min, gemessener Abstand „Zeile in +X minus Zeile in −X“ in mm, zwischen den Werten linear, außerhalb der jeweils letzte Wert. `table` leer: aus. Antwort: `{message, scan_offset}`. Während eines Auftrags abgelehnt.

#### `op=work_band`

Sperrt den oberen Streifen über die ganze Breite. `y=35`: In Y0..35 wird nirgends gelasert, Platzieren, Abtastpunkte und Materialtest lehnen das ab, das Fahren bleibt erlaubt. `y` leer: wieder nur die Park-Ecke. Bereich 35..120 mm, der Wert bleibt gespeichert. Antwort: `{message, blocked_band_y_mm, park_corner_mm}`.

#### `op=job_optimizer`

Schaltet die Auftragsplanung im automatischen Ablauf. `optimize=0|1`: Reihenfolge auf Zeit planen (Vorgabe 0, für Gravuren nicht freigegeben, Befund 06.11. in `docs/STAND.md`). `lift=0|1`: bei jeder langen Eilfahrt auf Fahrhöhe heben, auch über einer flachen Platte (Vorgabe 0). Beide Felder sind optional, die Werte bleiben gespeichert. Antwort: `{message, job_optimize, travel_lift_always}`.

#### `op=motion_limits`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `accel`, `speed` | number, optional | beide oder keiner; 100..20000 mm/s² / 10..500 mm/s; keiner = Firmware-Werte (500 mm/s², 150 mm/s) |

| | |
| --- | --- |
| Vorbedingungen | **frei** |
| Wirkung | speichert `config.motion` dauerhaft und sendet sofort (und bei jeder SKR-Verbindung) `M201 X Y`, `M203 X Y Z9`, `M204 P T` – nur zur Laufzeit, nie ins EEPROM. Jobs fahren damit; die App rechnet den Anlaufweg beim Gravieren daraus. |
| Erfolg | 200 `{"message": "Bewegung: 3000 mm/s², bis 250 mm/s", "motion": {"accel", "speed"}}` |
| Fehler | 400 `Beschleunigung und Tempo beide angeben oder beide leer lassen`, Bereichsfehler wie oben |

#### `op=probe`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `x`, `y` | number, optional | beide oder keiner; 30..390 / 30..370 |

| | |
| --- | --- |
| Vorbedingungen | **frei**, **referenziert** (`Vor dem Abtasten referenzieren`), Freigabe, Firmware mit `Cap:Z_PROBE` (sonst 400 `SKR meldet Cap:Z_PROBE:0 …`), Tasterversatz gesetzt (`X/Y-Tasterversatz muss zuerst kalibriert sein`), Laser aus |
| Wirkung | optional `G0 X Y` (Timeout 60 s), dann G30-Abtastung unter der aktuellen Laser-XY (mit Tasterversatz). Setzt `workpiece_surface_z`; Maschinen-Z0 bleibt unverändert. |
| Erfolg | 200 `{"message": "Werkstückoberfläche Z=… mm, Fokus Z=… mm[, … mm über dem Bett]", "above_bed_mm": number \| null, "detail": "<bis 6 Antwortzeilen>"}`; die Dicke über dem Bett nur mit Bettkarte |
| Fehler | 400 `Abtastpunkt außerhalb X30..390 / Y30..370`, `G30 ohne Tasterkontakt bis Z…: kein Material unter dem Taster …`, `Z-Taster war schon beim G30-Start … gedrückt …`, `G30-Kontakt Z… unter Maschinenboden …` (erst unter −3 mm: das leere Bett liegt 0,7–1,2 mm unter Z0) ⚠ Hardware |

#### `op=bedmap`

Keine Parameter. Das **leere** Bett wird mit dem Taster vermessen (Laser aus).

| | |
| --- | --- |
| Vorbedingungen | **frei**, **referenziert** (`Vor der Bettkarte referenzieren`), kein laufender Auftrag, Tasterversatz gesetzt. **Das Bett muss leer sein** – der Pi prüft das nicht. |
| Wirkung | läuft wie ein Auftrag (`job.file = "Bettkarte"`, `job.state = probing`, Fortschritt in `job.probe`, Abbruch mit `op=abort`): 6 × 6 Punkte über X40..380 / Y40..320 (Y bis 330 begrenzt, bis der echte Y-Weg gemessen ist), unerreichbare Punkte daneben. Zwischen den Punkten 10 mm über dem höchsten Kontakt. Findet der Taster an einem Punkt bis zur Firmware-Grenze (−2 mm) kein Bett, bleibt der Punkt leer, wird aus den Nachbarn ergänzt und in `missing_points` gemeldet; andere Abtastfehler brechen ab. Speichert `/var/lib/lumacut/marlin/bed_map.json`, löscht danach `workpiece_surface_z` (das Bett ist kein Werkstück) und parkt. |
| Erfolg | 200 `{"message": "Bettkarte: 36 Punkte werden abgetastet – das Bett muss leer sein"}`; Ende in `job.state = complete`, Ergebnis in `bed_map` |
| Fehler | 400 `Ein Auftrag läuft bereits`, `Steuerung belegt: …`, Abtastfehler wie bei `op=probe` (dann `job.state = error`) |

#### `op=matcal`

Materialtest mit der Kopfkamera, Schritt für Schritt (Modul `matcal.py`, Messungen in `docs/MATERIAL_KALIBRIERUNG.md`).

| Parameter | Typ | Bereich | Standard |
| --- | --- | --- | --- |
| `kind` | `engrave` \| `cut` | – | Pflicht |
| `x`, `y` | number (Maschinen-mm) | Testbereich im Arbeitsbereich | Pflicht: Ecke des Testbereichs, die Felder wachsen nach +X/+Y |
| `name` | string | 1..60 Zeichen | Pflicht: Materialname der Ergebnisse |
| `thickness` | number | 0..50 mm | Stärke des gewählten Materials |
| `power`, `speed` | number | 1..60 %, 500..9000 mm/min | Gravur-Start 10 %, 4500 mm/min |
| `power`, `speeds` | number, Liste | 10..100 %; 1..6 Tempi 60..6000 mm/min | Schnitt 100 %, `350,500,800,1200` |
| `raised` | `1` | – | Schnitt: Pflicht – die Platte liegt auf Abstandhaltern |

| | |
| --- | --- |
| Vorbedingungen | **frei**, **referenziert**, **Material gewählt**, kein laufender Auftrag, Kamera am Pi, Kamera mit dem Punktraster kalibriert (`android.lens` in der Kamera-Kalibrierung), Testbereich (Gravur 51 × 21 mm inkl. Anlauf, Schnitt 8 + 12 mm je Tempo × 8 mm) im Arbeitsbereich ab X/Y 30, Mitte für den Taster erreichbar, Fotoposition erreichbar. |
| Wirkung | läuft wie ein Auftrag (`job.file = "Materialtest Gravur"` bzw. `"Materialtest Schnitt"`, `job.state` `probing` → `running`, `job.phase` `running`/`measuring`, `job.line` = Felder bzw. Durchgänge, Abbruch mit `op=abort`). Tastet die Mitte des Testbereichs ab, Licht auf Kameraniveau, Abluft wie beim Auftrag. **Gravur:** je Feld (5 × 5 mm, Zeilenabstand 0,1 mm, 3 mm Anlauf) lasern, Kopf zur Fotoposition (Laser aus), Bild, Feld im Bild suchen (Kamera/Laser-Versatz), Ton gegen das Material daneben, Streifen und Rauchrand messen; die nächste Leistung per Sekante in log(Leistung), bis Dunkel (Ton 0,85), Mittel (0,55) und Hell (0,30) je ±0,06 sauber getroffen sind (höchstens 4 Felder je Ton, 18 insgesamt). Dunkel streifig → gleiche Energie langsamer, Rauchrand → schneller. **Schnitt:** je Tempo ein Durchgang (100 %, Fokus je Durchgang 0,4 mm tiefer, höchstens 3 mm), Bild, Loch offen (Innen < halb so hell wie vorher) → nächstes Tempo; ein Tempo, das schon 1,6 × die Energie des besten braucht, hört auf. Speichert die Ergebnisse als Materialien (gleicher Name und Prozess wird überschrieben): Gravur `name`, `name (mittel)`, `name (hell)`; Schnitt `name` mit Tempo und Durchgängen der wenigsten Energie (Durchgänge ÷ Tempo). Licht zurück, parken. Lauf in `/var/lib/lumacut/marlin/matcal.json`. ⚠ Hardware, Laser an |
| Erfolg | 200 `{"message": "Materialtest Gravur: Gravur Feld für Feld, Testbereich X147..198 / Y120..141"}`; Ende in `job.state = complete`, Ergebnis in `material_calibration` |
| Fehler | 400 `kind muss engrave oder cut sein`, `Materialname fehlt`, `Testbereich X… liegt nicht im Arbeitsbereich …`, `Platte zuerst hochlegen (Abstandhalter, ca. 10 mm Luft): …`, `Kamera nicht kalibriert: zuerst in der App die Kamera mit dem Punktraster kalibrieren`, `Für das Foto müsste der Kopf nach … – Testbereich weiter zur Mitte legen`, `Ein Auftrag läuft bereits`; 503 `Keine Kamera an …`. Während des Laufs: `job.state = error` mit z. B. `Kamera liefert kein Bild (…) – Kamerakabel prüfen, dann neu starten`, `Kein Quadrat ist durchgefallen – Platte hochgelegt? …` |

#### `GET /api/matcal`

200 `{"material_calibration": null}` oder `{"material_calibration": {kind, material, thickness_mm, origin, area, state, started_at, finished_at, surface_z, focus_z, fields | passes, result, saved, error}}`. Gravur-`fields[]`: `{target, tone_target, power, speed, tone, uneven, stripes, halo, clean, x, y, shift}` (Ton 0 = unberührt … 1 = schwarz, die anderen als Anteil der Materialhelligkeit; `shift` = gefundener Versatz Kamera/Laser in mm). Schnitt-`passes[]`: `{square, speed, power, pass, ratio, fell}`. `result`: Gravur `{dunkel|mittel|hell: {power, speed, tone, approximate}}`, Schnitt `{squares: [{speed, passes, fell}], best}`.

#### `op=bedmap_clear`

Keine Parameter, **frei**. Löscht die gespeicherte Bettkarte. 200 `{"message": "Bettkarte gelöscht"}`.

#### `GET /api/bedmap`

200 `{"bed_map": null}` oder `{"bed_map": {format: "lumacut-bed-map/1", measured_at, cols, rows, lowest, highest, range, mean, x0, y0, step_x, step_y, region, points: [[x, y], …], z: [z, …], reachable, probe_at, missing_points}}`. `z` in mm relativ zu Z0, Reihe für Reihe (`z[r * cols + c]`), Maschinen-X/Y.

### 4.5 `POST /api/action` – Zubehör

#### `op=light`

Dimmbarer 24-V-LED-Streifen an PC8 (Firmware: `M355 S<0|1> P<0-255>`,
Hardware-PWM ~1,1 kHz).

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `on` | string, optional | `1` = ein, sonst aus; ohne `on` bleibt der Zustand |
| `brightness` | number, optional | 1..100 %; wird gespeichert (`config.light_brightness`) |
| `effects` | string, optional | `1`/`0`: Lichteffekte an/aus (gespeichert, `config.light_effects`) |

| | |
| --- | --- |
| Vorbedingungen | **frei** (also nicht während Auftrag/Rahmen/LightBurn), SKR verbunden |
| Wirkung | `M355 S1 P<brightness·2,55>` bzw. `M355 S0`. |
| Erfolg | 200 `{"message": "Licht EIN · 60 %", "lights": true, "brightness": 60, "dimmable": true}` |
| Fehler | 400 `Helligkeit 1..100 %` |
| Lichteffekte | Der Pi spielt sie selbst (nicht abschaltbar pro Ereignis, nur gesamt über `effects`): Referenzieren = 2× aufblitzen, Auftragsstart = hochdimmen, Auftragsende = 3× „atmen“, Auftragsfehler = 3× schnell blinken (nicht bei Abbruch durch den Bediener). Danach gilt wieder `lights`/`light_brightness`. Nur mit Dimm-Firmware. |
| UI | Schalter aus `lights`, Regler aus `light_brightness` (nur zeigen, wenn `light_dimmable` nicht `false`) |

#### `op=exhaust`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `on` | string | `1` = ein, alles andere = aus |

| | |
| --- | --- |
| Vorbedingungen | **frei** |
| Wirkung | Abluft `M8` an, `M9` aus. Das Licht bleibt unberührt (alte Firmware: `M9` schaltete auch PC8, der Pi schaltet es dann wieder ein). |
| Erfolg | 200 `Abluft EIN` / `Abluft AUS` |

### 4.6 `POST /api/action` – Ursprung und Platzierung

Platzierung verschiebt einen gespeicherten Auftrag so, dass sein Bezugspunkt
(`anchor`) auf einem Ursprung (`origin`) liegt. **Nichts bewegt sich.**

- `origin`: `absolute` (Koordinaten wie im G-Code), `current` (aktuelle
  Kopf-XY per frischem M114), `user` (gespeicherter Benutzer-Ursprung).
- `anchor`: `tl`, `tr`, `bl`, `br`, `center` der **geschnittenen** Bahnen
  (Standard `tr` = Schalterecke). Ecken **wie von vorne gesehen**: X0/Y0 (Endschalter) liegt oben rechts, Maschinen-X wächst nach links, Y nach vorne. `tr` = (kleinstes X, kleinstes Y) = Schalterecke, `tl` = (größtes X, kleinstes Y), `br` = (kleinstes X, größtes Y), `bl` = (größtes X, größtes Y). Seit 2026-10-26, erkennbar an `coord_convention` = `origin_top_right`; davor bedeutete `l` kleines X.
- Prüfung auf die tatsächlich gesendeten Zeilen: alle Fahrten in X0..390 /
  Y0..370, alle Laserbahnen in X30..390 / Y30..370, G-Code-Wächter.
- Eine gespeicherte Platzierung verfällt bei: neuem Upload der Datei, Löschen,
  `place_clear`, anderer Platzierung; `current` zusätzlich bei `home`, `jog`,
  `moveto`; `user` bei `origin_set`/`origin_clear`; inhaltlich geänderter
  Datei (SHA-256).

#### `op=origin_set`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `x`, `y` | number, optional | beide oder keiner; 30..390 / 30..370. Ohne: aktuelle Kopf-XY |

| | |
| --- | --- |
| Vorbedingungen | **frei**, **referenziert** (`Vor dem Setzen des Ursprungs referenzieren`) |
| Wirkung | speichert `config.user_origin` (dauerhaft, `config.json`); verwirft Platzierung `user` |
| Erfolg | 200 `{"message": "Benutzer-Ursprung gesetzt: X… Y…", "origin": {…}}` |
| Fehler | 400 `Ursprung X… Y… außerhalb des Schneidbereichs X30..390 / Y30..370`, `Kopfposition unbekannt – Position abfragen` |

#### `op=origin_clear`

Keine Parameter, **keine** Vorbedingung. Löscht `user_origin` (dauerhaft) und
eine Platzierung `user`. 200 `{"message": "Benutzer-Ursprung gelöscht", "origin": {…}}`.

#### `op=place`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `name` | string | gespeicherte Auftragsdatei |
| `origin` | string | `absolute` (Standard), `current`, `user` |
| `anchor` | string | `tr` (Standard), `tl`, `bl`, `br`, `center` (sichtbare Ecke, siehe oben) |

| | |
| --- | --- |
| Vorbedingungen | **frei**, Freigabe (Wächter-Prüfung); bei `current`/`user` **referenziert** |
| Wirkung | berechnet und speichert die Platzierung (`origin.placement`); `absolute` löscht sie |
| Erfolg | 200 `{"message": "Platziert: … – Motiv X…", "placement": {file, origin, anchor, dx, dy, target, bounds, travel}}` |
| Fehler | 400 `Unbekannte Auftragsdatei`, `Ursprung muss absolute, current oder user sein`, `Bezugspunkt muss tl, tr, bl, br oder center sein`, `Kein Benutzer-Ursprung gesetzt (op=origin_set)`, `Auftrag ohne Laserbahnen: Bezugspunkt nicht bestimmbar`, `Auftrag enthält relative X/Y-Bewegungen (G91) – nur absolut platzierbar`, `Platziertes Motiv … liegt außerhalb des Schneidbereichs …`, `Platzierter Auftrag fährt außerhalb des Arbeitsbereichs …` |

#### `op=place_clear`

Keine Parameter, keine Vorbedingung. 200 `{"message": "Platzierung aufgehoben: Aufträge laufen absolut", "origin": {…}}`.

### 4.7 `POST /api/action` – Aufträge

#### `op=start`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `name` | string | gespeicherte Auftragsdatei |
| `placement` | string, optional | `1` = gespeicherte Platzierung (`op=place`) verwenden |
| `origin` | string, optional | `current`/`user`: sofort platzieren (wie `op=place`, wird gespeichert); leer/`absolute` = absolut |
| `anchor` | string, optional | mit `origin` |

| | |
| --- | --- |
| Vorbedingungen | **frei**, **Material gewählt** im Arbeitsstand (`Erst Material wählen – die Stärke bestimmt die Fahrhöhe`), **referenziert** (`Vor dem Job referenzieren`), **freigegeben** (`Mechanik noch nicht freigegeben`), kein anderer Auftrag/Rahmen (`Ein Auftrag läuft bereits`), LightBurn darf nicht dazwischenkommen (`LightBurn hat inzwischen die Steuerung`) |
| Wirkung | asynchron: Worker-Thread unter Besitzer `job`. `M5 I`, dann Zeilen streamen (G0/G1 im Fenster `stream_window`, alles andere einzeln); `G28` → sichere Referenzfahrt, `G30` → Abtastung, `M2` ignoriert; am Ende `drain`, Parken. Status über `job`. |
| Erfolg | 200 `Job gestartet: <name>` (sofort) |
| Fehler (Start) | 400 `Unbekannte Auftragsdatei`, `Keine gültige Platzierung für … – neu platzieren (op=place)`, `Auftrag seit dem Platzieren geändert – neu platzieren`, `G-Code Zeile N: …`, `Motiv … liegt außerhalb …`, `Zeile N: Die erste Laserbahn beginnt an einer unbekannten Kopfposition – davor mit G0 X… Y… (Laser aus) an ihren Startpunkt fahren.` (gilt auch für Upload, `autorun` und Warteschlange: vor der ersten Bahn mit S>0 muss eine absolute X/Y-Fahrt oder G28 stehen; bei `autorun` zählt das G28 der Datei nicht, es entfällt) |
| Fehler (Lauf) | `job.state = "error"` + `job.error`; Laser aus, Parken ohne M112. Scheitert das, M112. ⚠ Hardware |

#### `op=autorun` (automatischer Auftrag)

Der Hauptweg aller Apps (Vertrag: `docs/ZUSAMMENARBEIT_CLAUDE_GROK.md`
Abschnitt 4): Auftrag in Maschinenkoordinaten **ohne Z** hochladen, dann
`autorun`. Wie `start`, plus:

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `x`, `y` | number, optional | nur diesen einen Punkt abtasten (30..390 / 30..370); Standard = Raster über den Motivbereichen |

| | |
| --- | --- |
| Vorbedingungen | wie `start`, aber **nicht referenziert nötig**; Tasterversatz gesetzt (`X/Y-Tasterversatz zuerst unter Fokus & Taster eintragen`); `clear=1` wie bei `op=home`, wenn `home_needs_confirm`. Nach dem Abtasten muss die Oberfläche zur Materialstärke passen (± `thickness_tolerance_mm`), sonst bricht der Auftrag vor dem Lasern ab (`Gemessen … mm, Material „…“ hat … mm – …`). Leerfahrten über 20 mm im Auftrag gehen erst auf die Fahrhöhe. |
| Planung (vor jeder Bewegung) | `G28`/`G30`/`M2` aus der Datei entfallen. Motivbereiche = Laserwege (G1 mit S>0) in 5-mm-Zellen, Teile mit < 10 mm Abstand bilden einen Bereich, Bereich = Umriss + 2 mm (max. 12 Bereiche, sonst einer). Raster je Bereich 1×1 bis 4×4 (ca. ein Punkt je 90 mm, 5 mm vom Rand), höchstens 36 Punkte je Auftrag. Erreichbar ist ein Punkt, wenn der Kopf (Punkt − Tasterversatz) in X10..380 / Y10..360 liegt (Randabstand des Pi; der Laser ist aus, der Kopf darf dafür in die Safezone). Ein Punkt im Randstreifen, den der Taster nie erreicht (er sitzt neben dem Laser), wird am **nächsten erreichbaren Ort höchstens 40 mm daneben** abgetastet; dessen Höhe gilt für den Punkt (`HeightGrid.probe_at`). So lassen sich Motive bis an den Rand des Arbeitsbereichs lasern. Was auch so nicht erreichbar ist, wird aus Nachbarn ergänzt; ein ganz unerreichbarer Bereich bekommt die höchste gemessene Oberfläche. Höhenkorrektur einmal gegen eine ebene Testfläche, damit Bögen/relative X/Y sofort abgelehnt werden. |
| Ablauf | 1. `homing` nur wenn `homed` false ist (nach Verbinden, Reset, Not-Aus). 2. `probing`: je Punkt `G0 X Y`, `M400` und `G30` (eine Messung, der Kopf bleibt am Kontakt), dazwischen nur Hub auf höchste Oberfläche des Bereichs + 3 mm; zwischen Bereichen Z-Rückzug. Der **tiefste Punkt wird zuletzt nochmal** angetastet, `workpiece_surface_z` = tiefster Kontakt, dann Z-Rückzug. 3. Höhenkorrektur auf dem Pi (`focus_compensation.py`): Z = Oberfläche + `focus_gap_mm` − `z_switch_tip_offset_mm`, nie unter Oberfläche + 2 mm, Laserlinien in ≤ 2-mm-Stücke, Leerfahrten erst hoch, am Ziel runter, `G91`/`G0 Z-…`/`G90` als Versatz, Vorschub sinkt, wenn Z (9 mm/s) nicht folgt. Ein Auftrag mit **eigenem absolutem Z** wird nur abgetastet, nicht nochmal korrigiert. 4. `running`: Startmelodie, lasern, parken, Melodie. |
| Status | `job.state`: `homing` → `probing` → `running` → `complete`; `job.probe` = `{done, total}` (total = Punkte + 1 Nachmessung) |
| Erfolg | 200 `Automatischer Ablauf gestartet: [Referenzieren → ]Abtasten (N Punkte) → Höhenkorrektur → <name> → Parken` (bzw. `eigenes Z des Auftrags`) |
| Fehler (Start) | 400 `Auftrag ohne Laserbahnen: nichts abzutasten`, `Kein Abtastpunkt erreichbar: …`, `Zeile N: Bögen (G2/G3) – in der App als Linien ausgeben`, `Zeile N: relative X/Y-Fahrten (G91) …`, `Fokushöhe läge näher als 2 mm …`, `Fokus-Absenkung führt unter Oberfläche + 2 mm` |
| Relatives Z | `G91`/`G0 Z-…`/`G90` (Fokus-Absenkung je Durchgang) wird nur hier und in der Warteschlange (Auftrag ohne eigenes Z) als Versatz auf die Kartenhöhe gerechnet, höchstens bis Oberfläche + 2 mm. Bei `op=start` und bei Aufträgen mit eigenem Z gehen die Zeilen unverändert an Marlin. |
| Abbruch / Not-Aus | `op=abort` wirkt in jeder Phase: `homing` nach der X/Y-Referenzfahrt (Kopf steht dann in der Parkecke X0/Y0, Z unverändert, Maschine nicht referenziert), `probing` vor jedem Punkt, `focusing` alle 500 Zeilen, `running` vor jeder Zeile, `finishing`/`parking` nach dem Parken. Danach `M5 I` und Parken ohne M112, `job.state = aborted`, `job.error = Abgebrochen`. Zwischen allen Phasen ist der Laser aus (`M5 I`). `op=estop` (M112) wirkt sofort. ⚠ Hardware |
| Fehler (Lauf) | `job.state = error`, `job.error` ein Satz mit nächstem Schritt, z. B. `Der Taster hat bei X… Y… kein Material gefunden – Material unter das Motiv legen oder den Tasterversatz prüfen, dann neu starten.`, `Der Taster war bei X… Y… schon gedrückt – Taster und Kabel prüfen, dann neu starten.`, `Abtasten bei X… Y… fehlgeschlagen (…) – Taster prüfen, dann neu starten.`, `Verbindung zur Steuerung unterbrochen (…) – USB-Kabel prüfen, dann neu starten.`; danach Laser aus und Parken (ohne M112). ⚠ Hardware |

#### `op=abort`

| | |
| --- | --- |
| Parameter | keine; **keine** `local_owner()`-Prüfung |
| Wirkung | setzt `stop_job`. Rahmen: stoppt an der nächsten Ecke. Warteschlange (`running`/`pausing`): laufender Auftrag bricht ab, Warteschlange → `stopped`, Rest bleibt `queued`. Einzelauftrag: bricht vor der nächsten Zeile ab, dann `M5 I` und Parken (bereits gepufferte Segmente laufen noch zu Ende, ⚠ Hardware). |
| Erfolg | 200 `Rahmen-Abbruch angefordert: stoppt an der nächsten Ecke, Laser bleibt aus` / `Abbruch angefordert: Laser aus, Parkposition, Warteschlange hält an` / `Abbruch angefordert: Laser aus, danach Parkposition` |
| Fehler | 400 `Kein laufender Auftrag` |
| Hinweis | „angefordert“: Ende über `job.state`/`frame.state` = `aborted` beobachten. Kein Abbruch für LightBurn (dort in LightBurn stoppen oder E-Stop). |

#### `op=frame` (Rahmenfahrt, Laser aus oder Glimmen)

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `gcode` | string | Rahmenprogramm, max. 64 KB, max. 2000 Fahrbewegungen. Erlaubt nur `G0`/`G1` mit X/Y (optional `F` 60..9000, `S0`), sowie `G21`, `G90`, `M5`, `M5 I`, `M400`. Punkte in X0..390 / Y0..370. Kein Z, keine Bögen, kein M3, kein G91. |
| `mode` | string | `box` (Rechteck, Standard) oder `hull` (Gummiband) – nur Anzeige/Status, die Bahn liefert der Client |
| `placement` | string, optional | `1`: Rahmen um den Versatz der gespeicherten Platzierung verschieben |
| `name` | string | mit `placement=1`: Datei der Platzierung (leer = beliebige aktive Platzierung) |

| | |
| --- | --- |
| Vorbedingungen | **frei**, kein Riegel (`Notstopp aktiv – erst quittieren`), **referenziert** (`Vor dem Rahmen referenzieren`), **freigegeben** |
| Wirkung | asynchron unter Besitzer `frame`: `M5 I`, `G90`, jede Zeile + `M400` nach jeder Kante, am Ende `M5 I`. Prüft vor jeder Zeile, dass der Laser nicht scharf ist. Mit `frame_power_pct` > 0 (Einstellung auf dem Pi) bleibt die Fahrt zum Rahmen dunkel, danach wird jede Kante zu `G1 … S<Leistung>` (0,5 % → S1.27) mit mindestens 1200 mm/min zwischen `M3 I` und `M5 I`, ohne Fokusfahrt. Gespeicherter Auftrag und `job`-Status bleiben unberührt. |
| Erfolg | 200 `{"message": "Rahmenfahrt gestartet (Rechteck, Laser aus)", "frame": {…}}` |
| Fehler | 400 `Rahmenprogramm fehlt (Feld gcode)`, `Rahmenprogramm zu groß (max. 64 KB)`, `Rahmen Zeile N: im Rahmen nur G0/G1 X/Y (S0), G21, G90, M5 I, M400`, `… Laserleistung im Rahmen verboten (nur S0)`, `… Punkt außerhalb X0..390 / Y0..370`, `… Vorschub außerhalb 60..9000 mm/min`, `Rahmen enthält keine Fahrbewegung`, `Rahmen mit mehr als 2000 Fahrbewegungen`, `Rahmenart muss box oder hull sein`, `Ein Auftrag oder Rahmen läuft bereits` |

Die Web-UI muss das Rahmenprogramm selbst erzeugen, z. B. ein Rechteck aus
`GET /api/jobs/<name>/geometry` → `bounds` (Laserbahnen, nach Platzierung
`origin.placement.bounds`):

```text
G21
G90
G0 X<xmin> Y<ymin> F6000
G0 X<xmax> Y<ymin>
G0 X<xmax> Y<ymax>
G0 X<xmin> Y<ymax>
G0 X<xmin> Y<ymin>
```

### 4.8 `POST /api/action` – Warteschlange

Im Speicher, **nicht dauerhaft**: ein Dienst-Neustart leert sie. Max. 50
Einträge. Platzierung und Datei-SHA werden beim Einreihen eingefroren.

#### `op=queue_add`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `name` | string | gespeicherte Auftragsdatei |
| `origin` / `anchor` | string, optional | wie `op=place` (Standard `absolute` / `tr`) |
| `placement` | string, optional | `1` = gespeicherte Platzierung übernehmen |

| | |
| --- | --- |
| Vorbedingungen | Freigabe (Wächter-Prüfung); nur bei `origin=current` **frei** (frisches M114); bei `current`/`user` **referenziert**. Geht auch, während die Warteschlange läuft. |
| Erfolg | 200 `{"message": "Eingereiht: <name> (#<id>, <origin>)", "queue": {…}}` |
| Fehler | 400 `Warteschlange voll (max. 50 Einträge)` + alle Platzierungsfehler aus 4.6 |

#### `op=queue_run`

| | |
| --- | --- |
| Parameter | keine |
| Vorbedingungen | **frei**, Tasterversatz gesetzt; jeder `queued`-Eintrag wird vorab wie `autorun` geplant, sonst 400 `Warteschlange #<id> (<datei>): <Grund>` und nichts bewegt sich; nicht schon aktiv (`Warteschlange läuft bereits`), mindestens ein `queued` (`Keine wartenden Aufträge in der Warteschlange`), kein Auftrag/Rahmen (`Ein Auftrag oder Rahmen läuft bereits`) |
| Wirkung | asynchron unter Besitzer `job`: arbeitet alle `queued` der Reihe nach ab, jeder durch denselben automatischen Ablauf wie `op=autorun`: referenzieren nur wenn nötig, abtasten (`job.probe`), Höhenkorrektur inkl. relativer Fokus-Absenkungen, lasern, parken; Laser aus zwischen den Phasen und Aufträgen. Vor jedem Eintrag erneute Prüfung (Datei vorhanden, SHA gleich, Grenzen, Wächter). Erster Fehler/Abbruch → Eintrag `error`/`aborted`, Warteschlange `stopped`. Setzt nach `paused`/`stopped` fort. |
| Erfolg | 200 `{"message": "Warteschlange gestartet: N Auftrag/Aufträge", "queue": {…}}` |
| Fehler (Lauf) | `job.error` am Eintrag (`items[].error`), z. B. Abtastfehler |

#### `op=queue_pause`

Keine Parameter. Nur wenn `queue.state == "running"` (sonst 400 `Warteschlange
läuft nicht`). Hält **nach** dem laufenden Auftrag an (`pausing` → `paused`);
kein Vorschub-Halt mitten im Auftrag. Fortsetzen mit `queue_run`.
200 `{"message": "Warteschlange hält nach dem laufenden Auftrag an", "queue": {…}}`.

#### `op=queue_skip` / `op=queue_remove`

| Parameter | Typ | Erlaubt |
| --- | --- | --- |
| `id` | int | `queue.items[].id` |

| | |
| --- | --- |
| Vorbedingungen | keine Besitzer-Prüfung; Eintrag nicht `running` (`Laufender Auftrag: zuerst abbrechen`); `queue_skip` nur für `queued` (`Nur wartende Aufträge können übersprungen werden`) |
| Wirkung | `skip`: Eintrag → `skipped` (bleibt sichtbar, kann nicht zurückgeholt werden); `remove`: Eintrag entfernt |
| Erfolg | 200 `{"message": "Übersprungen: <file> (#id)" / "Entfernt: <file> (#id)", "queue": {…}}` |
| Fehler | 400 `Warteschlangen-Eintrag fehlt (Feld id)`, `Warteschlangen-Eintrag N nicht gefunden` |

#### `op=queue_clear`

Keine Parameter, keine Vorbedingung. Entfernt alle Einträge außer dem
laufenden. 200 `{"message": "Warteschlange geleert", "queue": {…}}`.

### 4.9 `POST /api/settings`

Form-Felder – **jedes optional**: ein fehlendes Feld behält seinen Wert, so speichert die
Web-UI jede Gruppe für sich.

| Feld | Typ | Bereich |
| --- | --- | --- |
| `z_clearance_mm` | number | 0.5..50 |
| `focus_gap_mm` | number | 0.1..30 |
| `z_switch_tip_offset_mm` | number | -20..20 |
| `probe_offset_x_mm`, `probe_offset_y_mm` | number oder leer | -80..80; beide oder keiner (leer = Versatz löschen) |
| `thickness_tolerance_mm` | number | 0.5..10 (leer = unverändert) |
| `travel_x_mm` / `travel_y_mm` | number | 100..600, gemessener X/Y-Fahrweg (leer = unverändert); Kopf v6: 370 / 360 |
| `line_laser_gpio` | int oder leer | BCM-Pin des Mess-Linienlasers, leer = keiner |
| `machine_name` | string | 1..40 Zeichen (Leerraum wird zusammengefasst) |
| `exhaust_auto` | `0`/`1` | Abluft beim Auftragsstart einschalten (`M8`) |
| `exhaust_after_s` | int | 0..900: so lange nach dem Auftrag läuft die Abluft noch, dann `M9` – außer ein neuer Auftrag läuft oder jemand anderes hat die Steuerung |
| `z_speed_mm_s` | float | 2..30: Z-Höchsttempo (`M203 Z`), wird sofort gesendet; Z-Fahrten (Fahrhöhe, Parken) fahren damit, unter 10 mm/s weiter F600 |
| `park_z_mm` | float | 0 oder 0,5..20: Parkhöhe über dem Bett in der Park-Ecke (X0/Y0) nach dem Referenzieren und beim Parken; vor jeder X/Y-Fahrt hebt der Pi auf Fahrhöhe. 0 = auf Fahrhöhe bleiben |
| `frame_power_pct` | float | 0..1: Laserleistung in % beim Rahmenfahren (sichtbarer Punkt, keine Spur), 0 = Laser aus |

| | |
| --- | --- |
| Vorbedingungen | keine Besitzer-Prüfung (geht auch mit LightBurn); sendet nichts an das SKR |
| Sperre | nimmt die Maschinensperre **blockierend** → wartet, bis eine laufende Web-Fahrt (Homing usw.) fertig ist |
| Wirkung | speichert dauerhaft (`config.json`); ändert sich Taster-/Fokus-Geometrie, wird die gemessene Werkstückoberfläche gelöscht (`workpiece_surface_z = null`) |
| Erfolg | 200 `{message, z_clearance_mm, focus_gap_mm, z_switch_tip_offset_mm, probe_offset_x_mm, probe_offset_y_mm, config, note}` |
| Fehler | 400 `Z-Rückzug muss zwischen 0,5 und 50 mm liegen`, `Fokusabstand muss zwischen 0,1 und 30 mm liegen`, `Schalter-zu-Spitze-Offset muss zwischen -20 und +20 mm liegen`, `Taster-X/Y-Versatz muss -80..80 mm sein`, `X/Y-Tasterversatz entweder beide eintragen oder beide leer lassen`, `Gerätename: 1 bis 40 Zeichen`, `Abluft-Nachlauf muss 0..900 s sein`, `exhaust_auto 0/1 erwartet` |

#### `GET /api/system`

Liest nur, fasst die Maschine nicht an. `{software_commit, software_date, service_uptime_s,
disk_free_bytes, disk_total_bytes, jobs_bytes, cpu_temp_c}`. `software_commit`/`software_date`
sind der Stand beim Dienststart (`null`, wenn kein git-Stand lesbar), `cpu_temp_c` ist `null`,
wenn der Pi keinen Sensor meldet. Die Oberfläche zeigt das unter System → Zustand.

#### `GET /api/backup`

Liest nur. Antwort `application/json` als Download (`lumacut-sicherung-<Datum>.json`):
`{created, machine_name, config, materials: {revision, materials}, workspace, camera_calibration, bed_map, material_calibration}`.
`camera_calibration` ist `null`, solange nur der Platzhalter aktiv ist. Nicht enthalten:
Aufträge, Projekte, Scanbild und Service-Passwort. Zurückspielen:
[PI_BETRIEB.md](PI_BETRIEB.md), Abschnitt „Sicherung und Wiederherstellung“.

### 4.10 `POST /api/commission`

| Feld | Wert |
| --- | --- |
| `confirm` | exakt `TESTS_BESTANDEN_LASER_GETRENNT` |
| `enable` | `1` (freigeben) oder `0` (sperren) |

Vorbedingung: Besitzer frei (`LightBurn/Job trennen vor Hardwarefreigabe`).
Speichert `validated` dauerhaft. 200 `{"message": "Test-Freigabe aktiviert|gesperrt",
"hardware_electrically_verified": false}`. Fehler: 400 `Zuerst die
dokumentierten Prüfungen ohne Laser durchführen`, `enable 0/1 erwartet`.
Die Freigabe ist **keine** elektrische Sicherheitsprüfung; die UI muss das
deutlich sagen und `enable=1` nur nach bewusster Bestätigung senden.

### 4.11 `POST /api/firmware`

| | |
| --- | --- |
| Anfrage | multipart, Feld `file` = `firmware.bin` |
| Prüfung des Abbilds | 4 KB .. 196 KB, gültiger Vektor für BTT-Bootloader (Start 0x08007000), enthält `LumaCut CNC` und `Cap:SELF_UPDATE:1` (damit fällt jedes Marlin-Abbild durch) |
| Vorbedingungen | **frei**, kein Auftrag (`Während eines Auftrags wird nicht geflasht`), aktuelle Firmware `firmware_upload_supported` (sonst 400 `Aktuelle SKR-Firmware kann sich nicht selbst aktualisieren: einmalig per SD-Karte die LumaCut-Firmware flashen`) |
| Wirkung | asynchron (Thread), Besitzer `firmware`: Laser/24-V-Schiene/Licht/Abluft aus, `M997 U<Bytes> C<CRC-32 dezimal>`, Blöcke senden (`docs/FIRMWARE_EIGEN.md`), nach `ok DONE` Warten, bis M115 den neuen Build meldet (bis 60 s). Jeder Fehler vor `ok DONE` lässt die laufende Firmware unberührt. Fortschritt **nur** über `/api/status` → `firmware_update`. Danach nicht referenziert. ⚠ Hardware |
| Erfolg | 200 `Firmware-Update gestartet (N KB, Build …). SKR startet gleich neu.` |
| Fehler (sofort) | 400 `firmware.bin auswählen`, `Dateigröße … unplausibel …`, `Keine SKR-Mini-MZ-Firmware für den BTT-Bootloader …`, `LumaCut-Kennung fehlt: fremde Firmware wird nicht geflasht`, `Firmware ohne Selbst-Update (Cap:SELF_UPDATE:1): …` |
| Fehler (Lauf) | `firmware_update.state = "error"`, `message` z. B. `Firmware-Update abgebrochen, laufende Firmware bleibt: …`, `SKR nach dem Update nicht wieder erreichbar, Rettung per SD-Karte: …`, `SKR läuft nicht mit dem neuen Build (…)` |

**`firmware.hex` (Anet-Board, ATmega1284P):** Dateiname endet auf `.hex` →
`avr_flash.py` statt SD-Weg. Prüfung: Intel-HEX mit Prüfsummen, AVR-Sprungtabelle,
höchstens 126 976 Byte (nicht in den Bootloader), enthält `LumaCut CNC Marlin Anet`
(`firmware/marlin/build_anet.py`). Vorbedingungen: kein Besitzer, kein Auftrag,
Maschine nicht beschäftigt – **kein** verbundener Controller nötig (der erste Flash
ersetzt eine fremde Firmware). Wirkung: Besitzer `firmware`, Laser/FAN/Abluft aus
falls verbunden, Port schließen, DTR-Reset in den Bootloader (STK500 v1, 115200),
Signatur `1E 97 05` prüfen (sonst nichts geschrieben), Seiten schreiben, alles
zurücklesen und vergleichen. Kein Neuverbinden: das Abbild ist Marlin, und das Gateway
betreibt nur die Firmware aus `docs/FIRMWARE_EIGEN.md` (M115 wird abgelehnt). Fortschritt über `firmware_update`. Erfolg 200 `Anet-Firmware wird geflasht
(N KB, Build …). Board startet gleich neu.` Fehler im Lauf z. B. `Kein Bootloader am
Port (Sync fehlgeschlagen)`, `Falscher Chip: Signatur …`, `Prüfen nach dem Schreiben
fehlgeschlagen bei Byte …`. ⚠ Hardware

### 4.12 Aufträge (Dateien)

#### `POST /api/upload`

| | |
| --- | --- |
| Anfrage | multipart, Feld `file`; Dateiname ohne Pfad, Endung `.gcode`, `.gc`, `.nc`; UTF-8; max. 32 MB |
| Vorbedingungen | **freigegeben** (`Mechanik noch nicht freigegeben`); keine Besitzer-Prüfung (Upload während eines Auftrags möglich) |
| Prüfung | jede Zeile durch den G-Code-Wächter (`G-Code Zeile N: …`), nicht leer (`G-Code ist leer`), Laserbahnen in X30..390 / Y30..370 (`Motiv X… liegt außerhalb … (30-mm-Safezone)`) |
| Wirkung | atomar speichern (`<name>.partial` → `<name>`), **überschreibt** gleichnamige Datei, verwirft deren Platzierung. Ein eingereihter Auftrag mit gleichem Namen scheitert danach am SHA-Vergleich. |
| Erfolg | 200 `Auftrag geprüft und gespeichert: <name>` |
| Fehler | 400 `G-Code-Datei auswählen`, `Nur .gcode, .gc oder .nc Dateien`; Nicht-UTF-8 → 400 Python-Text; >32 MB → **413 HTML** |

#### `GET /api/jobs`

200 `{"files": [{"name": "a.gcode", "bytes": 1234, "modified": 1761475200}]}`
(alphabetisch, nur `.gcode`/`.gc`/`.nc`; `modified` = Unix-Sekunden).

#### `GET /api/jobs/<name>/content`

200 `text/plain; charset=utf-8` mit dem G-Code. Fehler 400 `Unzulässiger
Dateiname`, `Auftrag nicht gefunden` (JSON).

#### `POST /api/jobs/<name>/delete`

Kein Body. Vorbedingungen: nicht der laufende Auftrag (`Laufender Auftrag
kann nicht gelöscht werden`), nicht `queued`/`running` in der Warteschlange
(`Auftrag steht in der Warteschlange – zuerst dort entfernen`). Verwirft
die Platzierung der Datei. 200 `Auftrag gelöscht: <name>`.

#### `GET /api/jobs/<name>/geometry`

200:

```json
{"bounds": {"xmin": 40.0, "ymin": 40.0, "xmax": 120.0, "ymax": 90.0},
 "segments": 152,
 "center": [80.0, 65.0],
 "probe_candidates": [[45.0, 45.0], [65.0, 45.0]],
 "warning": "Rasterpunkte sind Kandidaten: Materialabdeckung noch nicht vermessen."}
```

`bounds` = Hülle der **Laserbahnen** (nicht der Leerfahrten), absolute
Koordinaten aus der Datei (ohne Platzierung). `probe_candidates`: Raster
20 mm, 5 mm Rand, max. 100 Punkte. Fehler 400 (englisch aus `smart_cam`):
`Line N: G2/G3 arc geometry needs dedicated analyzer`, `No powered
vector/raster motion found; cannot infer motif bounds`, `Too many sampling
points; choose coarser grid`; `Unzulässiger Dateiname`, `Auftrag nicht
gefunden`. Prüft die Dateiendung nicht (anders als `content`/`delete`).

### 4.13 Kamera

#### `GET /api/camera/snapshot?w=<px>&h=<px>`

| Parameter | Typ | Bereich | Standard |
| --- | --- | --- | --- |
| `w` | int (Query) | 160..4096 | 1280 |
| `h` | int (Query) | 120..3072 | 720 |
| `exposure` | int oder `auto` (Query) | 1..10000 | gespeicherte Einstellung |
| `gain` | int oder `auto` (Query) | 0..255 | gespeicherte Einstellung |
| `wb` | int (Kelvin) oder `auto` (Query) | 2000..10000 | gespeicherte Einstellung |
| `light` | `keep` (Query) | – | Licht automatisch schalten |

Bewegt nie etwas, keine Vorbedingung. **Licht:** Vor dem Bild schaltet der
Pi die LEDs ein, mit der Helligkeit aus der Lichtkalibrierung (`camera.light`,
sonst `light_brightness`), und wartet 0,3 s. 8 s nach dem letzten Bild stellt
er das Licht zurück, wie es war, außer jemand hat es inzwischen selbst
geschaltet. Während eines Auftrags oder einer LightBurn-Verbindung bleibt das
Licht unberührt. `light=keep` schaltet nichts (für eine Lichtkalibrierung,
die die LEDs selbst steuert). Stellt Belichtung, Verstärkung und
Weißabgleich nach `GET /api/camera/settings` ein (Query-Werte gelten nur für
dieses eine Bild), startet `ffmpeg` (V4L2; MJPEG mit 15 fps, wenn die Kamera
die Größe so anbietet – sonst roh), stellt die Werte nach dem Streamstart
erneut ein (UVC-Kameras setzen die Belichtungszeit beim Start auf die
Bildperiode), verwirft 14 Bilder (feste Belichtung) bzw. 8 (automatisch) und
liefert das nächste als `image/jpeg` in genau `w` × `h`. Hinweis: Die
HBVCAM F1716 (OV2710) regelt die Helligkeit intern trotzdem nach; fest bleibt
dort nur der Weißabgleich. Dauer typisch 1–2 s, Timeout 20 s. ⚠ Hardware. Fehler: 503 `Keine Kamera an
/dev/video0 (LUMACUT_CAMERA in /etc/lumacut/lumacut.env)`, `Kamera antwortet
nicht: …`, `Kamera lieferte kein Bild: …`; 400 `Bildgröße unzulässig`,
`Kamera kann W × H nicht (möglich: …)`, `Kamera lieferte W × H statt …`.
Anfragen werden nacheinander bedient (Sperre), keine Bildrate erwarten.

#### `GET /api/camera/settings`

200 JSON `{exposure, gain, white_balance, light}`: feste Kamerawerte aus der
Lichtkalibrierung der App (`exposure` in 100-µs-Schritten wie V4L2
`exposure_time_absolute`, `white_balance` in Kelvin, `light` = LED-Helligkeit
in % für Scans), jeweils `null` = automatisch, und `ranges` `{exposure, gain, white_balance}` = [min, max] der angeschlossenen Kamera (leer ohne Kamera; Werte außerhalb werden beim Bild darauf begrenzt).

#### `PUT /api/camera/settings`

JSON-Objekt mit denselben Schlüsseln (fehlende = `null`). Wertebereiche wie
oben, `light` 1..100. Bewegt nichts, schaltet kein Licht (die App setzt das
Licht vor dem Scan selbst). 200 `{message, …Werte}`; 400 `Unbekannte
Kamera-Einstellung: …`, `<schlüssel>: ganze Zahl … oder null erwartet`.

#### Bilder während eines Auftrags (`; LUMACUT-CAPTURE`)

Eine Zeile `; LUMACUT-CAPTURE id=<name> w=<px> h=<px> delay=<ms>` in einem mit
`op=start` gestarteten Auftrag (beim automatischen Ablauf entfernt die
Höhenkorrektur Kommentare) lässt den Pi nach `delay` (höchstens 5000 ms) ein
Kamerabild aufnehmen, während die Zeile davor noch läuft – die App setzt
`M400` vor eine langsame Laserlinie, damit sie gerade beginnt. Gespeichert
als `captures/<name>.jpg` (die letzten 200), abrufbar mit
`GET /api/camera/captures/<name>` (`image/jpeg`, 404 wenn keines),
`DELETE /api/camera/captures` löscht alle. Ein Fehler beim Aufnehmen stoppt
den Auftrag nie. Dafür nutzt die App die Höhenmessung mit dem Laserpunkt.

#### `GET /api/camera/calibration`

200 JSON: `image_width`, `image_height`, `px_per_mm`, `scan_z`, `offset_mm`
[x, y], `rotation_deg`, `flip_x`, `flip_y` (±1), `crop_fraction`,
`camera_matrix`, `dist_coeffs`, `exposure`, `homography` (je null oder
Werte), `android` (null oder das Kameramodell der Tablet-App unverändert:
`photoWidth`, `photoHeight`, `scanZ` und `lens` aus dem Punktraster oder vier
Punkte `photo`/`relMm`; der Pi prüft nur die Form), `calibrated`, `notes`, `updated_by`, `revision` (0 = nie
gespeichert), `updated_at`, `format` (`lumacut-camera-calibration/1`),
`schema_version` (1), `placeholder` (true = Standardwerte, keine Messung),
`status` (`platzhalter`, `kalibriert`, `unkalibriert`), `storage` `{path,
write_path, writable, error}`.

#### `PUT /api/camera/calibration`

| | |
| --- | --- |
| Anfrage | `Content-Type: application/json`, Objekt mit den Feldern oben plus Pflichtfeld `revision` (die zuletzt gelesene) |
| Bereiche | `image_width` 160..8192, `image_height` 120..8192, `px_per_mm` 0.5..100, `scan_z` 0..80, `rotation_deg` -180..180, `crop_fraction` 0..<0.4, `offset_mm` je ±200, `notes` ≤2000 Zeichen, `updated_by` ≤80 |
| Erfolg | 200 gespeicherte Kalibrierung + `message`, `revision` +1 |
| Fehler | **403** `Fremde Webseite darf die Kalibrierung nicht ändern` (Origin ≠ Host), **415** `Content-Type application/json erwartet`, **413** `Kalibrierung zu groß (max. 64 KB)`, **409** `Kalibrierung wurde inzwischen geändert …` + `current` (aktuelle Daten), 400 `revision fehlt: …`, `Kalibrierung ungültig: …`, `Unbekannte Felder: …` |

### 4.14 Material-Datenbank

Eine Liste für alle Programme (Vertrag: `docs/ZUSAMMENARBEIT_CLAUDE_GROK.md`
Abschnitt 3), gespeichert in `/var/lib/lumacut/materials.json`
(`$LUMACUT_DATA/materials.json`), atomar geschrieben (temporäre Datei, fsync,
`os.replace`). Beim ersten Start legt der Pi die Startwerte an (`builtin: true`,
Revision 1). Jede Änderung erhöht `revision` um 1. Ist die Datei kaputt, wird
sie als `materials.corrupt` aufbewahrt und die Startwerte kommen zurück.

Material (JSON):

| Feld | Typ | Bereich |
| --- | --- | --- |
| `id` | string | vom Pi vergeben (UUID) |
| `name` | string | 1..80 Zeichen |
| `thickness_mm` | number | 0..60 |
| `process` | string | `Schneiden`, `Gravieren`, `Markieren` |
| `mode` | string | `line`, `fill` |
| `power_pct` | number | 0..100 |
| `speed_mm_min` | number | 1..30000 |
| `passes` | int | 1..30 (Standard 1) |
| `interval_mm` | number | 0.01..5 (Standard 0.1) |
| `depth_per_pass_mm` | number | 0..50 (Standard 0); > 0: Durchgänge = aufgerundet Dicke / Tiefe |
| `z_step_mm` | number | 0..2 (Standard 0); (Durchgänge − 1) × `z_step_mm` ≤ 3 mm |
| `builtin` | bool | vom Pi gesetzt (Startwert), bleibt beim Ändern erhalten |
| `updated` | string | vom Pi gesetzt, UTC `2026-10-26T15:00:00Z` |
| `tone_curve` | object \| null | optional, Schwärze-Kurve aus dem Materialtest mit Kamera (Gravur-Einträge): `points` (2..40 × `{power` 0.1..100, `speed` 1..30000, `tone` 0..1, `clean`?`}`), `min_power_pct` (Standard 8: darunter zündet der Laser nicht sicher), `interval_mm` (Standard 0.1), `speed_min`/`speed_max` (Tempo-Band für die Regler). Wird geprüft; Schreiben ohne das Feld lässt die Kurve stehen. Die App schiebt damit Tempo und Leistung je Ebene zusammen (`docs/MATERIAL_KALIBRIERUNG.md`). |
| weitere Felder | beliebig (JSON) | werden unverändert gespeichert und zurückgegeben (z. B. Studio `material_id`, `laser_id`, `notes`); höchstens 32 Felder, zusammen 16 KB |

| Anfrage | Erfolg (200) |
| --- | --- |
| `GET /api/materials` | `{"revision": n, "materials": [Material, …]}` |
| `POST /api/materials`, JSON = Material ohne `id` + `base_revision` | `{"revision": n+1, "material": Material}` |
| `PUT /api/materials/<id>`, JSON = geänderte Felder + `base_revision` (fehlende Felder bleiben) | `{"revision": n+1, "material": Material}` |
| `DELETE /api/materials/<id>?base_revision=n` | `{"revision": n+1}` |

Fehler: **409** `{"error": "Materialliste wurde inzwischen geändert (Revision n) – neu laden und erneut versuchen", "revision": n}`
bei veralteter `base_revision` (neu laden, erneut versuchen); **404**
`Material nicht gefunden`; 400 `base_revision fehlt`, `JSON-Objekt erwartet …`,
`power_pct muss zwischen 0 und 100 liegen` usw. Die Apps halten nur einen
Zwischenspeicher für den Fall ohne Verbindung.

### 4.15 Android-App-Updates

Die Android-CI veröffentlicht jede mit dem festen Schlüssel signierte APK als GitHub-Release
(Tag `android-1.0.<n>`, Assets `LumaCut-Android.apk` und `LumaCut-Android.json`). Der Pi holt
die neueste Version selbst: ca. 30 s nach dem Start, danach alle 6 h (nicht während eines
Auftrags) und auf `op=app_update_check`. Er prüft Größe und SHA-256 und behält genau eine APK
(`/var/lib/lumacut/marlin/app/`). Die Maschine wird dabei nie angesprochen. Android installiert
nur eine APK mit demselben Signaturschlüssel wie die installierte App.

#### `GET /api/app/android`

| | |
| --- | --- |
| Erfolg | 200 `{"available": true, "version_code": 52, "version_name": "1.0.52", "sha256": "…", "size": 9876543, "checked_at": "2026-10-27T08:00:00Z", "error": null}`; ohne gespeicherte APK `available: false` und `version_*` = `null` |

#### `GET /api/app/android.apk`

| | |
| --- | --- |
| Erfolg | 200, `application/vnd.android.package-archive`, Datei `LumaCut.apk` |
| Fehler | 404 `Keine App-Version auf dem Pi – …` |

#### `op=app_update_check`

Keine Parameter, **keine** Vorbedingung (nur Netzwerk). Prüft das neueste GitHub-Release
sofort und lädt eine neuere APK.

| | |
| --- | --- |
| Erfolg | 200 `{"message": "App-Version 1.0.52 auf dem Pi bereit", …Felder wie oben}` |
| Fehler | 503 `{"error": "App-Update: <Grund>", …}` (z. B. kein Internet, Prüfsumme falsch); eine schon vorhandene APK bleibt erhalten |

---

### 4.16 Firmware-Updates von GitHub

Ein Firmware-Release ist ein GitHub-Release `lumacut-fw-<Nr.>` (nie „latest“, das bleibt die App)
mit `LumaCut-Firmware.json` (`{"number", "commit", "boards": {"skr": {"asset", "build", "sha256", "size"}}}`)
und dem Abbild. Der Pi (`firmware_release.py`) holt das neueste beim Start, alle 6 Stunden (nicht
während eines Auftrags) und auf `op=firmware_update_check`, prüft Größe, SHA-256, das Image selbst
(wie beim Hochladen) und den Build-Stempel und behält es. Alte `marlin-<Nr.>`-Releases und eine auf
dem Pi liegende Marlin-`release.json` zählen nicht. `update_available` in `firmware_release` ist
wahr, wenn das verbundene Board (M115 `MACHINE_TYPE:LumaCut CNC`) einen älteren Build meldet.
Die Grbl-Brücke, Marlin und fremde Firmware bekommen kein Angebot. Geflasht wird nur per Knopf
(`op=firmware_update_install`). Solange die Firmware nicht auf der Maschine geprüft ist, gibt es
kein solches Release (`docs/FIRMWARE_EIGEN.md`).

#### `op=firmware_update_check`

Keine Parameter, **keine** Vorbedingung (nur Netzwerk).

| | |
| --- | --- |
| Erfolg | 200 `{"message": "Firmware-Update für SKR Mini MZ bereit (Build …)" \| "Firmware ist aktuell" \| "Kein LumaCut-Board verbunden", …Felder wie `firmware_release`}` |
| Fehler | 503 `{"error": "Firmware-Update: <Grund>", …}`; ein schon geladenes Image bleibt |

#### `op=firmware_update_install`

Keine Parameter. Flasht das gespeicherte Image auf das verbundene Board, mit denselben Prüfungen wie
`POST /api/firmware` (§4.11): Steuerung frei, kein Auftrag; die Firmware braucht `Cap:SELF_UPDATE:1`. Die
SHA-256 wird vor dem Flashen erneut geprüft. Fortschritt in `firmware_update`.

| | |
| --- | --- |
| Erfolg | 200 `{"message": "Firmware-Update gestartet …"}` |
| Fehler | 409/400 `{"error": "Kein Firmware-Update für das verbundene Board"}`, „Firmware-Datei auf dem Pi fehlt“, Belegt-/Auftragsfehler wie §4.11 |

#### Bedienpanel-Update (`op=panel_update`, `op=panel_auto`)

Die Panel-Firmware liegt im Repo unter `pi400/marlin/panel_fw/` (App-Image und `manifest.json`
mit `version`, `address`, `sha256`, geschrieben von `firmware/panel/tools/release.sh`) und kommt
mit jedem Deploy auf den Pi. Meldet das Panel (`v` in `hello`/`ping`) eine ältere oder gar keine
Version, flasht die Panel-Brücke es selbst, sobald die Maschine im Leerlauf ist (keine Aktivität,
kein Auftrag, keine laufende Warteschlange, Laser nicht freigegeben): Port freigeben, `esptool
write_flash 0x10000` über dieselbe USB-Leitung (Reset in den ROM-Lader über USB-Serial/JTAG),
Neustart. Eine fehlgeschlagene Version wird nicht von selbst wiederholt. Die Maschine selbst wird
nicht berührt. Braucht `esptool` im Datenordner, weil der Dienst kein Home sieht
(`pip3 install --target /var/lib/lumacut/pylib --break-system-packages esptool`, eingerichtet 03.11.).

`op=panel_update`: keine Parameter; flasht jetzt, auch dieselbe Version erneut. Erfolg 200
`{"message": "Panel wird auf 1.1 aktualisiert"}`, Fortschritt in `panel.state`. Fehler 409
„Maschine beschäftigt – Panel-Update später“, „Kein Bedienpanel angeschlossen“, „esptool fehlt …“.

`op=panel_auto`: `on=1|0`, gespeichert als `panel_auto_update` (Standard an).
Erfolg 200 `{"message": "Panel-Updates automatisch" | "Panel-Updates nur per Knopf"}`.

### 4.15 Arbeitsstand (Material, Projekt, Scan)

Der Pi hält den gemeinsamen Stand aller Geräte (`pi400/marlin/workspace.py`,
gespeichert unter `/var/lib/lumacut/workspace/`). Jeder Teil hat eine eigene
Revision (`sync` im Status). Schreiben nennt die Revision, auf der die
Änderung beruht (`base_revision`); ist sie veraltet, antwortet der Pi 409
`{error, revision}` und das Gerät fragt nach, statt still zu überschreiben.
Ohne `base_revision` wird immer geschrieben.

#### `GET /api/workspace`

200 `{revision, material, areas, probe_points, heights, settings, updated_at, updated_by}`:
`material` `{name, thickness_mm}` oder `null` (die Stärke bestimmt die
Fahrhöhe; Aufträge starten erst mit Material), `areas` Liste markierter
Bereiche `[minX, minY, maxX, maxY]` in Arbeits-mm, `probe_points` angetippte
Abtastpunkte `[x, y]` in Arbeits-mm (bis 50; sind welche gesetzt, tastet
`op=autorun` nur dort statt im Raster ums Motiv), `heights` das Höhenmesh der
App oder `null`, `settings` einfache App-Werte (z. B. `gridPower`,
`meshSpacing`).

#### `PUT /api/workspace`

JSON mit beliebigen der Felder `material`, `areas`, `probe_points`, `heights`, `settings`
(fehlende bleiben), dazu `base_revision` und `updated_by`. Grenzen:
Materialstärke 0..60 mm (400 `Materialstärke 0 … 60 mm …`), bis 50 Bereiche
(−1..400 mm), Höhenmesh bis 2 MB, bis 100 Einstellungen. 200 = neuer Stand;
409 bei veralteter Revision; 400 `Unbekannte Felder: …`.

#### `GET /api/workspace/project`, `PUT /api/workspace/project`

Das offene Projekt der App (alle Platten) unverändert als JSON, bis 30 MB.
GET: 200 mit Kopfzeile `X-Revision`, 404 solange keines gespeichert ist. PUT:
Rohdaten im Body, `?base_revision=n&by=Gerät`; 200 `{revision, title, bytes,
updated_at, updated_by}`, 409 bei veralteter Revision.

#### `GET /api/workspace/scan`, `PUT /api/workspace/scan`, `DELETE /api/workspace/scan`

Das zusammengesetzte Scanbild (PNG, bis 16 MB, ganze Arbeitsfläche). GET 200
`image/png` mit `X-Revision` oder 404; PUT PNG im Body bzw. DELETE, jeweils
`?base_revision=n`; 200 `{revision, bytes, …}`, 409 bei veralteter Revision,
400 `Scanbild muss ein PNG sein`.

### 4.17 Projektablage (`/api/projects`)

Neben dem gerade offenen Projekt (`/api/workspace/project`) hält der Pi eine
Ablage gespeicherter Projekte, die jede App öffnen kann (Modul `projects.py`,
Ordner `/var/lib/lumacut/projects`, höchstens 200 Projekte à 30 MB).

| Aufruf | Antwort |
| --- | --- |
| `GET /api/projects` | 200 `{"projects": [{id, name, bytes, updated_at, updated_by, elements, layers, plates}]}`, neueste zuerst |
| `GET /api/projects/<id>` | 200 Projekt-JSON wie gespeichert; 404 `Projekt nicht gefunden` |
| `POST /api/projects?name=…&by=Gerät` | Body = Projekt-JSON (wie `/api/workspace/project`). Gleicher Name (ohne Groß/klein) ersetzt das Projekt, sonst neu. 200 `{"project": {id, name, …, replaced}}`; 400 `Projektname: 1 bis 80 Zeichen`, `Kein LumaCut-Projekt (layers und elements fehlen)`, `Projekt ist kein gültiges JSON`, `Projekt größer als 30 MB`, `Schon 200 Projekte auf dem Pi – erst alte löschen` |
| `DELETE /api/projects/<id>` | 200 `{"message": "Projekt gelöscht"}`; 404 |

Ein geöffnetes Projekt wird in der App zum offenen Projekt und läuft dann
wie gewohnt über `/api/workspace/project` zu den anderen Geräten.

## 5. Polling-Empfehlung

- `/api/status` alle **1–2 s** (alte UI: 1,8 s). Während `activity != "idle"`
  oder `owner != "Frei"` gern 0,5–1 s; im Hintergrund-Tab (Page Visibility)
  auf 5–10 s drosseln.
- Nie überlappend pollen: nächste Anfrage erst nach Antwort oder Timeout
  (Status-Timeout 3 s; der Server antwortet nach spätestens ~0,25 s plus
  Netz).
- `busy: true` ist **normal** während Fahrten. Live-Felder (Besitzer, Riegel,
  Laser, referenziert) gelten; übrige Werte als „Stand vor `stale_ms` ms“
  kennzeichnen (z. B. dezent ausgrauen), nicht als Fehler melden.
- `busy: true` mit `stale_ms: null`: es gibt noch keinen vollständigen
  Status → fehlende Felder als „unbekannt“ anzeigen.
- Netzfehler/Timeout: nach 2–3 Fehlversuchen „Pi nicht erreichbar“ anzeigen,
  Bedienelemente außer E-Stop sperren, weiter pollen (Backoff bis 5 s).
- `/api/jobs` nur bei Bedarf (nach Upload/Löschen, beim Öffnen der Liste) oder
  alle 10–15 s; `/api/camera/calibration` nur beim Öffnen der Kamera-Ansicht.
- Kein Server-Push (kein WebSocket/SSE): Fortschritt nur per Polling.

---

## 6. Sicherheitsmodell für UIs

1. **E-Stop immer erreichbar**: fest sichtbar (nicht scrollend, nicht in
   Menüs), nie deaktiviert – auch bei `busy`, fremdem Besitzer, Offline und
   während Modals. `op=estop` braucht keine Vorbedingung. Sofort senden (eine
   Bestätigung ist beim Not-Aus **nicht** angebracht; die alte UI fragt per
   `confirm()` – das verzögert). Bei Netzfehler/5xx wiederholen (Abschnitt
   9.2). Software-E-Stop ersetzt den physischen Not-Aus nicht; UI-Hinweis.
2. **Riegel aktiv** (`emergency_latched`): alles außer E-Stop und „Notstopp
   quittieren“ sperren; Anleitung „SKR zurücksetzen, dann quittieren, dann
   referenzieren“ anzeigen, `fault` zeigen.
3. **Bestätigungen** (bewusster Dialog) vor: `start`, `autorun`, `queue_run`
   (Laser schneidet!), `/api/firmware`, `/api/commission enable=1`,
   `/api/jobs/<name>/delete`, `queue_clear`, `/api/settings` (löscht die
   gemessene Oberfläche), `origin_clear`. Ohne Bestätigung: `abort`, `park`,
   `jog`, `frame`, `moveto`, `home` (Hinweis auf freie 30-mm-Zone ist
   sinnvoll), Abfragen.
4. **Jog-Schritte**: nur `0.1`, `1`, `10` mm mit Vorzeichen anbieten – andere
   Werte lehnt der Pi ab. Z-Jog deutlich getrennt (F360). Kein Dauer-Jog;
   nächsten Schritt erst nach Antwort senden (Taste sperren, solange die
   Anfrage läuft).
5. **Sperrmatrix** (Bedingung → gesperrt):

| Bedingung | Sperren |
| --- | --- |
| nicht `connected` | alles außer E-Stop, `connect`, Upload, Dateiliste, Einstellungen |
| `owner != "Frei"` (inkl. `lightburn`, `firmware`) | alle Bewegungen, Zubehör, `start`/`autorun`/`queue_run`, `frame`, `place`, `origin_set`, Firmware, Freigabe; Anzeige „belegt durch …“ |
| `activity == "job"` | wie oben; **erlaubt**: E-Stop, `abort`, `queue_pause` (wenn `running`), `queue_add`/`skip`/`remove`/`clear`, Upload, Einstellungen (mit Vorsicht) |
| `activity == "framing"` | wie oben; erlaubt: E-Stop, `abort` |
| `firmware_update.state` ∈ `uploading`, `rebooting` | alles außer E-Stop |
| nicht `homed` | `jog`, `park`, `moveto`, `probe`, `frame`, `start`, `origin_set`, Platzierung `current`/`user` (`autorun`, `queue_run` und `home` bleiben) |
| nicht `config.validated` | `home`, `jog`, Fahrten, `frame`, `start`/`autorun`/`queue_run`, Upload |
| `probe_xy_offset_mm == null` | `probe`, `autorun` |
| `z_probe_supported == false` | `probe`, `autorun` |
| nicht `firmware_upload_supported` | Firmware-Upload |
| `state == "Busy"` | Aktionen mit „frei“ kurz sperren (Server lehnt sonst ab) |

6. **Laser**: Der Laser ist nur in einem Auftrag an; `laser_armed == true`
   außerhalb von `activity == "job"` ist ein Fehlerzustand → deutlich warnen,
   E-Stop anbieten.
7. **Doppelklick-Schutz**: Aktionsknöpfe während der laufenden Anfrage
   sperren; Server lehnt Doppelstarts zwar ab, aber Meldungen verwirren.
8. **Fehlertexte** aus `error` unverändert anzeigen (sie sind deutsch und
   für Nutzer formuliert).

---

## 7. Authentifizierung, CORS, Same-Origin

### 7.1 `X-LumaCut-Key` wird nicht geprüft

Der Pi prüft **keinen** Schlüssel (bewusst, siehe
[PI_STATUS_UND_OFFENE_PUNKTE.md](PI_STATUS_UND_OFFENE_PUNKTE.md); die Web-UI
zeigt „Keine Anmeldung erforderlich“). Studio schickt `X-LumaCut-Key`
trotzdem, wenn ein Schlüssel eingestellt ist; der Pi ignoriert den Header.
Wer ihn mitsenden will (für eine spätere Prüfung):

```js
fetch("/api/status", {headers: {"X-LumaCut-Key": key}})
```

```sh
curl -H "X-LumaCut-Key: $LUMACUT_KEY" http://lumacut.local:8080/api/status
```

Den Schlüssel nie in Quelltext, Logs oder URLs schreiben. Achtung: ein
eigener Header macht Cross-Origin-Anfragen „nicht einfach“ (Preflight,
siehe 7.2) – auf derselben Origin kein Problem.

Schutz liegt allein im Netz: WLAN schützen, Port 8080 und 23 nicht ins
Internet freigeben. Kein HTTPS.

### 7.2 CORS / Same-Origin

- Der Pi sendet **keine** `Access-Control-Allow-*`-Header. `OPTIONS` antwortet
  200 ohne CORS-Header.
- Folge: Eine Web-UI muss **vom Pi selbst** ausgeliefert werden (`GET /`,
  relative URLs wie `/api/status`). Von einer anderen Origin (z. B.
  Vite-Dev-Server auf dem Laptop) kann der Browser Antworten nicht lesen und
  Anfragen mit Preflight (JSON, eigene Header) nicht senden. Für die
  Entwicklung einen Dev-Proxy verwenden (`/api` → `http://lumacut.local:8080`).
- Native Clients (Studio, curl, Tablet-App) sind von CORS nicht betroffen.
- **Fremde Webseiten (CSRF):** Jedes POST/PUT/DELETE mit `Origin` ungleich `Host`
  bekommt **403** `Fremde Webseite darf die Maschine nicht bedienen` (auch
  `Origin: null`). Einzige Ausnahme: `op=estop`, Anhalten geht immer. Ohne
  `Origin` (Apps, Panel, curl) läuft alles wie bisher.
- **Offen: DNS-Rebinding.** Eine fremde Domain, die auf die Pi-Adresse zeigt, hat
  `Origin` gleich `Host` und fällt durch die Prüfung. Eine feste Liste erlaubter
  Hostnamen würde Apps aussperren, die den Pi unter einem Router-Namen ansprechen.

---

## 8. Veralteten Pi erkennen

Es gibt **kein** Versions- oder Commit-Feld. Erkennung über vorhandene
Felder/Antworten (Commit = erster Commit auf main mit der Funktion):

| Funktion | Erkennbar an | seit |
| --- | --- | --- |
| Firmware-Update über den Pi | `firmware_update` in `/api/status` | 62f47a1 |
| `op=park`, `/api/jobs/<name>/content` | `op=park` nicht 400 `Unbekannte Aktion: park` | 5d3b0ea |
| `op=moveto`, Kamera-Snapshot | `camera` in `/api/status` | 2c61b8a |
| Kamera-Kalibrierung | `GET /api/camera/calibration` nicht 404 | 95ace5e |
| Rahmenfahrt | `frame` und `activity` in `/api/status` | 65a22b4 |
| nicht blockierender Status | `busy`, `stale_ms` in `/api/status` | fb2f458 |
| Ursprung/Platzierung | `origin` in `/api/status` | ed96c63 |
| Warteschlange | `queue` in `/api/status` | e7166c3 |
| Streaming | `stream_window`, `streamed_count` in `/api/status` | 22ece4f |

Empfehlung für die UI: beim Start einmal `/api/status` lesen, fehlende Felder
→ Funktion ausblenden und Hinweis „Pi-Dienst veraltet: auf dem Pi
`sudo bash /opt/lumacut/pi400/update.sh` ausführen“ (siehe
[PI_BETRIEB.md](PI_BETRIEB.md)). Ein unbekanntes `op` liefert 400 `Unbekannte
Marlin-Aktion: <op>`, ein unbekannter Pfad 404 (HTML).

Da die neue UI als `index.html` mit dem Pi-Dienst ausgeliefert wird, passen UI
und API nach einem Update zusammen; die Prüfung schützt vor einem Browser-
Cache nur bedingt (`Cache-Control: no-store` ist gesetzt).

---

## 9. Beispiele

### 9.1 curl

```sh
PI=http://lumacut.local:8080
A="$PI/api/action"

# Status
curl -s "$PI/api/status"

# Not-Aus und Quittieren
curl -s -X POST "$A" -d op=estop
curl -s -X POST "$A" -d op=estop_reset

# Verbindung und Abfragen
curl -s -X POST "$A" -d op=connect
curl -s -X POST "$A" -d op=info
curl -s -X POST "$A" -d op=position
curl -s -X POST "$A" -d op=endstops

# Bewegung (synchron, langer Timeout)
curl -s -m 300 -X POST "$A" -d op=home
curl -s -m 60  -X POST "$A" -d op=jog -d axis=X -d distance=10
curl -s -m 60  -X POST "$A" -d op=jog -d axis=Z -d distance=-0.1
curl -s -m 180 -X POST "$A" -d op=park
curl -s -m 180 -X POST "$A" -d op=moveto -d x=120 -d y=80
curl -s -m 300 -X POST "$A" -d op=probe
curl -s -m 300 -X POST "$A" -d op=probe -d x=100 -d y=100

# Zubehör
curl -s -X POST "$A" -d op=light -d on=1
curl -s -X POST "$A" -d op=exhaust -d on=0

# Ursprung und Platzierung
curl -s -X POST "$A" -d op=origin_set
curl -s -X POST "$A" -d op=origin_set -d x=100 -d y=100
curl -s -X POST "$A" -d op=origin_clear
curl -s -X POST "$A" -d op=place -d name=logo.gcode -d origin=user -d anchor=center
curl -s -X POST "$A" -d op=place_clear

# Aufträge
curl -s -X POST "$A" -d op=start -d name=logo.gcode
curl -s -X POST "$A" -d op=start -d name=logo.gcode -d placement=1
curl -s -X POST "$A" -d op=start -d name=logo.gcode -d origin=current -d anchor=tl
curl -s -X POST "$A" -d op=autorun -d name=logo.gcode
curl -s -X POST "$A" -d op=autorun -d name=logo.gcode -d x=150 -d y=120
curl -s -X POST "$A" -d op=abort

# Rahmen (Laser aus); --data-urlencode wegen Zeilenumbrüchen
curl -s -X POST "$A" -d op=frame -d mode=box --data-urlencode gcode=$'G21\nG90\nG0 X40 Y40 F6000\nG0 X120 Y40\nG0 X120 Y90\nG0 X40 Y90\nG0 X40 Y40'
curl -s -X POST "$A" -d op=frame -d mode=box -d placement=1 -d name=logo.gcode --data-urlencode gcode@rahmen.gcode

# Warteschlange
curl -s -X POST "$A" -d op=queue_add -d name=a.gcode
curl -s -X POST "$A" -d op=queue_add -d name=b.gcode -d origin=user -d anchor=tl
curl -s -X POST "$A" -d op=queue_add -d name=c.gcode -d placement=1
curl -s -X POST "$A" -d op=queue_run
curl -s -X POST "$A" -d op=queue_pause
curl -s -X POST "$A" -d op=queue_skip -d id=2
curl -s -X POST "$A" -d op=queue_remove -d id=3
curl -s -X POST "$A" -d op=queue_clear

# Einstellungen und Freigabe
curl -s -X POST "$PI/api/settings" -d z_clearance_mm=20 -d focus_gap_mm=7 \
  -d z_switch_tip_offset_mm=1.5 -d probe_offset_x_mm=-25 -d probe_offset_y_mm=10
curl -s -X POST "$PI/api/commission" -d confirm=TESTS_BESTANDEN_LASER_GETRENNT -d enable=1

# Dateien
curl -s -F file=@logo.gcode "$PI/api/upload"
curl -s "$PI/api/jobs"
curl -s "$PI/api/jobs/logo.gcode/content"
curl -s "$PI/api/jobs/logo.gcode/geometry"
curl -s -X POST "$PI/api/jobs/logo.gcode/delete"

# Firmware
curl -s -F file=@firmware.bin "$PI/api/firmware"

# Kamera
curl -s -o bild.jpg "$PI/api/camera/snapshot?w=1280&h=960"
curl -s "$PI/api/camera/calibration"
curl -s -X PUT -H 'Content-Type: application/json' \
  -d '{"revision": 0, "px_per_mm": 4.2, "updated_by": "web"}' "$PI/api/camera/calibration"
```

### 9.2 JS-Helfer (`fetch`)

```js
// Same-Origin: relative URLs. Fehler immer als Error mit deutschem Text.
const TIMEOUTS = {status: 3000, quick: 15000, motion: 300000, upload: 120000};
const MOTION_OPS = new Set(["home", "jog", "park", "moveto", "probe", "motion_test", "motion_limits",
                            "info", "position", "endstops", "connect", "estop_reset"]);

class PiError extends Error {
  constructor(message, status) { super(message); this.status = status; }
}

async function api(path, {method = "GET", body = null, timeout = TIMEOUTS.quick} = {}) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), timeout);
  let response;
  try {
    // URLSearchParams/FormData setzen Content-Type selbst.
    response = await fetch(path, {method, body, cache: "no-store", signal: ctrl.signal});
  } catch (e) {
    throw new PiError(e.name === "AbortError" ? "Zeitüberschreitung: Pi antwortet nicht"
                                             : "Pi nicht erreichbar", 0);
  } finally {
    clearTimeout(timer);
  }
  const raw = await response.text();          // 404/405/413 kommen als HTML
  let data = null;
  try { data = raw ? JSON.parse(raw) : null; } catch { /* kein JSON */ }
  if (!response.ok) {
    throw new PiError(String(data?.error || data?.message || ("HTTP " + response.status)).slice(0, 400),
                      response.status);
  }
  return data;
}

const status = () => api("/api/status", {timeout: TIMEOUTS.status});

function action(op, fields = {}) {
  const body = new URLSearchParams({...fields, op});
  return api("/api/action", {method: "POST", body,
                             timeout: MOTION_OPS.has(op) ? TIMEOUTS.motion : TIMEOUTS.quick});
}

// E-Stop: sofort, ohne Bestätigung, bei Netzfehler/5xx wiederholen.
// 503 "USB getrennt" bedeutet: Riegel gesetzt, aber M112 NICHT übertragen
// -> physischen Not-Aus anzeigen, trotzdem weiter versuchen.
async function emergencyStop({attempts = 5, delayMs = 300} = {}) {
  let last;
  for (let i = 0; i < attempts; i++) {
    try {
      return await api("/api/action", {method: "POST",
        body: new URLSearchParams({op: "estop"}), timeout: 2000});
    } catch (e) {
      last = e;
      if (e.status && e.status < 500) break;  // 4xx: Wiederholen hilft nicht
      await new Promise(r => setTimeout(r, delayMs));
    }
  }
  throw last;  // UI: "PHYSISCHEN NOT-AUS DRÜCKEN"
}

// Beispiele
// await action("jog", {axis: "X", distance: "10"});
// await action("frame", {mode: "box", gcode: lines.join("\n")});
// const fd = new FormData(); fd.append("file", file);
// await api("/api/upload", {method: "POST", body: fd, timeout: TIMEOUTS.upload});
```

### 9.3 Client-Timeouts

| Anfrage | Server-Dauer | Empfohlener Client-Timeout |
| --- | --- | --- |
| `/api/status` | ≤ ~0,3 s | 3 s |
| `estop` | Millisekunden | 2 s (mit Wiederholung) |
| `start`, `autorun`, `queue_*`, `frame`, `abort`, `place`, `origin_*`, `light`, `exhaust` | < 1 s (+ M114 bei `current`) | 15 s |
| `home`, `probe`, `park`, `moveto`, `jog` | Fahrtdauer, Teilschritte bis 150 s | 300 s |
| `info`/`position`/`endstops`, `connect`, `estop_reset` | bis ~12 s | 30 s |
| `/api/settings` | wartet auf laufende Web-Fahrt | 300 s |
| Upload / Firmware | Größe + Prüfung | 120 s |
| Kamera-Snapshot | 1–15 s | 20 s |

Ein Client-Timeout bricht die Fahrt auf dem Pi **nicht** ab. Danach Status
lesen; zum Anhalten E-Stop.

---

## 10. Lücken und Inkonsistenzen (Stand dieser Referenz)

Für das Redesign relevant, Vorschläge in Klammern:

1. **CSRF**: erledigt, Origin-Prüfung für alle schreibenden Anfragen
   (Abschnitt 7.2). DNS-Rebinding bleibt offen.
2. **Kein Push**: nur Polling. (SSE `GET /api/events` mit Status-Diffs.)
3. **Keine Kamera-Vorschau**: nur Einzelbild per ffmpeg (1–3 s). (MJPEG-Stream
   `multipart/x-mixed-replace` oder dauerhafter ffmpeg-Prozess.)
4. **Kein Pausieren/Fortsetzen im Auftrag** (nur `abort`; `queue_pause` erst
   nach dem Auftrag). (M0/Feed-Hold ist bei Marlin heikel; mindestens
   „nach aktueller Zeile anhalten“.)
5. **Kein Abbruch für LightBurn-Sitzungen** außer E-Stop.
6. **Dateien**: kein Umbenennen, kein Download-Name, kein Hochladen ohne
   Mechanik-Freigabe; Upload überschreibt ohne Rückfrage. (`/rename`,
   `overwrite=0`.)
7. **Warteschlange** nicht dauerhaft, nicht umsortierbar, `skipped` nicht
   rücksetzbar. (`queue_move id,to`, `queue_unskip`.)
8. **`job.line`** zählt gesendete, nicht ausgeführte Zeilen; kein
   Zeit-/Restzeitwert. (`started_at`, `elapsed_s`, Schätzung.)
9. **Keine Version** im Status. (`api_version`, `server_commit`.)
10. **Fehlerformat**: 404/405/413 unter `/api/` und `op=connect` ohne USB-Gerät
    (503) sind erledigt, `geometry` prüft die Endung. Offen: nicht-numerische
    Felder liefern englischen Python-Text.
11. **`/api/settings`** wartet blockierend auf die Maschinensperre und
    verlangt immer alle Felder. (`acquire(timeout=…)` + 409/503; Teil-Update.)
12. **`activity`** zeigt Firmware-Update, LightBurn und Web-Fahrten als
    `idle`. (`"firmware"`, `"lightburn"`, `"motion"` ergänzen.)
13. **`local_owner()`-Text** nennt immer LightBurn („– LightBurn zuerst
    trennen“), auch wenn `job` oder `firmware` die Steuerung hält.
14. **Kein HTTPS, keine Anmeldung** (bewusst).
15. **`lightburn_clients`** ist ein Zähler, kein „verbunden“-Flag.
16. **Rahmen**: Der Pi erzeugt keinen Rahmen aus einem gespeicherten Auftrag;
    die UI muss G-Code bauen. (`op=frame name=… mode=box` serverseitig.)
17. **Jog** prüft keine Arbeitsraumgrenzen selbst (nur die Wegprüfung der Firmware).
    ⚠ Hardware
18. **Status direkt nach Dienststart** kann bei belegter Sperre ohne
    Transportfelder kommen (`stale_ms: null`).
