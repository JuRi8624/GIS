# Grundlagen der Geoinformationssysteme
## Monitoring der sozialen Stadtentwicklung (2023)
![MSS](MSS.png)

In der ersten Übung des Moduls "Grundlagen der Geoinformationssysteme" haben wir uns mit den Grundlagen von QGIS beschäftigt. Es ging hier also primär um das Kennenlernen einiger Werkzeuge und das Darstellen der Daten im Layout.

### Methodisches Vorgehen und Gestaltung
Die zu verwendenden Daten wurden zur Verfügung gestellt und anhand dieser dann eine Karte zur Sozialstruktur Berlins erstellt. Auf deren Grundlage habe ich die Planungsräume entsprechend ihrer Statusklasse kategorisiert dargestellt, wobei insbesondere bei der Symbolisierung einiges ausprobiert wurde. Für die unbewohnten Gebiete wurde außerdem ein zusätzlicher Datensatz eingebunden, dieser grau dargestellt und der entsprechende Layer oberhalb des Layers der bewohnten Gebiete angeordnet.

Außerdem haben wir uns mit der Layoutbearbeitung beschäftigt. Hier stand das Einfügen der Karte, Beschriftungen und insbesondere des zur Karte passenden Maßstabes im Vordergrund sowie das Erstellen der Legende.

### Ergebnis und Interpretation
Aus der Karte selber ist ersichtlich, dass die Statusklasse "mittel" zu circa zwei Dritteln in den Planungsräumen Berlins vertreten ist. Zudem gibt es gerade im nördlicheren Teil der Stadt eine Häufung von Planungsräumen mit sehr niedriger - niedriger Statusklasse. Außerdem ist gerade in den Randgebieten Berlins die höhere Statusklasse verstärkt vertreten, während die Statusklassen "niedrig" bis "mittel" eben eher - aber natürlich nicht ausschließlich - im Zentrum Berlins auftreten.

## Bevölkerungsverteilung in den lebensweltlich orientierten Räumen Berlin (2019)
![LOR](LOR.png)

Während der zweiten Übung haben wir zum einen weitere Werkzeuge in QGIS kennengelernt und Datensätze miteinander verknüpft, zum anderen haben wir uns aber auch damit beschäftigt, dass unsere Darstellung von gleichen Datensätzen eben unterschiedlich sein kann und Karten daher eben auch beeinflussen können.

### Thematik und Problematik
Einfach gesagt unterliegen Karten einem Problem: selbst bei gleichen Datensätzen können bei unterschiedlicher Auswertung und Darstellung die Ergebnisse anders aussehen. Auch durch intentionale Farbgebung können wir die Wirkung einer Karte beeinflussen. Wenn dann noch unterschiedliche Analysewerkzeuge hinzukommen, können in Karten dargestellte Daten ihre Wirkung ändern.

Gerade deshalb ist Transparenz hier besonders wichtig: Nicht nur unsere Quellen müssen offen dargelegt werden, sondern eben auch unsere Vorgehensweise der Bearbeitung oder Klassifizierung von Daten.

Wir haben dies beispielhaft an der Bevölkerungsverteilung in den lebensweltlich orientierten Räumen Berlins anhand unterschiedlicher Klassifizierungen durchgeführt.

#### <ins>Klassifizierung nach Jenks</ins>
Bei der Klassifizierung nach Jenks werden im Grunde Gruppen gebildet, welche untereinander eine maximale Varianz haben, in sich aber so klein wie möglich. Also sind hier insbesondere Werte innerhalb einer Klasse, welche ähnlich sind.

Wenn man von einem Datensatz mit 20 Werten und 5 Klassen ausgeht, kann man sich das folgendermaßen vorstellen:

- Klasse 1: 1, 2, 3, 4, 5
- Klasse 2: 12, 13, 14
- Klasse 3: 23, 24, 25, 26
- Klasse 4: 32, 35, 36
- Klasse 5: 50, 51, 52, 53, 54

#### <ins>Klassifizierung in Quantilen</ins>
Hier wird in fünf gleich große Klassen anhand sortierter Werte unterteilt. Das bedeutet, dass es innerhalb einer Klasse auch hohe Varianzen unter den einzelnen Werten geben kann, die Klassen aber alle gleich viele Werte beinhalten.

Dem obigen Beispiel entsprechend würde dies dann so aussehen, jede Klasse beinhaltet 4 Werte:

- Klasse 1: 1, 2, 3, 4
- Klasse 2: 5, 12, 13, 14
- Klasse 3: 23, 24, 25, 26
- Klasse 4: 32, 35, 36, 50
- Klasse 5: 51, 52, 53, 54

#### <ins>Klassifizierung in gleichen Intervallen</ins>
Die Unterteilung dieser Klassen erfolgt in Intervalle, die alle den gleichen Abstand haben. Die Intervallgrenzen werden hier berechnet: 

$$
\Delta x = \frac{x_{\max}-x_{\min}}{k}
$$

Der Minimalwert der Daten wird hier vom Maximalwert subtrahiert und anschließend durch die Anzahl der gewünschten Klassen geteilt, hier 5. Ein Intervall $\Delta x$ ist hier also 10,6 lang. Daraus entstehen dann folgende Intervallgrenzen:

- Intervall 1: 1 - 11,6
- Intervall 2: 11,6 - 22,2
- Intervall 3: 22,2 - 32,8
- Intervall 4: 32,8 - 43,4
- Intervall 5: 43,4 - 54,0

Die einzelnen Werte werden dann in die zutreffenden Intervalle geordnet und dies sind dann die Klassen:

- Klasse 1: 1, 2, 3, 4, 5
- Klasse 2: 12, 13, 14
- Klasse 3: 23, 24, 25, 26, 32
- Klasse 4: 35, 36
- Klasse 5: 50, 51, 52, 53, 54

Es ist durchaus möglich, dass trotz unterschiedlicher Klassifizierung gleiche Klassen das Ergebnis sind. Dies liegt dann aber an dem entsprechenden Datensatz.

### Absolute und relative Bevölkerungsdarstellung
Werden Bevölkerungsdaten in absoluten Zahlen dargestellt, so ist die tatsächliche Anzahl der Personen innerhalb eines definierten Raumes unabhängig von der Fläche angegeben. Das bedeutet, dass man den Größenunterschied der Bevölkerung zwischen verschiedenen Regionen eben aufgrund dieser direkten Personenzahl eindeutig erkennen kann. Jedoch ist der direkte Vergleich von Bevölkerungsstrukturen eingeschränkt, da man nur die absoluten Zahlen unabhängig von ihrem Anteil an der Gesamtbevölkerung vergleichen kann.

In diesem Fall ist dann die relative Darstellung von Vorteil: die absoluten Zahlen werden in das Verhältnis zur Fläche (wie es hier im Beispiel ist; es können aber auch andere Parameter sein) gesetzt und so kann dann eine prozentuale Bevölkerungsdichte berechnet werden. Diese relativen Zahlen können nun auch unabhängig von der Gesamtbevölkerung miteinander verglichen werden, da die Fläche berücksichtigt wird und Zahlen in ein Verhältnis gesetzt werden, mit welchem sie eine gleiche Variable (hier die Fläche) berücksichtigen.

Hier ist von Nachteil, dass man die tatsächliche Größe einer Bevölkerung nicht mehr in den Zahlen erkennt.
Je nach Ziel der Darstellung ist also eine passende Form zu wählen. Möchte man zeigen, wie dicht besiedelt ein Gebiet ist, so sollte man auf die relative Bevölkerungsdarstellung zurückgreifen, während man bei einer Darstellung zur Verdeutlichung der Anzahl der Wahlberechtigten eher die absolute Bevölkerung verwenden sollte.

### Methodisches Vorgehen
### Ergebnis und Interpretation
### Fazit

## Georeferenzierung Berlin von 1833
Bei dieser Aufgabe haben wir eine Karte Berlins aus dem Jahr 1833 anhand einer aktuellen StreetMap georeferenziert. Dafür haben wir einige eindeutig identifizierbare, heute noch vorhandene Plätze herausgesucht und sowohl in der zu transformierenden Karte als auch in der Referenzkarte per Klick als Passpunkte ausgewählt.

Wichtig ist hierbei insbesondere die räumliche Verteilung der Passpunkte: Diese sollten möglichst gleichmäßig über die gesamte Kartenfläche verteilt sein und sowohl in den Randbereichen als auch im Inneren der Fläche liegen. Auf diese Weise wird eine möglichst ausgewogene Bestimmung der Transformationsparameter ermöglicht.

Gerechnet haben wir hier der Einfachheit halber mit der linearen Transformation. Die Karte Berlins von 1833 wird hierbei sowohl verschoben als auch in beiden Koordinatenrichtungen skaliert, jedoch nicht rotiert.
Bei der Transformation haben wir insbesondere auf die Restklaffungen der einzelnen Passpunkte geachtet. Diese beschreiben die Abweichungen zwischen den transformierten Koordinaten und den vorgegebenen Sollkoordinaten der Passpunkte. Große Restklaffungen können beispielsweise auf ungenau gewählte Passpunkte, Verzerrungen innerhalb der historischen Karte oder ein ungeeignetes Transformationsmodell hindeuten. 
Bei meiner Georeferenzierung entstanden Restklaffungen von ca. 20m. Da wir nicht die genauesten Punktbestimmungen vorgenommen haben (teilweise haben wir hier nur die Platzmitte ausgewählt), halte ich diese Restklaffung für unsere Zwecke ausreichend, auch wenn ich denke, dass auch mit der Karte von 1833 präzisere Punkte gepickt werden können.

![Georeferenzierung_Berlin](Georeferenzierung_Berlin.png)
Anschließend haben wir noch gelernt, Linien, Punkte und Flächen in QGIS darzustellen und ihnen Attribute zuzuschreiben. Als erstes haben wir einzelne Straßenzüge inklusive der Kreuzungen als Linien dargestellt, wobei darauf zu achten war, dass die Kreuzungen jeweils als Linienanfang bzw. -ende zu definieren sind. Dies ist wichtig, damit sich kreuzende Straßen in ihrer Topologie zueinander definiert sind und eben nicht einfach zwei Linien ohne Bezug zueinander. Auch haben wir über eine Fläche die Fläche Berlins von 1833 bestimmt, indem wir eine Fläche entlang der damaligen Stadtmauer gezogen haben und im Feldrechner über $area die Fläche ermittelt haben. Dabei bin ich auf ca. 1.400 Hektar gekommen.

<p align="center">
  <img src="Attributtabelle_Kirchen.png" width="600">
  
In diesem Zuge habe ich auch mehrere Kirchen aus der Karte Berlins von 1833 herausgesucht, um diese anschließend als Punkte mit Attributen zu definieren. Dabei fand ich es besonders interessant zu sehen, wie sich die Stadt innerhalb der letzten knapp 200 Jahren verändert hat und dennoch einige Gebäude, insbesondere Kirchen, weiterhin stehen. Teilweise sind einige Kirchen während der Weltkriege zerstört worden. Dennoch können noch die zugehörigen Friedhöfe, wie es beispielsweise bei der Dorotheenkirche der Fall ist, vorhanden sein. Hier historisch einiges zu recherchieren sowie die zwei übereinanderliegenden Karten zu vergleichen, fand ich sehr spannend.

## Standortanalyse
GIS-gestützte Standortanalyse für Berlin: Raum für neue Boulderhallen
### Projektbeschreibung und Zielsetzung
Seit einigen Jahren gewinnt Bouldern, also das Klettern ohne Hilfsmittel in verhältnismäßig geringer Höhe, enorm an Beliebtheit. Insbesondere in Berlin ist die Nachfrage sehr groß, weshalb eine neue, gut gelegene Boulderhalle durchaus lukrativ laufen könnte. Ziel dieser Standortanalyse ist es, Bestandsgebäude innerhalb Berlins zu finden, welche potenziell zu einer Boulderhalle umgebaut werden könnten. Dabei soll die Analyse eher als Vorauswahl dienen, damit nachfolgend vor Ort die Verfügbarkeit und bauliche Eignung überprüft werden kann.

### Kriterien der Standortanalyse
Für die Standortanalyse in QGIS wurde sich auf fünf Kriterien fokussiert, zusätzlich ist noch ein sechstes Kriterium angedacht.

1. Gebäudegrundfläche: Die Fläche des Bestandsgebäudes, in welche die Boulderhalle gebaut werden soll, beträgt mindestens 2000m². Dies ist daraus abgeleitet, dass Boulderhallen im Schnitt eine Fläche von 1500m² bis 3000m² haben.

2. Gebäudefunktion: Die vorhandene Nutzung muss geeignet sein. Das bedeutet, dass das Gebäude überwiegend gewerblich oder industriell genutzt werden sollte. Zum einen, weil eine Boulderhalle letztlich ein gewerbliches Freizeitangebot ist, zum anderen aber auch, weil Industrie- und Gewerbegebäude häufig baulich geeigneter für eine Boulderhalle sind als beispielsweise Wohngebäude.

3. Konkurrenzsituation: Die Boulderhalle sollte mind. 2km (später auf 4km erweitert) vom nächsten Boulder- oder Kletterangebot entfernt sein, damit sie sich wirtschaftlich etablieren kann und idealerweise einen "Versorgungsengpass" stillt. 

4. ÖPNV-Anbindung: Die nächste Haltestelle sollte maximal 500m von der Boulderhalle entfernt sein, um die Erreichbarkeit sicherzustellen.

5. Demografisches Nachfragepotenzial: Bei einer Aufteilung in Quantile der Bevölkerungsdichte von 15- bis 45-Jährigen sollte die Boulderhalle entweder in oder 500m entfernt von einem Raum der oberen 40% liegen, da besonders bei jungen Menschen eine höhere Nachfrage vorhanden ist.

6. Bauliche Eignung und Verfügbarkeit: Gebäudehöhe, Innenraumhöhe, Eigentumsverhältnisse, Baurecht etc. Dies ist kein Teil der GIS-gestützten Standortanalyse mehr und sollte direkt vor Ort und mit Eigenrecherche individuell für jedes Gebäude untersucht werden.

![Kriterien](Kriterien_Standortanalyse_Boulderhalle.png)
[Die Karte als PDF ansehen](Kriterien_Standortanalyse_Boulderhalle.pdf)

### Methodisches Vorgehen
Da es das Ziel dieser Standortanalyse ist, geeignete Bestandsgebäude zu finden, habe ich als erstes die ALKIS-Gebäudedaten über einen WFS in QGIS eingebunden und alle Gebäude mit einer Grundfläche von 2000m² oder mehr ausgewählt. 

Die nächste Einschränkung erfolgte anschließend über die Gebäudefunktion: Hier habe ich wieder nur die Gebäude, welche überwiegend gewerblich oder industriell genutzt werden, ausgewählt. 
Daraus ergab sich dann ein erheblich reduzierter Datensatz mit überwiegend Lagerhallen, Werkstätten, Fabriken oder anders genutzten Gewerbeflächen.

Anschließend habe ich die Standorte bestehender Boulder- und Kletterhallen als Punktdaten eingebunden und eine Pufferzone von 2km (später 4km) um diese Punkte erstellt. Mit dem QGIS-Werkzeug "Nach Position selektieren" wurden Gebäude innerhalb dieser Bereiche ausgeschlossen, um Standorte mit größerem Abstand zum bereits bestehenden Angebot zu finden.

Danach habe ich die ÖPNV-Anbindung untersucht, für welche ich die Haltestellendaten implementiert habe und auch um diese einen "Fußweg"-Puffer von 500m erstellt habe. Beim anschließenden Selektieren habe ich wieder nur Gebäude innerhalb dieses Bereiches berücksichtigt. 

Im nächsten Schritt habe ich die Einwohnerregisterdaten von 2024 mit den Berliner LOR-Planungsräumen verknüpft und die Bevölkerungsdichte der 15- bis 45-Jährigen berechnet. Hier habe ich dann die 40% der Planungsräume mit der höchsten Dichte ausgewählt und ebenfalls mit 500m gepuffert, um den Bereich innerhalb einer potenziellen Wegezeit für Anwohner zu berücksichtigen. Auch hier habe ich dann die Gebäudeauswahl anhand der räumlichen Überschneidung getroffen.

Letztendlich blieben nach der schrittweisen Kombination und auch Anpassung aller Kriterien 41 potenziell geeignete Gebäude. Da diese mithilfe räumlicher Selektion ausgewählt wurden, blieben ihre Grundrisse vollständig erhalten.

### Problematik und Grenzen der Analyse
Teilweise eliminierten einzelne Kriterien weitaus weniger Gebäude, als ich zunächst angenommen hatte. So hat das Kriterium der Erreichbarkeit von Haltestellen nur ungefähr 25 Gebäude als Standort ausgeschlossen. Dies liegt an der großen Anzahl der Haltestellen, die ich undifferenziert alle übernommen habe. Als Verbesserung würde ich nächstes Mal wahrscheinlich zwischen den verschiedenen Verkehrsmitteln des ÖPNV unterscheiden, um hier ein aussagekräftigeres Ergebnis zu erhalten. Gerade hier wäre auch eine unterschiedliche Gewichtung von S-Bahn, U-Bahn, Straßenbahn oder Bus angebracht.

Während der Bearbeitung ist außerdem aufgefallen, dass trotz aller Kriterien noch knapp 160 Gebäude bei Beendigung der Analyse als nächster Boulderhallenstandort infrage kamen. Da dies für eine händische Bewertung noch zu viele sind, habe ich das dritte Kriterium, die Konkurrenzsituation, auf 4km Luftlinie bis zur nächsten Boulderhalle angepasst und so die potenziellen Gebäude auf 41 verringert. Sollte sich unter diesen bei der Bewertung vor Ort keines als geeignet herausstellen, halte ich es für sinnvoll, eben dieses dritte Kriterium wieder nach unten hin anzupassen.

Ursprünglich hatte ich zudem auch geplant, die Gebäudehöhe bzw. innere Raumhöhe in QGIS zu beachten. Jedoch habe ich hierfür keinen entsprechenden und insbesondere vollständigen Datensatz gefunden, dieses Kriterium also wieder verworfen. Ein ähnliches Problem hatte ich, als ich die momentane Nutzung und somit vielleicht leerstehende und ungenutzte Gebäude herausfinden wollte: Auch hierzu habe ich keine zufriedenstellenden Daten gefunden. 
Bei dem Datensatz für die Boulderhallen gibt es eine weitere Einschränkung. Ursprünglich wollte ich nur reine Boulderhallen in diesem Datensatz hinterlegt haben. Jedoch wurden bei verschiedenen Abfragen bestimmte Boulderhallen letztlich nicht mit ausgegeben, da vermutlich nicht bei jeder Halle alle Attribute vollständig und korrekt ausgefüllt sind bzw. manche Abfragen Boulderhallen mit Outdoor-Bereich ausgeschlossen haben. Ich habe verschiedene Abfragen verwendet: 'sport'!='climbing', 'indoor'='yes', 'name'~'boulder'. Da ich bei keiner auf reine Boulderhallen limitierenden Abfrage wirklich sicher sein konnte, dass alle Boulderhallen in dem Datensatz enthalten sind, habe ich mich schließlich für eine allgemeinere Abfrage entschieden, die auch Kletterhallen beinhaltet (siehe Quellen). Es besteht die Möglichkeit, dass durch eben diese allgemeinere Abfrage potenzielle Standorte für die Boulderhalle ausgeschlossen werden, jedoch habe ich in diesem Fall dies der Unvollständigkeit der Daten vorgezogen. 

Dennoch konnte ich mit den genutzten Daten durchaus eine Vorauswahl treffen.

### Ergebnis der Standortanalyse
![Standortanalyse Berlin](Standortanalyse_Boulderhalle_Berlin.png)
[Die Karte als PDF ansehen](Standortanalyse_Boulderhalle_Berlin.pdf)

Das Ergebnis meiner Analyse sind 41 potenzielle Standorte für eine Boulderhalle in Form von Bestandsgebäuden. 

Auffällig ist hierbei, dass diese weniger einzeln in Berlin verteilt sind, sondern eher "Cluster" bilden, was vermutlich an der Auswahl der Gebäudefunktion liegt, da mehrere flächenmäßig größere Gebäude eben typisch für Gewerbe- und Industrieflächen sind. Hervorzuheben ist hier insbesondere das Gewerbegebiet Quickborner Straße im Norden der Stadt, da es, anders als andere potenzielle Standorte, nicht zwischen mehreren schon bestehenden Boulder- und Kletterhallen liegt und deshalb durchaus eine Angebotslücke darstellen könnte.

Das GIS-Verfahren eignet sich meiner Meinung nach zu einer Vorauswahl für potenzieller Standorte, birgt aber eben auch die Gefahr, gut gelegene Standorte durch einen schnellen vollständigen Ausschluss zu übersehen. Dieses Problem wäre durch eine Gewichtung der Kriterien zu umgehen, da Standorte so nicht vollständig ausgeschlossen werden, sondern eben eher als geeignet oder weniger geeignet kategorisiert werden.

Des Weiteren reicht die Standortanalyse selbstverständlich nicht aus, um wirklich einen passenden Standort zu finden, da zu viele wichtige Kriterien weiterhin offen bleiben: Sind die Räume im Gebäude hoch genug? Darf umgebaut werden? Ist das Gebäude frei?

Als nächsten Schritt müsste man nun also die einzelnen Gebäude ihrer Tauglichkeit nach bewerten. Und hierfür liefert die Standortanalyse bereits eine solide Grundlage.

### Datengrundlage

- Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen Berlin: [ALKIS Berlin Gebäude (WFS)](https://daten.berlin.de/datensaetze/alkis-berlin-gebaude-wfs-728b368a). Layer: `alkis_gebaeude:gebaeude`. Lizenz: Datenlizenz Deutschland – Zero 2.0. [21.11.2026]

- © OpenStreetMap: [OpenStreetMap](https://www.openstreetmap.org/copyright). Verwendete Daten: Standorte bestehender Boulder- und Kletterhallen in Berlin. Verwendete Suche:

```
[out:json][timeout:90];

area['name'='Berlin']
    ['boundary'='administrative']
    ['admin_level'='4']->.searchArea;

(
  nwr['sport'='climbing'](area.searchArea);
  nwr['climbing:boulder'='yes'](area.searchArea);
);

out center;
```
Lizenz: ODbL 1.0. [21.11.2026]

- VBB Verkehrsverbund Berlin-Brandenburg GmbH: [VBB-Fahrplandaten via GTFS](https://daten.berlin.de/datensaetze/vbb-fahrplandaten-via-gtfs). Datei: `stops.txt`. Lizenz: CC BY 4.0. [21.11.2026]

- Amt für Statistik Berlin-Brandenburg: [Lebensweltlich orientierte Räume (LOR) (01.01.2021) – WFS](https://daten.berlin.de/datensaetze/lebensweltlich-orientierte-raume-lor-01-01-2021-wfs-34c86848). Verwendete Ebene: Planungsräume. Lizenz: CC BY 3.0 DE. [21.11.2026]

- Amt für Statistik Berlin-Brandenburg: [Einwohnerinnen und Einwohner in Berlin in LOR-Planungsräumen am 31.12.2024](https://daten.berlin.de/datensaetze/einwohnerinnen-und-einwohner-in-berlin-in-lor-planungsraumen-am-31-12-2024). CSV-Datei: `EWR_L21_202412E_Matrix.csv`. Datenstand: 31.12.2024. Lizenz: CC BY. [21.11.2026]

Eigene Weiterverarbeitung und Verknüpfung der Daten in QGIS.
