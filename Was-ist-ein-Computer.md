# Thema: Was ist ein Computer
# Elektronische Speicher


### **Einleitung**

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


> Ein Mainboard ist die Hauptplatine des Computers (auch Motherboard genannt) und dadurch Träger der wichtigsten elektronischen Bestandteile des PC.

Die Normung von Motherboards wird als Formfaktor bezeichnet.

Das Mainboard ist sehr empfindlich und muss vorsichtig eingebaut werden, da sich ansonste Mikrorisse in den Leiterbahnen bilden konnen, die eine einwandfreie Funktion verhindern.

Auf einem Mainboard befinden sich in der Regel die folgenden Komponenten:

+ Sockel for den Hauptprozessor (CPU)
+ Chipsatz (Hilfsprozessoren)
+ IC for das BIOS/UEFI
+ Batterie, die bei Abschaltung vom 230-V-Netz die Energieversorgung der Systemuhr übernimmt
+ Hilfskomponenten
+ Steckpliitze for den Hauptspeicher (RAM-Speicher, Arbeitsspeicher)
+ Steckpliitze for Erweiterungskarten
+ Schnittstellenanschliisse (z.B. HDMI, USB)
+ Anschluss for die Spannungsversorgung des Mainboards

<img src="https://cdn.pixabay.com/photo/2016/06/01/19/13/board-1429542_1280.jpg" alt="Mainboard" width="800px">

### Prozessor (CPU)

> Der Prozessor ist das Kernstück und somit die zentrale Verarbeitungseinheit

<img alt="Prozessor" src="https://image.freepik.com/fotos-kostenlos/maennlicher-techniker-der-chip-in-computermotherboard-auf-hoelzernem-schreibtisch-einfuegt_23-2147923518.jpg" width="800px">

Mehrere Millionen Transistoren sind auf einem nur wenige Quadratzentimeter großen Tragermaterial - dem Mikrochip - angebracht

Zurn Schutz vor mechanischen Einflüssen ist der Mikrochip in einem Gehäuse untergebracht, der elektrische Anschluss am Mainboard erfolgt über äußere Kontakte.

Der Prozessor ist in verschiedene Funktionsblöcke unterteilt mit jeweils unterschiedlichen Aufgabengebieten. 

![Funktionsblöcke](https://www.technik-kiste.de/images/Wissen/Computer/6/1.png)

Man unterscheidet zwischen einer Von-Neumann-Architektur und einer Harvard-Architektur. Bei der Von-Neumann-Architektur gibt es keine Trennung zwischen dem internen Speicher für Daten und für Programmcode.
Dies vereinfacht die Speicherverwaltung.Bei der Harvard-Architektur werden Daten und Programme in getrennte Speicherräume gelegt. Hierbei wird die Leistungsfähigkeit gesteigert, aber auch der Verwaltungsaufwand steigt.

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
   
![Farbtiefe]("https://codimd.s3.shivering-isles.com/demo/uploads/upload_dba46ece43965c2e3244c5acf3f10c20.png")

![Farbtiefe2]("https://codimd.s3.shivering-isles.com/demo/uploads/upload_3be08f3b756e1f936328daffa3ab4dec.png")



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

**TODO!**
