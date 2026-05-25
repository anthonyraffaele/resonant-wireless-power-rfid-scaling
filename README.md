# Resonant Wireless Power Transfer & RFID-Scale Receiver Investigation

## Overview

This project investigates resonant inductive wireless power transfer using hand-wound coils, passive LC receiver circuits, and oscilloscope-based measurement with a Digilent Analog Discovery 2.

The goal was to build a working wireless power transfer prototype and experimentally study how receiver geometry, capacitance tuning, distance, alignment, and miniaturization affect received voltage and frequency selectivity. The long-term motivation is to explore the challenges involved in scaling passive resonant receivers toward RFID-like tag dimensions.

---

## Objectives

- Demonstrate wireless inductive power transfer using transmitter and receiver coils
- Characterize LC resonance behavior in passive receiver circuits
- Measure received voltage as a function of frequency, distance, and lateral offset
- Explore capacitor-based frequency selectivity for passive resonant tags
- Investigate how receiver coil miniaturization affects coupling strength and resonance visibility

---

## Hardware Used

- Digilent Analog Discovery 2
- Hand-wound copper receiver and transmitter coils
- Passive capacitors for LC tuning
- MOSFET switching stage for wireless LED demonstration
- DC bench power supply
- Breadboard and jumper wiring
- Digital multimeter / LCR meter
- Oscilloscope measurements through WaveForms
---

## System Description

The system uses a transmitter coil driven by an alternating signal to generate a time-varying magnetic field. A nearby passive receiver coil captures part of this magnetic flux. When the receiver coil is paired with a capacitor, the circuit forms an LC resonator.

The resonant frequency is approximated by:

**f₀ = 1 / (2π√LC)**

At resonance, the receiver voltage increases, allowing stronger wireless energy transfer.

---

## Prototype Setup

![Prototype Setup](photos/prototype_setup.jpeg)

---

## Receiver Coil Scaling

Several receiver coils were hand-wound to investigate how received voltage changes as the receiver size is reduced.

![Coil Comparison](photos/coil_comparison.jpeg)

---

## Key Results

### 1. Resonance Response

A clear resonance peak was observed using Coil A with a 0.115 µF capacitor. The measured peak occurred near 26 kHz with approximately 113 mVpp received voltage.

![Resonance Curve](graphs/resonance_curve_coilA.png)
---

### 2. Distance Decay

Received voltage decreased as the transmitter and receiver coils were separated.

![Distance Decay](graphs/distance_decay_curve.png)

---

### 3. Lateral Offset / Activation Area

Received voltage decreased as the receiver coil was moved laterally away from the center of the transmitter coil. This helped characterize the effective activation area of the transmitter field.

![Lateral Offset](graphs/lateral_offset_activation_area.png)

---

### 4. Capacitor-Based Frequency Selectivity

Changing the receiver capacitance shifted the measured response peak, demonstrating passive frequency-selective behavior.

| Capacitor | Measured Peak Frequency | Peak RX Voltage |
|---|---:|---:|
| 0.115 µF | ~26 kHz | ~113 mVpp |
| 0.22 µF | ~17 kHz | ~84 mVpp |
| 0.47 µF | ~12 kHz | ~47 mVpp |

![Capacitor Selectivity](graphs/capacitor_frequency_selectivity.png)

---

### 5. Receiver Miniaturization

Progressively smaller receiver coils showed significantly lower received voltage and weaker frequency selectivity.

| Receiver Diameter | Peak RX Voltage |
|---:|---:|
| 5 cm | ~6.26 mVpp |
| 3 cm | ~3.94 mVpp |
| 2 cm | ~3.05 mVpp |

![Miniaturization Scaling](graphs/receiver_miniaturization_scaling.png)
---

## Main Findings

- Wireless LED activation was successfully demonstrated using inductive coupling.
- A passive LC receiver showed clear resonance behavior near the predicted frequency range.
- Increasing receiver capacitance shifted the resonant response to lower frequencies.
- Coupling strength decreased with both vertical separation and lateral misalignment.
- Miniaturized receiver coils produced much weaker voltage responses and less distinct resonance behavior.
- Smaller coils appear limited by reduced loop area, lower inductance, weaker magnetic flux capture, and lower effective resonator strength.

---

## Engineering Significance

This project demonstrates hands-on RF and electromagnetics experimentation, including resonant inductive coupling, LC tuning, passive receiver characterization, oscilloscope-based measurement, and hardware debugging.

The most important result was not only that wireless power transfer worked, but that scaling the passive receiver toward RFID-like dimensions introduced measurable performance limitations. This motivates further investigation into high-Q miniature resonators, improved coil geometries, ferrite backing, and resonant transmitter optimization.

---

## Future Work

- Build smaller high-turn-count receiver coils
- Compare fixed-turn vs fixed-diameter coil designs
- Add ferrite backing to improve flux capture
- Implement a resonant transmitter coil
- Improve MOSFET driver efficiency
- Explore multi-tag frequency-selective activation
- Design PCB-based receiver coils
- Estimate power transfer efficiency
- Investigate higher-Q capacitors and coil geometries

---

## Status

Version 1 prototype and characterization completed. Future work will focus on receiver miniaturization and improving frequency selectivity for RFID-style passive resonant tags.