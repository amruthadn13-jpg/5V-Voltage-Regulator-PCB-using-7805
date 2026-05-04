# 5V Voltage Regulator PCB using 7805

## Overview

This project shows the design of a 5V regulated power supply PCB using the 7805 voltage regulator. It converts an input voltage of 9V–12V into a stable 5V output for electronic circuits.

---

## Objectives

* Learn schematic design and PCB layout using KiCad
* Understand working of 7805 voltage regulator
* Practice component placement and routing
* Generate Gerber files for PCB manufacturing

---

## Circuit Description

DC Input (9V–12V) → 7805 Regulator → 5V Output → LED Indicator

---

## Components Used

* 7805 Voltage Regulator (TO-220)
* Input Capacitor (0.33µF)
* Output Capacitor (0.1µF)
* Electrolytic Capacitors (10µF)
* Resistor (220Ω)
* LED (5mm)
* Connector (Terminal Block / Pin Header)

---

## Working Principle

* The 7805 regulator converts higher DC voltage into a stable 5V output
* Capacitors are used to reduce noise and stabilize voltage
* LED indicates that power is ON

---

## PCB Design Details

* 2-layer PCB
* Through-hole components
* Ground plane used for stability
* Thick traces used for power lines

---

## Gerber Files

Gerber files are available in the Gerber folder.

Included layers:

* Top Copper
* Bottom Copper
* Solder Mask
* Silkscreen
* Edge Cuts
* Drill Files

---

## Key Learnings

* Basics of voltage regulation
* Use of capacitors in power circuits
* PCB layout design
* Design Rule Check (DRC)
* Gerber file generation

---

---

## Folder Structure

5V_Voltage_Regulator_PCB/
├── Images/
├── Gerber/
├── *.kicad_sch
├── *.kicad_pcb
├── README.md

---

## Future Improvements

* Add heat sink for 7805
* Replace with buck converter
* Add USB output

---

## Author

Amrutha D N
