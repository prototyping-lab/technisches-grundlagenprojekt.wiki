# Thema: Was ist ein Computer
# Elektronische Speicher


### **Einleitung**

Überblick:

* [Grafikkarten](#grafikkarten)

#### Was ist ein Halbleiterspeicher?

Das einzelne Speicherelement ist zumeist ein Halbleiterspeicher. Daten werden hierbei entweder eingelesen, zwischengespeichert, oder ausgelesen.

#### Welche Typen von Halbleiterspeichern gibt es?

Man unterscheidet zwischen zwei verschiedenen Typen von Halbleiterspeichern. 
Den flüchtigen und den nicht flüchtigen Speichern.

---


#### Die Funktion der flüchtigen Speicher!
Ein flüchtiger Speicher, engl. Volatile Memory, speichert Daten/Byts nur solange die Stromversorgung nicht unterbrochen wird. Umgangssprachlich bezeichnet man diesen auch als RAM, engl. Random Access Memory.

####  Die Funktion der nicht flüchtigen Speicher!

Ein nichtflüchtiger Speicher, engl. Non-Volatile Memory (NVM), ist ein programmierbarer Schaltkreis, der seine einmal eingegebenen Daten permanent und ohne zusätzliche Energiezufuhr speichert. Die Daten können nur mit spez. Gerät gelöscht und erneut gespeichert werden.

---
#### Varianten von RAM

- DRAM (Dynamisches RAM): Daten werden durch eine gespeicherte
elektrische Leitung (Kondensator) dargestellt. Er verliert seine Daten
(Ladungsabfluss) wenn nicht regelmäßig in Refresh-Zyklus die
elektrische Ladung erneuert wird.
- SRAM (Statisches RAM): Es ist kein Refresh-Zyklus nötig. Es ist sehr schnell, teuer und hat einen komplexen Aufbau.

#### Varianten ROM

- PROM (Programmable ROM): Einmal programmierbar mit speziellem Programmiergerät
- EPROM (Erasable ROM): Mit UV-Licht löschbarer ROM
- EEPROM (Electricaly Erasable ROM): Elektrisch löschbarer
programmierbarer EPROM
- Flash-EEP (spezielles EEPROM): wird Seitenweise geschrieben

---
#### Speicherzelle der nicht flüchtigen Speicher (Nor und Nand)

* NOR-Flash-Speicher sind besonders für Anwedungsgebiete geeignet die eine hohe Zuverlässigkeit und Ausfallsicherheit voraussetzen. Diese Art von Speicherzelle werden oft zur Speicherung des BIOS verwendet.
-> Schnelle Zugriffszeiten

* NAND-Flash-Speicher sind für große Mengen an Daten geeignet da die einzelnen Speicherzellen in größeren Blöcken hintereinander geschaltet sind. 
Diese Struktur erlaubt es auch Speicherzellen zu stapeln oder auch dreidimensional anzuordnen um die Speicherkapaziät weiter zu erhöhen.
-> Langsame Zugriffszeiten 


---
#### Keysentence 
Grundsächlich unterscheidet man die einzelne Speichermedien (flüchtig/nicht flüchtig) in folgenden Punkten:
* Datenrate ( Geschwindigkeit mit der die Daten geladen/geschrieben werden)
* Zugriffszeit (Dauer bis auf die Speicherzelle zugegriffen werden kann)
* Speicherkapazität (gibt die vorhandenen Speicherzellen in Byte an)


## Mainboard und CPU
### Mainboard


> Ein Mainboard ist die Hauptplatine des Computers (auch Motherboard genannt) und dadurch Träger der wichtigsten elektronischen Bestandteile des PC. Das heißt es verbindet die verschiedenen Teile des PC miteinader und gewährleistet so eine reibungslose Zusammenarbeit.

<img src="https://cdn.pixabay.com/photo/2016/06/01/19/13/board-1429542_1280.jpg" alt="Mainboard" width="800px">

Die Trägerplatine unterliegt einer Normung, um einen herstellerübergreifenden Einbau zu ermöglichen. Dies wird als Formfaktor bezeichnet.

Das Mainboard ist sehr empfindlich und muss vorsichtig eingebaut werden, da sich ansonsten Mikrorisse in den Leiterbahnen bilden konnen, die eine einwandfreie Funktion verhindern.

Auf einem Mainboard befinden sich in der Regel die folgenden Komponenten:

+ Sockel for den Hauptprozessor (CPU)
+ Chipsatz (Hilfsprozessoren)
+ IC for das BIOS/UEFI
+ Batterie, die bei Abschaltung vom 230-V-Netz die Energieversorgung der Systemuhr übernimmt
+ Hilfskomponenten
+ Steckplätze for den Hauptspeicher (RAM-Speicher, Arbeitsspeicher)
+ Steckplätze for Erweiterungskarten
+ Schnittstellenanschlüsse (z.B. HDMI, USB)
+ Anschluss for die Spannungsversorgung des Mainboards


### Prozessor (CPU)

> Der Prozessor ist das Kernstück und somit die zentrale Verarbeitungseinheit

<img src="https://image.freepik.com/fotos-kostenlos/maennlicher-techniker-der-chip-in-computermotherboard-auf-hoelzernem-schreibtisch-einfuegt_23-2147923518.jpg" alt="CPU" width="800px">

Mehrere Millionen Transistoren sind auf einem nur wenige Quadratzentimeter großen Tragermaterial - dem Mikrochip - angebracht.

Zum Schutz vor mechanischen Einflüssen ist der Mikrochip in einem Gehäuse untergebracht und der elektrische Anschluss am Mainboard erfolgt über äußere Kontakte.

Der Prozessor ist in verschiedene Funktionsblöcke unterteilt mit jeweils unterschiedlichen Aufgabengebieten. Der wichtigste Funktionsblock ist der Befehlsdecoder, dieser übersetzt die eingehenden Befehle, die als Programm übergeben werden,in den sogenannten Mikrocode und übergibt sie anschließend an anderen Funktionsblöcke im Prozessor.

<img src="https://www.technik-kiste.de/images/Wissen/Computer/6/1.png" alt="Funktionsblöcke" width="800px">

Die zentralen Funktionseinheiten einer CPU werden als Prozessorkern  bezeichnet. Ein Mehrkernprozessor besteht aus zwei, vier oder einer anderen Anzahl gleicher Kerne, die gemeinsam auf einem einzigen Mikrochip untergebracht sind. Je mehr Kerne ein Prozessor hat, desto leistungsfähiger ist er.

Die Leistungsfähigkeit eines Prozessors wird durch die Geschwindigkeit mit der er selbst arbeitet bestimmt. Der CPU-Takt ist ein Maß für die Geschwindigkeit, mit der ein Prozessor arbeitet, dieser wird durch MHz oder GHz angegeben. Jedoch hängt die Perfomance des PC nicht nur vom Prozessor ab, auch andere Komponente (Arbeitsspeicher, Festplatte, ...) beeinflussen diese.

Prozessoren unterscheiden sich vor allem in ihrer Größe und Taktung und in der Integration weiterer Funktionseinheiten in den CPU-Chip.

Man unterscheidet zwischen einer Von-Neumann-Architektur und einer Harvard-Architektur. Bei der Von-Neumann-Architektur gibt es keine Trennung zwischen dem internen Speicher für Daten und für Programmcode.
Dies vereinfacht die Speicherverwaltung.Bei der Harvard-Architektur werden Daten und Programme in getrennte Speicherräume gelegt. Hierbei wird die Leistungsfähigkeit gesteigert, aber auch der Verwaltungsaufwand steigt.

**Prozessor-Performance**

Um eine Leistungssteigerung des Prozessors zu bewirken, werden unterschiedliche Maßnahmen eingesetzt, z.B:
+ Höhere Taktung (CPU-Kerns und Chachespeicher)
+ Vergrößerung der Kernzahl
+ Größere Anzahl parallel arbeitender Funktionsblocke
+ Verkleinerung der internen Bauteile um kürzere Signallaufzeiten und schnellere Bearbeitungen zu ermöglichen
+ Umstellung auf moderne Prozessoren die, anstatt der klassischen Prozessoren mehrere Befehle zu jedem Zeitpunkt ausführen können
+ Befehlssatzerweiterung
+ Verwenden von Spezialfunktionen wie die Turbo-Boost Technologie 2.0, die kurzzeitig alle Prozessorenkerne durch gesteuerte Übertaktung zur Überschreitung der Leistungsaufnahme führen
+ Pipelining = Holen und Decodieren von Befehlen um Wartezeiten zu reduzieren welches ein verkürzen der Verarbeitungszeiten zufolge hat
+ Hyperthreading = Rechenwerke werden möglichs effizient auf mehrere parallel laufenden Threads verteilt

Ein Performance-Gewinn hängt zudem von Komponenten wie dem Chipsatz, des Arbeitsspeichers der Busssysteme etc. ab.

**Prozessor Kühlung**
Da durch höhere Taktfrequenzen, kleinere Halbleiterstrukturen und neue Prozessorgehäuse die maximal zulässige CPU-Temperatur  sinkt, ist die Anforderung an die Kühlung der Prozessoren ständig angestiegen.

Zusätzlich zu den obligatorischen Kühlkörper mit einem möglichst gerinen Wärmewiderstand ist ein Ventilator auf dem Prozessor erforderlich der die Wärme leistungsstark und schnell abführt.

<img src="https://image.freepik.com/fotos-kostenlos/installieren-eines-kuehlers-auf-einem-pc-prozessor_157402-218.jpg" alt="Prozessor Kühlung" width="800px">


---
# Grafikkarten 

<img src="https://www.nvidia.com/content/dam/en-zz/Solutions/geforce/ampere/rtx-3080/images/design/geforce-rtx-3080-3-960.jpg" width ="600" alt="Grafikkarte">

Eine Grafikkarte steuert in einem Computer die **Grafikausgabe**. Bei Ausführung eines Programms berechnet der Prozessor die Daten, leitet diese an die Grafikkarte weiter und die Grafikkarte wandelt die Daten so um, dass der Monitor alles als Bild wiedergeben kann.

---

## Aufbau einer Grafikkarte


<img src="https://i.ibb.co/pRp0sNw/GraKa.png" width ="600" alt="AufbauGraKa">


---
## Bestandteile der Grafikkarte
Da es verschiedene Hersteller von Grafikkarten gibt, unterscheiden diese sich meist im Aufbau. 
Es gibt jedoch einige Grundsätzliche Komponenten:

### Platine

Die Platine kann als "Mainboard" der Grafikkarte angesehen werden. Hierauf verlaufen, je nach Modell unterschieldich viele Datenleitungen, welche jeweils eine maximale Übertragungsrate von *8gb/s* besitzen. Zusätzlichen werden auf der Platine, auch *PCB* (*"printed circuit board"*) genannt, verschiedene Spannungen für Chip und Speicher erzeugt und reguliert.

### GPU (Graphic-Processing-Unit)
Der GPU ist zuständig für die Durchführung von Bildberechnungen, wodurch der Hauptprozessor entlastet wird.

### Grafik Speicher (Graphic Storage)
Der Grafik Speicher bestimmt die maximale *Auflösung* und die *Farbtiefe*.
Auflösung bezeichnet die maximale Anzahl von Bildpunkten ( Pixel ) die gesteuert werden können.
Als Farbtiefe bezeichnet man die Anzahl von Bits, mit der die Farbe eines Pixels gespeichert wird.

Für die Speichergröße eines Bildes gilt prinzipiell:
**Speicherbedarf = _horizontale Auflösung x vertikale Auflösung x Farbtiefe_**.
   

<img src="https://i.ibb.co/j4sqFJ3/upload-dba46ece43965c2e3244c5acf3f10c20-1.png" width="600px" alt="Farbtiefe">


### VRAM (Video-Speicher)

Video-RAM beziehungsweise *VRAM* sind für den Einsatz auf Grafikkarten entwickelte RAM- (*Random Access Memory*) Bausteine, die Bilddaten für die Ausgabe auf Monitoren zwischenspeichern. Jeder Speicherbaustein besitzt 256MB.
Die meisten Grafikkarten weisen zwischen 1-6GB *VRAM* auf.


<img src="https://www.pcgameshardware.de/screenshots/original/2014/09/NVIDIA_GeForce_GTX_980_3QtrPCB-pcgh_b2article_artwork.jpg" width ="600" alt="VRAM">


### RAM-DAC (Digital-Analog-Converter)
Pixelweise erzeugung analoger Signale aus Digitalen *Steuer-, Synchronisierungs-, und Bildschirminformationen*. Diese analogen Signale sind Notwendig zur Ansteuerung vom analog arbeitenden Monitor.

### SLI (Scalable-Link-Interface)
GPU Technik von NVIDIA.
Ermöglicht Zusammenschaltung von zwei oder mehreren Grafikkarten zur Leistungssteigerung.

---

# Quellen

## Bildquellen

### Mainboard 
Pixabay: https://cdn.pixabay.com/photo/2016/06/01/19/13/board-1429542_1280.jpg
### CPU 
Freepik: https://image.freepik.com/fotos-kostenlos/maennlicher-techniker-der-chip-in-computermotherboard-auf-hoelzernem-schreibtisch-einfuegt_23-2147923518.jpg
### Funktionsblöcke
Google: https://www.technik-kiste.de/images/Wissen/Computer/6/1.png
### Prozessor Kühlung
Freepik: https://image.freepik.com/fotos-kostenlos/installieren-eines-kuehlers-auf-einem-pc-prozessor_157402-218.jpg

