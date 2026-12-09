# AGENTS.md — verbindliche Arbeitsanweisung für alle Coding-Agenten

Dieses Repository ist das gemeinsame Arbeitsgedächtnis des Projekts **SHK AI Co-Pilot**. Diese Datei gilt für jeden Agenten und jeden Account, der das Repository bearbeitet.

## Pflicht-Lese-Reihenfolge bei JEDEM neuen Arbeitsbeginn

1. Diese `AGENTS.md` vollständig lesen.
2. `PROJECT_MEMORY.md` vollständig lesen. Das ist die maßgebliche Projektwahrheit zu Ziel, Ist-Stand, Architektur, Entscheidungen und offenen Aufgaben.
3. Die tatsächlich vorhandenen Dateien im Repository prüfen. Die Memory-Datei ist Kontext, kein Ersatz für Codeprüfung.
4. Vor Änderungen prüfen, ob es seit dem letzten bekannten Stand neue Commits oder Änderungen gibt.
5. Die konkrete Aufgabe in den Projektplan einordnen und Abhängigkeiten beachten.

**Kein Agent darf voraussetzen, dass sein Chat-Verlauf, sein Account-Gedächtnis oder frühere Agenten-Sitzungen anderen Agenten bekannt sind.** Nur Inhalte im Repository gelten als gemeinsamer, persistenter Projektkontext.

## Nach JEDEM Arbeitsdurchgang

- Geänderte Dateien, Verhalten, Tests und Commit-Referenz in `PROJECT_MEMORY.md` aktualisieren.
- Erledigte Punkte in der Aufgabenliste abhaken; neue Erkenntnisse und offene Risiken ergänzen.
- Entscheidungen mit Datum und Begründung festhalten. Bestehende Entscheidungen nicht stillschweigend überschreiben.
- Bei Übergabe an einen anderen Agenten einen Abschnitt **„Nächster Agent — sofort weitermachen“** mit konkreten nächsten Schritten aktualisieren.
- Änderungen an dieser Datei oder dem Memory selbst committen, wenn der Agent Schreibzugriff hat.
- Im Abschlussbericht klar trennen: umgesetzt, getestet, nicht getestet, benötigt Zugang/Secrets/Benutzeraktion.

## Projektziel und Prioritäten

Das Produkt ist ein zuverlässiger SHK AI Co-Pilot für Spracheingabe, Angebotskalkulation, Kundenfreigabe, Versand, Angebots-Pipeline und Einsatzplanung.

Arbeitsreihenfolge (nicht ohne dokumentierte Begründung umsortieren):

1. **Phase 1 — Voice-to-Calculation:** Deutsche Spracherkennung, strukturierte Extraktion von E-Mail, Stunden, Mengen und Preisen; optionaler Auto-Rechenmodus; direkte Aktualisierung von Positionen und Summen; deterministischer Parser als Fallback.
2. **Phase 2 — Neon/Postgres:** Datenbankzugriff ausschließlich serverseitig über Netlify Functions und `process.env.DATABASE_URL`; Schema und sichere Einstellungen; lokaler `localStorage`-Fallback.
3. **Phase 3 — End-to-End:** Angebot speichern/freigeben/versenden, Status-Rücklauf, Statistik, Großhandels-Kommissionierung, Werkzeug-/Geräteliste, Mitarbeiter- und Kalenderplanung, Wächter-/Healthchecks.

## Nicht verhandelbare Regeln

- Keine Geheimnisse, Tokens, API-Keys, Passwörter oder `DATABASE_URL` in Frontend-Dateien, Git-Historie, Logs oder Dokumentation committen.
- Keine erfundenen Stammdaten, Preise, Kundendaten oder erfolgreichen Integrationen. Beispieldaten deutlich als Demo markieren.
- Bestehende Funktionen erhalten: LV-Tabelle, Großhandelsliste, Angebotsfreigabe, E-Mail-Webhook/Mailto, Pipeline-Statistik, Druckansicht, ICS- und Google-Kalender-Export.
- Keine starren Demo-Richtwerte als scheinbar echte Kalkulation ausgeben. Herkunft und Status von Preisen transparent machen.
- Backend-Endpunkte: HTTP-Methoden begrenzen, Eingaben validieren, Fehler sauber behandeln, angemessene Statuscodes liefern und sensible Daten nicht protokollieren.
- Datenbankoperationen parametrisieren. Keine SQL-Strings aus untrusted User-Input zusammenbauen.
- Änderungen klein, nachvollziehbar und rückwärtskompatibel halten. Vorhandene Implementierung lesen, bevor sie ersetzt wird.
- Keine Platzhalter wie `TODO`, `...` oder leere Stub-Funktionen als angeblich fertige Umsetzung hinterlassen.
- Netlify-Konfiguration erhalten und erweitern, nicht blind überschreiben.
- Browser-Spracherkennung braucht HTTPS/kompatiblen Browser und Mikrofonfreigabe; diese Einschränkung in der UI verständlich machen.
- E-Mail-Versand über Webhook nur als erfolgreich melden, wenn der Endpoint eine erfolgreiche Antwort geliefert hat. `mailto:` öffnet lediglich den lokalen Mail-Client und beweist keinen Versand.
- Zusage-Folgeaktionen idempotent gestalten, damit ein mehrfacher Statuswechsel keine doppelten Bestellungen/Termine erzeugt.
- Kundendaten und Angebotsinformationen sind vertraulich. Keine unnötige Übertragung an externe KI-/Webhook-Dienste.

## Architektur-Leitplanken

- Frontend aktuell als statische `index.html`.
- Netlify Deployment-Konfiguration in `netlify.toml`.
- Netlify Functions gehören nach `netlify/functions/`.
- Datenbankschema/Migrationen gehören nach `db/`.
- Gemeinsame Server-Utilities dürfen in klar abgegrenzte Module ausgelagert werden.
- Neon-Verbindung ausschließlich serverseitig mit `@neondatabase/serverless`.
- Optionaler Gemini-Zugriff ausschließlich serverseitig über `GEMINI_API_KEY`.
- Einstellungen müssen serverseitig persistiert werden; niemals geheime Webhook-/API-Zugangsdaten ins öffentliche Frontend schreiben.
- Lokaler Fallback muss ohne Neon-Konfiguration funktionieren, darf aber nicht fälschlich als geräteübergreifende Synchronisation bezeichnet werden.

## Definition of Done

Eine Aufgabe ist erst fertig, wenn:
1. Implementierung vollständig ist und bestehende Abläufe nicht unbeabsichtigt brechen.
2. Relevante Syntax-/Build-/Funktionstests ausgeführt wurden.
3. Sicherheits- und Fehlerpfade berücksichtigt wurden.
4. Dokumentation und `PROJECT_MEMORY.md` aktualisiert sind.
5. Der Bericht klar angibt, was real getestet wurde und was noch externe Konfiguration benötigt.

## Spezielle Agent-Dateien

- `PROJECT_MEMORY.md` ist die kanonische, accountübergreifende Projekt-Erinnerung.
- `.github/copilot-instructions.md`, `GEMINI.md` und `CLAUDE.md` verweisen auf diese Regeln und dürfen keine widersprüchlichen Projektentscheidungen enthalten.
- Bei Konflikten gilt: Sicherheitsregeln in dieser Datei zuerst, danach aktuelle Codebasis, danach `PROJECT_MEMORY.md`, danach alte Chat-Kontexte.
