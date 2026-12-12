# Assembly of the DC Power Brick

## Soldering
\
### Wires
Attach color coded wires to the IO pads. E.g. red for power, black or green for ground and blue or white for digital input/output.

You can insert the wires into the holes (perpendicular) or or you can attach a short piece of the wires on top of the pad (perpendicular).

Suggested connections for the Sparkfun Thing Plus (USB-C) and the Adafruit Feather ESP32-S3 are below:

Main Connector

PAD       | Function                  | Thing Plus  | Feather
---       |---                        |---          |---
**3.3**   | Power                     | 3V3         | 3V3
**GND**   | Power                     | GND         | GND
**SCL**   | Serial Clock              | SCK  GPIO12 | SCK
**SDI***  | Master Out Slave In       | PICO GPIO11 | MO
**SDO***  | Master In Salve Out       | POCI GPIO13 | MI
**CS0**   | Chip Select Motor         | 0   GPIO21  | 5
**CS1**   | Chip Select Temp Left     | 1   GPIO7   | 6
**CS2**   | Chip Select Temo Right    | 2   GPIO6   | 9
DR1       | Data Ready Temp Left      | 3   GPIO5   | 12
DR2       | Data Ready Temp Right     | 4   GPIO4   | 13 (shared with LED)

Temp Sensor Connection

PAD       | Function
---       |---
**Square**| R1 Thermistor
**Round** | R1 Thermistor
**Round** | R2 Thermistor
**Round***| R2 Thermistor

Motoro Controller

PAD       | Function                    | Thing Plus  | Feather
---       |---                          |---          |---
**GND**   | Power                       | GND         | GND
*GND*     | Power                       | optional    | optional
*SLP*     | Sleep active high           | 5 GPIO2     | 11
*RST*     | Reset active high           | 6 GPIO1     | A0
FLT       | Fault active low            | A5 GPIO18   | A1
**A1**    | Half Bridge A 1 internal PD | A1 GPIO14   | A2
**A2**    | Half Bridge A 2             | A2 GPIO15   | A3
**B1**    | Half Bridge B 1             | A3 GPIO16   | A4
**B2**    | Half Bridge B 2             | A4 GPIO17   | A5


Pin 10 (Feather, Thing Plus)  is reserved for system button.
Require connections are in **bold**.


## Board Configuration


### Jumpers


#### Pin Outs
- [Thing Plus C Pinout](https://cdn.sparkfun.com/assets/3/9/5/f/e/SparkFun_Thing_Plus_ESP32_WROOM_C_graphical_datasheet2.pdf)
- [ESP32 S3 Pinout](https://learn.adafruit.com/assets/110811)
