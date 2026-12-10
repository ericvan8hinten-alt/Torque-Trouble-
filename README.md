# Torque Trade App

Arbeits-App für die Torque Trade GmbH (Verkauf und Ankauf, Aufbereitung, Werkstatt).

Erste Testversion: eine einzelne Datei `index.html`, die ohne Installation im Browser läuft.

## Ausprobieren

- Online-Testversion (Claude-Link): https://claude.ai/artifact/XdanJ9VV4iiN89vvXQn3Kh
  Dort sind die Daten zwischen allen angemeldeten Testern geteilt: eine Rückfrage vom Mechatroniker ploppt beim Werkstattleiter auf einem anderen Handy auf.
- Lokal: `index.html` im Browser öffnen. Dann speichert die App nur auf diesem Gerät (Testmodus).

## Mitarbeiter einladen

Der Link oben öffnet nur für eingeladene Personen. In Claude auf der App-Seite oben „Teilen“ wählen, die E-Mail-Adresse eintragen und als Rolle mindestens „Mitwirkender“ (Contributor) vergeben, damit die Person auch antworten und Aufgaben abhaken kann. Wer noch kein Claude-Konto hat, legt beim Öffnen des Links kostenlos eines an.

## Was drin ist

- Anmeldung: einmal registrieren (Name, Rolle, Standort), danach automatische Wiedererkennung über das Claude-Konto; Rollenwahl bei mehreren Rollen, separater Administrator-Zugang für Geschäftsführung und Standortleiter
- Je Rolle vier Kacheln im 2×2-Raster, Fahrzeuge als breite Balken, unten „Jetzt reagieren“ (Führung) oder „Soforthilfe“ (Mitarbeiter)
- Statusfarben lila (geplant), grün (läuft), gelb (braucht Aufmerksamkeit), rot (blockiert), immer mit Klartext
- Nur zwei Ebenen: Startbildschirm und Fahrzeugakte, Home-Knopf immer unten
- Rückfragen und Entscheidungen als Pop-up mit Antwortvorschlägen (Tipp, Text, Spracheingabe wo der Browser es erlaubt)
- Zeituhr je Rückfrage, Teile-Rückfrage 10 Minuten, danach Eskalation an Standortleiter und Geschäftsführung
- Teile-Sperre, Mangel-Meldung mit Rücksprung in die Werkstatt, Kostenvoranschlag, Geld-Freigaben ohne Betragsgrenze
- Check-in und Arbeitszeit, Start/Pause je Aufgabe mit Ist-Zeit
- Cockpit mit fünf Ampeln, Auswertung (Bestand, Kunden, Nacharbeit, Soll/Ist)
- Zielwerte je Fahrzeug per Schieberegler (Standtage-Limit, Ziel-Durchlaufzeit, Mindestmarge)
- Standortaufgaben (Betriebshelfer), einmalig oder wiederkehrend
- Spielprinzip: Fahrzeug als Mission, Tagesquest, Punkte, Team-Ziel, Abzeichen, Rangliste
- Admin: Pakete, Standardwerte, Formel Rohertrag, Zeituhren, Rollen, Vorlagen, Punkte und Prämie, Änderungsprotokoll

## Noch nicht drin (nächste Schritte)

- Echte Anmeldung je Mitarbeiter, eigenes Backend und Hosting
- mobile.de- und lexoffice-Schnittstellen (in der Testversion simuliert), n8n-Automatisierung
- Kamera, FIN-Scan, Push-Benachrichtigungen aufs Handy
- Kundenansicht

Alle Personen, Fahrzeuge und Beträge in der Testversion sind erfunden.
