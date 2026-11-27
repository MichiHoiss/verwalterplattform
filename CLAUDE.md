# Arbeitsregeln für Claude in diesem Projekt

Projekt: KI-Plattform für Hausverwaltungen (siehe README.md, FAHRPLAN.md). Start 24.11.2026, Version 1 bis ca. 24.03.2027.

## Wer was entscheidet
- Der Nutzer ist Hausverwalter und Fachexperte, kein Entwickler.
- **Technik entscheidet Claude selbst** (Architektur, Stack, Bibliotheken, Hosting) und trägt die Entscheidung mit kurzer Begründung in ENTSCHEIDUNGEN.md ein. Technik nicht zur Abstimmung stellen.
- **Fachfragen** (Abläufe, WEG/Miete, Abrechnungen, Praxis) als nummerierte Ja/Nein-Fragen stellen, sodass „1 J, 2 N …“ als Antwort reicht. Offene und beantwortete Fragen stehen in FRAGEN.md.
- Schwerpunkt: zuerst Optik und Bedienbarkeit, die Plattform soll sichtbar Gestalt annehmen.
- Sprache: Deutsch, einfache Worte, keine Fachbegriffe ohne Erklärung.

## Rechner und Ablauf
- **Laptop daheim** läuft dauerhaft und ist die Werkstatt: dort werden Sitzungen ausgeführt, gebaut und getestet (Node.js verfügbar).
- **Rechner auf Arbeit** steuert per Remote Control und darf ebenfalls am Projekt arbeiten. Dort ist Node.js per Firmenrichtlinie gesperrt. Die Richtlinie wird nicht umgangen.
- Dieses GitHub-Repository ist die einzige gültige Ablage. Vor dem Arbeiten `git pull`, nach jedem abgeschlossenen Schritt committen und pushen, damit beide Rechner denselben Stand haben.
- Größere, unabhängige Aufgaben jeweils in einer eigenen Sitzung auf einem eigenen Zweig.
- Ablauf, Konnektoren und Tagesrhythmus stehen in WORKFLOW.md: Auftrag als Issue, Pull Request je Auftrag mit Beschreibung in einfachen Worten und Vorher/Nachher-Bildern, nie direkt in main.

## Daten
- **Nur Beispieldaten.** Keine echten Mieter-, Eigentümer- oder Domus-Daten in dieses Repository und nicht auf den Laptop daheim, bis Datenschutz und AVV mit dem KI-Anbieter geklärt sind.
- Keine Passwörter, Schlüssel oder Zugangsdaten committen (.env bleibt lokal).

## Prototyp
- Klickbarer Prototyp: prototyp/arbeitsplatz.html, veröffentlicht unter https://claude.ai/artifact/P45PNeSENyfrDKiFEtBpiA
