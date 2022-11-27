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
Verbindung vom Arduino zur Schrittmotorsteuerung ist beschrieben bei .