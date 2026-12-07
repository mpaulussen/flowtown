# Mögliche Kooperation: Flowtown und Snell (Entwurf)

Stand: 07.12.2026. Quelle zu Snell: öffentliche Angaben auf [getsnell.de](https://getsnell.de/) und [Über Snell](https://getsnell.de/ueber). Die Seite selbst konnte aus der Entwicklungsumgebung nicht gelesen werden, die Angaben stammen aus Suchergebnissen und sind vor einer Anfrage zu prüfen.

## Was Snell nach den öffentlichen Angaben ist

- Kostenlose Live-Karte für Züge in NRW und Rheinland-Pfalz (RRX, RE, RB, S-Bahn, KVB), mit Verspätungen und Störungen aus Hinweisen der Fahrgäste.
- Hilfe bei Verspätungen ab 20 Minuten: Alternativen und Hinweis, wie man bis zu 30 Euro (nachts 60 Euro) über die Mobilitätsgarantie NRW zurückbekommt.
- Verbindungssuche für Regionalzüge, RRX und Fernverkehr mit Anschluss-Check.
- Werbefrei, ohne Konto, Standorte werden nach 30 Minuten gelöscht.
- Unabhängig von den Verkehrsunternehmen, entwickelt von Severin Wolff in Köln. iPhone-App „Snell“.

## Was Flowtown ist

- Barrierefreie Wegauskunft für Bielefeld und weitere Orte, mit Sprache, Quelle und Stand.
- Nahverkehr einschließlich Stadtbahn und Bus (Bielefeld, Mönchengladbach, Heilbronn), Aufzugsstatus der Bahn, Hinweise zur Barrierefreiheit.
- Ehrliche Antworten: „keine Angabe“, wenn nichts belegt ist. Fehlerquote wird veröffentlicht.

## Wo sich beides ergänzt

| Thema | Snell | Flowtown |
|---|---|---|
| Live-Züge in NRW | ja, Karte und Verspätungen | nur Fahrplan und DB-Daten, keine eigene Live-Karte |
| Nahverkehr Bus und Stadtbahn | nicht genannt | ja (Bielefeld, Mönchengladbach, Heilbronn) |
| Barrierefreiheit | nicht genannt | Kern des Angebots |
| Entschädigung bei Verspätung | ja, mit Hinweis zum Anspruch | nicht vorhanden |
| Sprachbedienung für Menschen mit Sehbeeinträchtigung | nicht genannt | ja |

Der Berührungspunkt ist klar: Wer mit Behinderung im Zug unterwegs ist und verspätet ankommt, braucht die Verspätungsinfo und den Anspruch auf Entschädigung.

## Mögliche Formen der Zusammenarbeit

1. **Gegenseitige Verweise (geringster Aufwand).** Flowtown verweist bei Zugverspätungen auf Snell als Quelle für Live-Daten, Snell verweist auf Flowtown für barrierefreie Wege. Kein Geld, keine Datenweitergabe.
2. **Gemeinsamer Hinweis zur Mobilitätsgarantie.** Ein gemeinsamer Ratgeber „Zug zu spät, mit Behinderung: Was dir zusteht“. Flowtown ergänzt Barrierefreiheit und Hilfe beim Umsteigen, Snell die Entschädigung.
3. **Testpersonen.** Snell-Nutzende mit Behinderung als Teilnehmende für den Nutzertest (Phase 2, T1). Das braucht Zustimmung der Personen und eine klare Datenschutzregel, weil Standortdaten im Spiel sind.
4. **Datenaustausch (nur mit Prüfung).** Snell-Hinweise zu Störungen an Bahnhöfen mit Aufzügen als zusätzliche Quelle für Flowtown. Das setzt voraus, dass Lizenz und Nutzungsbedingungen das erlauben und die Angaben als Meldung gekennzeichnet werden. Umgekehrt keine Weitergabe von Flowtown-Daten ohne Prüfung.

## Was ich vorher klären würde

- **Geschäftsmodell und Unabhängigkeit von Snell:** Snell wirbt mit „ohne Werbung“. Wir sollten wissen, wie es finanziert wird, bevor wir zusammenarbeiten.
- **Datenschutz:** Flowtown wirbt mit Datensparsamkeit. Keine Standortdaten an Dritte ohne Zustimmung.
- **Keine Empfehlung im Namen der anderen:** Verweise nur, wenn Snell das ausdrücklich bestätigt.
- **Kein Auftritt als Partner, bevor etwas vereinbart ist.** Bis dahin nur als „Quelle“ oder „Verweis“ nennen.

## Entwurf einer Erstanfrage (nicht gesendet)

Betreff: Mögliche Zusammenarbeit: barrierefreie Wege und Zugverspätungen

Hallo,

ich entwickle die Prototyp-App Flowtown. Sie hilft Menschen mit Mobilitäts- und Sehbeeinträchtigung, barrierefreie Wege zu finden, mit Quelle und Stand zu jeder Angabe. Ihre Live-Karte für Züge in NRW und das Angebot zur Mobilitätsgarantie ergänzen das gut.

Ich würde gern prüfen, ob wir uns gegenseitig verweisen oder gemeinsam einen Hinweis für Menschen mit Behinderung bei Zugverspätungen machen können. Dazu hätte ich drei Fragen:
1. Wie finanziert sich Snell, und gibt es Pläne für Partnerschaften?
2. Dürfen wir auf Snell als Quelle für Live-Zugdaten verweisen?
3. Hätten Sie Interesse, Nutzende mit Behinderung für einen Test zu vermitteln, mit Zustimmung und ohne Weitergabe von Standortdaten?

Viele Grüße
[Name]
[Kontakt]

## Was die Nutzungsbedingungen und der Hinweis zeigen (Stand der Seite: 11.11.2026)

- **Betreiber:** Severin Wolff allein, in Köln. Ähnlich klein wie Flowtown, also Gespräche auf Augenhöhe.
- **Geschäftsmodell:** kostenlos, aber mit „Snell Plus“ (kostenlose Warteliste). Das ist der erste Hinweis auf eine spätere Bezahlfunktion. Das passt zu unserer offenen Frage nach der Finanzierung.
- **Datenquellen:** DELFI, Verkehrsverbund Rhein-Sieg, die Timetables-API der Deutschen Bahn (CC BY 4.0) und für Bielefeld der moBiel-Fahrplan aus dem Open-Data-Portal opendata-oepnv.de. Die Bielefelder Quelle nutzen wir selbst nicht, sie ist ein möglicher gemeinsamer Bezug.
- **Lizenzen:** Snell nennt für den VRS zwei verschiedene Lizenzen (CC BY 4.0 bei Open.NRW, Datenlizenz Zero 2.0 beim VRS). Das ist derselbe Fall, den unsere Checkliste (`STADT-DATEN.md`) verlangt: vor der Nutzung die Lizenz klären.
- **Echtzeit der Bahn:** Snell nutzt die Timetables-API. Diese API wird laut unserer Liste (V13 in `TODO.md`) abgelöst. Für beide Seiten ein gemeinsames Problem, bei dem man sich abstimmen kann.
- **Meldungen von Fahrgästen:** werden ohne Prüfung angezeigt, Standorte von Mitfahrenden werden geteilt. Das ist das Gegenstück zu unserer Regel „belegt oder keine Angabe“. Wir dürfen keine Standortdaten von Dritten übernehmen.
- **Haftung und Hinweise:** Snell schließt die Richtigkeit der Daten aus. Das ist üblich, Flowtown macht es mit der Quellenangabe und dem Stand genauer.
- **Alter:** ab 16 Jahren, mit Zustimmung der Eltern darunter. Für Flowtown relevant, weil Jugendliche mit Behinderung die App nutzen können.

### Ergänzte Fragen für die Erstanfrage

4. Welche Lizenz gilt für die VRS-Daten, und wie sieht Snell das bei der Nutzung?
5. Wie plant Snell den Umstieg von der Timetables-API auf die neue Schnittstelle (OpenBoards), und würden Sie sich dazu mit uns austauschen?
6. Wie ist die Zukunft von „Snell Plus“ geplant, und gibt es Pläne für Partnerschaften, die nicht auf Werbung beruhen?

## Gemeinsame Idee: „Fahren, Bleiben, Gehen“

Die Trennung ist einfach zu erklären und deckt sich mit dem, was jede Seite gut kann:

- **Fahren = Snell.** Der Zug ist unterwegs: Wo ist er, hat er Verspätung, fällt er aus, was gilt bei Verspätung?
- **Bleiben und Gehen = Flowtown.** Vor der Fahrt und nach dem Aussteigen: Wie komme ich zum Bahnhof, ist der Weg stufenfrei, gibt es einen Aufzug, wie komme ich vom Gleis zum Ziel, wo ist Hilfe?

Eine Reise besteht aus beidem. Gemeinsam heißt das: Snell erzählt, was im Zug passiert, Flowtown erzählt, was am Bahnhof und auf dem Weg passiert.

### Was der Nutzer davon hat

Beispiel: Die Bahn hat 15 Minuten Verspätung und der Anschluss am Bahnhof wird eng.
- **Snell:** zeigt die Verspätung und den Anspruch auf Entschädigung.
- **Flowtown:** zeigt den nächsten Anschluss, den Weg zum Gleis mit Aufzug und die Hilfe am Bahnhof.

### Ablauf in drei Stufen

1. **Verweis (sofort möglich).** Flowtown verweist bei Zugfahrten auf Snell für die Live-Lage, Snell verweist auf Flowtown für den Weg am Bahnhof. Kein Datenaustausch, kein Vertrag.
2. **Gemeinsamer Hinweis (ein bis zwei Wochen).** Ein kurzer Ratgeber „Zug verspätet, mit Behinderung: was du beachten solltest“, von beiden Seiten geprüft.
3. **Gemeinsame Funktion (nur, wenn beide es wollen).** Im Modus Einfach ein Knopf „Zug verspätet?“. Er zeigt die Verspätung von Snell und die barrierefreie Alternative von Flowtown. Erst hier fließen Daten zusammen, und das wird vorher vertraglich geregelt.

### Was wir dafür klären müssen

- **Datenaustausch:** welche Snell-Angaben (Verspätung, Ausfall) Flowtown anzeigen darf und mit welcher Quelle und welchem Stand.
- **Lizenz:** die Bedingungen für die Weitergabe der Bahn- und VRS-Daten (siehe Abschnitt oben).
- **Nutzerstandort:** Flowtown gibt keine Standortdaten an Snell weiter, Snell gibt keine Standortdaten von Mitfahrenden an Flowtown.
- **Meldungen:** Fahrgastmeldungen erscheinen nur als „von Fahrgästen gemeldet“, nie als Tatsache.
- **Marke:** beide bleiben eigenständig, sichtbar als Partner, nicht als eine App.

### Entscheidungen, die wir noch brauchen

1. Reicht Stufe 1 für den Anfang, oder soll es sofort Stufe 2 sein?
2. Soll die gemeinsame Funktion im Modus Einfach liegen oder im Modus Standard?
3. Wer pflegt den gemeinsamen Hinweis (Stufe 2), und wer prüft ihn?

### Was ich nicht vorschlage

- Keine gemeinsame Rangliste, kein Quiz und keine Spiele in den gemeinsamen Funktionen.
- Keine Übernahme des Snell-Pendelzugs in Flowtown, bevor Datenschutz und Einwilligung geklärt sind.

*Entwurf, nichts davon ist mit Snell besprochen.*

## Stufe A: „Live in Snell“ (ohne Daten, sofort möglich)

**Was der Nutzer sieht:**
- In Flowtown: bei einer Zugverbindung ein Knopf „Live in Snell“. Er öffnet die Verbindung in Snell, ohne Anmeldung, ohne Übergabe von Personendaten.
- In Snell: ein Hinweis „Barrierefrei am Bahnhof? Flowtown zeigt Aufzüge und stufenfreie Wege.“ mit Verweis auf Flowtown.

**Was dafür technisch nötig ist:** nur Verlinkungen (Links mit Linie, Bahnhof und Uhrzeit, keine Kennung). Kein Konto, kein Datenaustausch.

**Datenschutz:** Der Link enthält nur Fahrtangaben, keinen Standort und keine Einschränkung. Die Angaben, die Flowtown über den Nutzer hat, gehen nicht an Snell.

**Was Snell davon hat:** Nutzende, die nach Barrierefreiheit fragen, bekommen einen Hinweis auf eine Quelle, die Snell nicht selbst bietet.

**Was Flowtown davon hat:** Die Live-Lage des Zuges an einer Stelle, die wir nicht selbst bauen müssen.

**Zu prüfen vor dem Start:** Snell muss den Verweis ausdrücklich erlauben, und der Link darf nur auf öffentliche Seiten zeigen.

## Überarbeitung: USP, Sprache für Ältere, gemeinsame Quellen

### Der Kern von Flowtown: eine Hilfe je Art der Einschränkung

Flowtown fragt beim ersten Start, welche Einschränkung vorliegt (mehrere möglich), und passt danach an:
- **Rollstuhl und Rollator:** Abfahrten und Wege mit Stufen- und Aufzugsangaben, Hinweis auf belegte Angaben.
- **Sehen:** Sprachausgabe, Begrüßung, Bedienung ausschließlich über Sprache und Screenreader, keine doppelten Ansagen.
- **Hören:** alle Angaben als Text, Warnungen zusätzlich sichtbar, Eingabe über ein Textfeld („Schreiben“).
- **Lernen (einfache Sprache):** kurze Sätze, eine Aussage pro Bildschirm.
- **Ruhe und wenig Reize:** nur die nächste Abfahrt, zuerst das Wichtigste.
- **Begleitung:** Hilfe beim Ein- und Aussteigen steht vorn.
- **Ältere:** große Schrift, Sprache statt Tippen, wenige Schritte.

Das ist das, was Snell nicht bietet: eine Antwort, die auf die Art der Einschränkung zugeschnitten ist.

### Sprachsteuerung für ältere Menschen

Ältere Menschen sprechen oft lieber, als dass sie tippen. Flowtown hat dafür einen großen Sprachknopf, Seitenwechsel per Sprache („Karte“, „Tipps“, „Einstellungen“) und Fragen in ganzen Sätzen. Das gilt ausdrücklich auch für die Gruppe „Ältere“ im Modus Einfach.

### Gemeinsame und eigene Quellen

Beide Seiten nutzen:
- Fahrplan- und Echtzeitdaten von DELFI und der Bahn (dieselbe Grundlage),
- den moBiel-Fahrplan aus dem NRW-Open-Data-Portal für Bielefeld.

Flowtown ergänzt zusätzlich **städtische Open-Data-Angaben**:
- Bielefeld: Haltestellen mit Aufzügen, Toiletten, Behindertenparkplätzen und Ampeln (aus dem städtischen Datenbestand, mit Lizenzprüfung).
- Heilbronn: Fahrplan der Stadtwerke (HNV), Baustellen und Umbauten laut Pressemitteilung, Landesdaten zur Barrierefreiheit.
- Mönchengladbach: Haltestellen aus OpenStreetMap, Parkplatz-Portal der Stadt.

Das Ergebnis: Snell zeigt die Fahrt. Flowtown zeigt zusätzlich, was am Bahnhof und auf dem Weg gilt, mit der Quelle jeder Angabe.

### Überarbeiteter Entwurf der Erstanfrage

Betreff: Kurze Frage zu einer Zusammenarbeit: Snell und Flowtown

Hallo,

ich entwickle die Prototyp-App **Flowtown** für Menschen mit Mobilitäts-, Seh- und Hörbeeinträchtigung sowie für ältere Menschen und Menschen, die Begleitung brauchen. Die App fragt beim Start die Art der Einschränkung ab und passt Hilfe und Sprache danach an, mit Sprachsteuerung und Quelle zu jeder Angabe.

Wir nutzen dieselben Grundlagen wie Sie (DELFI, Fahrplan- und Echtzeitdaten der Bahn). Flowtown ergänzt zusätzlich städtische Open-Data-Angaben zu Aufzügen, Umbauten und Haltestellen. Snell zeigt, was im Zug passiert, Flowtown, was am Bahnhof und auf dem Weg gilt.

Ich würde gern kurz mit Ihnen sprechen, ob es für einen ersten, einfachen Schritt Interesse gibt: Flowtown verlinkt bei Zugverbindungen auf Snell, Snell verweist auf Flowtown für barrierefreie Wege am Bahnhof. Ohne Datenaustausch und ohne Konto.

Hätten Sie 20 Minuten in den nächsten zwei Wochen?

Viele Grüße
[Name]
[Telefon oder E-Mail]
