# Fahrplan (4 Monate)

Ehrliche Einordnung: „Alles abbilden“ ist das Ziel der Architektur. In 4 Monaten entsteht eine
**Version 1, die im eigenen Betrieb täglich genutzt wird** und die größten Zeitfresser abnimmt.
Das Datenmodell wird von Anfang an für den vollen Umfang gebaut, damit später nichts umgebaut werden muss.

## Monat 1 – Fundament (24.11. – 23.12.2026)
- Datenmodell: Objekte, Gebäude, Einheiten, Eigentümer, Mieter, Verträge, Kontakte, Dienstleister
- Mandantenfähigkeit, Benutzer und Rollen
- **Arbeitsoberfläche:** KI-Chat + Live-Ansicht (erster Prototyp)
- Datenimport aus der bisherigen Software / Excel

## Monat 2 – Geld (Januar 2027)
- Bankanbindung, automatische Zuordnung von Zahlungen
- Sollstellungen (Hausgeld, Miete), offene Posten, Mahnwesen
- Belegerfassung per Foto/PDF mit KI-Auslesung

## Monat 3 – Kommunikation & Vorgänge (Februar 2027)
- Posteingang (E-Mail) mit KI: einordnen, zuordnen, Antwortentwurf
- Vorgänge/Tickets: Schadensmeldung → Handwerker beauftragen → Rechnung prüfen
- Fristen und Wiedervorlagen, Dokumentenablage je Objekt

## Monat 4 – Abrechnungen & Pilot (März 2027)
- Betriebskostenabrechnung bzw. Hausgeld-Jahresabrechnung und Wirtschaftsplan (Umfang je nach Fragen)
- Eigentümerversammlung: Einladung, Beschlusssammlung, Protokoll
- Vollbetrieb im eigenen Büro, Fehler beheben, Vorbereitung Testkunden

## Anpassungen nach Runde 3/4 (24.11.2026)
- **Monat 1:** Datenmodell mit Mandaten, Abrechnungskreisen und Firmen/Standorten. Zusätzlich die Klärung, ob wir lesend auf die Domus-Datenbank zugreifen dürfen (für den Import offener Aktivitäten mit E-Mail-Verlauf).
- **Monat 3:** automatische Besprechungslisten („Rücksprache mit …“) und Sonderleistungs-Erkennung gehören zum Kern der Vorgänge. Das Portal muss HOMECASE ersetzen können.
- **Monat 4:** Heizkosten nur als Import vom Messdienst, keine eigene Berechnung. Das schafft Luft für die Abrechnungen.

## Anpassungen nach Runde 1 (24.11.2026)
- **Umfang:** WEG, Miete, SEV und Gewerbe, über 5.000 Einheiten. Leistung und Import haben höchste Priorität.
- **Domus-Import** wandert ganz nach vorn in Monat 1.
- **Portal für Eigentümer/Mieter** kommt in Version 1, umgesetzt in Monat 3 zusammen mit dem Posteingang (Meldungen laufen dort zusammen).
- **DATEV-Export:** nach Version 1.
- **Vorschlag:** Domus läuft im Pilot parallel weiter. Die Plattform übernimmt zuerst Post, Vorgänge und Portal, also die Arbeit, die Domus schlecht abdeckt. Buchhaltung und Abrechnungen werden erst umgestellt, wenn unsere Ergebnisse mit Domus übereinstimmen. Bei über 5.000 Einheiten ist das der sichere Weg (Frage 17).
