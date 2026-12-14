Self-Calibrating Eddy Current Defect Detection System

Research Title:An Adaptive Multi-Frequency Eddy Current Sensing Architecture with Lift-Off Compensation for Non-Destructive Metal Defect Detection.

1. Project Abstract

This project aims to develop an electromagnetic non-destructive testing system capable of identifying surface and near-surface defects in conductive metal specimens without physically damaging them.

The system uses an electromagnetic probe coil to generate alternating magnetic fields, inducing eddy currents inside the metal. Defects such as cracks and notches disturb these currents, producing measurable changes in coil impedance.

The proposed system combines multi-frequency excitation with automatic lift-off compensation to reduce measurement errors caused by variations in probe-to-surface distance.

An ESP32-based controller processes the acquired signals, estimates impedance variations and identifies potential defects.

2. Problem Statement

Conventional eddy current testing can produce inaccurate defect indications because probe movement, material properties and environmental interference affect the measured impedance.

The project aims to distinguish actual defect-related signals from variations caused by probe positioning.

3. Objectives

1. Design an electromagnetic sensing coil.
2. Implement multi-frequency excitation.
3. Measure impedance and phase variations.
4. Develop automatic lift-off compensation.
5. Detect artificial surface defects.
6. Evaluate accuracy and repeatability.

4. Working Principle

1. An AC signal energizes the probe coil.
2. The coil generates an alternating magnetic field.
3. Eddy currents are induced inside the metal.
4. A defect disturbs the current distribution.
5. The disturbance changes coil impedance.
6. The measurement circuit acquires voltage and current.
7. The ESP32 calculates impedance and phase.
8. The compensation algorithm reduces lift-off effects.
9. The system identifies potential defects.

5. Hardware Components

| Component              | Purpose               |
| ---------------------- | --------------------- |
| ESP32                  | Main controller       |
| AD9833                 | Frequency generation  |
| Copper coil            | Electromagnetic probe |
| Coil driver            | Excitation current    |
| Current sensor         | Current measurement   |
| Analogue front end     | Signal conditioning   |
| ADC/measurement IC     | Signal acquisition    |
| OLED display           | Results               |
| Aluminium samples      | Test specimens        |
| Non-conductive spacers | Lift-off calibration  |

6. Mathematical Principles

Coil impedance:

\\[ Z=R+j\omega L \\]

Skin depth:

\\[ \delta=\sqrt{\frac{2}{\omega\mu\sigma}} \\]

Impedance variation:

\\[ \Delta Z=Z\_{\text{measured}}-Z\_{\text{reference}} \\]

Lift-off compensation:

\\[ Z_c=Z_m-\widehat{\Delta Z_h} \\]

These equations describe the electrical response, electromagnetic penetration and proposed compensation process.

7. Proposed Algorithm

1. Initialize ESP32.
2. Generate selected excitation frequency.
3. Acquire coil response.
4. Calculate impedance and phase.
5. Estimate lift-off.
6. Apply compensation.
7. Compare with reference measurements.
8. Display defect indication.

8. Experimental Testing

Conduct five experiments:

1. Coil resistance and inductance characterization.
2. Frequency response measurement.
3. Lift-off variation analysis.
4. Defect detection using artificial metal notches.
5. Comparison of compensated and uncompensated measurements.

9. Expected Results

- Detection of controlled artificial surface defects.
- Measurement of impedance and phase variations.
- Reduced sensitivity to probe lift-off.
- Improved measurement repeatability.
- Multi-frequency response characterization.

These are project goals, not established results.

10. Research Novelty

The proposed research contribution is to investigate **defect-preserving adaptive lift-off compensation using multi-frequency complex impedance measurements**.

The aim is to reduce positioning-related errors without suppressing genuine defect indications.

Patentability will depend on establishing a specific new technical mechanism beyond existing eddy current compensation methods.

11. Project Budget

Target budget: ₹2,500–₹3,500

12. Six-Month Development Plan

| Month | Work                                         |
| ----- | -------------------------------------------- |
| 1     | Literature review and mathematical modelling |
| 2     | Probe coil and excitation circuit            |
| 3     | Signal acquisition                           |
| 4     | Compensation algorithm                       |
| 5     | Experimental validation                      |
| 6     | Research paper and patent assessment         |

13. GitHub Repository Structure

Self-Calibrating-Eddy-Current/
│
├── README.md
├── LICENSE
├── docs/
│   ├── Introduction.md
│   ├── Objectives.md
│   ├── Methodology.md
│   └── Working_Principle.md
│
├── hardware/
│   ├── Circuit_Diagram/
│   ├── Coil_Design/
│   └── Components.md
│
├── firmware/
│   └── ESP32_Code/
│
├── mathematical_model/
│   └── Equations.md
│
├── signal_processing/
│   └── Impedance_Analysis.py
│
├── calibration/
│   └── Lift_Off_Compensation.py
│
├── dataset/
│   └── Experimental_Data.csv
│
├── testing/
│   └── Test_Results.md
│
├── results/
│   └── Graphs/
│
└── references/
    └── Research_Papers.md


Final Project Goal:** Build a low-cost electromagnetic inspection instrument that combines multi-frequency sensing, impedance analysis and adaptive lift-off compensation to improve the reliability of metal defect detection.
