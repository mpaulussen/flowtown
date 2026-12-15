# Flowtown: Standort und Fahrplan für den Start 2027

Stand: 15.12.2026. Grundlage: Repo (App 0.123.0, Server, Redaktions-App 0.1.0), `JURY-ANALYSE.md`, `UX-PLAN.md`, `STADT-DATEN.md`, `MARKTANALYSE.md`, `PRUEFERGEBNIS-2026-11-10.md`, `TODO.md`, `FAKTEN.md`.
Nicht geprüft: der Live-Server (Datenstand, Schlüssel, Fahrplanwechsel), die App auf einem Gerät.

Ziel: Im Januar 2027 Gespräche in Bielefeld, Heilbronn und Mönchengladbach führen, mit einem Angebot, das jede Stadt annehmen kann.

---

## 1. Wo Flowtown heute steht

### Was stark ist (und was keiner sonst hat)

- **Belegt statt geraten, messbar.** Prüfkatalog mit 287 Fragen, falsche Antworten von 37 auf 7 gesenkt, Testreihe mit echter KI bei 0 Fehlern. Die Quellenprüfung sitzt im Server, nicht im Prompt.
- **Datenmodell mit Herkunft:** Vertrauensstufen 1 bis 5, Frischeklassen A bis D, „nicht mehr geprüft“ statt still weiterverwenden (`FAKTEN.md`).
- **Stadt-Datenstufen** mit klaren Startregeln (`STADT-DATEN.md`). Das ist ein Werkzeug, das Kommunen selbst nicht haben.
- **Profil und Modus Einfach:** Einschränkung beim ersten Start, Inhalte je Zielgruppe, Sprachfenster ohne doppelte Stimme mit VoiceOver (0.115 bis 0.123).
- **Redaktion:** eigene PWA, Fakten als Protokoll, Lückenzähler, Rückmeldungen „Stimmt nicht“ und „Veraltet“.
- **Dokumentation:** außergewöhnlich gründlich. Wer einsteigt, findet sich zurecht.

### Was fehlt (ehrlich)

| Bereich | Befund |
| --- | --- |
| Nutzertest | Phase 2 des UX-Plans ist übersprungen, Phase 3 (Modus Einfach) wurde vorher gebaut. Die letzten Versionen sind Feinschliff auf Vermutung. |
| Kritische Antworten | V3 (Zeit, Richtung, Sicherheit nur aus Serverdaten) ist offen. M2 (Prüfkatalog als Sperre vor jeder Veröffentlichung) ist offen. |
| Geschäftsmodell | Jury: 1 von 5. Es gibt keinen Kunden, keinen Preis, keinen nächsten Vertrag. |
| Abhängigkeit | Entwicklung, Redaktion und Betrieb bei einer Person, ein Server. |
| Recht | Impressum, Nutzungsbedingungen, Barrierefreiheitserklärung sind öffentliche Entwürfe. |
| Technik | `app/app.js` 7.700 Zeilen (552 KB), Server 5.300 Zeilen (440 KB), fast keine automatischen Tests. |
| Datenquellen | DB Timetables endet Mitte 2027 (V13), Straßen.NRW wartet auf Freigabe, kein Aufzugsstatus der Stadtbahn (moBiel). |

### Stand je Stadt

| | Bielefeld | Heilbronn | Mönchengladbach |
| --- | --- | --- | --- |
| Status | läuft (Pilot) | Teilstart geplant | Testbetrieb, nicht gestartet |
| Fahrplan | Stufe 1 | Stufe 1 (HNV, nur mit `HNV_GTFS_URL`) | Stufe 1 (DELFI) |
| Echtzeit | DELFI | Zugang mobidata-bw nur auf Anfrage | DELFI, Lizenz CC BY-SA ungeklärt |
| Barrierefreiheit Haltestellen | Redaktion, Bethel, OSM | Stadt Stufe 4, Landkreis Stufe 2 | Stufe 4 (OSM 24 %, Stadtliste von 2014) |
| Prüfkatalog | 287 Fragen, mehrere Läufe | 12 Fragen, **alle offen** | 12 Fragen, **alle offen** |
| Webseite | `bielefeld.html` | fehlt | fehlt |

**Kurz:** Die Methode ist reif für Gespräche. Das Produkt ist reif für einen Pilot in Bielefeld. Heilbronn und Mönchengladbach sind reif für ein Angebot, nicht für einen Start.

---

## 2. Die eine Entscheidung vor den Gesprächen

**Flowtown ist zwei Dinge, und genau das ist das Geschäftsmodell:**

1. **Die App für Menschen:** kostenlos, ehrlich, mit Profil.
2. **Der Datendienst für Stadt und Verkehrsbetrieb:** „Wir zeigen Ihnen, wo Angaben zur Barrierefreiheit fehlen, veraltet sind oder sich widersprechen, und wir schließen die Lücken mit Ihnen.“ Das bezahlt die Kommune oder der Verkehrsbetrieb.

Die App ist der Beweis und die Quelle der Lücken (Lückenzähler, Rückmeldungen). Der Datendienst ist das, wofür jemand zahlt. Damit wird die Redaktion vom Engpass zum Produkt.

Warum das für Städte trägt: Das Personenbeförderungsgesetz (§ 8 Abs. 3) setzt das Ziel der vollständigen Barrierefreiheit im ÖPNV, der Nahverkehrsplan muss es behandeln. Viele Städte sind weit davon entfernt und haben keine aktuelle Übersicht (Mönchengladbach: Liste von 2014, laut Faktencheck 12 von 36 Bussteigen an Linie 016 in Ordnung). Flowtown liefert diese Übersicht von unten, mit Herkunft und Stand. Vor dem Pitch rechtlich und fachlich gegenlesen lassen, wie genau das in NRW und Baden-Württemberg im Nahverkehrsplan verankert ist.

---

## 3. Bis zum ersten Gespräch (KW 51 bis KW 2)

Pflicht, damit kein Gespräch an einer vermeidbaren Stelle kippt.

| Nr | Aufgabe | Warum |
| --- | --- | --- |
| S1 | **Rechtstexte prüfen lassen** oder bis dahin als „Prototyp, nicht für Entscheidungen“ deutlich kennzeichnen | Die erste Frage jeder Verwaltung. Entwürfe online sind ein Haftungsrisiko. |
| S2 | **Prüfkatalog Heilbronn und Mönchengladbach laufen lassen** (je 12 Fragen) und bewerten | Ohne Ergebnis kein ehrlicher Satz über diese Städte. Ziel: 0 falsch (Regel M2). |
| S3 | **Fahrplanwechsel 13.12.2026 prüfen:** `/api/health` ansehen. Der DELFI-Auszug Mönchengladbach galt bis 12.12.2026, Heilbronn hatte Stand 03.10.2026. Ist `HNV_GTFS_URL` gesetzt? | Eine Demo mit abgelaufenem Fahrplan zerstört die Kernaussage. |
| S4 | **V3 umsetzen:** Zeit, Richtung, Sicherheit nur aus Serverdaten. **M2:** Prüfkatalog als Sperre vor jeder Veröffentlichung | Die 7 falschen Antworten waren genau diese Art. |
| S5 | **Datenstufe in der App sichtbar** (offener Punkt in `STADT-DATEN.md`) | Ohne das ist ein Teilstart in Heilbronn nicht ehrlich darstellbar. |
| S6 | **Erste Testpersonen** (3 bis 4, über Bethel und Verbände), drei Aufgaben, Zitate notieren | Ein echtes Zitat im Gespräch wiegt mehr als jede Zahl. Großer Test folgt (Phase 2). |
| S7 | **Direktvergleich mit Google Maps:** 40 Fragen aus `server/testreihe.txt`, beide Antworten gegen den echten Fahrplan prüfen (V4) | Die stärkste Folie: „X % falsch oder unbelegt bei Google, Y % bei Flowtown.“ |
| S8 | **Preis und Paket festlegen** (siehe Abschnitt 5) | Ohne Preis endet jedes Gespräch mit „interessant“. |

---

## 4. Das Gesprächspaket je Stadt (Inhalt)

Jede Stadt bekommt vor dem Termin etwas geschenkt: **ihren eigenen Daten-Steckbrief.** Das öffnet Türen, weil es Arbeit abnimmt und keine Kritik ist.

### Bestandteile

1. **Stadt-Steckbrief** (2 Seiten, aus `STADT-DATEN.md` Teil 1 bis 4): welche Daten es gibt, in welcher Stufe, was fehlt, was die App deshalb zeigt und was nicht.
2. **Lückenbericht**: Haltestellen ohne Angabe in OpenStreetMap, als Karte und Liste (für MG schon gezählt: 873 von 1.148 ohne Angabe).
3. **Fünf lokale Fragen live** in der App, mit Quelle und Stand, darunter eine, bei der Flowtown ehrlich „keine Angabe“ sagt.
4. **Vergleichsfolie** aus S7.
5. **Eine konkrete Bitte** (siehe unten) und **ein Pilotangebot** mit Laufzeit und Preis.
6. **Stadtseite** auf der Website: `heilbronn.html`, `moenchengladbach.html` nach dem Muster von `bielefeld.html`, mit dem ehrlichen Datenstand.

### Wen ansprechen, was erbitten

| Stadt | Ansprechstellen | Konkrete Bitte |
| --- | --- | --- |
| **Bielefeld** | moBiel, Behindertenbeauftragte und Beirat für Behindertenfragen, Bethel, Digitalisierung der Stadt | Aufzugsstatus der Stadtbahn (E2, wichtigste fehlende Quelle), Haltestellenkataster, Lizenz für Toiletten und Baustellen klären (F5) |
| **Heilbronn** | Stadtwerke Heilbronn (Verkehr), HNV, Behindertenbeauftragte, Inklusionsbeirat | Vollständige Liste der etwa 80 Haltestellen-Umbauten (Anfrage noch nicht versendet), Echtzeit-Zugang über mobidata-bw (TRIAS) |
| **Mönchengladbach** | NEW mobil und aktiv, Geodatenstelle der Stadt, Behindertenbeauftragte, BSK Mönchengladbach | Aktuelle Haltestellenliste statt Stand 2014, Freigabe Straßen.NRW abwarten, Klärung CC BY-SA für DELFI-Echtzeit |

Reihenfolge: **Bielefeld zuerst** (Heimvorteil, Daten, Redaktion vor Ort, Referenz für die anderen beiden). Heilbronn und Mönchengladbach mit dem Satz: „In Bielefeld läuft es, so sieht Ihre Stadt heute in den Daten aus.“

---

## 5. Geschäftsmodell (Vorschlag zur Entscheidung)

| Wer zahlt | Wofür | Form |
| --- | --- | --- |
| Kommune oder Verkehrsbetrieb | Datendienst: Stadt-Steckbrief, Lückenbericht quartalsweise, Redaktion vor Ort für ein Pilotgebiet, App-Betrieb für die Stadt | Pilot 6 bis 12 Monate, pauschal |
| Förderung | Start, Nutzertests, zweite Person | Aktion Mensch, Landesprogramme NRW und BW, Bundesprogramme zur digitalen Mobilität (jeweils prüfen, was 2027 offen ist) |
| Später: Einrichtungen mit Publikumsverkehr | Eingang, WC, Aufzug geprüft und aktuell gehalten | Jahrespauschale |

**Preis:** Vor dem ersten Gespräch eine Zahl festlegen. Den Pilot so bemessen, dass die Stadt ihn ohne Ausschreibung direkt vergeben kann. Die Wertgrenze dafür ist je Bundesland verschieden (NRW und BW getrennt prüfen).

**Was Flowtown nicht verkauft** (wie auf `fuer-kommunen.html`): kein Gütesiegel, keine Garantie, keine Weitergabe von Personendaten. Das bleibt so und ist ein Verkaufsargument.

---

## 6. Technik: der große Sprung (Januar bis Juni 2027)

Ziel: Eine neue Stadt in Tagen statt Wochen, ohne dass die Fehlerquote steigt, und ohne dass alles an einer Person hängt.

### T1 Stadt als Konfiguration, nicht als Code (Januar)
Heute stehen Städte als Konstanten im Server (`STADT_FP`, `FP_STAEDTE`). Neu: eine Datei je Stadt (`staedte/heilbronn.json`) mit Fahrplanquelle, Gebiet, Echtzeit, Datenstufen je Modul, Lizenzen, Ansprechstellen. Server und App lesen daraus, die App zeigt die Stufen. Der Stadt-Steckbrief (Abschnitt 4) wird aus derselben Datei erzeugt.

### T2 Prüfkatalog als Sperre (Januar)
Ein Befehl, der vor jeder Veröffentlichung den Katalog aller gestarteten Städte laufen lässt und bei einer neuen falschen Antwort abbricht (UX-Plan M2). Dazu ein Teil ohne KI (feste Antworten, Werkzeuge, Quellenprüfung), der in Sekunden läuft und bei jeder Änderung.

### T3 Aufteilen ohne Build-Schritt (Januar bis Februar)
`app/app.js` und `server/flowtown-server.mjs` in ES-Module nach Bereichen zerlegen (Fahrplan, Echtzeit, Assistenz, Redaktion, Profil, Navigation). Kein Build nötig, Browser und Node laden Module direkt. Voraussetzung dafür, dass eine zweite Person mitarbeiten kann. Erst nach T2, damit der Katalog jede Verschiebung absichert.

### T4 Datenquellen sichern (Februar bis April)
- **DB OpenBoards** statt Timetables, vor Mitte 2027 (V13).
- **Aufzugsstatus moBiel** (E2), sobald moBiel zustimmt. Das ist der größte Einzelnutzen für Rollstuhl und Rollator in Bielefeld.
- **TRIAS Baden-Württemberg** für Heilbronn, **Straßen.NRW** nach Freigabe.
- Zweites KI-Modell als Rückfall, falls Mistral ausfällt, mit denselben Prüfregeln.

### T5 Redaktion für mehrere Städte (März bis April)
Redaktions-App 0.1 ausbauen (M2c): Fotos, neue Objekte vor Ort, Zweitprüfung bei wichtigen Merkmalen, Rollen je Stadt. Damit können lokale Partner (Verbände, Bethel, Selbsthilfe) prüfen, mit Aufwandsentschädigung aus dem Pilotbudget.

### T6 Bindung: Morgenwarnung (April)
Push am Morgen für gespeicherte Wege (L4, M9d): „Aufzug am Jahnplatz gemeldet außer Betrieb, ein anderer Weg über …“. Das ist die Funktion, die Menschen täglich zurückbringt.

### T7 Telefon-Assistenz (Mai bis Juni)
Eine Nummer, nur Abfahrten und Aufzug, dieselben Werkzeuge wie die App (Abschnitt J in `TODO.md`). Für ältere Menschen ohne Smartphone-Routine ein echter Unterschied zu Google. Für Kommunen gut erklärbar.

### T8 Betrieb und Barrierefreiheit der App selbst (laufend)
- Zweiter Server oder Sicherung mit Wiederherstellungsprobe, Überwachung, Statusseite.
- Prüfung der App nach WCAG 2.2 AA und BITV durch eine externe Stelle. Spätestens wenn eine Stadt die App mitträgt, wird danach gefragt.

---

## 7. Inhalt: was Flowtown wertvoller macht

1. **Haltestellen-Steckbriefe** nach dem Muster Prießallee (`prototyp/`): zuerst die 20 bis 30 wichtigsten Haltestellen im Bielefelder Pilotgebiet, dann je 10 in Heilbronn und Mönchengladbach mit lokalen Partnern.
2. **Öffentliche Fehlerquote** auf der Seite Quellen (UX-Plan M3), je Stadt und Monat. Glaubwürdiger als jedes Versprechen.
3. **Texte von der Zielgruppe prüfen lassen:** Modus Einfach und Ansagen mit Menschen, die einfache Sprache brauchen (Prüfgruppe).
4. **Echte Fragen in den Katalog** (K5): Nach den ersten Pilot-Wochen kommen die häufigsten fehlenden Antworten aus dem Lückenzähler in den Prüfkatalog.
5. **Seite „Aktuelles“** füllen oder aus dem Menü nehmen. Gespräche mit Städten, Testergebnisse, neue Daten sind genau die Meldungen dafür.

---

## 8. Zeitplan auf einen Blick

| Zeitraum | Technik | Inhalt und Gespräche |
| --- | --- | --- |
| KW 51 bis 52 (bis Jahresende) | S3 Fahrplan prüfen, S4 V3 und M2 beginnen | S1 Rechtstexte, S8 Preis, Termine anfragen (Verwaltungen planen Januar jetzt) |
| KW 1 bis 2 | S2 Kataloge HN und MG, S5 Datenstufe sichtbar, T2 Sperre | S6 erste Testpersonen, S7 Vergleich Google, Steckbriefe der drei Städte |
| KW 3 bis 6 | T1 Stadt als Konfiguration | **Gespräche:** Bielefeld zuerst, dann Heilbronn und Mönchengladbach |
| Februar bis März | T3 Aufteilen, T4 Datenquellen | Großer Nutzertest (Phase 2, 6 bis 8 Personen), Förderanträge |
| April bis Juni | T5 Redaktion, T6 Morgenwarnung, T7 Telefon | Pilotvertrag, erste Steckbriefe in HN und MG, Fehlerquote öffentlich |

---

## 9. Was ich bewusst lassen würde

- **Weitere Städte** (Paderborn, Detmold, Köln …) bis drei Städte sauber laufen.
- **Ampel-Logger und Auto-Funktionen** weiterentwickeln. Sie bleiben im Modus Standard, stehen aber nicht im Pitch.
- **Neue Funktionen ohne Anlass aus Test oder Lückenzähler.**
- **Weiterer Feinschliff am Modus Einfach** vor dem Nutzertest. Die Testpersonen werden andere Dinge finden.

---

## 10. Risiken

| Risiko | Gegenmittel |
| --- | --- |
| Falsche Auskunft in einer Demo | S3, S4, T2: nur mit Sperre veröffentlichen, Demo-Fragen vorher prüfen |
| Stadt fragt nach Haftung und Recht | S1, klare Aussage „Hinweis, keine Garantie“ |
| Google oder DB Info ziehen nach | Vorsprung liegt in Ehrlichkeit, lokaler Prüfung und Datendienst für die Stadt, nicht in Sprache |
| Eine Person trägt alles | Förderung für eine zweite Person, T3 als Voraussetzung, lokale Prüfer |
| Datenquelle fällt weg | T4, OpenBoards vor Mitte 2027 |
