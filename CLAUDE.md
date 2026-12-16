# Lernecke – Regeln für dieses Repo

Dieses Repo sammelt alle Lern-Apps der Kinder (Klassenarbeiten, Vokabeln, Übungen) an einem Ort.
Die Seite wird statisch gehostet; die Startseite ist `index.html`.

## Neue Lern-App anlegen
1. Ordner anlegen: `<fach>-<thema>-<jjjj-mm>/` in Kleinbuchstaben, ohne Umlaute
   (z. B. `mathe-bruchrechnen-2027-01/`, `englisch-unit3-vokabeln-2027-02/`).
2. Darin genau eine `index.html`, komplett eigenständig (HTML, CSS, JS in einer Datei).
   Für ein Quiz: `vorlage/index.html` kopieren und nur den Block `INHALT` (TITEL, FRAGEN) ändern.
3. In `index.html` (Startseite) oben in der Liste `APPS` einen Eintrag ergänzen (neueste zuerst):
   `{ kind, titel, fach, pfad: "<ordner>/", datum: "JJJJ-MM-TT", emoji, beschreibung }`.
   `kind` ist `elias`, `mia` oder `alle` (bestimmt, unter welchem Kind die Kachel erscheint).
   `titel` ist der Text auf der Kachel, z. B. „Mathetest am 17.12.2026“.
4. Ältere Arbeiten nicht löschen, sondern `archiv: true` setzen. Auf der Startseite gibt es pro Kind (nicht bei „Für alle“) einen einklappbaren „Archiv“-Bereich; mit dem 📦-Knopf auf der Kachel legt man eine Arbeit auf dem jeweiligen Gerät selbst ins Archiv (↩️ holt sie zurück).
5. Committen und auf `main` pushen – danach ist die App automatisch online.

## Anforderungen an jede App
- Muss auf dem iPhone in Safari gut laufen: mobile first, große Buttons (mind. 44 px), kein Hover nötig.
- Keine Build-Tools, kein Framework. Externe Bibliotheken nur von cdnjs.cloudflare.com oder cdn.jsdelivr.net.
- Oben ein Link `‹ Lernecke` zurück auf `../`.
- Sprache: Deutsch, kindgerecht, motivierend. Fehler erklären, nicht nur „falsch“ anzeigen.
- `localStorage` nur in try/catch verwenden.

## Datenschutz (Repo ist öffentlich!)
- Nur Vornamen (Elias, Mia) auf der Startseite; keine vollen Namen der Kinder, keine Schule, keine Klasse mit Ort, keine Fotos von Personen.
- Keine eingescannten Arbeitsblätter oder Schulbuchseiten 1:1 übernehmen – Aufgaben selbst formulieren.

## Bestenlisten (online)
Die fünf Spiele speichern Bestenlisten online in Supabase (Projekt „Ausgaben Tool“ (nicht helaunow.de), Tabelle `lernecke_scores`, RLS: nur lesen + eintragen, Punkte-Obergrenzen pro Spiel per Check-Constraint). Im Repo steht nur der öffentliche „publishable“ Key – der ist dafür gedacht. Keine Service-/Secret-Keys ins Repo! Lokal wird nichts gespeichert.
