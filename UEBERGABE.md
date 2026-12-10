# Torque Trade GmbH App: Gesamtübergabe

Stand: 10.12.2026. Diese Datei fasst Konzept, Entscheidungen und den aktuellen App-Stand zusammen. Ganz unten steht der vollständige Quellcode der ersten Testversion. Sie ist für die Übernahme in ein anderes Claude-Projekt gedacht, z. B. eines, in dem schon eine CRM-Abbildung liegt.

## 1. Kurzfassung

- **Firma:** Torque Trade GmbH, Autohandel mit vier Bereichen: Verkauf/Ankauf, Aufbereitung, Werkstatt, Büro. Mehrere Standorte (in der Testversion: Standort Nord und Standort Süd).
- **Ziel der App:** Jede Tätigkeit ist eine Aufgabe an einem Fahrzeug oder Kundenauftrag. Sie gehört einer Rolle und hat einen Status mit Zeitstempel. Daraus entstehen Sichtbarkeit für die Mitarbeiter und Kennzahlen für das Controlling, ohne dass jemand extra etwas erfassen muss.
- **Zweites Grundprinzip:** Jede Rückfrage und jede Entscheidung erscheint beim Empfänger als Pop-up mit Antwortvorschlägen, egal von wem sie kommt und aus welchem Bereich. Erledigt wird sie mit einem Tipp, einer Sprachnachricht oder einem kurzen Text.
- **Stand:** Die erste Testversion läuft als Web-App (eine einzelne HTML-Datei) mit Anmeldung, Rollenwahl, Beispieldaten und live geteilten Daten.
  - Test-Link: https://claude.ai/artifact/XdanJ9VV4iiN89vvXQn3Kh
  - Repository: https://github.com/ericvan8hinten-alt/Torque-Trouble- (Branch `main`, Datei `index.html`)
- **Vorbild:** Das Layout ist an die frühere Winterdienst-App angelehnt (Kacheln, Balken, Führung und Mitarbeiter). Aus Touren werden Fahrzeuge und Aufträge.

## 2. Rollen

Es gibt zwei Ebenen, Führung (F) und Mitarbeiter (M). Zum Start hat jeder Bereich 1 bis 2 Personen, weitere lassen sich ohne Umbau ergänzen. Eine Person kann mehrere Rollen haben. Jede Rolle sieht beim Start nur ihre eigenen Aufgaben des Tages.

| Bereich | Rolle | Ebene | Kernverantwortung |
|---|---|---|---|
| Übergreifend | Geschäftsführung | F | Steuerung, Geldfreigaben, Kennzahlen, Aufgaben verteilen |
| Übergreifend | Administrator | F | Separater Zugang (kein Arbeitsplatz) für Geschäftsführung oder Standortleiter: Pakete, Werte, Formeln, Rollen, Vorlagen. Wer das wird, bleibt offen. |
| Übergreifend | Standortleiter | F | Überblick über alle Bereiche, Standortaufgaben verteilen, Reihenfolge der Aufbereitung |
| Verkauf | Verkaufsleitung | F | Bestand, Preise, Ankauf, Verkaufsziele, Freigaben |
| Verkauf | Verkäufer | M | Anfragen, Probefahrten, Verträge, Übergaben |
| Verkauf | Ankauf / Bewertung | M | Fahrzeuge bewerten und einkaufen |
| Verkauf | Online-Vermarktung | M | Fotos, Inserate auf mobile.de, Preispflege |
| Aufbereitung | Aufbereiter | M | Volle Aufbereitung für Bestand und Kunden |
| Werkstatt | Werkstattleiter / Meister | F | Aufträge annehmen und planen, Teile-Rückfragen beantworten |
| Werkstatt | Mechatroniker | M | Prüfen, reparieren, dokumentieren |
| Werkstatt | Teile / Lager | M | Teile bestellen, Wareneingang buchen |
| Übergreifend | Büro / Verwaltung | M | Zulassung, Rechnungen, Dokumente |
| Übergreifend | Betriebshelfer | M | Standort fit halten: Müll, Kaffeemaschine, Ordnung |

Eine Kundenansicht (z. B. „Ihr Auto wird repariert“) ist vorgesehen, kommt aber erst in einer späteren Phase.

## 3. Bedienkonzept

- **Nur zwei Ebenen:** Startbildschirm der Rolle und Fahrzeugakte. Es gibt keine Untermenüs, ein fester Home-Knopf ist unten. Kein Bildschirm ohne nächsten Schritt: Jede Ansicht endet in „Erledigt“, „Weitergeben“ oder „Rückfrage“.
- **Startbildschirm:** vier Kacheln im 2×2-Raster, darunter die Fahrzeuge als breite Balken, ganz unten ein Balken für den dringendsten Fall.
- **Kacheln:** Auf jeder Kachel stehen nur die nächste Aktion, eine Zahl oder ein kurzer Status. Ein Tipp schiebt die Details von unten hoch. Beim Schließen bleibt man an derselben Stelle.
- **Balken unten:** Die Führung hat „Jetzt reagieren“ (offene Freigaben, abgelaufene Zeituhren), Mitarbeiter haben „Soforthilfe“ (dringende Frage an die Leitung). Der Balken führt direkt zum Fall, nie in ein Menü.
- **Fahrzeugbalken:** über die volle Breite, mit Fahrzeug, Station, zuständiger Person, Fortschritt über alle Stationen und Status. Die Auftragsart steht als kleines Kennzeichen daneben: Bestand, Kunde Werkstatt oder Kunde Aufbereitung.
- **Statusfarben:** Lila heißt geplant, Grün läuft, Gelb braucht Aufmerksamkeit, Rot ist blockiert oder dringend. Eine Farbe steht nie allein, immer mit Klartext.
- **Handlungsbedarf-Leiste:** oben auf jedem Startbildschirm, mit der Zahl dessen, was auf mich wartet. Leer heißt: alles erledigt.
- **Standortwahl:** Standortleiter und Geschäftsführung wählen über den Kacheln einen Standort oder „Alle Standorte“.
- **Keine zweite Liste:** Solange der Status am Fahrzeugbalken reicht, gibt es keine zusätzliche Aufgaben- oder Fahrzeugliste.
- **Nachweis:** Foto und Uhrzeit sind der Arbeitsnachweis.
- **Mobil zuerst:** große Knöpfe, Kamera, FIN-Scan und Spracheingabe direkt eingebaut.

### Kacheln je Rolle

| Rolle | Kachel 1 | Kachel 2 | Kachel 3 | Kachel 4 | Balken unten |
|---|---|---|---|---|---|
| Geschäftsführung | Cockpit (5 Ampeln) | Freigaben | Bestand und Marge | Auswertung | Jetzt reagieren |
| Administrator | Pakete und Leistungen | Werte und Formeln | Rollen und Rechte | Feste Aufgaben und Vorlagen | Jetzt reagieren |
| Standortleiter | Tageslage aller Bereiche | Fahrzeuge im Fluss | Team und Anwesenheit | Standortaufgaben verteilen | Jetzt reagieren |
| Verkaufsleitung | Bestand nach Status | Standtage und Preise | Ankauf und Freigaben | Verkaufsziel | Jetzt reagieren |
| Werkstattleiter | Werkstattplan | Rückfragen mit Zeituhr | Teile und Sperren | Kundenaufträge | Jetzt reagieren |
| Verkäufer | Meine Anfragen | Termine heute | Verträge und Übergaben | Mein Bestand | Soforthilfe |
| Ankauf / Bewertung | Bewertungsanfragen | Angebote in Freigabe | Neuer Ankauf (FIN-Scan) | Meine Ankäufe | Soforthilfe |
| Online-Vermarktung | Fotos fällig | Inserate mobile.de | Preisalarme | Online-Status | Soforthilfe |
| Aufbereiter | Mein Fahrzeug jetzt | Tagesliste | Mangel und Rückfrage | Meine Woche und Punkte | Soforthilfe |
| Mechatroniker | Mein Auftrag jetzt | Befund und Kostenvoranschlag | Teile und Rückfragen | Erledigt und Nacharbeit | Soforthilfe |
| Teile / Lager | Bestellen | Wareneingang heute | Gesperrte Autos | Lieferanten | Soforthilfe |
| Büro / Verwaltung | Zulassungen | Rechnungen | Belege zuordnen | Fehlende Dokumente | Soforthilfe |
| Betriebshelfer | Meine Aufgaben heute | Standort-Checkliste | Rückfrage | Meine Woche und Punkte | Soforthilfe |

## 4. Arbeitstag

1. **Ankommen:** Der Mitarbeiter checkt in der App ein, die Gesamtarbeitszeit startet.
2. **Überblick:** Die Kacheln zeigen, was heute wartet, sortiert nach Dringlichkeit.
3. **Abarbeiten:** Jede Aufgabe hat Start und Fertig. Die Aufgabenzeit läuft innerhalb der Gesamtarbeitszeit.
4. **Feierabend:** Der Check-out beendet die Gesamtarbeitszeit. Offene Aufgaben bleiben für den nächsten Tag sichtbar.

Der Standortleiter sieht parallel alle Bereiche mit offenen und erledigten Aufgaben.

## 5. Fahrzeug-Lebenszyklus (Stationen)

Der Status des Fahrzeugs ist das Rückgrat der App. Jeder Wechsel schließt eine Aufgabe ab und legt automatisch die nächste für die zuständige Rolle an (Übergabe-Ping, keine Telefonkette).

- **Bestandsfahrzeug:** Ankauf (Ankauf) → Eingangsprüfung (Werkstattleiter) → Reparatur (Mechatroniker) → Aufbereitung (Aufbereiter) → Fotos & Inserat (Online) → Online (Verkäufer) → Reserviert (Verkäufer) → Verkauft · Zulassung (Büro) → Übergabe (Verkäufer) → Abgeschlossen
- **Kunde Werkstatt:** Annahme (Werkstattleiter) → Prüfung (Mechatroniker) → Kostenvoranschlag (Werkstattleiter) → Reparatur (Mechatroniker) → Qualitätscheck (Werkstattleiter) → Rechnung & Abholung (Büro) → Abgeschlossen
- **Kunde Aufbereitung:** Annahme → Aufbereitung (Aufbereiter) → Rechnung & Abholung (Büro) → Abgeschlossen

Meldet die Aufbereitung einen Mangel und der Meister antwortet „Reparieren“, springt das Fahrzeug zurück in die Werkstatt und wird als Nacharbeit markiert. Jeder Status zählt Tage, daraus entstehen Standzeit und Durchlaufzeit je Bereich. Interne Aufträge und Kundenaufträge laufen über dieselbe Auftragskarte, im Controlling aber getrennt (interne Kosten gegenüber Umsatz).

## 6. Tätigkeiten je Bereich (Kurzform)

**Ankauf / Bewertung:** Fahrzeug bewerten (Fahrzeugakte per FIN-Scan, Fotos, Schäden, geschätzte Reparatur- und Aufbereitungskosten; die App zeigt Zielverkaufspreis und Marge). Das Ankaufsangebot geht als Freigabe an die Verkaufsleitung. Nach dem Ankauf wird der Kaufvertrag hochgeladen, der Status springt auf Eingangsprüfung, und die Aufgabe für die Werkstatt entsteht automatisch.

**Verkäufer:** Anfragen bearbeiten (Lead-Karte mit Antwortfrist, z. B. 2 Stunden, Vorlage-Antwort, Ergebnis Termin, Angebot oder kein Interesse). Probefahrt mit Führerschein-Foto, Vereinbarung und km-Stand vorher/nachher. Reservieren mit Anzahlung und Ablaufdatum. Kaufvertrag aus Fahrzeugdaten erzeugen und digital unterschreiben: „Verkauft“ löst Zulassung und Übergabe-Checkliste aus. Übergabe mit Checkliste (Schlüssel, Papiere, Tank, Fotos) und Unterschrift, danach automatische Bewertungsanfrage.

**Online-Vermarktung:** Die Aufgabe „Fotos und Inserat“ entsteht bei „Aufbereitet“: Foto-Checkliste (z. B. 20 Perspektiven), Text aus der Ausstattung, Status auf „Online“. Preisalarm nach festen Standtagen, Vorschlag zur Preissenkung, Freigabe durch die Verkaufsleitung.

**Verkaufsleitung:** Prüft täglich den Bestand nach Status, gibt Preissenkungen, jede Ausgabe und jedes Ankaufsangebot frei und verteilt Leads ohne Antwort neu.

**Aufbereiter:** Arbeitet eine sortierte Tagesliste ab (Reihenfolge legt der Standortleiter morgens fest). Fahrzeug übernehmen mit „Start“ (Stempeluhr, Vorher-Fotos). Paket-Checkliste abhaken, wobei Pflichtpunkte den Abschluss blockieren. Mangel mit Foto melden, Smart Repair und Material erfassen. Fertigmelden mit Nachher-Fotos löst die Foto-Aufgabe aus. Zum Start gibt es nur ein Paket, die volle Aufbereitung. Neue Pakete legt der Administrator an. Kundenaufbereitung läuft mit Termin, Annahmeprotokoll, Rechnung und SMS „Abholbereit“.

**Werkstattleiter / Meister:** Plant die Eingangsprüfung (Auftrag entsteht automatisch beim Ankauf) und nimmt Kundenaufträge mit Annahmeprotokoll, Fotos, km-Stand und Unterschrift an. Der Kostenvoranschlag wird vom Kunden (per Link) oder intern von der Verkaufsleitung freigegeben. Abschluss mit Qualitätscheck, Rechnung ans Büro und SMS an den Kunden.

**Mechatroniker:** Prüfliste auf dem Tablet mit Befund-Ampel (ok, bald, sofort) und Foto. Reparieren mit Start, Stempeluhr, Teilezuordnung und Fertig. „Wartet auf Teil“ pausiert die Stempeluhr, der Grund wird ausgewertet.

**Teile / Lager:** Teile aus dem Auftrag bestellen (Lieferant, Preis, Liefertermin). Wareneingang per Lieferschein-Scan: Der Auftrag springt von „Wartet“ auf „Bereit“, der Mechatroniker wird benachrichtigt.

**Büro / Verwaltung:** Zulassung und Abmeldung (entsteht bei „Verkauft“). Rechnungen aus Auftragspositionen erzeugen. Eingangsrechnungen fotografieren und dem richtigen Fahrzeug und der Kostenart zuordnen. Eine Dokumenten-Ampel in der Fahrzeugakte zeigt, ob Brief, Serviceheft und Gutachten da sind.

**Geschäftsführung:** Tages-Cockpit mit Ampeln. Jede Ausgabe kommt als Schnell-Frage aufs Handy (Ja, Nein, Kommentar). Monatsauswertung je Bereich mit Export für den Steuerberater.

**Betriebshelfer und Standortaufgaben:** Geschäftsführung und Standortleiter verteilen feste Aufgaben aus einer Vorlagenliste (Müll, Halle fegen, Kaffeemaschine). Das geht einmalig oder wiederkehrend (täglich, Wochentag, Uhrzeit) oder als Freitext. Abhaken mit optionalem Foto. Standortaufgaben zählen für Tagesquest und Punkte.

## 7. Handlungsbedarf und Kommunikation

- Alles, was eine andere Abteilung erledigen oder beantworten muss, ist ein Handlungsbedarf am Fahrzeug, nie eine lose Nachricht.
- **Rückfrage am Fahrzeug:** „Frage an …“, Abteilung wählen, dann Text, Sprachnachricht oder Foto. Die Antwort kommt per Tipp (Ja, Nein, Termin, Text). Beim Empfänger erscheint sie sofort als Pop-up.
- **Antwortvorschläge je Art:** Ausgabe: Freigeben, Ablehnen, Rückruf. Mangel: Reparieren, So lassen, Rückruf. Teile: Teil ist auf Lager, Bestellt morgen da, Komme vorbei. Soforthilfe: Komme sofort, In 10 Minuten, Ruf mich an.
- **Eskalation:** Jede Rückfrage hat eine sichtbare Zeituhr. Teile-Rückfragen der Werkstatt an den Werkstattleiter müssen innerhalb von **10 Minuten** beantwortet sein. Die Zeiten der anderen Arten stellt der Administrator ein. Läuft die Zeit ab, geht die Frage zusätzlich an Standortleiter und Geschäftsführung.
- **Teile-Sperre:** Ein Fahrzeug kommt erst in den Werkstattplan, wenn alle Teile bestätigt, bestellt oder angekommen sind.
- **Geld immer per Freigabe:** Alles, was Geld kostet, ist eine Schnell-Frage an den Chef oder den Werkstattleiter, ohne Betragsgrenze.
- **Verlauf:** Die Fahrzeugakte zeigt alle Rückfragen chronologisch. Die Reaktionszeit fließt ins Controlling.
- **Entscheidungen bleiben bei der Führung:** Die App bündelt Meldungen und erinnert an fehlende Antworten. Verbindliche Entscheidungen trifft die zuständige Führungsrolle.

## 8. Controlling: fünf Ampeln im Cockpit

| Kennzahl | Bereich | Berechnung | Warnung, wenn |
|---|---|---|---|
| Standtage je Fahrzeug | Verkauf | Ankauf bis Verkauft | Standtage-Limit des Fahrzeugs überschritten |
| Durchlaufzeit bis online | Werkstatt, Aufbereitung | Angekauft bis Online | Ziel-Durchlaufzeit überschritten |
| Rohertrag je Fahrzeug | Gesamt | Verkaufspreis − Einkauf − Teile − Aufbereitung − Fremdleistung | Mindestmarge unterschritten |
| Offener Handlungsbedarf | Alle | Überfällige Aufgaben, unbeantwortete Rückfragen | Zeituhr einer Rückfrage abgelaufen |
| Umsatz Kundenaufträge | Werkstatt, Aufbereitung | Summe der Rechnungen | Monatsziel nicht erreicht |

Ein Tipp auf eine Ampel öffnet direkt die betroffenen Fahrzeuge. Zielwerte stellt man je Fahrzeug per Schieberegler ein (Standtage-Limit, Ziel-Durchlaufzeit, Mindestmarge), vorbelegt mit Standardwerten. Wird ein Wert gerissen, entsteht automatisch ein Handlungsbedarf, z. B. „BMW 320d: Marge reicht nicht mehr, Preis prüfen“. Weitere Werte sammelt die App im Hintergrund und zeigt sie nur im Monatsbericht: Antwortzeit auf Anfragen, Ist- gegen Plan-Zeit, Wartezeit auf Teile, Materialkosten und offene Posten. Die Auswertung folgt dem Winterdienst-Bericht: ein Gesamtbericht mit getrennten Abschnitten für Bestand, Kundenaufträge und Nacharbeit, jeweils mit Soll- und Ist-Zeiten.

Datenfelder jeder Aufgabe: Bezug (Fahrzeug mit FIN und interner Nummer, oder Kundenauftrag), Rolle/Person, Status (Offen, In Arbeit, Wartet, Erledigt), Zeiten (Start, Ende, Plan, Ist), Kosten (Material, Teile, Fremdleistung, Arbeitszeit), Fotos/Belege, Priorität/Frist.

## 9. Spielprinzip

- Jedes Auto ist eine Mission mit Fortschrittsbalken über alle Stationen.
- Tagesquest „Heute 8 Aufgaben“ als Fortschrittsring.
- Punkte für Tempo und Qualität: in Plan-Zeit erledigt, Rückfrage schnell beantwortet, keine Nacharbeit. Die Punkte zählen fürs Team und lassen sich in den Einstellungen an echte Prämien koppeln.
- Team-Ziel der Woche (z. B. 12 Autos verkaufsbereit) als gemeinsamer Balken.
- Abzeichen, z. B. „10 Fahrzeuge ohne Nacharbeit“ oder „Alle Anfragen unter 1 Stunde beantwortet“.
- Kurze Animation beim Abschluss. „Auto verkauft“ erscheint für alle sichtbar.
- Leitplanke: Spielelemente verdecken nie eine Aufgabe.

## 10. Administration (ohne Programmierung)

Pakete und Leistungen (Name, Checkliste, Plan-Zeit, Preis), Standardwerte (Standtage-Limit, Ziel-Durchlaufzeit, Mindestmarge, Monatsziel), Formel Rohertrag (welche Kosten abgezogen werden), Zeituhren je Rückfrageart, feste Standortaufgaben, Personen und Rollen sowie Punkte und Prämien. Jede Änderung wird mit Person und Zeitpunkt protokolliert.

## 11. Entscheidungen vom 10.12.2026

| Thema | Entscheidung |
|---|---|
| Rollen und Layout | Kacheln und Rollen mit Führung und Mitarbeitern aus der Winterdienst-App übernehmen |
| Mitarbeiterzahl | Je Bereich 1 bis 2 Personen zum Start, beliebig skalierbar |
| Leistungsumfang | Kaufen, verkaufen, reparieren, aufbereiten, auch für Kundenfahrzeuge |
| Aufbereitungspakete | Zum Start nur volle Aufbereitung, neue Pakete legt der Administrator an |
| Schnittstellen | mobile.de. Buchhaltung über lexoffice sowie Automatisierung über Cloud und n8n kommen nach der App selbst |
| Freigaben | Alles mit Geld per Schnell-Frage, ohne Betragsgrenze |
| Arbeitszeit | Check-in am Standort für die Gesamtarbeitszeit, dazu Zeit je Aufgabe. Der Standortleiter sieht alle Bereiche |
| Zielwerte | Je Fahrzeug per Schieberegler. Standardwerte, Formeln und Faktoren pflegt der Administrator |
| Belohnung | Team-Punkte und echte Prämien, beides einstellbar |
| Eskalation | Pop-ups mit Antwortvorschlägen, Zeituhr je Rückfrage, Teile-Info innerhalb von 10 Minuten, Autos ohne bestätigte Teile nicht in die Werkstatt |
| Anpassbarkeit | Separater Admin-Zugang für Geschäftsführung oder Standortleiter |
| Standortaufgaben | Neue Rolle Betriebshelfer. Feste und wiederkehrende Aufgaben, verteilt von Geschäftsführung und Standortleiter |
| Kundenansicht | Vorgesehen, nicht in der ersten Version |

## 12. App-Stand der ersten Testversion

**Technik:** eine einzelne Datei `index.html` (HTML, CSS, JavaScript, ohne Framework und ohne Build-Schritt). Sie läuft in zwei Modi:
- **Geteilt:** Als Claude-Artifact veröffentlicht, speichert die App die Daten in der Artifact-Datenbank (`claude.use("db")`). Sie sind dann live für alle eingeladenen Personen geteilt. Die Anmeldung erkennt Personen über ihr Claude-Konto wieder (`claude.use("user")`). Spracheingabe geht über `claude.use("dictation")`, wo der Browser es erlaubt.
- **Lokal:** Außerhalb von Claude (direkt geöffnet oder über GitHub Pages) speichert die App alles im Browser des Geräts (localStorage). Die Daten sind dann nicht geteilt.

**Einladen:** Am Artifact unter „Teilen“ die E-Mail-Adresse eintragen und mindestens die Rolle „Mitwirkender“ (Contributor) vergeben. Über einen öffentlichen Link kann man nur zuschauen.

**Umgesetzt:**
- Registrierung mit Name, Rolle(n) und Standort und automatische Wiedererkennung. Neue Mitarbeiter übernehmen in der Testphase die Beispiel-Aufgaben einer erfundenen Person mit derselben Rolle.
- Rollenwahl bei mehreren Rollen und Admin-Zugang nur für Geschäftsführung und Standortleiter.
- Alle 13 Rollensichten mit je 4 Kacheln, Fahrzeugbalken, Handlungsbedarf-Leiste, Tagesquest und Team-Ziel.
- Fahrzeugakte mit Stationen, Status, Kosten und Rohertrag, Schiebereglern, Teilen, Dokumenten-Ampel, Verlauf und den Aktionen Start/Pause, Station fertig und „Frage an …“.
- Pop-ups für Rückfragen und Freigaben mit Antwortvorschlägen, Freitext, Mikrofon, „Später“ und Rückmeldung der Antwort an den Fragenden.
- Zeituhr mit Countdown und automatischer Eskalation an Standortleiter und Geschäftsführung.
- Wirkung der Antworten: Mangel „Reparieren“ schickt das Auto zurück in die Reparatur, Preis-Freigabe senkt den Verkaufspreis, Kostenvoranschlag erhöht die Teilekosten, Teile-Antwort aktualisiert den Teilestatus.
- Teile-Sperre, Bestellen und Wareneingang, Lieferantenübersicht.
- Check-in und Check-out mit Arbeitszeit, Aufgabenzeit (Ist-Stunden) je Fahrzeug.
- Cockpit mit 5 Ampeln, die man aufklappen kann, und eine Auswertung mit Soll/Ist für Bestand, Kunden und Nacharbeit.
- Standortaufgaben verteilen (Vorlage oder Freitext, Person, Wiederholung) und abhaken.
- Neuer Ankauf als Formular mit Freigabe an die Verkaufsleitung, Leads mit Ergebnis, Termine, Belege zuordnen, Rechnung „an lexoffice“ (simuliert).
- Punkte, Abzeichen, Rangliste und Prämienschalter.
- Admin: Pakete, Standardwerte, Formel, Zeituhren, Rollen je Person, neue Person, Vorlagen, Punkte, Änderungsprotokoll, „Demo zurücksetzen“ (registrierte Mitarbeiter bleiben erhalten).

**Noch simuliert oder offen:**
- lexoffice- und mobile.de-Schnittstellen (nur Knöpfe mit Verlaufseintrag), n8n-Automatisierung.
- FIN-Scan per Kamera (FIN wird eingetippt), Fotos werden nur ausgewählt und nicht gespeichert, keine Push-Nachrichten aufs Handy, keine SMS an Kunden.
- Digitale Unterschrift, Vertragserzeugung, Paket-Checkliste mit Pflichtpunkten beim Aufbereiter.
- Eigene Anmeldung unabhängig von Claude, eigenes Backend und Hosting für den Echtbetrieb.
- Kundenansicht.
- Verbindung zur bestehenden CRM-Abbildung (siehe 14).

## 13. Datenmodell der Testversion

Die Daten liegen in Sammlungen mit je einem Dokument pro Eintrag:

- `cfg/main`: Einstellungen: `packages[] {name,h,price,check[]}`, `limitDays`, `zielDays`, `minMarge`, `monthGoal`, `weekGoal`, `soldGoal`, `timers {teile,geld,kv,mangel,preis,ankauf,frage,hilfe}` (Minuten), `points {task,fast,bonus,bonusText}`, `formula {teile,aufb,fremd}`, `fixed[]` (Standortaufgaben-Vorlagen), `suppliers[]`
- `staff/{id}`: Person: `name`, `roles[]`, `loc`, `uid` (Konto-ID), `real` (registriert), `points`, `done`, `doneDay`, `fast`, `checkin`, `workedMin`, `noRework`
- `veh/{id}`: Fahrzeug oder Kundenauftrag: `nr`, `model`, `fin`, `km`, `kind` (bestand, kw, ka), `loc`, `stage` (Index der Station), `state` (plan, run, warn, block), `note`, `owner`, `ek`, `vk`, `teile`, `aufb`, `fremd`, `limitDays`, `zielDays`, `minMarge`, `ankauf`, `online`, `planH`, `istH`, `parts[] {name,state,price,sup}`, `docs {brief,serviceheft,gutachten}`, `hist[] {ts,who,text}`, `customer`, `amount`, `rework`, `runBy`, `runStart`, `order`, `invoice`
- `ask/{id}`: Rückfrage oder Freigabe: `kind` (teile, geld, kv, mangel, preis, ankauf, frage, hilfe), `from`, `fromP`, `to` (Rolle), `veh`, `text`, `opts[]`, `amount`, `created`, `min`, `answer`, `answeredBy`, `answeredAt`, `how`, `seen`
- `task/{id}`: Aufgabe: `kind` (site, lead, termin, beleg), `title`, `who`, `loc`, `rec` (Wiederholung), `doneAt`, `veh`, `result`, `at`, `amount`
- `feed/{id}`: Meldungen an alle, z. B. „Auto verkauft“
- `log/{id}`: Änderungsprotokoll des Admins

Zeitangaben sind Millisekunden-Zeitstempel. Status und Warnungen (Standtage, Marge, Durchlaufzeit, Teile-Sperre) werden beim Anzeigen aus den Daten berechnet.

## 14. Hinweise für die Zusammenführung mit der CRM-Abbildung

- **Gemeinsame Schlüssel:** Fahrzeug (FIN und interne Nummer), Kunde (Kundenauftrag `customer`), Mitarbeiter und Rolle. Leads (`task.kind = lead`) und Kundenaufträge sind die natürlichen Berührungspunkte zum CRM.
- **Vorschlag:** Das CRM bleibt führend für Kunden und Leads. Die Arbeits-App ist führend für Fahrzeugstatus, Aufgaben, Rückfragen, Zeiten und Kosten. Ein Lead aus dem CRM wird in der App zur Lead-Karte beim Verkäufer, und das Ergebnis (Termin, Angebot, kein Interesse) geht zurück ins CRM.
- **Gleiche Statusfarben und Begriffe** in beiden Teilen verwenden: lila geplant, grün läuft, gelb Aufmerksamkeit, rot blockiert.
- **Reihenfolge der Schnittstellen laut Entscheidung:** erst die App selbst, dann mobile.de, danach lexoffice und die Automatisierung über n8n.

## 15. Quellcode der Testversion (index.html)

Die folgende Datei ist vollständig. Als `index.html` gespeichert, läuft sie im Browser, lokal mit Daten nur auf dem Gerät. In Claude als Artifact veröffentlicht, braucht sie die Fähigkeiten `db`, `user` und `dictation`.

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Torque Trade App</title>
<meta name="claude:search" content="Arbeits-App für einen Autohandel mit Werkstatt und Aufbereitung. Man registriert sich mit Name, Rolle und Standort, wählt eine Rolle, sieht vier Kacheln, Fahrzeuge als Balken mit Statusfarben und beantwortet Rückfragen und Freigaben als Pop-up mit Antwortvorschlägen. Dazu Check-in, Zeiterfassung, Cockpit mit fünf Ampeln, Punkte, Tagesquest und ein Admin-Bereich. Ähnlich einem Dealer-Management-System oder Werkstattplaner.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Barlow:wght@400;500;600;700&family=Barlow+Semi+Condensed:wght@600;700&display=swap" rel="stylesheet">
<style>
/* VOICE work tool for a car yard, everyday, calm and quick
   IDEA the job ticket and the dashboard of a car: stations, gauges, warning lights
   PICTURE the role's own 2x2 tiles and the vehicle bars with station progress
   COLOUR graphite header band, white ground, torque blue accent; status lila/grün/gelb/rot always with words
   TYPE Barlow Semi Condensed for titles and numbers, Barlow for text
   LAYOUT one phone column (max 560px) centred on larger screens; sheets slide up from below */
:root{color-scheme:light dark;
--bg:light-dark(#ffffff,#111316);--panel:light-dark(#f1f2f5,#1b1e23);--panel2:light-dark(#e6e8ec,#252930);
--ink:light-dark(#16181c,#eef0f3);--mute:light-dark(#5b616b,#a3a9b3);--line:light-dark(#d9dce2,#30353d);
--acc:light-dark(#1f45e6,#7d97ff);--accink:#fff;--head:#16181c;
--lila:light-dark(#6d28d9,#b69cff);--lilab:light-dark(#efe8fd,#2a2140);
--gruen:light-dark(#15803d,#5fd38b);--gruenb:light-dark(#e3f5e9,#16301f);
--gelb:light-dark(#8a5a00,#f2c54b);--gelbb:light-dark(#fdf1c9,#352c10);
--rot:light-dark(#c01c1c,#ff7b7b);--rotb:light-dark(#fde4e4,#3a1717)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 Barlow,system-ui,sans-serif;overflow-x:clip}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.app{max-width:560px;margin:0 auto;min-height:100%;display:flex;flex-direction:column;padding-bottom:150px}
h1,h2,h3,.num{font-family:"Barlow Semi Condensed",Barlow,system-ui,sans-serif;letter-spacing:-.01em;margin:0}
.top{background:var(--head);color:#f4f5f7;padding:12px 16px 14px}
.toprow{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.brand{font-family:"Barlow Semi Condensed",system-ui,sans-serif;font-weight:700;font-size:20px;flex:1}
.brand small{display:block;font:500 13px Barlow,system-ui,sans-serif;color:#aeb4be}
.tbtn{background:#2a2e35;border:0;color:#f4f5f7;border-radius:10px;padding:8px 12px;min-height:40px;font-weight:600;font-size:14px}
.tbtn.on{background:#1f7a3f}
.who{display:flex;gap:10px;align-items:center;margin-top:10px;flex-wrap:wrap}
.who h1{font-size:28px;line-height:1.05;flex:1}
.who .sub{font-size:14px;color:#c4c9d1}
.locsel{background:#2a2e35;color:#fff;border:0;border-radius:10px;padding:8px 10px;min-height:40px;font-size:15px}
.need{display:flex;align-items:center;gap:12px;margin:12px 16px 0;padding:12px 14px;border-radius:14px;background:var(--rotb);color:var(--rot);border:0;width:calc(100% - 32px);text-align:left;font-weight:600}
.need.ok{background:var(--gruenb);color:var(--gruen)}
.need .num{font-size:28px;min-width:1.4em}
.quest{display:grid;grid-template-columns:auto 1fr;gap:12px;align-items:center;margin:12px 16px 0}
.ring{width:58px;height:58px}
.qtext{font-size:14px;color:var(--mute)}
.qtext b{color:var(--ink);font-size:16px}
.bar{height:8px;border-radius:5px;background:var(--panel2);overflow:hidden;margin-top:5px}
.bar i{display:block;height:100%;background:var(--acc);border-radius:5px}
.tiles{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:10px;padding:14px 16px 4px}
.tile{background:var(--panel);border:0;border-radius:16px;padding:14px;text-align:left;min-height:122px;display:flex;flex-direction:column;gap:4px;position:relative}
.tile:active{transform:scale(.98)}
.tile h3{font-size:17px;line-height:1.15}
.tile .num{font-size:34px;line-height:1;margin-top:auto;font-weight:700}
.tile .nx{font-size:13.5px;color:var(--mute);line-height:1.3}
.tile .dot{position:absolute;top:12px;right:12px;width:12px;height:12px;border-radius:50%}
.sec{display:flex;justify-content:space-between;align-items:baseline;padding:16px 16px 6px}
.sec h2{font-size:20px}.sec span{font-size:13px;color:var(--mute)}
.vlist{display:flex;flex-direction:column;gap:8px;padding:0 16px}
.vbar{display:grid;grid-template-columns:44px minmax(0,1fr);gap:10px;align-items:center;background:var(--panel);border:0;border-radius:14px;padding:10px 12px;text-align:left;width:100%;border-left:6px solid var(--c,var(--line))}
.vbar svg{width:44px;height:26px}
.vt{font-weight:700;line-height:1.2}
.vs{font-size:13.5px;color:var(--mute);line-height:1.3;margin:2px 0 4px}
.vbar .pill{white-space:normal}
.steps{display:flex;gap:2px;margin-top:6px}.steps i{flex:1;height:5px;border-radius:3px;background:var(--panel2)}.steps i.d{background:var(--c,var(--acc))}.steps i.n{background:color-mix(in srgb,var(--c,var(--acc)) 45%,var(--panel2))}
.pill{display:inline-flex;align-items:center;gap:6px;padding:4px 9px;border-radius:999px;font-size:13px;font-weight:600;white-space:nowrap;background:var(--pb);color:var(--pc)}
.pill::before{content:"";width:8px;height:8px;border-radius:50%;background:currentColor}
.s-plan{--c:var(--lila);--pc:var(--lila);--pb:var(--lilab)}.s-run{--c:var(--gruen);--pc:var(--gruen);--pb:var(--gruenb)}.s-warn{--c:var(--gelb);--pc:var(--gelb);--pb:var(--gelbb)}.s-block{--c:var(--rot);--pc:var(--rot);--pb:var(--rotb)}
.tag{font-size:12px;font-weight:600;padding:2px 7px;border-radius:6px;background:var(--panel2);color:var(--mute);white-space:nowrap}
.empty{padding:14px;border-radius:14px;background:var(--panel);color:var(--mute);font-size:15px}
.dock{position:fixed;left:0;right:0;bottom:0;z-index:20;padding:10px 16px calc(10px + env(safe-area-inset-bottom,0px));background:linear-gradient(transparent,var(--bg) 30%)}
.dock .in{max-width:528px;margin:0 auto;display:grid;grid-template-columns:56px minmax(0,1fr);gap:8px}
.home{border:0;border-radius:14px;background:var(--panel2);min-height:56px;display:grid;place-items:center}
.home svg{width:24px;height:24px}
.urg{border:0;border-radius:14px;min-height:56px;font-weight:700;font-size:17px;color:#fff;background:var(--rot);display:flex;align-items:center;justify-content:center;gap:10px;padding:0 14px}
.urg.calm{background:#2f6b45}.urg.help{background:var(--acc)}
.urg small{font-weight:500;font-size:13px;opacity:.9}
.veil{position:fixed;inset:0;background:rgba(10,12,16,.45);z-index:30;display:none}
.veil.on{display:block}
.sheet{position:fixed;left:0;right:0;bottom:0;z-index:31;max-width:560px;margin:0 auto;background:var(--bg);border-radius:20px 20px 0 0;max-height:88%;display:none;flex-direction:column;box-shadow:0 -8px 30px rgba(0,0,0,.25)}
.sheet.on{display:flex;animation:up .22s ease-out}
@keyframes up{from{transform:translateY(40px)}}
@media(prefers-reduced-motion:reduce){.sheet.on,.pop.on{animation:none}.burst{display:none}}
.shead{display:flex;align-items:center;gap:10px;padding:14px 16px 10px;border-bottom:1px solid var(--line)}
.shead h2{flex:1;font-size:22px;line-height:1.1}
.x{border:0;background:var(--panel2);border-radius:12px;min-width:44px;min-height:44px;font-size:15px;font-weight:600;padding:0 12px}
.sbody{overflow-y:auto;padding:12px 16px 20px;display:flex;flex-direction:column;gap:10px}
.sfoot{display:flex;gap:8px;padding:10px 16px calc(12px + env(safe-area-inset-bottom,0px));border-top:1px solid var(--line);flex-wrap:wrap}
.btn{border:0;border-radius:12px;min-height:48px;padding:0 16px;font-weight:700;background:var(--panel2)}
.btn.p{background:var(--acc);color:var(--accink)}.btn.g{background:#1f7a3f;color:#fff}.btn.r{background:var(--rot);color:#fff}
.btn.sm{min-height:40px;padding:0 12px;font-size:14px}
.grow{flex:1}
.row{display:flex;gap:10px;align-items:center;background:var(--panel);border-radius:14px;padding:10px 12px;flex-wrap:wrap}
.row .grow{min-width:150px}
.row .t{font-weight:700}.row .m{font-size:13.5px;color:var(--mute)}
.lbl{font-size:13.5px;font-weight:600;color:var(--mute);margin-bottom:4px;display:block}
input[type=text],input[type=number],select,textarea{width:100%;font-size:16px;border:1px solid var(--line);background:var(--bg);border-radius:10px;padding:10px 12px;min-height:46px}
textarea{min-height:70px;resize:vertical}
input[type=range]{width:100%;accent-color:var(--acc);height:32px}
.grid2{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:8px}
.kv{background:var(--panel);border-radius:12px;padding:9px 11px}.kv b{display:block;font-size:13px;color:var(--mute);font-weight:500}.kv span{font-weight:700;white-space:nowrap}
.mission{display:flex;gap:4px;overflow-x:auto;padding-bottom:4px}
.st{flex:1 0 66px;text-align:center;font-size:12px;color:var(--mute);line-height:1.2}
.st i{display:block;height:8px;border-radius:4px;background:var(--panel2);margin-bottom:5px}
.st.d i{background:var(--c)}.st.n{color:var(--ink);font-weight:700}.st.n i{background:var(--c);box-shadow:0 0 0 3px color-mix(in srgb,var(--c) 30%,transparent)}
.hist{font-size:14px;border-left:3px solid var(--line);padding-left:10px;display:flex;flex-direction:column;gap:6px}
.hist div b{font-weight:600}.hist small{color:var(--mute)}
.chips{display:flex;gap:6px;flex-wrap:wrap}
.chip{border:1px solid var(--line);background:var(--bg);border-radius:999px;padding:8px 14px;min-height:42px;font-weight:600;font-size:15px}
.chip.on{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.pop{position:fixed;left:12px;right:12px;top:50%;transform:translateY(-50%);z-index:41;max-width:500px;margin:0 auto;background:var(--bg);border-radius:20px;box-shadow:0 20px 60px rgba(0,0,0,.4);display:none;max-height:92%;overflow-y:auto}
.pop.on{display:block;animation:popin .2s ease-out}
@keyframes popin{from{transform:translateY(-46%) scale(.96);opacity:.3}}
.popveil{position:fixed;inset:0;background:rgba(10,12,16,.6);z-index:40;display:none}.popveil.on{display:block}
.ph{padding:16px 16px 10px;display:flex;gap:10px;align-items:flex-start}
.ph h2{font-size:21px;line-height:1.15;flex:1}
.pb{padding:0 16px 16px;display:flex;flex-direction:column;gap:10px}
.ptext{font-size:18px;line-height:1.35;font-weight:500}
.sugg{display:grid;gap:8px}
.sugg .btn{min-height:54px;font-size:17px;text-align:left;padding:0 16px}
.timer{display:flex;align-items:center;gap:10px;font-weight:700;font-size:15px}
.timer .bar{flex:1;margin:0}
.reply{display:grid;grid-template-columns:minmax(0,1fr) auto auto;gap:6px}
.mic{min-width:48px}.mic.live{background:var(--rot);color:#fff}
.amp{display:grid;grid-template-columns:18px minmax(0,1fr) auto;gap:10px;align-items:center;background:var(--panel);border-radius:14px;padding:12px;border:0;width:100%;text-align:left}
.amp .l{width:18px;height:18px;border-radius:50%;background:var(--c)}
.amp .v{font-family:"Barlow Semi Condensed",system-ui,sans-serif;font-weight:700;font-size:20px;white-space:nowrap}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:96px;z-index:50;background:var(--head);color:#fff;padding:12px 18px;border-radius:14px;font-weight:600;box-shadow:0 8px 24px rgba(0,0,0,.3);display:none;max-width:92%;text-align:center}
.toast.on{display:block}
.burst{position:fixed;inset:0;pointer-events:none;z-index:60;display:grid;place-items:center}
.burst div{font-family:"Barlow Semi Condensed",system-ui,sans-serif;font-weight:700;font-size:42px;color:#1f7a3f;background:var(--bg);border-radius:20px;padding:14px 26px;box-shadow:0 10px 40px rgba(0,0,0,.25);animation:pts 1.1s ease-out forwards}
@keyframes pts{0%{transform:scale(.6);opacity:0}25%{transform:scale(1.08);opacity:1}70%{opacity:1}100%{transform:translateY(-60px);opacity:0}}
.start{padding:20px 16px 40px;display:flex;flex-direction:column;gap:12px}
.start h1{font-size:34px;line-height:1.05}
.rgroup h3{font-size:15px;color:var(--mute);margin:10px 0 6px;font-family:Barlow,system-ui,sans-serif;font-weight:600}
.rcard{background:var(--panel);border-radius:14px;padding:12px;display:flex;flex-direction:column;gap:8px;margin-bottom:8px}
.rcard .rn{font-weight:700;font-size:17px}.rcard .rd{font-size:13.5px;color:var(--mute)}
.admincard{background:var(--head);color:#f1f2f4;border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:8px}
.admincard .chip{background:#2a2e35;color:#fff;border-color:#3a3f48}
.badge{display:inline-flex;gap:6px;align-items:center;background:var(--panel2);border-radius:10px;padding:6px 10px;font-size:14px;font-weight:600}
.badge.no{opacity:.45}
.note{font-size:13px;color:var(--mute)}
.mode{font-size:12px;color:#aeb4be}
.flash{background:var(--gelbb);color:var(--gelb);border-radius:12px;padding:10px 12px;font-weight:600;font-size:14.5px}
table{border-collapse:collapse;width:100%;font-size:14.5px}th,td{text-align:left;padding:6px 4px;border-bottom:1px solid var(--line)}td.r,th.r{text-align:right;white-space:nowrap}
.scroll{overflow-x:auto}
</style>
</head>
<body>
<div class="app" id="app"><div class="start"><h1>Torque Trade App</h1><p>Wird geladen …</p></div></div>
<div class="dock" id="dock" hidden></div>
<div class="veil" id="veil"></div>
<div class="sheet" id="sheet" role="dialog" aria-modal="true"></div>
<div class="popveil" id="popveil"></div>
<div class="pop" id="pop" role="alertdialog" aria-modal="true"></div>
<div class="toast" id="toast" role="status"></div>
<script>
{
// ---------- Grunddaten ----------
const ROLES={
 gf:{n:'Geschäftsführung',lvl:'F',area:'Übergreifend',d:'Steuerung, Geldfreigaben, Kennzahlen'},
 sl:{n:'Standortleiter',lvl:'F',area:'Übergreifend',d:'Überblick über alle Bereiche, Standortaufgaben'},
 vl:{n:'Verkaufsleitung',lvl:'F',area:'Verkauf',d:'Bestand, Preise, Ankauf, Verkaufsziele'},
 vk:{n:'Verkäufer',lvl:'M',area:'Verkauf',d:'Anfragen, Probefahrten, Verträge, Übergaben'},
 an:{n:'Ankauf / Bewertung',lvl:'M',area:'Verkauf',d:'Fahrzeuge bewerten und einkaufen'},
 om:{n:'Online-Vermarktung',lvl:'M',area:'Verkauf',d:'Fotos, Inserate auf mobile.de, Preise'},
 au:{n:'Aufbereiter',lvl:'M',area:'Aufbereitung',d:'Volle Aufbereitung für Bestand und Kunden'},
 wl:{n:'Werkstattleiter / Meister',lvl:'F',area:'Werkstatt',d:'Aufträge planen, Teile-Rückfragen beantworten'},
 me:{n:'Mechatroniker',lvl:'M',area:'Werkstatt',d:'Prüfen, reparieren, dokumentieren'},
 tl:{n:'Teile / Lager',lvl:'M',area:'Werkstatt',d:'Teile bestellen, eingangsbuchen'},
 bu:{n:'Büro / Verwaltung',lvl:'M',area:'Übergreifend',d:'Zulassung, Rechnungen, Dokumente'},
 bh:{n:'Betriebshelfer',lvl:'M',area:'Übergreifend',d:'Standort fit halten'},
 admin:{n:'Administrator',lvl:'F',area:'Übergreifend',d:'Pakete, Werte, Formeln, Rollen, Vorlagen'}};
const LEAD={vk:'vl',an:'vl',om:'vl',au:'sl',bh:'sl',me:'wl',tl:'wl',bu:'gf',vl:'gf',wl:'gf',sl:'gf'};
const LOCS={nord:'Standort Nord',sued:'Standort Süd'};
const FLOW={
 bestand:[['Ankauf','an'],['Eingangsprüfung','wl'],['Reparatur','me'],['Aufbereitung','au'],['Fotos & Inserat','om'],['Online','vk'],['Reserviert','vk'],['Verkauft · Zulassung','bu'],['Übergabe','vk'],['Abgeschlossen','']],
 kw:[['Annahme','wl'],['Prüfung','me'],['Kostenvoranschlag','wl'],['Reparatur','me'],['Qualitätscheck','wl'],['Rechnung & Abholung','bu'],['Abgeschlossen','']],
 ka:[['Annahme','au'],['Aufbereitung','au'],['Rechnung & Abholung','bu'],['Abgeschlossen','']]};
const KIND={bestand:'Bestand',kw:'Kunde Werkstatt',ka:'Kunde Aufbereitung'};
const ST={plan:'Geplant',run:'Läuft',warn:'Braucht Aufmerksamkeit',block:'Blockiert'};
const ASKK={teile:'Teile-Rückfrage',geld:'Geld-Freigabe',kv:'Kostenvoranschlag',mangel:'Mangel',preis:'Preis-Freigabe',ankauf:'Ankauf-Freigabe',frage:'Rückfrage',hilfe:'Soforthilfe'};
const ASKOPT={teile:['Teil ist auf Lager','Bestellt, morgen da','Komme vorbei'],geld:['Freigeben','Ablehnen','Rückruf'],kv:['Freigeben','Ablehnen','Rückruf'],mangel:['Reparieren','So lassen','Rückruf'],preis:['Freigeben','Ablehnen','Anderer Preis'],ankauf:['Freigeben','Ablehnen','Gegenangebot'],frage:['Ja','Nein','Heute fertig','Morgen fertig'],hilfe:['Komme sofort','In 10 Minuten','Ruf mich an']};
const DAY=864e5,MIN=6e4;
const $=s=>document.querySelector(s);
const esc=v=>String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const eur=n=>(Math.round(n||0)).toLocaleString('de-DE')+' €';
const uid=p=>p+Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const today=()=>{const d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')};
const hm=ts=>new Date(ts).toLocaleTimeString('de-DE',{hour:'2-digit',minute:'2-digit'});
const dt=ts=>new Date(ts).toLocaleDateString('de-DE',{weekday:'short',day:'2-digit',month:'2-digit'})+' '+hm(ts);

// ---------- Beispieldaten ----------
function seed(){
 const n=Date.now(),d=k=>n-k*DAY,m=k=>n-k*MIN;
 const cfg={id:'main',packages:[{name:'Volle Aufbereitung',h:6,price:249,check:['Innenraum','Außenwäsche','Politur','Motorraum']}],limitDays:90,zielDays:14,minMarge:1500,monthGoal:25000,weekGoal:12,soldGoal:20,
  timers:{teile:10,geld:30,kv:30,mangel:30,preis:120,ankauf:60,frage:60,hilfe:5},points:{task:10,fast:5,bonus:false,bonusText:'50 € Prämie ab 500 Punkten im Monat'},formula:{teile:true,aufb:true,fremd:true},
  fixed:['Kaffeemaschine reinigen','Müll sortieren und rausstellen','Halle fegen','Kundenbereich auffüllen','Waschplatz reinigen','Reifenlager aufräumen','Schlüsselkasten prüfen'],
  suppliers:['Teilehandel Nord','Autoteile Express','Lack & Glas Service']};
 const st=(id,name,roles,points,done,loc='nord')=>({id,name,roles,loc,points,done,doneDay:today(),fast:Math.floor(points/60),checkin:null,workedMin:0,noRework:Math.floor(points/40)});
 const staff=[st('s1','Murat Demir',['gf'],310,4),st('s2','Lena Hoffmann',['sl'],280,5),st('s3','Jonas Weber',['vl'],240,3),st('s4','Sara Klein',['vk'],350,6),st('s5','Deniz Arslan',['vk','an'],220,2),st('s6','Nina Brandt',['om'],260,4),st('s7','Ali Yilmaz',['au'],420,5),st('s8','Tim Becker',['au'],190,2,'sued'),st('s9','Sven Krüger',['wl'],300,4),st('s10','Paul Schmidt',['me'],380,3),st('s11','Max Wagner',['me'],210,2),st('s12','Olga Neumann',['tl'],230,3),st('s13','Julia Fischer',['bu'],270,4),st('s14','Kevin Lang',['bh'],330,3)];
 staff[1].checkin=m(190);staff[6].checkin=m(160);staff[9].checkin=m(175);staff[8].checkin=m(200);staff[3].checkin=m(120);staff[13].checkin=m(210);staff[12].checkin=m(150);
 const V=(o)=>Object.assign({kind:'bestand',loc:'nord',state:'plan',note:'',ek:0,vk:0,teile:0,aufb:0,fremd:0,limitDays:90,zielDays:14,minMarge:1500,ankauf:null,online:null,planH:0,istH:0,parts:[],docs:{brief:true,serviceheft:true,gutachten:true},hist:[],customer:'',amount:0,rework:false,runBy:null,runStart:null,order:9,invoice:null},o);
 const H=(ts,who,text)=>({ts,who,text});
 const veh=[
  V({id:'v1',nr:'T-1042',model:'VW Golf 7 1.6 TDI',fin:'WVWZZZAUZHW123456',km:120400,stage:3,state:'run',owner:'s7',ek:9500,vk:13900,teile:420,aufb:180,ankauf:d(12),planH:6,istH:2.5,order:1,runBy:'s7',runStart:m(70),hist:[H(d(12),'Deniz Arslan','Angekauft für 9.500 €'),H(d(9),'Paul Schmidt','Eingangsprüfung: Bremsen vorne'),H(d(2),'Paul Schmidt','Reparatur fertig'),H(m(70),'Ali Yilmaz','Aufbereitung gestartet')]}),
  V({id:'v2',nr:'T-1038',model:'BMW 320d Touring',fin:'WBA8E1105HK654321',km:98200,stage:5,state:'run',owner:'s4',ek:17800,vk:21900,teile:650,aufb:180,fremd:380,ankauf:d(52),online:d(3),limitDays:45,hist:[H(d(52),'Deniz Arslan','Angekauft für 17.800 €'),H(d(38),'Nina Brandt','Online auf mobile.de nach Nacharbeit')]}),
  V({id:'v3',nr:'K-2207',model:'Audi A4 Avant 2.0 TDI',fin:'WAUZZZF45JA111222',km:143000,kind:'kw',stage:2,state:'warn',note:'Wartet auf Kundenfreigabe',owner:'s9',customer:'Herr Koch',amount:1200,ankauf:d(1),hist:[H(d(1),'Sven Krüger','Annahme Bremsenservice, Fotos und Unterschrift'),H(m(240),'Paul Schmidt','Befund: Scheiben und Beläge vorne + hinten')]}),
  V({id:'v4',nr:'T-1047',model:'Skoda Octavia Combi',fin:'TMBJG7NE5K0333444',km:87500,stage:2,state:'block',note:'Wartet auf Teil: Bremsscheiben',owner:'s10',ek:11200,vk:15900,teile:180,ankauf:d(6),parts:[{name:'Bremsscheiben vorne',state:'offen',price:180,sup:'Teilehandel Nord'}],hist:[H(d(6),'Deniz Arslan','Angekauft für 11.200 €'),H(m(40),'Paul Schmidt','Wartet auf Teil')]}),
  V({id:'v5',nr:'T-1049',model:'Opel Astra K 1.4',fin:'W0LBD6EB1HG555666',km:64300,stage:1,state:'plan',owner:'s11',ek:8900,vk:12500,ankauf:d(1),parts:[{name:'Zündkerzen (4x)',state:'offen',price:48,sup:'Autoteile Express'},{name:'Luftfilter',state:'bestellt',price:22,sup:'Autoteile Express'}],hist:[H(d(1),'Deniz Arslan','Angekauft für 8.900 €')]}),
  V({id:'v6',nr:'T-1033',model:'Mercedes C 220d',fin:'WDD2050041F777888',km:76000,stage:6,state:'run',note:'Anzahlung 500 €, reserviert bis Mo',owner:'s4',ek:24500,vk:29900,teile:300,aufb:180,ankauf:d(34),online:d(5),hist:[H(d(34),'Deniz Arslan','Angekauft'),H(d(2),'Sara Klein','Reserviert, 500 € Anzahlung')]}),
  V({id:'v7',nr:'T-1029',model:'Ford Focus Turnier',fin:'WF0PXXGCHPJ999000',km:132000,stage:5,state:'run',owner:'s4',ek:8100,vk:8900,teile:300,aufb:180,ankauf:d(96),online:d(80),hist:[H(d(96),'Deniz Arslan','Angekauft'),H(d(80),'Nina Brandt','Online')]}),
  V({id:'v8',nr:'K-2210',model:'VW Passat Variant',fin:'WVWZZZ3CZLE101010',km:110000,kind:'ka',stage:1,state:'plan',owner:'s7',customer:'Frau Yıldız',amount:249,ankauf:m(90),order:2,planH:6,hist:[H(m(90),'Ali Yilmaz','Annahme mit Fotos, Paket Volle Aufbereitung')]}),
  V({id:'v9',nr:'T-1051',model:'Hyundai i30 1.5',fin:'TMAH381AAKJ121212',km:68000,stage:0,state:'warn',note:'Angebot 8.200 € in Freigabe',owner:'s5',ek:8200,vk:11400,teile:400,aufb:180,ankauf:null,hist:[H(m(50),'Deniz Arslan','Bewertung mit 24 Fotos erfasst')]}),
  V({id:'v10',nr:'T-1036',model:'Toyota Yaris Hybrid',fin:'VNKKD3D300A131313',km:41000,stage:7,state:'run',note:'Zulassung Fr 9:00',owner:'s13',ek:11900,vk:15400,teile:120,aufb:180,ankauf:d(41),online:d(6),docs:{brief:true,serviceheft:false,gutachten:true},hist:[H(d(1),'Sara Klein','Verkauft für 15.400 €')]}),
  V({id:'v11',nr:'T-1044',model:'Seat Leon ST 1.5 TSI',fin:'VSSZZZKLZLR141414',km:52000,stage:4,state:'plan',owner:'s6',ek:13400,vk:17900,teile:90,aufb:180,ankauf:d(9),hist:[H(m(30),'Ali Yilmaz','Aufbereitet, bereit für Fotos')]}),
  V({id:'v12',nr:'K-2205',model:'Kia Ceed SW',fin:'U5YH5819ALL151515',km:89000,kind:'kw',loc:'sued',stage:3,state:'run',owner:'s11',customer:'Herr Brandl',amount:680,ankauf:d(1),runBy:'s11',runStart:m(35),hist:[H(d(1),'Sven Krüger','Annahme Inspektion')]}),
  V({id:'v13',nr:'T-1046',model:'Renault Clio V',fin:'VF1RJA00X66161616',km:38000,loc:'sued',stage:3,state:'plan',owner:'s8',ek:9800,vk:13200,teile:60,aufb:180,ankauf:d(8),order:1}),
  V({id:'v14',nr:'K-2209',model:'Peugeot 308',fin:'VF3LBYHZPJS171717',km:72000,kind:'kw',stage:5,state:'run',owner:'s13',customer:'Frau Lehmann',amount:940,ankauf:d(2),hist:[H(m(60),'Sven Krüger','Qualitätscheck ok, Probefahrt ok')]})];
 const A=(o)=>Object.assign({answer:null,seen:false,created:n,veh:null},o);
 const ask=[
  A({id:'a1',kind:'teile',from:'me',fromP:'s10',to:'wl',veh:'v4',text:'Bremsscheiben Octavia: Original bestellen oder ATE aus dem Zubehör?',opts:['Original bestellen','ATE bestellen','Komme vorbei'],created:m(6),min:10}),
  A({id:'a2',kind:'geld',from:'tl',fromP:'s12',to:'gf',veh:'v4',text:'Bremsscheiben vorne für den Octavia, 180 € bei Teilehandel Nord. Freigeben?',amount:180,created:m(4),min:30}),
  A({id:'a3',kind:'mangel',from:'au',fromP:'s7',to:'wl',veh:'v1',text:'Steinschlag in der Frontscheibe beim Golf 7 entdeckt, Fahrerseite unten.',created:m(2),min:30}),
  A({id:'a4',kind:'preis',from:'om',fromP:'s6',to:'vl',veh:'v7',text:'Ford Focus seit 80 Tagen online ohne Anfrage. Preis von 8.900 € auf 8.490 € senken?',amount:410,created:m(25),min:120}),
  A({id:'a5',kind:'frage',from:'vk',fromP:'s4',to:'wl',veh:'v12',text:'Kunde Brandl fragt, wann sein Kia Ceed fertig ist.',opts:['Heute 16 Uhr','Morgen Vormittag','Rufe Kunden selbst an'],created:m(15),min:60}),
  A({id:'a6',kind:'ankauf',from:'an',fromP:'s5',to:'vl',veh:'v9',text:'Hyundai i30, 68.000 km: Ankauf zu 8.200 €? Zielverkauf 11.400 €, Rohertrag ca. 2.600 €.',amount:8200,created:m(12),min:60}),
  A({id:'a7',kind:'teile',from:'me',fromP:'s11',to:'wl',veh:'v5',text:'Opel Astra: Sind Zündkerzen und Luftfilter auf Lager oder muss ich bestellen?',created:m(14),min:10}),
  A({id:'a8',kind:'kv',from:'me',fromP:'s10',to:'vl',veh:'v4',text:'Octavia (Bestand): zusätzlich Querlenker links ausgeschlagen, Kostenvoranschlag 260 €. Reparieren?',amount:260,created:m(3),min:30})];
 const T=(o)=>Object.assign({kind:'site',loc:'nord',doneAt:null,rec:'',veh:null,result:null,at:null},o);
 const task=[
  T({id:'t1',title:'Kaffeemaschine reinigen',who:'s14',rec:'täglich 08:00'}),
  T({id:'t2',title:'Müll sortieren und rausstellen',who:'s14',rec:'Mo und Do 07:30'}),
  T({id:'t3',title:'Halle fegen',who:'s14',rec:'täglich 17:00'}),
  T({id:'t4',title:'Reifenlager aufräumen',who:'s14',rec:''}),
  T({id:'t5',title:'Kundenbereich auffüllen (Wasser, Zeitschriften)',who:'s14',rec:'täglich 09:00',doneAt:m(100)}),
  T({id:'t6',title:'Waschplatz reinigen',who:'s8',rec:'Fr 16:00',loc:'sued'}),
  T({id:'l1',kind:'lead',title:'Anfrage mobile.de: Herr Peters, BMW 320d',who:'s4',veh:'v2',at:n+80*MIN}),
  T({id:'l2',kind:'lead',title:'Anfrage Telefon: Frau Ahmadi, Ford Focus',who:'s4',veh:'v7',at:n-20*MIN}),
  T({id:'l3',kind:'lead',title:'Anfrage mobile.de: Herr Novak, Seat Leon',who:'s5',veh:'v11',at:n+150*MIN}),
  T({id:'p1',kind:'termin',title:'Probefahrt BMW 320d mit Herrn Peters',who:'s4',veh:'v2',at:n+3*60*MIN}),
  T({id:'p2',kind:'termin',title:'Übergabe-Vorbereitung Mercedes C 220d',who:'s4',veh:'v6',at:n+5*60*MIN}),
  T({id:'b1',kind:'beleg',title:'Rechnung Lackierer Smart-Lack, 380 €',who:'s13',amount:380}),
  T({id:'b2',kind:'beleg',title:'Rechnung Glas-Service Frontscheibe, 290 €',who:'s13',amount:290})];
 return {cfg,staff,veh,ask,task,feed:[],log:[]};
}

// ---------- Datenhaltung: lokal oder geteilt (db) ----------
const COLLS=['veh','ask','task','staff','feed','log'];
let S={cfg:null,veh:{},ask:{},task:{},staff:{},feed:{},log:{}};
let db=null,mode='local',dbEmpty=false;
function fromSeed(sd){const o={cfg:sd.cfg};for(const c of COLLS){o[c]={};for(const x of sd[c])o[c][x.id]=x}return o}
function loadLocal(){try{const j=JSON.parse(localStorage.getItem('tt-data-v1')||'null');if(j&&j.cfg){S=j;return}}catch(e){}S=fromSeed(seed())}
function saveLocal(){if(mode!=='local')return;try{localStorage.setItem('tt-data-v1',JSON.stringify(S))}catch(e){}}
const plain=o=>JSON.parse(JSON.stringify(o));
function put(c,o){S[c][o.id]=o;if(mode==='db'){db.collection(c).doc(o.id).set(plain(o)).catch(werr)}else saveLocal();render()}
function delDoc(c,id){delete S[c][id];if(mode==='db'){db.collection(c).doc(id).delete().catch(werr)}else saveLocal();render()}
function putCfg(cfg,what){S.cfg=cfg;if(mode==='db'){db.collection('cfg').doc('main').set(plain(cfg)).catch(werr)}else saveLocal();if(what)log(what);render()}
function werr(e){toast('Speichern nicht möglich. Du kannst nur zuschauen: bitte lass dich per E-Mail als Mitwirkender einladen.')}
function log(text){const o={id:uid('g'),ts:Date.now(),who:me()?me().name:'',text};put('log',o)}
function feed(text){put('feed',{id:uid('f'),ts:Date.now(),text,by:sess.p||''})}
async function resetDemo(){
 const sd=seed();
 for(const p of Object.values(S.staff).filter(x=>x.real)){const q=sd.staff.find(x=>x.id===p.id);const keep={name:p.name,uid:p.uid||null,roles:p.roles,loc:p.loc,real:true};if(q)Object.assign(q,keep);else sd.staff.push(Object.assign({id:p.id,points:0,done:0,doneDay:today(),fast:0,checkin:null,workedMin:0,noRework:0},keep))}
 if(mode==='db'){
  for(const c of COLLS)for(const id of Object.keys(S[c]))await db.collection(c).doc(id).delete().catch(()=>{});
  await db.collection('cfg').doc('main').set(plain(sd.cfg)).catch(werr);
  for(const c of COLLS)for(const x of sd[c])await db.collection(c).doc(x.id).set(plain(x)).catch(werr);
 }
 S=fromSeed(sd);saveLocal();dbEmpty=false;render();toast('Beispieldaten geladen');
}
let seenFeed=new Set();
async function connect(){
 if(!window.claude||!window.claude.use)return;
 let d=null;try{d=await window.claude.use('db')}catch(e){d=null}
 if(!d)return;
 db=d;const got={};let first=true;
 const done=()=>{if(COLLS.every(c=>got[c])&&got.cfg){if(first){first=false;mode='db';dbEmpty=!S.cfg||Object.keys(S.veh).length===0;Object.values(S.feed).forEach(f=>seenFeed.add(f.id))}render()}};
 const base={};for(const c of COLLS)base[c]={};
 const tmp={cfg:null,...base};
 const sw=()=>{if(COLLS.every(c=>got[c])&&got.cfg){S=Object.assign({},S,tmp,{cfg:tmp.cfg||S.cfg});}};
 for(const c of COLLS){
  let q=db.collection(c);if(c==='log'||c==='feed')q=q.orderBy('ts','desc').limit(c==='log'?30:12);
  q.onSnapshot(snap=>{const m={};snap.docs.forEach(x=>{m[x.id]=plain(x.data())});tmp[c]=m;
   if(c==='feed'&&mode==='db'){Object.values(m).forEach(f=>{if(!seenFeed.has(f.id)){seenFeed.add(f.id);if(f.by!==sess.p)toast(f.text)}})}
   if(!snap.metadata||!snap.metadata.fromCache||Object.keys(m).length)got[c]=true;sw();done()},e=>{});
 }
 db.collection('cfg').doc('main').onSnapshot(snap=>{tmp.cfg=snap.exists?plain(snap.data()):null;if(snap.exists||!snap.metadata||!snap.metadata.fromCache)got.cfg=true;sw();done()},e=>{});
}

// ---------- Sitzung ----------
let sess={r:null,p:null,loc:'alle',out:false};let myUid=null;
try{sess=Object.assign(sess,JSON.parse(localStorage.getItem('tt-sess')||'{}'))}catch(e){}
const saveSess=()=>{try{localStorage.setItem('tt-sess',JSON.stringify(sess))}catch(e){}};
const me=()=>S.staff[sess.p];
const nameOf=id=>S.staff[id]?S.staff[id].name:'niemand';
const firstName=id=>nameOf(id).split(' ')[0];
const isLead=r=>ROLES[r]&&ROLES[r].lvl==='F';
const inLoc=v=>sess.loc==='alle'||!(sess.r==='gf'||sess.r==='sl')||v.loc===sess.loc;
const myLoc=v=>(sess.r==='gf'||sess.r==='sl')?inLoc(v):(!me()||v.loc===me().loc||v.owner===sess.p||sess.r==='vl'||sess.r==='wl'||sess.r==='bu'||sess.r==='admin');

// ---------- Fahrzeug-Logik ----------
const flow=v=>FLOW[v.kind]||FLOW.bestand;
const stageName=v=>(flow(v)[v.stage]||['?'])[0];
const stageRole=v=>(flow(v)[v.stage]||['',''])[1];
const done=v=>v.stage>=flow(v).length-1;
const days=v=>v.ankauf?Math.floor((Date.now()-v.ankauf)/DAY):0;
const marge=v=>{const f=S.cfg.formula;return v.vk-v.ek-(f.teile?v.teile:0)-(f.aufb?v.aufb:0)-(f.fremd?v.fremd:0)};
const durch=v=>v.ankauf?Math.floor(((v.online||Date.now())-v.ankauf)/DAY):0;
function warns(v){const w=[];if(v.kind!=='bestand'||done(v))return w;
 if(v.ankauf&&v.stage<8&&days(v)>v.limitDays)w.push(['block','Standtage über Limit ('+days(v)+' von '+v.limitDays+')']);
 if(v.vk&&v.stage>0&&marge(v)<v.minMarge)w.push(['warn','Marge reicht nicht mehr, Preis prüfen']);
 if(v.ankauf&&!v.online&&v.stage<5&&durch(v)>v.zielDays)w.push(['warn','Durchlaufzeit bis online überschritten']);
 if(v.stage>=1&&v.stage<=2&&v.parts.some(p=>p.state==='offen'))w.push(['block','Gesperrt: Teile nicht bestätigt']);
 return w}
const RANK={plan:0,run:1,warn:2,block:3};
function status(v){let s=v.state,t=v.note||ST[v.state];for(const[k,txt]of warns(v)){if(RANK[k]>RANK[s]||(RANK[k]===RANK[s]&&!v.note)){s=k;t=txt}}
 if(done(v))return['run','Abgeschlossen'];return[s,t]}
const pill=(s,t)=>`<span class="pill s-${s}">${esc(t)}</span>`;
const carSvg=`<svg viewBox="0 0 44 26" aria-hidden="true"><path d="M4 18c0-3 1-5 4-6l5-5c1-1 3-2 5-2h9c2 0 4 1 5 3l3 4c3 0 5 2 5 5v2H4z" fill="var(--c)" opacity=".9"/><path d="M15 8h6v4h-9zM23 8h4l2 4h-6z" fill="var(--bg)" opacity=".85"/><circle cx="12" cy="20" r="4" fill="var(--ink)"/><circle cx="33" cy="20" r="4" fill="var(--ink)"/><circle cx="12" cy="20" r="1.6" fill="var(--bg)"/><circle cx="33" cy="20" r="1.6" fill="var(--bg)"/></svg>`;
function vbar(v){const[s,t]=status(v);const f=flow(v);const st=f.map((x,i)=>`<i class="${i<v.stage?'d':i===v.stage?'n':''}"></i>`).join('');
 const who=v.owner?firstName(v.owner):'';const extra=v.kind==='bestand'&&v.ankauf&&!done(v)?' · '+days(v)+' Tage':'';
 return `<button class="vbar s-${s}" data-akte="${esc(v.id)}">${carSvg}<div><div class="vt">${esc(v.model)} <span class="tag">${esc(KIND[v.kind])}</span></div><div class="vs">${esc(stageName(v))} · ${esc(who)}${esc(extra)} · ${esc(v.nr)}</div>${pill(s,t)}<div class="steps">${st}</div></div></button>`}
function advance(v,txt){
 const f=flow(v);if(done(v))return;
 const from=stageName(v);v.stage++;
 if(v.runBy&&v.runStart){v.istH=+(v.istH+(Date.now()-v.runStart)/36e5).toFixed(1)}
 v.runBy=null;v.runStart=null;v.state=done(v)?'run':'plan';v.note='';v.rework=v.rework&&v.stage<=3;
 const role=stageRole(v);if(role){const pool=Object.values(S.staff).filter(p=>p.roles.includes(role)).sort((a,b)=>(b.real?1:0)-(a.real?1:0));const cand=pool.find(p=>p.loc===v.loc)||pool[0];if(cand)v.owner=cand.id}
 if(v.kind==='bestand'&&stageName(v)==='Online')v.online=Date.now();
 if(v.kind==='bestand'&&stageName(v)==='Eingangsprüfung'&&!v.ankauf)v.ankauf=Date.now();
 v.hist.push({ts:Date.now(),who:me()?me().name:'',text:(txt||from+' erledigt')+' → '+stageName(v)});
 put('veh',v);score(S.cfg.points.task);
 if(v.kind==='bestand'&&stageName(v)==='Verkauft · Zulassung'){feed('Auto verkauft: '+v.model+' für '+eur(v.vk));bigToast('Auto verkauft!')}
 else if(role)toast(stageName(v)+': '+nameOf(v.owner)+' ist benachrichtigt')}
function score(p){const u=me();if(!u)return;if(u.doneDay!==today()){u.done=0;u.doneDay=today()}u.done++;u.points+=p;put('staff',u);burst('+'+p+' Punkte')}

// ---------- Rückfragen ----------
const expired=a=>!a.answer&&a.min&&Date.now()>a.created+a.min*MIN;
const left=a=>a.created+a.min*MIN-Date.now();
const openAsk=a=>!a.answer;
function forMe(a){if(a.answer)return false;if(a.to===sess.r)return true;if(expired(a)&&(sess.r==='sl'||sess.r==='gf')&&a.kind!=='hilfe')return true;return false}
const myAsks=()=>Object.values(S.ask).filter(forMe).sort((a,b)=>(expired(b)-expired(a))||(left(a)-left(b)));
const answersBack=()=>Object.values(S.ask).filter(a=>a.answer&&!a.seen&&a.fromP===sess.p);
function sendAsk(o){const a=Object.assign({id:uid('a'),answer:null,seen:false,created:Date.now(),from:sess.r,fromP:sess.p,veh:null,min:S.cfg.timers[o.kind]||60},o);put('ask',a);
 if(a.veh&&S.veh[a.veh]){const v=S.veh[a.veh];v.hist.push({ts:Date.now(),who:me().name,text:ASKK[a.kind]+' an '+ROLES[a.to].n+': '+a.text});put('veh',v)}
 toast('Gesendet an '+ROLES[a.to].n+(a.min?' · Antwort innerhalb '+a.min+' Min':''))}
function answer(id,ans,how){const a=S.ask[id];if(!a||a.answer)return;const fast=!expired(a);
 a.answer=ans;a.answeredBy=sess.p;a.answeredAt=Date.now();a.how=how||'tipp';put('ask',a);
 const v=a.veh&&S.veh[a.veh];
 if(v){const yes=/^(Freigeben|Reparieren)/.test(ans);
  if(a.kind==='mangel'&&ans==='Reparieren'&&v.kind==='bestand'){v.stage=2;v.state='plan';v.rework=true;v.note='Nacharbeit: '+a.text.slice(0,40);const mc=Object.values(S.staff).find(p=>p.roles.includes('me'));if(mc)v.owner=mc.id}
  else if(a.kind==='mangel'&&ans==='So lassen'){if(v.state==='warn'||v.state==='block'){v.state='run';v.note=''}}
  else if(a.kind==='kv'||a.kind==='geld'){if(yes){if(a.kind==='kv')v.teile+=a.amount||0;if(v.state!=='block'){v.state='run';v.note=''}}else if(ans==='Ablehnen'){v.state='warn';v.note=ASKK[a.kind]+' abgelehnt'}}
  else if(a.kind==='preis'&&yes){v.vk-=a.amount||0;v.note='';}
  else if(a.kind==='ankauf'&&yes){v.state='run';v.note='Ankauf freigegeben, Vertrag machen'}
  else if(a.kind==='teile'){if(/[Bb]estell/.test(ans))v.parts.forEach(p=>{if(p.state==='offen')p.state='bestellt'});if(/Lager/.test(ans))v.parts.forEach(p=>{p.state='da'})}
  v.hist.push({ts:Date.now(),who:me().name,text:'Antwort auf '+ASKK[a.kind]+': „'+ans+'“'});put('veh',v)}
 score(Math.floor(S.cfg.points.task/2)+(fast?S.cfg.points.fast:0));if(fast){const u=me();u.fast=(u.fast||0)+1;put('staff',u)}}

// ---------- Rollen: Kacheln ----------
const vehs=()=>Object.values(S.veh).filter(myLoc);
const mineV=()=>vehs().filter(v=>v.owner===sess.p&&!done(v));
const atStage=(names,kinds)=>vehs().filter(v=>names.includes(stageName(v))&&(!kinds||kinds.includes(v.kind)));
const tasksOf=(k,who)=>Object.values(S.task).filter(t=>t.kind===k&&(!who||t.who===who));
const doneToday=t=>t.doneAt&&new Date(t.doneAt).toDateString()===new Date().toDateString();
const werkV=()=>vehs().filter(v=>['wl','me'].includes(stageRole(v))&&!done(v));
const dotFor=(c)=>c?`<span class="dot" style="background:var(--${c})"></span>`:'';
function T(t,n,nx,open,c){return{t,n,nx,open,c}}
function tilesFor(r){
 const u=me();const A=myAsks();
 const vlist=(title,list,act)=>()=>sheetList(title,list(),act);
 switch(r){
 case 'gf':{const amp=ampeln();const red=amp.filter(a=>a.s!=='run').length;const fr=A.length;const best=vehs().filter(v=>v.kind==='bestand'&&!done(v)&&v.stage>0);const avg=best.length?best.reduce((s,v)=>s+marge(v),0)/best.length:0;
  return[T('Cockpit',red+' von 5','Ampeln brauchen Aufmerksamkeit',sheetCockpit,red?'gelb':'gruen'),T('Freigaben',fr,fr?'Nächste: '+(A[0]?ASKK[A[0].kind]:''):'Nichts offen',()=>sheetAsks('Freigaben'),fr?'rot':''),T('Bestand und Marge',best.length,'Ø Rohertrag '+eur(avg),sheetBestand),T('Auswertung','Bericht','Bestand, Kunden, Nacharbeit',sheetReport)]}
 case 'sl':{const pres=Object.values(S.staff).filter(p=>p.checkin&&(sess.loc==='alle'||p.loc===sess.loc)).length;const flowN=vehs().filter(v=>!done(v)).length;const site=Object.values(S.task).filter(t=>t.kind==='site'&&(sess.loc==='alle'||t.loc===sess.loc));
  return[T('Tageslage aller Bereiche',vehs().filter(v=>status(v)[0]==='block').length+' blockiert','Werkstatt, Aufbereitung, Verkauf, Büro',sheetLage),T('Fahrzeuge im Fluss',flowN,'Reihenfolge Aufbereitung festlegen',sheetFluss),T('Team und Anwesenheit',pres+' da','von '+Object.values(S.staff).filter(p=>sess.loc==='alle'||p.loc===sess.loc).length+' Personen',sheetTeam),T('Standortaufgaben verteilen',site.filter(t=>!doneToday(t)).length+' offen',site.filter(doneToday).length+' heute erledigt',sheetVerteilen)]}
 case 'vl':{const best=vehs().filter(v=>v.kind==='bestand'&&!done(v));const alarm=best.filter(v=>warns(v).length);const sold=vehs().filter(v=>v.kind==='bestand'&&v.stage>=7).length;
  return[T('Bestand nach Status',best.length,best.filter(v=>stageName(v)==='Online').length+' online, '+best.filter(v=>v.stage<5).length+' in Vorbereitung',sheetBestand),T('Standtage und Preise',alarm.length,alarm.length?'Fahrzeuge mit Warnung':'Alles im Rahmen',vlist('Standtage und Preise',()=>alarm.length?alarm:best),alarm.length?'gelb':''),T('Ankauf und Freigaben',A.length,A.length?'Warten auf deine Antwort':'Nichts offen',()=>sheetAsks('Ankauf und Freigaben'),A.length?'rot':''),T('Verkaufsziel',sold+' / '+S.cfg.soldGoal,'verkauft diesen Monat',sheetZiel)]}
 case 'wl':{const w=werkV();const sp=w.filter(v=>v.parts.some(p=>p.state!=='da'));const kd=vehs().filter(v=>v.kind==='kw'&&!done(v));
  return[T('Werkstattplan',w.length,w.filter(v=>v.runBy).length+' in Arbeit, '+w.filter(v=>status(v)[0]==='block').length+' gesperrt',vlist('Werkstattplan',werkV)),T('Rückfragen mit Zeituhr',A.length,A.length?(expired(A[0])?'Zeit abgelaufen!':'Nächste in '+Math.max(0,Math.ceil(left(A[0])/MIN))+' Min'):'Alles beantwortet',()=>sheetAsks('Rückfragen mit Zeituhr'),A.length?'rot':''),T('Teile und Sperren',sp.length,'Autos mit fehlenden Teilen',sheetTeile,sp.length?'gelb':''),T('Kundenaufträge',kd.length,kd.filter(v=>stageName(v)==='Kostenvoranschlag').length+' warten auf Freigabe',vlist('Kundenaufträge',()=>vehs().filter(v=>v.kind==='kw'&&!done(v))))]}
 case 'vk':{const L=tasksOf('lead',sess.p).filter(t=>!t.result);const P=tasksOf('termin',sess.p).filter(t=>!t.doneAt);const vt=atStage(['Reserviert','Übergabe']);const mb=atStage(['Online']);const over=L.filter(t=>t.at<Date.now()).length;
  return[T('Meine Anfragen',L.length,over?over+' über der Antwortfrist':(L[0]?'Nächste Frist '+hm(L[0].at):'Keine offen'),sheetLeads,over?'rot':''),T('Termine heute',P.length,P[0]?hm(P[0].at)+' '+P[0].title:'Keine Termine',sheetTermine),T('Verträge und Übergaben',vt.length,'Reserviert oder zur Übergabe',vlist('Verträge und Übergaben',()=>atStage(['Reserviert','Übergabe']))),T('Mein Bestand',mb.length,'Fahrzeuge online',vlist('Mein Bestand',()=>atStage(['Online'])))]}
 case 'an':{const bw=atStage(['Ankauf']);const pend=Object.values(S.ask).filter(a=>a.from==='an'&&!a.answer);const mine=vehs().filter(v=>v.kind==='bestand'&&v.ankauf&&Date.now()-v.ankauf<30*DAY);
  return[T('Bewertungsanfragen',bw.length,'Fahrzeuge in Bewertung',vlist('Bewertungsanfragen',()=>atStage(['Ankauf']))),T('Angebote in Freigabe',pend.length,pend.length?'Wartet auf Verkaufsleitung':'Nichts offen',()=>sheetSent('Angebote in Freigabe','an')),T('Neuer Ankauf','FIN-Scan','Fahrzeugakte anlegen',sheetAnkauf),T('Meine Ankäufe',mine.length,'in den letzten 30 Tagen',vlist('Meine Ankäufe',()=>vehs().filter(v=>v.kind==='bestand'&&v.ankauf&&Date.now()-v.ankauf<30*DAY)))]}
 case 'om':{const ft=atStage(['Fotos & Inserat']);const on=atStage(['Online','Reserviert']);const al=atStage(['Online']).filter(v=>warns(v).length);
  return[T('Fotos fällig',ft.length,ft[0]?ft[0].model:'Keine',vlist('Fotos fällig',()=>atStage(['Fotos & Inserat'])),ft.length?'lila':''),T('Inserate mobile.de',on.length,'aktive Inserate',vlist('Inserate mobile.de',()=>atStage(['Online','Reserviert']))),T('Preisalarme',al.length,al.length?'Preisvorschlag an Verkaufsleitung':'Keine Alarme',sheetPreis,al.length?'gelb':''),T('Online-Status',on.length+' / '+vehs().filter(v=>v.kind==='bestand'&&!done(v)).length,'Bestand online',sheetBestand)]}
 case 'au':{const tl=aufListe();const cur=tl.find(v=>v.runBy===sess.p)||tl[0];
  return[T('Mein Fahrzeug jetzt',cur?(cur.runBy?'Läuft':'Start'):'–',cur?cur.model:'Nichts eingeplant',()=>cur?openAkte(cur.id):toast('Nichts eingeplant'),cur&&cur.runBy?'gruen':'lila'),T('Tagesliste',tl.length,'in fester Reihenfolge',()=>sheetList('Tagesliste',aufListe())),T('Mangel und Rückfrage','Melden','mit Foto an Werkstatt',()=>compose({kind:'mangel',to:'wl',veh:cur&&cur.id})),T('Meine Woche und Punkte',u.points,'Punkte · '+u.done+' heute',sheetPunkte)]}
 case 'me':{const my=mineV().filter(v=>['me'].includes(stageRole(v)));const cur=my.find(v=>v.runBy===sess.p)||my[0];const rw=vehs().filter(v=>v.rework&&!done(v));
  return[T('Mein Auftrag jetzt',cur?(cur.runBy?'Läuft':'Start'):'–',cur?cur.model:'Kein Auftrag',()=>cur?openAkte(cur.id):toast('Kein Auftrag'),cur&&cur.runBy?'gruen':'lila'),T('Befund und Kostenvoranschlag','KV','Befund mit Ampel erfassen',()=>sheetBefund(cur)),T('Teile und Rückfragen',Object.values(S.ask).filter(a=>a.fromP===sess.p&&!a.answer).length,'offene Fragen an den Meister',()=>sheetSent('Teile und Rückfragen','me',cur)),T('Erledigt und Nacharbeit',rw.length,'Nacharbeit offen · '+u.done+' heute erledigt',vlist('Nacharbeit',()=>vehs().filter(v=>v.rework&&!done(v))),rw.length?'gelb':'')]}
 case 'tl':{const op=[],be=[];vehs().forEach(v=>v.parts.forEach((p,i)=>{if(p.state==='offen')op.push([v,p,i]);if(p.state==='bestellt')be.push([v,p,i])}));const gs=vehs().filter(v=>v.parts.some(p=>p.state!=='da')&&!done(v));
  return[T('Bestellen',op.length,'Teile ohne Bestellung',()=>sheetParts('Bestellen','offen'),op.length?'rot':''),T('Wareneingang heute',be.length,'bestellt, noch nicht da',()=>sheetParts('Wareneingang heute','bestellt')),T('Gesperrte Autos',gs.length,'warten auf Teile',vlist('Gesperrte Autos',()=>vehs().filter(v=>v.parts.some(p=>p.state!=='da')&&!done(v)))),T('Lieferanten',S.cfg.suppliers.length,'Bestellungen je Lieferant',sheetLief)]}
 case 'bu':{const zu=atStage(['Verkauft · Zulassung']);const re=atStage(['Rechnung & Abholung']);const be=tasksOf('beleg').filter(t=>!t.doneAt);const fd=vehs().filter(v=>v.kind==='bestand'&&!done(v)&&Object.values(v.docs).some(x=>!x));
  return[T('Zulassungen',zu.length,zu[0]?zu[0].note||zu[0].model:'Keine offen',vlist('Zulassungen',()=>atStage(['Verkauft · Zulassung']))),T('Rechnungen',re.length,'an lexoffice übergeben',sheetRechnung,re.length?'lila':''),T('Belege zuordnen',be.length,'Eingangsrechnungen',sheetBelege,be.length?'gelb':''),T('Fehlende Dokumente',fd.length,'Ampel in der Fahrzeugakte',vlist('Fehlende Dokumente',()=>vehs().filter(v=>v.kind==='bestand'&&!done(v)&&Object.values(v.docs).some(x=>!x))),fd.length?'gelb':'')]}
 case 'bh':{const my=tasksOf('site',sess.p);const op=my.filter(t=>!doneToday(t));
  return[T('Meine Aufgaben heute',op.length,op[0]?op[0].title:'Alles erledigt',sheetMyTasks,op.length?'lila':'gruen'),T('Standort-Checkliste',Object.values(S.task).filter(t=>t.kind==='site'&&t.loc===u.loc&&doneToday(t)).length+' erledigt','alle Standortaufgaben heute',sheetCheck),T('Rückfrage','Fragen','an die Standortleitung',()=>compose({kind:'frage',to:'sl'})),T('Meine Woche und Punkte',u.points,'Punkte · '+u.done+' heute',sheetPunkte)]}
 case 'admin':return[T('Pakete und Leistungen',S.cfg.packages.length,'Aufbereitungspakete',sheetPakete),T('Werte und Formeln','Regler','Standardwerte, Marge, Zeituhren',sheetWerte),T('Rollen und Rechte',Object.keys(S.staff).length,'Personen',sheetRollen),T('Feste Aufgaben und Vorlagen',S.cfg.fixed.length,'Vorlagen, Punkte, Prämien',sheetVorlagen)];
 }return[]}
function relevantV(){const r=sess.r;const all=vehs().filter(v=>!done(v));
 if(r==='gf'||r==='sl'||r==='admin')return all;
 if(r==='vl')return all.filter(v=>v.kind==='bestand');
 if(r==='wl')return all.filter(v=>['wl','me'].includes(stageRole(v)));
 if(r==='tl')return all.filter(v=>v.parts.some(p=>p.state!=='da'));
 if(r==='bh')return [];
 return all.filter(v=>stageRole(v)===r||v.owner===sess.p).sort((a,b)=>(b.owner===sess.p)-(a.owner===sess.p))}
const aufListe=()=>vehs().filter(v=>stageRole(v)==='au'&&!done(v)&&(v.owner===sess.p||sess.r!=='au')).sort((a,b)=>a.order-b.order);

// ---------- Startbildschirm ----------
let tilesCache=[];
function render(){
 if(!S.cfg){$('#app').innerHTML='<div class="start"><h1>Torque Trade App</h1><p>Wird geladen …</p></div>';return}
 if(myUid&&!sess.out){const u=Object.values(S.staff).find(p=>p.uid===myUid);if(u&&sess.p!==u.id){sess.p=u.id;sess.r=u.roles.length===1?u.roles[0]:null;saveSess()}}
 if(!sess.p||!me()){renderRegister();return}
 if(!sess.r||!(me().roles.includes(sess.r)||(sess.r==='admin'&&me().roles.some(x=>x==='gf'||x==='sl')))){renderRoles();return}
 renderHome();rerenderSheet();checkPop();
}
const startTop=()=>`<div class="top"><div class="toprow"><div class="brand">Torque Trade GmbH<small>Verkauf · Ankauf · Aufbereitung · Werkstatt</small></div><span class="mode">${mode==='db'?'Live geteilt':'Nur dieses Gerät'}</span></div></div>`;
let reg={roles:[],loc:'nord'};
function renderRegister(){
 if(document.activeElement&&document.activeElement.id==='rg-name')return;
 $('#dock').hidden=true;closeAll();
 const areas=['Übergreifend','Verkauf','Werkstatt','Aufbereitung'];
 const roleChips=areas.map(a=>`<div class="rgroup"><h3>${a}</h3><div class="chips">${Object.entries(ROLES).filter(([k,r])=>r.area===a&&k!=='admin').map(([k,r])=>`<button class="chip ${reg.roles.includes(k)?'on':''}" data-regrole="${k}">${esc(r.n)}</button>`).join('')}</div></div>`).join('');
 const staff=Object.values(S.staff).sort((a,b)=>(b.real?1:0)-(a.real?1:0)||a.name.localeCompare(b.name));
 const a=document.activeElement;const keep=a&&a.id==='rg-name'?a.value:($('#rg-name')?$('#rg-name').value:'');
 $('#app').innerHTML=`${startTop()}
 <div class="start"><h1>Anmelden</h1><p class="note">Einmal registrieren: Name, Rolle und Standort. ${myUid?'Danach erkennt dich die App auf deinem Claude-Konto automatisch wieder, auch auf dem Handy.':'Danach merkt sich dieses Gerät, wer du bist.'}</p>
 ${dbEmpty?`<div class="flash">Noch keine Daten gespeichert. <button class="btn sm p" data-act="reset">Beispieldaten laden</button></div>`:''}
 <label class="lbl" for="rg-name">Dein Name</label><input type="text" id="rg-name" autocomplete="name" placeholder="Vor- und Nachname" value="${esc(keep)}">
 <span class="lbl">Standort</span><div class="chips">${Object.entries(LOCS).map(([k,n])=>`<button class="chip ${reg.loc===k?'on':''}" data-regloc="${k}">${n}</button>`).join('')}</div>
 <span class="lbl">Deine Rolle (mehrere möglich)</span>${roleChips}
 <button class="btn p" data-act="register" style="min-height:56px;font-size:18px">Registrieren und loslegen</button>
 <p class="note">Testphase: Wer sich registriert, übernimmt die Beispiel-Aufgaben einer erfundenen Person mit derselben Rolle. So hat jeder sofort etwas zu tun.</p>
 <details class="rcard"><summary class="rn" style="cursor:pointer">Schon dabei? Person wählen</summary><div class="chips" style="margin-top:8px">${staff.map(p=>`<button class="chip" data-pick="${esc(p.id)}">${esc(p.name)}${p.real?'':' (Beispiel)'}</button>`).join('')}</div></details></div>`;
}
function renderRoles(){
 $('#dock').hidden=true;
 const u=me();const adm=u.roles.some(x=>x==='gf'||x==='sl');
 $('#app').innerHTML=`${startTop()}
 <div class="start"><h1>Hallo ${esc(u.name.split(' ')[0])}, als was arbeitest du jetzt?</h1>
 ${u.roles.map(k=>`<button class="rcard" style="border:0;text-align:left;width:100%" data-role="${k}"><span class="rn">${esc(ROLES[k].n)} <span class="tag">${ROLES[k].lvl==='F'?'Führung':'Mitarbeiter'}</span></span><span class="rd">${esc(ROLES[k].d)}</span></button>`).join('')}
 ${adm?`<button class="admincard" style="border:0;text-align:left;width:100%" data-role="admin"><span class="rn" style="font-weight:700;font-size:17px">Administrator-Zugang</span><span class="rd" style="font-size:13.5px;color:#c4c9d1">Pakete, Werte, Formeln, Rollen und Vorlagen pflegen.</span></button>`:''}
 <details class="rcard"><summary class="rn" style="cursor:pointer">Weitere Rolle hinzufügen</summary><div class="chips" style="margin-top:8px">${Object.keys(ROLES).filter(k=>k!=='admin'&&!u.roles.includes(k)).map(k=>`<button class="chip" data-addrole="${k}">${esc(ROLES[k].n)}</button>`).join('')}</div></details>
 <button class="btn" data-act="logout">Nicht ${esc(u.name.split(' ')[0])}? Andere Person</button></div>`;
}
function ringSvg(p){const r=24,c=2*Math.PI*r;return `<svg class="ring" viewBox="0 0 58 58"><circle cx="29" cy="29" r="${r}" fill="none" stroke="var(--panel2)" stroke-width="7"/><circle cx="29" cy="29" r="${r}" fill="none" stroke="${p>=1?'var(--gruen)':'var(--acc)'}" stroke-width="7" stroke-linecap="round" stroke-dasharray="${c*Math.min(1,p)} ${c}" transform="rotate(-90 29 29)"/><text x="29" y="34" text-anchor="middle" font-family="Barlow Semi Condensed" font-weight="700" font-size="16" fill="var(--ink)">${Math.round(Math.min(1,p)*100)}%</text></svg>`}
function needCount(){let n=myAsks().length;if(isLead(sess.r)&&sess.r!=='admin')n+=relevantV().filter(v=>status(v)[0]==='block').length;
 if(!isLead(sess.r))n+=mineV().filter(v=>status(v)[0]==='block').length+tasksOf('lead',sess.p).filter(t=>!t.result&&t.at<Date.now()).length;return n}
function renderHome(){
 const u=me(),r=sess.r,role=ROLES[r];
 if(u.doneDay!==today()){u.done=0;u.doneDay=today()}
 const tiles=tilesFor(r);tilesCache=tiles;
 const nc=needCount();
 const goal=8,teamDone=Object.values(S.veh).filter(v=>v.kind==='bestand'&&v.online&&Date.now()-v.online<7*DAY).length;
 const ci=u.checkin;const work=u.workedMin+(ci?(Date.now()-ci)/MIN:0);
 const locSel=(r==='gf'||r==='sl')?`<select class="locsel" id="loc" aria-label="Standort"><option value="alle">Alle Standorte</option>${Object.entries(LOCS).map(([k,n])=>`<option value="${k}" ${sess.loc===k?'selected':''}>${n}</option>`).join('')}</select>`:'';
 const vl=relevantV();
 $('#app').innerHTML=`<div class="top"><div class="toprow"><div class="brand">Torque Trade<small>${esc(u.name)} · ${esc(LOCS[u.loc]||'')}</small></div>
 ${r!=='admin'?`<button class="tbtn ${ci?'on':''}" data-act="checkin">${ci?'Eingecheckt · '+fmtH(work):'Einchecken'}</button>`:''}
 ${(r==='gf'||r==='sl')&&u.roles.some(x=>x==='gf'||x==='sl')?'<button class="tbtn" data-act="admin">Admin</button>':''}
 <button class="tbtn" data-act="switch">Wechseln</button></div>
 <div class="who"><div style="flex:1"><h1>${esc(role.n)}</h1><div class="sub">${role.lvl==='F'?'Führung':'Mitarbeiter'} · <span class="mode">${mode==='db'?'Live geteilt mit allen Geräten':'Testmodus: nur dieses Gerät'}</span></div></div>${locSel}</div></div>
 <button class="need ${nc?'':'ok'}" data-act="need"><span class="num">${nc}</span><span>${nc?'warten auf dich: Freigaben, Rückfragen, Sperren':'Alles erledigt. Nichts wartet auf dich.'}</span></button>
 ${r!=='admin'?`<div class="quest">${ringSvg(u.done/goal)}<div><div class="qtext"><b>Tagesquest: ${u.done} von ${goal} Aufgaben</b> · ${u.points} Punkte</div><div class="qtext">Team-Ziel der Woche: ${teamDone} von ${S.cfg.weekGoal} Autos verkaufsbereit</div><div class="bar"><i style="width:${Math.min(100,teamDone/S.cfg.weekGoal*100)}%"></i></div></div></div>`:''}
 <div class="tiles">${tiles.map((t,i)=>`<button class="tile" data-tile="${i}">${dotFor(t.c)}<h3>${esc(t.t)}</h3><span class="nx">${esc(t.nx)}</span><span class="num">${esc(t.n)}</span></button>`).join('')}</div>
 ${r==='admin'?adminLog():(r==='bh'?'':`<div class="sec"><h2>${r==='gf'||r==='sl'?'Fahrzeuge im Fluss':'Meine Fahrzeuge'}</h2><span>${vl.length} aktiv</span></div><div class="vlist">${vl.map(vbar).join('')||'<div class="empty">Gerade kein Fahrzeug bei dir. Neue Aufgaben erscheinen hier automatisch.</div>'}</div>`)}
 ${r==='bh'?`<div class="sec"><h2>Heute am Standort</h2></div><div class="vlist">${tasksOf('site',sess.p).map(taskRow).join('')}</div>`:''}`;
 const urgent=isLead(r);const A=myAsks();
 $('#dock').hidden=false;
 $('#dock').innerHTML=`<div class="in"><button class="home" data-act="home" aria-label="Zum Start"><svg viewBox="0 0 24 24"><path d="M3 11l9-8 9 8v10h-6v-6H9v6H3z" fill="currentColor"/></svg></button>${urgent?`<button class="urg ${A.length?'':'calm'}" data-act="react">Jetzt reagieren ${A.length?`<small>${A.length} offen${A.some(expired)?', Zeit abgelaufen':''}</small>`:'<small>nichts offen</small>'}</button>`:`<button class="urg help" data-act="hilfe">Soforthilfe <small>Frage an ${esc(ROLES[LEAD[r]||'sl'].n)}</small></button>`}</div>`;
}
const fmtH=min=>Math.floor(min/60)+':'+String(Math.floor(min%60)).padStart(2,'0')+' h';
function adminLog(){const L=Object.values(S.log).sort((a,b)=>b.ts-a.ts).slice(0,12);return `<div class="sec"><h2>Änderungsprotokoll</h2><span>wer, wann, was</span></div><div class="vlist">${L.map(l=>`<div class="row"><div class="grow"><div class="t">${esc(l.text)}</div><div class="m">${esc(l.who)} · ${dt(l.ts)}</div></div></div>`).join('')||'<div class="empty">Noch keine Änderungen. Jede Einstellung wird hier mit Person und Zeit protokolliert.</div>'}</div>
 <div class="sec"><h2>Testdaten</h2></div><div class="vlist"><div class="row"><div class="grow"><div class="t">Demo zurücksetzen</div><div class="m">Lädt alle Beispielfahrzeuge und Rückfragen neu. Registrierte Mitarbeiter bleiben erhalten.</div></div><button class="btn sm r" data-act="reset">Zurücksetzen</button></div></div>`}

// ---------- Sheets (Ebene: Details) ----------
let stack=[];
function openSheet(fn){stack.push(fn);drawSheet()}
function drawSheet(){const fn=stack[stack.length-1];if(!fn){$('#sheet').classList.remove('on');$('#veil').classList.remove('on');return}
 const o=fn();$('#sheet').innerHTML=`<div class="shead"><h2>${o.title}</h2>${stack.length>1?'<button class="x" data-act="back">Zurück</button>':''}<button class="x" data-act="close" aria-label="Schließen">Schließen</button></div><div class="sbody">${o.body}</div>${o.foot?`<div class="sfoot">${o.foot}</div>`:''}`;
 $('#sheet').classList.add('on');$('#veil').classList.add('on')}
function rerenderSheet(){if(!stack.length)return;const a=document.activeElement;if(a&&$('#sheet').contains(a)&&/INPUT|TEXTAREA|SELECT/.test(a.tagName))return;const sc=$('.sbody')?$('.sbody').scrollTop:0;drawSheet();if($('.sbody'))$('.sbody').scrollTop=sc}
function closeAll(){stack=[];drawSheet()}
const back=()=>{stack.pop();drawSheet()};
function sheetList(title,list){openSheet(()=>({title:esc(title),body:`<div class="vlist" style="padding:0">${(typeof list==='function'?list():list).map(vbar).join('')||'<div class="empty">Nichts offen. Gut gemacht.</div>'}</div>`}))}
function openAkte(id){openSheet(()=>akte(id))}
function akte(id){const v=S.veh[id];if(!v)return{title:'Fahrzeug',body:'<div class="empty">Nicht mehr vorhanden.</div>'};
 const[s,t]=status(v);const f=flow(v);const mineRun=v.runBy===sess.p;
 const mission=`<div class="mission s-${s}">${f.map((x,i)=>`<div class="st ${i<v.stage?'d':i===v.stage?'n':''}"><i></i>${esc(x[0])}</div>`).join('')}</div>`;
 const best=v.kind==='bestand';
 const money=best?`<div class="grid2"><div class="kv"><b>Einkauf</b><span>${eur(v.ek)}</span></div><div class="kv"><b>Verkaufspreis</b><span>${eur(v.vk)}</span></div><div class="kv"><b>Teile · Aufbereitung · Fremd</b><span>${eur(v.teile)} · ${eur(v.aufb)} · ${eur(v.fremd)}</span></div><div class="kv"><b>Rohertrag</b><span style="color:var(--${marge(v)<v.minMarge?'rot':'gruen'})">${eur(marge(v))}</span></div></div>
 <div class="row" style="flex-direction:column;align-items:stretch"><span class="lbl">Zielwerte für dieses Fahrzeug</span>
 ${slider(v,'limitDays','Standtage-Limit',15,180,5,' Tage')}${slider(v,'zielDays','Ziel-Durchlaufzeit bis online',3,40,1,' Tage')}${slider(v,'minMarge','Mindestmarge',0,5000,100,' €')}</div>`:`<div class="grid2"><div class="kv"><b>Kunde</b><span>${esc(v.customer)}</span></div><div class="kv"><b>Auftragswert</b><span>${eur(v.amount)}</span></div></div>`;
 const parts=v.parts.length?`<div><span class="lbl">Teile</span>${v.parts.map(p=>`<div class="row"><div class="grow"><div class="t">${esc(p.name)}</div><div class="m">${esc(p.sup||'')} · ${eur(p.price)}</div></div>${pill(p.state==='da'?'run':p.state==='bestellt'?'warn':'block',p.state==='da'?'Angekommen':p.state==='bestellt'?'Bestellt':'Nicht bestätigt')}</div>`).join('')}</div>`:'';
 const docs=best?`<div><span class="lbl">Dokumente</span><div class="chips">${Object.entries(v.docs).map(([k,ok])=>`<button class="chip" data-doc="${esc(v.id)}|${k}">${pill(ok?'run':'warn',({brief:'Fahrzeugbrief',serviceheft:'Serviceheft',gutachten:'Gutachten'})[k]+(ok?' da':' fehlt'))}</button>`).join('')}</div></div>`:'';
 const hist=`<div><span class="lbl">Verlauf</span><div class="hist">${v.hist.slice().reverse().slice(0,12).map(h=>`<div><b>${esc(h.text)}</b><br><small>${esc(h.who)} · ${dt(h.ts)}</small></div>`).join('')||'<small>Noch keine Einträge</small>'}</div></div>`;
 const canAct=!done(v);
 const ownerRole=stageRole(v);
 const foot=canAct?`${ownerRole&&['au','me'].includes(ownerRole)?`<button class="btn ${mineRun?'':'g'} grow" data-run="${esc(v.id)}">${mineRun?'Pause':'Start'}</button>`:''}<button class="btn p grow" data-adv="${esc(v.id)}">${esc(stageName(v))} fertig</button><button class="btn grow" data-ask="${esc(v.id)}">Frage an …</button>`:`<button class="btn grow" data-act="home">Zurück zum Start</button>`;
 return{title:esc(v.model),body:`<div class="row s-${s}" style="background:var(--pb)">${pill(s,t)}<span class="tag">${esc(KIND[v.kind])}</span><span class="tag">${esc(v.nr)}</span>${v.rework?'<span class="tag">Nacharbeit</span>':''}</div>
 ${mission}
 <div class="grid2"><div class="kv"><b>Station</b><span>${esc(stageName(v))}</span></div><div class="kv"><b>Zuständig</b><span>${esc(nameOf(v.owner))}</span></div><div class="kv"><b>${best?'Standtage':'Seit'}</b><span>${best?(v.ankauf?days(v)+' Tage':'noch nicht angekauft'):dt(v.ankauf)}</span></div><div class="kv"><b>Standort</b><span>${esc(LOCS[v.loc])}</span></div><div class="kv"><b>Kilometer</b><span>${(v.km||0).toLocaleString('de-DE')} km</span></div><div class="kv"><b>Zeit Plan / Ist</b><span>${v.planH||'–'} / ${(v.istH+(v.runStart?(Date.now()-v.runStart)/36e5:0)).toFixed(1)} h</span></div></div>
 <div class="note">FIN ${esc(v.fin)}</div>
 ${money}${parts}${docs}${hist}`,foot}}
function slider(v,k,l,mn,mx,step,unit){return `<label class="lbl" for="sl-${k}">${l}: <b id="sv-${k}">${v[k].toLocaleString('de-DE')}${unit}</b></label><input type="range" id="sl-${k}" min="${mn}" max="${mx}" step="${step}" value="${v[k]}" data-slide="${esc(v.id)}|${k}|${unit}">`}
function sheetAsks(title){openSheet(()=>{const A=myAsks();return{title:esc(title),body:A.map(askRow).join('')||'<div class="empty">Alles beantwortet. Neue Fragen erscheinen sofort als Pop-up.</div>'}})}
function askRow(a){const v=a.veh&&S.veh[a.veh];const ex=expired(a);return `<button class="row" style="border:0;text-align:left;width:100%" data-openask="${esc(a.id)}"><div class="grow"><div class="t">${esc(ASKK[a.kind])}${v?' · '+esc(v.model):''}</div><div class="m">${esc(a.text)}</div><div class="m">von ${esc(nameOf(a.fromP))}${a.to!==sess.r?' · eskaliert von '+esc(ROLES[a.to].n):''}</div></div>${a.min?`<span class="pill s-${ex?'block':left(a)<3*MIN?'warn':'run'}">${ex?'Zeit abgelaufen':'noch <span data-dl="'+(a.created+a.min*MIN)+'"></span>'}</span>`:''}</button>`}
function sheetSent(title,role,cur){openSheet(()=>{const L=Object.values(S.ask).filter(a=>a.fromP===sess.p).sort((a,b)=>b.created-a.created);
 return{title:esc(title),body:(L.map(a=>`<div class="row"><div class="grow"><div class="t">${esc(ASKK[a.kind])} an ${esc(ROLES[a.to].n)}</div><div class="m">${esc(a.text)}</div></div>${a.answer?pill('run','Antwort: '+a.answer):pill(expired(a)?'block':'warn',expired(a)?'Eskaliert':'Wartet')}</div>`).join('')||'<div class="empty">Noch keine Fragen gestellt.</div>'),
 foot:role==='me'?`<button class="btn p grow" data-act="teilefrage">Neue Teile-Rückfrage</button>`:''}})}
function needSheet(){openSheet(()=>{const A=myAsks();const bl=(isLead(sess.r)?relevantV():mineV()).filter(v=>status(v)[0]==='block');const ld=tasksOf('lead',sess.p).filter(t=>!t.result&&t.at<Date.now());
 return{title:'Wartet auf dich',body:(A.length?'<span class="lbl">Rückfragen und Freigaben</span>'+A.map(askRow).join(''):'')+(bl.length?'<span class="lbl">Blockierte Fahrzeuge</span>'+bl.map(vbar).join(''):'')+(ld.length?'<span class="lbl">Anfragen über der Frist</span>'+ld.map(leadRow).join(''):'')||'<div class="empty">Alles erledigt. Nichts wartet auf dich.</div>'}})}
function ampeln(){const best=vehs().filter(v=>v.kind==='bestand'&&!done(v));
 const a1=best.filter(v=>v.ankauf&&days(v)>v.limitDays);const a2=best.filter(v=>v.ankauf&&!v.online&&durch(v)>v.zielDays);const a3=best.filter(v=>v.vk&&v.stage>0&&marge(v)<v.minMarge);
 const a4=Object.values(S.ask).filter(a=>expired(a));const ums=vehs().filter(v=>v.kind!=='bestand').reduce((s,v)=>s+(v.invoice||v.stage>=flow(v).length-2?v.amount:0),0)+S.cfg.monthGoal*0.62;
 const lvl=(n,y)=>n===0?'run':n<=y?'warn':'block';
 return[{k:'Standtage je Fahrzeug',a:'Verkauf',v:a1.length+' über Limit',s:lvl(a1.length,1),list:a1},{k:'Durchlaufzeit bis online',a:'Werkstatt, Aufbereitung',v:a2.length+' zu langsam',s:lvl(a2.length,1),list:a2},{k:'Rohertrag je Fahrzeug',a:'Gesamt',v:a3.length+' unter Mindestmarge',s:lvl(a3.length,1),list:a3},{k:'Offener Handlungsbedarf',a:'Alle',v:a4.length+' Zeituhren abgelaufen',s:lvl(a4.length,0),asks:a4},{k:'Umsatz Kundenaufträge',a:'Werkstatt, Aufbereitung',v:eur(ums)+' von '+eur(S.cfg.monthGoal),s:ums>=S.cfg.monthGoal?'run':ums>=S.cfg.monthGoal*.6?'warn':'block',list:vehs().filter(v=>v.kind!=='bestand')}]}
let openAmp=-1;
function sheetCockpit(){openSheet(()=>{const am=ampeln();return{title:'Cockpit',body:`<p class="note">Fünf Kennzahlen als Ampel. Ein Tipp öffnet die betroffenen Fahrzeuge.</p>${am.map((x,i)=>`<button class="amp s-${x.s}" data-amp="${i}"><span class="l"></span><span><b>${esc(x.k)}</b><br><span class="note">${esc(x.a)} · ${esc(({run:'im Ziel',warn:'beobachten',block:'handeln'})[x.s])}</span></span><span class="v">${esc(x.v)}</span></button>${openAmp===i?`<div class="vlist" style="padding:0 0 6px 12px">${x.asks?x.asks.map(askRow).join('')||'<div class="empty">Keine</div>':x.list.map(vbar).join('')||'<div class="empty">Keine Fahrzeuge betroffen</div>'}</div>`:''}`).join('')}`}})}
function sheetBestand(){openSheet(()=>{const best=vehs().filter(v=>v.kind==='bestand'&&!done(v));const by={};best.forEach(v=>{(by[stageName(v)]=by[stageName(v)]||[]).push(v)});const tot=best.reduce((s,v)=>s+marge(v),0);
 return{title:'Bestand nach Status',body:`<div class="grid2"><div class="kv"><b>Fahrzeuge im Bestand</b><span>${best.length}</span></div><div class="kv"><b>Rohertrag gesamt (geplant)</b><span>${eur(tot)}</span></div></div>${FLOW.bestand.map(x=>x[0]).filter(n=>by[n]).map(n=>`<span class="lbl">${esc(n)} (${by[n].length})</span>${by[n].map(vbar).join('')}`).join('')}`}})}
function sheetReport(){openSheet(()=>{const all=Object.values(S.veh);const grp=[['Bestandsfahrzeuge',all.filter(v=>v.kind==='bestand'&&!v.rework)],['Kundenaufträge',all.filter(v=>v.kind!=='bestand')],['Nacharbeit',all.filter(v=>v.rework)]];
 return{title:'Auswertung',body:`<p class="note">Gesamtbericht mit getrennten Abschnitten, Soll- und Ist-Zeiten. Export für den Steuerberater folgt mit der lexoffice-Anbindung.</p>${grp.map(([n,l])=>`<span class="lbl">${n} (${l.length})</span><div class="scroll"><table><thead><tr><th>Fahrzeug</th><th class="r">Soll h</th><th class="r">Ist h</th><th class="r">${n==='Kundenaufträge'?'Umsatz':'Rohertrag'}</th></tr></thead><tbody>${l.map(v=>`<tr><td>${esc(v.model)}</td><td class="r">${v.planH||'–'}</td><td class="r">${(v.istH||0).toFixed(1)}</td><td class="r">${eur(v.kind==='bestand'?marge(v):v.amount)}</td></tr>`).join('')||'<tr><td colspan="4">Keine</td></tr>'}</tbody></table></div>`).join('')}
 <span class="lbl">Weitere Werte (im Hintergrund gesammelt)</span><div class="grid2"><div class="kv"><b>Ø Antwortzeit Rückfragen</b><span>${avgResp()}</span></div><div class="kv"><b>Wartezeit auf Teile</b><span>${vehs().filter(v=>v.parts.some(p=>p.state!=='da')).length} Autos</span></div></div>`}})}
function avgResp(){const L=Object.values(S.ask).filter(a=>a.answeredAt);if(!L.length)return'noch keine';return Math.round(L.reduce((s,a)=>s+(a.answeredAt-a.created),0)/L.length/MIN)+' Min'}
function sheetLage(){openSheet(()=>{const areas=[['Werkstatt',['wl','me']],['Aufbereitung',['au']],['Verkauf',['an','om','vk']],['Büro',['bu']]];
 return{title:'Tageslage aller Bereiche',body:areas.map(([n,rs])=>{const l=vehs().filter(v=>rs.includes(stageRole(v))&&!done(v));const b=l.filter(v=>status(v)[0]==='block').length;const asks=Object.values(S.ask).filter(a=>!a.answer&&rs.includes(a.to)).length;
  return `<span class="lbl">${n}: ${l.length} offen, ${b} blockiert, ${asks} unbeantwortete Rückfragen</span>${l.map(vbar).join('')||'<div class="empty">Nichts offen</div>'}`}).join('')}})}
function sheetFluss(){openSheet(()=>{const l=vehs().filter(v=>stageRole(v)==='au'&&!done(v)).sort((a,b)=>a.order-b.order);
 return{title:'Fahrzeuge im Fluss',body:`<span class="lbl">Reihenfolge Aufbereitung heute</span>${l.map((v,i)=>`<div class="row"><b class="num" style="font-size:22px;width:1.2em">${i+1}</b><div class="grow"><div class="t">${esc(v.model)}</div><div class="m">${esc(nameOf(v.owner))} · ${esc(KIND[v.kind])}</div></div><button class="btn sm" data-ord="${esc(v.id)}|-1" aria-label="nach oben" ${i===0?'disabled':''}>▲</button><button class="btn sm" data-ord="${esc(v.id)}|1" aria-label="nach unten" ${i===l.length-1?'disabled':''}>▼</button></div>`).join('')||'<div class="empty">Keine Fahrzeuge in der Aufbereitung</div>'}
 <span class="lbl">Alle Stationen</span>${vehs().filter(v=>!done(v)).map(vbar).join('')}`}})}
function sheetTeam(){openSheet(()=>{const L=Object.values(S.staff).filter(p=>sess.loc==='alle'||p.loc===sess.loc);
 return{title:'Team und Anwesenheit',body:L.map(p=>{const w=p.workedMin+(p.checkin?(Date.now()-p.checkin)/MIN:0);return `<div class="row"><div class="grow"><div class="t">${esc(p.name)}</div><div class="m">${p.roles.map(r=>esc(ROLES[r].n)).join(', ')} · ${esc(LOCS[p.loc])}</div></div>${pill(p.checkin?'run':'plan',p.checkin?'Da seit '+hm(p.checkin)+' · '+fmtH(w):'Nicht eingecheckt')}</div>`}).join('')}})}
let vSel={tpl:'',who:'',rec:''};
function sheetVerteilen(){openSheet(()=>{const site=Object.values(S.task).filter(t=>t.kind==='site'&&(sess.loc==='alle'||t.loc===sess.loc));const ppl=Object.values(S.staff).filter(p=>!p.roles.some(r=>isLead(r)));
 return{title:'Standortaufgaben verteilen',body:`<span class="lbl">1. Aufgabe antippen</span><div class="chips">${S.cfg.fixed.map(f=>`<button class="chip ${vSel.tpl===f?'on':''}" data-vs="tpl|${esc(f)}">${esc(f)}</button>`).join('')}</div>
 <label class="lbl" for="vfree">oder eigene Aufgabe</label><input type="text" id="vfree" placeholder="z. B. Reifenlager aufräumen">
 <span class="lbl">2. Mitarbeiter wählen</span><div class="chips">${ppl.map(p=>`<button class="chip ${vSel.who===p.id?'on':''}" data-vs="who|${esc(p.id)}">${esc(p.name)}</button>`).join('')}</div>
 <span class="lbl">3. Wiederholung</span><div class="chips">${['','täglich 08:00','täglich 17:00','Mo 07:30','Fr 16:00'].map(x=>`<button class="chip ${vSel.rec===x?'on':''}" data-vs="rec|${esc(x)}">${x||'einmalig'}</button>`).join('')}</div>
 <span class="lbl">Heute am Standort</span>${site.map(taskRow).join('')}`,foot:`<button class="btn p grow" data-act="verteilen">Aufgabe verteilen</button>`}})}
function taskRow(t){const d=doneToday(t);return `<div class="row"><div class="grow"><div class="t">${esc(t.title)}</div><div class="m">${esc(nameOf(t.who))}${t.rec?' · '+esc(t.rec):' · einmalig'}${d?' · erledigt '+hm(t.doneAt):''}</div></div>${d?pill('run','Erledigt'):(t.who===sess.p?`<button class="btn sm g" data-tdone="${esc(t.id)}">Erledigt</button>`:pill('plan','Offen'))}</div>`}
function sheetMyTasks(){openSheet(()=>({title:'Meine Aufgaben heute',body:tasksOf('site',sess.p).sort((a,b)=>doneToday(a)-doneToday(b)).map(taskRow).join('')||'<div class="empty">Keine Aufgaben</div>'}))}
function sheetCheck(){openSheet(()=>({title:'Standort-Checkliste',body:Object.values(S.task).filter(t=>t.kind==='site'&&t.loc===me().loc).map(taskRow).join('')}))}
function sheetPunkte(){openSheet(()=>{const u=me();const all=Object.values(S.staff).sort((a,b)=>b.points-a.points);const badges=[['Schnellantworter','5 Rückfragen in der Zeit beantwortet',(u.fast||0)>=5],['Ohne Nacharbeit','10 Fahrzeuge ohne Nacharbeit',(u.noRework||0)>=10],['Tagesziel','8 Aufgaben an einem Tag',u.done>=8],['Teamspieler','300 Punkte',u.points>=300]];
 return{title:'Meine Woche und Punkte',body:`<div class="grid2"><div class="kv"><b>Punkte</b><span class="num" style="font-size:28px">${u.points}</span></div><div class="kv"><b>Heute erledigt</b><span class="num" style="font-size:28px">${u.done} / 8</span></div></div>
 ${S.cfg.points.bonus?`<div class="flash">Prämie aktiv: ${esc(S.cfg.points.bonusText)}</div>`:''}
 <span class="lbl">Abzeichen</span><div class="chips">${badges.map(b=>`<span class="badge ${b[2]?'':'no'}" title="${esc(b[1])}">${b[2]?'★':'☆'} ${esc(b[0])}</span>`).join('')}</div><div class="note">${badges.map(b=>b[0]+': '+b[1]).join(' · ')}</div>
 <span class="lbl">Team-Rangliste</span>${all.map((p,i)=>`<div class="row"><b class="num" style="width:1.4em">${i+1}</b><div class="grow"><div class="t">${esc(p.name)}</div></div><b>${p.points}</b></div>`).join('')}`}})}
function leadRow(t){const v=t.veh&&S.veh[t.veh];const over=t.at<Date.now();return `<div class="row"><div class="grow"><div class="t">${esc(t.title)}</div><div class="m">${t.result?'Ergebnis: '+esc(t.result):'Antwortfrist '+hm(t.at)}${v?' · '+esc(v.nr):''}</div></div>${t.result?pill('run',t.result):`${pill(over?'block':'warn',over?'Frist überschritten':'offen')}<div class="chips" style="width:100%">${['Termin','Angebot','Kein Interesse'].map(x=>`<button class="chip" data-lead="${esc(t.id)}|${x}">${x}</button>`).join('')}</div>`}</div>`}
function sheetLeads(){openSheet(()=>({title:'Meine Anfragen',body:`<div class="note">Vorlage-Antwort: „Guten Tag, danke für Ihr Interesse. Das Fahrzeug ist verfügbar. Wann passt Ihnen eine Probefahrt?“</div>${tasksOf('lead',sess.p).sort((a,b)=>!!a.result-!!b.result||a.at-b.at).map(leadRow).join('')||'<div class="empty">Keine Anfragen</div>'}`}))}
function sheetTermine(){openSheet(()=>({title:'Termine heute',body:tasksOf('termin',sess.p).sort((a,b)=>a.at-b.at).map(t=>`<div class="row"><b class="num" style="font-size:22px">${hm(t.at)}</b><div class="grow"><div class="t">${esc(t.title)}</div><div class="m">Führerschein-Foto, Probefahrtvereinbarung, km vorher/nachher</div></div>${t.doneAt?pill('run','Erledigt'):`<button class="btn sm g" data-tdone="${esc(t.id)}">Erledigt</button>`}</div>`).join('')||'<div class="empty">Keine Termine</div>'}))}
function sheetZiel(){openSheet(()=>{const sold=vehs().filter(v=>v.kind==='bestand'&&v.stage>=7);return{title:'Verkaufsziel',body:`<div class="kv"><b>Verkauft diesen Monat</b><span class="num" style="font-size:30px">${sold.length} von ${S.cfg.soldGoal}</span><div class="bar"><i style="width:${Math.min(100,sold.length/S.cfg.soldGoal*100)}%"></i></div></div>${sold.map(vbar).join('')}`}})}
function sheetTeile(){openSheet(()=>{const l=werkV().filter(v=>v.parts.length);return{title:'Teile und Sperren',body:`<p class="note">Ein Fahrzeug kommt erst in den Werkstattplan, wenn alle Teile bestätigt, bestellt oder angekommen sind.</p>${l.map(vbar).join('')||'<div class="empty">Keine Sperren</div>'}`}})}
function sheetParts(title,state){openSheet(()=>{const L=[];vehs().forEach(v=>v.parts.forEach((p,i)=>{if(p.state===state)L.push([v,p,i])}));
 return{title:esc(title),body:L.map(([v,p,i])=>`<div class="row"><div class="grow"><div class="t">${esc(p.name)}</div><div class="m">${esc(v.model)} · ${esc(p.sup)} · ${eur(p.price)}</div></div><button class="btn sm ${state==='offen'?'p':'g'}" data-part="${esc(v.id)}|${i}">${state==='offen'?'Bestellt':'Eingang buchen'}</button></div>`).join('')||'<div class="empty">Nichts offen</div>'}})}
function sheetLief(){openSheet(()=>({title:'Lieferanten',body:S.cfg.suppliers.map(s=>{let n=0;vehs().forEach(v=>v.parts.forEach(p=>{if(p.sup===s&&p.state!=='da')n++}));return `<div class="row"><div class="grow"><div class="t">${esc(s)}</div><div class="m">${n} offene Positionen</div></div></div>`}).join('')}))}
function sheetRechnung(){openSheet(()=>{const l=atStage(['Rechnung & Abholung']);return{title:'Rechnungen',body:`<p class="note">Rechnungen entstehen aus den Auftragspositionen. Buchhaltung über lexoffice: die Übergabe ist in dieser Testversion simuliert.</p>${l.map(v=>`<div class="row"><div class="grow"><div class="t">${esc(v.customer)} · ${esc(v.model)}</div><div class="m">${eur(v.amount)} · ${esc(KIND[v.kind])}</div></div>${v.invoice?pill('run','An lexoffice übergeben'):`<button class="btn sm p" data-inv="${esc(v.id)}">An lexoffice</button>`}</div>`).join('')||'<div class="empty">Keine offenen Rechnungen</div>'}`}})}
function sheetBelege(){openSheet(()=>{const l=tasksOf('beleg').filter(t=>!t.doneAt);const vs=vehs().filter(v=>v.kind==='bestand'&&!done(v));return{title:'Belege zuordnen',body:l.map(t=>`<div class="row"><div class="grow"><div class="t">${esc(t.title)}</div><label class="lbl" for="bz-${esc(t.id)}">Fahrzeug</label><select id="bz-${esc(t.id)}">${vs.map(v=>`<option value="${esc(v.id)}">${esc(v.model)} · ${esc(v.nr)}</option>`).join('')}</select></div><button class="btn sm p" data-beleg="${esc(t.id)}">Zuordnen</button></div>`).join('')||'<div class="empty">Alle Belege zugeordnet</div>'}})}
function sheetPreis(){openSheet(()=>{const l=atStage(['Online']).filter(v=>warns(v).length);return{title:'Preisalarme',body:l.map(v=>`<div class="row"><div class="grow"><div class="t">${esc(v.model)}</div><div class="m">${esc(warns(v).map(w=>w[1]).join(', '))} · Preis ${eur(v.vk)}</div></div><button class="btn sm p" data-preis="${esc(v.id)}">Senkung vorschlagen</button></div>`).join('')||'<div class="empty">Keine Preisalarme</div>'}})}
function sheetAnkauf(){openSheet(()=>({title:'Neuer Ankauf',body:`<p class="note">FIN-Scan per Kamera folgt in der App-Version; hier FIN eintippen.</p>
 <label class="lbl" for="nk-fin">FIN</label><input type="text" id="nk-fin" placeholder="17 Zeichen" maxlength="17">
 <label class="lbl" for="nk-model">Modell</label><input type="text" id="nk-model" placeholder="z. B. VW Polo 1.0 TSI">
 <div class="grid2"><div><label class="lbl" for="nk-km">Kilometer</label><input type="number" id="nk-km" inputmode="numeric"></div><div><label class="lbl" for="nk-ek">Angebot Einkauf €</label><input type="number" id="nk-ek" inputmode="numeric"></div><div><label class="lbl" for="nk-rep">Reparatur geschätzt €</label><input type="number" id="nk-rep" value="300"></div><div><label class="lbl" for="nk-vk">Zielverkauf €</label><input type="number" id="nk-vk" inputmode="numeric"></div></div>`,foot:`<button class="btn p grow" data-act="ankauf">Bewertung anlegen und Freigabe anfragen</button>`}))}
function sheetBefund(cur){if(!cur){toast('Kein Auftrag ausgewählt');return}openSheet(()=>({title:'Befund · '+esc(cur.model),body:`<p class="note">Befund mit Ampel. Daraus wird der Kostenvoranschlag zur Freigabe.</p>
 <label class="lbl" for="bf-text">Befund</label><textarea id="bf-text">Bremsbeläge hinten unter 3 mm</textarea>
 <span class="lbl">Ampel</span><div class="chips">${[['ok','ok'],['bald','bald'],['sofort','sofort']].map(([k,l])=>`<button class="chip ${befAmp===k?'on':''}" data-bamp="${k}">${l}</button>`).join('')}</div>
 <label class="lbl" for="bf-eur">Kosten €</label><input type="number" id="bf-eur" value="190">`,foot:`<button class="btn p grow" data-kv="${esc(cur.id)}">Kostenvoranschlag zur Freigabe</button>`}))}
let befAmp='bald';
// Admin
function sheetPakete(){openSheet(()=>({title:'Pakete und Leistungen',body:`${S.cfg.packages.map((p,i)=>`<div class="row"><div class="grow"><div class="t">${esc(p.name)}</div><div class="m">${p.h} h Plan · ${eur(p.price)} · ${esc(p.check.join(', '))}</div></div>${i?`<button class="btn sm" data-delpak="${i}">Entfernen</button>`:''}</div>`).join('')}
 <span class="lbl">Neues Paket</span><label class="lbl" for="pk-n">Name</label><input type="text" id="pk-n" placeholder="z. B. Lederpflege"><div class="grid2"><div><label class="lbl" for="pk-h">Plan-Zeit h</label><input type="number" id="pk-h" value="2"></div><div><label class="lbl" for="pk-p">Preis €</label><input type="number" id="pk-p" value="89"></div></div><label class="lbl" for="pk-c">Checkliste (mit Komma getrennt)</label><input type="text" id="pk-c" placeholder="Reinigen, Pflegen, Versiegeln">`,foot:`<button class="btn p grow" data-act="addpak">Paket anlegen</button>`}))}
function sheetWerte(){openSheet(()=>{const c=S.cfg;const num=(k,l,u)=>`<div><label class="lbl" for="cf-${k}">${l}</label><input type="number" id="cf-${k}" value="${c[k]}" data-cfg="${k}"></div>`;
 return{title:'Werte und Formeln',body:`<span class="lbl">Standardwerte für neue Fahrzeuge</span><div class="grid2">${num('limitDays','Standtage-Limit (Tage)')}${num('zielDays','Ziel-Durchlaufzeit (Tage)')}${num('minMarge','Mindestmarge €')}${num('monthGoal','Monatsziel Kundenumsatz €')}${num('weekGoal','Team-Ziel Autos / Woche')}${num('soldGoal','Verkaufsziel / Monat')}</div>
 <span class="lbl">Formel Rohertrag: Verkaufspreis − Einkauf ${['teile','aufb','fremd'].filter(k=>c.formula[k]).map(k=>'− '+({teile:'Teile',aufb:'Aufbereitung',fremd:'Fremdleistung'})[k]).join(' ')}</span><div class="chips">${['teile','aufb','fremd'].map(k=>`<button class="chip ${c.formula[k]?'on':''}" data-form="${k}">${({teile:'Teile',aufb:'Aufbereitung',fremd:'Fremdleistung'})[k]} abziehen</button>`).join('')}</div>
 <span class="lbl">Zeituhren für Rückfragen (Minuten)</span><div class="grid2">${Object.keys(ASKK).map(k=>`<div><label class="lbl" for="tm-${k}">${ASKK[k]}</label><input type="number" id="tm-${k}" value="${c.timers[k]}" data-timer="${k}"></div>`).join('')}</div>`}})}
function sheetRollen(){openSheet(()=>({title:'Rollen und Rechte',body:`${Object.values(S.staff).map(p=>`<div class="row"><div class="grow"><div class="t">${esc(p.name)}</div><div class="m">${esc(LOCS[p.loc])}</div><div class="chips" style="margin-top:6px">${Object.keys(ROLES).filter(r=>r!=='admin').map(r=>`<button class="chip ${p.roles.includes(r)?'on':''}" data-prole="${esc(p.id)}|${r}" style="min-height:34px;padding:4px 10px;font-size:13px">${esc(ROLES[r].n)}</button>`).join('')}</div></div></div>`).join('')}
 <span class="lbl">Neue Person</span><label class="lbl" for="np-n">Name</label><input type="text" id="np-n" placeholder="Vor- und Nachname"><label class="lbl" for="np-r">Rolle</label><select id="np-r">${Object.entries(ROLES).filter(([k])=>k!=='admin').map(([k,r])=>`<option value="${k}">${esc(r.n)}</option>`).join('')}</select><label class="lbl" for="np-l">Standort</label><select id="np-l">${Object.entries(LOCS).map(([k,n])=>`<option value="${k}">${n}</option>`).join('')}</select>`,foot:`<button class="btn p grow" data-act="addperson">Person anlegen</button>`}))}
function sheetVorlagen(){openSheet(()=>{const p=S.cfg.points;return{title:'Feste Aufgaben und Vorlagen',body:`<span class="lbl">Feste Standortaufgaben</span>${S.cfg.fixed.map((f,i)=>`<div class="row"><div class="grow t">${esc(f)}</div><button class="btn sm" data-delfix="${i}">Entfernen</button></div>`).join('')}<label class="lbl" for="fx-n">Neue Vorlage</label><input type="text" id="fx-n" placeholder="z. B. Schlüsselkasten prüfen"><button class="btn" data-act="addfix">Vorlage hinzufügen</button>
 <span class="lbl">Punkte und Prämien</span><div class="grid2"><div><label class="lbl" for="pt-task">Punkte je Aufgabe</label><input type="number" id="pt-task" value="${p.task}" data-pts="task"></div><div><label class="lbl" for="pt-fast">Bonus schnelle Antwort</label><input type="number" id="pt-fast" value="${p.fast}" data-pts="fast"></div></div>
 <div class="row"><div class="grow"><div class="t">Echte Prämie koppeln</div><div class="m">${esc(p.bonusText)}</div></div><button class="btn sm ${p.bonus?'g':''}" data-act="bonus">${p.bonus?'An':'Aus'}</button></div>`}})}

// ---------- Pop-ups ----------
let snoozed=new Set(),popCur=null,popMode=null,compo=null;
function checkPop(){
 if($('#pop').classList.contains('on')){if(popMode==='ask'&&popCur&&S.ask[popCur]&&S.ask[popCur].answer){hidePop()}else{const a=document.activeElement;if(!(a&&$('#pop').contains(a)&&/INPUT|TEXTAREA/.test(a.tagName))&&popMode==='ask')drawAskPop(popCur);return}}
 const back=answersBack()[0];if(back){showAnswerPop(back);return}
 const a=myAsks().find(x=>!snoozed.has(x.id));if(a)showAskPop(a.id)}
function showAskPop(id){popCur=id;popMode='ask';drawAskPop(id);$('#pop').classList.add('on');$('#popveil').classList.add('on')}
function drawAskPop(id){const a=S.ask[id];if(!a)return hidePop();const v=a.veh&&S.veh[a.veh];const opts=a.opts||ASKOPT[a.kind]||['Ja','Nein'];const ex=expired(a);
 $('#pop').innerHTML=`<div class="ph"><div style="flex:1"><span class="pill s-${ex?'block':a.kind==='hilfe'?'block':'warn'}">${esc(ASKK[a.kind])}${a.to!==sess.r?' · eskaliert':''}</span><h2 style="margin-top:8px">${esc(nameOf(a.fromP))} fragt</h2><div class="note">${esc(ROLES[a.from].n)}${v?' · '+esc(v.model)+' · '+esc(v.nr):''}</div></div></div>
 <div class="pb"><div class="ptext">${esc(a.text)}</div>
 ${a.min?`<div class="timer s-${ex?'block':'warn'}"><span>${ex?'Zeit abgelaufen, an Standortleiter und Geschäftsführung eskaliert':'Antwort fällig in <span data-dl="'+(a.created+a.min*MIN)+'"></span>'}</span></div><div class="bar"><i style="width:${Math.max(0,Math.min(100,left(a)/(a.min*MIN)*100))}%;background:var(--${ex?'rot':'gelb'})"></i></div>`:''}
 ${v&&v.kind==='bestand'&&(a.kind==='kv'||a.kind==='preis'||a.kind==='geld')?`<div class="note">Rohertrag aktuell ${eur(marge(v))}, danach ${eur(marge(v)-(a.amount||0))} (Mindestmarge ${eur(v.minMarge)})</div>`:''}
 <div class="sugg">${opts.map((o,i)=>`<button class="btn ${i===0?'p':''}" data-ans="${esc(o)}">${esc(o)}</button>`).join('')}</div>
 <div class="reply"><input type="text" id="ans-text" placeholder="Kurze Antwort tippen …" aria-label="Eigene Antwort">${dict?'<button class="btn mic" data-mic="ans-text" aria-label="Spracheingabe">🎤</button>':''}<button class="btn" data-act="anstext">Senden</button></div>
 <div style="display:flex;gap:8px">${v?`<button class="btn grow" data-act="popakte">Fahrzeugakte</button>`:''}<button class="btn grow" data-act="snooze">Später</button></div></div>`;tick()}
function showAnswerPop(a){popCur=a.id;popMode='back';const v=a.veh&&S.veh[a.veh];
 $('#pop').innerHTML=`<div class="ph"><div style="flex:1"><span class="pill s-run">Antwort erhalten</span><h2 style="margin-top:8px">${esc(nameOf(a.answeredBy))}: „${esc(a.answer)}“</h2><div class="note">auf deine ${esc(ASKK[a.kind])}${v?' · '+esc(v.model):''}</div></div></div><div class="pb"><div class="note">${esc(a.text)}</div><button class="btn p" data-act="seen">Verstanden</button></div>`;
 $('#pop').classList.add('on');$('#popveil').classList.add('on')}
function hidePop(){$('#pop').classList.remove('on');$('#popveil').classList.remove('on');popCur=null;popMode=null;stopMic()}
function compose(o){popMode='compose';compo=Object.assign({kind:'frage',to:null,veh:null},o);drawCompose();$('#pop').classList.add('on');$('#popveil').classList.add('on')}
function drawCompose(){const c=compo;const v=c.veh&&S.veh[c.veh];const targets=c.kind==='hilfe'?[LEAD[sess.r]||'sl']:Object.keys(ROLES).filter(r=>r!=='admin'&&r!==sess.r);
 const presets={hilfe:['Kunde wartet, brauche Hilfe','Unklar, wie es weitergeht','Maschine defekt'],mangel:['Steinschlag Frontscheibe','Delle Tür hinten','Felge beschädigt'],teile:['Teil auf Lager?','Original oder Zubehör?','Wann kommt das Teil?'],frage:['Wann ist das Auto fertig?','Kannst du kurz kommen?','Ist das so freigegeben?']}[c.kind]||[];
 $('#pop').innerHTML=`<div class="ph"><h2>${esc(ASKK[c.kind])}${v?' · '+esc(v.model):''}</h2><button class="x" data-act="cancelc">Abbrechen</button></div><div class="pb">
 ${c.kind==='frage'?`<span class="lbl">An wen?</span><div class="chips">${targets.map(r=>`<button class="chip ${c.to===r?'on':''}" data-to="${r}">${esc(ROLES[r].n)}</button>`).join('')}</div>`:`<div class="note">Geht an: ${esc(ROLES[c.to||LEAD[sess.r]||'sl'].n)} · Antwort innerhalb ${S.cfg.timers[c.kind]} Min, sonst Eskalation</div>`}
 ${c.kind!=='frage'||!c.veh?`<label class="lbl" for="c-veh">Fahrzeug (optional)</label><select id="c-veh"><option value="">ohne Fahrzeug</option>${vehs().filter(x=>!done(x)).map(x=>`<option value="${esc(x.id)}" ${c.veh===x.id?'selected':''}>${esc(x.model)} · ${esc(x.nr)}</option>`).join('')}</select>`:''}
 <span class="lbl">Schnelltext</span><div class="chips">${presets.map(p=>`<button class="chip" data-preset="${esc(p)}">${esc(p)}</button>`).join('')}</div>
 <div class="reply" style="grid-template-columns:minmax(0,1fr) auto"><textarea id="c-text" placeholder="Text oder Sprachnachricht">${esc(c.text||'')}</textarea>${dict?'<button class="btn mic" data-mic="c-text" aria-label="Spracheingabe">🎤</button>':''}</div>
 ${c.kind==='mangel'?'<label class="lbl" for="c-foto">Foto (optional)</label><input type="file" id="c-foto" accept="image/*">':''}
 <button class="btn p" data-act="sendc">Senden</button></div>`}

// ---------- Toast / Effekte ----------
let tt=null;function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('on');clearTimeout(tt);tt=setTimeout(()=>e.classList.remove('on'),2800)}
function burst(t){const b=document.createElement('div');b.className='burst';b.innerHTML=`<div>${esc(t)}</div>`;document.body.appendChild(b);setTimeout(()=>b.remove(),1200)}
function bigToast(t){burst(t)}
function tick(){document.querySelectorAll('[data-dl]').forEach(e=>{const ms=+e.dataset.dl-Date.now();if(ms<=0){e.textContent='0:00';return}const s=Math.floor(ms/1000);e.textContent=Math.floor(s/60)+':'+String(s%60).padStart(2,'0')+' Min'})}
setInterval(()=>{tick();if(S.cfg&&sess.r){const exNow=Object.values(S.ask).filter(expired).map(a=>a.id).join();if(exNow!==tick.last){tick.last=exNow;render()}}},1000);
setInterval(()=>{if(S.cfg&&sess.r&&!stack.length)renderHome()},30000);

// ---------- Diktat ----------
let dict=null,micTarget=null,micLive=false;
(async()=>{try{if(window.claude&&window.claude.use){dict=await window.claude.use('dictation');if(dict){dict.onFinal(({text})=>{const el=micTarget&&document.getElementById(micTarget);if(el)el.value=(el.value+' '+text).trim()});dict.onState(({state})=>{micLive=state==='listening';document.querySelectorAll('[data-mic]').forEach(b=>b.classList.toggle('live',micLive))})}}}catch(e){dict=null}})();
function stopMic(){if(dict&&micLive)dict.stop().catch(()=>{})}

// ---------- Ereignisse ----------
document.addEventListener('click',e=>{
 const b=e.target.closest('button,[data-akte]');if(!b)return;const ds=b.dataset;
 if(ds.enter){const[r,p]=ds.enter.split('|');snoozed=new Set();sess.r=r;sess.p=p;sess.loc='alle';saveSess();closeAll();render();return}
 if(ds.regrole){const k=ds.regrole;reg.roles=reg.roles.includes(k)?reg.roles.filter(x=>x!==k):reg.roles.concat(k);renderRegister();return}
 if(ds.regloc){reg.loc=ds.regloc;renderRegister();return}
 if(ds.pick){sess.p=ds.pick;sess.out=true;sess.r=null;snoozed=new Set();saveSess();render();return}
 if(ds.role){sess.r=ds.role;sess.loc='alle';snoozed=new Set();saveSess();closeAll();render();return}
 if(ds.addrole){const u=me();u.roles.push(ds.addrole);put('staff',u);return}
 if(ds.tile!==undefined){const t=tilesCache[+ds.tile];if(t)t.open();return}
 if(ds.akte){if(b.closest('#pop'))hidePop();openAkte(ds.akte);return}
 if(ds.openask){showAskPop(ds.openask);return}
 if(ds.ans){answer(popCur,ds.ans,'tipp');hidePop();checkPop();return}
 if(ds.adv){const v=S.veh[ds.adv];if(v.kind==='bestand'&&stageName(v)==='Eingangsprüfung'&&v.parts.some(p=>p.state==='offen')){toast('Teile-Sperre: erst alle Teile bestätigen oder bestellen');return}advance(v);return}
 if(ds.run){const v=S.veh[ds.run];if(v.runBy===sess.p){v.istH=+(v.istH+(Date.now()-v.runStart)/36e5).toFixed(2);v.runBy=null;v.runStart=null;v.state='warn';v.note='Pausiert';}else{v.runBy=sess.p;v.runStart=Date.now();v.state='run';v.note='';v.owner=sess.p;v.hist.push({ts:Date.now(),who:me().name,text:stageName(v)+' gestartet'})}put('veh',v);return}
 if(ds.ask){compose({kind:'frage',veh:ds.ask});return}
 if(ds.amp!==undefined){openAmp=openAmp===+ds.amp?-1:+ds.amp;drawSheet();return}
 if(ds.ord){const[id,dir]=ds.ord.split('|');const l=vehs().filter(v=>stageRole(v)==='au'&&!done(v)).sort((a,b)=>a.order-b.order);l.forEach((v,i)=>v.order=i);const i=l.findIndex(v=>v.id===id),j=i+(+dir);if(j<0||j>=l.length)return;[l[i].order,l[j].order]=[l[j].order,l[i].order];put('veh',l[i]);put('veh',l[j]);return}
 if(ds.vs){const[k,v]=ds.vs.split('|');vSel[k]=v;drawSheet();return}
 if(ds.tdone){const t=S.task[ds.tdone];t.doneAt=Date.now();put('task',t);score(S.cfg.points.task);return}
 if(ds.lead){const[id,r]=ds.lead.split('|');const t=S.task[id];t.result=r;put('task',t);score(S.cfg.points.task+(t.at>Date.now()?S.cfg.points.fast:0));return}
 if(ds.part){const[id,i]=ds.part.split('|');const v=S.veh[id];const p=v.parts[+i];if(p.state==='offen'){p.state='bestellt';v.hist.push({ts:Date.now(),who:me().name,text:'Bestellt: '+p.name})}else{p.state='da';v.hist.push({ts:Date.now(),who:me().name,text:'Wareneingang: '+p.name});if(!v.parts.some(x=>x.state!=='da')&&v.state==='block'){v.state='plan';v.note='Teile da, bereit'}toast(nameOf(v.owner)+' ist benachrichtigt: Teil ist da')}put('veh',v);score(S.cfg.points.task);return}
 if(ds.inv){const v=S.veh[ds.inv];v.invoice=Date.now();v.hist.push({ts:Date.now(),who:me().name,text:'Rechnung '+eur(v.amount)+' an lexoffice übergeben (Demo)'});put('veh',v);advance(v,'Rechnung gestellt, Kunde informiert');return}
 if(ds.beleg){const t=S.task[ds.beleg];const vid=$('#bz-'+ds.beleg).value;const v=S.veh[vid];if(v){v.fremd+=t.amount||0;v.hist.push({ts:Date.now(),who:me().name,text:'Beleg zugeordnet: '+t.title});put('veh',v)}t.doneAt=Date.now();t.veh=vid;put('task',t);score(S.cfg.points.task);return}
 if(ds.preis){const v=S.veh[ds.preis];const neu=Math.round(v.vk*0.95/10)*10;sendAsk({kind:'preis',to:'vl',veh:v.id,amount:v.vk-neu,text:v.model+': Preis von '+eur(v.vk)+' auf '+eur(neu)+' senken?'});return}
 if(ds.doc){const[id,k]=ds.doc.split('|');if(!['bu','gf','vl','an'].includes(sess.r)){toast('Dokumente pflegt das Büro');return}const v=S.veh[id];v.docs[k]=!v.docs[k];v.hist.push({ts:Date.now(),who:me().name,text:'Dokument '+k+(v.docs[k]?' hochgeladen':' als fehlend markiert')});put('veh',v);return}
 if(ds.bamp){befAmp=ds.bamp;drawSheet();return}
 if(ds.kv){const v=S.veh[ds.kv];const txt=$('#bf-text').value.trim();const amt=+$('#bf-eur').value||0;v.hist.push({ts:Date.now(),who:me().name,text:'Befund ('+befAmp+'): '+txt});put('veh',v);sendAsk({kind:'kv',to:v.kind==='bestand'?'vl':'wl',veh:v.id,amount:amt,text:v.model+': '+txt+' ('+befAmp+'). Kostenvoranschlag '+eur(amt)+'. Reparieren?'});back();return}
 if(ds.to){compo.to=ds.to;compo.text=$('#c-text').value;drawCompose();return}
 if(ds.preset){const el=$('#c-text');el.value=ds.preset;return}
 if(ds.mic){if(!dict)return;if(micLive){dict.stop().catch(()=>{});return}micTarget=ds.mic;dict.start().catch(()=>{});return}
 if(ds.form){const c=S.cfg;c.formula[ds.form]=!c.formula[ds.form];putCfg(c,'Formel Rohertrag: '+ds.form+(c.formula[ds.form]?' wird abgezogen':' wird nicht abgezogen'));drawSheet();return}
 if(ds.prole){const[id,r]=ds.prole.split('|');const p=S.staff[id];if(p.roles.includes(r)){if(p.roles.length===1){toast('Jede Person braucht mindestens eine Rolle');return}p.roles=p.roles.filter(x=>x!==r)}else p.roles.push(r);put('staff',p);log('Rolle '+ROLES[r].n+(p.roles.includes(r)?' an ':' entfernt von ')+p.name);return}
 if(ds.delpak){const c=S.cfg;const n=c.packages[+ds.delpak].name;c.packages.splice(+ds.delpak,1);putCfg(c,'Paket entfernt: '+n);return}
 if(ds.delfix){const c=S.cfg;const n=c.fixed[+ds.delfix];c.fixed.splice(+ds.delfix,1);putCfg(c,'Vorlage entfernt: '+n);return}
 const a=ds.act;if(!a)return;
 const acts={
  home:()=>{closeAll();hidePop();window.scrollTo(0,0)},close:closeAll,back,
  switch:()=>{sess.r=null;saveSess();closeAll();render()},
  logout:()=>{sess.p=null;sess.r=null;sess.out=true;saveSess();render()},
  register:()=>{const name=$('#rg-name').value.trim();if(!name){toast('Bitte deinen Namen eingeben');return}if(!reg.roles.length){toast('Bitte mindestens eine Rolle antippen');return}
   const all=Object.values(S.staff);let p=all.find(x=>!x.real&&x.roles.includes(reg.roles[0])&&x.loc===reg.loc)||all.find(x=>!x.real&&x.roles.includes(reg.roles[0]));
   if(p){const old=p.name;p.name=name;p.roles=Array.from(new Set(reg.roles.concat(p.roles.filter(r=>reg.roles.includes(r)))));p.loc=reg.loc;p.real=true;p.uid=myUid||null;p.points=0;p.done=0;p.checkin=null;p.workedMin=0;put('staff',p);toast('Willkommen! Du übernimmst die Beispiel-Aufgaben von '+old)}
   else{p={id:uid('s'),name,roles:reg.roles.slice(),loc:reg.loc,real:true,uid:myUid||null,points:0,done:0,doneDay:today(),fast:0,checkin:null,workedMin:0,noRework:0};put('staff',p);toast('Willkommen bei Torque Trade!')}
   S.cfg&&log('Registriert: '+name+' als '+reg.roles.map(r=>ROLES[r].n).join(', '));
   sess.p=p.id;sess.out=false;sess.r=p.roles.length===1?p.roles[0]:null;saveSess();reg={roles:[],loc:'nord'};render()},
  admin:()=>{sess.r='admin';saveSess();closeAll();render()},
  checkin:()=>{const u=me();if(u.checkin){u.workedMin+=(Date.now()-u.checkin)/MIN;u.checkin=null;toast('Ausgecheckt. Offene Aufgaben bleiben für morgen sichtbar.')}else{u.checkin=Date.now();toast('Eingecheckt um '+hm(u.checkin)+'. Gesamtarbeitszeit läuft.')}put('staff',u)},
  need:needSheet,
  react:()=>{const A=myAsks();if(A.length)showAskPop(A[0].id);else toast('Nichts offen. Alles beantwortet.')},
  hilfe:()=>compose({kind:'hilfe',to:LEAD[sess.r]||'sl'}),
  snooze:()=>{snoozed.add(popCur);hidePop();toast('Bleibt oben unter „wartet auf dich“');setTimeout(checkPop,50)},
  popakte:()=>{const id=S.ask[popCur].veh;snoozed.add(popCur);hidePop();openAkte(id)},
  anstext:()=>{const t=$('#ans-text').value.trim();if(!t){toast('Bitte erst eine Antwort tippen oder sprechen');return}answer(popCur,t,'text');hidePop();checkPop()},
  seen:()=>{const x=S.ask[popCur];x.seen=true;put('ask',x);hidePop();setTimeout(checkPop,50)},
  cancelc:()=>{hidePop();checkPop()},
  sendc:()=>{const t=$('#c-text').value.trim();if(!t){toast('Bitte kurz beschreiben, worum es geht');return}const to=compo.kind==='frage'?compo.to:(compo.to||LEAD[sess.r]||'sl');if(!to){toast('Bitte wählen, an wen die Frage geht');return}const vs=$('#c-veh');const veh=vs?vs.value||null:compo.veh;
   if(compo.kind==='mangel'&&veh){const v=S.veh[veh];v.state='warn';v.note='Mangel gemeldet, wartet';put('veh',v)}
   sendAsk({kind:compo.kind,to,veh,text:t});hidePop();checkPop()},
  teilefrage:()=>{const cur=mineV()[0];compose({kind:'teile',to:'wl',veh:cur&&cur.id})},
  verteilen:()=>{const title=($('#vfree').value.trim()||vSel.tpl);if(!title||!vSel.who){toast('Bitte Aufgabe und Mitarbeiter wählen');return}const p=S.staff[vSel.who];put('task',{id:uid('t'),kind:'site',title,who:p.id,rec:vSel.rec,loc:p.loc,doneAt:null,veh:null,result:null,at:null});toast(title+' an '+p.name+' verteilt');vSel={tpl:'',who:'',rec:''}},
  ankauf:()=>{const model=$('#nk-model').value.trim(),fin=$('#nk-fin').value.trim().toUpperCase(),km=+$('#nk-km').value||0,ek=+$('#nk-ek').value||0,rep=+$('#nk-rep').value||0,vk=+$('#nk-vk').value||0;if(!model||!ek){toast('Bitte mindestens Modell und Angebot eintragen');return}
   const c=S.cfg;const id=uid('v');const v={id,nr:'T-'+(1052+Object.keys(S.veh).length),model,fin:fin||'noch offen',km,kind:'bestand',loc:me().loc,stage:0,state:'warn',note:'Angebot '+eur(ek)+' in Freigabe',owner:sess.p,ek,vk,teile:rep,aufb:c.packages[0].price*0.7|0,fremd:0,limitDays:c.limitDays,zielDays:c.zielDays,minMarge:c.minMarge,ankauf:null,online:null,planH:0,istH:0,parts:[],docs:{brief:false,serviceheft:false,gutachten:false},hist:[{ts:Date.now(),who:me().name,text:'Bewertung angelegt'}],customer:'',amount:0,rework:false,runBy:null,runStart:null,order:9,invoice:null};
   put('veh',v);sendAsk({kind:'ankauf',to:'vl',veh:id,amount:ek,text:model+', '+km.toLocaleString('de-DE')+' km: Ankauf zu '+eur(ek)+'? Zielverkauf '+eur(vk)+', Rohertrag ca. '+eur(marge(v))+'.'});closeAll();openAkte(id)},
  addpak:()=>{const n=$('#pk-n').value.trim();if(!n){toast('Bitte einen Namen eingeben');return}const c=S.cfg;c.packages.push({name:n,h:+$('#pk-h').value||1,price:+$('#pk-p').value||0,check:$('#pk-c').value.split(',').map(s=>s.trim()).filter(Boolean)});putCfg(c,'Paket angelegt: '+n)},
  addperson:()=>{const n=$('#np-n').value.trim();if(!n){toast('Bitte einen Namen eingeben');return}const id=uid('s');put('staff',{id,name:n,roles:[$('#np-r').value],loc:$('#np-l').value,points:0,done:0,doneDay:today(),fast:0,checkin:null,workedMin:0,noRework:0});log('Person angelegt: '+n+' als '+ROLES[$('#np-r').value].n)},
  addfix:()=>{const n=$('#fx-n').value.trim();if(!n)return;const c=S.cfg;c.fixed.push(n);putCfg(c,'Vorlage hinzugefügt: '+n)},
  bonus:()=>{const c=S.cfg;c.points.bonus=!c.points.bonus;putCfg(c,'Prämie '+(c.points.bonus?'eingeschaltet':'ausgeschaltet'))},
  reset:()=>{resetDemo()}};
 if(acts[a])acts[a]();
});
document.addEventListener('input',e=>{const t=e.target;if(t.dataset.slide){const[id,k,u]=t.dataset.slide.split('|');$('#sv-'+k).textContent=(+t.value).toLocaleString('de-DE')+u}});
document.addEventListener('change',e=>{const t=e.target;
 if(t.id==='loc'){sess.loc=t.value;saveSess();render();return}
 if(t.dataset.slide){const[id,k]=t.dataset.slide.split('|');const v=S.veh[id];v[k]=+t.value;put('veh',v);return}
 if(t.dataset.cfg){const c=S.cfg;c[t.dataset.cfg]=+t.value;putCfg(c,'Standardwert '+t.dataset.cfg+' = '+t.value);return}
 if(t.dataset.timer){const c=S.cfg;c.timers[t.dataset.timer]=+t.value;putCfg(c,'Zeituhr '+ASKK[t.dataset.timer]+' = '+t.value+' Min');return}
 if(t.dataset.pts){const c=S.cfg;c.points[t.dataset.pts]=+t.value;putCfg(c,'Punkte '+t.dataset.pts+' = '+t.value);return}});
$('#veil').addEventListener('click',closeAll);
document.addEventListener('keydown',e=>{if(e.key==='Escape'){if($('#pop').classList.contains('on')&&popMode!=='back'){if(popMode==='ask')snoozed.add(popCur);hidePop()}else if(stack.length)back()}});

// ---------- Start ----------
loadLocal();render();connect();
(async()=>{try{if(window.claude&&window.claude.use){const us=await window.claude.use('user');if(us){myUid=await us.id();render()}}}catch(e){}})();
}
</script>
</body>
</html>
```
