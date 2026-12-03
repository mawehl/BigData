# CloudBurst (Schatz 2009): Material für zwei Vortragsfolien

**Paper:** M. C. Schatz, *CloudBurst: highly sensitive read mapping with MapReduce*, Bioinformatics 25(11), 2009, S. 1363–1369.
Seitenangaben in eckigen Klammern beziehen sich auf das Paper.

---

## 0. Wie tief muss man erklären?

| Thema | Empfohlene Tiefe | Warum |
|---|---|---|
| **MapReduce/Hadoop** | 3 Bausteine reichen: *Map* erzeugt Schlüssel-Wert-Paare, *Shuffle* gruppiert alle Werte mit gleichem Schlüssel, *Reduce* verarbeitet jede Gruppe unabhängig. Dazu ein Satz zu dem, was Hadoop „gratis“ mitbringt: verteiltes Dateisystem (HDFS), Scheduling nah an den Daten, Überwachung und automatischer Neustart. | Folie 2 vergleicht ja gerade „Framework“ gegen „von Hand verteilen“. Das Publikum muss wissen, was das Framework übernimmt, aber nicht, wie (JobTracker, Replikationsfaktor, 64-MB-Blöcke usw. weglassen). |
| **RMAP-Hashtabelle** | Ein Satz: RMAP legt die nicht überlappenden Seeds der *Reads* in eine Hashtabelle im Arbeitsspeicher und läuft einmal über die Referenz; jeder Treffer wird zu einem vollständigen Alignment erweitert. | Nötig, um zu verstehen, was CloudBurst ersetzt. Mehr Detail (Hashfunktion, Speicherlayout) bringt für die Kernaussage nichts. |
| **Hash-Join in CloudBurst** | Ein Bild/Schema: Seeds aus Reads **und** Referenz werden als Schlüssel emittiert → Shuffle bringt gleiche Seeds zusammen → Reducer bildet alle Paare Referenz × Read und erweitert sie. Kernsatz: **Der Shuffle übernimmt die Rolle der RMAP-Hashtabelle.** | Das ist die zentrale Idee des Papers. Eine konkrete Hashfunktion gibt es dabei nicht zu erklären: Hadoop verteilt die Schlüssel selbst auf die Reducer. |
| **Schubfachprinzip (Seedlänge m/(k+1))** | Ein Satz, evtl. mit Beispiel: Ein 30-bp-Read mit höchstens 1 Fehler enthält immer 15 Basen am Stück ohne Fehler. | Erklärt, warum nicht überlappende Seeds genügen und warum höhere Sensitivität (größeres k) kürzere Seeds und damit viel mehr Arbeit bedeutet. |
| **Weglassen** | 2-Bit-Kodierung, Landau–Vishkin im Detail, MerInfo-Tupel, Combiner, EC2-Instanztypen | Für keine der beiden Folienfragen relevant. |

---

## 1. Folie 1: Konkreter Beitrag und Einschränkungen

### 1.1 Kontext (1–2 Sätze für die Einleitung)

- NGS-Geräte liefern Millionen kurzer Reads (25–250 bp), die auf ein Referenzgenom gemappt werden müssen, mit wenigen erlaubten Unterschieden [S. 1363].
- Gängige Mapper (BLAST, SOAP, MAQ, RMAP, ZOOM) nutzen *seed-and-extend* und laufen auf **einem** Rechner. Folge: lange Laufzeiten oder eingeschränkte Sensitivität [S. 1363].
- Schnelle BWT-Mapper (Bowtie, BWA, SOAP2) erlauben im Standardmodus höchstens 2 Unterschiede am Read-Anfang und melden nur einen zufälligen Treffer pro Read [S. 1365].

### 1.2 Was NICHT neu ist

- Seed-and-extend-Strategie und Seedwahl wie in **RMAP** (nicht überlappende k-mere der Reads, Länge s = m/(k+1)) [S. 1365–1366].
- Schubfachargument nach Baeza-Yates et al. (1992) [S. 1365].
- Gapped Alignment mit dem bekannten **Landau–Vishkin**-k-Differenzen-Algorithmus, O(km) [S. 1366].
- Ausgabe ist absichtlich **identisch zu RMAPM** (RMAP mit Mismatch-Scores) [S. 1363].

### 1.3 Was neu ist (der eigentliche Beitrag)

1. **Read-Mapping als MapReduce-Job formuliert** [S. 1366]
   - *Map:* emittiert (Seed, Info) für **jedes** k-mer der Referenz und für die nicht überlappenden k-mere der Reads (auch Reverse Complement). Die flankierenden Basen werden im Wert mitgeschickt.
   - *Shuffle:* gruppiert nach Seed → findet alle Seeds, die Read und Referenz gemeinsam haben (verteilter Hash-Join).
   - *Reduce:* bildet für jeden Seed alle Paare Referenz × Read und erweitert sie zu vollständigen Alignments (Mismatches oder Indels).
   - Folge: Kein Rechner braucht den ganzen Index im Speicher, kein Reducer braucht Zugriff auf das Genom; Referenz und Reads werden nur einmal gelesen [S. 1366, 1369].
2. **Lokale Duplikaterkennung:** Ein Alignment kann über mehrere Seeds gefunden werden (perfekter Treffer: k+1-mal). Es wird nur behalten, wenn kein Seed mit kleinerem Offset im Read existiert. Keine Abstimmung zwischen Reducern nötig [S. 1366–1367].
3. **Lastverteilung für Seeds geringer Komplexität** (z. B. AAAA): Diese brauchten > 1 h statt < 1 min. Lösung: Referenzvorkommen R-fach als AAAA-0 … AAAA-(R−1) emittieren, Read-Vorkommen zufällig einer Kopie zuordnen. Gleiche Gesamtarbeit, aber auf mehrere Reducer verteilt [S. 1366, 1367].
4. **Best-Hit-Filter** als zweiter MapReduce-Job (Schlüssel = Read-ID), liefert exakt das RMAPM-Ergebnis [S. 1367].
5. **Empirischer Nachweis + Open Source** (cloudburst-bio.sourceforge.net), ausdrücklich als *Vorlage* für die Parallelisierung weiterer Bioinformatik-Algorithmen gedacht [S. 1363, 1369].

### 1.4 Kernzahlen

Setup: 7,06 Mio. Illumina-Reads à 36 bp (1000 Genomes, SRR001113), Referenz NCBI Build 36, bis zu 4 Mismatches; lokaler Cluster mit 12 Knoten / 24 Kernen [S. 1367].

| Ergebnis | Wert | Quelle |
|---|---|---|
| Skalierung mit Anzahl Reads | linear | Fig. 3, S. 1367 |
| Skalierung mit Sensitivität k | superlinear (kürzere Seeds → viel mehr Zufallstreffer) | S. 1367 |
| Speedup vs. RMAP auf 1 Kern (24 Kerne) | 2× bis 33×, je nach k und Referenz | Fig. 4, S. 1368 |
| EC2, 96 Kerne, Chr. 22, k = 4 | > 14 h (RMAP) → ca. 8 min (> 100×) | S. 1368 |
| 96 vs. 24 Kerne | 3,5× schneller (ideal wäre 4×) | Fig. 5, S. 1368–1369 |

### 1.5 Einschränkungen

**Vom Paper selbst genannt:**
- **Overhead bei geringer Sensitivität:** Bei k = 0 frisst das Verteilen und Shufflen über das Netzwerk den Gewinn auf; dann ist RMAP mit seiner Suche im Arbeitsspeicher konkurrenzfähig [S. 1368].
- **Ganzes Genom:** Der Speedup steigt mit k nicht, weil das Emittieren und Shufflen aller Genom-k-mere teuer ist (Abhilfe laut Autor: mehr Reads pro Lauf) [S. 1368].
- **Ausgabeexplosion:** Schon bei 0 Mismatches 771 Mio. perfekte Treffer; der Lauf mit 4 Mismatches gegen das ganze Genom brach nach ca. 25 Mrd. Alignments wegen vollem Plattenplatz ab [S. 1367].
- **Lastungleichgewicht** begrenzt die Skalierung auf großen Clustern; Reducer-Anzahl und Redundanz mussten pro Clustergröße von Hand nachgestellt werden [S. 1368].
- Noch **keine Qualitätswerte** und **keine Paired-End-Reads** (Future Work) [S. 1369].

**Eigene kritische Punkte (nicht im Paper so formuliert):**
- **Vergleichsbasis ist schwach:** Gemessen wird nur gegen RMAP auf einem Kern, nicht gegen Bowtie/BWA.
- **Speedup > 24× ist teilweise Hardware:** RMAP lief auf einem 2,4-GHz-Opteron (8 GB), CloudBurst auf 3,2-GHz-Xeons. Der Autor nennt selbst Implementierungsunterschiede und mehr Cache/RAM/Platten-I/O [S. 1368].
- **Ladezeit ins HDFS** ist aus allen Messungen herausgenommen [S. 1367].
- **Nur einheitlich lange Reads (36 bp)** und nur Mismatch-Experimente; Indels werden unterstützt, aber nicht evaluiert.

### Vorschlag Folientext (Folie 1)

> **Beitrag**
> - Kein neuer Alignment-Algorithmus: RMAP-Seed-and-extend, identische Ergebnisse
> - Neu: Read-Mapping als MapReduce-Job → Shuffle = verteilter Hash-Join über Seeds
> - Lokale Duplikaterkennung + Replikation häufiger Seeds für Lastverteilung
> - Nachweis: linear in #Reads, fast linear in #Kernen; EC2 96 Kerne: 14 h → 8 min
>
> **Einschränkungen**
> - Lohnt sich erst bei hoher Sensitivität (k = 0: Overhead dominiert)
> - Ausgabeexplosion (25 Mrd. Alignments → Platte voll)
> - Nur gegen RMAP (1 Kern, andere Hardware) verglichen, nicht gegen Bowtie/BWA
> - Manuelles Tuning für Lastverteilung nötig

---

## 2. Folie 2: Was bringt MapReduce/Hadoop wirklich gegenüber „RMAP auf mehreren Rechnern“?

### 2.1 Minimal-Erklärung MapReduce/Hadoop (für die Folie)

- Programmierer schreibt nur zwei Funktionen: **map** (Eingabe → Schlüssel-Wert-Paare) und **reduce** (verarbeitet alle Werte eines Schlüssels).
- Das Framework übernimmt: Verteilung auf beliebig viele Rechner, **Shuffle** (Gruppieren nach Schlüssel), verteiltes Dateisystem **HDFS**, Scheduling dort, wo die Daten liegen, **Überwachung und Neustart** ausgefallener Tasks [S. 1364].
- Hadoop = Open-Source-Implementierung; auf Amazon EC2 mit wenig Aufwand nutzbar [S. 1364–1365].

### 2.2 RMAP vs. CloudBurst in einem Satz

- **RMAP:** Hashtabelle über die Read-Seeds im Arbeitsspeicher, einmal über die Referenz scannen [S. 1365].
- **CloudBurst:** Seeds aus Reads *und* Referenz werden emittiert, der **Shuffle ersetzt die Hashtabelle**, die Reducer erweitern die gemeinsamen Seeds [S. 1366].

### 2.3 Das Experiment im Paper: „Ad-hoc-Parallelisierung“ [S. 1368]

- Alle 7 Mio. Reads in **24 Dateien** à 294.000 Reads aufgeteilt, jede Datei mit RMAP separat gegen **Chromosom 22** gemappt.
- Gemessen nur die reine RMAP-Laufzeit, **ohne** Aufteilen, entferntes Starten und Überwachen → ideal wären genau 24×.
- Speedup ergibt sich aus der **langsamsten** Datei.

**Vergleich auf Chromosom 22 (beide 24-fach parallel, Referenz: RMAP seriell auf 1 Kern):**

| Mismatches k | Ad hoc: Laufzeit je Datei | Ad hoc: Speedup | CloudBurst: Speedup (aus Fig. 4 abgelesen, ca.) |
|---|---|---|---|
| 0 | 18–41 s | **12×** | ~2× |
| 1 | 26–67 s | **14×** | ~3× |
| 2 | 34–98 s | **16×** | ~4× |
| 3 | 132–290 s | **21×** | ~11× |
| 4 | 1379–1770 s | **29×** | ~26× |

Hinweise zur Tabelle:
- Die CloudBurst-Werte sind aus dem Balkendiagramm (Fig. 4) abgelesen und daher nur Näherungen; das Paper nennt sie nicht als Zahlen.
- Die 29× bei k = 4 liegen über dem Ideal von 24×. Erklärung des Autors: bessere Cache-Nutzung von RMAP mit weniger Reads.
- Das Paper sagt selbst: die Ad-hoc-Lösung *„works well with speedups similar to CloudBurst“* [S. 1368]. Laut den Zahlen ist sie auf Chr. 22 bei **jedem** k sogar mindestens gleich gut, bei kleinem k deutlich besser. Allerdings ist ihr Verwaltungs-Overhead nicht mitgemessen, der von CloudBurst schon.
- Auf welcher Hardware die 24 Ad-hoc-Läufe liefen, gibt das Paper nicht an.

### 2.4 Die Argumente des Papers für MapReduce

1. **Lastverteilung:** Die Ad-hoc-Lösung erreicht meist keinen linearen Speedup, *„because it makes no special considerations for load balance“*. Welche Reads in einer Datei landen, bestimmt deren Laufzeit; die langsamste Datei bremst alles [S. 1368].
2. **Robustheit/Infrastruktur:** Die Ad-hoc-Lösung sei „fragiler“, weil ihr die Hadoop-Vorteile fehlen: Scheduling nah an den Daten, Überwachung und Neustart, leistungsfähiges verteiltes Dateisystem [S. 1368, 1369].
3. **Speicher und I/O:** Kein Rechner braucht den ganzen Index im Speicher; Referenz und Reads werden nur einmal gelesen [S. 1369].
4. **Skalierung in die Cloud:** Hadoop ist de-facto-Standard für Cloud Computing; Rechenleistung lässt sich nach Bedarf mieten (EC2) [S. 1365].
5. **Übertragbarkeit:** Jeder hashtabellenbasierte Seed-and-extend-Algorithmus (BLAST, SOAP, MAQ, ZOOM) ließe sich so umsetzen [S. 1369].

### 2.5 Kritische Einordnung (für die Diskussion im Vortrag)

- **Kein Geschwindigkeitsvorteil nachgewiesen:** Auf Chr. 22 ist die Ad-hoc-Lösung bei gleicher Kernzahl mindestens so schnell.
- **Lastverteilung auch ohne MapReduce lösbar:** Reads in viele kleine Pakete zerlegen und über eine einfache Warteschlange dynamisch an freie Rechner verteilen.
- **Speicherargument trifft die Ad-hoc-Lösung kaum:** RMAP indiziert die *Reads*; teilt man die Reads auf, wird der Index pro Rechner automatisch kleiner.
- **Schmale Datenbasis:** Ad-hoc-Vergleich nur auf Chr. 22, nicht auf dem ganzen Genom und nicht auf EC2 mit 96 Kernen.
- **Wo MapReduce tatsächlich hilft:** Betrieb im großen Maßstab, d. h. Fehlertoleranz und automatische Neustarts auf vielen Standard-Rechnern, verteiltes Dateisystem, fertige Cloud-Umgebung, wiederverwendbares Programmiermuster. Bei 24 Kernen fällt das kaum ins Gewicht, bei hunderten Knoten schon. Das Paper behauptet das, misst es aber nicht.

### Vorschlag Folientext (Folie 2)

> **Warum nicht einfach RMAP auf mehreren Rechnern?**
> - Experiment im Paper: Reads in 24 Dateien, RMAP je Datei, Chr. 22
> - Ergebnis: **ähnlich gute Speedups wie CloudBurst** (12×–29× vs. ca. 2×–26×), ohne Verwaltungs-Overhead gemessen
>
> **Argumente des Papers für Hadoop**
> - Lastverteilung (langsamste Datei bestimmt Laufzeit)
> - Fehlertoleranz, Überwachung, Neustart, Scheduling nah an den Daten, HDFS
> - Kein globaler Index im Speicher; skaliert in die Cloud
>
> **Fazit:** Vorteil liegt im Betrieb und der Skalierbarkeit, nicht in der Geschwindigkeit bei 24 Kernen

---

## 3. Mögliche Nachfragen im Vortrag

- **„Warum wird es bei mehr Mismatches so viel langsamer?“** Seedlänge s = m/(k+1): bei 36 bp und k = 1 ist s = 18, bei k = 4 nur s = 7. Ein zufälliges 18-mer kommt im Genom ca. 0,04-mal vor, ein 7-mer über 17.500-mal [S. 1367]. Jeder Zufallstreffer muss erweitert werden.
- **„Wieso ist CloudBurst bei k = 0 so schlecht?“** Fast keine Rechenarbeit pro Seed, aber alle Genom-k-mere müssen emittiert und über das Netzwerk verteilt werden [S. 1368].
- **„Wie verhält es sich zu Bowtie/BWA?“** Laut Paper komplementär: BWT-Mapper sind schnell bei wenigen Treffern pro Read, CloudBurst zielt auf viele Fehler und alle Treffer [S. 1369]. Ein direkter Laufzeitvergleich fehlt.
