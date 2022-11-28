Die Anbindung ist beschrieben unter [Anleitung bei Reichelt.de](https://cdn-reichelt.de/documents/datenblatt/A300/SBC-MOTO1_ANL.pdf)

![Verknüpfung Arduino - Schrittmotor](https://github.com/hazet42/Adventskalender/blob/main/Anleitung/Verknuepfung_Arduino_Schrittmotor.png)

Um zwei Stepper-Motoren anschließen zu können, werden einmal die Pins 8-9-10-11, für den zweiten die Pins 2-3-4-5 verwendet:

`// Define the two steppers on different pins:`

`CheapStepper stepperX (8,9,10,11);`

`CheapStepper stepperY (2,3,4,5);`