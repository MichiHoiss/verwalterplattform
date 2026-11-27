# Arbeitsweise: Wie die Plattform entsteht

Stand 27.11.2026. Ziel: Du sagst, was du willst. Claude baut es auf diesem PC (Werkstatt) und in der Cloud. Du siehst das Ergebnis als klickbare Vorschau mit Bildern und gibst frei. Alles Technische dazwischen läuft automatisch.

```
Auftrag (Satz im Chat oder GitHub-Issue)
   → Claude baut auf dem PC bzw. in der Cloud, eigener Zweig
   → automatische Prüfungen (Tests, Klicktests, Bildvergleich)
   → Vorschau-Adresse + Vorher/Nachher-Bilder
   → du: „passt“ oder Kommentar
   → Übernahme in den Hauptstand
```

## 1. Leitstand und Werkstatt
- **Dieser PC (Werkstatt):** Firmen-Windows-Server, läuft dauerhaft mit offener Claude-App, führt alle Sitzungen aus, pflegt Unterlagen und Prototyp. Node.js ist hier gesperrt, deshalb laufen Bau und Tests der echten Plattform in GitHub Actions und Claude-Cloud-Sitzungen.
- **Nach einem Neustart** (z. B. Windows-Updates) einmal per Remotedesktop anmelden und die Claude-App öffnen. Remotedesktop immer nur trennen (X), nie abmelden.
- **iPad (Leitstand):** über Remote Control Aufträge geben, Fragen beantworten, Ergebnisse ansehen. Die Claude-App auf dem iPad meldet, wenn etwas fertig ist oder eine Entscheidung braucht.
- Bis zu drei unabhängige Aufträge laufen gleichzeitig, jeder in seiner eigenen Sitzung und auf seinem eigenen Zweig.

## 2. GitHub ist das Rückgrat
- **Auftragsbuch:** Jeder Auftrag und jeder Fehler ist ein GitHub-Issue (Etiketten: `auftrag`, `fehler`, `frage`, `optik`). Nichts geht verloren, alles ist nachvollziehbar.
- **Pull Request je Auftrag:** Er enthält eine Beschreibung in einfachen Worten, was sich für den Nutzer ändert, dazu Vorher/Nachher-Bilder der betroffenen Ansichten.
- **Automatische Prüfungen (GitHub Actions)** bei jedem Pull Request: Typprüfung, Tests, Bau, Klicktests im Browser (Playwright) mit Bildschirmfotos. In den Hauptstand kommt nur, was grün ist.
- **Auto-Fix:** Die Claude-App überwacht offene Pull Requests und behebt fehlgeschlagene Prüfungen und Kommentare selbst.
- **Reserve:** Ist der PC aus, kann Claude über die Claude-GitHub-App in der Cloud weiterarbeiten.

## 3. Vorschau zum Anklicken
- Jeder Pull Request bekommt eine eigene **Test-Adresse** mit Beispieldaten und eigener Datenbank, gehostet in Frankfurt. Du klickst am iPad oder am PC durch, ohne etwas zu installieren.
- Der Hauptstand läuft dauerhaft unter einer festen Test-Adresse. Das ist die „aktuelle Version“, die du jederzeit zeigen kannst.
- Kollegen (z. B. Teamleitungen) testen mit eigener Anmeldung mit. Die Test-Adressen sind deshalb nicht offen im Netz, sondern nur mit Login erreichbar. Rückmeldungen gehen direkt in der Vorschau über einen Knopf „Rückmeldung“ ein und landen als Issue im Auftragsbuch.

## 4. Qualität ohne Mehraufwand für dich
- Nach jeder Änderung wird automatisch formatiert und geprüft (Hooks in Claude Code).
- Vor jedem Pull Request prüft Claude die eigene Änderung auf Fehler (Code-Review).
- Optik-Regeln aus dem Prototyp werden als feste Bausteine gebaut (eine Komponenten-Bibliothek). So sieht jede neue Ansicht automatisch gleich aus.

## 5. Konnektoren
| Wann | Konnektor | Wofür |
|------|-----------|-------|
| Jetzt | **GitHub** (Kommandozeile `gh` und Claude-GitHub-App) | Aufträge, Pull Requests, Prüfungen, Cloud-Reserve |
| Ab Testumgebung (Dezember) | **Render**, Region Frankfurt | Test-Adressen je Pull Request, Datenbank, Protokolle. Claude kann Fehler auf dem Server selbst nachsehen |
| Ab ersten Testnutzern | **Sentry**, EU-Region | Fehler in der Plattform werden automatisch gemeldet. Claude liest sie und schlägt die Behebung vor |
| Später, zusammen mit der IT | **Microsoft 365** | Lesender Zugriff auf Unterlagen und Muster-Mails als Vorlage für Fachfunktionen |
| Bewusst nicht | Linear, Jira, Notion, Asana | GitHub-Issues reichen. Ein Werkzeug weniger heißt weniger Pflege |

Echte Kundendaten bleiben außerhalb all dieser Werkzeuge, bis Datenschutz und AVV geklärt sind. Der Betrieb mit echten Daten läuft später auf deutschem Hosting (T8).

## Rahmen (Antworten vom 27.11.2026)
- Budget für Testumgebung und Werkzeuge: bis ca. 50 € im Monat freigegeben.
- Claude-Abo mit hohem Kontingent (Max) vorhanden, Dauerbetrieb über Nacht ist möglich.
- Kollegen dürfen Vorschauen testen und kommentieren.

## 6. Tagesrhythmus
- **07:00 Morgenbericht** (geplanter Auftrag auf dem PC, kommt aufs iPad): Was ist fertig (mit Vorschau-Links), welche Ja/Nein-Fragen sind offen, was ist für heute geplant.
- **Tagsüber:** Aufträge als kurze Sätze. Fragen kommen gesammelt und nummeriert.
- **Abends die Nachtschicht:** Größere Arbeiten laufen über Nacht, zum Beispiel Tests ausbauen, Umbauten, Domus-Import mit Beispieldateien.
- **Freitag Wochenstand:** Demo-Link, Abgleich mit dem Fahrplan, was nächste Woche kommt.

## 7. Leitplanken
- Nie direkt in den Hauptstand, immer über einen Pull Request.
- Schlüssel und Passwörter nur in `.env` (lokal) oder in GitHub Secrets, nie im Code.
- Berechtigungsmodus „Auto“: Routinearbeit ohne Rückfrage. Löschen, Veröffentlichen und Kosten verursachen fragen nach.
- GitHub ist gleichzeitig die Datensicherung des Codes.
