5V Voltage Regulator PCB using 7805
📌 Project Overview
This project demonstrates the design of a 5V regulated power supply PCB using the 7805 voltage regulator. It converts an unregulated DC input (9V–12V) into a stable 5V output suitable for powering electronic circuits.

🎯 Objectives
Learn schematic design and PCB layout in KiCad

Understand voltage regulation using 7805

Practice component placement and routing

Generate Gerber files for manufacturing

🔌 Circuit Description
DC Input (9V–12V)
        ↓
     7805 Regulator
        ↓
     5V Output
        ↓
     LED Indicator
🧩 Components Used
Component	Value / Type
Voltage Regulator	7805 (TO-220)
Input Capacitor	0.33µF
Output Capacitor	0.1µF
Electrolytic Capacitors	10µF
Resistor	220Ω
LED	5mm
Connector	Terminal Block / Pin Header
⚙️ Working Principle
The 7805 regulator converts higher DC voltage to a stable 5V output

Capacitors filter noise and stabilize voltage

The LED indicates power ON status

🖼️ Project Images
🔹 Schematic

🔹 PCB Layout

🔹 3D View

🧱 PCB Design Details
2-layer PCB

Through-hole components

Ground plane added for better stability

Thick traces used for power lines

📦 Gerber Files
Gerber files are included in the Gerber/ folder.

Included Layers:
Top Copper (F.Cu)

Bottom Copper (B.Cu)

Solder Mask

Silkscreen

Edge Cuts

Drill Files

🚀 How to Use
Open project in KiCad

Review schematic and PCB layout

Generate Gerber files (if needed)

Upload Gerber files to PCB manufacturer

🎓 Key Learnings
Voltage regulation basics

Importance of decoupling capacitors

PCB layout best practices

Design Rule Check (DRC)

Gerber file generation

🎤 Interview Questions Covered
What is a voltage regulator?

Why are capacitors used in power circuits?

What is decoupling?

Why input voltage must be greater than 5V in 7805?

How to reduce noise in PCB design?

📁 Folder Structure
5V_Voltage_Regulator_PCB/
 ├── Images/
 ├── Gerber/
 ├── *.kicad_sch
 ├── *.kicad_pcb
 ├── README.md
🔥 Future Improvements
Add heat sink for 7805

Replace with switching regulator (buck converter)

Add USB output

👨‍💻 Author
Your Name

