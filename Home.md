# Arduino-Projekt für einen Adventskalender

## Funktionsweise
Über zwei Schrittmotoren werden täglich Spiegel in x und y Richtung neu gestellt und projizieren damit den Punkt eines Laserpointers auf im Raum verteilte Süßigkeiten.

## Hardware
* ARDUINO UNO DIP2, Arduino kompatibles Uno R3 Board, DIP-Variante, ATmega328, USB. Ca. 11 Euro bei Reichelt.DE
* 2x DEBO MOTO1, Entwicklerboards - Schrittmotor inkl. Steuerung, ULN2003; ca. je 5.70 Eur, ebenfalls bei Reichelt.DE
* Laserpointer mit Versorgungsspannung 5V, z.B. PICO 70131512, Punkt Lasermodul, rot, 650 nm, 3-6 VDC, 9x20 mm, Klasse 2. Achtet auf ausreichend Fokussierbarkeit im Fernfeld (es gibt Laserpointer die nur in einigen Millimetern ab Linse einen guten Fokus erreichen).

Achtung: Laserpointer Klasse 2: nicht direkt in den Strahl schauen.

Zum Aufbau zusätzlich:
* Holzplatte für die Montage
* Heißklebepistole


## Schaltung
Verbindung vom Arduino zur Schrittmotorsteuerung ist [hier](https://github.com/hazet42/Adventskalender/wiki/Anbindung-Schrittmotorsteuerung) beschrieben.


## Software

### Programmierumgebung
Das Arduino Board kann in der Arduino IDE programmiert werden. Dazu ist das entsprechende Board (in unserem Fall Arduino UNO als Entwicklungsboard zu selektieren. 

Für die Schrittmotoren-Board ist zusätzlich aus der Bibliothek das Modul 

`28BYJ-48`

(CheapStepper bei Tyler Henry) zu installieren. Bibliothek --> Suche nach "28BYJ-48" --> Installieren.
* Achtung: benötigt mindestens Version 0.2.1, ggf. von [GitHub holen](https://github.com/tyhenry/CheapStepper) und manuell installieren.
* Sollte die Funktion StepperX.off() in der Bibliothek fehlen ist die Version zu alt (diese kam in der Vers 0.2.1 dazu).

Für das Upload muss der Port ausgewählt werden. In meinem Fall mit dem Port an der USB-Schnittstelle des MacBook ist das 

`/dev/cu.usbmodem1201 (Arduino Uno)`

der unter Tools --> Port ausgewählt werden kann.


### Programmstruktur
Das Programm akzeptiert Eingaben vom USB-Serialport. Solange keine Eingabe erfolgt führt das Programm die Endlosschleife aus, die mittels [arduino-timer](https://github.com/hazet42/Adventskalender/wiki/Datumseinstellung-via-Arduino-Timer) alle 24 Stunden den Tageszähler um 1 weiterzählt und die Position der Schrittmotoren auf die in der Tabelle eingetragenen Positionen fährt:

`while (Serial.available() == 0) {
  // Positionierung der Spiegel abhängig vom Datum
}`

Wenn eine Eingabe erfolgt werden [verschiedene Befehle](https://github.com/hazet42/Adventskalender/wiki/Befehlssatz-zum-Einrichten-des-Adventskalenders) ausgeführt:

`int val = Serial.read() - '0';
  if (val == 1) {...}`

(**Achtung:** Der Serial Monitor muss auf "No Line Ending" gestellt sein, sonst funktioniert die Eingabe nicht korrekt).
