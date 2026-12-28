# Home Assistant Blueprints

Sammlung eigener Automatisierungs-Blueprints für Home Assistant.

## SmartLights (V2) – Lux, Nachlauf und Bypass

Datei: [`automation/light/smartlights.yaml`](automation/light/smartlights.yaml)

### Funktionen

- Mehrere Eingänge: `switch`, `binary_sensor` oder `input_boolean`.
- Einschalten bei einer neuen `off → on`-Flanke, wenn der Helligkeitssensor einen gültigen Wert unter dem Lux-Grenzwert meldet.
- Ausschalten nach einstellbarer Nachlaufzeit (Standard: 2 Minuten), wenn alle Eingänge eindeutig `off` melden.
- `unknown` und `unavailable` lösen keine Flankenschaltung aus; ein gestörter Eingang verhindert automatisches Ausschalten.
- Eine neue `off → on`-Flanke eines Bypass-Schalters schaltet die Lampen um, unabhängig von der Helligkeit.
- Der Bypass wird nach einer konfigurierbaren Maximaldauer (Standard: 2 Stunden) zurückgesetzt, ohne die Lampen zu schalten.

### Installation

1. YAML-Datei nach `/config/blueprints/automation/custom/smartlights.yaml` kopieren.
2. Home Assistant → **Einstellungen → Automatisierungen & Szenen → Blueprints** öffnen und Blueprints neu laden.
3. Über den Blueprint eine Automatisierung erstellen und Eingänge, Lux-Sensor, Lampen und Bypass auswählen.

### Wichtige Hinweise

- Der Bypass muss eine **steuerbare** `switch`- oder `input_boolean`-Entität sein. Die Automatisierung setzt diese Entität nach der Maximaldauer wieder auf `off`.
- Eine bereits aktive Eingangs-Entität schaltet die Lampe nach einem Bypass-Umschalten nicht automatisch wieder ein; dafür ist eine neue `off → on`-Flanke erforderlich.
- Die Nachlaufzeit ist als `for:` im Zustands-Trigger implementiert. Diese Zeitmessung übersteht keinen Neustart oder Reload der Automatisierungen.
- Die Nachlaufzeit startet pro `on → off`-Flanke. Sind mehrere Eingänge aktiv, kann ein späterer Wechsel des letzten Eingangs das Ausschalten verzögern.
- Der Blueprint ist nicht auf einer realen Home-Assistant-Installation getestet.

### Beispielwerte

| Einstellung | Wert |
| --- | --- |
| Helligkeitsgrenze | 100 lx |
| Nachlaufzeit | 2 Minuten |
| Maximale Bypass-Dauer | 2 Stunden |

## Licht mit Sensoren, Taster und Einfrieren

Datei: [`automation/light/licht-sensor-taster.yaml`](automation/light/licht-sensor-taster.yaml)

### Funktionen

- Beliebig viele Sensoren (`binary_sensor`, `switch` oder `input_boolean`) schalten das Licht ein. Sind alle frei, geht es nach der Nachlaufzeit aus (Standard: 120 Sekunden).
- **Taster kurz:** Licht an → sofort aus, ohne Nachlauf. Licht aus → an, danach gilt die normale Nachlaufzeit.
- **Taster lang:** Der aktuelle Zustand (an oder aus) wird eingefroren, die Sensoren sind wirkungslos. Nach der Einfrierdauer (Standard: 4 Stunden) geht das Licht aus und die Automatik läuft wieder.
- Einfrieren vorzeitig beenden: nochmals lang drücken (zurück zur Automatik) oder kurz drücken (Licht schaltet zusätzlich um).
- Option **Beim Beenden sofort ausschalten** (Standard: aus): Beendet ein langer Druck das Einfrieren und ist kein Sensor aktiv, geht das Licht sofort statt erst nach der Nachlaufzeit aus.
- Für den Taster ist jeder Home-Assistant-Auslöser möglich, z. B. KNX-Telegramm, Zigbee2MQTT-Gerät, Event-Entität oder Zustandsänderung.

### Installation

1. Pro Automatisierung einen eigenen Helfer vom Typ **Timer** anlegen und **Wiederherstellen** aktivieren.
2. In Home Assistant **Einstellungen → Automatisierungen & Szenen → Blueprints → Blueprint importieren** öffnen und diese URL einfügen:
   `https://github.com/painky/home-assistant-blueprints/blob/main/automation/light/licht-sensor-taster.yaml`
3. Automatisierung aus dem Blueprint erstellen und Lichter, Sensoren, Taster und Timer auswählen.

### Wichtige Hinweise

- Benötigt Home Assistant ab 2026.12 (mit älteren Versionen nicht getestet).
- Nach dem Ausschalten per Taster bleibt das Licht aus, bis alle Sensoren einmal frei waren und danach wieder einer anspricht.
- Bei KNX das Telegramm der Gruppenadresse als Auslöser verwenden: Eine `switch`-Entität löst nicht aus, wenn der Taster zweimal denselben Wert sendet.
- Nach einem Neustart wartet die Automatisierung eine Minute auf die Sensoren und schaltet das Licht dann nach der Nachlaufzeit aus, falls alle frei sind.
- Die Abläufe sind in einer isolierten Home-Assistant-Instanz (2026.12.2) getestet, nicht mit echten Lampen und Tastern.

## Moes ERS-10TZBVB-AA Smart Button – Zigbee2MQTT (MQTT Device Trigger)

Datei: [`automation/remote/moes-ers-10tzbvb-aa.yaml`](automation/remote/moes-ers-10tzbvb-aa.yaml)

Aufbau angelehnt an den Blueprint „Zigbee2MQTT - Tuya 4-Button Switch (MQTT Device Trigger)“ von rdeangel, angepasst an den Einzeltaster.

### Funktionen

- MQTT-Device-Trigger statt der veralteten `sensor.*_action`-Entität (empfohlener Weg seit Zigbee2MQTT 2.0).
- Betriebsart **event**: getrennte Aktionen für einfachen Klick (`single`), Doppelklick (`double`) und langen Druck (`hold`).
- Betriebsart **command** (optional, eingeklappt): Aktionen für `on`, `off`, `brightness_step_up`, `brightness_step_down`, `brightness_move_to_level` und `color_temperature_move`.
- Automationsmodus (`single`, `restart`, `queued`, `parallel`) wählbar, Standard `parallel`.

### Installation

1. In Home Assistant **Einstellungen → Automatisierungen & Szenen → Blueprints → Blueprint importieren** öffnen und diese URL einfügen:
   `https://github.com/painky/home-assistant-blueprints/blob/main/automation/remote/moes-ers-10tzbvb-aa.yaml`
2. Alternativ die Datei nach `/config/blueprints/automation/painky/moes-ers-10tzbvb-aa.yaml` kopieren und Blueprints neu laden.
3. Automatisierung aus dem Blueprint erstellen, den Taster auswählen und die gewünschten Aktionen eintragen.

### Wichtige Hinweise

- Benötigt Home Assistant ab 2024.10 (neue Schreibweise `triggers:`/`actions:`).
- Ein Dreifach-Klick wechselt am Taster zwischen `event` und `command`. Zurück auf `event`: an `zigbee2mqtt/<Name>/set` den Payload `{"operation_mode": "event"}` senden.
- Zigbee2MQTT legt einen Device-Trigger erst an, wenn die Aktion zum ersten Mal gesendet wurde; die Automation übernimmt ihn danach automatisch.
- Der Taster meldet kein Loslassen – „dimmen, solange gedrückt“ ist damit nicht direkt möglich.
- Der Blueprint ist nicht auf einer realen Home-Assistant-Installation getestet.

## Lizenz

Noch keine Lizenz festgelegt.
