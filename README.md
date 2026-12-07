# Analytical Study of a Single-Phase Induction Motor (Ceiling Fan) & Finite Element Simulation in ANSYS Maxwell

[![Institution](https://img.shields.io/badge/Institution-FIEM%20(MAKAUT)-blue.svg)]()
[![Department](https://img.shields.io/badge/Department-Electrical%20Engineering-orange.svg)]()
[![Software](https://img.shields.io/badge/Simulation-ANSYS%20Maxwell%202D-red.svg)]()
[![Year](https://img.shields.io/badge/Year-2025-green.svg)]()

## 📌 Project Overview

This repository documents a comprehensive **theoretical, structural, and Finite Element Method (FEM) electromagnetic analysis** of a **Single-Phase Induction Motor (SPIM)** extracted from a vintage **Crompton Greaves (Year 2000 model)** ceiling fan. 

The study bridges classical electrical machine theory—specifically **Double Revolving Field (DRF) Theory** and split-phase torque generation—with practical reverse-engineering. By physically dismantling the fan motor, measuring exact geometric dimensions, and modeling the motor in **ANSYS Electronics Desktop (Maxwell 2D)**, this project validates theoretical electromagnetic behaviors against real-world transient and steady-state simulation metrics.

---

## 🎯 Objectives

1. **Theoretical Foundation:** Analyze the generation of Rotating Magnetic Fields (RMF) in 3-phase systems versus pulsating fields in single-phase systems using **Double Revolving Field Theory**.
2. **Physical Reverse-Engineering:** Dismantle a real-world capacitor-start, capacitor-run ceiling fan motor to inspect material aging, winding topologies, and exact geometric dimensions.
3. **2D FEM Modeling:** Reconstruct the exact stator, outer-runner squirrel-cage rotor, air gap, and winding excitations inside **ANSYS Maxwell 2D**.
4. **Performance Evaluation:** Analyze transient startup inrush currents, steady-state winding currents, phase displacement, electromagnetic torque, rotor speed, air-gap flux density, and magnetic saturation.

---

## 📖 Theoretical Framework

### 1. Why SPIMs Are Not Self-Starting
Unlike three-phase induction motors that produce a constant-magnitude rotating magnetic field ($\Phi_r = 1.5\Phi_m$) rotating at synchronous speed ($N_s = \frac{120f}{P}$), a single-phase stator winding excited by an AC supply produces a purely **pulsating magnetic field** along a fixed spatial axis.

### 2. Double Revolving Field (DRF) Theory
According to DRF theory, a stationary pulsating magnetic field of amplitude $\Phi_m$ can be resolved into two equal rotating magnetic fields of magnitude $\frac{\Phi_m}{2}$ revolving in opposite directions at synchronous speed:

$$\phi_\alpha = \frac{\phi_m}{2} \sin(\omega t - \alpha) + \frac{\phi_m}{2} \sin(\omega t + \alpha)$$

* **At Standstill ($s = 1$):** Forward torque ($T_f$) and backward torque ($T_b$) are equal in magnitude and opposite in direction, yielding **zero net starting torque** ($T_{\text{net}} = 0$).
* **Split-Phase Solution:** By introducing an **Auxiliary (Starting) Winding** displaced spatially by $90^\circ$ electrical from the **Main (Running) Winding** and connecting a permanent capacitor ($3.5\,\mu\text{F}$) in series, a temporal phase shift is created. This produces an elliptical/quasi-rotating magnetic field capable of generating starting torque and improving the running power factor.

---

## 🔧 Hardware Dismantling & Motor Specifications

The subject of this study is an all-metal, heavy-duty **Crompton Greaves Ceiling Fan (manufactured c. 2000)** featuring an **outer-runner squirrel-cage rotor** and an **inner slotted stator** configured for **18 poles** (9 North + 9 South poles).

### Table 1: Nameplate & Rated Specifications
| Parameter | Specification |
| :--- | :--- |
| **Manufacturer / Era** | Crompton Greaves (Year 2000 Model) |
| **Motor Topology** | Single-Phase Capacitor-Run Induction Motor (Outer-Runner) |
| **Rated Voltage** | $220\text{–}240\,\text{V}$ AC |
| **Supply Frequency ($f$)** | $50\,\text{Hz}$ |
| **Rated Power Output** | $90\,\text{W}$ |
| **Rated Speed** | $265\,\text{RPM}$ |
| **Fan Sweep** | $1200\,\text{mm}$ |
| **Run Capacitor** | $3.5\,\mu\text{F}$ |
| **Number of Poles ($P$)** | $18$ Poles ($9\text{ North} + 9\text{ South}$) |

---

### Table 2: Stator & Winding Parameters
The stator is constructed from oil-insulated, die-punched **silicon steel laminations** ($0.8\,\text{mm}$ thickness) to minimize eddy current and hysteresis losses.

| Parameter | Value / Dimension |
| :--- | :--- |
| **Stator Outer Diameter ($D_s$)** | $160\,\text{mm}$ |
| **Axle / Inner Diameter ($D_{si}$)** | $82\,\text{mm}$ |
| **Core Stack Length ($L$)** | $25\,\text{mm}$ |
| **Lamination Thickness** | $0.8\,\text{mm}$ |
| **Total Stator Slots** | $36$ Slots ($18\text{ Main} + 18\text{ Auxiliary}$ alternating) |
| **Stator Slot Skew Angle** | $20^\circ$ (to reduce cogging, crawling, and torque ripple) |
| **Slot Height** | $20\,\text{mm}$ |
| **Slot Width (Opening / Horizontal)** | $3.8\,\text{mm}$ |
| **Slot Width (Body / Vertical)** | $5.9\,\text{mm}$ |
| **Stator End Winding Extension** | $16\,\text{mm}$ on each side ($32\,\text{mm}$ total) |

#### Winding Configuration (Super-Enameled Copper)
* **Main Winding (Odd Slots):**
  * **Wire Gauge:** $38\text{ SWG}$
  * **Turns / Strands:** $280\text{ turns}$ ($1\text{ strand/turn}$, $280\text{ total strands}$)
* **Auxiliary Winding (Even Slots):**
  * **Wire Gauge:** $36\text{ SWG}$
  * **Turns / Strands:** $240\text{ effective turns}$ ($2\text{ strands/turn}$, $480\text{ total strands}$)

---

### Table 3: Rotor & End-Ring Parameters
The outer-runner rotor consists of a laminated soft-iron core with **die-cast aluminum bars** short-circuited at both ends by aluminum **end rings**.

| Parameter | Dimension ($\text{mm}$) |
| :--- | :--- |
| **Rotor Inner Diameter ($D$)** | $162\,\text{mm}$ (Air-gap $= 1\,\text{mm}$ radial) |
| **Rotor Outer Diameter ($D_o$)** | $168\,\text{mm}$ |
| **Rotor Bar Diameter** | $5.0\,\text{mm}$ |
| **Rotor Bar Slot Opening Width ($B_{ro}$)** | $0.8\,\text{mm}$ |
| **Rotor Bar Active Length** | $25.0\,\text{mm}$ |
| **End Ring Total Thickness** | $10.5\,\text{mm}$ |
| **End Ring Total Height** | $7.0\,\text{mm}$ |
| **End Ring Outside Step Thickness** | $5.0\,\text{mm}$ |
| **End Ring Outside Step Height** | $3.0\,\text{mm}$ |

---

## 💻 Finite Element Simulation (ANSYS Maxwell 2D)

### Simulation Workflow
1. **Geometry Modeling:** Constructed a 2D cross-sectional model in **ANSYS Electronics Desktop 2021 R2 (Maxwell 2D)** using exact physical measurements from the dismantled motor.
2. **Material Assignment:**
   * **Stator & Rotor Cores:** Laminated electrical steel (`M43_24G`)
   * **Stator Windings:** Copper (`copper`)
   * **Rotor Bars & End Rings:** Aluminum (`aluminum`)
   * **Air Gap & Surrounding Region:** Vacuum (`vacuum`)
3. **Excitation & Boundary Setup:** Configured a transient magnetic solver (`Transient, XY`) at $50\,\text{Hz}$ with external circuit coupling for the main winding, auxiliary winding, and end-connection impedances.
4. **Post-Processing:** Evaluated current waveforms, self-inductances, electromagnetic torque (Maxwell stress tensor), mechanical speed transient response, magnetic vector potential ($A$), and magnetic flux density ($B$).

---

## 📊 Key Simulation Results

| Metric | Simulated Result | Remarks / Validation |
| :--- | :--- | :--- |
| **Steady-State Speed** | **$265.52\,\text{RPM}$** | Closely matches the rated nameplate speed of **$265\,\text{RPM}$** (slip $s \approx 0.203$ for 18-pole, $50\,\text{Hz}$ supply where $N_s = 333.33\,\text{RPM}$). |
| **Average Electromagnetic Torque** | **$0.4107\,\text{N}\cdot\text{m}$** | Rapid initial torque buildup overcomes fan blade inertia, stabilizing smoothly at steady state. |
| **Main Winding Current (RMS)** | **$182.76\,\text{mA}$** ($0.183\,\text{A}$) | Exhibits an initial startup inrush peak ($\approx 280\text{–}320\,\text{mA}$) before settling into a clean $50\,\text{Hz}$ sinusoid. |
| **Auxiliary Winding Current (RMS)** | **$1.2305\,\text{A}$** | Maintains a clear phase displacement relative to the main winding current to sustain the rotating magnetic field. |
| **Main Winding Inductance ($L_{\text{Main}}$)** | **$1.2572\,\text{H}$** | Higher inductance due to higher turn count ($280\text{ turns}$) and magnetic coupling. |
| **Auxiliary Winding Inductance ($L_{\text{Aux}}$)** | **$0.2624\,\text{H}$** | Lower inductance ($240\text{ effective turns}$), aiding phase-splitting impedance contrast. |
| **Max Magnetic Flux Density ($B_{\max}$)** | **$0.8791\,\text{T}$** | Concentrated near stator teeth; well below core saturation limits ($\sim 1.5\text{–}1.8\,\text{T}$), confirming high magnetic efficiency. |
| **Magnetic Vector Potential ($A$)** | **$-0.0033\text{ to }+0.0032\,\text{Wb/m}$** | Symmetric 18-pole flux distribution across the stator-rotor magnetic circuit. |
| **Average Air-Gap Radial Flux Density ($B_{\text{rad}}$)** | **$0.0996\,\text{T}$** (avg abs) | Displays 9 positive peaks (North) and 9 negative peaks (South), confirming the 18-pole structure. |

---

## 🚀 Future Scope

1. **Vibro-Acoustic & Noise Analysis:** Coupling electromagnetic force harmonics with ANSYS Mechanical to study structural vibrations and acoustic noise reduction.
2. **Advanced Core Materials:** Evaluating amorphous metals or Soft Magnetic Composites (SMCs) to further reduce core iron losses.
3. **Rotor Skew & Slot Optimization:** Parametric optimization of rotor bar skewing and slot geometry to minimize torque ripple and harmonic losses.
4. **Smart Sensorless Control:** Integrating microcontroller-based variable-frequency or phase-angle speed control for dynamic energy optimization.
5. **Physical Prototyping:** Fabricating and dynamometer-testing an optimized stator/rotor prototype to benchmark experimental efficiency gains.

---

## 👥 Authors & Supervision

* **Authors:**
  * **Somnath Dey** (MAKAUT Roll: `14801621010`)
  * **Souhardya Bhattacharyya** (MAKAUT Roll: `14801621011`)
* **Project Guides:**
  * **Prof. Amitabha Bhattacharjee** — Assistant Professor, Department of Electrical Engineering, FIEM
  * **Prof. Avijit Saha** — Head of Department, Department of Electrical Engineering, FIEM
* **Institution:**
  * Department of Electrical Engineering, **Future Institute of Engineering and Management (FIEM)**
  * Affiliated to **Maulana Abul Kalam Azad University of Technology (MAKAUT), West Bengal** (2025)

---

## 📚 References

1. U. Sharma and B. Singh, *"Design and Development of Energy Efficient Single Phase Induction Motor for Ceiling Fan Using Taguchi's Orthogonal Arrays,"* 2020 IEEE International Conference on Computing, Power and Communication Technologies (GUCON), Greater Noida, India, Oct. 2020.
2. N. F. Zulkarnain, T. Ibrahim, and H. Z. Hashim, *"Design and Modelling of Electrical Machine for Ceiling Fan System,"* ARPN Journal of Engineering and Applied Sciences, Universiti Teknologi PETRONAS, Malaysia.
3. V. Rajini and V. S. Nagarajan, *Electrical Machine Design*.
4. Indian Institute of Technology Guwahati (IITG), *Introduction to Finite Element Method (FEM)* Lecture Notes.