# NB-IoT Base Station SDR — Digital FIR Filter Design

A MATLAB-based simulation of a Software Defined Radio (SDR) receiver chain for a Narrowband IoT (NB-IoT) base station, built for the CIE-442 Digital Signal Processing course at Zewail City.

The project models the uplink of **6 simultaneous NB-IoT devices** transmitting standard-compliant waveforms, multiplexes them into a single composite IF signal (as a single ADC at the base station would capture them), and designs an iteratively-optimized **digital FIR filter** to isolate and recover one device's signal from the composite spectrum.

## Overview

NB-IoT is a low-power, narrowband cellular standard (3GPP) designed for massive IoT deployments — smart metering, asset tracking, environmental sensors — where devices need long battery life and strong signal penetration rather than high throughput. This project focuses on the **receiver-side signal processing problem**: once multiple devices' 180 kHz carriers are frequency-multiplexed onto a shared IF band, how does the base station cleanly extract one device's signal without interference from its neighbors?

### System architecture

**Transmit chain (per device):** waveform generation → upsampling → transmit FIR filter → digital up-conversion (DUC) to a unique IF slot → summed into one composite signal → AWGN channel

![Transmitter block diagram](media/tx_block_diagram.png)

**Receive chain (per device):** composite signal → digital down-conversion (DDU) to baseband → FIR filtering to isolate the target device → down-sampling

![Receiver block diagram](media/rx_block_diagram.png)

## What was implemented

1. **Standard-compliant waveform generation** — NB-IoT uplink baseband waveforms (NPUSCH) generated per 3GPP TS 36.211/36.212 using MATLAB's LTE Toolbox functions (`lteNPUSCH`, `lteNPUSCHDRS`, `lteSCFDMAModulate`), for 6 independent devices with distinct payload data.
2. **Frequency planning** — each device's 180 kHz NB-IoT carrier mapped to its own IF slot, spaced according to the standalone-mode carrier spacing defined in the standard, and digitally up-converted before summing into one composite IF signal (RF carrier reference: 1920 MHz, per the NB-IoT band plan).
3. **Composite signal analysis** — magnitude spectrum plotted for both the single-device baseband waveform and the full 6-device composite IF signal, confirming clean frequency separation between devices.
4. **FIR filter design & iteration** — four prototype low-pass FIR filters were designed and compared against target specs (≤1 dB passband ripple, high stopband attenuation, controlled transition width):

   | Prototype | Passband | Stopband | Ripple | Attenuation | Taps | Result |
   |---|---|---|---|---|---|---|
   | 1 | 90 kHz | 120 kHz | 1 dB | 40 dB | 50 | Wide transition band, insufficient isolation |
   | 2 | 90 kHz | 100 kHz | 1 dB | 60 dB | 100 | Sharper cutoff, but stopband ripple raised concerns |
   | 3 | 90 kHz | 120 kHz | 1 dB | 80 dB | 200 | Better attenuation, visible spectral leakage remained |
   | 4 (chosen) | 90 kHz | 110 kHz | 1 dB | 80 dB | 500 | Steep transition, met all target specs |

   Each design was generated with MATLAB's Filter Designer app and evaluated quantitatively against the spec before iterating.
5. **Receiver validation** — the chosen filter was applied to the composite IF signal, with spectra plotted at each stage (post down-conversion → post filtering → post down-sampling) to confirm correct isolation and recovery of the target device's signal, free of aliasing.
6. **Broader impact discussion** — a review of NB-IoT's role in public health (remote patient monitoring), safety (emergency alarms, disaster response), social impact (smart cities, accessibility), environmental monitoring (wildlife tracking, pollution sensing), and economic impact (projected multi-trillion-dollar IIoT contribution by 2030), with references.

## Key concepts applied

- Digital down-conversion (DDC) and up-conversion (DUC)
- FIR filter design trade-offs: passband ripple vs. stopband attenuation vs. filter order/complexity
- Multi-carrier frequency-division multiplexing at IF
- Anti-aliasing considerations for down-sampling
- 3GPP NB-IoT standard compliance (NPUSCH, DM-RS, SC-FDMA modulation)

## Tools

MATLAB, LTE Toolbox, Filter Designer app, MATLAB Live Editor (`.mlx`)

## Files

- `NB_IOT_BaseStation_SDR.mlx` — full Live Script: waveform generation, filter design iterations, and receiver chain simulation with inline plots and discussion
- `CIE_442_-_SDR_Project.pdf` — original project specification
- `TFCOFF.mat` — saved coefficients for the transmit-side FIR filter (401 taps)
- `RF1.mat` / `RF2.mat` / `RF3.mat` / `RF4.mat` — saved receiver FIR filter coefficients for prototypes 1–4 (51 / 101 / 201 / 501 taps), corresponding to the design iteration table above

> The `.mlx` script loads these `.mat` files directly (e.g. `load('TFCOFF.mat')`), so keep them in the same folder as the Live Script for it to run end-to-end.

## Course context

CIE-442 Digital Signal Processing, Zewail City — group project (20% of course grade), Fall 2024. Completed as part of the B.Sc. in Communication and Information Engineering.
