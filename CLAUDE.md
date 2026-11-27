# Arbeitsregeln für Claude in diesem Projekt

Projekt: KI-Plattform für Hausverwaltungen (siehe README.md, FAHRPLAN.md). Start 24.11.2026, Version 1 bis ca. 24.03.2027.

## Wer was entscheidet
- Der Nutzer ist Hausverwalter und Fachexperte, kein Entwickler.
- **Technik entscheidet Claude selbst** (Architektur, Stack, Bibliotheken, Hosting) und trägt die Entscheidung mit kurzer Begründung in ENTSCHEIDUNGEN.md ein. Technik nicht zur Abstimmung stellen.
- **Fachfragen** (Abläufe, WEG/Miete, Abrechnungen, Praxis) als nummerierte Ja/Nein-Fragen stellen, sodass „1 J, 2 N …“ als Antwort reicht. Offene und beantwortete Fragen stehen in FRAGEN.md.
- Schwerpunkt: zuerst Optik und Bedienbarkeit, die Plattform soll sichtbar Gestalt annehmen.
- Sprache: Deutsch, einfache Worte, keine Fachbegriffe ohne Erklärung.

## Rechner und Ablauf
- **Dieser PC (Firmen-Windows-Server)** läuft dauerhaft und ist die Werkstatt: Die Claude-App bleibt offen, alle Sitzungen laufen hier. Der Laptop daheim entfällt (Beschluss 27.11.2026).
- **iPad (Claude-App)** ist der Leitstand: Aufträge, Antworten auf Fragen, Freigaben, alles per Remote Control.
- **Node.js ist auf diesem PC per Firmenrichtlinie gesperrt.** Die Richtlinie wird nicht umgangen. Bauen und Testen der echten Plattform laufen in GitHub Actions und in Claude-Cloud-Sitzungen (freigegeben 27.11.2026, nur Code und Beispieldaten). Auf diesem PC: Planung, Unterlagen, Prototyp (reines HTML, Tests mit Edge ohne Fenster), Prüfen der Ergebnisse.
- Dieses GitHub-Repository ist die einzige gültige Ablage. Vor dem Arbeiten `git pull`, nach jedem abgeschlossenen Schritt committen und pushen, damit beide Rechner denselben Stand haben.
- Größere, unabhängige Aufgaben jeweils in einer eigenen Sitzung auf einem eigenen Zweig.
- Ablauf, Konnektoren und Tagesrhythmus stehen in WORKFLOW.md: Auftrag als Issue, Pull Request je Auftrag mit Beschreibung in einfachen Worten und Vorher/Nachher-Bildern, nie direkt in main.

## Daten
- **Nur Beispieldaten.** Keine echten Mieter-, Eigentümer- oder Domus-Daten in dieses Repository und nicht auf den Laptop daheim, bis Datenschutz und AVV mit dem KI-Anbieter geklärt sind.
- Keine Passwörter, Schlüssel oder Zugangsdaten committen (.env bleibt lokal).

## Prototyp
- Klickbarer Prototyp: prototyp/arbeitsplatz.html, veröffentlicht unter https://claude.ai/artifact/P45PNeSENyfrDKiFEtBpiA
