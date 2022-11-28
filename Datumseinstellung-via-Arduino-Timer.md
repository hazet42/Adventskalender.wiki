Die Bilbiothek `Arduino-timer.h` erlaubt es zu festgelegten Intervallen eine Funktion auszuführen. In unserem Fall alle 24 Stunden

* ein Weiterzahlen des Tageszählers (falls der Arduino durcheinander kommt oder unterwegs der Strom ausfällt gibt es eine Funktion, mit der der Zähler wieder korrigiert werden kann)
* die Spiegelposition gemäß der hinterlegten Tabelle für den jeweiligen Tag anfährt. 

Eine Beschreibung der Bibliothek findet sich [hier](https://github.com/contrem/arduino-timer).