# ⚡ 5T-CMOS-OTA-LTspice

> **LTspice-based design and simulation of a 5-Transistor CMOS OTA, covering DC operating point, AC gain and bandwidth, transient response, CMRR, PSRR, slew rate, and settling-time analysis.**

![Simulator](https://img.shields.io/badge/Simulator-LTspice%2026.1.1-blue?style=flat-square)
![MOSFET](https://img.shields.io/badge/MOSFET-Level--1-orange?style=flat-square)
![Circuit](https://img.shields.io/badge/Circuit-5T%20CMOS%20OTA-brightgreen?style=flat-square)
![Status](https://img.shields.io/badge/Project-Simulation%20Completed-success?style=flat-square)

---

## 📌 Table of Contents 

1. [Project Overview](#1-project-overview)
2. [Circuit Architecture](#2-circuit-architecture)
3. [Design Specifications and Device Parameters](#3-design-specifications-and-device-parameters)
4. [Simulation Methodology](#4-simulation-methodology)
5. [Theoretical and Mathematical Background](#5-theoretical-and-mathematical-background)
6. [DC Operating-Point Results](#6-dc-operating-point-results)
7. [Analytical MOSFET Saturation Verification](#7-analytical-mosfet-saturation-verification)
8. [Small-Signal Calculation](#8-small-signal-calculation)
9. [AC Analysis Results](#9-ac-analysis-results)
10. [Transient Analysis](#10-transient-analysis)
11. [Common-Mode Rejection Ratio](#11-common-mode-rejection-ratio)
12. [Positive Supply Disturbance Response](#12-positive-supply-disturbance-response)
13. [Negative-Supply / Tail-Node Disturbance Response](#13-negative-supply--tail-node-disturbance-response)
14. [Slew-Rate Analysis](#14-slew-rate-analysis)
15. [Settling-Time Analysis](#15-settling-time-analysis)
16. [Consolidated Performance Summary](#16-consolidated-performance-summary)
17. [Repository Contents](#17-repository-contents)
18. [Limitations and Future Scope](#18-limitations-and-future-scope)
19. [Project Documentation & Downloads](#19-project-documentation--downloads)
20. [Conclusion](#20-conclusion)

---

## 1. Project Overview

This repository presents the design, simulation, and performance characterization of a **Five-Transistor CMOS Operational Transconductance Amplifier (5T CMOS OTA)** using **LTspice**.

The project investigates the fundamental analog performance of a five-transistor OTA topology through multiple simulation analyses. The circuit consists of a differential NMOS input pair, an NMOS tail-current transistor, and a PMOS current-mirror active load.

The primary objective is to understand the relationship between transistor-level parameters, small-signal behavior, frequency response, transient characteristics, and important analog performance metrics. The design is implemented using **Level-1 NMOS and PMOS models** and simulated with **LTspice 26.1.1**.

### 🔬 Main Areas of Investigation

* CMOS differential-pair operation
* PMOS current-mirror active load
* DC operating-point analysis
* Small-signal transconductance and output resistance
* Open-loop differential voltage gain
* $-3\text{ dB}$ bandwidth and unity-gain frequency
* Transient response and voltage gain
* Common-Mode Rejection Ratio (CMRR)
* Positive supply disturbance response ($\text{PSRR}^+$)
* Lower-return / negative-supply disturbance response ($\text{PSRR}^-$)
* Rising and falling slew rates
* 2% settling-time analysis

---

## 2. Circuit Architecture

The OTA consists of five MOSFETs:

| Transistor | Type | Function |
| :--- | :---: | :--- |
| **M1** | NMOS | Differential input transistor |
| **M2** | NMOS | Differential input transistor |
| **M3** | NMOS | Tail-current transistor |
| **M4** | PMOS | Active-load transistor |
| **M5** | PMOS | Current-mirror reference transistor |

The differential input stage converts an input voltage difference into a differential drain-current variation. The PMOS current mirror acts as an active load and converts the differential signal into a single-ended output.

### 🖼️ Circuit Schematic

![Main 5T OTA Schematic](Screenshots/01_Main_5T_OTA_Schematic.png)

---

## 3. Design Specifications and Device Parameters

### 3.1 Supply and Bias Conditions

| Parameter | Value |
| :--- | :---: |
| Supply voltage ($V_{DD}$) | $1.8\text{ V}$ |
| Input common-mode voltage | $0.9\text{ V}$ |
| Bias voltage ($V_{BIAS}$) | $0.6\text{ V}$ |
| Load capacitance ($C_L$) | $1\text{ pF}$ |
| Temperature | $27^\circ\text{C}$ |
| Simulator | LTspice 26.1.1 |

### 3.2 Transistor Dimensions

| MOSFET | Width ($W$) | Length ($L$) | Aspect Ratio ($W/L$) |
| :---: | :---: | :---: | :---: |
| **M1** | $2.2\ \mu\text{m}$ | $1\ \mu\text{m}$ | $2.2$ |
| **M2** | $2.2\ \mu\text{m}$ | $1\ \mu\text{m}$ | $2.2$ |
| **M3** | $4.4\ \mu\text{m}$ | $1\ \mu\text{m}$ | $4.4$ |
| **M4** | $4.4\ \mu\text{m}$ | $1\ \mu\text{m}$ | $4.4$ |
| **M5** | $4.4\ \mu\text{m}$ | $1\ \mu\text{m}$ | $4.4$ |

### 3.3 MOSFET Model Parameters

**NMOS Model**
```spice
.model NM NMOS (LEVEL=1 VTO=0.45 KP=200u LAMBDA=0.05)
```

**PMOS Model**
```spice
.model PM PMOS (LEVEL=1 VTO=-0.45 KP=100u LAMBDA=0.05)
```

> *Note: These are simplified Level-1 MOSFET models used for circuit-level simulation. They are not foundry-specific semiconductor process models.*

---

## 4. Simulation Methodology

The OTA was evaluated through the following simulation stages:

| Analysis | Purpose |
| :--- | :--- |
| **DC Operating Point** | Determine node voltages and transistor currents |
| **AC Analysis** | Determine open-loop gain and frequency response |
| **Transient Analysis** | Verify differential amplification |
| **CMRR Analysis** | Evaluate common-mode signal rejection |
| **$\text{PSRR}^+$ Analysis** | Evaluate positive supply disturbance response |
| **$\text{PSRR}^-$ / Lower-Return Disturbance** | Evaluate response to lower-rail / return excitation |
| **Slew-Rate Analysis** | Determine large-signal output transition rate |
| **Settling-Time Analysis** | Measure time to enter the 2% settling band |

### 💻 Important Simulation Commands

```spice
* DC Operating Point
.op

* AC Analysis
.ac dec 100 1 100Meg

* Transient Analysis (1 kHz Small-Signal)
.tran 0 10m 0 2u

* Slew-Rate Analysis
.tran 0 100u 0 1n

* Settling-Time Analysis
.tran 0 100u 0 1n
```

---

## 5. Theoretical and Mathematical Background

### 5.1 MOSFET Operating Regions

For an NMOS transistor, the overdrive voltage is:

```math
V_{OV} = V_{GS} - V_{TH}
```

* **Cutoff:** $V_{GS} < V_{TH}$
* **Triode:** $V_{DS} < V_{OV}$
* **Saturation:** $V_{DS} \geq V_{OV}$

For a PMOS transistor, using the corresponding positive-voltage convention:

```math
V_{OV,p} = V_{SG} - |V_{TH,p}|, \qquad V_{SD} \geq V_{OV,p} \text{ (Saturation)}
```

### 5.2 MOSFET Drain Current

For the Level-1 long-channel saturation approximation:

```math
I_D = \frac{1}{2} K_P \frac{W}{L} V_{OV}^2 (1 + \lambda V_{DS})
```

*(For PMOS, voltage and current magnitudes are used consistently.)*

### 5.3 Small-Signal Transconductance

```math
g_m = \frac{\partial I_D}{\partial V_{GS}} \approx \frac{2 I_D}{V_{OV}}
```

### 5.4 Small-Signal Output Resistance

```math
r_o \approx \frac{1}{\lambda I_D}, \qquad R_{out} = r_{o,n} \parallel r_{o,p}
```

### 5.5 Differential Voltage Gain

```math
A_v \approx g_{m1}(r_{o2} \parallel r_{o4}), \qquad A_v(\text{dB}) = 20\log_{10}|A_v|
```

### 5.6 Dominant-Pole Bandwidth

```math
f_p \approx \frac{1}{2\pi R_{out} C_L}
```

### 5.7 Gain-Bandwidth Product

```math
\text{GBW} \approx A_{v0} \times f_p
```

where $A_{v0}$ is the low-frequency voltage gain in $\text{V/V}$.

### 5.8 Unity-Gain Frequency

For a single-dominant-pole approximation:

```math
f_u \approx A_{v0} f_p
```

### 5.9 CMRR

```math
\text{CMRR} = \left|\frac{A_d}{A_{cm}}\right|, \qquad \text{CMRR}(\text{dB}) = A_d(\text{dB}) - A_{cm}(\text{dB})
```

### 5.10 PSRR

For a supply disturbance transfer:

```math
A_{\text{supply}} = \frac{V_{\text{out}}}{V_{\text{supply}}}, \qquad \text{PSRR}(\text{dB}) = 20\log_{10}\left|\frac{A_d}{A_{\text{supply}}}\right|
```

*(The supply-disturbance measurement and the gain-referenced rejection value are reported separately.)*

### 5.11 Slew Rate

```math
\text{SR} = \left|\frac{dV_{\text{out}}}{dt}\right|, \qquad \text{SR}_{\text{theoretical}} \approx \frac{I_{SS}}{C_L}
```

### 5.12 Settling Time

For a first-order response, the time required to enter a 2% error band is:

```math
T_{s,2\%} \approx -\tau \ln(0.02) \approx 3.912\tau, \qquad \tau = R_{out} C_L
```

---

## 6. DC Operating-Point Results

The DC operating-point analysis provides the steady-state node voltages and transistor currents.

### 6.1 Node Voltages

| Node | Voltage |
| :--- | :---: |
| `V(inn)` | $0.900000\text{ V}$ |
| `V(inp)` | $0.900000\text{ V}$ |
| `V(n001)` | $1.20108\text{ V}$ |
| `V(n002)` | $0.302157\text{ V}$ |
| `V(out)` | $1.20108\text{ V}$ |
| `V(vbias)` | $0.600000\text{ V}$ |
| `V(vdd)` | $1.800000\text{ V}$ |

### 6.2 Drain Currents

| Transistor | Drain Current |
| :---: | :---: |
| **M1** | $5.02479\ \mu\text{A}$ |
| **M2** | $5.02479\ \mu\text{A}$ |
| **M3** | $10.0496\ \mu\text{A}$ |
| **M4** | $-5.0248\ \mu\text{A}$ |
| **M5** | $-5.0248\ \mu\text{A}$ |

### 6.3 Gate and Bulk Currents

The simulated gate currents are zero at the displayed precision.

| Transistor | Bulk Current |
| :---: | :---: |
| **M1** | $-9.08927 \times 10^{-13}\text{ A}$ |
| **M2** | $-9.08927 \times 10^{-13}\text{ A}$ |
| **M3** | $-3.12157 \times 10^{-13}\text{ A}$ |
| **M4** | $+6.08916 \times 10^{-13}\text{ A}$ |
| **M5** | $+6.08916 \times 10^{-13}\text{ A}$ |

### 6.4 Tail Current & DC Power Consumption

```math
I_{SS} = I_{D3} = 10.0496\ \mu\text{A}
```

```math
P_{DC} = V_{DD} \times I_{DD} = 1.8\text{ V} \times 10.0496\ \mu\text{A} \implies \boxed{P_{DC} = 18.08928\ \mu\text{W}}
```

### 🖼️ DC Operating-Point Screenshots

| DC Operating Point Setup |
| :---: |
| ![DC OP Setup](Screenshots/03_DC_Operating_Point_Setup.png) |

---

## 7. Analytical MOSFET Saturation Verification

Using the recorded DC operating-point voltages and schematic connections:

* **For M1 and M2 (NMOS):**

```math
V_{GS} = 0.9 - 0.302157 = 0.597843\text{ V}, \qquad V_{OV} = 0.597843 - 0.45 = 0.147843\text{ V}
```

```math
V_{DS} = 1.20108 - 0.302157 = 0.898923\text{ V} \implies V_{DS} > V_{OV} \quad (\text{Saturation})
```

* **For M3 (NMOS):**

```math
V_{GS} = 0.6\text{ V}, \qquad V_{OV} = 0.6 - 0.45 = 0.15\text{ V}
```

```math
V_{DS} = 0.302157\text{ V} \implies V_{DS} > V_{OV} \quad (\text{Saturation})
```

* **For M4 and M5 (PMOS):**

```math
V_{SG} = 1.8 - 1.20108 = 0.59892\text{ V}, \qquad V_{OV,p} = 0.59892 - 0.45 = 0.14892\text{ V}
```

```math
V_{SD} = 1.8 - 1.20108 = 0.59892\text{ V} \implies V_{SD} > V_{OV,p} \quad (\text{Saturation})
```

> *Note: This is an analytical region check based on the recorded node voltages and circuit topology, not a separately exported LTspice operating-region flag.*

---

## 8. Small-Signal Calculation

Using the M1 drain current and calculated overdrive voltage:

```math
g_{m1} = \frac{2 I_{D1}}{V_{OV1}} = \frac{2(5.02479\ \mu\text{A})}{0.147843\text{ V}} \implies \boxed{g_{m1} \approx 67.96\ \mu\text{S}}
```

For M2 and M4 (first-order approximation $`r_o \approx 1/(\lambda I_D)`$):
```math
r_{o2} \approx \frac{1}{0.05(5.02479\ \mu\text{A})} \approx 3.980\text{ M}\Omega, \qquad r_{o4} \approx 3.980\text{ M}\Omega
```

```math
R_{out} \approx r_{o2} \parallel r_{o4} \approx 1.990\text{ M}\Omega
```

Using the simplified small-signal model:

```math
A_v \approx g_{m1} R_{out} \approx 67.96\ \mu\text{S} \times 1.990\text{ M}\Omega \implies \boxed{A_v \approx 135.2\text{ V/V}}
```

> **Note:** Including the $`(1 + \lambda V_{DS})`$ factor refines $`R_{out} \approx 2.065\text{ M}\Omega`$ and $`A_v \approx 140.34\text{ V/V}`$, closely matching LTspice.

---

## 9. AC Analysis Results

### 9.1 Differential Input Configuration

| Input | AC Magnitude | Phase |
| :--- | :---: | :---: |
| **V2** | $0.5\text{ V}$ | $0^\circ$ |
| **V3** | $0.5\text{ V}$ | $180^\circ$ |
| **Differential Input** | $1\text{ V}$ | — |

### 9.2 Low-Frequency Gain

Measured at $1\text{ Hz}$:

```math
A_v = 42.927693\text{ dB} \implies A_v = 10^{42.927693/20} \implies \boxed{A_v \approx 140.1\text{ V/V}}
```

### 9.3 $-3\text{ dB}$ Bandwidth

Target magnitude: $A_{3\text{dB}} = 42.927693 - 3 = 39.927693\text{ dB}$.

**Numbered Screenshot 07 Cursor:**

| Parameter | Value |
| :--- | :---: |
| Frequency | $77.006749\text{ kHz}$ |
| Magnitude | $39.914142\text{ dB}$ |
| Phase | $-45.019722^\circ$ |
| Group Delay | $1.0334061\ \mu\text{s}$ |

*(The measured cursor is approximately 0.013551 dB below the calculated -3 dB target.)*

### 9.4 Unity-Gain Frequency

**Numbered Screenshot 08 Cursor:**

| Parameter | Value |
| :--- | :---: |
| Frequency | $10.777135\text{ MHz}$ |
| Magnitude | $2.0020268\text{ mdB}$ |
| Phase | $-89.590868^\circ$ |
| Group Delay | $105.47908\text{ ps}$ |

The UGF is approximately $10.78\text{ MHz}$ (open-loop phase margin estimate $\approx 90.41^\circ$).

### 9.5 Bandwidth and GBW Estimate

```math
R_{out} \approx \frac{A_v}{g_m} = \frac{140.1}{67.96 \times 10^{-6}} \approx 2.061\text{ M}\Omega
```

```math
f_p \approx \frac{1}{2\pi(2.061 \times 10^6)(1 \times 10^{-12})} \implies \boxed{f_p \approx 77.3\text{ kHz}}
```

```math
\text{GBW} \approx 140.1 \times 77.3\text{ kHz} \implies \boxed{\text{GBW} \approx 10.83\text{ MHz}}
```

### 🖼️ AC Analysis Screenshots

| AC Setup | Open-Loop Bode Plot |
| :---: | :---: |
| ![AC Analysis Setup](Screenshots/04_AC_Analysis_Setup.png) | ![AC Open Loop Bode Plot](Screenshots/05_AC_Open_Loop_Gain_Bode_Plot.png) |

| Low-Frequency Gain (1 Hz) | Near -3 dB Bandwidth | Unity-Gain Frequency (UGF) |
| :---: | :---: | :---: |
| ![AC Low Frequency Gain](Screenshots/06_AC_Low_Frequency_Gain.png) | ![AC 3dB Bandwidth](Screenshots/07_AC_3dB_Bandwidth.png) | ![AC UGF Cursor](Screenshots/08_AC_UGF_Cursor.png) |

---

## 10. Transient Analysis

### 10.1 Input Configuration

Two $1\text{ kHz}$ sinusoidal sources with $180^\circ$ phase difference (differential input $\approx 1\text{ mV}$ peak):

```math
V_2 = \text{SINE}(0.9,\ 0.5\text{m},\ 1\text{k},\ 0,\ 0,\ 0)
```

```math
V_3 = \text{SINE}(0.9,\ 0.5\text{m},\ 1\text{k},\ 0,\ 0,\ 180)
```

### 10.2 Output & Differential Input Measurements

| Output Parameter | Value | Input Parameter | Value |
| :--- | :---: | :--- | :---: |
| Maximum output voltage | $1.3413021\text{ V}$ | Negative cursor | $-999.64145\ \mu\text{V}$ |
| Minimum output voltage | $1.061477\text{ V}$ | Positive cursor | $+998.09683\ \mu\text{V}$ |
| **Output peak-to-peak** | $279.82511\text{ mV}$ | **Differential peak-to-peak** | $1.9977383\text{ mV}$ |

### 10.3 Transient Gain Calculation

```math
A_v = \frac{V_{\text{out(pp)}}}{V_{\text{in(pp)}}} = \frac{279.82511\text{ mV}}{1.9977383\text{ mV}} \implies \boxed{A_v = 140.070954\text{ V/V}}
```

```math
A_v(\text{dB}) = 20\log_{10}(140.070954) \implies \boxed{A_v \approx 42.926962\text{ dB}}
```

### 🖼️ Transient Screenshots

| Transient Schematic | Input & Output Waveforms |
| :---: | :---: |
| ![Transient Schematic](Screenshots/13_Transient_Final_Schematic.png) | ![Input Output Transient](Screenshots/10_Input_Output_Transient.png) |

| Output Peak-to-Peak Cursor | Differential Input Cursor |
| :---: | :---: |
| ![Output Peak to Peak](Screenshots/11_Output_Peak_to_Peak_Measurement.png) | ![Input Differential](Screenshots/12_Input_Differential_Measurement.png) |

---

## 11. Common-Mode Rejection Ratio

Both inputs receive equal AC signals in phase: $V_2 = V_3 = 1\text{ V}\angle 0^\circ$.

* **Measured common-mode gain at $1\text{ Hz}$:** $A_{cm} = -48.80621\text{ dB}$
* **Differential gain:** $A_d = 42.927693\text{ dB}$

```math
\text{CMRR} = A_d - A_{cm} = 42.927693 - (-48.80621) \implies \boxed{\text{CMRR} = 91.733903\text{ dB}}
```

### 🖼️ CMRR Screenshots

| CMRR Setup Schematic | Common-Mode Gain Cursor (1 Hz) | CMRR Full Bode Plot |
| :---: | :---: | :---: |
| ![CMRR Setup](Screenshots/17_CMRR_Setup_Schematic.png) | ![CMRR Cursor](Screenshots/18_Common_Mode_Gain_Cursor.png) | ![CMRR Full Bode](Screenshots/19_CMRR_Full_Bode_Plot.png) |

---

## 12. Positive Supply Disturbance Response

The positive supply source ($V_{DD}$) is excited with a $1\text{ V}$ AC disturbance while input and bias AC magnitudes are zero (`5T_OTA_PSRR_Plus_True`).

* **Measured at $1\text{ Hz}$:** $A_{\text{supply+}} = -0.00011146998\text{ dB}$ ($-111.47\ \mu\text{dB}$)
* **Gain-referenced rejection:**

```math
\text{PSRR}^+ = A_d - A_{\text{supply+}} = 42.927693 - (-0.00011146998) \implies \boxed{\text{PSRR}^+ \approx 42.92780447\text{ dB}}
```

*(The raw supply-to-output transfer and the gain-referenced rejection are distinct reported quantities.)*

### 🖼️ $\text{PSRR}^+$ Screenshots (Verified True Setup)

| $\text{PSRR}^+$ Schematic Setup | $\text{PSRR}^+$ Bode Plot | $\text{PSRR}^+$ 1 Hz Cursor |
| :---: | :---: | :---: |
| ![PSRR+ Setup](Screenshots/42_PSRR_Plus_Schematic_Setup.png) | ![PSRR+ Bode](Screenshots/43_PSRR_Plus_Bode_Plot.png) | ![PSRR+ Cursor](Screenshots/44_PSRR_Plus_Low_Frequency_Cursor.png) |

---

## 13. Negative-Supply / Tail-Node Disturbance Response

The revised measurement injects an AC disturbance at the lower supply-return node with $V_{BIAS}$ referenced to the perturbed rail (`5T_OTA_PSRR_Minus_True`).

* **Measured at $1\text{ Hz}$:** $A_{\text{tail}} = -48.775541\text{ dB}$
* **Gain-referenced response:**

```math
\text{PSRR}^- = 42.927693 - (-48.775541) \implies \boxed{\text{PSRR}^- = 91.703234\text{ dB}}
```

> **Important:** This measurement is identified as a lower-return / tail-side disturbance response. It should not be interpreted as a fully validated conventional negative-rail PSRR measurement without a separately defined negative supply rail and injection configuration.

### 🖼️ $\text{PSRR}^-$ Screenshots (Verified True Setup)

| $\text{PSRR}^-$ Schematic Setup | $\text{PSRR}^-$ Bode Plot | $\text{PSRR}^-$ 1 Hz Cursor |
| :---: | :---: | :---: |
| ![PSRR- Setup](Screenshots/39_PSRR_Minus_Schematic_Setup.png) | ![PSRR- Bode](Screenshots/40_PSRR_Minus_Bode_Plot.png) | ![PSRR- Cursor](Screenshots/41_PSRR_Minus_Low_Frequency_Cursor.png) |

---

## 14. Slew-Rate Analysis

### 14.1 Rising Slew Rate

```math
\text{SR}_{\text{rise}} = \frac{\Delta V_{\text{out}}}{\Delta t} = \frac{316.28455 \times 10^{-3}\text{ V}}{31.788441 \times 10^{-9}\text{ s}} \implies \boxed{\text{SR}_{\text{rise}} = 9.94967 \times 10^6\text{ V/s} = 9.94967\text{ V/}\mu\text{s}}
```

### 14.2 Falling Slew Rate

```math
\text{SR}_{\text{fall}} = \frac{\Delta V_{\text{out}}}{\Delta t} = \frac{-336.20166 \times 10^{-3}\text{ V}}{33.23185 \times 10^{-9}\text{ s}} \implies \boxed{\text{SR}_{\text{fall}} = -1.01169 \times 10^7\text{ V/s}}
```

Magnitude:

```math
|\text{SR}_{\text{fall}}| = 10.1169\text{ V/}\mu\text{s}
```

### 14.3 Theoretical Current-Limited Estimate

```math
\text{SR}_{\text{theoretical}} \approx \frac{I_{SS}}{C_L} = \frac{10.0496\ \mu\text{A}}{1\text{ pF}} \implies \boxed{\text{SR}_{\text{theoretical}} \approx 10.0496\text{ V/}\mu\text{s}}
```

### 🖼️ Slew-Rate Screenshots

| Slew Rate Input Setup | Full Output Waveform |
| :---: | :---: |
| ![Slew Rate Setup](Screenshots/28_Slew_Rate_Input_Setup.png) | ![Slew Rate Output](Screenshots/29_Slew_Rate_Output_Waveform.png) |

| Rising Slew Rate Cursor | Falling Slew Rate Cursor |
| :---: | :---: |
| ![Rising Slew Rate](Screenshots/31_Rising_Slew_Rate_Cursor.png) | ![Falling Slew Rate](Screenshots/34_Falling_Slew_Rate_Cursor.png) |

---

## 15. Settling-Time Analysis

The differential input step is approximately $1\text{ mV}$.

| Parameter | Value |
| :--- | :---: |
| Step start time | $10\ \mu\text{s}$ |
| Settling cursor time | $18.16185\ \mu\text{s}$ |
| Initial output | $1.201084\text{ V}$ |
| Output at cursor (2% band) | $1.338627\text{ V}$ |

Settling interval:

```math
T_s = 18.1618497 - 10 \implies \boxed{T_{s,2\%} = 8.1618497\ \mu\text{s}}
```

For a first-order response:

```math
T_{s,2\%} \approx 3.912\tau
```

### 🖼️ Settling-Time Screenshots

| Settling Time Input Setup | Output Waveform | 2% Settling Cursor |
| :---: | :---: | :---: |
| ![Settling Time Setup](Screenshots/35_Settling_Time_Input_Setup.png) | ![Settling Time Output](Screenshots/36_Settling_Time_Output_Waveform.png) | ![Settling Time Cursor](Screenshots/38_Settling_Time_2Percent_Cursor.png) |

---

## 16. Consolidated Performance Summary

| Parameter | Simulated / Calculated Result |
| :--- | :---: |
| Supply voltage ($V_{DD}$) | $1.8\text{ V}$ |
| Tail current ($I_{SS}$) | $10.0496\ \mu\text{A}$ |
| DC power consumption ($P_{DC}$) | $18.08928\ \mu\text{W}$ |
| Low-frequency gain ($A_d$) | $42.927693\text{ dB}$ |
| Linear voltage gain | $\approx 140.1\text{ V/V}$ |
| $-3\text{ dB}$ bandwidth cursor | $77.006749\text{ kHz}$ |
| Unity-gain frequency (UGF) | $10.777135\text{ MHz}$ |
| Estimated GBW | $\approx 10.73\text{–}10.83\text{ MHz}$ |
| CMRR | $91.733903\text{ dB}$ |
| Gain-referenced $\text{PSRR}^+$ | $42.92780447\text{ dB}$ |
| Gain-referenced $\text{PSRR}^-$ / lower-return rejection | $91.703234\text{ dB}$ |
| Rising slew rate | $9.94967\text{ V/}\mu\text{s}$ |
| Falling slew-rate magnitude | $10.1169\text{ V/}\mu\text{s}$ |
| 2% settling time ($T_s$) | $8.1618497\ \mu\text{s}$ |

---

## 17. Repository Contents

Suggested repository organization:

```text
5T-CMOS-OTA-LTspice/
│
├── README.md
│
├── LTspice/
│   ├── 5T_OTA.asc
│   ├── 5T_OTA_AC.asc
│   ├── 5T_OTA_DC_OP.asc
│   ├── 5T_OTA_CMRR.asc
│   ├── 5T_OTA_PSRR_Plus_True.asc
│   ├── 5T_OTA_PSRR_Minus_True.asc
│   ├── 5T_OTA_Slew_Rate.asc
│   ├── 5T_OTA_Slew_Rate_Falling.asc
│   ├── 5T_OTA_Settling_Time.asc
│   └── 5T_OTA_Transient_Final.asc
│
├── Screenshots/
│   ├── 01_Main_5T_OTA_Schematic.webp
│   ├── 02_MOSFET_Model_Parameters.png
│   ├── ...
│   └── 44_PSRR_Plus_Low_Frequency_Cursor.png
│
└── Documentation/
    ├── 5T CMOS OTA Design Calculations.pdf
    ├── 5T_CMOS_OTA_IEEE_Paper_Final_Refined.pdf
    ├── 5T_CMOS_OTA_Presentation.pptx
    └── README.md
```

*(Only files actually uploaded to the repository should be considered available.)*

---

## 18. Limitations and Future Scope

The present work is a simulation-based study using simplified Level-1 MOSFET models. The following extensions can improve the design and establish more comprehensive circuit validation:

* Replace Level-1 models with foundry-specific BSIM models.
* Perform process, voltage, and temperature (PVT) corner analysis.
* Perform Monte Carlo mismatch analysis.
* Verify transistor operating regions directly using simulator operating-point parameters.
* Evaluate output swing and input common-mode range (ICMR).
* Study power-supply sensitivity with a clearly defined positive and negative supply architecture.
* Investigate noise, offset, and stability under closed-loop operation.
* Compare analytical estimates with more advanced device models.

---

## 19. Project Documentation & Downloads

| Document | Format | Link |
| :--- | :---: | :--- |
| **IEEE-Style Technical Paper** | PDF | [View / Download Paper](Documentation/5T_CMOS_OTA_IEEE_Paper_Final_Refined.pdf) |
| **Project Presentation Slides** | PPTX | [Download Presentation](Documentation/5T_CMOS_OTA_Presentation.pptx) |
| **Hand Design Calculations** | PDF | [View / Download Calculations](Documentation/5T%20CMOS%20OTA%20Design%20Calculations.pdf) |

---

## 20. Conclusion

This project demonstrates the transistor-level design and simulation-based characterization of a five-transistor CMOS operational transconductance amplifier. The simulated circuit exhibits approximately $42.93\text{ dB}$ low-frequency differential gain, a unity-gain frequency near $10.78\text{ MHz}$, and a common-mode rejection ratio of approximately $91.73\text{ dB}$. The transient study yields rising and falling slew-rate magnitudes of approximately $9.95\text{ V/}\mu\text{s}$ and $10.12\text{ V/}\mu\text{s}$, respectively, and a measured 2% settling interval of approximately $8.16\ \mu\text{s}$.

---

## 👤 Author

**Ankit Ghosh**  
Department of Electronics and Telecommunication Engineering  
Indian Institute of Engineering Science and Technology (IIEST), Shibpur  
📧 `2024etb036.ankit@students.iiests.ac.in`

> **Project Scope:** This repository is intended for academic learning, circuit simulation, and technical reference. The reported values are based on the stated LTspice simulation configurations and should not be interpreted as measured silicon performance.
