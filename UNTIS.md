# Untis Benachrichtigungen

Erinnerungen zum WebUntis-Stundenplan per **Telegram, WhatsApp oder Handy-App** – und **WhatsApp-Anrufe,
die Hausübungen, Prüfungen und den Stundenplan vorlesen**, z. B. am Heimweg nach der Schule.

Alles wird in der Oberfläche eingerichtet, ohne YAML und ohne Automationen – und fast alles lässt sich anpassen.

## Überblick

| Funktion | Beispiel |
|---|---|
| Stunde beginnt bald | 📚 *Netzwerktechnik in 5 Minuten* – Raum, Lehrer, wie viele Stunden noch, wann Schluss ist |
| Halbzeit | ⏳ *Halbzeit: Deutsch* – noch 25 Minuten, Ende um 15:05 |
| Stunde endet bald | 🔔 *Deutsch endet in 5 Minuten* – was danach kommt, oder 🎉 Schluss |
| Stundenplan geändert | ⚠️ Tabelle mit Raum-/Lehrer-/Fachwechseln, Entfall, neuen und gestrichenen Stunden |
| **Abläufe** (beliebig viele) | 📞 Anruf und/oder 📝 Nachricht zu einem frei wählbaren Zeitpunkt, mit frei wählbarem Inhalt |

Beispiel-Anruf am Heimweg:

> „Hallo, hier ist dein Stundenplan. Du hast 2 Hausübungen in den nächsten 3 Tagen. Morgen in Deutsch:
> Schularbeit unterschrieben mitbringen. … Am Donnerstag in Angewandte Mathematik: Beispiel 4.12 bis 4.15.
> Am Freitag hast du eine Prüfung in Angewandte Mathematik. Außerdem ist 1 Hausübung überfällig, in Deutsch.“

Abgesagte Stunden werden übersprungen, parallele Gruppen (zwei Lehrer / zwei Räume) zusammengefasst, und
Fachkürzel aus der Hausübungsliste („D“, „AM“) werden automatisch zu „Deutsch“, „Angewandte Mathematik“.
Aus „S. 54“ wird „Seite 54“, aus „SA“ „Schularbeit“, aus „Bsp“ „Beispiel“.

## Installation – ein Download

Untis Benachrichtigungen steckt im Add-on **WhatsApp (TTS Calls + Untis)**. Es gibt nichts extra zu installieren:

1. *Einstellungen → Apps → App-Store → ⋮ → Repositories* → `https://github.com/mbosssdev/ha-whatsapp-tts` hinzufügen.
2. **WhatsApp (TTS Calls + Untis)** installieren, WhatsApp koppeln, in den Optionen `voice_calls.calling_account`
   (z. B. `default`) und `voice_calls.tts_engine` (z. B. `tts.piper`) setzen, starten.
3. Das Add-on legt die Integration nach `/config/custom_components/untis_notify` und zeigt einen Hinweis:
   **Home Assistant einmal neu starten**.
4. Danach erscheint *Untis Benachrichtigungen* unter *Einstellungen → Geräte & Dienste* bei **Entdeckt** → *Hinzufügen*.
   (Für weitere Kinder: *Integration hinzufügen → Untis Benachrichtigungen*.)
5. Jede Nummer, die angerufen werden soll, im Add-on-Web-UI unter **Anrufe → Erlaubte Rufnummern → Ausgehend** eintragen.

Updates kommen mit dem Add-on: nach einem Add-on-Update installiert es die neue Integration-Version und bittet um einen Neustart.
Wer das nicht will, schaltet in den Add-on-Optionen `untis_integration` aus.

Die Integration spricht direkt mit dem Add-on – die separate WhatsApp-Integration wird **nicht** gebraucht
(sie stört aber auch nicht und wird als Ersatzweg genutzt, falls das Add-on nicht gefunden wird).

### Was sonst gebraucht wird

- Eine WebUntis-Integration mit **Stundenplan-Kalender**, z. B.
  [WebUntis (QR-Login)](https://github.com/NiklasM-foss/ha-webuntis-qr) oder
  [Untis](https://github.com/JonasJoKuJonas/homeassistant-WebUntis).
- Für Hausübungen: der Sensor *Hausübungsliste* der Untis-Integration (Attribut `homeworks`) **oder** ein Hausübungs-Kalender.
- Für Prüfungen (optional): ein Prüfungs-Kalender, z. B. *… Prüfungen* der Untis-Integration.
- Für Nachrichten (optional): Telegram-Bot, WhatsApp (über dieses Add-on) oder ein `notify`-Dienst.

## Einstellungen

### Hauptmenü (Eintrag → *Konfigurieren*)

**Quellen & Kanal** – Stundenplan-, Hausübungs- und Prüfungsquelle; Nachrichten über Telegram (Bot und Chat-IDs wählbar),
WhatsApp (Nummer oder Gruppe), Notify oder gar nicht.

**Erinnerungen an Stunden**

| Einstellung | Bedeutung |
|---|---|
| Vor Stundenbeginn melden, Minuten | z. B. 5 Minuten vorher |
| … nur vor der ersten Stunde | nur morgens eine Erinnerung |
| … nur wenn sich der Raum ändert | keine Erinnerung, wenn man ohnehin im selben Raum bleibt |
| Halbzeit melden | |
| Vor Stundenende melden, Minuten, … nur letzte Stunde | inkl. „danach: …“ |
| Wochentage, nur ab/bis Uhrzeit | z. B. nicht am Wochenende, nicht vor 7 Uhr |
| Fächer ignorieren | Kürzel oder Name, z. B. `BSPK` |
| Eigene Texte | Jinja-Vorlagen für Titel und Text jeder Erinnerung (siehe unten) |

**Stundenplan-Änderungen** – an/aus, wie viele Tage im Voraus beobachtet werden, Ruhezeit
(Änderungen werden gesammelt und am Ende der Ruhezeit geschickt).

### Abläufe (Eintrag → ⋮ → *Ablauf hinzufügen*)

Ein Ablauf ist ein Anruf und/oder eine Nachricht. Es gibt beliebig viele, jeder mit eigenem Gerät,
einem **Aktiv**-Schalter (z. B. in den Ferien aus), einem **Jetzt ausführen**-Button und den Sensoren
**Nächste Ausführung** und **Letztes Ergebnis**.

| Bereich | Einstellung | Möglichkeiten |
|---|---|---|
| | Was | Anruf · nur Nachricht · Anruf und Nachricht |
| | Nummern | mehrere, werden nacheinander angerufen |
| **Wann** | Zeitpunkt | nach Schulschluss · feste Uhrzeit · vor/nach Schulbeginn · nach Ende von Stunde Nr. · vor/nach Beginn von Stunde Nr. |
| | Versatz | Minuten, negativ = vorher (z. B. −30 = halbe Stunde vor Schulbeginn) |
| | Wochentage | beliebig |
| | Nur an … | allen Tagen · Schultagen · schulfreien Tagen · Tagen, wenn morgen Schule ist |
| | Uhrzeit an Tagen ohne Schule | z. B. 18:00, wenn der Zeitpunkt sonst schulbezogen ist |
| | Frühestens / spätestens | der Zeitpunkt wird in dieses Fenster geschoben |
| **Inhalt** | Blöcke (Reihenfolge wählbar) | Hausübungen · Prüfungen · Überfällige · Stundenplan (heute oder nächster Schultag) · Änderungen der letzten 24 h |
| | Tage | Hausübungen der nächsten *n* Tage, Prüfungen der nächsten *n* Tage |
| | Nur diese Fächer | z. B. nur Mathematik |
| | Begrüßung, Schluss-Satz | frei |
| | Auslassen, wenn nichts zu sagen | kein Anruf, wenn es nichts gibt |
| | Eigener Text | Jinja-Vorlage ersetzt den ganzen Text |
| **Anruf** | WhatsApp-Konto, maximale Länge | bis 1000 Zeichen; was nicht passt, kommt als Nachricht |
| | Wiederholen, wenn nicht abgehoben | Anzahl und Abstand in Minuten |
| | Zusätzlich als Nachricht / Nachricht, wenn niemand abhebt | |

Beispiele:

- **Heimweg:** nach Schulschluss +10 min, Schultage, Hausübungen 3 Tage + Prüfungen + Überfällige, 2× wiederholen.
- **Abends:** feste Uhrzeit 19:00, So–Do, „wenn morgen Schule ist“, Stundenplan nächster Schultag + Prüfungen.
- **Morgens:** 30 min vor Schulbeginn, nur Nachricht, Stundenplan heute + Änderungen.
- **Sonntag:** feste Uhrzeit 18:00, nur Sonntag, Hausübungen 7 Tage, nur Nachricht.

### Eigene Texte (Vorlagen)

Erinnerungen – Variablen: `subject`, `short`, `room`, `teacher`, `rooms`, `start`, `end`, `minutes`, `minutes_left`,
`lessons_after`, `school_end`, `is_first`, `is_last`, `room_changed`, `next_subject`, `next_rooms`, `next_start`,
`default_title`, `default_message`.

```jinja
{{ subject }} um {{ start }} in {{ room }}{% if room_changed %} – Raumwechsel!{% endif %}
```

Abläufe – Variablen: `default` (der normale Text), `default_message`, `homework` (Liste mit `day`, `subject`, `text`, `spoken`, `due`),
`overdue`, `exams` (`day`, `subject`, `text`, `date`), `plan` (`count`, `start`, `end`, `first_subject`, `first_room`, `subjects`),
`changes`, `today`, `weekday`, `name`.

```jinja
Servus! {% for h in homework %}{{ h.day }} {{ h.subject }}: {{ h.spoken }} {% endfor %}Bis später!
```

## Dienste

```yaml
action: untis_notify.run            # Ablauf sofort ausführen
data:
  schedule: Hausübungen am Heimweg
  to: ["+436641234567"]             # optional, andere Nummern
  wait: true                        # optional: warten und Ergebnis zurückgeben

action: untis_notify.call           # beliebigen Text vorlesen lassen
data:
  to: "+436641234567"
  message: "Vergiss den Turnbeutel nicht!"   # leer = Hausübungs-Übersicht
```

`untis_notify.send_overview` schickt Hausübungen, Prüfungen und Überfälliges als Nachricht, `untis_notify.refresh` liest alles neu.
Nach jedem Ablauf wird das Ereignis `untis_notify_run` (mit `schedule`, `status`, `answered`, `speech`) ausgelöst.

## Umstieg von eigenen Automationen

Wer bisher eigene Automationen wie „Untis – Stunde in 5 Minuten“, „Halbzeit der Stunde“, „5 Minuten vor Stundenende“
oder „Stundenplan geändert“ nutzt: nach dem Einrichten deaktivieren, sonst kommt jede Nachricht doppelt.

## Lizenz

MIT
