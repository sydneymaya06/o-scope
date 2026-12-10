# Requirements

## Core Requirements

| ID | Requirement | Verification |
|----|-------------|--------------|
| R1 | **Bandwidth:** ≥ 1 MHz (-3 dB, analog front end) | Swept sine from a function generator; plot gain vs. frequency |
| R2 | **Sample rate:** ≥ 5 MS/s per channel with both channels active | Confirm timer and ADC clock configuration; capture a known 1 MHz sine and check samples per cycle |
| R3 | **Channels:** 2 analog channels sampled simultaneously (no inter-channel skew) | Feed one signal to both channels; measure the time offset |
| R4 | **Input range:** -10 V to +10 V, with input protection beyond that range | Apply DC levels across the range; confirm no clipping or damage |
| R5 | **Host display:** Live waveform display on a computer over USB | Demonstrated with host software |
| R6 | **Measurements:** Frequency, RMS, and peak-to-peak voltage computed in software | Compare against a reference instrument |
| R7 | **Accuracy:** DC voltage error within ±10 mV across the input range (after calibration) | Compare against a calibrated multimeter at several points |
| R8 | **Power:** Rechargeable battery, ≥ 4 hours continuous runtime, charges over USB-C | Measure current draw; run a timed discharge test |

## Stretch Goals

| ID | Goal |
|----|------|
| S1 | **Wireless:** Wi-Fi connection to a computer and/or phone |
| S2 | **Logic analyzer:** Digital input channels |
| S3 | **Accuracy:** DC voltage error within ±1 mV |

