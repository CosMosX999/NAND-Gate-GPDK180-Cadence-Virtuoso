# 2-Input CMOS NAND Gate Design Using Cadence Virtuoso

## 📌 Project Overview

This project demonstrates the design and implementation of a **2-input CMOS NAND Gate** using **Cadence Virtuoso** and **GPDK180 technology**.

The project covers the complete custom IC design flow, including:

* Schematic design
* Symbol creation
* Testbench design
* Functional simulation
* Physical layout
* DRC verification
* LVS verification
* Extracted layout

---

## 🛠️ Tools and Technology

* **EDA Tool:** Cadence Virtuoso
* **Technology:** GPDK180
* **Design Type:** Full Custom CMOS Design
* **Circuit:** 2-Input NAND Gate

---

## 🔧 CMOS NAND Gate Design

The 2-input CMOS NAND gate consists of:

### Pull-Up Network

* Two PMOS transistors connected in **parallel**.

### Pull-Down Network

* Two NMOS transistors connected in **series**.

The logic operation is:

**Y = NOT (A AND B)**

---

## 📊 Truth Table

| Input A | Input B | Output Y |
| ------- | ------- | -------- |
| 0       | 0       | 1        |
| 0       | 1       | 1        |
| 1       | 0       | 1        |
| 1       | 1       | 0        |

---

## 📁 Project Structure

```text
NAND-Gate-GPDK180-GitHub/
│
├── NAND_GATE/
│   ├── NAND_sch/
│   │   ├── schematic/
│   │   └── symbol/
│   │
│   ├── NAND_layout/
│   │   ├── layout/
│   │   └── av_extracted/
│   │
│   └── NAND_test/
│       └── schematic/
│
├── Screenshots/
│   ├── nand_schematic.png
│   ├── nand_layout.png
│   ├── drc_result.png
│   ├── lvs_result.png
│   └── simulation_waveform.png
│
├── Documentation/
│   └── print.pdf
│
└── README.md
```

---

## 📷 Design Screenshots

### NAND Gate Schematic

![NAND Gate Schematic](Screenshots/nand_schematic.png)

### NAND Gate Layout

![NAND Gate Layout](Screenshots/nand_layout.png)

### DRC Verification

![DRC Result](Screenshots/drc_result.png)

### LVS Verification

![LVS Result](Screenshots/lvs_result.png)

### Simulation Waveform

![Simulation Waveform](Screenshots/simulation_waveform.png)

---

## ✅ Verification

The NAND gate design was verified using:

* **DRC (Design Rule Check)** to verify layout design rules.
* **LVS (Layout Versus Schematic)** to verify that the layout matches the schematic.
* **Simulation** to verify the NAND logic operation.

---

## 🚀 Author

**Sachin Sharma**

B.Tech – Electronics and Communication Engineering

**Areas of Interest:**

* VLSI Design
* Analog Layout
* Embedded Systems
* Internet of Things (IoT)

