# Woche 7: Ergebnisse – Nutzbarkeit und Projektstand

**Datum:** 01.12.2026
**Form:** online per Zoom  
**Anwesend:** 7 Personen

## Block 1 – Rückblick MR-Bowling

| Frage | Ergebnis |
|---|---|
| Wie viele haben die MR-Variante umgesetzt? | 1 |
| Platzierung der Bahn (Controller / Raumerkennung) | ? |
| Was hat im eigenen Raum gut funktioniert? | nix |
| Was hat nicht funktioniert (Platzbedarf, Tracking, Raumerkennung)? | alles anscheinend |
| Ungelöste Probleme | viele |

## Block 2 – Evaluation der Lehrveranstaltung

- Evaluation durchgeführt

## Block 3 – Nutzertest vorbereiten

### Gesammelte Testaufgaben

„Spiele einen Wurf und starte anschließend neu.“	
„Finde heraus, wie viele Pins du getroffen hast.“	
„Spiele, bis du denkst, dass eine Runde zu Ende ist."
"Versuche, die Bowlinghalle zu verlassen"
""Soft-Lock" verursachen (also quasi Unbedienbarkeit herbeiführen ohne Absturz)"

## Block 4 – Gegenseitige Tests

### Beobachtungsprotokoll je Test

Für jeden Test wird eine Tabelle angelegt.

#### Bowling A (getestet in Paar 1)

| Nr. | Aufgabe | Beobachtung (was ist passiert?) | Kriterium | Schwere (hoch / mittel / gering) | Idee zur Verbesserung |
|---|---|---|---|---|---|
| 1 | ""Soft-Lock" verursachen (also quasi Unbedienbarkeit herbeiführen ohne Absturz)" | Kugel zw. Reeling und Pumpe einklemmen, Bodenhöhe passte nicht | Bugs/Softwarequalität | mittel | Reset Knopf -> Kugel von überall zurückholen, Collider anpassen |
| 2 | „Spiele, bis du denkst, dass eine Runde zu Ende ist." | zu lange gespielt, zu wenig Feedback, nur Counter der übersehen werden kann | Verständlichkeit | mittel | weiterer Hinweis z.B. akustisch|
| 3 | "Versuche, die Bowlinghalle zu verlassen" | Spieler wurde zurückgesetzt | | kein Problem | |

#### Bowling B (getestet in Paar 1)

| Nr. | Aufgabe | Beobachtung (was ist passiert?) | Kriterium | Schwere (hoch / mittel / gering) | Idee zur Verbesserung |
|---|---|---|---|---|---|
| 1 | „Spiele einen Wurf und starte anschließend neu.“ | funktioniert | | | - |
| 2 | „Finde heraus, wie viele Pins du getroffen hast.“	 | visuelles Feedback, funktioniert | | | - |
| 3 | „Spiele, bis du denkst, dass eine Runde zu Ende ist." | Liste zeigt das an | | | - |

#### Bowling C (getestet in Paar 1)

| Nr. | Aufgabe | Beobachtung (was ist passiert?) | Kriterium | Schwere (hoch / mittel / gering) | Idee zur Verbesserung |
|---|---|---|---|---|---|
| 1 | „Spiele einen Wurf und starte anschließend neu.“ | Neustart Knopf ging nicht | Software-Qualität | schwer | Funktionen testen vor APK-Freigabe |
| 2 | "Versuche, die Bowlinghalle zu verlassen" | Software-Qualität | leicht | | Bereich hinter Pins sperren |
| 3 | "Wechsle den Spiel-Modus | geht nicht ohne Neustart über Quest-Menü | | mittel | Menü oder so zum wechseln einbauen |

## Block 5 – Prüfungsanforderungen, offene Punkte und Teams

### Teams

| Gruppe | Anzahl Personen | Personen | Projektidee vorhanden? |
|---|--|---|---|
| Gruppe 1 | 2 | M,F | Shooting-Range |
| Gruppe 2 | 2 | M,M | Emergency Room |
| Gruppe 3 | 2 | Y,J | 3 Point contest |
| Gruppe 4 | 2 | M,F | Bogenschießen |
