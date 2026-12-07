# FlexiPlan 🏋️

**Minimalistischer, lokaler Workout-Begleiter und digitales Trainingstagebuch.**

FlexiPlan führt dich interaktiv durch dein Training – Satz für Satz, mit Belastungs- und Pausen-Timern, Live-Anpassung von Gewicht und Wiederholungen sowie automatischer Trainingshistorie. Alles bleibt **lokal auf deinem Gerät**: keine Cloud, kein Konto, kein Tracking. Ins Internet geht die App nur, wenn du selbst auf „Beispiel-Workout laden“ tippst – dann holt sie die Vorlagen aus diesem Repository.

Trainingspläne sind einfache **JSON-Dateien** – du kannst sie aus den [fertigen Vorlagen](workouts/) kopieren, von deinem Coach bekommen oder dir von einer KI (ChatGPT, Claude, Gemini …) maßschneidern lassen. Wie das geht, steht [unten](#eigene-workouts-erstellen-auch-per-ki).

## Features

- **Plan-Bibliothek:** mehrere Trainingspläne speichern, direkt auf dem Startbildschirm wechseln, löschen oder als JSON wieder herauskopieren – inklusive aufklappbarer Übungs-Vorschau
- **Hybrid-Import:** JSON-Datei auswählen *oder* direkt aus der Zwischenablage einfügen – mit Schema-Validierung und klarem Fehlerprotokoll
- **Interaktiver Workout-Modus:** sequentielles Abarbeiten von Übung zu Übung, Satz zu Satz – das Display bleibt dabei wach (Wake-Lock), und ein unterbrochenes Workout (Anruf, App-Neustart) lässt sich nahtlos fortsetzen
- **Sprachansagen & Audio-Countdown:** jede Übung wird angesagt („Nächste Übung: Kniebeugen, 3 Sätze à 15 Wiederholungen"), Signalton und Vibration in den letzten 3 Timer-Sekunden – gemeinsam stummschaltbar
- **Duale Timer:** Belastungs-Timer für Zeit-Übungen (vorzeitig beendbar; nach Ablauf zählt eine Referenzuhr weiter, falls du länger durchhältst) und Rest-Timer mit „+30 Sek." und „Pause überspringen"
- **Live-Tracking mit Progression:** Startwerte kommen automatisch von deiner zuletzt geschafften Leistung („Zuletzt: 12 × 5 kg"), anpassbar über große ±-Tasten; reine Eigengewichts-Übungen (`bodyweight: true`) kommen ganz ohne Gewichtseingabe aus
- **Satz überspringen** mit Sicherheitsabfrage, in der Historie als `skipped` markiert
- **Summary, Historie & Fortschritt:** Gesamtzeit, Sätze, Wiederholungen, bewegtes Volumen – plus eine Fortschritts-Ansicht mit Bestwert-Kacheln, Verlaufs-Sparkline pro Übung und einer Trainings-Heatmap samt Wochen-Streak; Fehleingaben lassen sich per Wischgeste löschen
- **Backup:** die gesamte Historie als `flexiplan_backup.json` exportieren und auf jedem Gerät verlustfrei wieder importieren
- **Dark-Mode-first**, große Schriften, „Hands-sweaty-optimierte" Touch-Zonen

## Fertige Workout-Vorlagen

Einfach Datei öffnen, Inhalt kopieren und in der App unter **Trainingsplan importieren → JSON einfügen** einsetzen (oder die Datei aufs Handy laden und per Datei-Import wählen):

| Vorlage | Fokus | Equipment |
|---|---|---|
| [Ganzkörper für Einsteiger](workouts/ganzkoerper_anfaenger.json) | Ganzer Körper, Grundlagen | keins |
| [Push-Tag](workouts/push_kurzhanteln.json) | Brust, Schultern, Trizeps | Kurzhanteln |
| [Pull-Tag](workouts/pull_klimmzugstange.json) | Rücken, Bizeps | Klimmzugstange, Kurzhantel |
| [Bein-Tag](workouts/beine_po_kurzhanteln.json) | Beine, Gesäß | Kurzhanteln |
| [HIIT-Zirkel ~20 min](workouts/hiit_zirkel_20min.json) | Ausdauer, Fettverbrennung | keins |
| [Mobility-Abendroutine](workouts/mobility_abendroutine.json) | Beweglichkeit, Cooldown | keins |
| [V-Cut Core Finisher](workouts/v_cut.json) | Unterer Bauch, schräge Bauchmuskeln | Klimmzugstange |
| [Ganzkörper Heimtraining](beispiel_trainingsplan.json) | Kompaktes Minimalbeispiel | keins |

Alle Vorlagen werden per Test ([test/workout_templates_test.dart](test/workout_templates_test.dart)) automatisch gegen das Schema validiert.

## JSON-Format (Import-Schema)

Ein Trainingsplan ist ein JSON-Objekt mit folgender Struktur:

```json
{
  "workout_title": "Ganzkörper Heimtraining",
  "version": "1.0",
  "description": "Effektives Training ohne schwere Geräte.",
  "exercises": [
    {
      "id": 1,
      "name": "Liegestütze",
      "description": "Achte auf eine gerade Plankenposition, Ellbogen nah am Körper führen.",
      "type": "reps",
      "sets": 3,
      "reps": 12,
      "bodyweight": true,
      "rest_duration_seconds": 60
    },
    {
      "id": 2,
      "name": "Kurzhantel-Rudern",
      "description": "Rücken gerade, Hantel zur Hüfte ziehen, Schulterblatt nach hinten-unten.",
      "type": "reps",
      "sets": 3,
      "reps": 10,
      "weight_kg": 12.5,
      "rest_duration_seconds": 60
    },
    {
      "id": 3,
      "name": "Plank (Unterarmstütz)",
      "description": "Bauch und Gesäß maximal anspannen. Kein Hohlkreuz bilden.",
      "type": "time",
      "sets": 2,
      "duration_seconds": 45,
      "rest_duration_seconds": 45
    }
  ]
}
```

### Felddefinitionen

| Feld | Typ | Pflicht | Beschreibung |
|---|---|---|---|
| `workout_title` | String | ✅ | Name des Gesamt-Workouts |
| `version` | String | – | Schema-Version, aktuell `"1.0"` |
| `description` | String | – | Kurzbeschreibung des Workouts |
| `exercises` | Array | ✅ | Liste der Übungen (mindestens eine) |
| `id` | Integer | ✅ | Laufende Nummer der Übung |
| `name` | String | ✅ | Name der Übung |
| `description` | String | – | Ausführungshinweise / Form-Cues. **Kurz (aber so ausführlich wie nötig), präzise und eindeutig** – sie wird während des Trainings auf dem Workout-Screen angezeigt und muss die korrekte Ausführung ohne Rückfragen klarmachen |
| `type` | String | ✅ | `"reps"` (wiederholungsbasiert) oder `"time"` (zeitbasiert) |
| `sets` | Integer ≥ 1 | ✅ | Anzahl der Sätze |
| `reps` | Integer ≥ 1 | bei `"reps"` | Ziel-Wiederholungen pro Satz |
| `weight_kg` | Zahl ≥ 0 | – | Gewicht in kg, nur bei `"reps"` |
| `bodyweight` | Boolean | – | `true` = reine Eigengewichts-Übung (z. B. Liegestütze): Die App blendet die Gewichtseingabe komplett aus. Fehlt das Feld, verhält sich alles wie bisher |
| `duration_seconds` | Integer ≥ 1 | bei `"time"` | Belastungsdauer pro Satz in Sekunden |
| `rest_duration_seconds` | Integer ≥ 0 | ✅ | Pause nach jedem Satz in Sekunden |

Die App validiert beim Import jedes Feld und zeigt bei Verstößen ein vollständiges Fehlerprotokoll an.

## Eigene Workouts erstellen (auch per KI)

Du kannst Pläne von Hand schreiben, von deinem Coach im obigen Format bekommen – oder dir von einer beliebigen KI generieren lassen.

Kopiere den kompletten folgenden Prompt in ChatGPT, Claude, Gemini oder ein anderes KI-Tool und ersetze unten nur den Abschnitt **Meine Wünsche**:

```text
Erstelle mir einen Trainingsplan als valides JSON für FlexiPlan.

Antworte ausschließlich mit dem JSON-Objekt:
- kein Markdown-Codeblock
- keine Kommentare
- keine Erklärung vor oder nach dem JSON
- keine zusätzlichen Felder

Nutze genau diese Struktur. Das Beispiel zeigt nur die erlaubten Felder;
ersetze alle Inhalte durch einen passenden Trainingsplan für meine Wünsche:

Beispiel für die Struktur:
{
  "workout_title": "Ganzkörper Heimtraining",
  "version": "1.0",
  "description": "Kurzes Ganzkörpertraining ohne Geräte.",
  "exercises": [
    {
      "id": 1,
      "name": "Liegestütze",
      "description": "Hände unter den Schultern, Körper gerade halten, Brust kontrolliert Richtung Boden senken und wieder hochdrücken.",
      "type": "reps",
      "sets": 3,
      "reps": 12,
      "bodyweight": true,
      "rest_duration_seconds": 60
    },
    {
      "id": 2,
      "name": "Plank",
      "description": "Unterarme am Boden, Bauch und Gesäß anspannen, Körper von Kopf bis Ferse in einer geraden Linie halten.",
      "type": "time",
      "sets": 3,
      "duration_seconds": 45,
      "rest_duration_seconds": 60
    }
  ]
}

Regeln:
- "exercises" muss mindestens eine Übung enthalten.
- "id" ist eine fortlaufende Ganzzahl ab 1.
- "type" ist entweder "reps" oder "time".
- Bei "type": "reps" ist "reps" Pflicht.
- Bei "type": "reps" und Zusatzgewicht nutze "weight_kg" als Zahl in kg.
- Bei reinen Eigengewichts-Übungen nutze "bodyweight": true und lasse
  "weight_kg" weg.
- Bei "type": "time" ist "duration_seconds" Pflicht; lasse "reps",
  "weight_kg" und "bodyweight" weg.
- "sets", "reps" und "duration_seconds" müssen Ganzzahlen >= 1 sein.
- "rest_duration_seconds" ist bei jeder Übung Pflicht und eine Ganzzahl >= 0.
- Die "description" wird während des Trainings angezeigt: Schreibe sie kurz
  (aber so ausführlich wie nötig), präzise und eindeutig auf Deutsch – die
  wichtigsten Technik-Hinweise, sodass die Übung nicht verwechselt und
  korrekt ausgeführt werden kann. Keine Füllwörter, keine Motivationsfloskeln.

Meine Wünsche: [z. B. 3er-Split für Muskelaufbau, 45 Minuten pro Einheit,
vorhandenes Equipment: Kurzhanteln bis 20 kg und eine Klimmzugstange,
Trainingserfahrung: 1 Jahr]
```

Die Antwort der KI kopierst du in der App unter **Trainingsplan importieren → JSON einfügen (Copy-Paste)** ein – fertig.

## Entwicklung

Flutter-App (Dart), Zielplattformen Android und Windows. Benötigt Flutter ≥ 3.29.

FlexiPlan wurde von einem menschlichen Entwickler konzipiert und verantwortet; Coding Agents wurden unterstützend für Implementierung, Tests und Dokumentation eingesetzt.

```bash
flutter pub get
flutter analyze
flutter test                                          # Unit-/Widget-Tests + Vorlagen-Validierung
flutter test integration_test/app_test.dart -d <device>  # E2E auf Emulator/Gerät
flutter run
```

Die Unit-, Widget- und Vorlagen-Tests laufen lokal ohne Emulator. Der Integrationstest benötigt ein verbundenes Android-Gerät oder einen Emulator.

## Datenschutz

FlexiPlan erhebt keinerlei Daten. Die Internet-Berechtigung dient ausschließlich dem manuell ausgelösten Abruf der Beispiel-Workouts von GitHub – Details in der [Datenschutzerklärung](PRIVACY.md).

## Lizenz

[MIT](LICENSE) – nutze, verändere und teile FlexiPlan frei.
