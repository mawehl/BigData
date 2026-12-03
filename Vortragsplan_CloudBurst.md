# Vortragsplan CloudBurst

Oct 6, 2026 · @Max

## Fahrplan

Fünf Phasen führen zum Vortrag und zur Ausarbeitung. Der Plan rechnet mit dem frühesten möglichen Termin, Dienstag, 24. November. Liegt dein Termin später, verschieben sich die Phasen 2 bis 4 nach hinten.

&#91;embedded content: Fahrplan · 5 Phasen, 4 Meilensteine · Annahme: Vortrag am 24.11.\]

Phase 1 läuft ab heute. Fest ist nur der Vortragstermin, die übrigen Daten sind Vorschläge.

### Phase 1 · Paper verstehen und Struktur bauen · bis Oct 18, 2026

- [ ] Paper in drei Durchgängen lesen (siehe „Paper verstehen“)
- [ ] Hintergrund nacharbeiten: MapReduce, Seed-and-Extend, Landau-Vishkin in Grundzügen
- [ ] Mini-Beispiel aus „CloudBurst Schritt für Schritt“ von Hand nachrechnen
- [ ] Selbsttest ohne Paper beantworten
- [ ] Kernbotschaft und Folientitel festlegen: Storyboard mit einer Aussage pro Folie
- [ ] Optional: Gliederung kurz mit dem Betreuer abstimmen

### Phase 2 · Grafiken und Folien · bis Nov 1, 2026

- [ ] Zuerst die sechs Schlüsselgrafiken aus dem Folienplan bauen
- [ ] Farbcode festlegen und überall gleich nutzen: Referenz blau, Reads orange, Seeds grün, Fehler rot
- [ ] Folien nach Storyboard füllen, Titel als Aussagesätze
- [ ] Ergebnisplots neu zeichnen oder mit Quellenangabe übernehmen
- [ ] Backup-Folien für erwartbare Fragen anlegen

### Phase 3 · Proben und Überarbeitung · bis Nov 15, 2026

- [ ] Erster Durchlauf allein mit Stoppuhr, Ziel rund 24 Minuten
- [ ] Probevortrag vor ein bis zwei Leuten ohne Biologie-Vorwissen
- [ ] Notieren, wo die Zuhörer hängen bleiben, und nachbessern
- [ ] Antworten auf die erwartbaren Fragen laut üben

### Phase 4 · Feinschliff · bis Nov 23, 2026

- [ ] 5 bis 10 komplette Durchläufe ohne Notizen (Vorgabe der Tipps-Folien)
- [ ] Einmal aufnehmen und ansehen
- [ ] Einstieg, Übergänge und Schlusssatz sicher beherrschen
- [ ] Technik prüfen: PDF auf Laptop und USB-Stick, Adapter, Presenter

### Vortrag · Nov 24, 2026 · 10 bis 12 Uhr c.t., Raum 04-522

25 Minuten ± 1 Minute, danach Diskussion. Bewertet werden Zeit, Themenaufbereitung, Folien, Vortragsqualität und Diskussion.

### Phase 5 · Ausarbeitung · 6 Wochen nach dem Vortrag, ohne Weihnachtsferien

- [ ] Direkt nach dem Vortrag die Fragen aus der Diskussion notieren
- [ ] Gliederung: Einleitung, Hintergrund, CloudBurst, Ergebnisse, Diskussion, Fazit
- [ ] 5 Seiten Volltext im LaTeX-Template aus Moodle (ohne Abstract, Literatur, Abbildungen, Tabellen)
- [ ] Grafiken aus dem Vortrag wiederverwenden
- [ ] Genaues Abgabedatum beim Betreuer bestätigen lassen

Laufend: Bei allen anderen Vorträgen anwesend sein und mitdiskutieren, denn die Beteiligung wird bewertet.

Offene Frage: Wann genau ist dein Vortragstermin?

## Kernbotschaft und Storyline

Kernbotschaft in einem Satz: CloudBurst macht hochsensitives Read-Mapping skalierbar, weil es Seed-and-Extend direkt auf MapReduce abbildet. Seeds werden zu Schlüsseln, der Shuffle findet die Kandidaten, und mehr Rechner bringen fast linear mehr Tempo.

### Drei Botschaften, die hängen bleiben sollen

1. **Schubfachprinzip:** Hat ein Read höchstens k Fehler, enthält er einen exakt passenden Seed der Länge m/(k+1). Deshalb geht kein Treffer verloren.
2. **Seeds als Schlüssel:** Map erzeugt Seeds aus Reads und Referenz, der Shuffle bringt gleiche Seeds zusammen, Reduce prüft die Kandidaten. Sehr häufige Seeds brauchen Load-Balancing.
3. **Skalierung:** Die Laufzeit wächst linear mit der Zahl der Reads, 96 Cloud-Kerne sind über 100× schneller als RMAP. Grenzen setzen der Overhead bei kleinem k und die Kandidatenflut bei großem k.

### Storyline

1. Hintergrund: Sequenzierer liefern Millionen kurzer Reads, sensitives Mapping dauert auf einem Rechner Stunden.
2. Idee: Erst exakte Anker suchen, dann genau prüfen. Das Schubfachprinzip garantiert, dass dabei nichts verloren geht. Der Preis: Mit jedem erlaubten Fehler werden die Seeds kürzer und die Prüfarbeit wächst. Schnelle Werkzeuge sparen sie sich, RMAP braucht dafür Stunden.
3. Umsetzung: Die Anker werden zu MapReduce-Schlüsseln, Hadoop verteilt die Arbeit.
4. Beleg: Lineare Skalierung, in der Cloud werden aus 14 Stunden 8 Minuten.
5. Fazit: Was hat sich durchgesetzt, wo liegen die Grenzen?

### Regeln für alle Folien

- Eine Aussage pro Folie, als ganzer Satz im Titel.
- Ein durchgehendes Mini-Beispiel (derselbe Read, dasselbe Genomstück) von Folie 7 bis 16.
- Fester Farbcode in allen Grafiken, auch in neu gezeichneten Plots.
- Biologie nur so weit wie nötig: DNA als Text aus A, C, G und T.
- Zahlen runden und vergleichen: „14 Stunden → 8 Minuten“ statt „50.400 s“.
- Nichts zeigen, was du nicht erklärst. Details wandern in Backup-Folien.
- Folien und Vortrag in einer Sprache, Fachbegriffe dürfen englisch bleiben.

## Folienplan für 25 Minuten

26 Folien füllen 24:40 Minuten und lassen 0:20 Minuten Puffer. Stand: überarbeiteter Foliensatz vom 14. November 2026. Die Aufteilung: Einstieg 4 Folien, Hintergrund 2, Grundlagen 6, Umsetzung 5, Ergebnisse 6, Fazit 3. Gegenüber dem ersten Plan sind zwei Grundlagenfolien dazugekommen: Edit-Distanz mit Landau-Vishkin (Folie 9) und die Laufzeit des Algorithmus (seit dem 27. November als Backup 38). Seit dem 18. November steht das Dilemma nicht mehr im Problemteil, sondern als Folie 11 direkt nach den Zufallstreffern: Erst wird erklärt, warum mehr Fehler mehr Prüfarbeit bedeuten, dann folgt, wie die Werkzeuge damit umgehen und wo CloudBurst ansetzt. Am 26. November ist Folie 16 dazugekommen: Landau-Vishkin am Mini-Beispiel. Dafür ist Folie 15 um 0:15 kürzer, der Puffer schrumpft auf 0:15. Am 27. November ist die eigene Laufzeitformel ins Backup gewandert. Stattdessen fasst Folie 23 nach den Messungen zusammen, was sie über die Laufzeit sagen, nach Abschnitt 1.1 des Papers. Die Zeiten bleiben gleich. Am 28. November ist die Einordnungsfolie entfallen. Ihre wichtigen Punkte stehen jetzt in den Notizen der Folien 13, 18, 19, 20 und 25, der Puffer wächst auf 1:15. Am 1. Dezember sind zwei Folien dazugekommen: Folie 21 zur Frage, was Hadoop gegenüber von Hand verteiltem RMAP bringt, und Folie 24 mit Beitrag und Grenzen des Papers. Dafür sind die Folien 20, 23 und 25 kürzer, der Puffer schrumpft auf 0:20.

| Nr | Folientitel (Aussage) | Inhalt | Grafik | Dauer | Ende bei |
| --- | --- | --- | --- | --- | --- |
| 1 | CloudBurst: Hochsensitives Read-Mapping mit MapReduce | Titel, Paper (M. C. Schatz, Bioinformatics 2009), dein Name, Seminar | Read auf der Referenz mit einem Mismatch | 0:20 | 0:20 |
| 2 | Gesucht: der Ursprung dieser 36 Buchstaben | Read-Mapping als Textsuche · 2,87 Mrd. Basen, 7 Mio. Reads, bis zu 4 Fehler | Schnipsel über einer Textwand | 0:45 | 1:05 |
| 3 | Gleiche Treffer: Aus 14 Stunden werden 8 Minuten | Hauptergebnis vorweg · Leitfrage: über 100× schneller, ohne einen Treffer zu verlieren? | zwei maßstabsgetreue Balken | 0:35 | 1:40 |
| 4 | Der rote Faden: fünf Fragen bis zur Antwort | Hintergrund · Idee · Umsetzung · Beleg · Fazit | fünf Stationen, Fortschrittsleiste läuft auf jeder Folie mit | 0:25 | 2:05 |
| 5 | Sequenzierer liefern Millionen kurzer DNA-Schnipsel | Reads von 25 bis 250 bp, Referenzgenom mit 2,87 Mrd. Basen; für ein Genom wurden 4 Mrd. Reads à 35 bp kartiert (Bentley 2008) | Genom wird in viele Reads zerschnitten | 1:05 | 3:10 |
| 6 | Read-Mapping sucht für jeden Read seine Stelle im Genom, trotz Fehlern | Mismatch (Hamming-Distanz) und Indel (Edit-Distanz) · Parameter k · echte Varianten (SNPs) und Sequenzierfehler | Reads unter der Referenz, Mismatch und Indel markiert | 1:15 | 4:25 |
| 7 | Seed-and-Extend: erst exakte Anker finden, dann genau prüfen | Seed = exakt passendes Teilstück · Hashtabelle · Extend an den Fundstellen | Mini-Beispiel: Read mit Seed auf der Referenz, je ein Kasten um Seed und Extend | 1:15 | 5:40 |
| 8 | Schubfachprinzip: k Fehler können höchstens k von k+1 Blöcken treffen | s = ⌊m/(k+1)⌋ · Beispiel 36 bp, k = 4: 5 Blöcke à 7 bp · Merksatz 1 | Read in farbigen Blöcken, ein Block bleibt fehlerfrei | 1:20 | 7:00 |
| 9 | Extend mit Indels: Edit-Distanz per DP, und es zählt nur ein schmales Band | Edit-Distanz · DP-Rekurrenz, O(m · n) · Landau-Vishkin auf 2k + 1 Diagonalen, O(k · m) | ausgefüllte DP-Tabelle mit grünem Band | 1:15 | 8:15 |
| 10 | Der Preis der Gründlichkeit: Kurze Seeds passen zufällig fast überall | L/4^s Zufallstreffer pro Seed: 0,04 bei k = 1 bis 175.000 bei k = 4 | vier Karten für k = 1 bis 4 | 0:45 | 9:00 |
| 11 | Das Dilemma: Wer mehr Fehler erlaubt, wartet deutlich länger | Kette: mehr Fehler → kürzere Seeds → mehr Zufallstreffer → mehr Prüfarbeit · BWT-Aligner im Schnellmodus: höchstens 2 Unterschiede am Read-Anfang, ein zufälliger Treffer · RMAP gründlich, aber über 14 h auf 1 Kern · Genau hier setzt CloudBurst an | Ursachenkette, darunter zwei Karten: schnell gegen gründlich | 0:55 | 9:55 |
| 12 | MapReduce in 60 Sekunden: Map verteilt, Shuffle gruppiert, Reduce rechnet | Map, Shuffle, Reduce am k-mer-Zählen (Beispiel aus dem Paper) · Shuffle als verteilte Hashtabelle · Combiner · HDFS | Datenfluss mit 2 Mappern und 2 Reducern | 1:30 | 11:25 |
| 13 | CloudBurst macht Seeds zu Schlüsseln | Seeds ausschneiden = Map, gleiche Seeds finden = Shuffle, verlängern = Reduce · Merksatz 2 | Gegenüberstellung Suchidee und Maschine | 0:55 | 12:20 |
| 14 | Map: Die Referenz liefert jedes Fenster der Länge s, ein Read nur k+1 Blöcke | Warum die Asymmetrie · Wert = MerInfo mit Position und Flanken · Reverse Complement | Mini-Beispiel: die emittierten Schlüssel-Wert-Paare, unten das Paar für GACC aus Referenz und Read 1 mit allen MerInfo-Feldern, links beschriftet mit Schlüssel = Seed und Wert = MerInfo, daneben eine Box, was mitreist | 1:25 | 13:45 |
| 15 | Shuffle und Reduce: Gleiche Seeds treffen sich, dann wird jedes Paar geprüft | Mengen R und Q, alle Paare R × Q · Mismatches per Vergleich, Indels per Landau-Vishkin · Duplikate · optionaler zweiter Job | links der Shuffle mit der Tabelle, rechts der Reduce in vier Schritten | 1:20 | 15:05 |
| 16 | Landau-Vishkin am Beispiel: Der Reducer prüft Read 1 auf nur drei Diagonalen | Reducer bekommt die beiden Schlüssel-Wert-Paare zu GACC, rechts TAGC gegen TGGCA · vier Schritte: T passt, A durch G ersetzen, G und C passen, Ende des Reads · Ergebnis 1 Fehler, Treffer an Position 2 | Ausschnitt mit Seed und Flanke, Tabelle mit allen Bandfeldern und dem Weg, rechts oben die beiden Paare zu GACC, darunter die vier Schritte und das Ergebnis | 0:50 | 15:55 |
| 17 | Ein Seed wie AAAAAAA würde einen einzelnen Reducer lahmlegen | Low-Complexity-Seeds brauchten über 1 h statt unter 1 min · Redundanz-Trick verteilt sie | Reducer-Last vorher und nachher als Balken, rechts was Low-Complexity-Seeds sind und der Trick | 1:10 | 17:05 |
| 18 | Der Test: 7 Millionen echte Reads, 24 Kerne, RMAP als Messlatte | 7,06 Mio. Illumina-Reads à 36 bp · Genom, Chromosom 1, Chromosom 22 · bis 4 Mismatches · RMAP auf 1 Kern | Kennzahlen und Referenzgrößen als Balken | 0:35 | 17:40 |
| 19 | Die Laufzeit wächst linear mit den Reads, aber steil mit k | Fig. 3C · kürzere Seeds, mehr Zufallstreffer · k = 4 auf dem ganzen Genom scheitert nach 25 Mrd. Treffern an voller Platte | Fig. 3C neu gezeichnet | 1:15 | 18:55 |
| 20 | Auf 24 Kernen 2× bis 33× schneller als RMAP: je sensitiver, desto besser | Fig. 4 · bei k = 0 dominiert der Sockel · über 24× laut Paper durch Implementierungsunterschiede und mehr Cache und RAM | Speedup-Balken mit Linie bei 24× | 1:00 | 19:55 |
| 21 | RMAP von Hand verteilt ist ähnlich schnell, Hadoop punktet beim Betrieb | Ad-hoc-Versuch: 24 Dateien, RMAP je Datei, Chromosom 22, 12× bis 29× · CloudBurst 2× bis 26× · Argumente des Papers: Lastverteilung, Neustart, HDFS, Cloud · kritisch: kein Tempo-Vorteil gemessen | Speedup-Balken Ad hoc gegen CloudBurst je k, rechts Argumente und Kritik | 0:50 | 20:45 |
| 22 | In der Cloud werden aus 14 Stunden 8 Minuten | Fig. 5 · 4× mehr Kerne, 3,5× schneller · über 100× gegenüber RMAP · Merksatz 3 | Laufzeit über Kernzahl, gemessen und ideal | 1:05 | 21:50 |
| 23 | Die Laufzeit skaliert: linear mit den Reads, fast linear mit den Kernen, steil mit k | drei Befunde aus den Folien 19, 20 und 22 · Amdahl: 10 % seriell begrenzen auf 10× · Overhead gegenüber RMAP bei kleinem k (Abschnitt 3) · die längste Aufgabe bestimmt das Ende (Abschnitt 1.1) | links drei Befunde, rechts „Warum nicht ganz linear?“ | 0:45 | 22:35 |
| 24 | Der Beitrag: RMAPs Suche als MapReduce-Job, mit klaren Grenzen | nicht neu: RMAP, Schubfach, Landau-Vishkin · neu: MapReduce-Formulierung, kein globaler Index, lokale Entscheidungen, Nachweis · Grenzen: k = 0, Ausgabeflut, schmaler Vergleich, nicht alles gemessen | zwei Spalten: was neu ist, wo die Grenzen liegen | 1:05 | 23:40 |
| 25 | Drei Dinge zum Mitnehmen | Schubfachprinzip · Seeds als Schlüssel · Skalierung · Antwort auf die Leitfrage · Einordnung nur gesprochen: BWT-Aligner, Spark, Crossbow | die drei Kerngrafiken verkleinert | 0:45 | 24:25 |
| 26 | Quellen und Fragen | Paper, MapReduce, RMAP, Landau-Vishkin, Edit-Distanz, Bildquellen | – | 0:15 | 24:40 |

Der Puffer liegt bei 0:20. Wenn du beim Proben an Folie 17 später als 17:05 bist, lass Folie 16 mit Landau-Vishkin weg (spart 0:50) oder kürze Folie 9 auf die zwei Sätze „Edit-Distanz per DP“ und „nur das Band zählt“.

### Sechs Schlüsselgrafiken

1. Read unter der Referenz mit Mismatch und Indel (Folie 6)
2. Read in k+1 Blöcken, Fehler treffen höchstens k davon (Folie 8)
3. CloudBurst-Pipeline mit dem Mini-Beispiel (Folien 13 bis 15)
4. Reducer-Last vor und nach dem Redundanz-Trick (Folie 17)
5. Ergebnisplots: Laufzeit, Speedup, Cloud-Skalierung (Folien 19 bis 22)
6. Genom wird zu Reads zerschnitten (Folie 5)

Neu dazugekommen ist die DP-Tabelle mit dem Band (Folie 9). Sie wird auf den Backup-Folien 29 und 30 wiederverwendet.

### Backup-Folien

| Nr | Thema | Wofür |
| --- | --- | --- |
| 27 | Seed-and-Extend gibt es in vielen Varianten | BLAST, RMAP, Spaced Seeds, Suffixbaum, BWT im Vergleich |
| 28 | BWT-Aligner suchen in einem kompakten Index der Referenz | BWT an einem Beispiel, FM-Index, CloudBurst gegen Bowtie |
| 29 | So füllt die dynamische Programmierung ein Feld der Tabelle | Edit-Distanz konkret: Startwerte, Rekurrenz, Rückweg, Varianten |
| 30 | Landau-Vishkin Schritt für Schritt | L[d, e], ein Schritt, woher O(k · m) kommt |
| 31 | Das Schubfachprinzip gilt auch mit Indels | exakter Block liegt verschoben, Start nur bis auf ± k bekannt |
| 32 | So prüft der Reducer einen Kandidaten mit Indels | Landau-Vishkin vom Seed aus nach links und rechts, Flankenlänge m − s + k |
| 33 | HDFS speichert jeden Block dreimal, Hadoop rechnet bei den Daten | NameNode und DataNodes, Blöcke und Kopien, Datenlokalität, wie CloudBurst seine Daten lädt |
| 34 | Im Shuffle wählt ein Hash den Reducer, Sortieren bildet die Gruppen | hash(Seed) mod R am Mini-Beispiel, Sortieren beim Reducer, warum verteilte Hashtabelle, Last pro Reducer |
| 35 | Ein Combiner fasst Werte schon vor dem Shuffle zusammen | Zählbeispiel mit Combiner, Einsatz im Filter-Job |
| 36 | Ein zweiter Job behält nur das beste eindeutige Alignment | Filter-Job mit Schlüssel Read-ID und Wert Alignment, Top-2-Optimierung, Ausgabe wie RMAPM |
| 37 | Ein Alignment wird mehrfach gefunden, aber nur einmal gemeldet | Duplikat-Regel am Beispiel |
| 38 | Eine eigene Laufzeitformel: Sockel plus Prüfarbeit, geteilt durch die Kerne | P = L + 2(k+1) · n, Sortieren O(P · log P), C ≈ 2(k+1) · n · L/4^s, eigene Herleitung |
| 39 | Die Laufzeit Phase für Phase | Terme der Laufzeitformel auf Backup 38, schlimmster Fall, Vergleich mit RMAP |
| 40 | Bei kleinem k überwiegt der Overhead des Verteilens, bei großem k die Prüfarbeit | Schema Overhead gegen Prüfarbeit je k, was Overhead und Prüfarbeit sind, Folge für den Speedup, Abschnitt 3 |
| 41 | So viele Kandidaten entstehen im ganzen Genom | Überschlag zur Kandidatenflut (siehe „Tiefer verstehen“) |
| 42 | Der Vergleich mit RMAP misst zwei Systeme | Hardware beider Seiten, Kernzeit gegen Wartezeit |
| 43 | Auf dem ganzen Genom bleibt es bei rund 11× | Laufzeiten aus Fig. 3A, warum nur Chromosom 22 gezeigt wird |
| 44 | 24 getrennte RMAP-Läufe schaffen 12× bis 29× | Ad-hoc-Parallelisierung im Detail |
| 45 | Die Wahl der Instanz zählt mehr als die Zahl der Kerne | EC2-Instanztypen und Kosten |
| 46 | Amdahl erklärt, warum 4× so viele Kerne nur 3,5× bringen | Amdahl-Rechnung zur Cloud-Skalierung |

Die Folien 28, 31, 42 und 43 sind für die kritischen Fragen dazugekommen: BWT-Aligner, Indels im Schubfachprinzip, Fairness des RMAP-Vergleichs und das ganze Genom.

Nicht als eigene Folie umgesetzt: MerInfo-Kodierung (steht in der Notiz zu Folie 14). Das Shuffle-Volumen steht als Überschlag auf Backup 43.

## Paper verstehen

Lies das Paper dreimal mit steigender Tiefe. Nach dem zweiten Durchgang solltest du das Mini-Beispiel aus „CloudBurst Schritt für Schritt“ ohne Vorlage erklären können.

### Leseplan in drei Durchgängen

1. **Überblick, 20 Minuten:** Abstract, Einleitung, alle Überschriften, alle Abbildungen, Diskussion. Ziel: Problem, Idee und Hauptergebnis in je einem Satz sagen können.
2. **Gründlich, 2 bis 3 Stunden:** Abschnitt 1.2 und Abschnitt 2 mit Stift und Papier. Das Mini-Beispiel nachrechnen, jede Zahl aus Abschnitt 3 und 4 mit dem Zahlen-Spickzettel abgleichen, unklare Begriffe im Glossar nachschlagen.
3. **Kritisch, 1 bis 2 Stunden:** Behauptungen prüfen, die Überschläge selbst rechnen, Grenzen sammeln. Leitfrage: Was würde ich heute anders machen?

### Was in welchem Abschnitt steht

| Abschnitt | Inhalt | Rolle im Vortrag |
| --- | --- | --- |
| 1 Introduction | NGS-Datenflut, Read-Mapping, bestehende Tools | Motivation, Folien 5, 6 und 11 |
| 1.1 MapReduce and Hadoop | Map, Shuffle, Reduce, Combiner, Amdahl, HDFS, EC2 | kurz, Folie 12, Combiner auch in Backup 35 |
| 1.2 Read mapping | Mismatch und Indel, Seed-and-Extend, Schubfach-Argument, BWT-Tools | zentral, Folien 7 bis 11 |
| 2 Algorithm (2.1 bis 2.4) | Map, Shuffle, Reduce, Load-Balancing, Filterung | Kern, Folien 13 bis 17 |
| 3 Results | lokaler Cluster: Skalierung, Vergleich mit RMAP, Ad-hoc-Aufteilung | Folien 18 bis 20 |
| 4 Amazon Cloud Results | EC2-Instanztypen, Skalierung bis 96 Kerne | Folie 22 |
| 5 Discussion | Einordnung, Future Work | Folie 24, Notizen zu Folie 13 und 18 |

### Das Paper in fünf Sätzen

1. Problem: Sequenzierer erzeugen Millionen kurzer Reads. Sensitives Mapping mit vielen erlaubten Fehlern und allen Treffern ist auf einem Rechner sehr langsam.
2. Idee: CloudBurst übernimmt das Seed-and-Extend-Verfahren von RMAP und verteilt es mit Hadoop auf viele Rechner.
3. Umsetzung: Map emittiert Seeds aus Reads und Referenz, der Shuffle gruppiert gleiche Seeds, Reduce verlängert jedes Paar zu einem Alignment mit höchstens k Fehlern.
4. Ergebnis: Die Laufzeit wächst linear mit der Zahl der Reads. 24 Kerne sind bis etwa 30× schneller als RMAP, 96 Kerne auf EC2 über 100×, bei identischer Ausgabe.
5. Bedeutung: Seed-and-Extend passt natürlich zu MapReduce, und gemietete Cloud-Rechner machen sensitive Analysen auch ohne eigenen Cluster möglich.

## Hintergrund kompakt

Aus der Biologie brauchst du nur eine Handvoll Begriffe, aus der Informatik approximatives String-Matching und MapReduce. Die Tabellen sammeln alles, was das Paper voraussetzt, mit dem Abschnitt, in dem es vorkommt.

### Biologie

| Begriff | Bedeutung | Abschnitt |
| --- | --- | --- |
| DNA, Base, bp | DNA ist eine Folge der Basen A, C, G und T. Ein bp (Basenpaar) ist die Längeneinheit. | überall |
| Read | Kurzes, ausgelesenes DNA-Stück. Damalige Geräte lieferten 25 bis 250 bp, im Paper sind es 36 bp. | 1, 3 |
| Referenzgenom | Bereits bekannte Genomsequenz, auf die kartiert wird. Mensch (NCBI Build 36): 2,87 Gbp. | 1, 3 |
| NGS, Illumina/Solexa | Hochdurchsatz-Sequenzierung, die Millionen kurzer Reads pro Lauf liefert. | 1, 3 |
| SNP | Stelle, an der sich ein Genom in einer einzelnen Base von der Referenz unterscheidet. | 1 |
| Reverse Complement | DNA hat zwei komplementäre Stränge (A–T, C–G). Ein Read kann von jedem stammen, deshalb wird er auch umgedreht und komplementiert gesucht. | 2.1 |

### Informatik

| Begriff | Bedeutung | Abschnitt |
| --- | --- | --- |
| Mismatch | Eine Base ist ersetzt. Gezählt wird wie bei der Hamming-Distanz. | 1.2 |
| Indel, Edit-Distanz | Eine Base ist eingefügt oder gelöscht. Die Edit-Distanz zählt Ersetzungen, Einfügungen und Löschungen. | 1.2 |
| k | Maximal erlaubte Zahl an Unterschieden pro Read. | 2 |
| k-mer, Seed | Teilstring fester Länge s. Ein Seed ist ein k-mer, das exakt übereinstimmen muss. Achtung: Das k in „k-mer“ ist nicht das k der Fehler. | 1.2, 2 |
| Seed-and-Extend | Erst exakte Seeds finden, dann zu ganzen Alignments verlängern. | 1.2 |
| Smith-Waterman | Dynamische Programmierung für Alignments mit Indels. Laufzeit proportional zum Produkt der beiden Längen. | 1.2 |
| Landau-Vishkin | k-difference-Algorithmus: prüft nur die Diagonalen nahe der Hauptdiagonale, Laufzeit O(km). | 2 |
| RMAP | Serieller Read-Mapper (Smith et al. 2008), Vorbild und Vergleichsmaßstab. RMAPM ist die Variante mit Mismatch-Scores. | 1, 3 |
| BWT-Aligner | Bowtie, BWA, SOAP2: kompakter Index auf Basis der Burrows-Wheeler-Transformation, sehr schnell bei wenigen Fehlern. | 1.2 |
| MapReduce, Shuffle | Map erzeugt Schlüssel-Wert-Paare, der Shuffle gruppiert sie nach Schlüssel, Reduce verarbeitet jede Gruppe. | 1.1 |
| Combiner | Reduce-artige Vorverarbeitung direkt nach dem Map. Spart Daten im Shuffle. | 1.1, 2.4 |
| Hadoop, HDFS | Open-Source-MapReduce mit verteiltem Dateisystem: große Blöcke, mehrfach repliziert, Rechnen dort, wo die Daten liegen. | 1.1 |
| SequenceFile | Binäres Hadoop-Format für Schlüssel-Wert-Paare. CloudBurst wandelt die FASTA-Dateien vorher um. | 2 |
| Low-Complexity-Seed | Seed aus nur einer Base (AAAAAAA bei s = 7). Kommt extrem häufig vor und überlastet einzelne Reducer. | 2.1 |
| Speedup, Amdahl | Speedup = serielle Zeit / parallele Zeit. Ein serieller Anteil von 10 % begrenzt ihn auf 10×. | 1.1 |
| Sensitivität | Anteil der echten Treffer, die gefunden werden. CloudBurst findet alle mit höchstens k Unterschieden. | Abstract, 2 |

## CloudBurst Schritt für Schritt

CloudBurst besteht aus zwei MapReduce-Jobs. Der erste findet alle Alignments mit höchstens k Unterschieden, der zweite behält auf Wunsch nur das beste pro Read.

&#91;embedded content: CloudBurst-Ablauf nach Abschnitt 2 und Fig. 2 des Papers\]

Der Shuffle wirkt wie ein verteilter Hash-Join über die Seeds. Job 2 läuft nur, wenn pro Read das beste Alignment gebraucht wird.

### Die sieben Schritte

1. **Vorbereiten:** Reads und Referenz kommen als Multi-FASTA und werden in Hadoop-SequenceFiles im HDFS umgewandelt. Die Referenz wird in Stücke von 65 kb mit 1 kb Überlappung geteilt. Die Seed-Länge ist s = ⌊m/(k+1)⌋, mit minimaler Read-Länge m und erlaubten Unterschieden k.
2. **Map:** Für die Referenz wird jedes k-mer der Länge s emittiert, für jeden Read nur die k+1 nicht überlappenden, dazu dieselben vom Reverse Complement. Schlüssel = Seed (2 bit pro Base), Wert = MerInfo: ID, Position, isRef, isRC und die Flanken links und rechts (bis m − s + k Basen, 4 bit pro Base).
3. **Load-Balancing:** Low-Complexity-Seeds bekommen auf der Referenzseite r Kopien (AAAAAAA-0 bis AAAAAAA-(r−1)), jedes Read-Vorkommen geht zufällig an eine Kopie. Jedes Paar wird weiterhin genau einmal geprüft, nur verteilt auf r Reducer.
4. **Shuffle:** Hadoop gruppiert alle Werte mit demselben Seed. Jeder Reducer bekommt ungefähr 1/N der 4^s möglichen Seeds.
5. **Reduce:** Die Werte werden in R (Referenz) und Q (Reads) getrennt. Jedes Paar aus R × Q wird mithilfe der Flanken verlängert: Mismatches per Vergleich Base für Base, Indels mit Landau-Vishkin. Gearbeitet wird blockweise, damit die Daten im Cache bleiben.
6. **Duplikate verwerfen:** Enthält ein Alignment mehrere exakte Seeds, wird es mehrfach gefunden, ein perfekter Treffer sogar (k+1)-mal. Nur der Fund über den Seed mit dem kleinsten Offset im Read bleibt. Das entscheidet jeder Reducer allein anhand der Flanken.
7. **Optional filtern (Job 2):** Map emittiert (Read-ID, Alignment), Reduce behält pro Read das eindeutig beste Alignment, bei Gleichstand keins, genau wie RMAPM. Zur Beschleunigung melden die Reducer aus Job 1 pro Read nur ihre zwei besten Treffer, und ein Combiner filtert vor.

### Landau-Vishkin in drei Sätzen

Smith-Waterman füllt die ganze Tabelle aus Read und Referenzausschnitt. Bei höchstens k Unterschieden kann ein Alignment aber nur auf den 2k+1 Diagonalen um die Hauptdiagonale verlaufen. Landau-Vishkin merkt sich pro Diagonale und Fehlerzahl, wie weit man höchstens kommt, rutscht über passende Basen hinweg und braucht so O(km) statt O(m²).

### Mini-Beispiel zum Nachrechnen

Reads der Länge m = 8, erlaubt ist k = 1 Unterschied, also Seeds der Länge s = 4 und zwei Blöcke pro Read. Beide Reads gehören an Referenzposition 2 und haben je einen Mismatch.

```
Ref-Position   012345678901
Referenz       CTGACCTGGCAT
Read 1           GACCTAGC      Mismatch an Pos. 7 (Read A, Referenz G)
Read 2           GTCCTGGC      Mismatch an Pos. 3 (Read T, Referenz A)
```

So sieht der Shuffle die Schlüssel, und das tun die Reducer:

| Schlüssel (Seed) | Aus der Referenz (R) | Aus den Reads (Q) | Reducer |
| --- | --- | --- | --- |
| GACC | Position 2 | Read 1, Offset 0 | Start 2 − 0 = 2, Vergleich ergibt 1 Mismatch: Treffer |
| TGGC | Position 6 | Read 2, Offset 4 | Start 6 − 4 = 2, Vergleich ergibt 1 Mismatch: Treffer |
| TAGC | – | Read 1, Offset 4 | nur eine Seite, nichts zu tun |
| GTCC | – | Read 2, Offset 0 | nur eine Seite, nichts zu tun |
| CTGA, TGAC, ACCT, CCTG, CTGG, GGCA, GCAT | je eine Position | – | nichts zu tun |
| GCTA, GGTC, GCCA, GGAC (Reverse Complements) | – | je ein Read | nichts zu tun |

Der Wert zum Schlüssel GACC (Folie 14): aus der Referenz (Ref, 2, isRef 1, isRC 0, CT, TGGCA), aus Read 1 (R1, 0, isRef 0, isRC 0, –, TAGC). Die Flanken sind höchstens m − s + k = 5 Basen lang.

Read 1 wird über seinen ersten Block gefunden, Read 2 über den zweiten. Genau das garantiert das Schubfachprinzip: Der eine Fehler kann nur einen der zwei Blöcke treffen.

Landau-Vishkin für Read 1 (Folie 16): rechts vom Seed TAGC gegen die Flanke TGGCA, k = 1. Runde 0: L[0,0] = 1 (T passt, dann A gegen G). Runde 1: L[0,1] = 4 (A durch G ersetzen, dann passen G und C), L[−1,1] = 3, L[+1,1] = 1. Diagonale 0 erreicht das Ende des Reads mit einem Fehler, links vom Seed gibt es keinen. Also Treffer an Position 2.

Duplikat-Fall: Ein fehlerfreier Read GACCTGGC trifft über beide Seeds, also in zwei verschiedenen Reducern. Der Reducer für TGGC (Offset 4) sieht in den Flanken, dass auch der Seed mit Offset 0 exakt passt, und verwirft seinen Fund.

## Ergebnisse und Zahlen

Alle Messungen nutzen 7,06 Mio. echte Reads à 36 bp und erlauben bis zu 4 Mismatches. Der Indel-Modus mit Landau-Vishkin wurde nicht gemessen.

### Zahlen-Spickzettel

| Was | Wert | Stelle |
| --- | --- | --- |
| Reads | 7,06 Mio. Illumina/Solexa-Reads à 36 bp aus dem 1000 Genomes Project (SRR001113) | Abschn. 3 |
| Referenzen | ganzes Genom 2,87 Gbp (NCBI Build 36), Chromosom 1 mit 247,2 Mbp, Chromosom 22 mit 49,7 Mbp | Abschn. 3 |
| Lokaler Cluster | 12 Knoten mit je Dual-Core Xeon 3,2 GHz (32 bit), zusammen 24 Kerne, 250 GB Platte pro Knoten, Hadoop 0.15.3 | Abschn. 3 |
| Einstellungen | 240 Mapper, 48 Reducer, Redundanz 16 für Low-Complexity-Seeds | Abschn. 3 |
| Low-Complexity-Seeds ohne Balancing | über 1 h statt unter 1 min | Abschn. 3 |
| Laufzeit über Read-Zahl | linear; mit wachsendem k steigt sie überlinear | Fig. 3 |
| k = 0, ganzes Genom | 771 Mio. perfekte Treffer aus den 7 Mio. Reads | Abschn. 3 |
| k = 4, ganzes Genom | abgebrochen nach rund 25 Mrd. Treffern, Platte voll | Abschn. 3, Fig. 3 |
| Vergleichssystem | RMAPM 0.41 auf 1 Kern eines AMD Opteron 250 (2,4 GHz, 64 bit, 8 GB RAM) | Abschn. 3 |
| Speedup gegenüber RMAP, 24 Kerne | 2× bis 33× je nach k und Referenz, im Abstract „bis zu 30×“ | Fig. 4 |
| Ad-hoc-Aufteilung: 24 RMAP-Läufe à 294.000 Reads auf Chr. 22 | 12× bei k = 0 bis 29× bei k = 4, gebremst durch ungleiche Laufzeiten | Abschn. 3 |
| EC2 mit 24 Kernen, Chr. 22, k = 4 | High-CPU Medium 1667 s, Small 3805 s, lokaler Cluster 1921 s | Abschn. 4 |
| EC2-Preise 2009 | Small 0,10 $ pro Stunde (1 virtueller Kern), High-CPU Medium 0,20 $ pro Stunde (2 virtuelle Kerne, etwa 5× Leistung) | Abschn. 4 |
| EC2-Skalierung | 96 Kerne 3,5× schneller als 24 (ideal 4×); RMAP über 14 h, CloudBurst rund 8 min | Abschn. 4, Fig. 5 |
| Tuning für größere Cluster | Reducer / Redundanz: 60 / 24 bei 48 Kernen, 144 / 72 bei 72, 196 / 72 bei 96 | Abschn. 4 |

### Welche Abbildung wofür

- Fig. 1, MapReduce-Schema: Folie 12, neu gezeichnet
- Fig. 2, CloudBurst-Überblick: Folien 13 bis 15
- Fig. 3, Laufzeit über Read-Zahl für Genom, Chr. 1 und Chr. 22: Folie 19 (gezeigt wird Fig. 3C)
- Fig. 4, Speedup gegenüber RMAP: Folie 20
- Fig. 5, Skalierung auf EC2: Folie 22

## Tiefer verstehen: eigene Überschläge

Vier kleine Rechnungen erklären, warum CloudBurst sich so verhält, wie Fig. 3 bis 5 zeigen. Es sind eigene Überschläge unter vereinfachten Annahmen, keine Zahlen aus dem Paper. Sie eignen sich als Backup-Folien und für die Diskussion.

### 1. Zufallstreffer pro Seed

Ein zufälliger Seed der Länge s kommt in einer Referenz der Länge L im Mittel so oft vor (Formel aus Abschnitt 3 des Papers):

```latex
E = \frac{L - s + 1}{4^{s}}
```

Im ganzen Genom trifft ein 18-mer (k = 1) im Mittel 0,04-mal, ein 7-mer (k = 4) rund 175.000-mal. Im Paper steht für das 7-mer „> 17 500“. Nach seiner eigenen Formel fehlt dort eine Null.

### 2. Kandidatenflut

Jeder Read liefert k+1 Seeds pro Strang. Die Zahl der zufälligen Kandidatenpaare, die ein Reducer prüfen muss, ist ungefähr:

```latex
N_{\mathrm{Kand}} \approx 2\,(k+1)\cdot n_{\mathrm{Reads}}\cdot\frac{L - s + 1}{4^{s}}
```

&#91;embedded content: Eigener Überschlag nach der Formel aus Abschnitt 3 · 7,06 Mio. Reads, k = 1 bis 4\]

Zwei Effekte wirken zusammen: kürzere Seeds treffen exponentiell öfter, und jeder Read liefert mehr Seeds. Echte Genome sind noch ungünstiger als die Zufallsannahme. Wiederholungen liefern schon bei k = 0 insgesamt 771 Mio. perfekte Treffer, gut 100 pro Read.

### 3. Shuffle-Volumen

Jede Referenzposition erzeugt ein Schlüssel-Wert-Paar mit Flanken von bis zu m − s + k Basen auf jeder Seite. Bei 36-bp-Reads sind das grob 35 bis 45 Byte pro Position (angenommen: 10 Byte für ID, Position und Flags, ohne Hadoop-Overhead). Für das ganze Genom ergibt das rund 100 bis 130 GB pro Lauf, für Chromosom 22 etwa 2 GB, unabhängig von der Zahl der Reads.

Dieser fixe Block erklärt, warum der Speedup bei k = 0 klein bleibt und auf dem ganzen Genom kaum steigt. Er erklärt auch den Rat des Papers, mehr Reads pro Lauf zu kartieren: Der Aufwand für die Referenz verteilt sich dann auf mehr Reads.

### 4. Amdahl auf der Cloud-Skalierung

4× mehr Kerne brachten 3,5× Tempo. Nach Amdahl skalieren damit etwa 5 % des 24-Kern-Laufs nicht mit, laut Paper vor allem wegen einzelner Reducer, die länger laufen als die anderen.

```latex
\frac{T_{96}}{T_{24}} = f + \frac{1-f}{4} = \frac{1}{3{,}5} \quad\Rightarrow\quad f \approx 0{,}048
```

Mit diesem f brächten 192 Kerne nur 6× statt 8× Tempo gegenüber 24 Kernen, und mehr als 21× ist nie drin. Gute Diskussionsfrage: Lohnt sich mehr Hardware, oder zuerst besseres Load-Balancing?

## Kritische Punkte und erwartbare Fragen

Das Paper ist sauber, lässt aber einige Fragen offen. Die folgenden Punkte stehen in den Notizen der passenden Folien (vor allem 13, 18, 19, 20 und 25), die wichtigsten auf Folie 24, und gehören in deine Vorbereitung auf die Diskussion.

### Kritische Punkte

- Nur der Mismatch-Modus wurde gemessen. Der Indel-Modus mit Landau-Vishkin ist beschrieben, aber nicht evaluiert.
- RMAP lief auf anderer Hardware (64-bit Opteron, 2,4 GHz) als CloudBurst (32-bit Xeon, 3,2 GHz). Speedups über 24× sind deshalb kein reiner Algorithmus-Effekt.
- Die Zeit zum Umwandeln und Laden ins HDFS ist aus den Laufzeiten herausgerechnet (Abschnitt 3).
- Es gibt nur einen Datensatz: 36-bp-Reads, single-end, ohne Qualitätswerte.
- „Alle Treffer“ erzeugt riesige Ausgaben: 771 Mio. bei k = 0, Abbruch nach 25 Mrd. bei k = 4.
- Die ganze Referenz wird in jedem Lauf neu emittiert und geshuffelt. Nur größere Read-Batches verteilen diesen Aufwand.
- Kleiner Rechenfehler: Ein zufälliges 7-mer trifft das Genom rund 175.000-mal, nicht „> 17 500“-mal.
- Unstimmigkeit zwischen zwei Messungen: Fig. 3C zeigt für Chromosom 22, k = 4 und 7 Mio. Reads rund 2.750 s, Abschnitt 4 nennt für denselben Cluster 1.921 s. Vermutlich meldet Fig. 3 alle Alignments, während die späteren Läufe den Filter-Job nutzen. Das Paper sagt das nur für Fig. 4 ausdrücklich.
- Das Paper gibt keine Laufzeitformel an. Die Formel auf Backup 38 ist eine eigene Herleitung aus seinen Bausteinen und muss so benannt werden, wenn du sie zeigst. Im Hauptteil deutet Folie 23 die Messungen nur mit dem, was das Paper in Abschnitt 1.1 sagt.
- Heute dominieren BWT-Aligner wie Bowtie und BWA, Reads sind länger und gepaart, und für Big-Data-Pipelines hat Spark Hadoop MapReduce weitgehend abgelöst.

### Erwartbare Fragen

| Frage | Antwortskizze | Backup-Folie |
| --- | --- | --- |
| Findet CloudBurst garantiert alle Treffer mit höchstens k Unterschieden? | Ja. k+1 disjunkte Blöcke, k Fehler treffen höchstens k davon. Das gilt auch für Indels (Baeza-Yates 1992, im Paper zitiert). | Schubfach (Folie 8) |
| Warum alle k-mere der Referenz, aber nur disjunkte der Reads? | Der fehlerfreie Block kann an jeder Genomposition beginnen. Beim Read reicht die Zerlegung in k+1 Blöcke, das spart Paare. | Mini-Beispiel (Folie 14) |
| Warum nicht einfach die Reads aufteilen und RMAP 24-mal starten? | Im Paper getestet: nur 12× bis 29×, weil die Teilläufe unterschiedlich lange brauchen. Dazu fehlen Fehlertoleranz und Datenlokalität, und jeder Rechner braucht die ganze Referenz. | Folie 21, Backup 44 |
| Warum ist der Speedup bei k = 0 so klein? | Der fixe Aufwand, alle Referenz-k-mere zu emittieren und zu shufflen, dominiert. Pro Seed gibt es kaum Rechenarbeit, und RMAP hat diesen Aufwand gar nicht (Abschnitt 3). | Folie 20, Folie 23, Backup 40 |
| Wie verhindert CloudBurst doppelte Treffer? | Nur der Seed mit dem kleinsten Offset behält ein Alignment. Jeder Reducer entscheidet das lokal anhand der Flanken. | Backup 37 |
| Was passiert mit sehr häufigen Seeds wie AAAAAAA? | Redundanz-Trick: Referenzkopien, Reads zufällig verteilt. Gleiche Gesamtarbeit, aber parallel. | Folie 17 |
| Warum haben sich BWT-Aligner durchgesetzt? | Kompakter Index, sehr schnell bei wenigen Fehlern und Suche nach dem besten Treffer, und das reicht den meisten Anwendungen. CloudBurst lohnt sich, wenn alle Treffer oder viele Fehler gebraucht werden. | Backup 28 |
| Würde man das heute mit Spark bauen? | Möglich. Vorteil: Referenz-k-mere im Speicher halten und für mehrere Read-Batches wiederverwenden. Das Shuffle-Volumen pro Batch bleibt. | – |
| Nutzt CloudBurst Basenqualitäten oder Paired-End-Reads? | Nein, beides nennt das Paper als Future Work. | – |
| Was kostet ein Lauf in der Cloud? | Eigene Rechnung: 96 Kerne = 48 High-CPU-Medium-Instanzen × 0,20 $ ≈ 10 $ pro Stunde Clusterbetrieb, der Lauf dauert rund 8 Minuten. Dazu kommen Start und Datenupload. | Backup 45 |
| Wie viel bringt mehr Hardware noch? | Amdahl-Schätzung: Etwa 5 % skalieren nicht, also höchstens 21× gegenüber 24 Kernen. Besseres Load-Balancing hilft mehr. | Backup 46 |
| Was ist die Edit-Distanz, und wie berechnet man sie? | Kleinste Zahl an Ersetzungen, Einfügungen und Löschungen. Dynamische Programmierung über eine Tabelle, jedes Feld aus drei Nachbarn, O(m · n). | Folie 9, Backup 29 |
| Wie arbeitet Landau-Vishkin, und wie nutzt CloudBurst ihn für Indels? | Bei höchstens k Fehlern zählen nur 2k + 1 Diagonalen. Pro Diagonale und Fehlerzahl merkt man sich die weiteste Position, O(k · m). Im Reducer vom Seed aus nach links und rechts über die Flanken. | Folie 16, Backup 30 und 32 |
| Wie funktioniert der Shuffle als Hashtabelle? | hash(Seed) mod R wählt den Reducer, jeder Mapper rechnet das selbst aus. Der Reducer sortiert seine Partition nach Seed, gleiche Seeds stehen dann hintereinander. | Backup 34 |
| Was liefert Hadoop außer map() und reduce(), und wie funktioniert HDFS? | Verteiltes Dateisystem: Dateien in Blöcken, jeder Block dreimal, der NameNode kennt die Orte. Map-Tasks laufen dort, wo die Daten liegen. Ausgefallene Tasks startet Hadoop neu. | Backup 33 |
| Was ist ein Combiner, und nutzt CloudBurst einen? | Ein Vorab-Reduce im Mapper, der Daten im Shuffle spart. CloudBurst nutzt ihn nur im Filter-Job (Top 2 pro Read). | Folie 12, Backup 35 |
| Wie ist die Laufzeit des Algorithmus? | Sockel für Zerlegen und Sortieren plus Prüfarbeit C ≈ 2(k+1) · n · L/4^s, geteilt durch die Kerne. Im schlimmsten Fall landet alles in einem Seed, dann L · 2(k+1) · n Paare. Eigene Herleitung. | Backups 38 und 39 |
| Welche anderen Seed-and-Extend-Verfahren gibt es? | Hashtabelle über Referenz (BLAST) oder Reads (RMAP), Spaced Seeds (SOAP, MAQ, ZOOM), Suffixbaum (MUMmer), BWT (Bowtie, BWA). | Backup 27 |

## Selbsttest

Beantworte die Fragen laut und ohne Paper, erst dann die Antworten unten lesen. Wenn du alle elf sicher beantwortest, ist Phase 1 inhaltlich geschafft.

- [ ] 1\. Was unterscheidet einen Mismatch von einem Indel, und wie verlängert CloudBurst jeweils einen Seed?
- [ ] 2\. Reads mit 36 bp, k = 3: Wie lang ist ein Seed, und wie viele Seeds emittiert ein Read insgesamt?
- [ ] 3\. Was emittiert der Mapper für ein Stück Referenz, was für einen Read (Schlüssel und Wert)?
- [ ] 4\. Warum braucht CloudBurst das Reverse Complement, und warum nur bei den Reads?
- [ ] 5\. Was bekommt ein Reducer, und welche Paare prüft er?
- [ ] 6\. Wann wird dasselbe Alignment mehrfach gefunden, und wie verhindert CloudBurst doppelte Ausgaben?
- [ ] 7\. Wie funktioniert der Redundanz-Trick, und warum ändert er das Ergebnis nicht?
- [ ] 8\. Warum wächst die Laufzeit mit k überlinear?
- [ ] 9\. Warum liegt der Speedup gegenüber RMAP mal bei 2× und mal über 24×?
- [ ] 10\. Wozu dient der zweite MapReduce-Job?
- [ ] 11\. Was zeigt der Vergleich von 24 und 96 Kernen in der Cloud?

### Antworten

1. Mismatch: eine Base ersetzt. Indel: eine Base eingefügt oder gelöscht. Mismatches werden durch Vergleich der Flanken gezählt, Indels mit Landau-Vishkin in O(km) geprüft.
2. s = ⌊36/4⌋ = 9. Pro Strang 4 Seeds, mit Reverse Complement 8.
3. Referenz: für jede Position (Seed, MerInfo mit isRef = 1, Position, Flanken). Read: für die k+1 disjunkten Blöcke beider Stränge (Seed, MerInfo mit isRef = 0, isRC, Offset, Flanken).
4. Ein Read kann vom Gegenstrang stammen. Die Reads umzudrehen ist billiger, als die ganze Referenz zweimal zu emittieren.
5. Alle Werte zu einem Seed, getrennt in R (Referenz) und Q (Reads). Er prüft jedes Paar aus R × Q.
6. Wenn ein Alignment mehrere exakte Seeds enthält, ein perfekter Treffer etwa k+1. Nur der Fund über den Seed mit dem kleinsten Offset bleibt.
7. Die Referenz-Vorkommen eines häufigen Seeds werden r-mal kopiert, jedes Read-Vorkommen geht an genau eine zufällige Kopie. Jedes Paar wird also genau einmal geprüft, nur verteilt auf r Reducer.
8. Größeres k bedeutet kürzere Seeds mit exponentiell mehr Zufallstreffern (L/4^s), dazu mehr Seeds pro Read.
9. Bei k = 0 dominiert der fixe Aufwand für das Shufflen der Referenz. Bei großem k dominiert Rechenarbeit, die gut skaliert. Über 24× erklärt das Paper mit Implementierungsunterschieden und den zusätzlichen Ressourcen im Cluster (Cache, RAM, Platten-I/O).
10. Er behält pro Read nur das eindeutig beste Alignment, bei Gleichstand keins. So entsteht dieselbe Ausgabe wie bei RMAPM.
11. Kein eigener Cluster nötig, die Größe ist frei wählbar. 4× mehr Kerne bringen 3,5× Tempo, rund 88 % Effizienz, und über 100× gegenüber RMAP.

## Literatur und Quellen

Für Phase 1 reichen das Paper, die ersten drei Abschnitte des MapReduce-Artikels und der Leseleitfaden von Keshav. Der Rest ist Vertiefung für Backup-Folien und Ausarbeitung.

### Für Phase 1

- Schatz, M. C. (2009): [CloudBurst: highly sensitive read mapping with MapReduce](https://doi.org/10.1093/bioinformatics/btp236). Bioinformatics 25(11), 1363–1369. Open Access, Quellcode laut Paper unter cloudburst-bio.sourceforge.net.
- Dean, J.; Ghemawat, S. (2008): [MapReduce: Simplified Data Processing on Large Clusters](https://doi.org/10.1145/1327452.1327492). Communications of the ACM 51(1), 107–113.
- Keshav, S. (2007): [How to read a paper](https://doi.org/10.1145/1273445.1273458). ACM SIGCOMM Computer Communication Review 37(3), 83–84. Grundlage des Leseplans.

### Vertiefung, aus der Literaturliste des Papers

- Smith, A. D. et al. (2008): Using quality scores and longer reads improves accuracy of Solexa read mapping. BMC Bioinformatics 9, 128. Das RMAP-Paper.
- Landau, G. M.; Vishkin, U. (1986): Introducing efficient parallelism into approximate string matching and a new serial algorithm. STOC 1986, 220–230.
- Gusfield, D. (1997): Algorithms on Strings, Trees, and Sequences. Cambridge University Press. Lehrbuch-Erklärung zum k-difference-Problem.
- Baeza-Yates, R. A. et al. (1992): Fast and practical approximate string matching. CPM 1992, 185–192. Quelle des Schubfach-Arguments.

### Zusätzlich in den Foliennotizen zitiert

Für alles, was nicht im Paper steht, nennen die Notizen eine Quelle. Die wichtigsten:

- Levenshtein, V. I. (1966): Binary codes capable of correcting deletions, insertions, and reversals. Soviet Physics Doklady 10(8), 707–710. Definition der Edit-Distanz.
- Wagner, R. A.; Fischer, M. J. (1974): The string-to-string correction problem. Journal of the ACM 21(1), 168–173. DP-Rekurrenz.
- Ukkonen, E. (1985): Algorithms for approximate string matching. Information and Control 64, 100–118. Band aus 2k + 1 Diagonalen.
- Landau, G. M.; Vishkin, U. (1989): Fast parallel and serial approximate string matching. Journal of Algorithms 10(2), 157–169.
- Navarro, G. (2001): A guided tour to approximate string matching. ACM Computing Surveys 33(1), 31–88.
- Li, H.; Homer, N. (2010): A survey of sequence alignment algorithms for next-generation sequencing. Briefings in Bioinformatics 11(5), 473–483. Überblick über Seed-and-Extend und BWT-Aligner.
- Dean, J.; Ghemawat, S. (2004): MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004, 137–150. Combiner und Sortieren im Shuffle.

Die Seitenangaben stammen nicht aus einer Datenbankabfrage und sollten vor der Ausarbeitung einmal gegengeprüft werden.

### Einordnung

- Langmead, B. et al. (2009): [Ultrafast and memory-efficient alignment of short DNA sequences to the human genome](https://doi.org/10.1186/gb-2009-10-3-r25). Genome Biology 10, R25. Bowtie, der BWT-Gegenentwurf.
- Langmead, B.; Schatz, M. C. et al. (2009): Searching for SNPs with cloud computing. Genome Biology 10, R134. Laut [Crossbow-Projektseite](https://bowtie-bio.sourceforge.net/crossbow/index.shtml) eine Hadoop-Pipeline aus Bowtie und SoapSNP, aus derselben Arbeitsgruppe.

### Vortragstipps aus den Seminarfolien

- [How to present a paper](https://cc.gatech.edu/faculty/ashwin/wisdom/how-to-present-a-paper.html)
- [Oral presentation advice](http://pages.cs.wisc.edu/~markhill/conference-talk.html)
- [Pointers on giving a talk](https://people.eecs.berkeley.edu/~messer/Bad_talk.html)
