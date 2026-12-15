# NE555 Timer Circuit – Astable Multivibrator

## 1. Project Overview

This project presents the schematic and PCB design of an NE555 timer circuit configured in Astable Mode. In this configuration, the NE555 timer IC generates a continuous oscillating output without requiring an external trigger for each cycle.

The PCB layout was developed using KiCad and incorporates through-hole components, an LED indicator, a slide switch and a screw terminal connector.

## 2. PCB Design

### Front Side

![PCB Front Side](Images/Frontside.png)

### Back Side

![PCB Back Side](Images/Backside.png)

## 3. Components Used

| Reference | Component | Value |
|---|---|---|
| U1 | NE555 Timer IC | NE555P |
| R1 | Resistor | 1kΩ |
| R2 | Resistor | 68kΩ |
| R3 | Resistor | 470Ω |
| C1 | Polarized Electrolytic Capacitor | 10µF |
| C2 | Capacitor | 10nF |
| C3 | Capacitor | 100nF |
| D1 | LED | LED |
| SW1 | SPDT Slide Switch | — |
| J1 | 2-Pin Screw Terminal | — |

## 4. Repository Structure

```text
## Repository Structure

```text
KiCad-NE555-Timer-Circuit/
│
├── README.md
│
├── BOM/
│   └── LED_Blinker_BOM.csv
│
├── Project/
│   ├── LED_Blinker.kicad_sch
│   ├── LED_Blinker.kicad_pcb
│   └── LED_Blinker.kicad_pro
│
├── Images/
│   ├── Frontside.png
│   └── Backside.png
│
├── Manufacturing/
│   └── Gerber, drill and manufacturing report files
│
└── Documentation/
    └── PCB_Design_Overview.md
```
```

## 5. Design and Verification

- Schematic design developed using KiCad.
- PCB layout designed using KiCad PCB Editor.
- Design Rule Check (DRC) completed.
- Gerber and drill files generated for PCB fabrication.
- Bill of Materials (BOM) exported.

## 6. Manufacturing Files

The `Manufacturing/` directory contains fabrication outputs generated using KiCad.

| File Type | Purpose |
|---|---|
| Copper Layers (`F_Cu`, `B_Cu`) | Define copper tracks and pads. |
| Solder Mask (`F_Mask`, `B_Mask`) | Define solder mask openings. |
| Paste Layers (`F_Paste`, `B_Paste`) | Define solder paste openings. |
| Silkscreen (`F_Silkscreen`, `B_Silkscreen`) | Contain component labels and markings. |
| Edge Cuts (`Edge_Cuts`) | Define the PCB outline. |
| PTH Drill File (`PTH.drl`) | Drilling information for plated through-holes. |
| NPTH Drill File (`NPTH.drl`) | Drilling information for non-plated holes. |
| Drill Report (`drl.rpt`) | Provides drill-related information. |
| Gerber Job File (`job.gbrjob`) | Contains manufacturing job information. |
| Manufacturing Report (`report.txt`) | Provides information about the exported manufacturing outputs. |

These files provide the fabrication data required by a PCB manufacturer.

## 7. Bill of Materials

The exported Bill of Materials is available in:

`LED_Blinker_BOM.csv`

## 8. Software Used

- KiCad

## 9. Project Documentation

For additional project information, refer to:

`Documentation/PCB_Design_Overview.md`

## 10. Author

**Harsh Darji**
