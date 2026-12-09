# PROJECT_MEMORY.md — gemeinsames Projektgedächtnis

> Kanonischer, versionierter Projektkontext für alle Coding-Agenten und Accounts. Vor jeder Arbeit lesen und nach jeder Arbeit aktualisieren. Letzte initiale Dokumentation: 2026-12-09.

## 1. Projektidentität

- **Projekt:** SHK AI Co-Pilot — Sprach-zu-Kalkulation, Angebots- und Einsatzautomatisierung.
- **Repository:** `Schwerti09/geminiautomatisierung`
- **Produktziel:** Ein praxisnahes Command Center für SHK-Betriebe: Spracheingabe → strukturierte Kalkulation → Angebot → Freigabe/Versand → Rücklauf/Pipeline → Material-/Werkzeug-/Mitarbeiter-/Kalenderplanung.
- **Deployment-Ziel:** Netlify.
- **Leitprinzip:** Verlässliche, nachvollziehbare Kalkulation; keine vorgetäuschten Daten, Integrationen oder Versandbestätigungen.

## 2. Gemeinsame Agenten-Regel

Jeder Agent — unabhängig von Anbieter, Account oder Chat — muss zuerst `AGENTS.md` und diese Datei lesen. Nach jeder Änderung muss er dieses Gedächtnis aktualisieren und die nächsten konkreten Schritte für den Folge-Agenten hinterlassen.

Chat-Verläufe und persönliche Memory-Funktionen einzelner Accounts sind **nicht** das gemeinsame Gedächtnis. Dieses Repository ist die gemeinsame Quelle. Ein Agent kennt diese Informationen allerdings nur, wenn er das Repository bzw. die Dateien tatsächlich in seinen Kontext lädt.

## 3. Aktuell bekannte Repository-Struktur

Bei der Initialisierung dieses Gedächtnisses wurde der GitHub-Tree von Branch `main` geprüft. Er enthielt:

- `index.html`
- `netlify.toml`

Zu diesem Zeitpunkt waren **keine** der folgenden Dateien im Tree sichtbar:
- `AGENTS.md` (wird mit diesem Commit angelegt)
- `PROJECT_MEMORY.md` (wird mit diesem Commit angelegt)
- `db/schema.sql`
- `netlify/functions/db.mjs`
- `netlify/functions/calculate-offer.mjs`
- `netlify/functions/offers.mjs`
- `netlify/functions/settings.mjs`
- `netlify/functions/shk-watchdog.mjs`

Diese Aussage beschreibt den geprüften Tree zum Zeitpunkt der Erstellung; vor jeder Umsetzung den aktuellen Branch erneut prüfen.

## 4. Bekannter Frontend-Funktionsumfang

Die vorhandene `index.html` wurde bereits als SHK AI Co-Pilot mit folgenden UI-/Code-Bausteinen bereitgestellt. Vor Änderungen die tatsächliche Implementierung erneut prüfen:

- Deutsche Browser-Spracherkennung (Web Speech API / `de-DE`).
- Sprach-/Textaufnahme und Erkennung von Kunden-E-Mail-Mustern.
- Angebots-Freigabe-Modal mit Empfänger- und Summenkontrolle.
- Konfigurierbares Auto-Mail-Webhook-Feld und `mailto:`-Fallback.
- Angebots-Pipeline mit `localStorage`, Status „Versendet“, „Angenommen“, „Abgelehnt“ und Kennzahlen.
- Folgeansicht für Material-/Werkzeug- und Einsatzplanung.
- `.ics`-Download und Google-Kalender-Export.
- DIN-A4-Druck-/PDF-Ansicht und Dark-Glassmorphism-Oberfläche.

**Wichtig:** Das Vorhandensein von UI-Funktionen beweist nicht, dass ein echter Backend-Versand, eine persistente Datenbank, ein externer Webhook oder eine geräteübergreifende Synchronisierung bereits eingerichtet ist. Solche Integrationen müssen separat implementiert und getestet werden.

## 5. Verbindlicher Masterplan

Die fachliche Spezifikation stammt aus dem Projektauftrag „SHK AI Co-Pilot – Sprach-zu-Kalkulation & Neon-Datenbank“. Reihenfolge:

### Phase 1 — Voice-to-Calculation

- Live-Auswertung während/nach Diktat mit `de-DE`.
- E-Mail-Normalisierung: „klammeraffe“, „at“, „ät“, „punkt“, „bindestrich“, „unterstrich“.
- Extraktion von Monteur-/Helferstunden, Zahlen/Mengen/Stückzahlen und genannten Preisen.
- Umschaltbarer Auto-Rechenmodus, standardmäßig aktiv.
- Erkannte Daten nachvollziehbar in LV-Positionen überführen; Rollen `monteur` und `helfer` berücksichtigen.
- Netto, MwSt., Brutto und KPIs live aktualisieren.
- Bei Ende der Aufnahme vollständige Kalkulation/Materiallisten-Aktualisierung auslösen.
- Sprachaktionen: „Angebot freigeben“/„Angebot senden“ öffnet Freigabe; „Neue Position …“ fügt eine Position hinzu.
- Backend/KI zuerst, falls verfügbar; deterministischer SHK-Parser als transparenter Fallback.

### Phase 2 — Neon Postgres und Netlify Functions

**Sicherheitsgrundsatz:** Neon ausschließlich serverseitig mit `process.env.DATABASE_URL`; optional Gemini ausschließlich serverseitig mit `process.env.GEMINI_API_KEY`. Keine Secrets im Browser.

Anzulegende Tabellen mindestens:

1. `betrieb_einstellungen`: Betrieb, Monteur-/Helfersätze, Materialaufschlag, MwSt., Webhook-Konfiguration, Aktualisierungszeit.
2. `artikel_stamm`: SKU, Titel, Beschreibung, Kategorie, Einheit, Einkaufspreis, Standardmenge, Such-/Sprachbegriffe.
3. `angebote`: Kunde, E-Mail, Rohnotizen, Anschreiben, Status, Netto/MwSt./Brutto, Mitarbeiter, geplanter Start, Zeitstempel.
4. `angebots_positionen`: Angebots-FK, Reihenfolge, Titel/Beschreibung, Kategorie/Rolle, Menge/Einheit, EK-/Verkaufspreis.
5. `grosshandel_items` und `einsatz_geraete`: auftragsbezogene Bestell-/Werkzeuglisten mit Erledigt-Status.

Geplante Dateien/Endpoints:

- `db/schema.sql`: versioniertes SQL-Schema.
- `netlify/functions/db.mjs`: Neon-Client, idempotente Schema-Initialisierung, Seed nur bei leerem Artikelstamm.
- `netlify/functions/calculate-offer.mjs` — POST: Notizen/Eingaben gegen Artikelstamm auswerten, optionale serverseitige KI, deterministischer Fallback, Positionen/Material/Werkzeuge/Anschreiben/Summen zurückgeben.
- `netlify/functions/offers.mjs` — GET/POST/PATCH/DELETE: Angebote, Positionen, Listen, Status und aggregierte Pipeline-Statistik.
- `netlify/functions/settings.mjs` — GET/PUT: Betriebseinstellungen laden/speichern.
- Neon nicht verfügbar: App muss kontrolliert mit lokaler Kalkulation/`localStorage` weiterarbeiten.

Die exakten SQL-Spalten und Constraints sind in der ursprünglichen Master-Spezifikation beschrieben; vor dem Schema-Bau die Vorgaben aus dem Auftrag und die bestehende UI erneut abgleichen. Keine vertraulichen Werte in Beispieldateien.

### Phase 3 — End-to-End, Automatisierung und Wächter

- Freigabe speichert Angebot mit Status `Versendet`; optional Webhook auslösen und Ergebnis prüfen.
- Zusage im UI oder per API/Webhook setzt Status `Angenommen`.
- Danach Bestellliste hervorheben, Werkzeug-/Geräteliste sowie Mitarbeiter-/Kalenderplanung aktivieren.
- Kalenderexport über echte `.ics`-Datei und Google Calendar.
- Folgeaktionen idempotent ausführen.
- Wächter/Healthchecks sollen Backend-Verfügbarkeit und zentrale Invarianten prüfen. Ursprünglicher Auftrag nennt einen bestehenden `shk-watchdog.mjs`-Zeitplan `0 6,12,18 * * *`; die Datei war im initial geprüften Repository-Tree nicht vorhanden. Vor Implementierung prüfen, ob sie inzwischen angelegt wurde. Niemals einen bestehenden Wächter behaupten, ohne die Datei zu finden.

## 6. Offene Aufgaben / Arbeits-Backlog

### P0 — Verifizieren und Voice-to-Calculation abschließen
- [ ] Bestehende Voice-Implementierung in `index.html` technisch prüfen (nicht nur UI/Elemente).
- [ ] Strukturierte Extraktion für E-Mail, Monteur-/Helferstunden, Mengen und Beträge implementieren/prüfen.
- [ ] Auto-Rechenmodus-Toggle (Default aktiv) und Schutz vor doppelter Positionsanlage implementieren/prüfen.
- [ ] Live-Neuberechnung und Ende-der-Aufnahme-Workflow testen.
- [ ] Sprachbefehle für Freigabe und neue Position testen.

### P1 — Neon-Backend
- [ ] Neon-Dependency/Netlify-Function Runtime prüfen und dokumentieren.
- [ ] `db/schema.sql` erstellen.
- [ ] Sicheren gemeinsamen DB-Helper und idempotentes Schema-Setup implementieren.
- [ ] Artikelstamm ohne erfundene Live-Preise aufbauen; Seed-Daten als Demo/Richtwerte kennzeichnen.
- [ ] `calculate-offer.mjs` mit Validierung und deterministischem Fallback bauen.
- [ ] `offers.mjs` mit CRUD, Statusübergängen und Statistik bauen.
- [ ] `settings.mjs` für Betriebseinstellungen bauen.
- [ ] Frontend an API anbinden und LocalStorage-Fallback erhalten.
- [ ] Secrets ausschließlich in Netlify Environment Variables dokumentieren.

### P2 — End-to-End und Betrieb
- [ ] Angebotsfreigabe mit Datenbankpersistenz und verifiziertem Webhook-Ergebnis verbinden.
- [ ] Status-Rücklauf und Zusage-Folgeaktionen idempotent implementieren.
- [ ] Großhandel-/Werkzeug-/Mitarbeiter-/Kalenderplanung mit gespeichertem Angebot verbinden.
- [ ] Healthcheck/Wächterfunktion und Zeitplanung prüfen/implementieren.
- [ ] Tests, Datenschutz-/Sicherheitsprüfung und Deployment-Abnahme durchführen.

## 7. Definition der Statusbegriffe

- **Vorhanden:** Datei/Funktion wurde im Repository gefunden.
- **Implementiert:** Code ist vorhanden; das sagt allein nichts über erfolgreichen Lauf aus.
- **Getestet:** Ein konkreter Test wurde ausgeführt; Testart und Ergebnis dokumentieren.
- **Konfiguriert:** Externe Zugangsdaten/Umgebungsvariablen sind tatsächlich gesetzt und verifiziert.
- **Live:** Deployment ist erreichbar und der betreffende Ablauf wurde in der Live-Umgebung getestet.

Agenten dürfen diese Begriffe nicht vermischen.

## 8. Nächster Agent — sofort weitermachen

1. `AGENTS.md` und `PROJECT_MEMORY.md` lesen.
2. Aktuellen `main`-Branch und `index.html` prüfen; Änderungen seit der initialen Memory-Erstellung berücksichtigen.
3. Phase 1 zuerst: Ist-Implementierung gegen die obige Voice-to-Calculation-Spezifikation abgleichen.
4. Fehlende Funktionen vollständig implementieren und automatisierte/manuelle Tests ausführen.
5. Danach Phase 2 in der festgelegten Reihenfolge beginnen.
6. Diese Datei mit echtem Fortschritt, Testergebnissen und neuen Commit-SHAs aktualisieren.

## 9. Änderungsprotokoll

- **2026-12-09 — Initiales gemeinsames Gedächtnis angelegt:** Repository-Tree geprüft; `index.html` und `netlify.toml` vorhanden. Masterplan für Voice-to-Calculation, Neon/Netlify-Backend und End-to-End-Workflow aus dem bereitgestellten Projektauftrag strukturiert. Noch keine Backend-Implementierung durch dieses Dokument behauptet.
