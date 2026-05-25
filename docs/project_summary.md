# Project Summary

## Resonant Wireless Power Transfer & RFID-Scale Receiver Investigation

### Overview

This project investigated resonant inductive wireless power transfer using hand-wound transmitter and receiver coils, passive LC resonators, and oscilloscope-based characterization with a Digilent Analog Discovery 2.

The investigation explored:
- wireless power transfer
- passive LC resonance
- coupling vs distance and alignment
- capacitor-based frequency selectivity
- receiver miniaturization toward RFID-scale dimensions

---

## Experimental Results

### Resonance Characterization

A clear resonance peak was measured using a 0.442 mH receiver coil with a 0.115 µF capacitor.

- Measured resonance peak: ~26 kHz
- Peak received voltage: ~113 mVpp

The measured resonance aligned reasonably with theoretical LC predictions.

---

### Coupling Behavior

Received voltage decreased significantly with:
- increasing transmitter/receiver separation distance
- lateral receiver offset from the transmitter center

This demonstrated strong dependence on magnetic field overlap and alignment.

---

### Capacitor-Based Frequency Selectivity

Changing receiver capacitance shifted the measured resonance response:

| Capacitor | Measured Peak Frequency |
|---|---:|
| 0.115 µF | ~26 kHz |
| 0.22 µF | ~17 kHz |
| 0.47 µF | ~12 kHz |

This demonstrated passive frequency-selective behavior similar to resonant RFID-style systems.

---

### Receiver Miniaturization

Progressively smaller receiver coils were constructed and tested.

| Receiver Diameter | Peak RX Voltage |
|---:|---:|
| 5 cm | ~6.26 mVpp |
| 3 cm | ~3.94 mVpp |
| 2 cm | ~3.05 mVpp |

Unlike the larger receiver coils, the miniature coils did not exhibit sharp resonance peaks. Instead, induced voltage remained relatively flat across frequency sweeps while staying at consistently low amplitudes.

This suggested that reducing receiver size weakened resonance selectivity and coupling strength under the tested conditions.

---

## Main Findings

- Wireless inductive power transfer was successfully demonstrated.
- Passive LC resonance behavior was experimentally measured.
- Capacitor tuning enabled frequency-selective receiver behavior.
- Smaller receiver coils produced significantly weaker and less selective resonance responses.
- Receiver miniaturization introduced measurable scaling limitations relevant to passive RFID-style systems.

---

## Future Work

Potential future work includes:
- higher-Q miniature resonators
- ferrite-backed receiver coils
- resonant transmitter optimization
- PCB-based miniature coils
- selective multi-tag activation
- improved coupling efficiency