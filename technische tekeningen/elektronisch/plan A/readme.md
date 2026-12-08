# Plan A - PCB

Plan A gebruikt dezelfde componenten en pinout als plan B. Alleen het protoboard is vervangen door een eigen PCB van hetzelfde formaat (80 x 100 mm).

- `schema_planA.pdf`: elektronisch schema met dezelfde namen als plan B (MICROCONTROLLER1, DRV1, SENSOR1, BATTERIJ1, S1, DC-MOTOR1/2, LED1, R1) en de package (footprint) bij elk onderdeel
- `pcb_planA.pdf` / `.png`: layout van de PCB (boven, onder, samen)
- `kicad/`: KiCad 8 project (schema + PCB + eigen symbool- en footprintbibliotheek)

## Aansluitingen (male pin headers 2.54 mm + Dupont-draad 22AWG)
| header | pinnen |
|---|---|
| SENSOR1 (1x11) | D8, D7, D6, D5, D4, D3, D2, D1, IR, VCC, GND (zelfde volgorde als op de QTR-8A) |
| BATTERIJ1 (1x4) | 1 = +bat 1, 2 = +bat 2, 3 = -bat 1, 4 = -bat 2 (zoals plan B; 2 en 3 doorverbonden = serie) |
| S1 (1x2) | schakelaar tussen +bat 1 en VIN / VM |
| DC-MOTOR2 (1x2) | OUT1, OUT2 (IN1/IN2 = GPIO16/17) |
| DC-MOTOR1 (1x2) | OUT3, OUT4 (IN3/IN4 = GPIO18/19) |

ESP32 en DRV8833 steken in female headers, zodat je ze uit plan B kan hergebruiken.

## Openen en bestellen
1. Open `kicad/linefollower_planA.kicad_pro` in KiCad 8 (gratis, kicad.org).
2. Open de PCB-editor en druk op **B** om het GND-vlak op de onderzijde te vullen.
3. Kies **Inspecteren > Design Rules Checker** en los eventuele meldingen op.
4. Kies **Bestand > Fabricage-uitvoer > Gerbers** en daarna **Boorbestanden**. Zip de map en upload die bij JLCPCB of PCBWay.

Meet eerst met een schuifmaat na: de afstand tussen de pinrijen van de ESP32 (25.4 mm) en van de DRV8833 (12.7 mm), en de gaten van de sensor, de caster en de motorsteunen.
