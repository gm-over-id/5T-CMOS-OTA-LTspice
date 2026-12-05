# ⚡ 5T-CMOS-OTA-LTspice

<p align="center">
  <strong>Design, Simulation, and Performance Characterization of a Five-Transistor CMOS Operational Transconductance Amplifier</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Simulator-LTspice%2026.1.1-blue?style=for-the-badge" alt="LTspice 26.1.1">
  <img src="https://img.shields.io/badge/Device%20Model-Level--1-orange?style=for-the-badge" alt="Level-1 MOSFET model">
  <img src="https://img.shields.io/badge/Topology-5T%20CMOS%20OTA-green?style=for-the-badge" alt="5T CMOS OTA">
  <img src="https://img.shields.io/badge/Supply-1.8%20V-purple?style=for-the-badge" alt="1.8 V supply">
  <img src="https://img.shields.io/badge/Status-Simulation%20Study-brightgreen?style=for-the-badge" alt="Simulation study">
</p>

> **Project summary:** LTspice-based design and simulation of a five-transistor CMOS OTA. The study covers DC operating point, small-signal modelling, AC gain and bandwidth, transient response, CMRR, supply/tail-node disturbance response, slew rate, and settling time.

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
13. [Lower-Return / Tail-Node Disturbance Response](#13-lower-return--tail-node-disturbance-response)
14. [Slew-Rate Analysis](#14-slew-rate-analysis)
15. [Settling-Time Analysis](#15-settling-time-analysis)
16. [Consolidated Performance Summary](#16-consolidated-performance-summary)
17. [Screenshot and Evidence Index](#17-screenshot-and-evidence-index)
18. [Suggested Repository Structure](#18-suggested-repository-structure)
19. [Limitations and Future Scope](#19-limitations-and-future-scope)
20. [Conclusion](#20-conclusion)
21. [Author](#21-author)

---

## 1. Project Overview

This repository presents the design, simulation, and performance characterization of a **Five-Transistor CMOS Operational Transconductance Amplifier (5T CMOS OTA)** using **LTspice 26.1.1**.

The circuit uses an NMOS differential input pair, an NMOS tail-current transistor, and a PMOS current-mirror active load. The project examines how transistor dimensions, bias conditions, small-signal parameters, and load capacitance influence the amplifier's gain, frequency response, and large-signal behavior.

### 🔬 Main Areas of Investigation

- CMOS differential-pair operation and current steering
- PMOS current-mirror active load
- DC operating-point analysis
- MOSFET operating-region and saturation checks
- Small-signal transconductance and output resistance
- Open-loop differential voltage gain
- Dominant-pole bandwidth and unity-gain frequency
- Transient response and voltage gain
- Common-Mode Rejection Ratio (CMRR)
- Positive supply disturbance response
- Lower-return / tail-node disturbance response
- Rising and falling slew rates
- 2% settling-time analysis

---

## 2. Circuit Architecture

The OTA consists of five MOSFETs.

| Transistor | Device type | Function |
|:---:|:---:|---|
| **M1** | NMOS | Non-inverting differential input transistor |
| **M2** | NMOS | Inverting differential input transistor |
| **M3** | NMOS | Tail-current transistor |
| **M4** | PMOS | Output-side active-load transistor |
| **M5** | PMOS | Diode-connected current-mirror reference transistor |

The differential input pair converts the input voltage difference into a change in branch currents. The PMOS current mirror acts as an active load and provides a single-ended output at `OUT`.

### 🖼️ Main Circuit Schematic

<p align="center">
  <img src="Screenshots/01_Main_5T_OTA_Schematic(1).webp" width="720" alt="Main five-transistor CMOS OTA schematic">
</p>

---

## 3. Design Specifications and Device Parameters

### 3.1 Supply and Bias Conditions

| Parameter | Value |
|:---|---:|
| Supply voltage, \(V_{DD}\) | \(1.8\text{ V}\) |
| Input common-mode voltage | \(0.9\text{ V}\) |
| Bias voltage, \(V_{BIAS}\) | \(0.6\text{ V}\) |
| Load capacitance, \(C_L\) | \(1\text{ pF}\) |
| Simulation temperature | \(27^\circ\text{C}\) |
| Simulator | LTspice 26.1.1 |

### 3.2 Transistor Dimensions

| MOSFET | Width, \(W\) | Length, \(L\) | Aspect ratio, \(W/L\) |
|:---:|---:|---:|---:|
| M1 | \(2.2\ \mu\text{m}\) | \(1\ \mu\text{m}\) | 2.2 |
| M2 | \(2.2\ \mu\text{m}\) | \(1\ \mu\text{m}\) | 2.2 |
| M3 | \(4.4\ \mu\text{m}\) | \(1\ \mu\text{m}\) | 4.4 |
| M4 | \(4.4\ \mu\text{m}\) | \(1\ \mu\text{m}\) | 4.4 |
| M5 | \(4.4\ \mu\text{m}\) | \(1\ \mu\text{m}\) | 4.4 |

### 3.3 MOSFET Model Parameters

**NMOS model**

```spice
.model NM NMOS (LEVEL=1 VTO=0.45 KP=200u LAMBDA=0.05)
```

**PMOS model**

```spice
.model PM PMOS (LEVEL=1 VTO=-0.45 KP=100u LAMBDA=0.05)
```

<p align="center">
  <img src="Screenshots/02_MOSFET_Model_Parameters.webp" width="680" alt="NMOS and PMOS model parameters">
</p>

> **Model note:** These are simplified Level-1 MOSFET models used for circuit-level simulation. They are not foundry-specific BSIM models and do not represent a particular fabrication process.

---

## 4. Simulation Methodology

The OTA was evaluated through the following simulation stages.

| Analysis | Purpose |
|---|---|
| **DC operating point** | Determine steady-state node voltages and transistor currents |
| **AC analysis** | Determine open-loop gain, phase, bandwidth, and UGF |
| **Transient analysis** | Verify differential amplification in the time domain |
| **CMRR analysis** | Evaluate common-mode signal rejection |
| **Positive supply disturbance** | Measure output response to an AC disturbance on \(V_{DD}\) |
| **Tail-node disturbance** | Measure output response to AC excitation at the lower-return / tail node |
| **Slew-rate analysis** | Determine large-signal rising and falling output transition rates |
| **Settling-time analysis** | Measure the time to enter the 2% settling band |

### 4.1 Important LTspice Directives

```spice
* DC operating point
.op

* AC analysis
.ac dec 100 1 100Meg

* Small-signal transient analysis
.tran 0 10m 0 2u

* Slew-rate analysis
.tran 0 100u 0 1n

* Settling-time analysis
.tran 0 100u 0 1n
```

### 4.2 Setup Evidence

<p align="center">
  <img src="Screenshots/03_DC_Operating_Point_Setup.webp" width="650" alt="DC operating-point simulation setup">
</p>

<p align="center">
  <img src="Screenshots/04_AC_Analysis_Setup.webp" width="650" alt="AC analysis simulation setup">
</p>

---

## 5. Theoretical and Mathematical Background

### 5.1 MOSFET Overdrive Voltage

For an NMOS device,

$$
V_{OV,n}=V_{GS}-V_{TH,n}
$$

For a PMOS device, using positive voltage magnitudes,

$$
V_{OV,p}=V_{SG}-|V_{TH,p}|
$$

### 5.2 MOSFET Operating Regions

For an NMOS device:

- **Cutoff:** \(V_{GS}<V_{TH}\)
- **Triode:** \(V_{GS}>V_{TH}\) and \(V_{DS}<V_{OV,n}\)
- **Saturation:** \(V_{GS}>V_{TH}\) and \(V_{DS}\geq V_{OV,n}\)

For a PMOS device, the corresponding saturation condition is

$$
V_{SG}>|V_{TH,p}|,\qquad V_{SD}\geq V_{OV,p}
$$

### 5.3 Level-1 MOSFET Drain Current

For an NMOS transistor operating in saturation, the Level-1 long-channel approximation is

$$
I_D\approx\frac{1}{2}K_P\frac{W}{L}V_{OV,n}^{2}(1+\lambda V_{DS})
$$

For PMOS calculations, use the corresponding voltage and current magnitudes consistently.

### 5.4 Small-Signal Transconductance

The transconductance is the incremental change in drain current with gate-source voltage:

$$
g_m=\frac{\partial I_D}{\partial V_{GS}}
$$

Under the square-law saturation approximation,

$$
\boxed{g_m\approx\frac{2I_D}{V_{OV}}}
$$

### 5.5 Output Resistance with Channel-Length Modulation

For the Level-1 current expression above, the small-signal output resistance is approximately

$$
r_o\approx\frac{1+\lambda V_{DS}}{\lambda I_D}
$$

For PMOS devices, use \(V_{SD}\) and \(|I_D|\):

$$
r_{o,p}\approx\frac{1+\lambda V_{SD}}{\lambda |I_D|}
$$

### 5.6 Differential Voltage Gain

For the simplified single-ended common-source stage with a current-mirror active load,

$$
\boxed{A_v\approx g_{m1}(r_{o2}\parallel r_{o4})}
$$

The voltage gain in decibels is

$$
A_v(\text{dB})=20\log_{10}|A_v|
$$

### 5.7 Dominant-Pole Bandwidth

For an output-dominant pole,

$$
\boxed{f_p\approx\frac{1}{2\pi R_{out}C_L}}
$$

### 5.8 Gain-Bandwidth Product and Unity-Gain Frequency

For a single-dominant-pole approximation,

$$
GBW\approx A_{v0}f_p
$$

where \(A_{v0}\) is the low-frequency voltage gain in V/V. The unity-gain frequency is approximately

$$
f_u\approx A_{v0}f_p
$$

### 5.9 Common-Mode Rejection Ratio

$$
CMRR=\left|\frac{A_d}{A_{cm}}\right|
$$

In decibels,

$$
\boxed{CMRR(\text{dB})=A_d(\text{dB})-A_{cm}(\text{dB})}
$$

### 5.10 Supply-Disturbance Rejection

Define the supply-to-output transfer magnitude as

$$
A_{supply}=\left|\frac{V_{out}}{V_{supply}}\right|
$$

A gain-referenced supply-rejection metric is

$$
\boxed{PSRR(\text{dB})=20\log_{10}\left|\frac{A_d}{A_{supply}}\right|}
$$

The measured supply-to-output transfer and the gain-referenced rejection value are reported separately.

### 5.11 Slew Rate

The measured slew rate is the magnitude of the output-voltage slope:

$$
\boxed{SR=\left|\frac{dV_{out}}{dt}\right|}
$$

For a current-limited capacitive output, a first-order estimate is

$$
SR_{theoretical}\approx\frac{I_{SS}}{C_L}
$$

### 5.12 Settling Time

For a first-order response, the time required to enter a 2% error band is

$$
\boxed{T_{s,2\%}\approx-\tau\ln(0.02)\approx3.912\tau}
$$

where

$$
\tau=R_{out}C_L
$$

---

## 6. DC Operating-Point Results

The DC operating-point simulation provides the steady-state node voltages and device currents.

### 6.1 Node Voltages

| Node | Voltage |
|---|---:|
| `V(inn)` | \(0.900000\text{ V}\) |
| `V(inp)` | \(0.900000\text{ V}\) |
| `V(n001)` | \(1.20108\text{ V}\) |
| `V(n002)` | \(0.302157\text{ V}\) |
| `V(out)` | \(1.20108\text{ V}\) |
| `V(vbias)` | \(0.600000\text{ V}\) |
| `V(vdd)` | \(1.800000\text{ V}\) |

### 6.2 Supply and Capacitor Currents

| Component | Current |
|---|---:|
| \(I(C1)\) | \(1.20108\times10^{-24}\text{ A}\) |
| \(I(V1)\) | \(-10.0496\ \mu\text{A}\) |
| \(I(V2)\) | \(0\text{ A}\) |
| \(I(V3)\) | \(0\text{ A}\) |
| \(I(V4)\) | \(0\text{ A}\) |

The magnitude of the supply current is

$$
I_{DD}=|I(V1)|=10.0496\ \mu\text{A}
$$

### 6.3 MOSFET Drain Currents

| Transistor | Drain current |
|:---:|---:|
| M1 | \(+5.02479\ \mu\text{A}\) |
| M2 | \(+5.02479\ \mu\text{A}\) |
| M3 | \(+10.0496\ \mu\text{A}\) |
| M4 | \(-5.0248\ \mu\text{A}\) |
| M5 | \(-5.0248\ \mu\text{A}\) |

### 6.4 Gate and Bulk Currents

The simulated gate currents are zero at the displayed precision.

| Transistor | Bulk current, \(I_B\) | Gate current, \(I_G\) |
|:---:|---:|---:|
| M1 | \(-9.08927\times10^{-13}\text{ A}\) | \(0\text{ A}\) |
| M2 | \(-9.08927\times10^{-13}\text{ A}\) | \(0\text{ A}\) |
| M3 | \(-3.12157\times10^{-13}\text{ A}\) | \(0\text{ A}\) |
| M4 | \(+6.08916\times10^{-13}\text{ A}\) | \(-0\text{ A}\) (display) |
| M5 | \(+6.08916\times10^{-13}\text{ A}\) | \(-0\text{ A}\) (display) |

### 6.5 MOSFET Source Currents

| Transistor | Source current |
|:---:|---:|
| M1 | \(-5.02479\ \mu\text{A}\) |
| M2 | \(-5.02479\ \mu\text{A}\) |
| M3 | \(-10.0496\ \mu\text{A}\) |
| M4 | \(+5.0248\ \mu\text{A}\) |
| M5 | \(+5.0248\ \mu\text{A}\) |

### 6.6 Tail Current and DC Power

The tail current is set by M3:

$$
I_{SS}=I_{D3}=10.0496\ \mu\text{A}
$$

The DC power drawn from the 1.8 V supply is

$$
P_{DC}=V_{DD}I_{DD}
$$

$$
P_{DC}=1.8\times10.0496\ \mu\text{A}
$$

$$
\boxed{P_{DC}=18.08928\ \mu\text{W}}
$$

### 6.7 DC Operating-Point Evidence

<p align="center">
  <img src="Screenshots/14_DC_OP_Schematic(1).webp" width="650" alt="DC operating-point schematic">
</p>

[Open the DC operating-point log](Screenshots/15_DC_Operating_Point_Log.pdf)

---

## 7. Analytical MOSFET Saturation Verification

The following checks use the recorded DC node voltages and the transistor connections in the schematic. These are **analytical region checks**, not exported LTspice operating-region flags.

### 7.1 M1 and M2 — NMOS Differential Pair

For M1 and M2, the gate voltage is 0.9 V, the common source voltage is 0.302157 V, and the drain voltage is 1.20108 V.

$$
V_{GS}=0.9-0.302157=0.597843\text{ V}
$$

$$
V_{OV,n}=0.597843-0.45=0.147843\text{ V}
$$

$$
V_{DS}=1.20108-0.302157=0.898923\text{ V}
$$

| Parameter | M1 | M2 |
|---|---:|---:|
| \(V_{GS}\) | 0.597843 V | 0.597843 V |
| \(V_{OV,n}\) | 0.147843 V | 0.147843 V |
| \(V_{DS}\) | 0.898923 V | 0.898923 V |
| Saturation margin, \(V_{DS}-V_{OV,n}\) | 0.751080 V | 0.751080 V |
| Analytical region check | Saturation | Saturation |

### 7.2 M3 — NMOS Tail Device

$$
V_{GS}=0.6\text{ V}
$$

$$
V_{OV,n}=0.6-0.45=0.15\text{ V}
$$

$$
V_{DS}=0.302157\text{ V}
$$

| Parameter | M3 |
|---|---:|
| \(V_{GS}\) | 0.600000 V |
| \(V_{OV,n}\) | 0.150000 V |
| \(V_{DS}\) | 0.302157 V |
| Saturation margin, \(V_{DS}-V_{OV,n}\) | 0.152157 V |
| Analytical region check | Saturation |

### 7.3 M4 and M5 — PMOS Current Mirror

The PMOS source voltage is 1.8 V and the common gate voltage is 1.20108 V.

$$
V_{SG}=1.8-1.20108=0.59892\text{ V}
$$

$$
V_{OV,p}=0.59892-0.45=0.14892\text{ V}
$$

$$
V_{SD}=1.8-1.20108=0.59892\text{ V}
$$

| Parameter | M4 | M5 |
|---|---:|---:|
| \(V_{SG}\) | 0.598920 V | 0.598920 V |
| \(V_{OV,p}\) | 0.148920 V | 0.148920 V |
| \(V_{SD}\) | 0.598920 V | 0.598920 V |
| Saturation margin, \(V_{SD}-V_{OV,p}\) | 0.450000 V | 0.450000 V |
| Analytical region check | Saturation | Saturation |

> **Verification note:** All five devices satisfy the corresponding Level-1 saturation-voltage inequalities using the recorded operating-point node voltages. This does not replace a direct check of the simulator's device-region operating-point parameters.

---

## 8. Small-Signal Calculation

This section estimates the OTA's small-signal parameters from the recorded DC operating point. These calculations use the Level-1 model and are compared with the AC simulation.

### 8.1 Transconductance of M1

Using

$$
g_{m1}\approx\frac{2I_{D1}}{V_{OV1}}
$$

and the recorded values

$$
I_{D1}=5.02479\ \mu\text{A},\qquad V_{OV1}=0.147843\text{ V},
$$

$$
g_{m1}=\frac{2(5.02479\times10^{-6})}{0.147843}
$$

$$
\boxed{g_{m1}\approx67.9747\ \mu\text{S}}
$$

### 8.2 Output Resistance of M2

For M2, \(V_{DS2}=0.898923\text{ V}\), \(I_{D2}=5.02479\ \mu\text{A}\), and \(\lambda=0.05\ \text{V}^{-1}\).

$$
r_{o2}\approx\frac{1+\lambda V_{DS2}}{\lambda I_{D2}}
$$

$$
r_{o2}\approx\frac{1+0.05(0.898923)}{0.05(5.02479\times10^{-6})}
$$

$$
\boxed{r_{o2}\approx4.15916\ \text{M}\Omega}
$$

### 8.3 Output Resistance of M4

For M4, use the PMOS magnitudes \(V_{SD4}=0.59892\text{ V}\) and \(|I_{D4}|=5.0248\ \mu\text{A}\).

$$
r_{o4}\approx\frac{1+\lambda V_{SD4}}{\lambda |I_{D4}|}
$$

$$
r_{o4}\approx\frac{1+0.05(0.59892)}{0.05(5.0248\times10^{-6})}
$$

$$
\boxed{r_{o4}\approx4.09946\ \text{M}\Omega}
$$

### 8.4 Effective Output Resistance

$$
R_{out}\approx r_{o2}\parallel r_{o4}
$$

$$
R_{out}\approx4.15916\ \text{M}\Omega\parallel4.09946\ \text{M}\Omega
$$

$$
\boxed{R_{out}\approx2.06455\ \text{M}\Omega}
$$

### 8.5 Analytical Open-Loop Gain

$$
A_v\approx g_{m1}R_{out}
$$

$$
A_v\approx67.9747\ \mu\text{S}\times2.06455\ \text{M}\Omega
$$

$$
\boxed{A_{v,analytic}\approx140.34\ \text{V/V}}
$$

In decibels,

$$
A_{v,analytic}(\text{dB})=20\log_{10}(140.34)
$$

$$
\boxed{A_{v,analytic}\approx42.9434\text{ dB}}
$$

The AC simulation gives approximately 140.1 V/V (42.927693 dB). The first-order analytical estimate is therefore close to the simulated low-frequency gain; small differences are expected from the simplified small-signal approximation and simulator model details.

### 8.6 Dominant-Pole Estimate

Using \(C_L=1\text{ pF}\),

$$
f_p\approx\frac{1}{2\pi R_{out}C_L}
$$

$$
f_p\approx\frac{1}{2\pi(2.06455\times10^6)(1\times10^{-12})}
$$

$$
\boxed{f_p\approx77.09\text{ kHz}}
$$

The estimated gain-bandwidth product is

$$
GBW\approx A_{v,analytic}f_p
$$

$$
GBW\approx140.34\times77.09\text{ kHz}
$$

$$
\boxed{GBW\approx10.82\text{ MHz}}
$$

This estimate is close to the simulated unity-gain frequency of approximately 10.78 MHz.

---

## 9. AC Analysis Results

### 9.1 Differential AC Input Configuration

| Input source | AC magnitude | Phase |
|:---:|---:|---:|
| V2 | 0.5 V | \(0^\circ\) |
| V3 | 0.5 V | \(180^\circ\) |
| Differential input magnitude | 1 V | — |

### 9.2 Low-Frequency Gain — 1 Hz

The measured low-frequency gain is

$$
A_v=42.927693\text{ dB}
$$

Converting to linear voltage gain:

$$
A_v=10^{42.927693/20}
$$

$$
\boxed{A_v\approx140.1\text{ V/V}}
$$

The recorded cursor values are:

| Measurement | Value |
|---|---:|
| Frequency | 1 Hz |
| Magnitude | 42.927693 dB |
| Phase | \(-744.54813\ \mu^\circ\) (approximately \(-0.00074454813^\circ\)) |
| Group delay | 2.0681892 µs |

### 9.3 \(-3\text{ dB}\) Bandwidth

The target magnitude is

$$
A_{3\text{dB}}=42.927693-3=39.927693\text{ dB}
$$

**Numbered Screenshot 07 cursor:**

| Measurement | Value |
|---|---:|
| Cursor frequency | 77.006749 kHz |
| Magnitude | 39.914142 dB |
| Phase | \(-45.019722^\circ\) |
| Group delay | 1.0334061 µs |

The recorded cursor magnitude is 0.013551 dB below the calculated target. The cursor frequency is retained as measured, rather than being presented as an exact mathematical crossing.

### 9.4 Unity-Gain Frequency

**Numbered Screenshot 08 cursor:**

| Measurement | Value |
|---|---:|
| Cursor frequency | 10.777135 MHz |
| Magnitude | 2.0020268 mdB |
| Phase | \(-89.590868^\circ\) |
| Group delay | 105.47908 ps |

The measured UGF is approximately 10.78 MHz. The corresponding preliminary phase-margin estimate is

$$
PM\approx180^\circ-89.590868^\circ
$$

$$
\boxed{PM\approx90.409132^\circ}
$$

This is an open-loop phase-based estimate, not a separate closed-loop stability test.

### 9.5 AC Analysis Figures

<p align="center">
  <img src="Screenshots/05_AC_Open_Loop_Gain_Bode_Plot.webp" width="720" alt="Open-loop gain and phase Bode plot">
</p>

<p align="center">
  <img src="Screenshots/06_AC_Low_Frequency_Gain.webp" width="720" alt="Low-frequency gain cursor at 1 Hz">
</p>

<p align="center">
  <img src="Screenshots/07_AC_3dB_Bandwidth.webp" width="720" alt="Near minus 3 dB bandwidth cursor">
</p>

<p align="center">
  <img src="Screenshots/08_AC_UGF_Cursor.webp" width="720" alt="Unity-gain frequency cursor">
</p>

---

## 10. Transient Analysis

### 10.1 Input Configuration

Two 1 kHz sinusoidal sources are applied with a 180° phase difference:

```spice
V2: SINE(0.9 0.5m 1k 0 0 0)
V3: SINE(0.9 0.5m 1k 0 0 180)
```

Each source has a 0.5 mV peak amplitude. The resulting differential input is approximately 1 mV peak, or approximately 2 mV peak-to-peak.

### 10.2 Output Cursor Measurements

| Measurement | Cursor 1 | Cursor 2 |
|---|---:|---:|
| Horizontal position | 5.2571927 ms | 4.7428073 ms |
| Output voltage | 1.3413021 V | 1.061477 V |

LTspice difference field (Cursor 2 minus Cursor 1):

| Measurement | Value |
|---|---:|
| Horizontal difference | \(-514.38535\ \mu\text{s}\) |
| Vertical difference | \(-279.82511\text{ mV}\) |
| Frequency displayed by LTspice | 1.9440678 kHz |
| Slope displayed by LTspice | 543.999 |

The magnitude of the output peak-to-peak voltage is

$$
V_{out(pp)}=279.82511\text{ mV}
$$

### 10.3 Differential Input Cursor Measurements

| Measurement | Cursor 1 | Cursor 2 |
|---|---:|---:|
| Horizontal position | 5.7541412 ms | 6.2598082 ms |
| Differential input | \(-999.64145\ \mu\text{V}\) | \(+998.09683\ \mu\text{V}\) |

LTspice difference field:

| Measurement | Value |
|---|---:|
| Horizontal difference | 505.66696 µs |
| Vertical difference | 1.9977383 mV |
| Frequency displayed by LTspice | 1.9775862 kHz |
| Slope displayed by LTspice | 3.9507 |

The cursor interval is approximately half a cycle because the selected points are opposite-polarity peaks. Therefore, the reciprocal displayed by the cursor tool should not be confused with the input signal's fundamental frequency.

### 10.4 Transient Voltage Gain Calculation

$$
A_v=\frac{V_{out(pp)}}{V_{in(pp)}}
$$

$$
A_v=\frac{279.82511\text{ mV}}{1.9977383\text{ mV}}
$$

$$
\boxed{A_v=140.070954\text{ V/V}}
$$

Converting to decibels:

$$
A_v(\text{dB})=20\log_{10}(140.070954)
$$

$$
\boxed{A_v\approx42.926962\text{ dB}}
$$

### 10.5 Transient Evidence

<p align="center">
  <img src="Screenshots/09_Output_Transient.png" width="720" alt="Output transient waveform">
</p>

<p align="center">
  <img src="Screenshots/10_Input_Output_Transient(1).webp" width="720" alt="Output and differential input transient waveforms">
</p>

<p align="center">
  <img src="Screenshots/11_Output_Peak_to_Peak_Measurement(1).webp" width="720" alt="Output peak-to-peak cursor measurement">
</p>

<p align="center">
  <img src="Screenshots/12_Input_Differential_Measurement(1).webp" width="720" alt="Differential input cursor measurement">
</p>

---

## 11. Common-Mode Rejection Ratio

For the common-mode test, both input sources receive equal AC signals with the same phase:

$$
V_2=V_3=1\text{ V}\angle0^\circ
$$

The common-mode input magnitude is therefore 1 V.

Measured at 1 Hz:

| Parameter | Value |
|---|---:|
| Differential gain, \(A_d\) | 42.927693 dB |
| Common-mode gain, \(A_{cm}\) | -48.80621 dB |
| Common-mode phase | 179.99926° |
| Common-mode group delay | 2.0681893 µs |

The CMRR is

$$
CMRR=A_d-A_{cm}
$$

$$
CMRR=42.927693-(-48.80621)
$$

$$
\boxed{CMRR=91.733903\text{ dB}}
$$

### CMRR Evidence

<p align="center">
  <img src="Screenshots/17_CMRR_Setup_Schematic(1).webp" width="650" alt="CMRR simulation setup">
</p>

<p align="center">
  <img src="Screenshots/18_Common_Mode_Gain_Cursor(1).webp" width="720" alt="Common-mode gain cursor at 1 Hz">
</p>

<p align="center">
  <img src="Screenshots/19_CMRR_Full_Bode_Plot(1).webp" width="720" alt="CMRR common-mode Bode plot">
</p>

---

## 12. Positive Supply Disturbance Response

The positive supply source is excited with a 1 V AC disturbance while the input and bias AC magnitudes are set to zero.

### 12.1 Measured Supply-to-Output Transfer

At 1 Hz, the recorded output transfer is

| Measurement | Value |
|---|---:|
| Magnitude | \(-111.46998\ \mu\text{dB}\) |
| Magnitude in dB | -0.00011146998 dB |
| Phase | \(-744.54813\ \mu^\circ\) |
| Group delay | 2.0681892 µs |

The linear magnitude corresponding to the measured supply transfer is approximately

$$
A_{supply+}=10^{-0.00011146998/20}\approx0.999987\text{ V/V}
$$

### 12.2 Gain-Referenced PSRR+

Using the differential gain from the AC analysis,

$$
PSRR^+=20\log_{10}\left(\frac{A_d}{A_{supply+}}\right)
$$

Equivalently, using decibel values,

$$
PSRR^+=42.927693-(-0.00011146998)
$$

$$
\boxed{PSRR^+\approx42.92780447\text{ dB}}
$$

The raw supply-to-output transfer and the gain-referenced rejection value are distinct quantities and are reported separately.

### Positive Supply Disturbance Evidence

<p align="center">
  <img src="Screenshots/20_PSRR_Plus_Setup(1).webp" width="650" alt="Positive supply disturbance setup">
</p>

<p align="center">
  <img src="Screenshots/21_PSRR_Plus_Bode_Plot(1).webp" width="720" alt="Positive supply disturbance Bode plot">
</p>

<p align="center">
  <img src="Screenshots/22_PSRR_Plus_Low_Frequency(1).webp" width="720" alt="Earlier positive supply low-frequency cursor">
</p>

### Revised Positive Supply Disturbance Evidence

<p align="center">
  <img src="Screenshots/42_PSRR_Plus_Schematic_Setup.png" width="650" alt="Revised positive supply disturbance setup">
</p>

<p align="center">
  <img src="Screenshots/43_PSRR_Plus_Bode_Plot.webp" width="720" alt="Revised positive supply disturbance Bode plot">
</p>

<p align="center">
  <img src="Screenshots/44_PSRR_Plus_Low_Frequency_Cursor.webp" width="720" alt="Revised positive supply 1 Hz cursor">
</p>

---

## 13. Lower-Return / Tail-Node Disturbance Response

The revised test injects a 1 V AC disturbance at the lower-return / tail-side source node shown in the schematic. This is reported as a **tail-node disturbance response**, not as a fully validated conventional negative-rail PSRR measurement.

### 13.1 Earlier Recorded Run

The earlier 1 Hz cursor record is retained for traceability:

| Measurement | Value |
|---|---:|
| Magnitude | \(-93.911686\text{ mdB}\) |
| Magnitude in dB | -0.093911686 dB |
| Phase | \(-744.54813\ \mu^\circ\) |
| Group delay | 2.0681892 µs |

The earlier tail-node disturbance cutoff cursor was:

| Measurement | Value |
|---|---:|
| Cursor frequency | 77.006749 kHz |
| Magnitude | -3.1074629 dB |
| Phase | -45.019722° |
| Group delay | 1.0334061 µs |

### 13.2 Revised Tail-Node Disturbance Run

The revised setup uses the lower-return / tail-side AC source shown in the numbered schematic.

At 1 Hz:

| Measurement | Value |
|---|---:|
| Tail-node-to-output magnitude | -48.775541 dB |
| Phase | \(-744.54813\ \mu^\circ\) |
| Group delay | 2.0681892 µs |

Using the differential gain as a reference gives

$$
A_d-A_{tail}=42.927693-(-48.775541)
$$

$$
\boxed{A_d-A_{tail}=91.703234\text{ dB}}
$$

This value is a **gain-referenced tail-node rejection metric** for the stated test configuration. It must not be described as a conventional negative-rail PSRR unless a distinct negative supply rail and its injection/reference convention are defined and simulated.

### Tail-Node Disturbance Evidence

<p align="center">
  <img src="Screenshots/23_PSRR_Minus_Setup(1).webp" width="650" alt="Earlier tail-node disturbance setup">
</p>

<p align="center">
  <img src="Screenshots/24_PSRR_Minus_Bode_Plot.png" width="720" alt="Earlier lower-rail or tail-node Bode plot">
</p>

<p align="center">
  <img src="Screenshots/25_PSRR_Minus_1Hz_Cursor(1).webp" width="720" alt="Earlier tail-node disturbance cursor">
</p>

<p align="center">
  <img src="Screenshots/26_Tail_Source_Disturbance_Bode(1).webp" width="720" alt="Tail-source disturbance Bode plot">
</p>

<p align="center">
  <img src="Screenshots/27_Tail_Source_Disturbance_Cutoff(1).webp" width="720" alt="Tail-source disturbance cutoff cursor">
</p>

### Revised Tail-Node Disturbance Evidence

<p align="center">
  <img src="Screenshots/39_PSRR_Minus_Schematic_Setup.png" width="650" alt="Revised lower-return tail-node disturbance setup">
</p>

<p align="center">
  <img src="Screenshots/40_PSRR_Minus_Bode_Plot.webp" width="720" alt="Revised tail-node disturbance Bode plot">
</p>

<p align="center">
  <img src="Screenshots/41_PSRR_Minus_Low_Frequency_Cursor.webp" width="720" alt="Revised tail-node disturbance 1 Hz cursor">
</p>

---

## 14. Slew-Rate Analysis

### 14.1 Input Pulse Configuration

The two input sources are driven by complementary pulse signals:

```spice
V2: PULSE(0.9 1.1 10u 10n 10n 40u 80u)
V3: PULSE(0.9 0.7 10u 10n 10n 40u 80u)
```

The differential input step is

$$
V_{id,step}=1.1-0.7=0.4\text{ V}
$$

The transient command is

```spice
.tran 0 100u 0 1n
```

### 14.2 Rising Slew Rate

The recorded cursor values are

$$
\Delta V_{out}=316.28455\text{ mV}
$$

$$
\Delta t=31.788441\text{ ns}
$$

Therefore,

$$
SR_{rise}=\frac{316.28455\times10^{-3}\text{ V}}{31.788441\times10^{-9}\text{ s}}
$$

$$
\boxed{SR_{rise}=9.94967\times10^6\text{ V/s}=9.94967\text{ V}/\mu\text{s}}
$$

### 14.3 Falling Slew Rate

The recorded cursor values are

$$
\Delta V_{out}=-336.20166\text{ mV}
$$

$$
\Delta t=33.23185\text{ ns}
$$

Therefore,

$$
SR_{fall}=\frac{-336.20166\times10^{-3}\text{ V}}{33.23185\times10^{-9}\text{ s}}
$$

$$
\boxed{SR_{fall}=-1.01169\times10^7\text{ V/s}}
$$

The magnitude is

$$
\boxed{|SR_{fall}|=10.1169\text{ V}/\mu\text{s}}
$$

### 14.4 Theoretical Current-Limited Estimate

Using the DC tail current and the 1 pF load capacitance,

$$
SR_{theoretical}\approx\frac{I_{SS}}{C_L}
$$

$$
SR_{theoretical}\approx\frac{10.0496\ \mu\text{A}}{1\text{ pF}}
$$

$$
\boxed{SR_{theoretical}\approx10.0496\text{ V}/\mu\text{s}}
$$

The theoretical current-limited estimate is close to the measured rising and falling slew-rate magnitudes. The measured values are retained as the simulation results.

### Slew-Rate Evidence

<p align="center">
  <img src="Screenshots/28_Slew_Rate_Input_Setup.webp" width="650" alt="Slew-rate input pulse setup">
</p>

<p align="center">
  <img src="Screenshots/29_Slew_Rate_Output_Waveform.webp" width="720" alt="Slew-rate output waveform">
</p>

<p align="center">
  <img src="Screenshots/30_Rising_Edge_Zoom.png" width="720" alt="Zoomed rising output edge">
</p>

<p align="center">
  <img src="Screenshots/31_Rising_Slew_Rate_Cursor.webp" width="720" alt="Rising slew-rate cursor measurement">
</p>

<p align="center">
  <img src="Screenshots/32_Falling_Recovery_Cursor.webp" width="720" alt="Falling recovery cursor measurement">
</p>

<p align="center">
  <img src="Screenshots/33_Falling_Slew_Rate_Output.webp" width="720" alt="Falling slew-rate output waveform">
</p>

<p align="center">
  <img src="Screenshots/34_Falling_Slew_Rate_Cursor.webp" width="720" alt="Falling slew-rate cursor measurement">
</p>

---

## 15. Settling-Time Analysis

### 15.1 Input Step Configuration

The differential input step is approximately 1 mV.

```spice
V2: PULSE(0.9 0.9005 10u 10n 10n 500u 1m)
V3: PULSE(0.9 0.8995 10u 10n 10n 500u 1m)
```

The differential step is

$$
V_{id,step}=0.9005-0.8995=1\text{ mV}
$$

### 15.2 Recorded Settling-Time Cursor Values

| Parameter | Value |
|---|---:|
| Step start time | 10 µs |
| Settling cursor time | 18.16185 µs |
| Initial output | 1.201084 V |
| Output at cursor (2% band) | 1.338627 V |

The settling interval is calculated from the cursor positions:

$$
T_{s,2\%}=(18.1618497-10.0000000)\ \mu\text{s}
$$

$$
\boxed{T_{s,2\%}=8.1618497\ \mu\text{s}}
$$

### 15.3 First-Order Time-Constant Comparison

For a first-order response,

$$
T_{s,2\%}\approx3.912\tau
$$

The equivalent time constant inferred from the measured settling interval is

$$
\tau_{measured}=\frac{8.1618497\ \mu\text{s}}{3.912}
$$

$$
\boxed{\tau_{measured}\approx2.08636\ \mu\text{s}}
$$

From the small-signal output resistance estimate,

$$
\tau_{RC}=R_{out}C_L
$$

$$
\tau_{RC}=2.06455\text{ M}\Omega\times1\text{ pF}
$$

$$
\boxed{\tau_{RC}\approx2.06455\ \mu\text{s}}
$$

The corresponding first-order estimate is

$$
T_{s,2\%,estimate}\approx3.912(2.06455\ \mu\text{s})
$$

$$
\boxed{T_{s,2\%,estimate}\approx8.07651\ \mu\text{s}}
$$

The analytical first-order estimate is close to the cursor-measured settling interval. The cursor-based value of 8.1618497 µs is retained as the reported transient result; differences can arise from the complete circuit response and the selected settling-band crossing.

### Settling-Time Evidence

<p align="center">
  <img src="Screenshots/35_Settling_Time_Input_Setup.webp" width="650" alt="Settling-time input step setup">
</p>

<p align="center">
  <img src="Screenshots/36_Settling_Time_Output_Waveform.webp" width="720" alt="Settling-time output waveform">
</p>

<p align="center">
  <img src="Screenshots/37_Settling_Time_Zoom.webp" width="720" alt="Zoomed settling-time waveform">
</p>

<p align="center">
  <img src="Screenshots/38_Settling_Time_2Percent_Cursor.webp" width="720" alt="Two percent settling-time cursor measurement">
</p>

---

## 16. Consolidated Performance Summary

| Parameter | Simulated / calculated result |
|---|---:|
| Supply voltage | 1.8 V |
| Tail current magnitude | 10.0496 µA |
| DC power consumption | 18.08928 µW |
| Low-frequency differential gain | 42.927693 dB |
| Linear differential gain | Approximately 140.1 V/V |
| Analytical small-signal gain estimate | Approximately 140.34 V/V |
| \(-3\text{ dB}\) bandwidth cursor | 77.006749 kHz |
| Unity-gain frequency cursor | 10.777135 MHz |
| Analytical GBW estimate | Approximately 10.82 MHz |
| Preliminary phase-margin estimate | Approximately 90.409132° |
| CMRR | 91.733903 dB |
| Gain-referenced PSRR+ | 42.92780447 dB |
| Revised gain-referenced tail-node rejection | 91.703234 dB |
| Rising slew rate | +9.94967 V/µs |
| Falling slew-rate magnitude | 10.1169 V/µs |
| 2% settling time | 8.1618497 µs |

> **Interpretation:** AC gain, bandwidth, UGF, CMRR, transient gain, slew rate, and settling time are simulation-derived results. Small-signal gain, output resistance, dominant-pole frequency, GBW, theoretical slew rate, and first-order settling estimates are analytical calculations based on the stated Level-1 model and measured operating point. The revised tail-node rejection is not labelled as conventional negative-rail PSRR.

---

## 17. Screenshot and Evidence Index

The following evidence files are referenced under the `Screenshots/` directory. Keep the filenames and file extensions exactly as shown so the GitHub image links resolve correctly.

| No. | Evidence file | Description |
|---:|---|---|
| 01 | `01_Main_5T_OTA_Schematic(1).webp` | Main 5T CMOS OTA schematic |
| 02 | `02_MOSFET_Model_Parameters.webp` | NMOS and PMOS model definitions |
| 03 | `03_DC_Operating_Point_Setup.webp` | DC operating-point setup |
| 04 | `04_AC_Analysis_Setup.webp` | AC analysis setup |
| 05 | `05_AC_Open_Loop_Gain_Bode_Plot.webp` | Open-loop gain and phase Bode plot |
| 06 | `06_AC_Low_Frequency_Gain.webp` | 1 Hz low-frequency gain cursor |
| 07 | `07_AC_3dB_Bandwidth.webp` | Near-3 dB bandwidth cursor |
| 08 | `08_AC_UGF_Cursor.webp` | Unity-gain frequency cursor |
| 09 | `09_Output_Transient.png` | Output transient waveform |
| 10 | `10_Input_Output_Transient(1).webp` | Input and output transient waveforms |
| 11 | `11_Output_Peak_to_Peak_Measurement(1).webp` | Output peak-to-peak cursor measurement |
| 12 | `12_Input_Differential_Measurement(1).webp` | Differential input cursor measurement |
| 13 | `13_Transient_Final_Schematic(1).webp` | Transient analysis schematic |
| 14 | `14_DC_OP_Schematic(1).webp` | DC operating-point schematic |
| 15 | `15_DC_Operating_Point_Log.pdf` | DC operating-point log |
| 16 | `16_DC_OP_Schematic(1).webp` | Additional DC operating-point schematic view |
| 17 | `17_CMRR_Setup_Schematic(1).webp` | CMRR setup schematic |
| 18 | `18_Common_Mode_Gain_Cursor(1).webp` | Common-mode gain cursor |
| 19 | `19_CMRR_Full_Bode_Plot(1).webp` | CMRR Bode plot |
| 20 | `20_PSRR_Plus_Setup(1).webp` | Earlier positive supply disturbance setup |
| 21 | `21_PSRR_Plus_Bode_Plot(1).webp` | Earlier positive supply Bode plot |
| 22 | `22_PSRR_Plus_Low_Frequency(1).webp` | Earlier positive supply low-frequency cursor |
| 23 | `23_PSRR_Minus_Setup(1).webp` | Earlier lower-return / tail-node setup |
| 24 | `24_PSRR_Minus_Bode_Plot.png` | Earlier lower-return / tail-node Bode plot |
| 25 | `25_PSRR_Minus_1Hz_Cursor(1).webp` | Earlier lower-return / tail-node 1 Hz cursor |
| 26 | `26_Tail_Source_Disturbance_Bode(1).webp` | Tail-source disturbance Bode plot |
| 27 | `27_Tail_Source_Disturbance_Cutoff(1).webp` | Tail-source disturbance cutoff cursor |
| 28 | `28_Slew_Rate_Input_Setup.webp` | Slew-rate input pulse setup |
| 29 | `29_Slew_Rate_Output_Waveform.webp` | Slew-rate output waveform |
| 30 | `30_Rising_Edge_Zoom.png` | Rising-edge zoom |
| 31 | `31_Rising_Slew_Rate_Cursor.webp` | Rising slew-rate cursor |
| 32 | `32_Falling_Recovery_Cursor.webp` | Falling recovery cursor |
| 33 | `33_Falling_Slew_Rate_Output.webp` | Falling slew-rate output waveform |
| 34 | `34_Falling_Slew_Rate_Cursor.webp` | Falling slew-rate cursor |
| 35 | `35_Settling_Time_Input_Setup.webp` | Settling-time input setup |
| 36 | `36_Settling_Time_Output_Waveform.webp` | Settling-time output waveform |
| 37 | `37_Settling_Time_Zoom.webp` | Settling-time zoom |
| 38 | `38_Settling_Time_2Percent_Cursor.webp` | 2% settling-time cursor |
| 39 | `39_PSRR_Minus_Schematic_Setup.png` | Revised lower-return / tail-node setup |
| 40 | `40_PSRR_Minus_Bode_Plot.webp` | Revised lower-return / tail-node Bode plot |
| 41 | `41_PSRR_Minus_Low_Frequency_Cursor.webp` | Revised lower-return / tail-node 1 Hz cursor |
| 42 | `42_PSRR_Plus_Schematic_Setup.png` | Revised positive supply disturbance setup |
| 43 | `43_PSRR_Plus_Bode_Plot.webp` | Revised positive supply Bode plot |
| 44 | `44_PSRR_Plus_Low_Frequency_Cursor.webp` | Revised positive supply 1 Hz cursor |

---

## 18. Suggested Repository Structure

The following is a suggested organization. Keep only the simulation files and screenshots that have actually been added to the repository.

```text
5T-CMOS-OTA-LTspice/
│
├── README.md
│
├── LTspice/
│   ├── 5T_OTA.asc
│   ├── 5T_OTA_DC_OP.asc
│   ├── 5T_OTA_AC.asc
│   ├── 5T_OTA_CMRR.asc
│   ├── 5T_OTA_PSRR_Plus.asc
│   ├── 5T_OTA_PSRR_Minus.asc
│   ├── 5T_OTA_Slew_Rate.asc
│   └── 5T_OTA_Settling_Time.asc
│
├── Screenshots/
│   ├── 01_Main_5T_OTA_Schematic(1).webp
│   ├── 02_MOSFET_Model_Parameters.webp
│   ├── 03_DC_Operating_Point_Setup.webp
│   ├── 04_AC_Analysis_Setup.webp
│   ├── 05_AC_Open_Loop_Gain_Bode_Plot.webp
│   ├── ...
│   └── 44_PSRR_Plus_Low_Frequency_Cursor.webp
│
├── Results/
│   ├── DC_Operating_Point/
│   ├── AC_Analysis/
│   ├── Transient_Analysis/
│   ├── CMRR/
│   ├── PSRR/
│   ├── Slew_Rate/
│   └── Settling_Time/
│
└── Documentation/
    └── Simulation_Notes.md
```

**File policy:** This repository structure is for LTspice simulation files, measurement evidence, and project notes. Do not add the separately prepared IEEE paper or presentation to this repository.

---

## 19. Limitations and Future Scope

The present work is a simulation-based study using simplified Level-1 MOSFET models. The results should be interpreted within the assumptions and limitations of those models.

Possible future extensions include:

- Replacing Level-1 models with foundry-specific BSIM models.
- Performing process, voltage, and temperature (PVT) corner analysis.
- Performing Monte Carlo mismatch analysis.
- Checking operating regions using LTspice device operating-point parameters.
- Evaluating input common-mode range and output swing.
- Repeating supply-rejection tests with clearly defined positive and negative supply rails and injection conventions.
- Investigating input-referred noise, offset, and closed-loop stability.
- Comparing analytical estimates against advanced compact-model simulations.

---

## 20. Conclusion

This project demonstrates the transistor-level design and simulation-based characterization of a five-transistor CMOS operational transconductance amplifier.

The simulated circuit exhibits approximately **42.93 dB** low-frequency differential gain, a unity-gain frequency near **10.78 MHz**, and a common-mode rejection ratio of approximately **91.73 dB**. The transient study gives a rising slew rate of approximately **9.95 V/µs** and a falling slew-rate magnitude of approximately **10.12 V/µs**. The measured 2% settling interval is approximately **8.16 µs**.

The analytical small-signal estimate predicts a gain of approximately **140.34 V/V**, an output resistance of approximately **2.065 MΩ**, and a dominant-pole frequency near **77.09 kHz**, consistent with the corresponding LTspice measurements.

The project provides practical insight into CMOS differential-pair operation, current-mirror active loading, small-signal modelling, frequency response, and large-signal performance.

---

## 21. Author

**Ankit Ghosh**  
Electronics and Telecommunication Engineering  
Indian Institute of Engineering Science and Technology (IIEST), Shibpur  
Email: **2024etb036.ankit@students.iiests.ac.in**

---

<p align="center">
  <sub>Academic simulation project · LTspice 26.1.1 · 5T CMOS OTA</sub>
</p>
