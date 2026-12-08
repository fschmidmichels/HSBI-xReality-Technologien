# HSBI-xReality-Technologien
Kursunterlagen zur Veranstaltung "xReality Technologien" an der HSBI, Campus Gütersloh.

Der Kurs „xReality Technologien“ vermittelt technische und gestalterische Grundlagen für die Entwicklung interaktiver XR-Anwendungen mit Unity und der Meta Quest 3. Im Mittelpunkt steht das Zusammenspiel von räumlicher Interaktion, Immersion und Nutzbarkeit: Wie lassen sich virtuelle Objekte intuitiv bedienen, wie unterstützt Feedback das Erleben und was macht eine XR-Anwendung verständlich und komfortabel?

Als gemeinsames Lernprojekt entsteht schrittweise ein kleines VR-Bowling. Dabei beschäftigen sich die Studierenden mit Tracking und räumlichem Maßstab, Greifen und Werfen, Physiksimulation sowie der Steuerung des Spielablaufs. Räumliche Benutzeroberflächen, Audio und Haptik ergänzen die Anwendung. Tests im Headset helfen, Interaktionen zu beurteilen und Komfort sowie technische Performance gezielt zu verbessern.

Der Kurs folgt dem Prinzip **Erleben, Verstehen, Bauen und Testen** und verbindet praktische Entwicklungsaufgaben mit der Reflexion technischer und gestalterischer Entscheidungen. Die erworbenen Grundlagen werden in einer individuellen Aufgabe und einem eigenen XR-Gruppenprojekt vertieft – von der Idee über den Prototyp bis zur Evaluation und Dokumentation. Das begleitende Skript dient als Hintergrundinformation und Nachschlagewerk.

## Vorbereitung auf den Kurs

Vor Beginn des Semesters richten Sie Unity Hub, Unity Engine und eine IDE ein und machen sich mit den Grundlagen vertraut (Projekt anlegen, 3D-Objekte platzieren, erstes Skript): [Vorbereitung Unity Engine XRT](Vorbereitung%20auf%20den%20Kurs/Vorbereitung%20Unity%20Engine%20XRT.md)

## Wochenübersicht

| Woche | Inhalt | Ergebnisse | Musterlösung |
|---|---|---|---|
| [Woche 1](Woche_1/Woche_1.md) | XR erleben: Sicherheit, Headset-Einrichtung, Apps an Stationen erproben, Gestaltungskriterien ableiten | [Ergebnisse Woche 1](Woche_1/Woche_1_Ergebnisse.md) | – |
| [Woche 2](Woche_2/Woche_2.md) | Unity-Projekt mit Meta XR SDK einrichten, Camera Rig, erste Grab Interaction, Link-Vorschau und APK-Build | [Ergebnisse Woche 2](Woche_2/Woche_2_Ergebnisse.md) | [Stand Woche 2](https://github.com/fschmidmichels/HSBI-xReality-Technologien-Unity/tree/526715dd812e778e9ce1c33612df05f85e2b8d76) |
| [Woche 3](Woche_3/Woche_3.md) | Kugel greifen und werfen, Bowlingbahn bauen, Physik und Reibung, Fehlerfälle testen | – | [Stand Woche 3](https://github.com/fschmidmichels/HSBI-xReality-Technologien-Unity/tree/ec10499b46b50268b93a7489409c16e46f43db90) |
| [Woche 4](Woche_4/Woche_4.md) | Aufgabe aus Woche 3 besprechen (Punktezählung, Rückholung), Unity mit KI: Copilot, Unity- und Meta-MCP-Server, Szene mit KI gestalten | – | [Stand Woche 4](https://github.com/fschmidmichels/HSBI-xReality-Technologien-Unity/tree/1966ca31a9d72a2fdf9f1781643a9e24cea52046) |
| [Woche 5](Woche_5/Woche_5.md) | KI-Szenen vorstellen, Feedback-Inventur, räumliches Audio für Pins und Kugel, Haptik beim Greifen, räumliches UI mit Poke-Neustart, A/B-Vergleich | [Ergebnisse Woche 5](Woche_5/Woche_5_Ergebnisse.md) | [Stand Woche 5](https://github.com/fschmidmichels/HSBI-xReality-Technologien-Unity/tree/168fb3aafeb2017e3ef6ab08a7e79ec99b186d7e) |
| [Woche 6](Woche_6/Woche_6.md) | Animiertes Neuaufstellen der Pins und Rückholen der Kugel mit kinematischen Rigidbodies, Performance auf der Quest 3 messen und optimieren, Bowling als MR-Variante mit Passthrough | – | – |
| [Woche 7](Woche_7/Woche_7.md) | Rückblick MR-Bowling, formativen Nutzertest vorbereiten, gegenseitige Tests mit lautem Denken und Beobachtungsprotokoll, Befunde priorisieren, Projektstand und Umfangsabstimmung im Gruppenprojekt | [Ergebnisse Woche 7](Woche_7/Woche_7_Ergebnisse.md) | – |
| [Woche 8](Woche_8/Woche_8.md) | Betreute Projektarbeit: spielbarer Kern, technisches Risiko prüfen, Testbuild auf der Quest 3, Projektakte fortschreiben | – | – |
| [Woche 9](Woche_9/Woche_9.md) | Betreute Projektarbeit: Stabilisieren, Nutzertest-Befunde umsetzen, Performance und Komfort prüfen, Dokumentation und Beitragsnachweis, Präsentation vorbereiten | – | – |
| [Woche 10](Woche_10/Woche_10.md) | Inoffizielle, unbenotete Projektpräsentation: Projekte vorstellen, gegenseitig im Headset ausprobieren, Feedback für die Endphase | – | – |

## Musterlösung

Die Musterlösung zum VR-Bowling steht als Unity-Projekt auf GitHub bereit: [HSBI-xReality-Technologien-Unity](https://github.com/fschmidmichels/HSBI-xReality-Technologien-Unity). Sie wächst mit dem Kurs mit und zeigt jeweils den Stand nach der letzten Woche – von der Grab Interaction über Physik, Punktezählung und Kugelrückholung bis zu Audio, Haptik und Neustart. Das Projekt nutzt Unity 6.3 (URP) mit dem Meta XR SDK und OpenXR; Hinweise zum Öffnen, Bauen und Installieren auf der Quest sowie zu Quellen und Lizenzen der verwendeten Assets stehen in der README des Repositorys.

Die Musterlösung dient zum Vergleichen und Nachschlagen, wenn Sie nicht weiterkommen oder eine Woche verpasst haben. Versuchen Sie die Aufgaben zuerst selbst zu lösen – der Lerneffekt entsteht beim eigenen Bauen und Testen.

## Prüfung

Die Kombinationsprüfung besteht aus zwei Teilen: einer individuellen interaktiven XR-Sortierstation (30 Punkte) und einer eigenständigen XR-Erfahrung als Gruppenprojekt (70 Punkte). Aufgaben, Abgaben und Bewertungskriterien: [Prüfungsaufgaben](Pruefung/Pruefungsaufgaben.md)

© 2026 Fabian Schmid-Michels. Soweit nicht anders angegeben, stehen diese Kursmaterialien unter der Lizenz Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0): https://creativecommons.org/licenses/by-sa/4.0/deed.de
