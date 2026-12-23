# Ideen für die nächste Stufe des Quiz

## Durchsicht 22.12.2026: Vorschläge nach Wirkung gereiht

Grundlage: App und alle Fragen geprüft, Stundenvorbereitungen W7 bis W9 gelesen, Lernforschung
nachgeschlagen. **Nr. 1 und 2 sind seit 22.12. gebaut, Nr. 3 und Nr. 4 (auf Papier) seit 23.12.** (Auftrag Benedikt), der Rest wartet auf seine Entscheidung.

| Nr. | Vorschlag | Was die Lehrlinge davon haben | Aufwand | Braucht Entscheidung |
|---|---|---|---|---|
| 1 ✔ | **Rückblick:** Knopf ganz oben, fünf Fragen. Zwei vom letzten Thema, zwei vom Thema davor, eine ältere. Die App rechnet das aus den Freigabe-Daten aus. | Alter Stoff kommt von selbst wieder, als Einstieg in jede Stunde. Ohne Speicherung. | klein | nein |
| 2 ✔ | **Schularbeits-Probe:** 20 Fragen aus allen Themen der Schularbeit, mit Note. | Ein machbares Ziel statt 476 Fragen im Mischquiz zur 2. SA. Der Vorrat muss dafür nicht weiter gekürzt werden. | klein bis mittel | nein |
| 3 ✔ | **Zwei Abstimmungen im Klassenmodus:** Karten hoch, Ergebnis nicht auflösen, zwei Minuten zu zweit begründen, noch einmal Karten hoch, dann auflösen. | Die Klasse muss begründen statt raten. | klein | nein |
| 4 ✔ auf Papier (`karten.html`, 23.12.) | **Lernkartei:** Stapel mit 8 bis 10 Karten, gewusste Karten kommen an drei späteren Tagen wieder. | Am stärksten belegt für Wissen, das nach Wochen noch da ist. | mittel | **ja:** Der Lernstand müsste am Handy des Lehrlings gespeichert werden (nur dort, kein Name, nichts geht hinaus). Bisher gilt „keine Speicherung“. |
| 5 | **Bild- und Filmfragen:** kurze stumme 3D-Clips, wo sich etwas verändert (Homogenisieren, Käsebruch, Fett in der Trockenmasse, Conchieren), sonst ein Bild. | Abläufe sehen statt auswendig lernen. | groß, ein Clip als Probe | Probe ansehen |
| 6 | **Kundenfälle in Schritten:** Bedarf klären, Ware empfehlen, Einwand beantworten, je mit Begründung. | Übt das Beraten. Quizfragen allein leisten das nicht (siehe unten). | mittel | Fälle aus der Praxis von Benedikt |
| 7 | **Übergabe an Kahoot oder LMS.at:** Fragen aus den CSV-Dateien erzeugen statt abtippen. | Abwechslung, in LMS.at automatische Korrektur. | klein je Thema | welches Thema |

**Was die Forschung dazu sagt**

- Abfragen wirkt im echten Unterricht, aber vor allem bei Fakten: 53 Studien, 7.303 Lernende von 6 bis 18
  Jahren, im Schnitt g = 0,37, bei Faktenwissen 0,53. Für Verständnis und Abläufe fanden die Autorinnen
  keinen gesicherten Effekt. Verteiltes Üben: 0,20 (Ruitenburg u. a., DOI 10.1007/s10648-026-10225-5,
  gelesen in der Zusammenfassung von P. De Bruyckere, 31.10.2026). Studien nur mit Lehrlingen wurden
  nicht gefunden. → Nr. 1, 2, 6
- Wiederlernen an mehreren Tagen: Nach drei Wiederholungstagen wussten Lernende der 8. Schulstufe einen Monat
  später fast 60 % der Begriffe, der dritte Durchgang dauerte nur ein Drittel der Zeit. Empfohlen: Stapel
  mit 8 bis 10 Karten (Dunlosky u. a., Kapitel „Successive Relearning“; ein einzelnes Experiment). → Nr. 4
- Zeigt man das Ergebnis der ersten Abstimmung, laufen viele der Mehrheit nach (CBE Life Sciences
  Education, „Does Displaying the Class Results …“). → Nr. 3
- Erklärungen nach der Antwort wirken stärker (0,49) als nur „richtig/falsch“ (0,05) (Van der Kleij u. a.
  2015, Zahlen aus einer Zusammenfassung). Das macht das Quiz schon.
- Bewegte Bilder helfen, wenn man die Veränderung selbst sehen muss. Schmuck ohne Bezug zum Stoff stört
  (Höffler und Leutner 2007; Metaanalyse zu 181 Studien von R. Mayer). → Nr. 5

**Nicht empfohlen**

- **KI-Chat für die Lehrlinge im Quiz.** In einem Versuch mit fast 1.000 Schülerinnen und Schülern schnitt
  die Gruppe mit freiem Chat bei der Prüfung ohne KI um 17 % schlechter ab; mit eingebauten Hilfeschritten
  verschwand der Schaden, ein Gewinn blieb aus (Bastani u. a., PNAS 2025). Dazu Kosten, Konten, Datenschutz.
- **Ranglisten einzelner Lehrlinge** und **noch mehr Fragen.**

**Befunde an den Fragen (erledigt 22. und 23.12.)**

- Richtig/Falsch lässt sich in manchen Themen erraten: Diät 9 von 10 „falsch“, Biowaren 6 von 8.
- Wörter wie „immer“, „nur“, „ausschließlich“ stehen in 12 % der falschen, aber nur in 5 % der richtigen
  Antworten (Multiple Choice). Mitnehmen beim Ausrichten auf die Fragenkataloge (bis Fr 08.01.).
- Klassenmodus auf 1280 × 720: Bei 35 von 345 Fragen zur 2. SA musste man zum Knopf „Auflösen“ scrollen. Seit 23.12. passt alles.

---


Stand 25.10.2026 · Zum Durchsehen für Benedikt, nachdem alle Themen auf den Kernstoff gebracht
sind. Nichts davon ist gebaut. Alle Vorschläge halten die Grundregeln ein: reines
HTML/CSS/JavaScript, keine Anmeldung, keine Speicherung, kein Tracking, nichts von außen geladen.

## 1. Offene Fragen, die das Quiz selbst korrigiert (neuer Fragetyp „OA“)

Die Lehrlinge tippen die Antwort in ein Textfeld. Das Quiz prüft sie gegen **Schlüsselbegriffe**
und zeigt danach die Musterantwort, mit Häkchen bei jedem gefundenen Begriff und einem Hinweis
auf jeden fehlenden.

- **Tolerant gegen Tippfehler:** Groß-/Kleinschreibung, Umlaute (ae/ä), Bindestriche und ein bis
  zwei vertippte Buchstaben zählen trotzdem (Edit-Distanz). „Pasteurisiren“ ist richtig.
- **Synonyme:** je Begriff mehrere Schreibweisen, z. B. `Obers/Sahne/Rahm`.
- **Teilpunkte:** „3 von 4 Begriffen“ → zählt in der Note anteilig.
- **Zahlen mit Toleranz:** für Rechenfragen (Grundpreis, Bestellmenge, Inventurdifferenz), z. B.
  `1290` oder `1.290` oder `1290 Stück`.
- **CSV-Format:** `typ = OA`, `richtig` = Musterantwort, `falsch1` = Schlüsselbegriffe mit `|`,
  Synonyme mit `/`, z. B. `pasteurisiert | homogenisiert | 3,5 %`.
- **Grundstock ist schon da:** Die rund 230 Karteikarten aus den Fragenkatalogen lassen sich Stück
  für Stück zu OA-Fragen machen. Es fehlen nur die Schlüsselbegriffe je Karte.
- **Grenze ehrlich benannt:** Ein Programm ohne KI erkennt Begriffe, keinen Sinn. „Nicht
  pasteurisiert“ enthält auch „pasteurisiert“. Deshalb OA eher für Aufzählungen, Fachbegriffe und
  Zahlen, nicht für Begründungen. Begründungen bleiben Karteikarten.
- Aufwand: mittel (ein Abend für den Typ selbst, danach Schlüsselbegriffe je Thema).

## 2. Kleine Effekte, die das Lernen anschaulicher machen

- **Karteikarten zum Umdrehen:** echte Dreh-Animation (Vorderseite Frage, Rückseite Antwort),
  dazu „Gewusst / Nochmal“ – die „Nochmal“-Karten kommen am Ende der Runde wieder.
- **Serie:** „5 richtig in Folge“ als kleiner Hinweis, ab 10 ein Abzeichen in der Auswertung.
- **Abschluss:** Konfetti nur bei „Sehr gut“, sonst eine ruhige Auswertung. Rein mit CSS.
- **Fortschritt je Unterthema** in der Auswertung als Balken (die Zahlen gibt es schon).
- **Bilder, wo sie den Stoff tragen:** Pflegesymbole, Bio-Zeichen, Eierstempel, CE/GS, 0–3-
  Piktogramm, Käsegruppen. Als eigene SVG-Zeichnungen im Projekt (keine fremden Logos kopieren,
  bei Markenzeichen nur Beschreibung).
- **Klassenmodus:** Punktestand groß für das Smartboard, Ton beim Ablauf der 30 Sekunden
  (abschaltbar).

## 3. Neue Spielarten

- **Fehler-Detektiv:** Ein Etikett oder eine Aussage mit einem Fehler – antippen, wo er steckt
  (wie die Fehler-Detektive-Karten aus W8).
- **Zuordnen auf Zeit:** zehn Begriffe in 60 Sekunden zuordnen, gut als Einstieg in die Stunde.
- **Schularbeits-Probe:** nur Kernfragen (aus dem Fragenkatalog), Notenschlüssel der LBS,
  Zeitlimit wie bei der SA.

## 4. Format

- Prüfen am Handy (360 px) und am Smartboard (1280 × 720), sobald Benedikt das Quiz durchgesehen
  hat – Schriftgrößen, Abstände, Knopfgrößen.
- Startseite: Themen nach Lehrgangswoche ordnen (W1 Milch … W10 Spielzeug), damit die Lehrlinge
  sehen, was gerade dran ist.

## Empfohlene Reihenfolge

1. ✔ Karteikarten zum Umdrehen mit „Gewusst / Nochmal“ – gebaut 25.10.2026.
2. ✔ Fragetyp OA für Aufzählungen und Zahlen – gebaut 25.10.2026, je 10 Fragen bei Milch und
   Käse. Nicht umgesetzt: Teilpunkte (eine OA zählt ganz richtig oder falsch, die Rückmeldung
   zeigt aber „3 von 4 Begriffen“) und Synonyme wie `Obers/Sahne/Rahm` als feste Liste.
3. Bilder (SVG) für Pflegesymbole und Bio-Zeichen.
4. Themen nach Lehrgangswoche ordnen.
