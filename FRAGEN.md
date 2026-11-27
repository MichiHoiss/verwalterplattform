# Ja/Nein-Fragen an den Verwalter

Antwortformat: `1 J, 2 N, 3 J …`

## Runde 1 (24.11.2026): Umfang und Prioritäten

**Was verwaltest du?**
1. WEG-Verwaltung?
2. Mietverwaltung?
3. Sondereigentumsverwaltung (SEV)?
4. Gewerbeobjekte?
5. Mehr als 500 Einheiten insgesamt?

**Größte Zeitfresser – kostet dich das jede Woche viel Zeit?**
6. Zahlungen zuordnen und Rückstände/Mahnungen?
7. E-Mails und Anrufe von Eigentümern/Mietern beantworten?
8. Schäden: Handwerker beauftragen, nachhalten, Rechnungen prüfen?
9. Belege und Rechnungen erfassen/buchen?
10. Abrechnungen (Betriebskosten / Jahresabrechnung)?
11. Eigentümerversammlungen (Einladung, Protokoll, Beschlüsse)?

**Rahmen**
12. Nutzt du heute eine Verwaltersoftware? (Falls ja: welche?)
13. Brauchst du einen Export für den Steuerberater (DATEV)?
14. Soll ein Portal für Eigentümer/Mieter schon in Version 1 kommen?
15. Darf die eigene Verwaltung mit echten Daten Pilotkunde sein?

## Antworten Runde 1 (24.11.2026)
- 1–4: **Ja**, also WEG, Miete, SEV und Gewerbe, alles
- 5: **Ja, mehr als 5.000 Einheiten**
- 6–11: **Ja**, alle genannten Arbeiten sind große Zeitfresser
- 12: **Ja, Domus** (alle Anwendungen)
- 13: DATEV-Export **später**
- 14: **Ja**, Portal für Eigentümer/Mieter in Version 1
- 15: **Ja**, eigene Verwaltung ist Pilotkunde mit echten Daten

**Folgerungen (Claude):**
- Bei über 5.000 Einheiten muss die Plattform von Anfang an auf große Datenmengen ausgelegt sein. Der Import aus Domus ist die wichtigste erste Aufgabe.
- Echte Daten sind personenbezogen. Bevor echte Daten an die KI gehen, braucht es einen Auftragsverarbeitungsvertrag (AVV) mit dem KI-Anbieter. Bis dahin wird mit anonymisierten Testdaten entwickelt.

## Runde 2 (24.11.2026): Reihenfolge, Domus, Umgebung

16. Reihenfolge nach dem Fundament passt? **Posteingang + Vorgänge/Handwerker → Zahlungen/Mahnungen → Belege → Eigentümerversammlung → Abrechnungen**
17. Darf Domus in der Pilotphase parallel weiterlaufen (Buchhaltung und Abrechnungen bleiben dort, bis unsere sicher funktionieren)?
18. Kannst du aus Domus Listen nach Excel/CSV exportieren (Objekte, Einheiten, Eigentümer, Mieter, Konten)?
19. Läuft eure E-Mail über Microsoft 365 / Outlook?
20. Arbeiten mehr als 10 Mitarbeiter in der Verwaltung?
21. Darf ich auf diesem Rechner Entwicklungswerkzeuge installieren (Node.js, Git, PostgreSQL)? Oder muss das eure IT freigeben?
22. Ist dieser Rechner ein Firmenserver/Terminalserver, auf dem auch Kollegen arbeiten?

## Antworten Runde 2 (24.11.2026)
- 16: **Ja**, Reihenfolge bestätigt
- 17: **Ja**, Domus läuft im Pilot parallel
- 18: **Ja**, Excel/CSV-Export aus Domus möglich
- 19: **Ja**, Microsoft 365 / Outlook → Anbindung über Microsoft Graph
- 20: **Ja**, mehr als 10 Mitarbeiter → Rollen und Rechte von Anfang an
- 21: **Ja**, Werkzeuge dürfen installiert werden
- 22: **Nein**, kein geteilter Terminalserver

## Runde 3 (24.11.2026): Datenmodell
23. Gibt es SEV-Einheiten in WEGs, die ihr auch als WEG verwaltet?
24. Mieten Mieter manchmal mehrere Einheiten in einem Vertrag (z. B. Wohnung + Stellplatz)?
25. Gibt es Objekte mit Untergemeinschaften (eigene Kosten/Rücklagen je Gebäude)?
26. Wird die Heizkostenabrechnung extern gemacht (Techem, ista, Brunata, Minol …)?
27. Hat jedes Objekt ein eigenes Bankkonto?
28. Gibt es in eurer Verwaltung mehrere Firmen oder Standorte?
29. Sollen Mitarbeiter nur die Objekte sehen, für die sie zuständig sind?
30. Kannst du mir die Spaltenüberschriften der Domus-Exporte schicken (ohne echte Daten)?

## Bestätigt am 27.11.2026
- Soll-Liste der Pflichtdokumente für die Stammakte (21 Positionen, siehe ENTSCHEIDUNGEN.md T16): **passt**

## Runde 5 (27.11.2026): Posteingang
35. Nutzt ihr als Telefonanlage Yeastar (am Rechner ist der „Linkus“-Client installiert)?
36. Dürfen Telefonate für die Zusammenfassung mitgeschnitten werden (mit Ansage an den Anrufer)?
37. Kommt Briefpost heute schon gescannt an (z. B. Scanner schickt PDF an ein Postfach)?
38. Gibt es ein zentrales Postfach (z. B. info@), in das alle Mails laufen?
39. Laufen interne Nachrichten heute über Microsoft Teams?

## Antworten Runde 5 (27.11.2026)
- 35 **Ja**: Telefonanlage ist Yeastar (Linkus-Client)
- 36 **Ja**: Mitschnitt mit Ansage erlaubt
- 37 **Ja**: Briefpost kommt bereits gescannt an
- 38 **Ja**: zentrales Postfach vorhanden
- 39 **Nein**: interne Nachrichten laufen nicht über Teams

**Folgerungen (Claude):**
- Telefon und Telefonbot werden an Yeastar angebunden: Anrufereignisse (wer ruft an, wer nimmt ab) über die Schnittstelle der Anlage, der Bot als eigene SIP-Nebenstelle. Er kann per Weiterleitung der Anlage an Mitarbeiter oder Bereitschaft durchstellen. Bei der Einrichtung zu klären: Yeastar-Modell (Cloud oder Gerät) und ob die API-Schnittstelle freigeschaltet ist.
- Mitschnitt mit Ansage: Zusammenfassungen im Posteingang und Bot-Abschriften wie geplant. Löschung der Aufnahme nach der Abschrift, Abschrift nach 90 Tagen.
- Scans: Die Plattform liest das Scan-Postfach bzw. den Scan-Ordner automatisch ein; Texterkennung und Zuordnung wie im Prototyp.
- Zentrales Postfach: wird über Microsoft Graph als Haupteingang angebunden, persönliche Postfächer folgen.
- Kein Teams: Der Kanal „Intern“ ist der plattformeigene Nachrichtenweg (Nachrichten im Team, @-Erwähnungen, Besprechungsordner aus Domus). Eine Teams-Anbindung entfällt.

## Runde 6 (27.11.2026): Oberflächen je Rolle
40. Gibt es bei euch eigene Teamleitungen (zwischen Sachbearbeitung und Geschäftsführung)?
41. Gibt die Teamleitung Rechnungen über 1.000 € frei, die Geschäftsführung ab 10.000 € als zweite Freigabe?
42. Arbeitet die Technik für alle Objekte (nicht nur für ein Team)?
43. Macht die Buchhaltung auch die Mahnungen (nicht die Sachbearbeitung)?
44. Soll die Sachbearbeitung Buchhaltung und Abrechnungen nur lesen dürfen?

## Antworten Runde 6 (27.11.2026)
- 40 **Ja**: es gibt eigene Teamleitungen
- 41 **Nein**: Rechnungen gibt die **Sachbearbeitung selbst** frei, darüber die **Geschäftsführung**; die Teamleitung ist an Rechnungsfreigaben nicht beteiligt
- 42 **Ja**: Technik arbeitet für alle Objekte
- 43 **Ja**: Mahnungen macht die Buchhaltung
- 44 **Nein**: Sachbearbeitung darf in Buchhaltung und Abrechnungen auch bearbeiten

**Folgerungen (Claude):** Teamleitung steuert Auslastung, Eskalationen, Rücksprachen und Vertretungen, aber keine Rechnungen. Freigabegrenzen: Sachbearbeitung bis 1.000 € (Startwert, in den Einstellungen änderbar), darüber Geschäftsführung, ab 10.000 € zwei Personen der Geschäftsführung. Mahnlauf liegt auf der Startseite der Buchhaltung.

## Runde 4 (24.11.2026): aus der Domus-CRM-Analyse
31. Sind die Ordner „Besprechung Chef/Team/Technik“ bei euch der wichtigste Weg, Dinge zu klären?
32. Werden Sonderleistungen oft vergessen abzurechnen?
33. Wird HOMECASE von Eigentümern/Mietern aktiv genutzt?
34. Sollen offene Domus-Aktivitäten beim Umstieg mit übernommen werden (inkl. E-Mail-Verlauf)?

## Antworten Runde 3 + 4 (24.11.2026)
- 23 **Ja**: Einheiten können gleichzeitig in unserer WEG-Verwaltung und in unserer SEV sein
- 24 **Ja**: ein Mietvertrag kann mehrere Einheiten umfassen
- 25 **Ja**: es gibt Untergemeinschaften mit eigenen Kosten/Rücklagen
- 26 **Ja**: Heizkostenabrechnung macht der Messdienst
- 27 **Ja**: jedes Objekt hat ein eigenes Bankkonto
- 28 **Ja**: mehrere Firmen/Standorte
- 29 **Ja**: Mitarbeiter sehen nur ihre Objekte (Leitung alles)
- 30 _offen_: Spaltenüberschriften der Domus-Exporte
- 31 **Ja**: Besprechungsordner sind der wichtigste Klärungsweg
- 32 **Ja**: Sonderleistungen werden oft vergessen
- 33 **Ja**: HOMECASE wird aktiv genutzt
- 34 **Ja**: offene Domus-Aktivitäten samt E-Mail-Verlauf werden übernommen

**Folgerungen (Claude):** siehe [DATENMODELL.md](DATENMODELL.md), Abschnitt „Anpassungen nach Runde 3/4“, und [FAHRPLAN.md](FAHRPLAN.md).
