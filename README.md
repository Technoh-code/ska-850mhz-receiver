# SKA-Mid Band 1 Receiver Front-End — 850 MHz

Design, simulation and verification of an 850 MHz receiver front-end for the
SKA-Mid Band 1 band: a 5th-order Chebyshev band-pass filter followed by a
three-stage low-noise amplifier built around the Infineon BFP740ESD.

The work combines analytical synthesis (hand calculations) with Cadence AWR
Microwave Office simulation and verification.

## Key results

| Parameter | Result |
|---|---|
| Pass-band | 750–950 MHz (200 MHz) |
| Centre frequency | 844.1 MHz (fractional bandwidth 23.7 %) |
| Filter | 5th-order Chebyshev, 0.5 dB ripple |
| Stop-band rejection | ≈ 29.6 dB |
| Amplifier | 3 × Infineon BFP740ESD (VCE = 3.0 V, IC = 25 mA) |
| Stabilisation | 47 Ω E12 collector resistor, K = 1.31, \|Δ\| < 1 |
| Matching | S11 / S22 below −60 dB at 850 MHz |
| Cascaded gain | 81.86 dB |
| Noise figure | 2.58 dB |

## Contents

| File | Description |
|---|---|
| `SKA_850MHz_Receiver_Final_Report.docx` | Final report (Assessment 4): specifications, synthesis, simulation and verification |
| `Assessment1_850MHz_Receiver_Chain_850MHz_Completed.pptx` | Assessment 1 presentation of the receiver chain |
| `BFP740ESD_Biasing_Circuit_Design.docx` | Bias-network design for the BFP740ESD |
| `Filter_design.emp` | AWR Microwave Office project: 5th-order band-pass filter |
| `LNA stage1.emp` | AWR project: single matched, stabilised LNA stage |
| `Complete Reciever Frontend.emp` | AWR project: cascaded receiver front-end |
| `Grpk.zip` | Group submission archive |

The `.emp` files are Cadence AWR Microwave Office project archives and require
AWR to open.

## Design summary

- **Filter:** Chebyshev prototype (N = 5, 0.5 dB ripple) transformed to a
  750–950 MHz band-pass response, using shunt parallel resonators and series
  resonators with equal 50 Ω terminations.
- **Device and bias:** BFP740ESD SiGe RF bipolar at VCE = 3.0 V and
  IC = 25 mA; the S-parameter model embeds the bias network.
- **Stability:** a 47 Ω E12 shunt resistor at the collector trades a small
  amount of gain for unconditional stability (K = 1.31, |Δ| < 1).
- **Matching:** simultaneous conjugate match with
  ΓMS = 0.7203 ∠ 73.62° and ΓML = 0.5207 ∠ 121.53°, realised with two-element
  L-networks that transform 50 Ω to the optimum source and load impedances.
- **Cascade:** Port 1 → LNA1 → BPF → LNA2 → LNA3 → Port 2. Placing the filter
  immediately after the first low-noise stage keeps the noise figure low while
  removing interferers before later stages amplify them.
- **Budget check:** 3 × 27.33 dB − 0.12 dB (filter) = 81.86 dB.

## Tools

- Cadence AWR Microwave Office (schematic capture, S-parameter simulation,
  optimisation and verification).
- Infineon BFP740ESD datasheet and S-parameter model.

## Graduate attributes

- **GA2 – Engineering knowledge:** analytical synthesis of the Chebyshev filter
  and the L-network matching networks, verified against simulation.
- **GA3 – Engineering design:** standard-value selection and the
  stability-versus-gain trade-off in a complete receiver architecture.
- **GA5 – Engineering methods and tools:** AWR used for simulation,
  optimisation and verification.
