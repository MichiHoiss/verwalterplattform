# Datenmodell (Entwurf 24.11.2026)

Grundregel: **Alles hat eine Gültigkeit von/bis.** Eigentümerwechsel, Mieterwechsel und Vertragsänderungen
überschreiben nichts, sondern beginnen einen neuen Zeitraum. So stimmen Abrechnungen für jeden Stichtag.

## Organisation
| Begriff | Bedeutung |
|---|---|
| **Mandant** | Eine Hausverwaltung (Kunde der Plattform). Daten verschiedener Mandanten sind strikt getrennt. |
| **Benutzer / Rolle** | Mitarbeiter mit Rechten, z. B. Objektbetreuer, Buchhaltung, Leitung, Azubi |
| **Zuständigkeit** | Welcher Mitarbeiter betreut welches Objekt |

## Bestand
| Begriff | Bedeutung |
|---|---|
| **Objekt** | Verwaltungseinheit mit Art: WEG, Miete, SEV, Gewerbe |
| **Gebäude** | Hausnummer/Gebäudeteil innerhalb eines Objekts |
| **Einheit** | Wohnung, Gewerbe, Stellplatz, Keller … mit Fläche, MEA, Lage |
| **Zähler** | Wasser, Strom, Wärme mit Ablesungen |
| **Verteilerschlüssel** | MEA, Wohnfläche, Personen, Verbrauch, Einheiten … je Kostenart |

## Personen und Verträge
| Begriff | Bedeutung |
|---|---|
| **Person** | Natürliche oder juristische Person mit Kontaktdaten (einmal angelegt, mehrfach verknüpft) |
| **Eigentum** | Person ↔ Einheit, Anteil, Zeitraum |
| **Mietvertrag** | Mieter ↔ Einheit(en), Miete, Vorauszahlungen, Kaution, Zeitraum |
| **Verwaltervertrag** | Objekt (WEG) bzw. Eigentümer (SEV), Laufzeit, Vergütung |
| **Dienstleister** | Handwerker, Versorger, Hausmeister, mit Gewerken |

## Arbeit (der Kern der Plattform)
| Begriff | Bedeutung |
|---|---|
| **Nachricht** | E-Mail, Portalmeldung, Brief (gescannt), Telefonnotiz, automatisch dem Objekt/der Person zugeordnet |
| **Vorgang** | Alles, was erledigt werden muss: Schaden, Anfrage, Mahnfall, Beschlussumsetzung |
| **Aufgabe / Frist** | Wiedervorlagen, gesetzliche Fristen, Zuständigkeit |
| **Dokument** | Jede Datei, verknüpft mit Objekt/Einheit/Person/Vorgang |
| **KI-Aktion** | Was die KI vorgeschlagen hat, wer freigegeben hat, wann (lückenloser Nachweis) |

## Geld (ab Monat 2)
Bankkonto je Objekt, Buchungen, Sollstellungen, offene Posten, Rücklagen, Belege.

## Anpassungen nach Runde 3/4 (24.11.2026)
| Antwort | Folge im Datenmodell |
|---|---|
| Einheit in WEG **und** SEV bei uns (23) | Neue Ebene **Verwaltungsmandat**: WEG-Mandat hängt am Objekt, SEV-Mandat an Eigentümer + Einheit. Eine Einheit kann mehrere Mandate haben. Vorgänge wissen, für welches Mandat sie laufen (wichtig für Abrechnung und Sonderleistungen). |
| Mietvertrag mit mehreren Einheiten (24) | Mietvertrag ↔ Einheiten ist n:m, Miete und Vorauszahlungen je Einheit aufteilbar |
| Untergemeinschaften (25) | Neue Ebene **Abrechnungskreis** (Gesamtgemeinschaft, Untergemeinschaft Haus A …). Kosten, Rücklagen und Verteilerschlüssel hängen am Kreis, Einheiten gehören zu einem oder mehreren Kreisen. |
| Heizkosten macht der Messdienst (26) | Keine eigene Heizkostenberechnung. Stattdessen **Import der Messdienst-Ergebnisse** und Export der Kostendaten an den Messdienst. Spart viel Aufwand. |
| Eigenes Konto je Objekt (27) | Zahlungseingang → Objekt ist über das Konto eindeutig. Die Zahlungszuordnung muss nur noch die Einheit/Person finden. |
| Mehrere Firmen/Standorte (28) | Innerhalb eines Mandanten: **Firma → Standort → Team**. Objekte, Verträge und Briefköpfe hängen an der Firma. |
| Sichtbarkeit nach Zuständigkeit (29) | Rechte über Zuständigkeit je Objekt, Rolle „Leitung“ sieht alles, Vertretungen zeitlich begrenzt |
| Besprechungsordner zentral (31) | Vorgang bekommt das Feld **„Rücksprache mit“** (Chef, Technik, Buchhaltung, Team …). Daraus entstehen die Besprechungslisten automatisch. |
| Sonderleistungen vergessen (32) | **Leistungskatalog je Verwaltervertrag**. Der Assistent prüft jeden Vorgang auf abrechenbare Leistungen. Starkes Verkaufsargument: Die Plattform bringt Geld rein. |
| HOMECASE aktiv genutzt (33) | Unser Portal muss HOMECASE vollständig ersetzen können. Bis zum Umstieg brauchen wir eine Übergangslösung (Meldungen aus HOMECASE übernehmen). |
| Offene Aktivitäten mit E-Mail-Verlauf übernehmen (34) | Import von Aktivitäten inkl. Akt-Nr., Status, Wiedervorlage, Historie, E-Mails und Dokumenten. Per Excel-Export kaum machbar. Am besten **lesender Zugriff auf die Domus-Datenbank** (Domus nutzt einen SQL-Server). Das braucht die Freigabe von IT und ggf. Domus. |

## Domus-Import
Import per Excel/CSV, je Liste ein Importschritt: Objekte → Gebäude/Einheiten → Personen → Eigentum → Mietverträge → Dienstleister → Konten.
Jeder Import zeigt vorher eine **Vorschau mit Fehlerliste** (doppelte Personen, fehlende Flächen …) und lässt sich beliebig oft wiederholen, solange Domus parallel läuft.
