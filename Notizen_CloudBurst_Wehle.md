# Foliennotizen für CloudBurst_Wehle.pptx

Stand: 30.11.2026. Abgleich aller 37 Folien gegen ihre Notizen, gegen die Notizen früherer Fassungen (Git-Stände von CloudBurst_Wehle.pptx, altes Deck CloudBurst_Vortrag.pptx) und gegen den Vortragsplan. Zahlen wurden am Paper geprüft.

Nummerierung: „Folie N“ ist immer die PowerPoint-Foliennummer. Die Seitenzahl unten links auf der Folie ist N − 1 (die Titelfolie zählt nicht mit). Alle Querverweise in den Notizen unten sind auf diese Nummerierung umgestellt; in den bisherigen Notizen stimmten viele nicht mehr (z. B. „Backup 34“, „Backup 36“, „Folie 17“ für die Low-Complexity-Folie).

Aufbau jeder Notiz: zuerst der **Sprechtext** (das, was du sagst, mit Übergang am Ende), dann **Hintergrund** (nur auf Nachfrage, mit „aus dem Paper“ und „nicht aus dem Paper“ getrennt), dann **Quellen**. Den Block ab „Sprechtext“ bis zum Ende der Quellen kannst du jeweils 1:1 in die Notiz der Folie kopieren.

## 1. Welche Notizen müssen überarbeitet werden?

| Folie | Titel | Befund | Status |
| --- | --- | --- | --- |
| 1 | CloudBurst (Titel) | passt, ergänzt um Farbcode und Übergang | leicht ergänzt |
| 2 | Einstieg (Ausschnitt im Text) | offener Punkt „Zeile selbst nachzählen“, veraltete Angabe zum alten Deck | **überarbeiten** |
| 3 | Agenda | passt, Folienbereiche ergänzt | leicht ergänzt |
| 4 | Hintergrund (Trenner) | passt | unverändert |
| 5 | Sequenzierer liefern … | passt, Tabelle auf der Folie wird im Sprechtext nicht erwähnt | leicht ergänzt |
| 6 | Read-Mapping | **keine Notiz** | **neu** |
| 7 | Idee (Trenner) | passt | unverändert |
| 8 | Seed-and-Extend | **keine Notiz** | **neu** |
| 9 | k Fehler in höchstens k von k+1 Blöcken | Rohnotizen „nachgucken“, „Floorfunktion“, „Wie wird der Seed gefunden?“ stehen noch unten; Folie hat „Kompakter formulieren“ | **überarbeiten** |
| 10 | Extend (Edit-Distanz, DP, Landau-Vishkin) | **keine Notiz**; Folie hat „Hier nochmal mehr klarstellen …“ | **neu** |
| 11 | Extend (DP-Beispiele) | **keine Notiz**; Folie hat drei To-dos und zwei falsch beschriftete Beispiele | **neu** |
| 12 | Kurze Seeds passen oft zufällig | **keine Notiz** | **neu** |
| 13 | Dilemma?? | **keine Notiz**, Titel ist eine offene Frage | **neu** |
| 14 | Umsetzung (Trenner) | passt | unverändert |
| 15 | MapReduce Recap | **keine Notiz**; Folie hat „Animation einbauen“, alte Notiz „Combiner erwähnen“ | **neu** |
| 16 | CloudBurst: Seed-and-Extend mit MapReduce | Inhalt gut, aber doppelt (Rohtexte, Paper-Übersetzungen, falscher Verweis „Folie 16“) | **aufräumen** |
| 17 | Map (Fenster und Blöcke) | Fragen beantwortet, aber Rohblöcke und Herleitung von Folie 18 doppelt | **aufräumen** |
| 18 | Map (MerInfo) | gut, aber Rohblock doppelt, letzter Satz abgebrochen | **aufräumen** |
| 19 | Shuffle und Reduce | **keine Notiz**; Hash-Partitionierung und Duplikat-Regel stehen nirgends mehr | **neu** |
| 20 | Reduce mit Landau-Vishkin | offener Punkt „Zahlen abgleichen“; Rohblock doppelt | **überarbeiten** |
| 21 | Low-Complexity-Seeds | gut, Beispiel doppelt | **aufräumen** |
| 22 | Optionaler 2. Job | gut, Paper-Übersetzung und alter DETAILS-Block doppelt | **aufräumen** |
| 23 | Ergebnisse (Trenner) | passt | unverändert |
| 24 | Evaluation | gut, Rohzeilen doppelt | **aufräumen** |
| 25 | Ergebnisse I (Fig. 3C) | **keine Notiz** | **neu** |
| 26 | Ergebnisse II (Fig. 4) | **keine Notiz**; Folie hat zwei Fragen und „Über 24×?“ | **neu** |
| 27 | Overhead gegen Prüfarbeit | gut, letzte Rohzeile mit falschem Verweis | **aufräumen** |
| 28 | Ergebnisse III (Fig. 5) | **keine Notiz**; blauer Text verweist auf „Folie 17“ | **neu** |
| 29 | Fazit (Trenner) | keine Notiz | **neu** (kurz) |
| 30 | Fazit (drei Karten) | Inhalt doppelt (Fließtext und alter Block) | **aufräumen** |
| 31 | Quellen | keine Notiz | **neu** (kurz) |
| 32 | Backup (Trenner) | keine Notiz | **neu** (kurz) |
| 33 | was zu hadoop? | Titel und zwei Fragen sind Platzhalter, Antworten nur indirekt; Paper-Übersetzungen doppelt | **überarbeiten** |
| 34 | Combine (Backup?) | **keine Notiz**, Titel ist eine offene Frage | **neu** |
| 35 | Andere Seed-and-Extend | Folie ist Platzhalter, Notiz gut, Verweise falsch | **überarbeiten** |
| 36 | Backup: 24 RMAP-Läufe | gut, Paper-Übersetzung und alter Block doppelt | **aufräumen** |
| 37 | Fragen direkt beantworten | alle Verweise falsch, Meta-Text („Soll ich …“, „Prüfe diese Zahl“) und doppelter Block | **überarbeiten** |

„Aufräumen“ heißt: Inhalt bleibt vollständig, nur Wiederholungen, Rohnotizen und wörtliche Paper-Übersetzungen fallen weg. Jede Information aus diesen Teilen steht in der neuen Notiz.

## 2. To-dos auf den Folien selbst (gehören nicht in die Notizen)

Diese Texte stehen sichtbar auf den Folien und sollten vor dem Vortrag weg. Die Antworten darauf stehen in den Notizen.

- Folie 2: Fußzeile „Maximilain“ statt „Maximilian“ (auf allen Folien).
- Folie 6: Die Reads sind grün, auf Folie 2 orange. Nach dem Farbcode (Reads orange, Seeds grün) prüfen.
- Folie 9: Titel „K Fehler …“ mit großem K; roter Hinweis „Kompakter formulieren“ (Vorschlag in der Notiz).
- Folie 10: roter Hinweis „Hier nochmal mehr klarstellen, bzw. anders formulieren“ (Vorschlag in der Notiz).
- Folie 11: rote Hinweise „Dunkelgrün …“, „Links die entsprechenden Felder markieren“, „Animationen einbauen“. Außerdem heißen das dritte und vierte Beispiel „Beispiel Mismatch“, es sind aber eine Insertion (D[2,3]) und eine Deletion (D[2,1]).
- Folie 12: „Zufällig“ klein schreiben.
- Folie 13: Titel „Dilemma??“ (Vorschlag: „Das Dilemma: schnell oder gründlich“).
- Folie 15: roter Hinweis „Animation einbauen“.
- Folie 26: rote Fragen „Wann lohnt sich cloudburst? …“ und „Def. Von Speeduf auf die Folie?“ (Antworten in der Notiz; Vorschlag: Definition als kleine Zeile unter das Diagramm).
- Folie 27: Der lange Titel ragt oben aus der Folie.
- Folie 28: Der blaue Kleintext läuft rechts aus dem Feld und verweist auf „Folie 17“, gemeint ist Folie 21 (Low-Complexity-Seeds).
- Folie 33: Titel „was zu hadoop?“ und die zwei Fragen sind Platzhalter (Titelvorschlag in der Notiz).
- Folie 34: Titel „Combine (Backup?)“ (Antwort: ja, als Backup behalten, Titelvorschlag in der Notiz).
- Folie 35: Folie ist Platzhalter mit leerer Tabelle; „Ein Seed wie AAAAAAA …“ gehört zu Folie 21, „Kritische Fragen …“ zu Folie 37.

## 3. Die Notizen

---

### Folie 1 · CloudBurst – Read-Mapping mit MapReduce

**Sprechtext**

Ich stelle euch heute das Paper „CloudBurst: highly sensitive read mapping with MapReduce“ von Michael Schatz vor. Es ist 2009 in Bioinformatics erschienen. Kurz gesagt geht es darum, sehr viele kurze Textstücke in einem riesigen Text wiederzufinden, verteilt auf viele Rechner.

Übergang: Bevor ich Fachbegriffe einführe, zeige ich die Aufgabe einmal direkt.

**Hintergrund**

- Paper: Schatz, M. C. (2009), Bioinformatics 25(11), 1363–1369, doi:10.1093/bioinformatics/btp236, Open Access. Schatz war damals am Center for Bioinformatics and Computational Biology der University of Maryland (laut Paper). Quellcode laut Paper unter cloudburst-bio.sourceforge.net.
- Farbcode für alle Grafiken (aus dem Vortragsplan): Referenz blau, Reads orange, Seeds grün, Fehler rot. Einmal ansagen, sobald die erste Grafik kommt, dann muss ihn niemand raten.

**Quellen**

Schatz (2009), doi:10.1093/bioinformatics/btp236.

---

### Folie 2 · Einstieg: kurzer Ausschnitt, riesiger Text

**Sprechtext**

Ich starte direkt mit dem Problem. Oben seht ihr einen kurzen Ausschnitt, 36 Buchstaben aus A, C, G und T. Er stammt irgendwo aus dem Text darunter. Die Frage ist nur: wo?

Von Hand findet man ihn kaum, und das hier ist nur ein winziges Stück. Der echte Text ist Milliarden Zeichen lang. Gesucht wird außerdem nicht ein Ausschnitt, sondern 7 Millionen. Und jeder darf bis zu vier Tippfehler enthalten.

Wie lange dauert so etwas? Ein gründliches klassisches Programm brauchte im Paper auf einem Rechenkern über 14 Stunden, und das nur für knapp 2 % des Textes. CloudBurst liefert dieselben Treffer in rund 8 Minuten.

Daraus ergibt sich die Leitfrage für heute: Wie wird die Suche über 100-mal schneller, ohne einen einzigen Treffer zu verlieren?

Übergang: Die Antwort hat zwei Teile, eine Suchidee und eine Verteilidee. Vorher der Überblick.

**Hintergrund**

- Echte Größen: Das menschliche Referenzgenom hat 2,87 Mrd. Basen (NCBI Build 36). Im Paper sind es 7,06 Mio. Reads à 36 Basen mit bis zu 4 Mismatches.
- Fachbegriffe kommen erst ab Folie 5: Ausschnitt = Read, Text = Referenzgenom, Tippfehler = Mismatch oder Indel.
- Gag, falls Zeit ist (geprüft): Der Ausschnitt steckt wirklich im Text, ab dem 476. Zeichen. In der Darstellung auf der Folie sind das die letzten elf Zeichen von Zeile 4 (ab Spalte 111, „GATTACAGGCT“), weiter geht es am Anfang von Zeile 5. Die Zeilenumbrüche hängen an der Schrift; auf dem Vortragsrechner einmal kurz ansehen.
- Zwei Unterschiede zum Text: Im Text steht nach GGC dreimal T, im Ausschnitt nur zweimal (dem Read fehlt eine Base, also ein Indel). Und Base 28 des Ausschnitts ist ein A, im Text steht dort ein G (ein Mismatch).
- Ehrlich, falls jemand genau hinsieht: Gemessen hat das Paper nur den Mismatch-Modus. Mit dem Indel auf der Folie würde dieser Ausschnitt dort nur im Indel-Modus gefunden (Folie 10 und 20).
- Was hinter „14 Stunden → 8 Minuten“ steckt (Paper, Abschnitt 4, Fig. 5): 7 Mio. Reads à 36 Basen gegen Chromosom 22 (49,7 Mio. Basen), bis zu 4 Mismatches. RMAP lief seriell auf 1 Kern, CloudBurst auf 96 gemieteten Kernen bei Amazon EC2. Wortlaut: „reduced the running time of the serial RMAP execution from >14 h to ∼8 min (>100× speedup)“.
- Ehrlich bleiben: Die 14 Stunden gelten für Chromosom 22, nicht für das ganze Genom (Folie 26 und 37).
- „Dieselben Treffer“: Ausdrücklich sagt das Paper die identischen Alignments für den Vergleich auf 24 Kernen (Abstract, Abschnitt 3). Für den Cloud-Lauf steht es nicht eigens da. Die Zahlen passen aber zusammen (eigene Rechnung): über 14 h geteilt durch 1.921 s auf dem lokalen Cluster ergibt rund 26×, der Wert aus Fig. 4 für Chr. 22 mit k = 4 und Filter-Job.
- Merkpunkt: Schneller wird man leicht, wenn man weniger gründlich sucht. Der Punkt ist, dass CloudBurst nichts verliert.
- Die Antwort auf die Leitfrage hat zwei Teile: eine Suchidee (Seed-and-Extend mit Schubfachprinzip) und eine Verteilidee (MapReduce).
- Größenvergleich, nur falls gefragt (eigener Überschlag): 2,87 Mrd. Zeichen bei 1.800 Zeichen pro Seite und 300 Seiten pro Buch sind rund 5.300 Bücher.

**Quellen**

Schatz (2009), Abschnitt 3 und 4, Fig. 5. Ausschnitt und Text sind erfundene Beispiele. Position des Ausschnitts, Bücher-Überschlag und 26×-Abgleich: eigene Rechnungen.

---

### Folie 3 · Agenda

**Sprechtext**

Der Vortrag hat fünf Teile.
Hintergrund: Was genau wird gesucht?
Idee: Wie sucht man, ohne etwas zu übersehen?
Umsetzung: Wie verteilt man das auf viele Rechner?
Ergebnisse: Wie schnell ist es wirklich?
Fazit: Was bleibt davon?

Übergang: Fangen wir vorne an: Woher kommen diese Ausschnitte überhaupt?

**Hintergrund**

- Nicht jede Station vorlesen, zwei Sätze genügen.
- Welche Folien wozu gehören: Hintergrund Folie 5 und 6, Idee Folie 8 bis 13 (Seed-and-Extend, Schubfachprinzip, Edit-Distanz, Zufallstreffer, Dilemma), Umsetzung Folie 15 bis 22 (MapReduce, Map, Shuffle, Reduce, Lastausgleich, Filter-Job), Ergebnisse Folie 24 bis 28, Fazit Folie 30.

**Quellen**

Aufbau nach den Seminar-Tipps (Motivation, Methode, Ergebnisse, Zusammenfassung) und den Abschnitten 1 bis 5 des Papers.

---

### Folie 4 · Hintergrund (Trenner)

**Sprechtext**

Erster Teil: Was genau wird gesucht, und woher kommen diese Ausschnitte?

---

### Folie 5 · Sequenzierer liefern Millionen kurzer DNA-Schnipsel

**Sprechtext**

Biologie brauchen wir nur so weit, wie es für die Aufgabe nötig ist. Ein Genom ist für uns ein Text aus den Buchstaben A, C, G und T. Das menschliche hat 2,87 Milliarden davon.

Ein Sequenzierer kann diesen Text nicht am Stück lesen. Er liefert zufällige kurze Stücke, die man Reads nennt. Ein Read ist 25 bis 250 Basen lang, im Paper genau 36. Ein einziger Lauf liefert mehrere Millionen davon, und niemand weiß, von welcher Stelle im Genom ein Read stammt.

Damit man die Reads einordnen kann, gibt es das Referenzgenom. Das ist eine bereits bekannte, vollständig zusammengesetzte Genomsequenz des Menschen. Sie stammt nicht von der untersuchten Person, sondern dient allen als gemeinsame Vorlage.

Die Tabelle rechts ist zum Nachlesen. Zwei Begriffe daraus kommen gleich wieder: SNP auf der nächsten Folie und Reverse Complement bei der Umsetzung.

Die Datenmenge wächst also schneller als ein einzelner Rechner, und das macht daraus ein Big-Data-Thema.

Übergang: Mit den Reads allein kann man aber nichts anfangen. Man muss erst herausfinden, wohin jeder gehört.

**Hintergrund**

- Kernaussage: Moderne Sequenzierer liefern Millionen kurzer Reads ohne Ortsangabe. Sensitives Mapping, also viele erlaubte Fehler und alle Treffer, dauert auf einem Rechner Stunden.
- Next-Generation Sequencing (NGS): Hochdurchsatz-Geräte von 454 Life Sciences, Illumina, Applied Biosystems und anderen sequenzieren ein Genom in Tagen statt Jahren, zu einem Bruchteil der früheren Kosten. Laut Paper schaffen sie in wenigen Tagen mehr DNA als ein Sanger-Gerät in einem Jahr (Shaffer 2007).
- Watson-Genom: 2008 mit 454-Technik in nur 2 Monaten sequenziert (Wheeler et al. 2008). Frühere Projekte brauchten mehrere Jahre und Hunderte Maschinen (Venter et al. 2001). Ausblick im Paper: eigenes Genom in wenigen Tagen, vielleicht für 1.000 $.
- Größenordnung: Für das Genom eines Menschen wurden 4,0 Mrd. Reads à 35 bp kartiert (Bentley et al. 2008), für das eines zweiten, asiatischen Individuums 3,3 Mrd. (Wang et al. 2008).
- Rohdaten: Das Zielgenom wird zufällig in Millionen bis Milliarden kurzer Fragmente zerlegt. Im Paper sind alle Reads 36 bp lang (Illumina/Solexa). Die Einheit bp heißt Basenpaar.
- Begriffe aus der Tabelle auf der Folie (mit Paper-Abschnitt): DNA, Base, bp (überall). Read (1, 3). Referenzgenom: Mensch, NCBI Build 36, 2,87 Gbp (1, 3). NGS, Illumina/Solexa (1, 3). SNP: eine Stelle, an der sich ein Genom in einer einzelnen Base von der Referenz unterscheidet (1). Reverse Complement (2.1): DNA hat zwei komplementäre Stränge (A–T, C–G). Ein Read kann von jedem stammen, deshalb wird er auch umgedreht und komplementiert gesucht. Wichtig ab Folie 17.

**Quellen**

Paper: Schatz (2009), Abschnitt 1. Darin zitiert: Bentley et al. (2008), Nature 456, 53–59; Wang et al. (2008), Nature 456, 60–65; Shaffer (2007), Nat. Biotechnol. 25, 149; Wheeler et al. (2008), Nature 452, 872–876; Venter et al. (2001), Science 291, 1304–1351.
Nicht aus dem Paper: Sequenziertechnik und Reads in Metzker (2010), Nature Reviews Genetics 11, 31–46. Referenzgenom: International Human Genome Sequencing Consortium (2001), Nature 409, 860–921.

---

### Folie 6 · Read-Mapping (NEU)

**Sprechtext**

Read-Mapping heißt: Für jeden Read die Stelle in der Referenz finden, an der er passt. Read und Position zusammen nennt man ein Alignment.

Oben seht ihr einen Ausschnitt der Referenz, darunter zwei Reads an ihrer Stelle. Read 1 passt bis auf eine Base: In der Referenz steht ein C, im Read ein G. Das ist ein Mismatch, eine Base ist falsch.

Bei Read 2 fehlt eine Base, das A aus der Referenz. Alles dahinter ist um eine Stelle verschoben. Fehlende oder zusätzliche Basen heißen Indels, kurz für Insertion und Deletion.

Warum muss man überhaupt Fehler zulassen? Erstens macht der Sequenzierer Lesefehler. Zweitens unterscheidet sich jeder Mensch an vielen Stellen von der Referenz, zum Beispiel in einzelnen Basen, den SNPs. Diese Unterschiede sind oft genau das, was man sucht.

Wie viele Unterschiede erlaubt sind, legt der Parameter k fest. Er begleitet uns durch den ganzen Vortrag: höchstens k Unterschiede pro Read.

Übergang: Den Read gegen jede der 2,87 Milliarden Positionen zu prüfen, dauert viel zu lange. Die Grundidee der schnellen Verfahren heißt Seed-and-Extend.

**Hintergrund**

- Kernaussage: Read-Mapping sucht für jeden Read die Stelle in der Referenz, an der er mit höchstens k Unterschieden passt.
- Die Beispiele auf der Folie (eigene Darstellung): Referenz ATGCTGACCTGGCATTCAGGATCA. Read 1 CTGACGTGGC passt ab der vierten Base, sechste Base G statt C. Read 2 ATTC–GGATC: dem Read fehlt das A von ATTCAGGATC.
- Anwendungen laut Paper: SNP-Suche, Genotypisierung, personalisierte Genomik.
- Übliche Werte laut Paper: Die Programme erlauben 1 bis 10 % der Read-Länge als Unterschiede. Bei 36 bp ist k = 4 also schon am oberen Rand.
- Technisch: Zählt man nur Mismatches, ist das die Hamming-Distanz, ein Vergleich Base für Base. Mit Indels ist es die Edit-Distanz, die braucht dynamische Programmierung (im Paper: Smith-Waterman, Laufzeit proportional zum Produkt der Längen). Dazu Folie 10.
- Achtung Begriff: Ob man von Insertion oder Deletion spricht, hängt davon ab, was man in was überführt. Auf Folie 10 und 11 heißt ein Schritt nach rechts „Insertion“ (man fügt in den Read die Referenzbase ein), Read 2 hier ist aus Sicht des Reads eine Deletion. Beides sind Indels; im Vortrag reicht „eine Base fehlt oder ist zu viel“.

**Quellen**

Schatz (2009), Abschnitt 1 und 1.2. Smith & Waterman (1981), J. Mol. Biol. 147, 195–197. Die Sequenzen auf der Folie sind ein eigenes Beispiel.
Nicht aus dem Paper: Hamming (1950), Bell System Technical Journal 29(2), 147–160. Levenshtein (1966), Soviet Physics Doklady 10(8), 707–710.

---

### Folie 7 · Idee (Trenner)

**Sprechtext**

Zweiter Teil: Wie sucht man schnell, ohne etwas zu übersehen?

---

### Folie 8 · Seed-and-Extend (NEU)

**Sprechtext**

Das ist unser Mini-Beispiel, es begleitet uns bis zur Umsetzung. Oben ein Stück Referenz mit 12 Basen, darunter ein Read mit 8 Basen. Erlaubt ist k = 1 Fehler.

Seed-and-Extend arbeitet in zwei Schritten. Schritt 1, der Seed: ein kurzes Stück des Reads, das exakt passen muss. Hier sind es die ersten vier Basen, GACC. Sie stehen exakt in der Referenz, ab Position 2. Exakt suchen ist billig, eine Hashtabelle liefert alle Fundstellen sofort.

Schritt 2, Extend: Nur an dieser Stelle legt man den ganzen Read an und zählt die Fehler. Das T passt noch, dann steht im Read ein A, in der Referenz ein G. Danach passen G und C. Das ist ein Fehler, und eins ist kleiner gleich k. Also ein Treffer an Position 2.

Der Gewinn steht oben auf der Folie: Teuer ist nur der genaue Vergleich, und Stellen ohne passenden Seed werden nie angesehen.

Bleibt eine Frage: Was, wenn der Fehler genau im Seed liegt? Dann würden wir den Treffer verpassen.

Übergang: Dagegen hilft ein einfaches Zählargument.

**Hintergrund**

- Kernaussage: Erst ein kurzes Stück exakt suchen (billig), dann nur an den Fundstellen genau vergleichen (teuer).
- Mini-Beispiel (eigene Darstellung nach dem Vortragsplan): Referenz CTGACCTGGCAT (Positionen 0 bis 11), Read GACCTAGC. Grüner Kasten = Seed GACC (Positionen 2 bis 5), oranger Kasten = Extend TAGC gegen TGGC (Positionen 6 bis 9), Mismatch an Position 7 (Read A, Referenz G).
- Laut Paper sind Regionen ohne Seed garantiert frei von guten Alignments („guaranteed to not contain any high-quality alignments“, sinngemäß, Abschnitt 1.2).
- Alltagsbild: Man liest nicht jedes Buch der Bibliothek, sondern schaut im Stichwortregister nach und liest nur die genannten Seiten.
- Einordnung: BLAST, SOAP, MAQ, RMAP und ZOOM arbeiten alle nach diesem Prinzip. Sie unterscheiden sich darin, wie sie Seeds wählen und verlängern. Varianten nur auf Nachfrage: Folie 35 (Hashtabelle über die Referenz bei BLAST oder über die Reads bei RMAP, Spaced Seeds, Suffixbäume, BWT-Index).

**Quellen**

Schatz (2009), Abschnitt 1.2. Altschul et al. (1990), J. Mol. Biol. 215, 403–410 (BLAST). Mini-Beispiel: eigene Darstellung.
Nicht aus dem Paper: Überblick über Seed-and-Extend-Aligner in Li & Homer (2010), Briefings in Bioinformatics 11(5), 473–483.

---

### Folie 9 · k Fehler treffen höchstens k von k + 1 Blöcken

**Sprechtext**

Hier sind wieder die 36 Basen vom Anfang, erlaubt sind k = 4 Fehler. Wir teilen den Read in k + 1, also fünf Blöcke à sieben Basen.

Auf der Folie seht ihr den ungünstigsten Fall: Jeder der vier Fehler trifft einen anderen Block. Trotzdem bleibt ein Block übrig, der exakt passt, hier Block 3. Vier Fehler können eben höchstens vier Blöcke treffen. Dieser fehlerfreie Block ist unser Seed.

Wer alle k + 1 Blöcke exakt sucht, übersieht deshalb keinen Treffer mit bis zu k Fehlern. Die Seed-Länge ergibt sich direkt daraus: Read-Länge geteilt durch k + 1, abgerundet. Bei 36 Basen und k = 4 sind das sieben. Es gibt also immer mindestens einen Seed der Länge 7 ohne Fehler.

Das meint „highly sensitive“ im Titel: Die Suche ist eine Garantie und keine Heuristik.

Übergang: Der Seed sagt uns, wo wir genauer hinschauen müssen. Bleibt Schritt 2: Wie prüft man einen Kandidaten genau, auch wenn Basen fehlen oder dazukommen?

**Hintergrund**

- Kernaussage: Bei höchstens k Fehlern bleibt von k + 1 Blöcken immer mindestens einer fehlerfrei. Dieser Block ist der Seed, also geht kein Treffer verloren.
- Vorschlag für „Kompakter formulieren“ auf der Folie: Statt der zwei Sätze unten nur einer: „k Fehler treffen höchstens k Blöcke: Ein Block der Länge ⌊m/(k+1)⌋ = 7 bleibt immer exakt.“ Den Merksatz (unten) sagst du mündlich.
- Bild: Dasselbe Schubfachprinzip wie bei Tauben und Schlägen, nur umgekehrt. 4 Fehler verteilen sich auf höchstens 4 Blöcke, bei 5 Blöcken bleibt einer sauber.
- Formel: s = ⌊m/(k+1)⌋. Die Klammern ⌊ ⌋ heißen Floor-Funktion: auf die nächste ganze Zahl abrunden. 36/5 = 7,2, also s = 7.
- Die 36. Base gehört zu keinem Block. Die Garantie bleibt trotzdem: Fünf Blöcke decken 35 Basen ab, und vier Fehler treffen höchstens vier davon. Fällt ein Fehler auf Base 36, bleiben sogar zwei Blöcke exakt.
- Beispiel aus dem Paper (geprüft): Ein 30-bp-Read mit einem Unterschied enthält immer 15 aufeinanderfolgende, exakt passende Basen.
- Allgemein: Ein End-to-End-Alignment eines m-bp-Reads mit höchstens k Unterschieden enthält mindestens m/(k+1) aufeinanderfolgende exakte Basen (Baeza-Yates et al. 1992). Ähnliche Argumente gibt es für Spaced Seeds (Lin et al. 2008).
- Wie wird der Seed gefunden? Durch exaktes Nachschlagen jedes Blocks. RMAP legt die k + 1 Blöcke der Reads in eine Hashtabelle im Hauptspeicher und läuft dann einmal über die Referenz. BLAST macht es umgekehrt und indiziert die Referenz. Bei CloudBurst übernimmt der Shuffle diese Rolle: Die Blöcke der Reads und alle Fenster der Referenz werden nach Seed gruppiert (Folie 16 und 19).
- Gilt das auch mit Indels? Ja (geprüft). Das Paper spricht allgemein von „differences“ und zitiert Baeza-Yates et al. (1992). Beweisidee: Jede Operation, also Ersetzung, Einfügung oder Löschung, trifft höchstens einen Block. Liegt eine Einfügung genau auf einer Blockgrenze, rechnet man sie einem der beiden Blöcke zu. Mit Indels liegt der exakte Block nur verschoben in der Referenz, um höchstens k Positionen.
- Indel-Beispiel (eigene Darstellung, alte Backup-Folie): Read GACC CTGG CATG mit m = 12, k = 2, s = 4. Im 1. Block fehlt dem Read ein T der Referenz (Position 4). Im 3. Block steht T statt A (Position 13). Block 2 (CTGG) ist exakt und steht in der Referenz an Position 7, im Read an Offset 4. Geschätzter Start: 7 − 4 = 3. Echter Start: 2. Das ist kein Problem: Die Referenz liefert jedes Fenster, also wird der Block an seiner echten Stelle gefunden. Die Verschiebung um bis zu k fängt im Extend das Band aus 2k + 1 Diagonalen ab. Deshalb sind die Flanken m − s + k lang (Folie 18). Die Seed-Länge bleibt gleich.
- Merksatz 1 (langsam vorlesen, kommt im Fazit wieder): „Wer alle k + 1 Blöcke exakt sucht, übersieht keinen Treffer mit bis zu k Fehlern.“

**Quellen**

Paper: Schatz (2009), Abschnitt 1.2 und 2.1. Baeza-Yates et al. (1992), CPM 1992, 185–192. Gusfield (1997), Algorithms on Strings, Trees, and Sequences. Lin et al. (2008), Bioinformatics 24, 2431–2437.
Nicht aus dem Paper: Navarro (2001), ACM Computing Surveys 33(1), 31–88 (Zerlegung in k + 1 Stücke mit Beweis). Baeza-Yates & Perleberg (1996), Information Processing Letters 59(1), 21–27 (Zeitschriftenfassung). Wu & Manber (1992), CACM 35(10), 83–91. Indel-Beispiel: eigene Darstellung.

---

### Folie 10 · Extend: Edit-Distanz und Landau-Vishkin (NEU)

**Sprechtext**

Der Seed liefert Kandidaten, Extend muss jeden genau prüfen. Wie teuer ist so eine Prüfung?

Ohne Indels ist es einfach: Read und Referenz liegen fest übereinander, man zählt die ungleichen Stellen. Das kostet O(m), das steht unten auf der Folie.

Mit Indels verschiebt sich alles hinter der Lücke. Dann braucht man die Edit-Distanz: die kleinste Zahl an Ersetzungen, Einfügungen und Löschungen, die Read und Referenz ineinander überführen.

Im Beispiel ist der Read GACTGGC, die Referenz GACCTGGC. Dem Read fehlt ein C. Ein fester Vergleich Base für Base würde hinter der Lücke mehrere Fehler zählen, die Edit-Distanz ist 1.

Berechnet wird sie mit dynamischer Programmierung. Jedes Feld der Tabelle ist die Edit-Distanz der ersten i Basen des Reads und der ersten j Basen der Referenz. Es ergibt sich aus drei Nachbarn: diagonal bei Match oder Mismatch, von oben bei einer Deletion, von links bei einer Insertion. Unten rechts steht das Ergebnis, hier 1. Das kostet m mal n Felder.

Landau-Vishkin spart sich fast die ganze Tabelle, in zwei Schritten. Erstens: Mit höchstens k Fehlern kann der Weg die Hauptdiagonale um höchstens k Diagonalen verlassen, es zählen also nur 2k + 1 Diagonalen, hier drei. Zweitens: Auf jeder Diagonale merkt man sich pro Fehlerzahl nur, wie weit man kommt. Über gleiche Basen rutscht man ohne Kosten. Das ergibt O(k · m).

Übergang: Wie die Tabelle Feld für Feld entsteht, zeige ich an ein paar Beispielen.

**Hintergrund**

- Vorschlag für die Landau-Vishkin-Box (statt „Hier nochmal mehr klarstellen …“):
  1. Mit höchstens k Fehlern verlässt der Weg die Hauptdiagonale um höchstens k: Es genügen 2k + 1 Diagonalen (hier k = 1, also 3).
  2. Pro Diagonale und Fehlerzahl nur die weiteste erreichbare Zeile merken, gleiche Basen kostenlos überspringen: O(k · m) statt O(m · n).
- Rekurrenz auf der Folie: D[i,j] = min(D[i−1,j−1] bei Match, D[i−1,j−1] + 1 bei Mismatch, D[i−1,j] + 1 Deletion, D[i,j−1] + 1 Insertion). Startwerte D[i,0] = i und D[0,j] = j. Pfeil nach rechts = Insertion, Pfeil nach unten = Deletion. Die Namen beschreiben, was man am Read tun muss, um die Referenz zu erhalten.
- Die Tabelle auf der Folie ist nachgerechnet und stimmt (Zeilen G A C T G G C, Spalten G A C C T G G C, unten rechts 1). Grün ist das Band aus drei Diagonalen für k = 1, dunkelgrün der beste Weg: G, A, C passen, dann ein Schritt nach rechts (das C der Referenz fehlt dem Read), danach passen T, G, G, C.
- Wie Landau-Vishkin auf diesem Beispiel zählt (eigene Rechnung, nur auf Nachfrage): L[d, e] ist die weiteste Zeile auf Diagonale d (Spalte minus Zeile) mit e Fehlern. Runde 0: auf der Hauptdiagonale passen G, A, C, dann steht T gegen C, also L[0,0] = 3. Runde 1: drei Züge mit je einem Fehler, Ersetzen bleibt auf der Diagonale, eine Lücke wechselt zur Nachbardiagonale, danach wieder rutschen. Formel: L[d, e] = max(L[d, e−1] + 1, L[d−1, e−1], L[d+1, e−1] + 1), dann rutschen. Auf Diagonale 0 und −1 geht es nach dem Fehler nicht weit (L = 4), auf Diagonale +1 passen T, G, G und C: L[+1,1] = 7, das Ende des Reads. Edit-Distanz 1. Berechnet wurden vier Werte statt 72 Tabellenfelder.
- Woher O(k · m): k + 1 Runden mal höchstens 2k + 1 Diagonalen sind O(k²) Werte. Das Rutschen kostet pro Diagonale insgesamt höchstens m Vergleiche, weil es nur vorwärts geht. Zusammen O(k · m).
- Im Original beantworten Landau und Vishkin das Rutschen mit einem Suffixbaum in konstanter Zeit. Für kurze Reads genügt der direkte Vergleich. Dieselbe Diagonal-Idee steckt in Ukkonen (1985) und im diff-Algorithmus von Myers (1986).
- Ist nach Runde k das Ende des Reads nicht erreicht, gibt es kein Alignment mit höchstens k Fehlern, und der Kandidat wird verworfen.
- Aus dem Paper: Mismatches zählt CloudBurst per Vergleich der Flanken, Indels mit einer Variante von Landau-Vishkin in O(km). Smith-Waterman nennt das Paper für Alignments mit Lücken, mit Laufzeit proportional zum Produkt der Längen.
- Wenn die Zeit knapp wird: Die Rekurrenz nur zeigen, nicht vorlesen. Wichtig sind zwei Sätze: „Edit-Distanz per DP“ und „nur das Band zählt“.

**Quellen**

Schatz (2009), Abschnitt 1.2 (Mismatches per Scan, Edit-Distanz per Smith-Waterman) und Abschnitt 2 (Variante von Landau-Vishkin, O(km)).
Nicht aus dem Paper: Levenshtein (1966), Soviet Physics Doklady 10(8), 707–710. Wagner & Fischer (1974), Journal of the ACM 21(1), 168–173. Ukkonen (1985), Information and Control 64, 100–118. Landau & Vishkin (1986), STOC 1986, 220–230. Landau & Vishkin (1989), Journal of Algorithms 10(2), 157–169. Myers (1986), Algorithmica 1, 251–266. Gusfield (1997), Kapitel 11 und Abschnitt 12.2. Beispiel und Rechnung: eigene Darstellung.

---

### Folie 11 · Extend: So entsteht ein Feld der Tabelle (NEU)

**Sprechtext**

Dieselbe Tabelle, jetzt mit vier Feldern zum Nachrechnen. Jedes Feld nimmt das Minimum aus drei Nachbarn.

Erstes Beispiel, ein Match: Feld D[3,3]. C trifft auf C, also diagonal ohne Kosten, 0 plus 0 gleich 0. Von oben oder links wäre es teurer, 2.

Zweites Beispiel, ein Mismatch: Feld D[4,4]. T trifft auf C, diagonal kostet das einen Fehler, 0 plus 1 gleich 1. Die Lücken wären teurer, 2.

Drittes Beispiel, eine Insertion: Feld D[2,3]. Hier ist der Weg von links am billigsten, 0 plus 1 gleich 1. Das Feld von oben liegt schon außerhalb des grünen Bandes und wird gar nicht gerechnet.

Viertes Beispiel, eine Deletion: Feld D[2,1]. Hier kommt das Minimum von oben, wieder 1. Das Feld links davon liegt außerhalb des Bandes.

Der dunkelgrüne Weg ist das beste Alignment. Er endet unten rechts mit 1. Eins ist kleiner gleich k, also ist das ein gültiger Treffer.

Übergang: Eine einzelne Prüfung ist also billig. Teuer wird es erst durch die Menge der Kandidaten, und die hängt stark von k ab.

**Hintergrund**

- Die vier Beispiele auf der Folie (nachgerechnet, alle korrekt):
  - D[3,3] = 0 = min(D[2,2] + 0 = 0 wegen C = C, D[2,3] + 1 = 2, D[3,2] + 1 = 2).
  - D[4,4] = 1 = min(D[3,3] + 1 = 1 wegen T ≠ C, D[3,4] + 1 = 2, D[4,3] + 1 = 2).
  - D[2,3] = 1 = min(D[1,2] + 1 = 2 wegen A ≠ C, D[1,3] liegt außerhalb des Bandes, D[2,2] + 1 = 1 Insertion).
  - D[2,1] = 1 = min(D[1,0] + 1 = 2 wegen A ≠ G, D[1,1] + 1 = 1 Deletion, D[2,0] liegt außerhalb).
  - Achtung: Das dritte und vierte Beispiel sind auf der Folie mit „Beispiel Mismatch“ überschrieben. Richtig wäre „Beispiel Insertion“ und „Beispiel Deletion“, weil das Minimum aus der Lücke kommt.
- Was die Hinweise auf der Folie meinen: Dunkelgrün ist der beste Weg, er endet unten rechts mit 1, und 1 ≤ k. Links in der Tabelle sollen die Felder der vier Beispiele markiert werden, am besten nacheinander per Animation.
- „Außerhalb“ heißt: Für k = 1 rechnet man nur die Diagonalen −1, 0 und +1. D[1,3] liegt auf Diagonale +2, D[2,0] auf Diagonale −2.
- Rückweg (Traceback): Von unten rechts jeweils zu dem Nachbarn zurück, der das Minimum geliefert hat. Das ergibt das Alignment.
- Aufwand der vollen Tabelle: Jedes Feld kostet konstante Zeit, also O(m · n). Speicher O(m · n) mit Rückweg, O(min(m, n)), wenn nur die Distanz gebraucht wird.
- Varianten desselben Schemas: Needleman-Wunsch (global, beide Strings ganz), Smith-Waterman (lokal, bester Teilbereich, mit Scores statt Kosten), Sellers (Muster ganz, Text frei: erste Zeile mit 0 belegen). Für Read-Mapping braucht man die dritte Form: Der Read muss ganz passen, die Stelle in der Referenz ist frei. Die Tabelle auf der Folie ist der Einfachheit halber global gerechnet.
- Warum nicht direkt aufs Genom anwenden: O(m · L) pro Read, bei 36 Basen und 2,87 Mrd. Basen rund 10^11 Felder pro Read. Deshalb erst Seeds, dann DP nur an den Kandidaten.

**Quellen**

Nicht aus dem Paper (dort nur der Verweis auf Smith-Waterman und Gusfield): Wagner & Fischer (1974), Journal of the ACM 21(1), 168–173. Needleman & Wunsch (1970), J. Mol. Biol. 48, 443–453. Smith & Waterman (1981), J. Mol. Biol. 147, 195–197. Sellers (1980), Journal of Algorithms 1(4), 359–373. Gusfield (1997), Kapitel 11. Navarro (2001), ACM Computing Surveys 33(1), 31–88. Beispiel: eigene Darstellung.

---

### Folie 12 · Kurze Seeds passen oft zufällig (NEU)

**Sprechtext**

Zurück zum Schubfachprinzip. Mit jedem zusätzlichen erlaubten Fehler gibt es einen Block mehr, und die Seeds werden kürzer. Das hat einen Preis.

Ein zufälliger Seed der Länge s kommt in einem Text der Länge L im Mittel L durch 4 hoch s Mal vor. Die Formel steht so im Paper.

Bei k = 1 ist der Seed 18 Basen lang, er trifft im ganzen Genom im Mittel 0,04-mal zufällig. Ein Fund ist also fast sicher ein echter Kandidat.

Bei k = 4 ist der Seed nur 7 Basen lang. Davon gibt es nur gut 16.000 verschiedene, und jeder kommt im Genom rund 175.000-mal vor.

Jeder dieser Zufallstreffer muss genau geprüft werden, und fast alle sind Nieten. Jeder weitere erlaubte Fehler vervielfacht diese Arbeit.

Übergang: Wie gehen die vorhandenen Werkzeuge mit dieser Prüfarbeit um? Sie stehen vor einem Dilemma.

**Hintergrund**

- Kernaussage: Mehr erlaubte Fehler bedeuten kürzere Seeds, und kurze Seeds kommen rein zufällig sehr oft vor. Die Prüfarbeit explodiert, deshalb braucht man Parallelität.
- Formel aus dem Paper (Abschnitt 3): (L − s + 1)/4^s. Mit L = 2,87 Mrd.: s = 18 → 0,04; s = 12 → 171; s = 9 → rund 11.000; s = 7 → rund 175.000 (geprüft).
- Von k = 1 auf k = 4 steigt die Zahl der Kandidaten pro Seed um mehr als das Vier-Millionen-Fache. Dazu kommt, dass jeder Read mehr Seeds liefert (k + 1 Stück, mit Gegenstrang doppelt so viele).
- Zu den Zahlen: 0,04 steht so im Paper. Für das 7-mer nennt das Paper „> 17 500“. Nach seiner eigenen Formel sind es rund 175.000 (2,87 Mrd. / 16.384), vermutlich fehlt im Paper eine Null. Die Werte für Chromosom 1 (> 15.000) und Chromosom 22 (> 3.000) im Paper passen zur Formel. 171 und 11.000 sind eigene Rechnungen mit derselben Formel.
- Kandidaten im ganzen Genom (eigener Überschlag, frühere Backup-Folie): Jeder Read liefert 2 · (k + 1) Seeds, jeder trifft L/4^s Stellen. Bei 7,06 Mio. Reads: k = 1 rund 1,2 Mio. Paare, k = 2 rund 7,2 Mrd., k = 3 rund 620 Mrd., k = 4 rund 12 Billionen. Zwei Effekte wirken zusammen: Kürzere Seeds treffen exponentiell öfter, und jeder Read liefert mehr Seeds.
- Echte Genome sind noch ungünstiger als der Zufallstext: Wiederholungen liefern schon bei k = 0 insgesamt 771 Mio. perfekte Treffer, gut 100 pro Read (Paper, Abschnitt 3). Passt dazu: Der Lauf mit k = 4 auf dem ganzen Genom brach nach rund 25 Mrd. gemeldeten Alignments ab (Folie 25).
- Das führt zum Dilemma: Wer die Garantie behalten will, kann diese Arbeit nicht wegoptimieren. Man kann sie weglassen und Treffer verlieren, oder man verteilt sie.

**Quellen**

Schatz (2009), Abschnitt 1.2 und 3 (Formel und Zahlenbeispiele). Werte für k = 2 und k = 3 und die Kandidatenzahlen: eigene Rechnungen.

---

### Folie 13 · Das Dilemma: schnell oder gründlich (NEU)

**Sprechtext**

Die Kette oben fasst die letzten Folien zusammen: Mehr erlaubte Fehler bedeuten kürzere Seeds, kürzere Seeds bringen exponentiell mehr Zufallstreffer, und die Prüfarbeit explodiert.

Die vorhandenen Werkzeuge müssen sich deshalb entscheiden: schnell, aber nicht so genau, oder gründlich, aber langsam.

Die schnellen Werkzeuge wie Bowtie oder BWA sparen sich die Prüfarbeit. Im Standardmodus erlauben sie höchstens zwei Unterschiede am Anfang des Reads und melden pro Read einen zufällig gewählten Treffer. Das reicht oft, aber nicht immer: Schon eine einzelne abweichende Base kann biologisch wichtig sein.

Das gründliche Gegenstück ist RMAP. Es erlaubt beliebig viele Fehler und prüft jeden Kandidaten, aber auf einem einzigen Kern. Für unsere 7 Millionen Reads gegen Chromosom 22 mit vier Fehlern braucht es über 14 Stunden.

Genau hier setzt CloudBurst an: dieselbe gründliche Suche wie RMAP, verteilt auf viele Rechner. Gleiche Treffer wie RMAP, nur läuft die Prüfarbeit mit Hadoop parallel.

Übergang: Um die Prüfarbeit zu verteilen, braucht CloudBurst eine Maschine dafür. Das ist MapReduce.

**Hintergrund**

- Antwort auf den Folientitel „Dilemma??“: Ja, das Paper beschreibt genau diesen Zielkonflikt (Abschnitt 1 und 1.2). Titelvorschlag: „Das Dilemma: schnell oder gründlich“ oder „Wer mehr Fehler erlaubt, wartet deutlich länger“.
- Sensitivität heißt: Wie viele der echten Treffer findet das Programm? Sie steigt mit der Zahl der erlaubten Fehler und damit, ob alle Treffer gemeldet werden oder nur einer.
- BWT-Aligner (Bowtie, BWA, SOAP2) laut Paper: höchstens zwei Unterschiede am Read-Anfang, ein zufällig gewählter Treffer pro Read. In empfindlicheren Einstellungen werden sie deutlich langsamer. Wie BWT funktioniert: Folie 35.
- Warum zwei Fehler nicht reichen: Smith et al. (2008) zeigen, dass man für längere Reads mehr als zwei Mismatches zulassen muss, um korrekt zu kartieren.
- RMAP: Smith et al. (2008). CloudBurst übernimmt seinen Algorithmus. Mit Filter-Job ist die Ausgabe identisch zu RMAPM (RMAP mit Mismatch-Scores), CloudBurst kann RMAP also in einer Pipeline ersetzen (Folie 22).
- Nur auf Nachfrage: RMAPQ, MAQ, ZOOM und Bowtie nutzen die Qualitätswerte des Sequenzierers und sind am fehleranfälligen 3'-Ende der Reads nachsichtiger. CloudBurst tut das nicht.

**Quellen**

Schatz (2009), Abschnitt 1 und 1.2 (Werkzeuge), Abschnitt 4 (RMAP über 14 Stunden). Smith et al. (2008), BMC Bioinformatics 9, 128 (RMAP). Langmead et al. (2009), Genome Biology 10, R25 (Bowtie).
BWA, im Paper nur als Link genannt: Li & Durbin (2009), Bioinformatics 25(14), 1754–1760.

---

### Folie 14 · Umsetzung (Trenner)

**Sprechtext**

Dritter Teil: Wie verteilt man diese Arbeit auf viele Rechner? Dafür zuerst eine kurze Wiederholung von MapReduce.

---

### Folie 15 · MapReduce Recap (NEU)

**Sprechtext**

Das Beispiel stammt aus dem Paper: zählen, wie oft jedes Teilstück fester Länge vorkommt, hier mit Länge 2.

Map: Jeder Mapper bekommt ein Stück der Eingabe, hier ATGA und TGAA, und gibt für jedes Teilstück das Paar aus Teilstück und 1 aus. Die Mapper wissen nichts voneinander und laufen parallel.

Shuffle: Das Framework sammelt alle Werte zum selben Schlüssel in einer Liste. GA kommt von beiden Mappern, also steht dort eins, eins. Das Paper nennt den Shuffle eine große verteilte Hashtabelle. Diesen Satz merken, er ist gleich der Schlüssel zu CloudBurst.

Reduce: Pro Schlüssel wird die Funktion einmal aufgerufen, hier addiert sie die Einsen. Heraus kommt AA 1, AT 1, GA 2, TG 2.

Der Entwickler schreibt nur map und reduce. Verteilen, Kommunikation und den Neustart ausgefallener Aufgaben erledigt das Framework, bei uns Hadoop.

Eine Optimierung gibt es noch, den Combiner: ein kleiner Reduce-Schritt direkt nach dem Map auf demselben Rechner. Er bildet Teilsummen, bevor etwas übers Netz geht. CloudBurst nutzt ihn später im Filter-Job.

Übergang: Jetzt haben wir beide Zutaten, eine Suchidee mit Garantie und eine Maschine zum Verteilen. CloudBurst steckt sie zusammen.

**Hintergrund**

- Kernaussage: Map erzeugt Schlüssel-Wert-Paare, der Shuffle bringt gleiche Schlüssel zusammen, Reduce verarbeitet jede Gruppe.
- Hinweis von der Folie „Animation einbauen“: Phase für Phase einblenden und zu jeder Phase einen Satz sagen (so ist der Sprechtext aufgebaut).
- MapReduce stammt von Google (Dean & Ghemawat). Hadoop ist die Open-Source-Umsetzung in Java, HDFS das zugehörige Dateisystem (Folie 33).
- Zwei Punkte für später: Jeder Reducer bekommt etwa 1/N des Schlüsselraums. Und die Gesamtzeit hängt am langsamsten Reducer (wichtig auf Folie 21 und 28).
- Combiner (Paper, Abschnitt 1.1): Im Zählbeispiel gibt er eine Teilsumme aus, und der Reducer summiert die Teilsummen. Er sieht nur die Werte seines Mappers. Laut Paper ist er deshalb nicht in jeder Anwendung möglich. Details: Folie 34.
- Die Reduce-Funktion muss laut Paper kommutativ sein, weil die Reihenfolge der Werte in der Liste nicht feststeht.
- Amdahls Gesetz, falls schon hier gefragt: 10 % serieller Anteil begrenzen den Speedup auf 10× (Folie 28).
- Größenordnung laut Paper: Hadoop-Cluster mit über 10.000 Knoten, 1 TB sortiert in 209 s auf 910 Rechnern.

**Quellen**

Schatz (2009), Abschnitt 1.1 und Fig. 1. Dean & Ghemawat (2008), Commun. ACM 51(1), 107–113. Ghemawat et al. (2003), The Google File System, SOSP 2003.
Nicht aus dem Paper: Bedingung für Combiner (assoziativ und kommutativ) nach Dean & Ghemawat (2004), OSDI 2004, 137–150, Abschnitt 4.3.

---

### Folie 16 · CloudBurst: Seed-and-Extend mit MapReduce

**Sprechtext**

Das ist die zentrale Idee des Papers, und sie ist kurz: Die drei Schritte von Seed-and-Extend passen eins zu eins auf die drei Phasen von MapReduce.

Seeds ausschneiden ist ein Map, und der Seed wird zum Schlüssel. Gleiche Seeds zusammenbringen macht der Shuffle von selbst. Verlängern und Fehler zählen ist ein Reduce.

Hinein gehen Reads und Referenz, heraus kommen alle Alignments mit höchstens k Fehlern, mit Mismatches oder auch mit Indels. Und es sind wirklich alle, das garantiert das Schubfachprinzip. Das meint „hochsensitiv“.

Bei RMAP liegt die Hashtabelle im Hauptspeicher eines einzigen Rechners. Bei CloudBurst ist der Shuffle die Hashtabelle, verteilt über den ganzen Cluster. Weil jeder Seed unabhängig von allen anderen bearbeitet wird, lässt sich die Arbeit gut verteilen.

Übergang: Die drei Phasen gehen wir jetzt am Mini-Beispiel durch. Zuerst Map.

**Hintergrund**

- Was CloudBurst sensitiv macht (Sensitivität = Anteil der echten Treffer, die gefunden werden): Das Schubfachprinzip lässt keinen Treffer aus, k ist frei wählbar, und es werden alle Alignments gemeldet, nicht nur eines.
- Was ein Alignment ist: Zwei Sequenzen werden so untereinander geschrieben, dass zusammengehörige Basen in derselben Spalte stehen. Dafür darf man Lücken (-) einfügen. Jede Spalte ist dann ein Match (gleiche Base), ein Mismatch (Ersetzung) oder eine Lücke (Insertion oder Deletion). Die Zahl der Mismatches und Lücken sagt, wie gut die Sequenzen zusammenpassen. Das Alignment mit den wenigsten Fehlern liefert die Edit-Distanz.
- Drei Arten von Alignments, je nachdem, welche Teile aufgehen müssen:
  - Global: Beide Sequenzen werden ganz ausgerichtet (Needleman & Wunsch 1970). Sinnvoll, wenn beide etwa gleich lang sind.
  - Lokal: Nur das am besten passende Teilstück zählt, die Enden dürfen wegfallen (Smith & Waterman 1981). Bei Reads könnte man so schlecht passende Enden abschneiden.
  - End-to-End (semi-global): Der Read muss von der ersten bis zur letzten Base aufgehen, keine Base darf wegfallen, jede Abweichung zählt. In der Referenz wird nur der passende Ausschnitt genutzt, Anfang und Ende sind frei.
- CloudBurst sucht End-to-End-Alignments. Das Paper meldet einen Treffer nur bei einem „end-to-end alignment with at most k mismatches or k differences“ (Abschnitt 2.3). Im Mini-Beispiel muss Read 1 mit allen 8 Basen passen. Er hat 1 Fehler ≤ k = 1, also ein Treffer. Das A an Position 10 der Referenz bleibt ungenutzt: Fertig ist man, wenn das Ende des Reads erreicht ist, nicht das Ende der Referenzflanke (Folie 20). Nur so ist die Fehlerzahl k sauber definiert, ein lokales Verfahren könnte Fehler einfach abschneiden und so weniger zählen.
- Was das Paper über CloudBurst sagt (Abstract und Abschnitt 5): hochsensitiver, paralleler Seed-and-Extend-Aligner für Single-End-NGS-Daten, optimiert für das menschliche und andere Referenzgenome. Gedacht für SNP-Suche, Genotypisierung und personalisierte Genomik. Nach dem Vorbild von RMAP. Gibt alle Alignments bis zu einer frei gewählten Zahl von Unterschieden aus, mit Mismatches und Indels. Optional nur das eindeutig beste, dann identisch zu RMAPM, sodass CloudBurst RMAP in einer Pipeline ersetzen kann, ohne die Ergebnisse zu ändern. Diese Sensitivität wäre seriell unverhältnismäßig teuer, deshalb Hadoop. Skaliert linear mit der Zahl der Reads und fast linear mit der Clustergröße, auch auf großen externen Clouds.
- Datenbanksicht: ein verteilter Hash-Join zwischen Reads und Referenz über die Spalte „Seed“ (meine Einordnung).
- Jeder Reducer bekommt etwa 1/N der 4^s möglichen Seeds (Paper, Abschnitt 2.1).
- Vorbereitung: Reads und Referenz kommen als Multi-FASTA-Dateien. Sie werden in binäre Hadoop-SequenceFiles umgewandelt und ins HDFS kopiert. Die Referenz wird in Stücke von 65 kb mit 1 kb Überlappung geteilt, für Reads über 1 kb lässt sich die Überlappung vergrößern (Abschnitt 2, geprüft).
- Laut Diskussion des Papers könnte jeder hashbasierte Seed-and-Extend-Aligner so umgesetzt werden (BLAST, SOAP, MAQ, ZOOM). Es genügt ein einziger Durchlauf über Referenz und Reads. Auch BWT-Aligner ohne Hashtabelle könnten Hadoop und HDFS nutzen.
- Einordnung: eine der frühen Hadoop-Anwendungen in der Bioinformatik (meine Einordnung).
- Merksatz 2 (optional vorlesen): „Der Seed ist der Schlüssel: Der Shuffle bringt zusammen, was zusammenpassen könnte.“

**Quellen**

Paper: Schatz (2009), Abstract, Abschnitt 2, Fig. 2, 2.1, 2.3 und 5.
Nicht aus dem Paper: Needleman & Wunsch (1970), J. Mol. Biol. 48, 443–453. Smith & Waterman (1981), J. Mol. Biol. 147, 195–197. Hash-Join vergleiche Repartition Join in Blanas et al. (2010), SIGMOD 2010, 975–986. Taylor (2010), BMC Bioinformatics 11(Suppl 12), S1.

---

### Folie 17 · Map: Referenz liefert jedes Fenster, ein Read nur k + 1 Blöcke

**Sprechtext**

Im Map schneidet CloudBurst die Seeds aus, aber auf beiden Seiten unterschiedlich.

Im Mini-Beispiel ist der Read 8 Basen lang und k = 1, also ist der Seed 4 Basen lang. Aus der Referenz nimmt der Mapper jedes Fenster der Länge 4: Das Fenster gleitet Base für Base über die Sequenz, aus 12 Basen werden 9 Schlüssel, jeweils mit ihrem Offset. Aus jedem Read nimmt er dagegen nur die k + 1 Blöcke, hier zwei. Read 1 liefert GACC und TAGC, Read 2 liefert GTCC und TGGC.

Warum dieser Unterschied? Das Schubfachprinzip sagt nur, dass einer der Blöcke des Reads exakt passt. Wo er im Genom liegt, ist offen, deshalb braucht man dort jede Position. Beim Read genügen die Blöcke, und das hält die Zahl der Paare klein.

GACC und TGGC kommen auf beiden Seiten vor. Das sind die Blöcke ohne Fehler. TAGC und GTCC enthalten den Fehler und finden keinen Partner.

Zusätzlich wird jeder Read auch als Reverse Complement zerlegt, weil er von beiden DNA-Strängen stammen kann.

Übergang: Was genau steckt in so einem Paar? Das zeigt die nächste Folie.

**Hintergrund**

- Kernaussage: Aus der Referenz wird jede Position ausgeschnitten, aus jedem Read nur die k + 1 nicht überlappenden Blöcke.
- Seed-Länge wie beim Schubfachprinzip: s = ⌊m/(k+1)⌋ = ⌊8/2⌋ = 4.
- Die neun Referenz-Schlüssel: CTGA, TGAC, GACC, ACCT, CCTG, CTGG, TGGC, GGCA, GCAT (Offset 0 bis 8).
- Reverse Complements der Reads (nicht auf der Folie, eigene Rechnung): Read 1 wird zu GCTAGGTC, Blöcke GCTA und GGTC. Read 2 wird zu GCCAGGAC, Blöcke GCCA und GGAC. Keiner davon kommt im Referenzausschnitt vor.
- Größenordnung: Beim menschlichen Genom sind es 2,87 Mrd. Referenz-Schlüssel pro Lauf.
- Was bekommt ein Mapper genau? Laut Paper liegen die Sequenzen als SequenceFiles im HDFS, als Paare (id, SeqInfo) mit SeqInfo = (sequence, start_offset). Die Referenz ist in Stücke von 65 kb mit 1 kb Überlappung zerlegt. Hadoop teilt die Eingabe in Splits auf. Ein Mapper bekommt also einen Teil der Reads oder einige Referenzstücke und läuft einmal darüber (Abschnitt 2, geprüft).
- Warum ungleich? Der fehlerfreie Block kann an jeder Stelle des Genoms beginnen.
- Reverse Complement: DNA hat zwei komplementäre Stränge (A–T, C–G), ein Read kann von jedem stammen. Der Mapper gibt die Blöcke jedes Reads zusätzlich vom umgedrehten und komplementierten Read aus, mit isRC = 1. Die Referenz hat immer isRC = 0 (Abschnitt 2.1). Die Reads umzudrehen ist billiger, als die Referenz doppelt auszugeben (meine Begründung, das Paper nennt keine).
- Begriffsfalle: Das Paper sagt „k-mer“ für Teilstücke fester Länge. Dieses k hat nichts mit den k erlaubten Fehlern zu tun. Deshalb sage ich „Fenster der Länge s“.
- Der Wert jedes Paars (MerInfo mit Flanken) und warum die Flanken m − s + k lang sind: Folie 18.

**Quellen**

Paper: Schatz (2009), Abschnitt 2 und 2.1 („Map: extract K-mers“), Fig. 2.
Nicht aus dem Paper: Doppelstrang nach Watson & Crick (1953), Nature 171, 737–738. Die Begründung zum Reverse Complement ist meine.

---

### Folie 18 · Map: Key = Seed, Value = MerInfo

**Sprechtext**

Was genau gibt der Mapper aus? Der Schlüssel ist der Seed. Der Wert heißt im Paper MerInfo und beschreibt, woher der Seed kommt.

Für GACC aus der Referenz ist das: id Ref, Position 2, isRef gleich 1 für Referenz, isRC gleich 0 für den Vorwärtsstrang. Dazu kommen die linke Flanke CT und die rechte Flanke TGGCA.

Für GACC aus Read 1 ist es: id R1, Position 0, das ist der Offset im Read, isRef 0, isRC 0. Links gibt es keine Flanke, rechts TAGC.

Die Flanken sind die Nachbarbasen links und rechts vom Seed, bis zu m − s + k Basen je Seite. Mit ihnen kann der Reducer später verlängern, ohne noch einmal in die Originaldaten zu schauen.

Beide Paare haben denselben Schlüssel und landen deshalb beim selben Reducer.

Übergang: Der Shuffle sortiert sie jetzt nach Schlüssel.

**Hintergrund**

- MerInfo (Paper, Abschnitt 2.1, geprüft): das Tupel (id, position, isRef, isRC, left_flank, right_flank).
- Flankenlänge im Beispiel: m − s + k = 8 − 4 + 1 = 5. Links von GACC hat der Ausschnitt nur zwei Basen (CT).
- Was das Paper zur Flankenlänge sagt: nur „up to (m – s + k) bp“. Dass so viel mitgeschickt wird, wie die Sequenz hergibt, steht dort nicht ausdrücklich. Es ist aber die einzige sinnvolle Lesart:
  - Reads: Neben dem Seed bleiben zusammen nur m − s Basen, also immer weniger als m − s + k. Die Obergrenze greift nie, die Flanken sind einfach der ganze Rest des Reads links und rechts vom Seed. Read 1 hat links nichts und rechts TAGC.
  - Referenz: Hier wird auf beiden Seiten bis zur Grenze mitgeschickt. Kürzer wird es nur am Ende einer Sequenz, wie links von GACC im Ausschnitt. Wegen der Überlappung der 65-kb-Stücke um 1 kb wird an Stückgrenzen nichts abgeschnitten.
- Warum gerade m − s + k (meine Herleitung, das Paper nennt nur die Länge):
  - Der Referenz-Eintrag für GACC wird im Reducer mit allen Reads gepaart, die GACC enthalten. Der Seed kann in jedem Read an einer anderen Stelle liegen.
  - Sitzt er am Anfang des Reads (Offset 0), braucht man rechts m − s Basen der Referenz. Sitzt er am Ende, braucht man links m − s.
  - Mit bis zu k Indels kann das Alignment auf der Referenz k Basen länger werden.
  - Weil der Mapper nicht weiß, mit welchen Reads der Eintrag später gepaart wird, schickt er auf beiden Seiten den schlimmsten Fall mit.
  - Kurz: Der ganze Read der Länge m muss passen, s Basen davon deckt der Seed schon ab, und es kommen höchstens k Einfügungen dazu.
- Kodierung (nur auf Nachfrage): Seeds mit 2 bit pro Base. Flanken mit 4 bit pro Base, weil dort auch ein unbekanntes N und ein Trennzeichen (.) vorkommen können.

**Quellen**

Paper: Schatz (2009), Abschnitt 2 und 2.1, Fig. 2. Die Begründung für das zusätzliche k ist meine eigene Erklärung.

---

### Folie 19 · Shuffle und Reduce (NEU)

**Sprechtext**

Links der Shuffle. Die Tabelle zeigt, was nach dem Shuffle ankommt: pro Seed alle Werte, getrennt nach Referenz und Reads. Nur GACC und TGGC haben Einträge von beiden Seiten. TAGC und GTCC kommen nur aus den Reads, CTGA und sechs weitere nur aus der Referenz. Dort gibt es nichts zu tun.

Rechts der Reduce, in drei Schritten. Erstens bildet der Reducer alle Paare aus Referenz-Vorkommen und Read-Vorkommen. Aus den Positionen folgt der Start des Alignments: Referenzposition minus Position im Read. Für GACC ist das 2 minus 0, also 2.

Zweitens vergleicht er den Read mit der Referenz, über die Flanken aus der MerInfo. Bei Mismatches Base für Base, mit Indels per Landau-Vishkin.

Drittens: Hat das Alignment höchstens k Fehler, wird es gemeldet.

Hier sieht man das Schubfachprinzip in Aktion: Read 1 wird über seinen ersten Block GACC gefunden, Read 2 über seinen zweiten Block TGGC. Der eine Fehler kann nur einen der beiden Blöcke treffen.

Übergang: Wie der Vergleich für Read 1 genau abläuft, rechnen wir einmal mit Landau-Vishkin durch.

**Hintergrund**

- Kernaussage: Der Shuffle bringt zu jedem Seed alle Vorkommen aus Referenz und Reads zusammen. Der Reducer prüft jedes Paar und meldet die Alignments mit höchstens k Fehlern.
- Die sechs weiteren Referenz-Schlüssel ohne Partner: TGAC, ACCT, CCTG, CTGG, GGCA, GCAT. Dazu kommen die vier Reverse-Complement-Schlüssel der Reads (GCTA, GGTC, GCCA, GGAC), ebenfalls ohne Partner.
- Im echten Genom stehen bei kurzen Seeds in R Tausende Positionen und in Q viele Reads. Dort entsteht die eigentliche Rechenarbeit. Der Reducer arbeitet blockweise über Teilmengen von R und Q, damit die Daten im Cache bleiben (Abschnitt 2.3).
- So funktioniert der Shuffle als verteilte Hashtabelle (frühere Backup-Folie):
  - Für jedes Paar rechnet der Mapper hash(Schlüssel) mod R aus, R ist die Zahl der Reducer. Alle Mapper benutzen dieselbe Hashfunktion, also landet derselbe Seed immer beim selben Reducer, ohne Absprache. Auf dieser Garantie baut CloudBurst auf.
  - Vereinfachtes Beispiel: Seed als Zahl mit 2 bit pro Base (A = 0, C = 1, G = 2, T = 3). GACC = 2 · 64 + 0 · 16 + 1 · 4 + 1 = 133, und 133 mod 3 = 1. Beide GACC-Paare landen bei Reducer 1.
  - Die Mapper schreiben ihre Paare nach Partition getrennt auf die lokale Platte, nicht ins HDFS. Jeder Reducer holt seine Partition von allen Mappern und sortiert nach Schlüssel, bei großen Mengen extern auf Platte. Danach stehen gleiche Seeds hintereinander, und reduce() wird pro Seed einmal mit der ganzen Liste aufgerufen. Hadoop sortiert schon auf der Map-Seite vor, der Reducer mischt nur noch.
  - Warum „Hashtabelle“: Bucket = Reducer, Schlüssel = Seed, Eintrag = Liste der MerInfos. Anders als bei RMAP liegt sie nicht im Hauptspeicher eines Rechners, sondern verteilt über Cluster und Platten.
  - Last: Jeder Reducer bekommt etwa 1/R des Schlüsselraums, aber alle Paare eines Seeds landen bei einem. Bei sehr häufigen Seeds hilft nur, die Schlüssel anders auszugeben oder eine eigene Partitionsfunktion (beides nennt das Paper). Dazu Folie 21.
  - Auch Seeds, die nur auf einer Seite vorkommen, werden verschickt und sortiert. Erst der Reducer merkt, dass es nichts zu prüfen gibt. Das gehört zum festen Sockel der Laufzeit (Folie 27).
- Doppelte Treffer (frühere Backup-Folie): Ein Alignment mit mehreren exakten Blöcken wird mehrfach gefunden, in verschiedenen Reducern. Ein perfekter Treffer hat k + 1 exakte Seeds. Beispiel: Der fehlerfreie Read GACCTGGC passt an Position 2, sowohl GACC als auch TGGC finden ihn. Regel: Ein Reducer meldet ein Alignment nur, wenn im Read kein anderer exakter Seed mit kleinerem Offset liegt. Das entscheidet jeder Reducer allein anhand der Flanken, ohne Koordination. Weil k klein ist, werden laut Paper nur wenige Alignments verworfen. Im Beispiel verwirft der Reducer für TGGC (Offset 4) seinen Fund.
- Ausgabe von Job 1: binäre Dateien mit allen Alignments, umwandelbar in das tabulatorgetrennte Textformat von RMAP (Abschnitt 2.3).
- Optional folgt Job 2 mit der Read-ID als Schlüssel (Folie 22).

**Quellen**

Schatz (2009), Abschnitt 1.1 (verteilte Hashtabelle, 1/N, eigene Partitionsfunktion), 2.2 (Shuffle), 2.3 (Reduce, Cache, Duplikate, Ausgabe).
Nicht aus dem Paper: Dean & Ghemawat (2004), OSDI 2004, 137–150, Abschnitt 3.1 (Partitionen auf der lokalen Platte, Sortieren beim Reducer) und 4.1 (hash(key) mod R). White (2009), Hadoop: The Definitive Guide, O'Reilly, Kapitel 6 „Shuffle and Sort“. Die Hashfunktion im Beispiel ist zur Anschauung vereinfacht.

---

### Folie 20 · Reduce mit Landau-Vishkin

**Sprechtext**

Der Reducer für GACC bekommt die beiden MerInfos von vorhin. Links vom Seed hat Read 1 keine Basen, dort gibt es nichts zu prüfen. Rechts vergleicht er den Rest des Reads, TAGC, mit der rechten Flanke der Referenz, TGGCA. Das ist der orange Kasten oben.

In der Tabelle sind die Zeilen die Basen des Reads und die Spalten die der Referenz. Mit k = 1 kann ein Alignment nur auf drei Diagonalen liegen, das grüne Band. Jede Zahl ist die kleinste Fehlerzahl bis zu diesem Feld.

Schritt für Schritt:
Das T passt.
A gegen G passt nicht. Ersetzen kostet einen Fehler und kommt am weitesten.
Danach passen G und C ohne neuen Fehler.
Damit ist das Ende des Reads erreicht, mit einem Fehler.

1 ist kleiner gleich k, also meldet der Reducer Read 1 an Position 2. Das A am Ende der Flanke wird nicht gebraucht: Der Read muss ganz passen, aber wo das Alignment in der Referenz endet, ist frei.

Übergang: Bisher klingt es so, als würde sich die Arbeit gleichmäßig verteilen. Bei echter DNA stimmt das an einer Stelle nicht.

**Hintergrund**

- Lesehilfe für die Tabelle: Zeilen = Read rechts vom Seed, Spalten = rechte Flanke der Referenz. Im Band (Diagonalen −1, 0, +1) steht die kleinste Fehlerzahl je Feld, die grauen Felder braucht Landau-Vishkin nicht.
- Abgleich der Zahlen (offener Punkt erledigt, eigene Rechnung): Die Tabelle auf der Folie ist richtig. Bandwerte: Zeile T 0, 1; Zeile A 1, 1, 2; Zeile G 1, 1, 2; Zeile C 2, 1, 2. Die Landau-Vishkin-Werte aus dem alten Deck passen dazu, sie sind nur eine andere Darstellung derselben Tabelle: L[d, e] ist die letzte Zeile auf Diagonale d, die mit e Fehlern erreicht wird.
  - Runde 0: L[0,0] = 1 (T passt, dann A gegen G).
  - Runde 1: L[0,1] = 4, das ist das Ende des Reads (in der Tabelle die 1 unten bei C/C). Die Lücken kommen nur bis L[−1,1] = 3 (die 1 bei G/G in Zeile 3) und L[+1,1] = 1 (die 1 rechts neben der 0 in Zeile T).
  - Das sind 4 Werte statt 20 Feldern einer vollen Tabelle, allgemein O(k · m) pro Kandidat.
- Ehrlich sagen: Im Mismatch-Modus würde der Reducer hier einfach Base für Base vergleichen. Landau-Vishkin braucht man erst, wenn Indels erlaubt sind. Gemessen hat das Paper nur den Mismatch-Modus.
- Prüfen eines Kandidaten mit Indels allgemein (frühere Backup-Folie, Maßstab m = 36, k = 4, s = 7):
  - Der Seed ist fehlerfrei. Jedes Alignment, das ihn enthält, zerfällt in links vom Seed, den Seed und rechts vom Seed. Die Fehler links und rechts addieren sich.
  - Rechts: Rest des Reads gegen die rechte Flanke, mit Landau-Vishkin, ergibt eR Fehler.
  - Links: dasselbe mit umgedrehten Strings, damit vom Seed weg gerechnet wird, ergibt eL Fehler.
  - Ist eL + eR ≤ k, wird das Alignment gemeldet.
  - Flankenlänge m − s + k: Neben dem Seed liegen höchstens m − s Basen des Reads. Mit bis zu k Deletionen überdeckt er bis zu k Referenzbasen mehr.
  - End-to-End: Der Read muss ganz verbraucht sein, das Ende in der Referenzflanke ist frei. Es genügt, wenn irgendeine der 2k + 1 Diagonalen das Ende des Reads erreicht.
  - Kosten: O(k · m) pro Kandidat statt O(m) im Mismatch-Modus.
  - Die Aufteilung in links und rechts ist meine Rekonstruktion. Das Paper nennt nur die Flanken und die Variante von Landau-Vishkin, die Details stehen im Quellcode.
- Indel-Modus nie gemessen: Woher weiß man, dass er taugt? Aus dem Paper nicht. Die Zahl der Kandidaten ist dieselbe, nur kostet jeder O(k · m) statt O(m). Die Reduce-Phase würde also etwa um einen Faktor in der Größenordnung von k teurer. Das ist eine Erwartung, kein Beleg.

**Quellen**

Paper: Schatz (2009), Abschnitt 2 (Landau-Vishkin, O(km)), 2.1 (Flanken) und 2.3 (Verlängern über die Flanken, End-to-End).
Nicht aus dem Paper: Landau & Vishkin (1989), Journal of Algorithms 10(2), 157–169. Baeza-Yates & Perleberg (1992). Navarro (2001). Beispiel, Abgleich und Ablauf links/rechts: eigene Darstellung.

---

### Folie 21 · Low-Complexity-Seeds

**Sprechtext**

Echte Genome sind kein Zufallstext. Abschnitte wie AAAAAAA kommen enorm häufig vor, in der Referenz und in den Reads. Das Paper nennt Seeds aus nur einer Base Low-Complexity-Seeds.

Für so einen Seed sind beide Listen riesig, und ein einziger Reducer muss alle Paare prüfen. Links seht ihr das: Alle warten auf Reducer 3. Gemessen: über eine Stunde für diese Seeds, unter einer Minute für alle anderen. Ein paralleles Programm ist aber nur so schnell wie sein langsamster Teil.

Der Trick: Jedes Vorkommen in der Referenz wird mehrfach ausgegeben, hier viermal, als AAAAAAA-0 bis AAAAAAA-3. Jedes Vorkommen in einem Read bekommt zufällig genau eine dieser Endungen. Ein Read-Vorkommen trifft in seiner Kopie auf alle Referenz-Vorkommen. Jedes Paar wird also weiterhin genau einmal geprüft, nur verteilt auf vier Reducer. Rechts teilen sich vier Reducer die Last.

Der Preis sind mehr Daten im Shuffle, weil die Referenzseite vervielfacht wird. Das lohnt sich, weil nur wenige Seeds betroffen sind.

Übergang: Damit findet Job 1 alle Treffer. Oft will man aber pro Read nur einen.

**Hintergrund**

- Kernaussage: Sehr häufige Seeds überlasten einzelne Reducer, und die Gesamtlaufzeit hängt am langsamsten. CloudBurst verteilt solche Seeds über künstliche Kopien. Im Paper heißt das Redundanz.
- Warum 7 Basen: In den Messungen gilt s = 7 (k = 4).
- Beispiel mit ausgedachten Positionen: Drei Vorkommen in der Referenz (Pos. 100, 5000, 9000), Redundanz 4. Jede Kopie AAAAAAA-0 bis -3 enthält alle drei, das sind 3 × 4 = 12 Einträge auf der Referenzseite. Bei 8 Vorkommen in den Reads landen je etwa 2 bei jeder Kopie. Ein Read-Vorkommen mit Endung -2 trifft im Reducer für AAAAAAA-2 auf alle drei Referenzstellen und wird mit jeder genau einmal verglichen: nichts fehlt, nichts ist doppelt. Ohne den Trick prüft ein Reducer 3 × 8 = 24 Paare. Mit dem Trick prüft jeder der vier nur etwa 3 × 2 = 6, und zwar gleichzeitig.
- Preis: Die Referenzseite wächst von 3 auf 12. Es lohnt sich trotzdem, weil bei häufigen Seeds die Read-Seite riesig ist und genau sie aufgeteilt wird.
- Einschränkung: AAAAAAA-0 bis -3 sind vier verschiedene Schlüssel, die einzeln gehasht werden. Meist landen sie bei verschiedenen Reducern. Garantiert ist das nicht, zwei Kopien können zufällig beim selben landen.
- Allgemein mit Redundanz r: r Kopien auf der Referenzseite (AAAA-0 bis AAAA-(r−1)), jedes Read-Vorkommen zufällig an eine Kopie, verteilt auf r Reducer.
- Einstellungen im Paper (geprüft): Lokaler Cluster Redundanz 16. Cloud mit 48 Kernen: 60 Reducer und Redundanz 24. Mit 72 Kernen: 144 Reducer, Redundanz 72. Mit 96 Kernen: 196 Reducer, Redundanz 72.
- Die Balken auf der Folie sind ein Schema, keine Messwerte.
- Für die Diskussion: Das ist ein Spezialfall von Datenschiefe (Skew), dem Standardproblem verteilter Joins. Das Paper behandelt nur Seeds aus einer einzigen Base. Andere Wiederholungen wie ACACAC bleiben unausgeglichen, und das bremst später die Skalierung in der Cloud (laut Paper der Hauptgrund, Folie 28). Allgemeiner Lastausgleich, etwa über Stichproben der Schlüsselverteilung, wäre eine Erweiterung (meine Einordnung).

**Quellen**

Paper: Schatz (2009), Abschnitt 2.1 (Rebalancing), Abschnitt 3 (über 1 h gegenüber unter 1 min, Redundanz 16), Abschnitt 4 (Reducer und Redundanz bis 72).
Nicht aus dem Paper: Kwon et al. (2012), SkewTune, SIGMOD 2012, 25–36. Wiederholungen im Genom: International Human Genome Sequencing Consortium (2001), Nature 409, 860–921.

---

### Folie 22 · Optionaler 2. Job für das beste eindeutige Alignment

**Sprechtext**

Job 1 liefert jeden Treffer jedes Reads. Oft will man aber pro Read nur das eindeutig beste Alignment. Dafür gibt es optional einen zweiten MapReduce-Job.

Map gibt jedes Alignment neu aus, diesmal mit der Read-ID als Schlüssel. Der Wert ist die Alignment-Information.
Der Shuffle bringt alle Alignments eines Reads zusammen.
Reduce behält das mit den wenigsten Fehlern, aber nur, wenn es eindeutig ist. Bei Gleichstand wird für diesen Read nichts gemeldet.

Genau so verhält sich RMAP in der Variante RMAPM. Damit liefert CloudBurst exakt dieselbe Ausgabe, und das ist wichtig für den fairen Vergleich bei den Ergebnissen.

Übergang: Damit ist der Algorithmus komplett. Jetzt die Messungen.

**Hintergrund**

- Wofür: für Fragen zur Vergleichbarkeit mit RMAP und zur Ausgabe von CloudBurst.
- Paper, Abschnitt 2.4 (geprüft): Manchmal braucht man nur das „unambiguous best alignment“ pro Read statt des ganzen Katalogs, also das mit den wenigsten Mismatches oder Unterschieden. Gibt es mehrere gleich gute, wird nichts gemeldet, „exactly as implemented in RMAPM“. Der Filter läuft direkt nach Job 1 als zweiter MapReduce-Algorithmus.
- Wert im Map: laut Paper die „alignment information“. Dazu gehört, wo der Read liegt (Referenz, Position, Strang) und wie viele Fehler er hat, denn danach entscheidet der Reducer. Die genaue Feldliste nennt das Paper nicht. Im Mini-Beispiel wäre das etwa R1 → (Ref, Position 2, vorwärts, 1 Fehler).
- Warum zwei beste Treffer reichen: Ist der beste besser als der zweitbeste, ist er eindeutig, sonst gibt es einen Gleichstand. Alle schlechteren spielen keine Rolle.
- Erste Abkürzung, in Job 1: Die Reducer melden pro Read nur ihre zwei besten Alignments.
- Zweite Abkürzung, ein Combiner in Job 2: ein kleiner Reduce-Schritt direkt nach dem Map auf demselben Rechner, bevor etwas übers Netz geht. Er sieht nur die Paare seines Mappers, sammelt im Speicher die Alignments pro Read-ID und gibt für jeden Read nur die zwei mit den wenigsten Fehlern weiter.
- Warum das Ergebnis gleich bleibt: Die zwei global besten Alignments eines Reads sind auch in ihrer Teilmenge unter den besten zwei. Liegen beide beim selben Mapper, sind sie dort die Top 2. Liegen sie bei verschiedenen, ist jedes dort das beste. Sie kommen also immer beim Reducer an, und auch ein Gleichstand bleibt sichtbar.
- Beispiel mit ausgedachten Zahlen: Mapper A hat für R1 Alignments mit 1, 3 und 2 Fehlern und gibt die mit 1 und 2 weiter. Mapper B hat eines mit 1 Fehler. Der Reducer sieht 1, 2 und 1. Die beiden besten sind gleich gut, also wird nichts gemeldet, genau wie ohne Combiner.
- Bedingung: Hadoop darf den Combiner keinmal, einmal oder mehrmals aufrufen. „Die besten zwei behalten“ liefert auf Teilmengen und auf deren Ergebnissen dasselbe, also ist das erfüllt.
- Gewinn: weniger Daten im Shuffle und weniger Arbeit im Reducer, bei gleichem Ergebnis („without changing the results“).
- Im Vergleich mit RMAP (Fig. 4, Folie 26) war dieser Filter eingeschaltet.

**Quellen**

Paper: Schatz (2009), Abschnitt 2.4 und 3.
Nicht aus dem Paper: Combiner nach Dean & Ghemawat (2004), OSDI 2004, 137–150, Abschnitt 4.3. Beliebig viele Combiner-Aufrufe: White (2009), Hadoop: The Definitive Guide, O'Reilly, Kapitel 2 „Combiner Functions“. Die Begründung, warum zwei Treffer reichen, ist meine eigene; das Paper sagt nur, dass sich das Ergebnis nicht ändert.

---

### Folie 23 · Ergebnisse (Trenner)

**Sprechtext**

Vierter Teil: Wie schnell ist CloudBurst wirklich?

---

### Folie 24 · Evaluation

**Sprechtext**

Gemessen wurde mit echten Daten: 7,06 Millionen Reads aus dem 1000 Genomes Project, alle 36 Basen lang. Für die Skalierung wurden zufällige Teilmengen davon genommen. Es gab drei Referenzen: das ganze menschliche Genom, Chromosom 1 und Chromosom 22, das nur knapp 2 % des Genoms ausmacht. Erlaubt waren 0 bis 4 Fehler, und zwar nur Mismatches. Den Indel-Modus hat das Paper nicht gemessen.

CloudBurst lief auf einem eigenen Hadoop-Cluster mit 24 Kernen. Die Messlatte war RMAP auf einem Kern, also derselbe Algorithmus ohne Verteilung. Der Vergleich misst damit vor allem den Gewinn durchs Verteilen. CloudBurst lieferte dabei exakt dieselben Alignments.

Übergang: Erste Frage an die Messung: Wie verhält sich die Laufzeit, wenn man mehr Reads oder mehr Fehler zulässt?

**Hintergrund**

- Datensatz: 7,06 Mio. öffentliche Illumina/Solexa-Reads, Zugangsnummer SRR001113, genau 36 bp. Verwendet wurden zufällige Teilmengen (1, 2, 4 und 7 Mio., Folie 25).
- Referenzen: NCBI Build 36. Ganzes Genom 2,87 Gbp, Chromosom 1 247,2 Mbp, Chromosom 22 49,7 Mbp (auf der Folie gerundet 50 Mio.).
- Cluster: 12 Rechner mit je einem 32-bit Dual-Core Xeon (3,2 GHz), zusammen 24 Kerne, 250 GB Platte pro Rechner. RedHat AS 3 Update 4, Hadoop 0.15.3, zwei Tasks pro Knoten. 240 Mapper, 48 Reducer, Redundanz 16.
- Vergleich: RMAPM 0.41 auf einem Kern eines AMD Opteron 250 (2,4 GHz, 64 bit, 8 GB RAM). RMAP braucht ein 64-bit-System und lief deshalb auf anderer Hardware. Das ist ein Kritikpunkt, Details auf Folie 26.
- CloudBurst lief für den Vergleich mit Filter-Job (Folie 22), damit die Ausgabe identisch zu RMAPM ist.
- Nicht mitgezählt: die Zeit zum Umwandeln und Laden ins HDFS. Begründung im Paper: Sie war für alle Läufe gleich, und die Daten wurden mehrfach genutzt.
- Speedup = serielle Zeit / parallele Zeit. Ein serieller Anteil von 10 % begrenzt ihn auf 10× (Amdahl, Folie 28).
- Zusammenfassung aus dem Abstract: Die Laufzeit skaliert linear mit der Zahl der Reads und fast linear mit der Zahl der Prozessoren. Auf 24 Kernen bis zu 30× schneller als RMAP auf einem Kern, bei identischen Alignments. Mit 96 Kernen in der Cloud über 100×: von Stunden auf Minuten.
- Fairness: RMAP auf 1 Kern ist derselbe Algorithmus ohne Verteilung, deshalb misst der Vergleich vor allem den Gewinn durchs Verteilen. Einschränkung: andere Hardware und Implementierung (Folie 26).
- Kritisch: Nur ein Datensatz, 36-bp-Reads, Single-End, ohne Qualitätswerte. Qualitätswerte und Paired-End-Reads nennt das Paper als Future Work, dazu den Einbau in eine RNA-seq-Pipeline.

**Quellen**

Paper: Schatz (2009), Abstract, Abschnitt 3 (erster und zweiter Absatz) und Abschnitt 5.

---

### Folie 25 · Ergebnisse I: Laufzeit über Read-Zahl (NEU)

**Sprechtext**

Erst die Achsen: unten die Zahl der Reads in Millionen, links die Laufzeit in Sekunden, eine Linie pro erlaubter Fehlerzahl. Das ist Chromosom 22 auf unseren 24 Kernen.

Jede Linie ist ungefähr eine Gerade: Die Laufzeit wächst linear mit der Datenmenge. Bei k = 4 heißt das: doppelt so viele Reads, etwa doppelt so lange. Für ein Big-Data-System ist das die wichtigste Eigenschaft.

Die Linien für k = 0 bis 3 liegen dicht beieinander, k = 4 schießt nach oben. Bei 7 Millionen Reads sind es rund 760 Sekunden für k = 3 und rund 2.750 Sekunden für k = 4. Das ist überproportional: Kürzere Seeds bringen mehr Zufallstreffer und damit mehr Prüfarbeit, genau wie auf Folie 12 vorhergesagt.

Übergang: Die Form der Kurven stimmt also. Aber ist das schneller als RMAP?

**Hintergrund**

- Kernaussage: Die Laufzeit steigt linear mit der Zahl der Reads und überproportional mit k.
- Werte im Diagramm (von Hand aus Fig. 3C abgelesen, etwa ±5 % genau, Mittel aus drei Läufen): bei 1, 2, 4 und 7 Mio. Reads: k = 0 rund 200, 220, 280, 270 s; k = 1 210, 240, 320, 330 s; k = 2 230, 290, 380, 500 s; k = 3 260, 370, 590, 760 s; k = 4 500, 950, 1.780, 2.750 s.
- „Linear“ heißt Gerade, nicht Gerade durch null. Die flachen Linien starten bei rund 200 s, weil die ganze Referenz in jedem Lauf zerlegt und geshuffelt wird, egal wie viele Reads es sind (Sockel, Folie 27). „Doppelt so viele Reads, doppelt so lange“ gilt deshalb nur dort, wo die Prüfarbeit dominiert, also bei großem k.
- Warum k = 4 so steil: Seeds mit 7 statt 9 Basen treffen im Mittel 4^9/4^7 = 16-mal so oft (Folie 12). Das Paper sagt „superlinearly from the exponential increase in seed instances“.
- Ganzes Genom (Fig. 3A, nicht auf der Folie): Schon bei k = 0 entstehen 771 Mio. perfekte Treffer aus 7 Mio. Reads, gut 100 pro Read, weil Genome viele Wiederholungen enthalten. Die meisten anderen Tools würden nur einen Treffer pro Read melden. Bei k = 4 brach der Lauf nach rund 25 Mrd. gemeldeten Alignments ab, weil der Plattenplatz ausging. Schon mit 4 Mio. Reads dauerte k = 4 etwa 136.000 s, rund 38 Stunden (aus Fig. 3A abgelesen, ±10 %).
- Kritisch: „Alle Treffer“ ist nicht immer, was man braucht. Viele Anwendungen wollen nur den besten Treffer pro Read. Dafür gibt es den Filter-Job (Folie 22), und genau das können die BWT-Aligner gut.
- Stolperstein: Fig. 3C zeigt für k = 4 und 7 Mio. Reads rund 2.750 s. In Abschnitt 4 steht für denselben Cluster und dieselbe Aufgabe 1.921 s. Meine Erklärung: Fig. 3 meldet alle Alignments, die späteren Messungen laufen mit Filter-Job. Für Fig. 4 sagt das Paper das ausdrücklich, für Abschnitt 4 nicht.

**Quellen**

Schatz (2009), Abschnitt 3 und Fig. 3 (A: Genom, B: Chromosom 1, C: Chromosom 22). Abgelesene Werte und Erklärung der Unstimmigkeit: eigene.

---

### Folie 26 · Ergebnisse II: Speedup gegenüber RMAP (NEU)

**Sprechtext**

Speedup heißt hier: Laufzeit von RMAP auf einem Kern geteilt durch die Laufzeit von CloudBurst auf 24 Kernen. Ideal wären also 24×, das ist die gestrichelte Linie.

Links, bei k = 0 auf Chromosom 22, sind es nur 2×. Der Shuffle der Referenz kostet mehr, als die Parallelität bringt. Es gibt kaum etwas zu prüfen, und RMAP schlägt einfach im Speicher nach.

Rechts, bei k = 4 auf Chromosom 1, sind es 33×. Jetzt steckt die Zeit im Prüfen der Kandidaten, und diese Arbeit verteilt sich gut.

Über 24× mit 24 Kernen? Das Paper erklärt das mit einer anderen Implementierung und mit mehr Cache und RAM im Cluster. Dazu kommt, dass RMAP auf anderer Hardware lief. Die Zahl vergleicht also zwei Systeme und ist kein sauberer Parallel-Speedup.

Auf dem ganzen Genom, die dunklen Balken, bleibt es bei rund 11×, egal wie groß k ist.

Die Folie beantwortet damit auch, wann sich CloudBurst lohnt: wenn viel geprüft werden muss, also bei vielen erlaubten Fehlern und wenn man alle Treffer will.

Übergang: Woran das liegt, zeigt die nächste Folie.

**Hintergrund**

- Antwort auf „Def. von Speedup auf die Folie?“: Ja, als eine kleine Zeile unter das Diagramm: „Speedup = Laufzeit RMAP (1 Kern) / Laufzeit CloudBurst (24 Kerne), ideal 24×“. Ohne die Definition ist die gestrichelte Linie nicht verständlich, und auf Folie 28 baut Amdahl darauf auf.
- Antwort auf „Wann lohnt sich CloudBurst? Eigentlich nur dann, wenn …“ (meine Zusammenfassung aus Fig. 4 und Abschnitt 3 und 5): … die Prüfarbeit den festen Aufwand für das Zerlegen und Shufflen der Referenz deutlich übersteigt. Das ist der Fall, wenn viele Fehler erlaubt sind (bei 36 bp ab k = 3), alle Treffer gebraucht werden und viele Reads auf einmal gegen dieselbe Referenz laufen. Bei k = 0 ist RMAP auf mehrere Rechner aufgeteilt (Folie 36) oder ein BWT-Aligner besser. Das Paper nennt CloudBurst selbst eine Ergänzung zu den BWT-Alignern.
- Werte im Diagramm (aus Fig. 4 abgelesen, etwa ±10 %): ganzes Genom 10,5 / 11 / 12,5 / 11 / 11,5; Chromosom 1 4 / 7 / 7 / 21 / 33; Chromosom 22 2 / 3 / 3,5 / 11 / 26 (k = 0 bis 4). Im Abstract steht „bis zu 30×“, im Text „2× bis 33×“. Beides meint diese Messung.
- Wortlaut Paper: Bei kleinem k „the overhead of shuffling and distributing the data over the network overwhelms the parallel computation compared with the in-memory lookup and evaluation in RMAP“. Über 24× liegt an „implementation differences between RMAP and CloudBurst, and the additional compute resources available in the parallel environment (cache, disk IO, RAM, etc.)“.
- Ganzes Genom: Der Speedup stieg mit k nicht, weil der Overhead mit der Datenmenge mitwächst. Rat des Papers: mehr Reads in einem Lauf kartieren, damit sich das Zerlegen und Shufflen der Referenz besser verteilt. Eigener Überschlag: Jede der 2,87 Mrd. Referenzpositionen wird als Paar mit Flanken emittiert, grob 35 bis 45 Byte (angenommen 10 Byte für ID, Position und Flags, ohne Hadoop-Overhead). Das sind rund 100 bis 130 GB Zwischendaten pro Lauf, unabhängig von der Zahl der Reads. Bei Chromosom 22 etwa 2 GB.
- Zwei Unstimmigkeiten im Paper: Der Text sagt, der RMAP-Vergleich lief gegen Chromosom 1 und 22, Fig. 4 zeigt aber auch Balken für das ganze Genom. Und Fig. 4 zeigt einen Wert für das ganze Genom mit k = 4, obwohl dieser Lauf in Fig. 3A abbrach. Vermutlich lief Fig. 4 mit Filter-Job und schrieb nur ein Alignment pro Read. Das Paper erklärt beides nicht.
- Fairness im Detail (frühere Backup-Folie): RMAP auf AMD Opteron 250 (2,4 GHz, 64 bit, 8 GB RAM), CloudBurst auf Dual-Core Xeons (3,2 GHz, 32 bit); den RAM der Cluster-Rechner nennt das Paper nicht. HDFS-Ladezeit herausgerechnet. Fair ist dagegen die Ausgabe: Filter-Job, dieselben Alignments wie RMAPM.
- Kernzeit statt Wartezeit (eigene Rechnung): Kernzeit CloudBurst / Kernzeit RMAP = 24 / Speedup. Speedup 2 bei k = 0 heißt: zwölfmal so viel Rechenzeit, aber doppelt so schnell fertig. Bei k = 4 knapp unter 1: 24 Kerne × 1.921 s ≈ 12,8 Kernstunden gegen über 14 h RMAP. In der Cloud dasselbe Bild: 96 Kerne × rund 8 min ≈ 12,8 Kernstunden. Man tauscht Hardware gegen Zeit. Den höheren Takt der Xeons und die 32-bit-Architektur kann man aus dem Paper nicht auseinanderrechnen.
- Wie ich auf „Ist das fair?“ antworten würde: „Richtig, über 24× ist kein reiner Parallel-Effekt. Der saubere Beleg für die Skalierung ist der Cloud-Versuch: dieselbe Instanz, 24 gegen 96 Kerne, Faktor 3,5“ (Folie 28).
- Falls gefragt, warum nicht einfach 24 RMAP-Läufe nebeneinander: getestet, 12× bis 29× (Folie 36).

**Quellen**

Schatz (2009), Abschnitt 3, Fig. 4, Abschnitt 4 (1.921 s, über 14 h, rund 8 min) und 5. Amdahl im Paper: Krishnaprasad (2001), J. Comput. Small Coll. 17, 288–293.
Nicht aus dem Paper: Kernzeit und parallele Effizienz nach Eager, Zahorjan & Lazowska (1989), IEEE Transactions on Computers 38(3), 408–423. Amdahl (1967), AFIPS Conference Proceedings 30, 483–485. Überschlag zu den Zwischendaten, Kernstunden und „Wann lohnt es sich“: eigene Rechnungen und Einordnung.

---

### Folie 27 · Bei kleinem k überwiegt der Overhead des Verteilens, bei großem k die Prüfarbeit

**Sprechtext**

Das Schema zeigt, woraus die Laufzeit von CloudBurst besteht. Die Balkenhöhen sind ausgedacht, nur die Form zählt.

Unten liegt der Overhead des Verteilens: Daten zerlegen, auf Platte schreiben, verschicken, sortieren, Tasks starten. Diese Arbeit entsteht nur durchs Verteilen. RMAP hat sie gar nicht, und sie hängt kaum von k ab.

Oben liegt die Prüfarbeit in den Reducern, also jeden Kandidaten über die Flanken prüfen und die Fehler zählen. Sie wächst stark mit k, weil kürzere Seeds viel mehr Zufallstreffer bringen.

Bei k = 0 ist die Laufzeit fast nur Overhead, deshalb nur 2× gegenüber RMAP. Bei großem k dominiert die Prüfarbeit, und die verteilt sich gut, bis 33×.

Übergang: 24 Kerne waren der eigene Cluster. Was passiert, wenn man einfach mehr Rechner mietet?

**Hintergrund**

- Laut Paper (Abschnitt 3): Mit wachsendem k wird der Overhead anteilig kleiner, bis die Prüfarbeit in den Reducern dominiert.
- Overhead allgemein: Jedes parallele Programm hat Arbeit, die nur durchs Verteilen entsteht. Lohnt sich die Verteilung, muss die eigentliche Rechenarbeit diesen Aufwand deutlich übersteigen.
- Woraus der Overhead bei CloudBurst besteht, jeweils im Vergleich mit RMAP:
  - Referenz zerlegen: Für jede Referenzposition ein Paar mit Flanken, bei Chromosom 22 rund 50 Mio., beim ganzen Genom 2,87 Mrd. Dazu die k + 1 Blöcke jedes Reads auf beiden Strängen. RMAP läuft einfach einmal über die Referenz.
  - Auf die Platte: Die Mapper-Ausgabe liegt auf der lokalen Platte. RMAP hält alles im Hauptspeicher.
  - Übers Netz: Jeder Reducer holt seine Partition von allen Mappern. RMAP verschickt nichts.
  - Sortieren: Alle Paare werden nach Seed sortiert. RMAP schlägt direkt in seiner Hashtabelle nach.
  - Starten: Hadoop verteilt und startet viele Tasks. RMAP ist ein einziger Programmstart.
- Wichtig: Dieser Overhead ist kein serieller Anteil im Sinne von Amdahl. Er läuft auch verteilt, ist aber Zusatzarbeit, die Platte und Netz bremsen.
- k = 0: Der Seed ist 36 Basen lang, es passen fast nur exakte Treffer, die Prüfarbeit ist winzig. k = 4: Der Seed ist 7 Basen lang, die Prüfarbeit wächst stark.
- Ganzes Genom: Der Speedup stieg mit k nicht, weil der Overhead mit der Datenmenge mitwächst. Abhilfe laut Paper: mehr Reads pro Lauf.
- Eigene Laufzeitformel (frühere Backup-Folien, nur auf Nachfrage; das Paper gibt keine geschlossene Formel an, das hier ist meine Herleitung aus seinen Bausteinen):
  - Bezeichnungen: L Referenzlänge, n Reads, m Read-Länge, k Fehler, s = ⌊m/(k+1)⌋, N Kerne.
  - Map: P ≈ L + 2(k+1)·n Paare (jede Referenzposition plus k + 1 Blöcke pro Read und Strang). Jedes trägt Flanken bis m − s + k Basen je Seite, Arbeit und Datenmenge also O(P·m).
  - Shuffle: O(P·log P) Vergleiche zum Sortieren, dazu O(P·m) Bytes über Netz und Platte. Das ist der Sockel, und er hängt kaum von k ab.
  - Reduce im Mittel: Bei zufälligem Text trifft ein Seed L/4^s Stellen. Daraus folgen C ≈ 2(k+1)·n·L/4^s Kandidatenpaare, jedes kostet O(m), mit Indels O(k·m).
  - Gesamt: T(N) ≈ (a·P·log P + b·C·m) / N, mit Konstanten a für Sortieren und b für Vergleichen.
  - Vorhersagen: linear in n; steil in k (von k = 3 auf k = 4 bei 36 bp 16-mal so viele Zufallstreffer); der Sockel bleibt auch bei k = 0, wo C winzig ist; die Division durch N gilt nur bei gleichmäßiger Last, fertig ist der Job erst mit dem langsamsten Reducer.
  - Schlimmster Fall: Besteht alles aus einer Base, landet alles in einem Seed. Dann ist C = L·2(k+1)·n, also O(L·k·n·m), so teuer wie Durchprobieren, und ein einziger Reducer macht die ganze Arbeit.
  - Echte Genome liegen dazwischen. Wiederholungen machen C größer als die Zufallsformel, Beleg: 771 Mio. perfekte Treffer bei k = 0.
  - Job 2: O(A·log A) für das Sortieren der A Alignments nach Read-ID. Klein gegen Job 1, weil jeder Reducer pro Read nur die zwei besten meldet.
  - Gegenüber RMAP: Die Prüfarbeit C ist dieselbe, aber der Shuffle entfällt, weil die Hashtabelle der Reads im RAM liegt. CloudBurst gewinnt erst, wenn C den Sockel aufwiegt. Das passt zu 2× bei k = 0 und 33× bei k = 4.
  - Zahlen (eigener Überschlag): Chromosom 22 mit k = 4: P ≈ 50 Mio. + 71 Mio. ≈ 120 Mio., C ≈ 2·5·7,06 Mio.·3.033 ≈ 2·10^11. Ganzes Genom mit k = 4: C ≈ 1,2·10^13.

**Quellen**

Paper: Schatz (2009), Abschnitt 1.1 (längster Task), 1.2 (RMAP indiziert die Reads), 2.1, 2.3, Abschnitt 3 mit Fig. 4 (Overhead-Zitat, ganzes Genom, größere Read-Pakete, 771 Mio.).
Nicht aus dem Paper: lokale Platte und Sortieren nach Dean & Ghemawat (2004), OSDI 2004, Abschnitt 3.1 und 4.2. RMAP: Smith et al. (2008), BMC Bioinformatics 9, 128. Formel, Aufteilung und Schema: eigene Darstellung; die Balkenhöhen sind ausgedacht.

---

### Folie 28 · Ergebnisse III: Skalierung in der Cloud (NEU)

**Sprechtext**

Das ist die Messung vom Anfang. Dieselbe Aufgabe, 7 Millionen Reads gegen Chromosom 22 mit k = 4, auf gemieteten Rechnern bei Amazon EC2 mit 24, 48, 72 und 96 Kernen.

Mit 24 Kernen dauert es rund 1.700 Sekunden, also knapp eine halbe Stunde. Mit 96 Kernen rund 480 Sekunden, also 8 Minuten. Das ist 3,5-mal so schnell bei 4-mal so vielen Kernen. Ideal wären 4×. Gegenüber RMAP auf einem Kern sind das über 100×.

Warum nicht ganz 4×? Ideal brauchen 10 Kerne ein Zehntel der Zeit. Aber was sich nicht parallelisieren lässt, bleibt. Schon 10 % davon begrenzen den Speedup auf 10×, das ist Amdahls Gesetz. Dazu kommt die Last: Jeder Reducer bekommt etwa ein N-tel der Schlüssel, aber die längste Aufgabe bestimmt das Ende. Laut Paper war genau das der Hauptgrund: Einzelne Reducer liefen länger als die anderen.

Der praktische Punkt: Mehr Rechner bringen fast linear mehr Tempo, und man braucht keinen eigenen Cluster. Gründlichkeit wird dadurch bezahlbar.

Übergang: Damit zum Fazit.

**Hintergrund**

- Kernaussage: CloudBurst skaliert fast linear mit der Zahl der Kerne. 96 gemietete Kerne sind 3,5× so schnell wie 24 und über 100× so schnell wie RMAP. Aus über 14 Stunden werden rund 8 Minuten.
- Werte im Diagramm: 24 Kerne 1.667 s laut Text (auf der Folie gerundet 1.700). 48 und 72 Kerne rund 890 s und 670 s, aus Fig. 5 abgelesen (auf der Folie 900 und 700). 96 Kerne rund 8 min. 1.700 / 480 ≈ 3,5.
- Effizienz: 3,5 / 4 ≈ 88 % des Ideals.
- Nachjustiert wurde über mehr Reducer und höhere Redundanz: 60 Reducer und Redundanz 24 bei 48 Kernen, 144 und 72 bei 72 Kernen, 196 und 72 bei 96 Kernen (Folie 21).
- Der blaue Kleintext auf der Folie verweist auf „Folie 17“, gemeint ist Folie 21 (Low-Complexity-Seeds, Lastausgleich).
- Paper, Abschnitt 1.1: Rechnungen in MapReduce sind unabhängig, also sollten 10 Kerne 1/10 der Zeit brauchen. Serieller Overhead begrenzt das nach Amdahl. MapReduce gibt jedem Reducer etwa 1/N des Schlüsselraums; brauchen einzelne Schlüssel viel länger, bestimmt die längste Aufgabe die Gesamtzeit. Abhilfe laut Paper: eigene Partitionsfunktion oder die Schlüssel anders ausgeben (bei CloudBurst die Kopien von Folie 21).
- Amdahl-Überschlag (eigene Rechnung, frühere Backup-Folie): Speedup mit n-facher Parallelität = 1 / (f + (1 − f)/n). Aus 4× Kernen und 3,5× Tempo folgt f + (1 − f)/4 = 1/3,5, also f ≈ 0,048. Knapp 5 % des 24-Kern-Laufs skalieren nicht mit. Hochgerechnet: 192 Kerne brächten rund 6× statt 8×, 384 Kerne rund 9× statt 16×, mehr als 1/f ≈ 21× gegenüber 24 Kernen ist nie drin. Folgerung: Besseres Load-Balancing bringt mehr als weitere Rechner. Vorsicht: ein Messwert, und f bleibt bei nachjustierten Reducer-Zahlen nicht exakt konstant.
- Wahl der Instanz (frühere Backup-Folie, Paper Abschnitt 4): Erster Cloud-Test mit je 24 Kernen auf drei Systemen: 24 Small-Instanzen 3.805 s, lokaler Cluster 1.921 s, 12 High-CPU-Medium-Instanzen 1.667 s (Hadoop 0.17.0, Mittel aus drei Läufen). Small: ein virtueller Kern, etwa ein 1,0 bis 1,2 GHz Xeon von 2007, 0,10 $ pro Stunde. High-CPU Medium: zwei virtuelle Kerne, etwa fünffache Gesamtleistung, 0,20 $ pro Stunde. Deshalb lief der Skalierungstest auf High-CPU Medium.
- Kosten (eigene Rechnung): 96 Kerne = 48 Instanzen × 0,20 $ = 9,60 $ pro Stunde, der Lauf dauert rund 8 Minuten. Dazu kommen Hochfahren und Datenupload, die im Paper nicht beziffert sind. Laut Paper kann der erste Upload großer Daten lange dauern; Amazon spiegelte damals Teile von Ensembl und GenBank kostenlos in EC2. EC2 bot fünf Klassen von VMs für 0,10 $ bis 0,80 $ pro Stunde (Abschnitt 1.1).
- Einschränkung offen sagen: Die Messung gilt für Chromosom 22, knapp 2 % des Genoms, und für das größte k, bei dem CloudBurst am besten aussieht (Folie 37, Frage 3).
- Merksatz 3: „Mehr Rechner bringen fast linear mehr Tempo: aus 14 Stunden werden 8 Minuten.“

**Quellen**

Schatz (2009), Abschnitt 1.1 (linearer Speedup, Amdahl, 1/N, Partitionsfunktion, EC2), Abschnitt 4 (Amazon Cloud Results) und Fig. 5. Krishnaprasad (2001), J. Comput. Small Coll. 17, 288–293.
Nicht aus dem Paper: Amdahl (1967), AFIPS Conference Proceedings 30, 483–485. Abgelesene Werte, Amdahl-Überschlag und Kosten: eigene Rechnungen.

---

### Folie 29 · Fazit (Trenner) (NEU)

**Sprechtext**

Fünfter und letzter Teil: Was bleibt davon?

---

### Folie 30 · Fazit: drei Dinge zum Mitnehmen

**Sprechtext**

Zurück zur Frage vom Anfang: Wie wird die Suche über 100-mal schneller, ohne einen Treffer zu verlieren?

Erstens, nichts verlieren: das Schubfachprinzip. Wer einen Read in k + 1 Blöcke teilt und jeden Block exakt sucht, findet jedes Alignment mit höchstens k Fehlern.

Zweitens, verteilen: Der Seed wird zum Schlüssel. Map schneidet Seeds aus Reads und Referenz, der Shuffle wirkt als verteilte Hashtabelle, und Reduce prüft die Kandidaten.

Drittens, schneller werden: Weil jeder Seed unabhängig bearbeitet wird, bringen mehr Rechner fast linear mehr Tempo. 96 Kerne in der Cloud machen aus über 14 Stunden rund 8 Minuten.

Die Antwort in einem Satz steht unten: Mit garantierten Ankern suchen und die Prüfarbeit nach Seeds auf viele Rechner verteilen.

Am stärksten ist CloudBurst dort, wo viele Fehler erlaubt sind und alle Treffer gebraucht werden. Das Paper selbst nennt es eine Ergänzung zu den schnellen BWT-Alignern. Heute rechnet man meist mit diesen BWT-Alignern, und für verteilte Verarbeitung eher mit Spark. Geblieben ist aber die Idee, Genomdaten als Big-Data-Problem zu verteilen.

CloudBurst hat gezeigt, dass Gründlichkeit beim Read-Mapping keine Frage der Geduld sein muss, sondern eine Frage der Rechnerzahl.

Übergang: Damit bin ich am Ende und freue mich auf Fragen.

**Hintergrund**

- Kernaussage: die drei Merksätze wiederholen und die Leitfrage beantworten.
- Wortlaut des Papers (Abschnitt 5, geprüft): CloudBurst ist „complementary to new BWT-based aligners that excel at quickly reporting a small number of alignments per read“.
- Heute (meine Einordnung): Den Alltag bestimmen BWT-Aligner wie Bowtie und BWA, mit kompaktem Index und sehr schnell, wenn wenige Fehler erlaubt sind und der beste Treffer reicht. Reads sind heute länger und gepaart. Für verteilte Datenverarbeitung nimmt man meist Spark statt Hadoop MapReduce. Aus derselben Arbeitsgruppe kam kurz darauf Crossbow: Bowtie und ein SNP-Caller auf Hadoop.
- Schlusssatz vorher festlegen und auswendig können. Der Satz oben ist ein Vorschlag aus dem alten Plan.
- Zeit laut Vortragsplan: 1:15, Ende bei 23:30 (die Zeiten im Plan beziehen sich noch auf die alte Foliennummerierung).

**Quellen**

Paper: Schatz (2009), Abstract und Abschnitt 5. Langmead et al. (2009), Genome Biology 10, R25 (Bowtie). Langmead, Schatz et al. (2009), Genome Biology 10, R134 (Crossbow).
Nicht aus dem Paper: Li & Durbin (2009), Bioinformatics 25(14), 1754–1760 (BWA). Langmead & Salzberg (2012), Nature Methods 9, 357–359 (Bowtie 2). Alser et al. (2021), Genome Biology 22, 249 (Stand der Aligner). Goodwin et al. (2016), Nature Reviews Genetics 17, 333–351 (längere und gepaarte Reads). Zaharia et al. (2016), CACM 59(11), 56–65 (Spark).

---

### Folie 31 · Quellen (NEU)

**Sprechtext**

Hier die wichtigsten Quellen. Alles, was nicht aus dem Paper stammt, ist in meinen Notizen einzeln belegt. Ich freue mich auf eure Fragen.

**Hintergrund**

- Diese Folie bleibt während der Diskussion stehen. Antworten auf erwartbare Fragen: Folie 37.
- Dean & Ghemawat (2008, CACM) ist die Zeitschriftenfassung des OSDI-Beitrags von 2004, den die Notizen für Combiner, Partitionierung und Sortieren zitieren.
- Landau & Vishkin (1986, STOC) steht so im Paper; die Zeitschriftenfassung ist Landau & Vishkin (1989), Journal of Algorithms 10(2), 157–169.
- Weitere Literatur, die in den Notizen zitiert wird (falls jemand nachfragt): Langmead, Schatz et al. (2009), Genome Biology 10, R134 (Crossbow). Ghemawat et al. (2003), The Google File System, SOSP 2003. Wang et al. (2008), Nature 456, 60–65. Levenshtein (1966), Soviet Physics Doklady 10(8), 707–710. Ukkonen (1985), Information and Control 64, 100–118. Navarro (2001), ACM Computing Surveys 33(1), 31–88. Li & Homer (2010), Briefings in Bioinformatics 11(5), 473–483. Shvachko et al. (2010), IEEE MSST 2010, 1–10. Li & Durbin (2009), Bioinformatics 25(14), 1754–1760.

---

### Folie 32 · Backup (Trenner) (NEU)

**Sprechtext**

(Nur bei Fragen zeigen.) Ab hier kommen Folien für die Diskussion.

---

### Folie 33 · Backup: Hadoop und HDFS

**Sprechtext**

Hadoop liefert mehr als map und reduce. Große Dateien werden im verteilten Dateisystem HDFS in Blöcke zerlegt, und jeder Block liegt auf drei Rechnern. So lesen viele Platten parallel, und ein Ausfall kostet keine Daten. Ein zentraler NameNode weiß nur, welcher Block wo liegt, gelesen wird direkt von den Rechnern.

Hadoop startet jeden Map-Task möglichst auf einem Rechner, der seinen Block schon hat. Verschickt wird also das Programm, nicht die Daten. Bei CloudBurst kommen Reads und Referenz als SequenceFiles ins HDFS. Die Ladezeit ist in den Messungen nicht enthalten.

**Hintergrund**

- Titelvorschlag statt „was zu hadoop?“: „HDFS speichert jeden Block dreimal, Hadoop rechnet bei den Daten“.
- Antwort auf die erste Frage der Folie, „Wie wird das File-System genutzt?“: Bei CloudBurst werden die FASTA-Dateien in binäre SequenceFiles umgewandelt und ins HDFS kopiert, die Referenz in 65-kb-Stücken mit 1 kb Überlappung. Die Mapper lesen ihre Splits aus dem HDFS, möglichst lokal. Die Zwischenergebnisse der Mapper liegen nicht im HDFS, sondern auf der lokalen Platte; die Reducer holen sie im Shuffle. Erst die Endergebnisse, die Alignments, kommen wieder ins HDFS. Die Ladezeit ist ausgenommen, weil sie für alle Läufe gleich war und die Daten mehrfach genutzt wurden.
- Antwort auf die zweite Frage, „Wie wird MapReduce dadurch schneller und effizienter?“: Erstens lesen viele Platten gleichzeitig, die Gesamt-I/O übertrifft eine einzelne Platte bei weitem. Zweitens rechnet Hadoop dort, wo die Daten liegen („data aware“), statt sie übers Netz zu holen. Drittens machen die Kopien den Betrieb auf billiger Hardware sicher, und ausgefallene Tasks werden automatisch neu gestartet. Für CloudBurst kommt dazu: Kein Rechner muss den ganzen Index im RAM halten, und ein einziger Durchlauf über Referenz und Reads genügt.
- Laut Paper (Abschnitt 1.1): MapReduce ist für Daten gedacht, die weit über den RAM hinausgehen. Zwischenergebnisse werden über Dateien ausgetauscht, das könnte ein Engpass sein. Deshalb hat Google das Google File System (GFS) gebaut: Blöcke von standardmäßig 64 MB, auf standardmäßig drei Platten repliziert. Hadoop und HDFS sind die Open-Source-Versionen von MapReduce und GFS, in Java, unterstützt von Amazon, Yahoo, Google, IBM und anderen. Entwickler schreiben nur map und reduce. Im Einsatz auf Clustern mit über 10.000 Knoten und Petabytes, unter anderem für jedes Yahoo-Suchergebnis. Rekord: 1 TB (10 Mrd. Datensätze à 100 Byte) in 209 s auf 910 Rechnern.
- Cloud (laut Paper): Hadoop wird zum De-facto-Standard für Cloud-Computing, wo man Rechenleistung bei Bedarf mietet, etwa um lokale Ressourcen für große oder eilige Aufgaben zu ergänzen. EC2 hatte Zehntausende VMs in fünf Klassen zu 0,10 $ bis 0,80 $/h, dazu vorkonfigurierte Images und Startskripte für Hadoop-Cluster. Der erste Upload großer Daten kann dauern, danach ist die Bandbreite zwischen den Knoten hoch. Amazon spiegelte Ensembl und GenBank ohne Speicherkosten.
- Vorteile laut Paper (Abschnitt 5): Skalierbarkeit, Redundanz, automatische Überwachung und Neustart, schneller verteilter Dateizugriff. Kein Rechner muss den ganzen Index im RAM halten, ein Durchlauf genügt. Andere Algorithmen der Bioinformatik könnten ähnlich profitieren; solche massiv parallelen Anwendungen würden laut Paper Analysen bezahlbar machen, die sonst unmöglich wären.
- HDFS im Detail (nicht aus dem Paper, Shvachko et al. 2010): Blockgröße pro Datei wählbar, typisch 128 MB. Der NameNode hält Verzeichnisbaum und Zuordnung Block → DataNodes im RAM und speichert selbst keine Inhalte. DataNodes melden sich alle 3 s per Heartbeat; nach 10 min ohne Heartbeat gilt ein Rechner als ausgefallen, und fehlende Kopien werden neu angelegt. Lesen: Der Client fragt den NameNode und liest direkt vom nächstgelegenen DataNode, so wird der NameNode kein Daten-Flaschenhals. Platzierung: erste Kopie auf dem schreibenden Rechner, zweite und dritte auf zwei Rechnern in einem anderen Rack, nie zwei auf demselben. Eine Datei hat nur einen Schreiber und wird danach nur gelesen oder ergänzt. Das passt zu Reads und Referenz.

**Quellen**

Paper: Schatz (2009), Abschnitt 1.1, 2, 3, 5.
Nicht aus dem Paper: Shvachko, Kuang, Radia, Chansler (2010), IEEE MSST 2010, 1–10. Ghemawat, Gobioff, Leung (2003), SOSP 2003, 29–43. Dean & Ghemawat (2004), OSDI 2004, Abschnitt 3.1.

---

### Folie 34 · Backup: Combiner (NEU)

**Sprechtext**

Ein Combiner ist ein kleiner Reduce-Schritt direkt nach dem Map, noch im Speicher des Mappers. Er fasst Werte mit gleichem Schlüssel zusammen, bevor sie übers Netz gehen.

Im Zählbeispiel: Liest ein Mapper GAGA, erzeugt er zweimal (GA, 1). Der Combiner macht daraus (GA, 2), und der Reducer addiert Teilsummen statt Einsen. Das spart Daten im Shuffle.

Das geht nur, wenn das Ergebnis auch aus Teilmengen stimmt. Deshalb nutzt CloudBurst den Combiner nur in der optionalen zweiten Phase, dem Filter-Job: Dort behält er pro Read die zwei besten Alignments.

**Hintergrund**

- Antwort auf den Folientitel „Combine (Backup?)“: Ja, als Backup behalten. Der Combiner gehört zu den Grundlagen, die der Vortrag abdecken soll, und im Hauptteil wird er nur in einem Satz erwähnt (Folie 15 und 22). Titelvorschlag: „Ein Combiner fasst Werte schon vor dem Shuffle zusammen“.
- Die Aussage der Folie „Combine nur für die optionale 2. Phase möglich“ stimmt: Das Paper nennt einen Combiner nur im Filter-Job (Abschnitt 2.4).
- Warum nicht im Haupt-Job (meine Folgerung, das Paper sagt es nicht): Der Reducer braucht für R × Q alle Vorkommen eines Seeds aus Referenz und Reads. Ein einzelner Mapper sieht davon nur einen Ausschnitt und kann nichts zusammenfassen, ohne Paare zu verlieren.
- Bedingung: Der Combiner sieht nur die Werte seines eigenen Mappers. Das Ergebnis muss trotzdem stimmen, das klappt, wenn die Operation assoziativ und kommutativ ist, etwa Summe, Maximum oder „die zwei Besten“. Laut Paper sind Combiner deshalb nicht in jeder Anwendung möglich. Hadoop darf ihn keinmal, einmal oder mehrmals aufrufen.
- Zählbeispiel in Zahlen: Statt sechs Paaren gehen vier in den Shuffle (eigenes Beispiel).
- Die Reduce-Funktion muss laut Paper kommutativ sein, weil die Reihenfolge der Werte in der Liste nicht feststeht.
- Wie der Combiner im Filter-Job arbeitet und warum das Ergebnis gleich bleibt: Folie 22.

**Quellen**

Schatz (2009), Abschnitt 1.1 (Combiner am k-mer-Beispiel) und 2.4 (Combiner im Filter-Job).
Nicht aus dem Paper: Dean & Ghemawat (2004), OSDI 2004, 137–150, Abschnitt 4.3. Lin & Dyer (2010), Data-Intensive Text Processing with MapReduce, Morgan & Claypool, Abschnitt 2.4 und 3.1. White (2009), Hadoop: The Definitive Guide, Kapitel 2. Dass der Haupt-Job keinen Combiner haben kann, ist meine Folgerung.

---

### Folie 35 · Backup: Andere Seed-and-Extend-Verfahren

**Sprechtext**

Allen Verfahren gemeinsam ist: erst exakte Teilstücke finden, dann nur dort genau vergleichen. Sie unterscheiden sich in drei Punkten.

Was indiziert wird: BLAST indiziert die Referenz, RMAP die Blöcke der Reads.
Die Form der Seeds: SOAP, MAQ und ZOOM nutzen Spaced Seeds mit Lücken.
Ob überhaupt gehasht wird: Bowtie und BWA nutzen stattdessen einen kompakten BWT-Index der Referenz.

CloudBurst gehört zur RMAP-Familie. Neu ist nicht die Suche, sondern dass der Shuffle die Hashtabelle ersetzt.

**Hintergrund**

- Die Folie ist noch ein Platzhalter mit leerer Tabelle. Vorschlag: Titel „Seed-and-Extend gibt es in vielen Varianten“ und die Tabelle mit den Zeilen unten füllen. Die Zeile „Ein Seed wie AAAAAAA würde einen einzelnen Reducer lahmlegen“ gehört zu Folie 21, „Kritische Fragen direkt beantworten“ zu Folie 37.
- Varianten:
  - BLAST: Hashtabelle über alle k-mere der Referenz, Extend mit Smith-Waterman im Band, also mit Lücken.
  - RMAP: Hashtabelle über die k + 1 Blöcke jedes Reads, danach einmal über die Referenz. Extend zählt Mismatches.
  - SOAP, MAQ, ZOOM: Spaced Seeds, also Muster, bei denen einzelne Positionen ignoriert werden (z. B. 1101011, erfundenes Beispiel). Vorteil laut Paper: längere Seeds bei gleicher Sensitivität. Nachteil: Für volle Sensitivität braucht man mehrere Muster. Extend zählt Mismatches, SOAP erlaubt alternativ eine zusammenhängende Lücke.
  - MUMmer: Suffixbäume, exakte Treffer als Anker für längere ungenaue Alignments.
  - Bowtie, BWA, SOAP2: BWT-Index der Referenz statt Hashtabelle, Fehler per Backtracking.
  - CloudBurst: wie RMAP, aber der Shuffle ist die Hashtabelle. Extend mit Mismatches oder Landau-Vishkin.
- Qualitätswerte: RMAPQ, MAQ, ZOOM und Bowtie gewichten Fehler mit den Qualitätswerten und sind am 3'-Ende nachsichtiger. CloudBurst nutzt keine.
- BWT kurz erklärt (frühere Backup-Folie): Alle zyklischen Rotationen des Texts mit Endzeichen $ sortieren und die letzte Spalte nehmen. Beispiel: GACGACT$ ergibt TGGAA$CC. Die Transformation ist umkehrbar und gut komprimierbar. FM-Index: BWT plus zwei kleine Zählstrukturen. Man sucht ein Muster rückwärts, Zeichen für Zeichen. Beispiel GAC: Zeilen mit C (5, 6), dann AC (2, 3), dann GAC (6, 7). Zwei Zeilen heißt, GAC kommt zweimal vor. Jeder Schritt ist eine Zählabfrage, unabhängig von der Genomlänge, die Treffer bilden immer einen zusammenhängenden Block. Ein exaktes Muster der Länge m kostet O(m).
- Fehler per Backtracking: An einer Stelle eine andere Base probieren und weitersuchen. Jeder erlaubte Fehler vervielfacht die Pfade. Deshalb extrem schnell bei wenigen Fehlern und deutlich langsamer bei vielen Fehlern oder „alle Treffer“.
- Vergleich CloudBurst gegen Bowtie (2009), jeweils CloudBurst / Bowtie:
  - Index: keiner, die Seeds werden in jedem Lauf sortiert / FM-Index, einmal gebaut.
  - Speicher: verteilt auf den Cluster / rund 1,3 GB für das menschliche Genom.
  - Fehler: beliebiges k, garantiert / Standard ≤ 2 im 28er-Seed.
  - Treffer: alle oder der beste / Standard einer.
  - Tempo: Stunden → Minuten im Cluster / über 25 Mio. Reads pro CPU-Stunde.
- Bowtie-Zahlen geprüft (30.11.2026 über Europe PMC und PMC): Das Abstract nennt „more than 25 million reads per CPU hour“ und „a memory footprint of approximately 1.3 gigabytes“ für das menschliche Genom, ohne Read-Länge. Im Text steht, dass Bowtie 35-bp-Reads mit über 25 Mio. Reads pro CPU-Stunde kartiert, laut Paper mehr als 35× schneller als Maq und 300× schneller als SOAP.
- Bowtie-Standardwerte laut Handbuch: -l 28, -n 2, -k 1. Die Optionen --best und -a machen es langsamer. Das deckt sich mit dem CloudBurst-Paper.
- Vorsicht: Die Zahlen gelten für unterschiedliche Fehlerzahlen und Ausgabemodi. Sie zeigen Größenordnungen, sind aber kein direkter Vergleich.
- Warum hat sich CloudBurst nicht durchgesetzt? Für den Normalfall (wenige Fehler, ein bester Treffer) reicht ein BWT-Aligner auf einem einzigen Rechner. Das Paper nennt CloudBurst selbst eine Ergänzung.

**Quellen**

Paper: Schatz (2009), Abschnitt 1, 1.2 und 5. Darin zitiert: Altschul et al. (1990), J. Mol. Biol. 215, 403–410. Smith et al. (2008), BMC Bioinformatics 9, 128. Lin et al. (2008), Bioinformatics 24, 2431–2437. Kurtz et al. (2004), Genome Biology 5, R12. Langmead et al. (2009), Genome Biology 10, R25. Li, R. et al. (2008), Bioinformatics 24, 713–714 (SOAP). Li, H. et al. (2008), Genome Research 18, 1851–1858 (MAQ).
Nicht aus dem Paper: Li & Homer (2010), Briefings in Bioinformatics 11(5), 473–483. Ma, Tromp & Li (2002), Bioinformatics 18(3), 440–445 (PatternHunter, Spaced Seeds). Burrows & Wheeler (1994), SRC Research Report 124. Ferragina & Manzini (2000), FOCS 2000, 390–398 (FM-Index). Bowtie-Kennzahlen: Langmead et al. (2009), Abstract und Ergebnisteil. Bowtie-Handbuch: bowtie-bio.sourceforge.net/manual.shtml. Li & Durbin (2009). Das Beispiel GACGACT$ ist ein eigenes.

---

### Folie 36 · Backup: 24 getrennte RMAP-Läufe schaffen 12× bis 29×

**Sprechtext**

Genau das hat das Paper getestet: Die 7 Millionen Reads wurden in 24 Dateien mit je 294.000 Reads geteilt, und jede wurde einzeln mit RMAP gegen Chromosom 22 kartiert. Je nach k kamen 12× bis 29× heraus. Das ist bei kleinem k klar besser als CloudBurst und bei k = 4 etwa gleichauf.

Der Haken: Die Teile laufen unterschiedlich lange, und der Speedup hängt an der langsamsten Datei. Aufteilen, Starten und Überwachen sind nicht mitgezählt. Es gibt keinen Lastausgleich und keinen Neustart bei Ausfällen. Außerdem braucht jeder Rechner die ganze Referenz als Index im Speicher.

**Hintergrund**

- Wofür: für die naheliegende Frage, warum man nicht einfach die Reads aufteilt und RMAP mehrfach startet.
- Messwerte (Paper, Abschnitt 3, letzter Absatz, geprüft), Laufzeiten der einzelnen Dateien und Speedup: k = 0: 18–41 s, 12×. k = 1: 26–67 s, 14×. k = 2: 34–98 s, 16×. k = 3: 132–290 s, 21×. k = 4: 1.379–1.770 s, 29×. Die Laufzeiten schwankten laut Paper je nachdem, welche Reads in einer Datei lagen.
- Der Overhead fürs Aufteilen, Remote-Starten und Überwachen ist nicht eingerechnet, ideal wären also 24×.
- Über 24× bei k = 4: Laut Paper war die Summe nach dem Aufteilen kleiner als ein Lauf am Stück, vermutlich weil RMAP mit weniger Reads den Cache besser nutzt.
- Ehrliche Lesart: Bei kleinem k und kleiner Referenz ist die einfache Aufteilung überlegen, weil sie keinen Shuffle der Referenz braucht (12× gegen 2×).
- Fazit des Papers: Das Ad-hoc-Schema funktioniert mit ähnlichen Speedups, erreicht aber meist keine lineare Beschleunigung, weil es keinen Lastausgleich hat. Es ist außerdem anfälliger, weil ihm die Hadoop-Vorteile fehlen: datennahe Planung, Überwachung und Neustart, schnelles Dateisystem.
- Was sind die Vorteile von CloudBurst bzw. Hadoop? Lastausgleich über Seeds und Redundanz. Fehlertoleranz und automatischer Neustart. Datennahe Planung und verteiltes Dateisystem. Kein Rechner braucht den ganzen Index im RAM. Ein einziger Durchlauf über die Daten. Man schreibt nur map und reduce.
- Die CloudBurst-Werte im Diagramm sind aus Fig. 4 abgelesen.

**Quellen**

Schatz (2009), Abschnitt 3, letzter Absatz, und Fig. 4.

---

### Folie 37 · Backup: Fragen direkt beantworten

**Sprechtext**

Kein vorbereiteter Text. Bei den Fragen 1, 3, 5 und 6 lohnt es sich, die Schwäche selbst zuerst zu benennen.

**Hintergrund: erwartbare Fragen mit Antwort und passender Folie**

Messung und Vergleich

1. Ist der Vergleich mit RMAP überhaupt fair? Nur eingeschränkt. RMAP lief auf einem 64-bit Opteron mit 2,4 GHz, CloudBurst auf 32-bit Xeons mit 3,2 GHz, und die Ladezeit ins HDFS ist herausgerechnet. Das Paper erklärt Speedups über 24× selbst mit Implementierungsunterschieden und zusätzlichem Cache und RAM. Die Zahlen vergleichen zwei Systeme und sind kein sauberer Parallel-Speedup. Sauberer Beleg für die Skalierung: der Cloud-Versuch, 24 gegen 96 Kerne auf derselben Instanz (Folie 24, 26, 28).
2. Spart CloudBurst Rechenarbeit oder nur Wartezeit? Nur Wartezeit. Eigene Rechnung: 96 Kerne mal 8 Minuten sind knapp 13 Kernstunden, RMAP brauchte gut 14 Stunden auf einem Kern. Man tauscht Hardware gegen Zeit (Folie 26).
3. Warum zeigt das Hauptergebnis nur Chromosom 22 und k = 4? Das ist der günstigste Fall: kleine Referenz (knapp 2 % des Genoms) und das größte k, bei dem die Prüfarbeit dominiert. Auf dem ganzen Genom bleibt der Speedup bei rund 11×, und k = 4 brach dort nach 25 Mrd. Alignments wegen voller Platte ab. Das Paper begründet die Wahl nicht; meine Vermutung: Schon für Chromosom 22 braucht RMAP über 14 Stunden, ein serieller Lauf gegen das ganze Genom hätte vermutlich Tage gedauert (Folie 25, 26).
4. 24 getrennte RMAP-Läufe schaffen 12× bis 29×. Wozu dann Hadoop? Bei kleinem k ist die einfache Aufteilung auf Chromosom 22 tatsächlich schneller (12× gegen 2×). Für Hadoop sprechen laut Paper Lastausgleich, Neustart bei Ausfällen und datennahe Planung, außerdem braucht kein Rechner den ganzen Index im RAM. Die Ad-hoc-Zahlen enthalten keinen Aufwand für Aufteilen, Starten und Überwachen (Folie 36).
5. Ist „nahezu linear“ bei vier Messpunkten nicht übertrieben? Die Aussage stützt sich auf 24 bis 96 Kerne mit Faktor 3,5 statt 4, und für jede Clustergröße wurden Reducer-Zahl und Redundanz von Hand nachjustiert. Eigene Amdahl-Schätzung: Knapp 5 % skalieren nicht, mehr als etwa 21× gegenüber 24 Kernen wäre nie drin (Folie 28).
6. Der Indel-Modus wurde nie gemessen. Woher weißt du, dass er taugt? Aus dem Paper nicht. Die Zahl der Kandidaten ist dieselbe, nur kostet jeder O(k · m) statt O(m). Die Reduce-Phase würde also um einen Faktor in der Größenordnung von k teurer. Das ist eine Erwartung, kein Beleg (Folie 20).

Algorithmus und Garantie

7. Findet CloudBurst wirklich alles, auch mit Indels? Ja. Bei höchstens k Unterschieden bleibt einer der k + 1 Blöcke exakt, er liegt mit Indels nur verschoben in der Referenz. Weil die Referenz jedes Fenster emittiert, wird er trotzdem gefunden (Baeza-Yates & Perleberg 1992; Folie 9).
8. 36 durch 5 geht nicht auf. Geht mit der übrigen Base die Garantie verloren? Nein. Die fünf Blöcke decken 35 Basen ab, und vier Fehler können höchstens vier Blöcke treffen. Fällt ein Fehler auf die 36. Base, bleiben sogar zwei Blöcke exakt (Folie 9).
9. Verändert die zufällige Verteilung der Low-Complexity-Seeds das Ergebnis? Nein. Jede Kopie enthält alle Referenz-Vorkommen, und jedes Read-Vorkommen geht an genau eine Kopie. Jedes Paar wird weiterhin genau einmal geprüft. Der Preis sind mehr Daten im Shuffle (Folie 21).
10. Und andere Wiederholungen wie ACACAC? Die behandelt das Paper nicht, ausgeglichen werden nur Seeds aus einer einzigen Base. Genau das nennt es als Hauptgrund, warum die großen Cluster nicht perfekt skalieren. Allgemeiner Lastausgleich, etwa über Stichproben der Schlüsselverteilung, wäre eine Erweiterung (meine Einordnung; Folie 21, 28).
11. Woher kommt die Laufzeitformel, und stimmt die Zufallsannahme? Die Formel ist meine Herleitung aus den Bausteinen des Papers, das Paper selbst gibt keine an. Die Zufallsannahme unterschätzt echte Genome deutlich: Bei k = 0 sagt sie praktisch null Zufallstreffer voraus, gemessen wurden 771 Mio. perfekte Treffer. Die Form stimmt trotzdem: linear in den Reads, steil in k (Folie 27).

Design und Einordnung

12. Warum wird die ganze Referenz in jedem Lauf neu zerlegt statt einmal indiziert? Das ist die größte Schwäche des Entwurfs. MapReduce kennt keinen bleibenden Index, deshalb fällt der Sockel jedes Mal an und dominiert bei kleinem k. Das Paper rät, mehr Reads pro Lauf zu kartieren. Sein Gegenargument: ein einziger Durchlauf, und kein Rechner braucht den Index im Speicher (Folie 26, 27).
13. Wer braucht 771 Mio. oder 25 Mrd. Alignments? Die meisten Analysen nicht, für die SNP-Suche reicht das eindeutig beste Alignment pro Read. Dafür gibt es den Filter-Job. Das Paper stellt CloudBurst ausdrücklich als Ergänzung zu den BWT-Alignern dar, für Fälle mit vielen Fehlern oder allen Treffern (Folie 22, 30).
14. Warum hat sich das nicht durchgesetzt? Weil BWT-Aligner für den Normalfall reichen: wenige Fehler, ein bester Treffer, kompakter Index auf einem einzelnen Rechner. Bowtie schafft laut Abstract über 25 Mio. Reads pro CPU-Stunde mit rund 1,3 GB Speicher (im Text: 35-bp-Reads; geprüft). Aus derselben Gruppe kam danach Crossbow, also Bowtie auf Hadoop (Folie 35).
15. Warum MapReduce und nicht MPI? MPI wäre vermutlich schneller, weil der Shuffle über Platte und Netz entfällt (meine Einschätzung). Dafür muss der Entwickler Kommunikation, Lastverteilung und Ausfälle selbst behandeln. Genau das nennt das Paper als Vorteil von MapReduce.
16. Was fehlt für den heutigen Einsatz? Qualitätswerte und Paired-End-Reads, beides nennt das Paper als Future Work. Getestet wurde nur ein Datensatz mit 36-bp-Reads. Für verteilte Verarbeitung nimmt man heute meist Spark, wo sich die Referenz-Seeds im Speicher halten ließen.

Weitere Kurzantworten

- Warum alle Fenster der Referenz, aber nur Blöcke der Reads? Der fehlerfreie Block kann an jeder Genomposition beginnen. Beim Read reicht die Zerlegung, das spart Paare (Folie 17).
- Wie werden doppelte Treffer verhindert? Nur der exakte Seed mit dem kleinsten Offset meldet das Alignment, jeder Reducer entscheidet lokal über die Flanken (Folie 19).
- Würde man das heute mit Spark bauen? Möglich. Der Vorteil wäre, die Referenz-Seeds im Speicher zu halten und für mehrere Read-Pakete wiederzuverwenden. Das Shuffle-Volumen pro Paket bleibt.
- Was kostet ein Lauf? 48 Instanzen × 0,20 $ ≈ 10 $ pro Stunde, der Lauf dauert 8 min, dazu Start und Upload (eigene Rechnung; Folie 28).
- Wie berechnet man die Edit-Distanz? Per DP in O(m · n) (Folie 10, 11).
- Wie arbeitet Landau-Vishkin, und wie nutzt CloudBurst ihn? Nur 2k + 1 Diagonalen, pro Diagonale und Fehlerzahl die weiteste Position, O(k · m). Im Reducer vom Seed aus nach links und rechts (Folie 10 und 20).
- Wie funktioniert der Shuffle als Hashtabelle? hash(Seed) mod R wählt den Reducer, dort wird sortiert, gleiche Seeds stehen hintereinander (Folie 19).
- Was liefert Hadoop außer map und reduce? HDFS mit drei Kopien je Block, Rechnen bei den Daten und Neustart von Tasks (Folie 33).
- Was ist ein Combiner? Ein Vorab-Reduce im Mapper, in CloudBurst nur im Filter-Job (Folie 34).
- Schlimmster Fall der Laufzeit? Alles in einem Seed, dann L · 2(k+1) · n Paare, so teuer wie Durchprobieren (Folie 27).
- Welche anderen Seed-and-Extend-Verfahren gibt es? Hash über Referenz oder Reads, Spaced Seeds, Suffixbaum, BWT (Folie 35).
- Nutzt CloudBurst Basenqualitäten oder Paired-End-Reads? Nein, beides Future Work (Folie 24).

Ideen für eigene Backup-Folien (wo die Antwort Zahlen oder ein Bild braucht)

- Fairness des Vergleichs (Fragen 1 und 2): Inhalt steht in der Notiz zu Folie 26.
- Ganzes Genom (Fragen 3 und 12, mit Fig. 3A neu gezeichnet): Inhalt in den Notizen zu Folie 25 und 26.
- BWT in Kürze (Frage 14): Inhalt in der Notiz zu Folie 35.
- Optional das Schubfachprinzip mit Indels (Frage 7): Inhalt in der Notiz zu Folie 9.
- Ein Satz reicht bei: der übrigen 36. Base, anderen Wiederholungen, „wer braucht alle Alignments“, MPI, fehlenden Qualitätswerten.

**Quellen**

Wie bei den jeweils genannten Folien. Bowtie: Langmead et al. (2009), Genome Biology 10, R25, Abstract und Ergebnisteil (über Europe PMC und PMC2690996 geprüft).
