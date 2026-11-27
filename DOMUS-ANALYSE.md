# Domus CRM – Analyse der aktuellen Software (24.11.2026)

Grundlage: Bildschirmansicht von Domus CRM („Organisation und Kommunikation“), Ansicht Benutzer → Aktivitäten.
Läuft über Citrix. Weitere Bereiche verlangten eine erneute Anmeldung und wurden nicht geöffnet.
Personendaten wurden bewusst nicht übernommen, nur der Aufbau.

## Aufbau
**Hauptnavigation links:** Management, Kategorie, Benutzer, Projekte, Kalender (N)/(E), Posteingang, Telefon, Papierkorb.
**Module unten links:** DOMUS CRM, Budgetverwaltung, DOMUS ERP, Rechnungsmanagement. Das sind getrennte Programme (eigene Prozesse: ERP, Stammdaten, Rechnungsfreigabe).
**Menüband:** Aktivität Neu/Bearbeiten/Löschen, Filter, Suche, Drucken, Dokumente-Import (inkl. „CaptureThis!“, Postversand), Budget, Plugin „Belegprüfung“.
**Reiter oben:** Aktivitäten, Stammdaten, Arbeitsprotokoll, HOMECASE (Portal/App-Anbindung).

## Herzstück: „Aktivitäten“ (= unsere Vorgänge)
Spalten: Aktivitäts-Nr., **Status** (Neu, Warten …), **Objekt-Nr.**, Titel, Hauptadresse (Objekt bzw. Mieter/Eigentümer),
**WV** (Wiedervorlage-Datum), WV-Bearbeiter, Besitzer, **Priorität**, Erstellt am/von.

Typische Titel: Wasserschaden, Gewährleistung, Versicherung, Schriftverkehr, Trinkwasseruntersuchung, Abdichtung/Ausschreibung.

**Ordner je Mitarbeiter** (manuell gepflegt): Neu, In Bearbeitung, Besprechung Chef/Buchhaltung/Technik/Team …,
FREIGABE Vereinbarung, Rechnungsfreigabe, Rechnungsstellung. → Die Arbeitsorganisation läuft über **manuelles Einsortieren**.

**Zu jeder Aktivität (Reiter unten):** Kontakteinträge, E-Mails (Verlauf mit Vorschau), Dokumentenverwaltung,
Arbeitsprotokoll, Projekte, Zugeordnete Aktivitäten, Budget, Freie Felder, **Sonderleistungen** (abrechenbare Verwalterleistungen), Termine, Historie.

## Reiter einer Aktivität im Detail (zweiter Blick, 24.11.2026)
- **Arbeitsprotokoll:** Jede Tätigkeit wird mit **Dauer in Minuten** protokolliert (E-Mail 1–15 Min., Wiedervorlage 5 Min., Auftrag …), Summe je Aktivität. Das ist Zeiterfassung, teils manuell, und vermutlich die Grundlage für Sonderleistungen.
- **Sonderleistungen:** Objekt-Nr., Bezeichnung, Beschreibung, Datum, Menge, Einheit, Wert, Gesamt, „Berechnet“ (ja/nein).
- **Budget:** Rechnungen zur Aktivität: Lieferant, Dokument-Nr., Datum, Betrag brutto, Bewertung, **Freigabe**, Anhang.
- **Dokumentenverwaltung:** Dateien zur Aktivität, Seriendruck, Empfänger.
- **Freie Felder:** frei definierbare Zusatzfelder (Feldname, Wert, Muss-Feld, HC = vermutlich für HOMECASE sichtbar).
- **Historie:** Protokoll jeder Änderung. Auffällig: Der Status springt bei einer einzigen Aktivität mehrfach zwischen „Neu“ und „Warten“ hin und her. Das ist reine Verwaltungsarbeit ohne Mehrwert.

**Nicht erreichbar ohne erneute Anmeldung:** Kategorie, Stammdaten (eigenes Programm). Posteingang reagierte nicht sichtbar.

## Was das für unsere Plattform heißt
| Heute in Domus | Neu bei uns |
|---|---|
| E-Mail kommt rein → Mitarbeiter legt Aktivität an, ordnet Objekt zu, sortiert in Ordner | KI legt Vorgang an, erkennt Objekt/Person/Art, schlägt Priorität, Wiedervorlage und nächsten Schritt vor |
| Ordner „Besprechung Chef/Team“ werden von Hand gepflegt | Automatische Besprechungsliste: alle Vorgänge mit Status „Rücksprache nötig“, live in der Arbeitsoberfläche |
| Status Neu/Warten + Wiedervorlage manuell | Wiedervorlage wird aus dem Inhalt gesetzt („bin ab morgen erreichbar“ → WV morgen) |
| E-Mail-Verlauf lesen, Antwort selbst schreiben | Zusammenfassung + Antwortentwurf, Mitarbeiter gibt frei |
| Status „Neu ↔ Warten“ wird von Hand umgeschaltet | Status ergibt sich automatisch: Antwort eingegangen → „Neu“, wir warten auf Dritte → „Warten“ mit Wiedervorlage |
| Arbeitszeit je Tätigkeit wird protokolliert | Zeit wird automatisch erfasst (Mail gelesen/beantwortet, Telefonat, Termin) |
| Sonderleistungen werden manuell erfasst | KI erkennt abrechenbare Leistungen im Vorgang und schlägt sie vor |
| Rechnungsfreigabe in separatem Programm | Rechnung hängt am Vorgang (Schaden → Auftrag → Rechnung), Prüfung gegen Auftrag |
| CRM, ERP, Stammdaten, Rechnungen = getrennte Programme | Eine Oberfläche |

## Für den Import wichtig
- Aktivitäten haben eine **Aktivitäts-Nr.** und erscheinen im E-Mail-Betreff als `[Akt-197613]`. Diese Kennung sollten wir beim Import übernehmen, damit laufende E-Mail-Verläufe weiter zugeordnet werden.
- Objekte haben eine **Objekt-Nr.** (z. B. 3-stellig). Wir übernehmen sie als Hauptkennung.
- HOMECASE ist angebunden (Portal). Klären, ob Meldungen von dort weiterhin kommen sollen.
