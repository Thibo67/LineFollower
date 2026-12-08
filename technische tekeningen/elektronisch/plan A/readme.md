# Plan A - PCB

Plan A gebruikt dezelfde componenten en pinout als plan B. Alleen het protoboard is vervangen door een eigen PCB van hetzelfde formaat (80 x 100 mm, 2 lagen).

| bestand | inhoud |
|---|---|
| `schema_planA.pdf` | elektronisch schema met de package (footprint) bij elk onderdeel |
| `pcb_planA.pdf` / `pcb_planA.png` | layout van de PCB (boven, onder, samen) |
| `gerber_preview_planA.png` | preview gerenderd uit de Gerbers en boorbestanden hieronder |
| `gerber_planA_bestellen.zip` | Gerbers + boorbestanden, klaar om te uploaden bij JLCPCB of PCBWay |
| `kicad/` | KiCad-project (schema, PCB, eigen symbool- en footprintbibliotheek) |
| `kicad/gerber/` | dezelfde Gerbers en boorbestanden, los |
| `kicad/drc_rapport.rpt` | DRC-rapport van de definitieve PCB |
| `kicad/drc_rapport_eerste_controle.rpt` | DRC-rapport van de eerste controle (vóór de correcties) |

## Fabricageklaar maken (uitgevoerd in KiCad 10.0.8)

1. Footprints bijgewerkt vanuit de KiCad-bibliotheken (Extra > Footprints bijwerken vanuit bibliotheek): 0 fouten.
2. Massavlak (GND-zone op B.Cu) gevuld.
3. DRC uitgevoerd met "Alle zones hervullen" en "Testen op pariteit tussen printplaat en schema".
4. Gerbers geplot (F.Cu, B.Cu, F/B.Mask, F/B.Paste, F/B.Silkscreen, Edge.Cuts, Gerber X2 + taakbestand).
5. Boorbestanden gegenereerd (Excellon, mm, PTH en NPTH apart).

## DRC-resultaat

**Definitief (8/12/2026, KiCad 10.0.8): 0 overtredingen, 0 niet-verbonden pads, 0 pariteitsfouten tussen schema en PCB.**

```
** Found 0 DRC violations **
** Found 0 unconnected pads **
** Found 0 Footprint errors **
```

De eerste DRC gaf 35 overtredingen (2 fouten en 33 waarschuwingen) en 16 pariteitsmeldingen. Er waren geen kortsluitingen, geen te kleine afstanden tussen sporen en geen onderbroken verbindingen. Opgelost:

| melding | oplossing |
|---|---|
| NPTH binnen afbakening (caster-gaten H3/H4 onder de ESP32) | afbakening (courtyard) van de ESP32 beperkt tot de 2 headerrijen: de module zit ±10 mm hoger op female headers, dus de schroeven van de caster passen eronder |
| afbakeningen overlappen (H1-R1, H9-S1) | sensorgaten H1/H2 naar Y = 6.5 mm, tie-wrap-gaten H9/H10 naar (26.5; 54.5) en (53.5; 54.5) |
| footprint komt niet overeen met bibliotheek (headers, R1, LED1, montagegaten) | footprints bijgewerkt vanuit de KiCad-bibliotheek |
| silkscreen afgesneden door printplaatrand / over pads / overlappend | omtrek ESP32 binnen de rand gelegd, referenties DC-MOTOR1/2, R1 en LED1 verplaatst, silkscreen van SW1 rond de pads |
| pariteit: niet-gebruikte pinnen zonder net | niet-gebruikte pinnen krijgen het net `unconnected-(...)` zoals in het schema |

## Rijafstand van de modules

| module | rijafstand in footprint | nagemeten op mijn exemplaar |
|---|---|---|
| ESP32 DevKit V1 (30 pin) | 25.4 mm (15 pinnen per rij, steek 2.54 mm) | nog in te vullen |
| DRV8833 module (12 pin) | 12.7 mm (6 pinnen per rij, steek 2.54 mm) | nog in te vullen |

Meting: van het midden van een pin in de ene rij tot het midden van de pin er recht tegenover.

## Aansluitingen (male pin headers 2.54 mm + Dupont-draad 22AWG)
| header | pinnen |
|---|---|
| SENSOR1 (1x11) | D8, D7, D6, D5, D4, D3, D2, D1, IR, VCC, GND (zelfde volgorde als op de QTR-8A) |
| BATTERIJ1 (1x4) | 1 = +bat 1, 2 = +bat 2, 3 = -bat 1, 4 = -bat 2 (zoals plan B; 2 en 3 doorverbonden = serie) |
| S1 (1x2) | schakelaar tussen +bat 1 en VIN / VM |
| DC-MOTOR2 (1x2) | OUT1, OUT2 (IN1/IN2 = GPIO16/17) |
| DC-MOTOR1 (1x2) | OUT3, OUT4 (IN3/IN4 = GPIO18/19) |

ESP32 en DRV8833 steken in female headers, zodat je ze uit plan B kan hergebruiken.

## Bestellen
Upload `gerber_planA_bestellen.zip` bij JLCPCB of PCBWay: 2 lagen, 80 x 100 mm, 1.6 mm FR4, 1 oz koper, HASL. Alle onderdelen zijn THT en worden zelf gesoldeerd.

## Openen in KiCad
Open `kicad/linefollower_planA.kicad_pro` in KiCad 10 of nieuwer (gratis, kicad.org). De PCB is opgeslagen in het formaat van KiCad 10.
