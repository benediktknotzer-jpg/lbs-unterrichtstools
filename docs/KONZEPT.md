# Konzept: Warenkunde-Quiz mit Klassen-Freigabe

Stand: 23. Dezember 2026 · für Benedikt Knotzer (knb)

## Stand

Übergabe für einen neuen Chat (`/uebergabe` liest diesen Abschnitt und „Offene Punkte“).
Bei jedem Commit aktualisieren.

**23.12. – Weiter gebaut (Auftrag Benedikt):**
- **Klassenquiz mit zwei Abstimmungen:** Knopf „Zu zweit begründen“ (2 Minuten), danach „Zweite Abstimmung“, dann
  auflösen. Kopf und Schrift passen sich an, damit alles ohne Scrollen auf das Smartboard passt (1280 × 720, alle 662
  Fragen geprüft, kleinste Schrift 70 %).
- **Lernkartei zum Ausdrucken:** `karten.html`, acht Karten je A4-Blatt, beidseitig oder zum Falten, mit
  Anleitung. Verlinkt in `durchsicht.html`. Ersetzt die Lernkartei am Handy, es wird nichts gespeichert.
- **Erratbare Antworten entschärft:** 31 Fragen, vor allem Themen ab Jänner. Richtig/Falsch bei Inventur jetzt 1 : 1,
  bei Spielzeug 4 : 4.
- **Gekürzt** (Benedikt: beide Gruppen streichen): Fette 79 → 36, Kakao 83 → 44, Diät 68 → 35. Karteikarten
  unverändert. Listen: `docs/streichlisten/*-kuerzung-2026-12-23.md`.
- **Erklärfilme** baut eine Sitzung in der Materialsammlung (zuerst Kakao, für Di 12.01.). In der App ist dafür noch
  nichts eingebaut.

**22.12. – Quiz auf „du“ umgestellt (Benedikt):** 348 Zeilen in den CSVs, alle Texte der App und das
Zugangsblatt. „Sie“ steht nur noch in Gesprächen mit Kunden und für die Ware („Sie wird conchiert“).

**22.12. – Probe zur 2. Schularbeit mit offenen Fragen (Auftrag Benedikt):** 6 der 20 Fragen sind jetzt offene
Antworten, je eine aus Feinkost, Eier, Fische, Inventur, Diät und Bio (`"offen"` in `themen.json`, am Smartboard
nur geschlossene). Dafür 21 offene Fragen neu: Feinkost 6, Fische 6, Inventur 4, Bio 5, mit 95 Probeantworten
gegen `js/oa.js` geprüft.

**22.12. – Fette, Kakao, Diät, Bio, Kindernährmittel auf die Fragenkataloge W8/W9 ausgerichtet:** 56 Karten
im Wortlaut der Katalog-Lösungen (Fette 12, Kakao 20, Diät 7, Bio 5, Kindernährmittel 12), 20 Karten ohne
eigene Katalogfrage gestrichen. 18 offene Antworten neu (Fette, Kakao, Diät je 6, mit 80 Probeantworten gegen
`js/oa.js` geprüft). Bio-Kontrollnummer auf zwei Fragen gekürzt (wozu, wo), unabhängig vom Format. Sieben
Richtig/Falsch-Aussagen umgedreht, weil „falsch“ fast immer stimmte (Diät jetzt 5 : 5, Bio 4 : 4). Damit sind
alle Themen mit Fragenkatalog ausgerichtet. Im Buch nachgelesen am 22.12.: Weiße Schokolade 20 %, 14 % und 3,5 % (S. 249), Süßkraft der Süßstoffe (S. 80), Säfte „nach dem
4. Monat“ (S. 206). Das stimmt. **Kuvertüre berichtigt:** Das Buch S. 252 nennt 35 % Kakaobutter und 17,5 %
fettfreie Kakaotrockenmasse. Vorgeschrieben sind 35 % Kakaotrockenmasse insgesamt, davon 31 % Kakaobutter und
2,5 % fettfreie Kakaotrockenmasse (EU-Richtlinie 2000/36/EG Anhang I, deutsche Kakaoverordnung Anlage 1). Die
österreichische Schokoladeverordnung ließ sich nicht öffnen. Quiz 62, 75 und Karte 94 geändert.

**22.12. – Textilien geprüft (11 Zeilen „bitte prüfen“ zu den Flächengebilden):** Belegt mit Wikipedia
(Maschenware, Gewirke, Gewebe, Vliesstoff), unternehmerweb.at (Grundbindungen), Lehrmaterial Textiltechnik Hessen
(Vliesstoffe) und Nähanleitungen (Einrollen, Ausfransen). Geändert: Gestrick/Gewirk (19, 51) unterscheidet jetzt, wie
die Maschen entstehen, weil Gewirk nicht dasselbe ist wie Kettenware; „festeste Bindung“ (17, 50) war nicht belegbar.

**22.12. – Rückblick und Schularbeits-Probe gebaut (Auftrag Benedikt):** Rückblick = 5 Fragen zum
Stundeneinstieg aus den Freigabe-Daten (2 letzter Tag, 2 Tag davor, 1 ältere), ohne Note. Probe zur 2.
Schularbeit = 20 Fragen aus allen Themen, erscheint mit dem Mischquiz am Mi 13.01. **Benedikt 22.12.:** Die
Probe darf die Schularbeit nicht verraten, ähnliche Fragen ja, dieselben nein. Schularbeitsaufgaben und Punkte
wurden aus den Notizen hier entfernt. Vorschau für die
Lehrkraft mit `&datum=JJJJ-MM-TT`. Für den III. LG: Probe zur 1. SA in `themen.json` ergänzen.

**22.12. – Durchsicht mit Opus 5.6:** Drei Freigaben an das Wochengerüst angeglichen: Inventur Sa 09.01.
(statt 11.01.), „Wiederholung zur 2. Schularbeit“ Mi 13.01. (statt 18.01., ein Tag vor der SA),
Kindernährmittel Mi 20.01. (statt 18.01.). In Mischungen kommt eine Multiple-Choice-Frage, die in zwei
Dateien steht (acht Beratungsfälle), nur noch einmal vor: Wiederholung SA1 261, SA2 476 Fragen. Mit
gestelltem Datum für 22.12., 09.01., 13.01. und 20.01. geprüft. Vorschläge für die nächste Stufe:
`docs/IDEEN_NAECHSTE_STUFE.md`. Feinkost, Eier und Fische gingen im Dezember ohne Kürzungsliste online.

**01.12. – Kürzung Milch, Käse, Fleisch nach Durchsicht Benedikt:** Benedikt hat die meisten Vorschläge
behalten. Gestrichen: Fleisch 6, 47, 56, 60, 62, 64, 65–71, 76, 80 (Teilstücke außer Garstufen 72),
Milch 44, 50, 54, 56, 63, 74, Käse 1, 17, 19, 24, 34, 40, 41, 44, 45, 47, 51, 69, 70, 72. Quizfragen jetzt
Fleisch 74, Milch 66, Käse 71; Karteikarten unverändert. Mischquiz SA1 ohne das leere Unterthema
„Teilstücke Rind“. Für die übrigen Themen gilt: Liste vor der Freigabe, Benedikt nennt, was bleibt.

**01.12. – Aufgaben der Verpackung nach Fachkonvention 10 (Meldung der Materialsammlung):** Verkauf 33 (MM)
und Karte 63 auf Schutzaufgabe · Lageraufgabe (Lagern und Transportieren) · Informationsaufgabe ·
Verkaufsaufgabe (Terminal Kap. 18.3, S. 100–101, Katalog W4 Teil 1 Nr. 13); die alte Form „Schützen ·
Transportieren und lagern · Informieren und werben · Portionieren“ kommt in der App nicht mehr vor. Neu
ZU 80 (Beispiel → Aufgabe).

**29.11. – Check vor W4:** Freigaben passen zum Wochengerüst (Fleisch Mo 30.11., Mischquiz SA1 Mi 02.12.,
Feinkost Mo 14.12. nach der SA1), Fleisch-Karten stimmen 1 : 1 mit der Katalog-Lösung W4, Mischquiz SA1
passt zur Stoffbekanntgabe (umgebaut 28.11.). Neu: auch in einem einzelnen Thema Unterthemen per Häkchen
(SVB Mo 30.11.: Quiz Fleisch nur AMA, Nährstoffe, Handelssorten). Kürzungslisten weiter offen.

**28.11. – Nachtrag 6 der Materialsammlung umgesetzt:** SA1 umgebaut (neu Reklamation und Umtausch,
Lehrausgang Vöslauer Mi 09.12.). Neues Unterthema Reklamation (Verkauf 70–79, 10 Fragen aus IB und LB
W3), damit auch im Mischquiz zur 1. SA. Feinkost-Freigabe vorläufig 14.12., neuer Termin offen
(Benedikt). Frist war Mi 02.12., 12:50.

**27.11. – Rückmeldung aus dem Unterricht (2GH2b, Käsequiz):** Zugang per QR-Code ging ohne
Code-Eingabe. Neu: Anzahl 30 und 50; in jeder Mischung (Alle Themen, Wiederholung SA1/SA2) Themen per
Häkchen wählen, z. B. nur Milch und Käse. Käse 79, 102, 111: „leicht“ = insgesamt mindestens 30 %
weniger Fett, gemeint ist der Fettgehalt im ganzen Käse, nicht F.i.T. (Lebensmittelbuch B 32
Abschnitt 9: „Reduktion des absoluten Fettgehalts“). Käse 113 (zwei Weichkäse): Mozzarella zählt zu
Recht nicht, er ist ungereift und gehört zu den Frischkäsen (Buch S. 104–107, Lebensmittelbuch B 32
3.3); Erklärung ergänzt. **Zu viele Fragen („900 Fragen?“), entschieden 27.11.: freischalten und
kürzen.** Themen erscheinen erst am Unterrichtstag laut Wochenplan (`freigabe` in `zugaenge.json`, am
27.11. sieht die Klasse Milch, CI und Käse, 208 Fragen). Kürzungslisten Milch (72 → 31), Käse
(85 → 38) und Fleisch (89 → 30) in `docs/streichlisten/*-kuerzung-2026-11-27.md`, **warten auf
Benedikt** (Fleisch vor der Freigabe Mo 30.11.). Danach die übrigen Themen jeweils vor ihrer Freigabe.

**22.11. – Nachtrag 5b umgesetzt, Zugang verschoben:** Karte Käse 90 im neuen Wortlaut der
Katalog-Lösung Frage 4 (drei richtige Schritte: Bearbeitung der Feststoffe, Brennen und Rühren,
Formen und Pressen). Der Code `2GH2B-MILCH` wurde am 16.11. **nicht** ausgeteilt; das Zugangsblatt
geht **Mo 23.11.** (Käsepräsentationen) an die 2GH2b. Online am 22.11. bei 375 px geprüft: mit Code
alle 20 Einträge, keine Konsolenfehler. Fleisch und die Mischquiz sind im Quiz (Frage aus 5b).
**Fische (22.11.):** 40 Karten = Katalog W6 Teil 1 (17) und Teil 2 (23), am Buch S. 153–159 gelesen.
Lachs (Katalog 30 kg, 7. Lebensjahr) und Glasaale (ca. 8 Jahre) auf Buch S. 156 gestellt: 36 kg, ab dem
4. Lebensjahr ins Küstengewässer, Rückkehr nach 3 bis 6 Jahren. Dorsch-Rogen als „Kaviarersatz“ statt
„Skandinavischer Kaviar“ (nicht im Buch). Karten 81–86 gestrichen, 9 neue Quizfragen (111–119) zu den
Katalogfragen ohne Quizfrage, neues Unterthema „Fang und Verarbeitung“. Abweichungen an die
Materialsammlung: `docs/AUFTRAG_MATERIALSAMMLUNG_2GH2B.md` Block I. **Nächster Schritt:** Mischquiz zur
1. SA gegen SA1 II. LG (bis Mi 02.12.).

**16.11. – Käse „leicht“ neu (Rückmeldung Abschnitt 5):** Ein Käse darf „leicht“ heißen, wenn er
mindestens 30 % weniger Fett enthält als der vergleichbare Käse – Lebensmittelbuch B 32 Abschnitt 9
und VO (EG) 1924/2006, beide selbst geprüft. Das Buch S. 100 („25 % F. i. T. und weniger“) ist
überholt; die Zahl steht nur noch als überholt in der Erklärung. Geändert: Käse 79, 102 (Karte im
Wortlaut der Katalog-Lösung 16), 111 (OA), 81 (LMIV statt „Verbraucherinformationsverordnung“).

**13.11. – Rückmeldung der Materialsammlung nachgezogen:** Die Materialsammlung hat den Auftrag
vom 12.11. abgearbeitet (`docs/RUECKMELDUNG_MATERIALSAMMLUNG_2GH2B.md`). Im Quiz geändert: Fleisch Karte 4 (83) im neuen Wortlaut, Fische 47 und 78
„Scherg (Sternhausen)“ statt „Schörg“ und „Keta-Lachs“ statt „Lachs“, Erklärung 45 nach
Lebensmittelbuch B 35. Für die Fisch-Karten bis 11.12. gilt der neue Wortlaut der Katalog-Lösungen
(Rückmeldung 2b, auch „Deutscher Kaviar aus Seehasenrogen“). Offen in der Materialsammlung nur noch
die Bio-Kontrollnummer (bis 13.01.).

**12.11. – alle offenen Fragen entschieden (18 Punkte, Benedikt):** `docs/ENTSCHEIDUNGEN_2GH2B.md`
ist jetzt der Umsetzungsplan mit Fristen. Kern: Karteikarten = Fragenkatalog II. LG 1 : 1 (28 Karten
fallen weg), Quizfragen aus Buch/IB bleiben, Mischquiz nur SA-Stoff (App-Änderung), AMA-Zahlen nur
mit zweiter Quelle, OA auf Fleisch, Eier, Fette, Kakao, Diät, Textilien mit zwei Quellen prüfen.
Milch-Durchsicht: passt (10.11. am Buch geprüft, a5ac0ca). **12.11. umgesetzt:** Käse (3 Fragen zum
Verkostungsblatt und Karte 103 raus, 16 Karten im Wortlaut des Fragenkatalogs W2, u. a. LMIV statt
„Verbraucherinformationsverordnung“), Milch MC 74 („nicht laktosefrei“), Entwürfe als überholt
markiert, Zugang mit Code lokal bei 360 px geprüft. Das Quiz kommt **Mo 16.11.** zum ersten Mal mit
Code in die 2GH2b. **Ebenfalls 12.11.:** Mischquiz nur mit SA-Stoff laut Stoffbekanntgabe SA1/SA2
II. LG – neue Angabe `auswahl` in `themen.json` (je Datei `nur`/`ohne` Unterthemen oder Nummern),
vom Test geprüft. **Fleisch (12.11.):** 12 Karten = Katalog W4, 8 OA, AMA-Zahlen gegen Codex B 14,
LMIV, EU-Bio-VO und Buch S. 124 geprüft (gemischtes Faschiertes höchstens 30 %, nicht 20 %; „180 Tage
Auslauf“ gestrichen; Eiweiß rund 20 %). Auftrag an die Materialsammlung in `docs/LEHRGANG_II_2GH2B.md`.
**Feinkost (12.11.):** 12 Karten = Katalog W5 (Nr. 2, 5, 7, 8 neu als 94–97; die Karten zu
Zusatzverkauf, Großhandel und Gulasch/Fleischschmalz einzeln gestrichen bzw. in Karte 12).
**Eier (12.11.):** 12 Karten = Katalog W6 (Karte 1 neu, 50 und 61 gestrichen), 7 OA.
**Nächster Schritt:** Fische auf Katalog W6 Teil 1 und 2 (bis 11.12.): 8 Katalogfragen ohne Quizfrage
am Buch S. 153–165 ergänzen, Wortlaut Hering und Kaviar am Buch prüfen.

**09.11. – II. Lehrgang läuft, nur 2. Klasse (Entscheidungen Benedikt):**
- **Zahlen nur mit Beleg:** Grundlage ist das Buch; Neueres nur, wenn mehrfach belegt (Regel in
  `CLAUDE.md`). Ersetzt für Zahlen „bei Widerspruch gilt das IB“ vom 15.10.
- **Nur 2. Klasse fertig machen**, abgestimmt auf den Unterricht der 2GH2b:
  `docs/LEHRGANG_II_2GH2B.md` (Wochenplan aus dem Wochengerüst, Quiz je Woche, was nicht passt).
- Neu: `durchsicht.html` – alle Fragen eines Themas mit Lösung, Erklärung, Quelle, Zahlen gelb.
- Milch (Unterricht Di 10.11.): alle Zahlen gegen IB und Fragenkatalog (am Buch geprüft 17.08.)
  abgeglichen. Nr. 61 auf Buch S. 94 gestellt (Mascarpone 80 % F. i. T. statt „40 bis 45 %“ aus
  dem AA III. LG).
- Die fünf Widersprüche vom 25.10. sind nach der neuen Regel entschieden und im Quiz umgesetzt,
  siehe „Widersprüche 09.11.“ unten. **Nächster Schritt:** Benedikt sieht Milch in
  `durchsicht.html` durch; danach Quiz je Thema auf die Fragenkataloge des II. LG ausrichten
  (Fleisch zuerst, bis 27.11.), Reihenfolge und Fristen in `docs/LEHRGANG_II_2GH2B.md`.

**Woran wir arbeiten:** Am 25.10. alle Themen der 2. Klasse auf den Kernstoff gebracht und
online gestellt (Freigabe Benedikt: „das Ganze durchziehen“). Jedes Warenkunde-Thema hat jetzt
einen am Buch geprüften Fragenkatalog, jede Katalogfrage steht als Karteikarte und Quizfrage im
Quiz. Gestrichen wurde nur, was weder im Buch noch in den Unterlagen der 2GH1b steht (Milch 18,
Käse 9, Eier 1 Doppelung). Neu: Thema Zeichen- und Malbedarf (W10). **Nächster Schritt:
Benedikt sieht das Quiz online durch**, dann Format, Effekte und selbst korrigierte offene Fragen
(Vorschläge in `docs/IDEEN_NAECHSTE_STUFE.md`). Unterricht 2GH1b geht ab Di 27.10. weiter.

| Thema | Datei | Quiz | Karten | Fragenkatalog | Buch |
|-------|-------|-----:|-------:|---------------|------|
| Wiederholung zur 1. Schularbeit | `"mix"` + `auswahl` | 261 | 62 | – (Stoff SA1 II. LG) | – |
| Wiederholung zur 2. Schularbeit | `"mix"` + `auswahl` | 400 | 114 | – (Stoff SA2 II. LG) | – |
| Milch & Milchprodukte | `milch-milchprodukte.csv` | 66 (10 OA) | 15 | Katalog W1 | S. 89–95 |
| Käse | `kaese.csv` | 71 (10 OA) | 16 = Katalog W2 II. LG | Katalog W2 | S. 100–113 |
| Fleisch & Rindfleisch | `fleisch-rindfleisch.csv` | 74 (8 OA) | 12 = Katalog W4 II. LG | Katalog W4 | S. 118–133, AMA-Broschüre |
| Verkaufsgespräch, CI & Verpackung | `verkauf-marketing.csv` | 62 (1 OA) | 18 | Katalog W4 Teil 1 | kein Buch |
| Feinkost, Fertigkost & Zusatzverkauf | `feinkost-zusatzverkauf.csv` | 83 (6 OA) | 12 = Katalog W5 II. LG | Katalog W5 | S. 148, 150 |
| Eier | `eier.csv` | 54 (7 OA) | 12 = Katalog W6 II. LG | Katalog W6 | S. 114–117 |
| Fische, Krusten- & Weichtiere | `fische.csv` | 79 (6 OA) | 40 = Katalog W6 Teil 1 und 2 II. LG | Katalog W6 Teil 1 und 2 | S. 153–159 |
| Inventurdifferenzen | `inventurdifferenzen.csv` | 28 (4 OA) | 4 | – (kein Warenkunde) | IB laut Terminal S. 88 |
| Speisefette & Speiseöle | `speisefette-oele.csv` | 36 (6 OA) | 12 | Entwurf (15) | S. 166–172 |
| Kakao & Schokolade | `kakao-schokolade.csv` | 44 (6 OA) | 20 | LAP-Fragen W7 (20) | S. 248–252 |
| Diätetische Lebensmittel | `diaetetische-lebensmittel.csv` | 35 (6 OA) | 7 | Entwurf (13) | S. 32, 79, 80 |
| Biowaren | `biowaren.csv` | 41 (5 OA) | 5 | Entwurf (12) | S. 35 |
| Kindernährmittel | `kindernaehrmittel.csv` | 42 | 12 | Entwurf (13) | S. 205–206 |
| Beratungsfälle | `beratungsfaelle.csv` | 27 | 3 | – (themenübergreifend) | – |
| Textilien (Non-Food) | `textilien.csv` | 42 | 15 | Entwurf (15) | kein Buch, IB W9 |
| Spielzeug & Prüfsiegel (Non-Food) | `spielzeug.csv` | 41 | 14 | Entwurf (14) | kein Buch, IB W10 |
| Zeichen- und Malbedarf (Non-Food) | `zeichen-malbedarf.csv` | 25 | 12 | Entwurf (12) | kein Buch, IB W10 |

**Widersprüche 09.11. – entschieden nach „Zahlen nur mit Beleg“** (Buchstellen am 09.11. selbst
nachgelesen, neuere Daten von einem Recherche-Agenten mit Primärquellen belegt):

| Punkt | Buch | IB/Quiz bisher | Neuere Quellen | Entscheidung, umgesetzt |
|---|---|---|---|---|
| Rotbarsch, Karpfen | S. 154: mittelfett (2–10 %) | mager | Karpfen 5–7 % (BLS 4.0, USDA, LK NÖ 2021); Rotbarsch 3,5 % (BLS 4.0), USDA 1,5 % | **Buch.** Fische Nr. 3, 60, 66 |
| Fischdauerkonserven | S. 158: über 100 °C | über 120 °C | Codex B 35 und dt. Leitsätze 2023 nennen keine Temperatur | **Buch.** Fische Nr. 38 |
| TK-Lagerdauer Fleisch | S. 124: Rind 8–12, Schwein mager 6, fett 4, Faschiertes 3 Monate | AMA: 8 / Kalb 6 / 5 / 2 | VKI 07/2025: Rind bis 12, Schwein mager bis 8, fett bis 4, Faschiertes bis 3; AMA-Broschüre online nicht auffindbar | **Buch** (VKI bestätigt Rind und Faschiertes, Schwein nicht einheitlich). Fleisch Nr. 61, 62 |
| Kaltpressung | S. 167: unter 60 °C | ohne Wärmezufuhr | Lebensmittelbuch B 30 (06/2025), dt. Leitsätze 2024, AGES 2023: „ohne Wärmezufuhr“; für 60 °C keine Quelle | **Neuer Stand = IB.** Fette Nr. 22, 80 (Quelle ergänzt) |
| Parma | S. 148: bis zu einem Jahr | mindestens 14 Monate | Spezifikation Consorzio 05/2025, EU-DVO 2023/461, drei Fachmedien | **Neuer Stand = IB.** Feinkost Nr. 10, 39 |
| San Daniele | S. 148: bis zu 14 Monate | (nicht im Quiz) | ABl. C/2025/4198, EU-DVO 2023/467: mindestens 400 Tage | nichts im Quiz zu ändern; IB in der Materialsammlung prüfen |

Damit widersprechen jetzt **IB/LAP-Lösungen in der Materialsammlung** dem Quiz bei Rotbarsch/Karpfen, 120 °C und
der TK-Tabelle (AMA-Frageblatt Fleisch). Nachziehen in einer Sitzung in der Materialsammlung, Liste in
`docs/LEHRGANG_II_2GH2B.md`.

**Noch offen aus der Durchsicht vom 25.10.:**
- **Fleisch:** Bleiben die Teilstück-Fragen 65–71 und 80 (Buch, aber keine Aufgabe)?
- **Käse:** Fragen mit Quelle „SA1 FOOD“ stammen aus der alten SA des III. LG (nicht Kern, aber
  im Buch, daher geblieben). Wurde das Sensorik-Protokoll Käse in der 2GH1b verwendet?
- **Eier:** Sollen Klasse A Extra oder die Schwimmprobe (Buch S. 115–116) ins Quiz?
- **Textilien, Zeichen- und Malbedarf:** Die IB sagen selbst „bitte gegenlesen“ (kein Schulbuch).
- **Alle Entwürfe** in `docs/fragenkataloge/` durchsehen. Die DOCX-Kataloge entstehen danach in
  einer Sitzung in der Materialsammlung.

**25.10. – Kürzen auf den Kernstoff (Entscheidung Benedikt):** SA2 ist schlecht ausgefallen,
Benedikt vermutet eher fehlendes Lernen (Note war für die meisten schon sicher). Trotzdem: zu viele
Fragen je Thema, viel Zusatzwissen, das in der Stunde nicht vorkommt. Vorgehen: 2. Klasse zuerst
komplett fertig (nächster Lehrgang wieder 2. Klasse), 1. Klasse danach. Je Thema sortiert Claude
gegen Fragenkatalog, LB, SA, Wiederholung und Quick-Check vor; Benedikt sieht nur die Streichliste
in `docs/streichlisten/` durch und nennt, was bleibt. Reihenfolge nach Lehrgangswoche, Milch zuerst.
Milch: am Buch S. 89–95 geprüft (alle 41 Kernfragen stimmen). **Benedikt 25.10.: nur Gruppe A
streichen** (18 Fragen nur aus AA III. LG, nicht im Buch), **Grenzfälle B bleiben, weil sie im Buch
stehen.** Umgesetzt: 80 → 62 Quizfragen, Unterthema „Beratung und MOPRO-Abteilung“ heißt jetzt
„Beratung im Verkauf“. Diese Regel gilt für alle Themen: Was im Buch steht, darf bleiben.
Ergänzung Benedikt 25.10.: Jedes Warenkunde-Thema bekommt einen Fragenkatalog, am Warenkundebuch
geprüft, und dessen Fragen müssen im Quiz vorkommen. Fragenkataloge gibt es in 2GH1b nur für Milch
(W1, am Buch geprüft 17.08., alle 15 Fragen im Quiz) und Käse (W2). Es fehlen: Fleisch, Feinkost,
Eier, Fische, Fette, Kakao, Diät, Bio, Kindernährmittel, Textilien, Spielzeug, Zeichen-/Malbedarf.
Ablauf je Thema: Katalog-Entwurf am Buch (hier, `docs/fragenkataloge/`) → Quiz-Kern danach
ausrichten → Streichliste → DOCX-Katalog in einer Sitzung in der Materialsammlung.

**21.10. – Ausbau fürs nächste Level (Plan vom 21.10., Commits d9d55ec bis heute):**
- App: Arten **Quiz / Karteikarten / Klasse** (Smartboard, 30-s-Countdown, zwei Teams),
  „Alle Themen gemischt“ mit Anzahl 5 als Einstieg, Auswertung je Unterthema,
  **Klassen-Codes** (`daten/zugaenge.json`, Code `2GH2B-MILCH`, ohne Code bis 06.11. Klasse 2),
  `zugang.html?code=…` mit QR `bilder/qr-2GH2B-MILCH.svg` (mit OpenCV gegengelesen).
- Fragetyp **OF** (offene Frage) für Karteikarten: 137 Karten aus den Fragenkatalogen Milch, Käse,
  W4 Teil 1 und 2, LAP-Fragen Fische und Kakao, Wiederholungsblatt SA2 und den Quick-Checks.
- Alle bestehenden Fragen überarbeitet: falsche Antworten so lang und fachlich wie die richtige.
  „Richtige ist die längste“ jetzt 0–22 % je Datei (vorher 49–79 %), keine Längen-Position über
  50 %. **Jede Quizfrage hat eine Erklärung.** Beides prüft `tests/csv-test.js` (Fehler, nicht
  Warnung).
- Probe am 21.10.: alle 917 Fragen automatisch durchgespielt, keine hängt. Blind getippt sind
  23 % richtig – Zufallsniveau, nach der Länge raten bringt nichts mehr.

**15.10. nachmittags (Überarbeitung, seit 15.10. online):** Alle SA2-Themen Frage für Frage gegen
IB, LB, SA2-Lösung und LAP-Fragen geprüft. Keine falsche Lösung gefunden, aber korrigiert:
widersprüchliches Fisch-Etikett (Nr. 31: Aquakultur mit Fanggebiet), mehrdeutige Lückentexte mit
vertauschbaren Wörtern (Fette 21, 34, 38; Eier 30; Feinkost 47, 63; Käse 10), unscharfe
Erklärungen und Ablenker (Diät 9, 11, 18, 42, 58; Bio 13, 23; Kakao 23, 45, 66; Fische 7, 20,
37, 49; Feinkost 12, 13, 29, 46), doppelte Fragen (Eier 7/44, Feinkost 24 gestrichen),
Feinkost-Unterthemen vereinheitlicht. Käse: Umrechnungsfaktoren (0,7/0,6/0,5/0,3) passten weder
zum Buch noch zum AA (0,6/0,5/0,4/0,3) – ersetzt durch die Faustformel F. i. T. × Trockenmasse
÷ 100 und die Buchwerte (Emmentaler 45 % F. i. T. = 31 % Fett); neu: Fettstufen, „leicht“,
Pflichtangaben, Reifezeiten, Reifung außen/innen, Milch je kg, Schafmilchkäse 50 %.

**Benedikt 15.10.:** Unterlagen von Kolleginnen, Kollegen und Rektorin sind zulässige Quelle.
Bei Widerspruch gilt das aktuelle eigene Infoblatt (z. B. Olivenöl: vier Güteklassen).

**15.10.:** Klasse hat das Quiz am Smartboard getestet, gefällt. Umgesetzt: Fragetyp MM
(mehrere richtige Antworten, je 5–6 pro SA2-Thema), Berichtigung bei Richtig/Falsch (Spalte
`erklaerung`, alle Themen), Notenschlüssel der LBS in der Auswertung,
Zugangsblatt `zugang.html` mit QR-Code. Zugang vorerst ohne Klassen-Code: eine Adresse für alle.

**Entscheidung Benedikt 15.10.:** Zugang jetzt ohne Code (Variante A). Klassen-Code pro Lehrgang
(Variante B, Phase 2) als Nächstes. Echte Sperre mit Anmeldung (Variante C) kommt nicht.

**18.10. geprüft:** Alles committet und gepusht, die Online-Fassung (GitHub Pages) stimmt mit
dem letzten Commit überein (Unterschiede nur Windows-Zeilenenden), `tests/csv-test.js` grün,
Quiz live bei 360 px ohne Konsolenfehler. QR-Code am Fr 16.10. an die 2GH1b ausgeteilt.

**20.10. Milch-Entwurf:** 80 Fragen aus IB, LB, Fragenkatalog W1, SA1 und AA Milch III. LG.
Bei Widerspruch gilt das IB: Pasteurisieren 71–74 °C (AA III. LG: 72–75 °C). Nur aus dem AA III. LG:
Kalorien, Laktase, AMA-Bio-Siegel rot, Veterinärkontrollnummer, Rahm-Fettgehalte, B-Vitamin-Verlust,
MOPRO-Abteilung.

**Als Nächstes:**
1. ✔ Alle Themen der 2. Klasse auf Kern gebracht, Fragenkataloge, Zeichen- und Malbedarf neu
   (25.10.). Jetzt: Benedikt sieht das Quiz online durch und beantwortet die Fragen oben. Danach
   Ideen aus `docs/IDEEN_NAECHSTE_STUFE.md` (✔ Karteikarten zum Umdrehen mit „Gewusst / Nochmal“
   seit 25.10. online; ✔ Fragetyp OA mit automatischer Korrektur seit 25.10. online, je 10 bei
   Milch und Käse – Benedikt probiert aus, dann weitere Themen; offen: SVG-Bilder, Themen nach
   Lehrgangswoche). Fragenkatalog-Entwürfe als
   DOCX in einer Sitzung in der Materialsammlung. Erst danach 1. Klasse.
2. **Wirkung messen:** Benedikt nennt die Durchschnittspunkte je SA2-Aufgabe ohne Namen, Vergleich
   im Chat (Themen mit Quiz gegen Beratungsfall). Nichts davon ins Repository.
3. Zugangsblatt `zugang.html?code=2GH2B-MILCH` für Mo 09.11. drucken. Ab 07.11. verlangt die
   Startseite ohne Code einen Klassen-Code.

## Ziel

Die Lehrlinge üben mit dem Handy genau den Stoff, der im Unterricht drankommt – auch
Schularbeitsfragen, denn sie sollen sich gezielt auf die Schularbeit vorbereiten können.
Jede Klasse sieht nur die Themen ihrer Klasse. Der Zugang erfolgt über einen QR-Code mit
Klassen-Code, den die Lehrkraft austeilt.

**Entscheidungen (8.10.2026):**

- Geheimhaltung ist **nicht** nötig. Die Fragen sind Übungsmaterial und dürfen öffentlich sein.
- Klassen-Code dient der **Ordnung**: Jede Klasse sieht nur ihren Stoff (Variante A).
- Gearbeitet wird **lokal am PC**. Der Ordner `C:\Users\bened\VFW_Claude` wird nur gelesen,
  nie verändert (siehe `CLAUDE.md`).
- Reihenfolge: 1. PC einrichten und Bestandsaufnahme → 2. Freigabe-System → 3. Themen.
- **Geändert am 8.10.2026:** Zuerst die Themen der 2. Schularbeit (Fr 23.10.2026) für 2GH1b,
  fertig und geprüft bis etwa 16.10. Danach das Freigabe-System, dann Milch und die übrigen
  Themen. Grund: Das Quiz soll der Klasse jetzt bei der Vorbereitung helfen. Das Freigabe-System
  wird erst gebraucht, wenn mehrere Klassen das Quiz nutzen.
- **Code-Rhythmus:** ein neuer Code **pro Lehrgang**. Ein Lehrgang dauert 10 Wochen, danach kommt
  eine neue Klasse. Der alte Code wird gesperrt.

---

## Phase 1: PC einrichten und Bestandsaufnahme

**Einrichtung** (Anleitung im Chat vom 8.10.):

1. `git clone` des Quiz nach `C:\Users\bened\Claude-Projekte\lbs-unterrichtstools`. Das Quiz
   liegt außerhalb der Materialsammlung, nicht darin. ✔ erledigt 8.10.
2. `.claude\settings.local.json` (nicht im Repository, steht in `.gitignore`) mit Lesezugriff
   auf die Materialsammlung und Schreibsperre: `deny` für Edit/Write/NotebookEdit sowie für **jeden**
   Bash- oder PowerShell-Befehl, der den Ordnernamen `VFW_Claude` enthält. ✔ erledigt 8.10.
3. Test: Ordner auflisten → muss funktionieren. Schreibtest bewusst **nicht** durch Anlegen
   einer Datei in der Materialsammlung, sondern durch einen harmlosen Shell-Befehl (z. B. `ls` auf
   `VFW_Claude`), der abgelehnt werden muss. ✔ erledigt 8.10. (Ergebnis in `docs/BESTANDSAUFNAHME.md`)
4. Node.js installieren (`winget install OpenJS.NodeJS.LTS`) für `tests/csv-test.js`.
   ✔ erledigt (Node v24, geprüft 14.10.)

**Bestandsaufnahme der Materialsammlung**, nur lesen. Ergebnis kommt als `docs/BESTANDSAUFNAHME.md` ins
Quiz-Projekt, **ohne Schülerdaten**:

- Welche Klassen und Lehrgänge gibt es (1., 2., 3. Klasse, FP FOOD, BLAM, …)?
- Welche Warengruppen und Themen gibt es je Klasse (Fleisch, Käse, Milch, Honig, Speiseeis, …)?
- Welche Unterlagen gibt es je Thema (Infoblatt, Arbeitsauftrag + Lösung, Präsentation,
  Schularbeit, MÜP)?
- Wie sehen die **aktuellen** Arbeits- und Infoblätter aus (Kopf, Schriften, Farben, Tabellen,
  Fußzeile)? Daraus wird `css/knb-stil.css` aktualisiert.
- Vorgehen sparsam: zuerst nur Datei- und Ordnernamen lesen, dann gezielt einzelne Dokumente.
  Nicht den ganzen Ordner auf einmal lesen.

---

## Phase 2: Freigabe-System

### So erleben es die Lehrlinge

1. Die Lehrkraft zeigt oder verteilt einen QR-Code, z. B. „Warenkunde-Quiz · 2. Klasse“.
2. Scannen → das Quiz öffnet sich direkt mit den Themen der 2. Klasse. Kein Eintippen nötig.
3. Ohne QR-Code: Die Startseite zeigt nur das Feld **„Klassen-Code eingeben“**. Der Code steht
   auch lesbar unter dem QR-Code, z. B. `FP2-KAESE`.
4. Tipp für die Lehrlinge: Seite als Lesezeichen oder „Zum Startbildschirm hinzufügen“. Der
   Code steckt in der Adresse, deshalb muss die App nichts speichern.

### So arbeitet die Lehrkraft

Alles steht in zwei Dateien im Ordner `daten/`:

**`themen.json`** – jedes Thema bekommt die Klasse(n), zu der es gehört:

```json
[
  { "titel": "Fleisch & Rindfleisch", "datei": "fleisch-rindfleisch.csv", "klassen": ["2"] },
  { "titel": "Käse",                  "datei": "kaese.csv",               "klassen": ["2"] },
  { "titel": "Honig",                 "datei": "honig.csv",               "klassen": ["1"] }
]
```

**`zugaenge.json`** – die Klassen-Codes, die ausgeteilt werden:

```json
[
  { "code": "FP2-KAESE", "name": "2. Klasse Großhandel", "klasse": "2", "aktiv": true },
  { "code": "FP1-HONIG", "name": "1. Klasse Großhandel", "klasse": "1", "aktiv": false }
]
```

- **Freigeben / sperren:** `aktiv` auf `true` oder `false` setzen. Ein gesperrter Code zeigt
  „Dieser Zugang ist derzeit nicht freigegeben.“
- **Neuer Lehrgang:** neuen Code eintragen und den alten auf `false` setzen. Dann kommen frühere
  Lehrlinge mit dem alten QR-Code nicht mehr hinein.
- **Optional schrittweise freigeben:** Mit `"themen": ["Käse"]` sieht die Klasse nur die
  genannten Themen. So können Sie Thema für Thema freischalten, passend zum Unterricht.
- Die Prüfung beim Laden meldet Fehler verständlich, z. B. bei einem doppelten Code oder einem
  Thema ohne Klasse.

### Lehrkraft-Seite für die QR-Codes

Eine eigene Seite `lehrkraft.html` wird von der Startseite aus nicht verlinkt:

- Sie listet alle Zugänge mit Status (aktiv / gesperrt) und den freigegebenen Themen.
- Sie erzeugt je Zugang ein **druckfertiges Blatt im knb-Stil**: Titel „Quiz-Zugang:
  2. Klasse“, großer QR-Code, Code lesbar darunter, kurze Anleitung für die Lehrlinge,
  Fußzeile „Benedikt Knotzer | knb“.
- Zum Projizieren gibt es zusätzlich eine Vollbild-Anzeige des QR-Codes.
- Der QR-Code wird direkt im Browser erzeugt, ohne Internet-Dienst. Dafür kommt eine kleine
  QR-Bibliothek als Datei ins Projekt (frei lizenziert, MIT), damit nichts von außen nachgeladen
  wird.

### Bewusste Grenzen von Variante A

- Die Fragen sind öffentlich abrufbar (GitHub, direkte Datei-Adresse). Der Code ordnet nur zu,
  er schützt nicht. Das ist so gewollt.
- Ein Lehrling kann seinen Code weitergeben. Das ist unkritisch und wird bei Bedarf durch einen
  neuen Code pro Lehrgang gelöst.
- Weiterhin gilt: keine Anmeldung, keine Speicherung, kein Tracking.

### Veröffentlichung

Das Repository ist öffentlich, deshalb ist **GitHub Pages kostenlos** möglich: Settings → Pages →
Branch `main`, Ordner `/`. Die Adresse lautet dann
`https://benediktknotzer-jpg.github.io/lbs-unterrichtstools/?code=FP2-KAESE`.

---

## Phase 3: Themen im richtigen Format

Ablauf für jedes neue Thema:

1. **Quellen** aus der Bestandsaufnahme lesen: Infoblatt, Arbeitsauftrag + Lösung, Präsentation,
   Schularbeit, MÜP.
2. **Fragen entwerfen** mit allen fünf Typen (MC, RF, ZU, RH, LT), 60–80 Fragen, sinnvolle
   Unterthemen. Jede Frage bekommt in `quelle` ihr Dokument, z. B. „AA Milch LSG S. 3“.
   Inhalte, die nicht aus den Unterlagen stammen, werden mit „– bitte prüfen“ markiert.
3. **Prüfung durch die Lehrkraft:** Liste aller „bitte prüfen“-Fragen durchsehen.
4. **Testen:** `node tests/csv-test.js` und ein Durchgang am Handy-Format.
5. **Zuordnen und freigeben:** Klasse in `themen.json` eintragen, bei Bedarf in `zugaenge.json`
   freischalten.

**Reihenfolge der Themen:**

0. Zuerst der Stoff der 2. Schularbeit 2GH1b (23.10.2026): Feinkost/Fertigkost, Eier, Fische,
   Speisefette/Öle, Kakao/Schokolade, Diätetische LM, Biowaren, Kindernährmittel.
1. Milch & Milchprodukte (2. Klasse)
2. Käse mit den aktuellen Unterlagen abgleichen. Die Umrechnungsfaktoren F.i.T. → Fett absolut
   prüfen.
3. Weitere Themen laut Bestandsaufnahme, z. B. Honig und Speiseeis, für die jeweilige Klasse.

---

## Offene Punkte

| Punkt | Wann klären |
|-------|-------------|
| ✔ Code-Rhythmus: pro Lehrgang (10 Wochen) | entschieden 8.10. |
| ✔ Code-Format: „Klasse + Wort“, z. B. `2GH2B-MILCH` | entschieden 21.10. |
| ✔ Zugang befristen: jetzt ohne Code, Klassen-Code pro Lehrgang mit Phase 2, keine Anmeldung | entschieden 15.10. |
| ✔ Themen → Klasse: laut Lehrstoffverteilung, Tabelle in `docs/BESTANDSAUFNAHME.md` Abschnitt 3 | erledigt 8.10. |
| ✔ Layout umgestellt (Aptos, #005090, Gelb #FFD600) in `css/knb-stil.css` | erledigt 8.10. |
| ✔ .docx/.pptx lesen: `tools/vfw_lesen.py` (reines Lese-Skript, einzige Shell-Ausnahme) | erledigt 8.10. |
| Soll die Druckversion (Arbeitsblatt / Lösungsblatt aus der CSV) später dazukommen? | nach Phase 3 |
| ✔ Kollegenmaterial / AA aus dem III. LG als Quelle zulassen: ja, bei Widerspruch gilt das aktuelle IB | entschieden 15.10. |
| ✔ Käse am Buch geprüft (digi4school, E-Book 16967, Seite = Buchseite + 2). Abweichend vom Buch, bewusst gelassen: Nr. 65 „Käsepapier“ (Buch: Folie, Dose, Originalverpackung), Nr. 68 Frischkäse kühl servieren (Buch nennt Schmelzkäse) | erledigt 15.10. |
| ✔ Überarbeitung vom 15.10. online stellen (git push) | erledigt 15.10., geprüft 18.10. |
| ✔ QR-Code (`zugang.html`) an 2GH1b austeilen | erledigt Fr 16.10. |
| Quiz online durchsehen (alle Themen, jetzt auf Kernstoff gekürzt, Karteikarten aus den Fragenkatalogen) | Benedikt, vor Mo 09.11. |
| ✔ Push nach Benedikts Freigabe, davor lokal geprüft (360 px, Klassenmodus 1280 × 720, alle 17 CSVs laden, Test grün) | erledigt 25.10. |
| Wirkung messen: verlegt auf SA1 II. LG – Durchschnittspunkte je Aufgabe (ohne Namen) gegen Quiz-Abdeckung, im Chat | nach Korrektur SA1 (14.12.) |
| ✔ MC-Bestand: Ablenker angeglichen (0–22 % „längste“, keine Position über 50 %), jede Quizfrage mit Erklärung, Test scharf | erledigt 21.10. |
| ✔ Für 2GH2b ergänzt: Mischquiz SA1, Verkaufsthemen SA1, Beratungsfälle, Kindernährmittel, Textilien, Spielzeug, Karteikarten | erledigt 21.10. |
| ✔ Klassenmodus, Karteikarten, Einstieg mit 5 Fragen, Auswertung je Unterthema, Klassen-Codes | erledigt 21.10. |
| ✔ Alle 2.-Klasse-Themen auf Kernstoff gekürzt, Fragenkatalog je Warenkunde-Thema, Zeichen- und Malbedarf neu | erledigt 25.10. |
| ✔ Verkaufsstoff W2–W9 ohne Quiz: kein Quiz, kein SA-Stoff | entschieden 12.11. |
| ✔ Fragen an Benedikt aus der Durchsicht 25.10. und Abgleich 10.11. | entschieden 12.11., `docs/ENTSCHEIDUNGEN_2GH2B.md` |
| Umsetzung der Entscheidungen 12.11. (Käse bis 13.11., Mischquiz bis 20.11., Fleisch bis 27.11. …) | laut `docs/ENTSCHEIDUNGEN_2GH2B.md` |
| ✔ Kaffee-/Küchenobers-Fettgehalte: laut Buch S. 94 Kaffeeobers 15 %, Küchenobers 20 %, Schlagobers 36 % (AA III. LG war widersprüchlich) | geklärt 25.10. |
