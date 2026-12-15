# NE555 Timer Circuit – Astable Multivibrator

## 1. Project Overview

This project involves the design and development of a PCB based on the NE555 timer IC operating in **Astable Mode**. In this configuration, the NE555 generates a continuous square-wave output without requiring an external trigger for each cycle.

The circuit includes timing resistors, capacitors, an LED indicator, a slide switch, and a screw terminal connector. The schematic and PCB layout were developed using KiCad.

### 2. Design Objectives

- Develop a PCB based on the NE555 timer IC.
- Create and organize the circuit schematic.
- Select appropriate component footprints.
- Design the PCB layout and routing.
- Verify the PCB using KiCad Design Rule Check (DRC).
- Generate manufacturing files for PCB fabrication.

### 3. Main Components

| Reference | Component | Value |
|---|---|---|
| U1 | NE555 Timer IC | NE555P |
| R1 | Resistor | 1 kΩ |
| R2 | Resistor | 68 kΩ |
| R3 | Resistor | 470 Ω |
| C1 | Capacitor | 10 µF |
| C2 | Capacitor | 10 nF |
| C3 | Capacitor | 100 nF |
| D1 | LED | LED |
| SW1 | SPDT Slide Switch | — |
| J1 | 2-Pin Screw Terminal | — |

### 4. Software Used

- **PCB Design Software:** KiCad
- **Schematic Design:** KiCad Schematic Editor
- **PCB Layout:** KiCad PCB Editor
- **Design Verification:** KiCad DRC

### 5. Design and Verification

The schematic and PCB layout were prepared in KiCad. Component footprints were assigned and PCB routing was completed.

The design was checked using the KiCad Design Rule Check (DRC).

### 6. Manufacturing Outputs

The manufacturing directory contains:

- Gerber copper layer files
- Solder mask files
- Silkscreen files
- Solder paste files
- Board outline file
- PTH and NPTH drill files
- Gerber job configuration
- Manufacturing and drill reports

### 7. Project Files

The repository includes:

- KiCad schematic source file
- KiCad PCB layout source file
- KiCad project settings
- Bill of Materials (BOM)
- PCB front and back images
- Manufacturing outputs

### 8. Development Acknowledgement

The PCB design and layout work were carried out by the project author. AI assistance was used as a reference for understanding and establishing circuit connections.

---

**Project:** NE555 Timer Circuit  
**Design Software:** KiCad