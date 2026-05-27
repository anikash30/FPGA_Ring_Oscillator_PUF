# FPGA-Based Ring Oscillator PUF

A Ring Oscillator Physically Unclonable Function (RO PUF) implemented in Verilog on the **Sipeed Tang Nano 20K** FPGA, with MATLAB-based statistical evaluation of reliability, uniqueness, and entropy.

> Course project for **Computer Hardware Security** — Electrical and Computer Engineering, Northeastern University.

---

## Overview

Physically Unclonable Functions exploit uncontrollable manufacturing variations to produce device-specific responses that can serve as hardware fingerprints or secure key sources. This project builds a small RO PUF on a low-cost FPGA, samples its response across power cycles, and quantifies its quality as a cryptographic primitive.

Sixteen ring oscillators are instantiated using LUT primitives with synthesis-preserve attributes to prevent the toolchain from optimizing them away. Six of the resulting oscillator outputs are routed to on-board LEDs, and responses are recorded across 30 power cycles. The recorded bitstrings are then analyzed in MATLAB.

---

## Results Summary

| Metric        | Result          | Ideal | Notes                                                  |
| ------------- | --------------- | ----- | ------------------------------------------------------ |
| Reliability   | ~96%            | 100%  | Bit stability averaged across 30 power cycles          |
| Uniqueness    | ~48%            | 50%   | Normalized Hamming distance between response sets      |
| Entropy       | ~85% of max     | 100%  | Per-bit Shannon entropy                                |
| Bit correlation | Low           | 0     | Inter-bit independence preserved                       |

The PUF shows high stability across resets, near-ideal uniqueness, and good per-bit entropy, validating the feasibility of secure PUF implementation on an inexpensive FPGA.

---

## Hardware

- **Board:** Sipeed Tang Nano 20K
- **Device:** Gowin GW2AR-18C (GW2AR-LV18QN88C8/I7)
- **Resources:** 20,736 LUTs, 15,552 FFs, 27 MHz on-board oscillator, 6 user LEDs

## Tools

- **Gowin IDE** — Verilog synthesis, place & route, programming
- **MATLAB R2024a** — statistical analysis (`de2bi`, `corrcoef`, etc.)

---

## Repository Layout

```
.
├── CHS_Project.gprj              # Gowin project file
├── CHS_Project_gprj.user         # Gowin user settings
└── src/
    ├── ring_oscillator.v         # Single RO built from LUT primitives
    ├── ro_puf.v                  # Instantiates 16 ROs
    ├── puf_top.v                 # Top module → LEDs + UART
    ├── uart_tx.v                 # UART transmitter (partial)
    ├── uart_rx.v                 # UART receiver (unused in final build)
    ├── frequency_counter.v       # Per-RO frequency counter (unused in final build)
    ├── puf_constraints.cst       # Pin assignments (LEDs, clock)
    └── timing.sdc                # 27 MHz clock timing constraints
```

---

## How It Works

### Ring oscillator
Each RO is a chain of LUT4 primitives forming a combinational loop with an enable gate. The `INIT` value of each LUT is perturbed by the oscillator's index so that the synthesizer treats each instance as distinct. `syn_preserve` and `keep` attributes block optimization that would otherwise collapse the loop.

### PUF assembly
`ro_puf.v` instantiates 16 of these oscillators. Their outputs are sampled and combined to form the response bits. `puf_top.v` exposes the first 6 response bits on the LEDs of the Tang Nano 20K and wires the UART transmitter (UART data collection was attempted but ultimately unreliable, so the final dataset was gathered by direct LED observation).

### Response collection
30 power cycles were performed. After each, the 6-bit LED pattern was recorded by hand, yielding a 30 × 6 response matrix.

### Analysis
The response matrix is fed into MATLAB routines that compute:
- **Reliability** — per-bit agreement with the bit's mode across all power cycles
- **Uniqueness** — pairwise normalized Hamming distance between response sets
- **Bit bias** — probability of each bit being `1`
- **Per-bit entropy** — Shannon entropy of each bit's distribution
- **Inter-bit correlation** — `corrcoef` across bit positions

---

## Build & Program

1. Open `CHS_Project.gprj` in **Gowin IDE**.
2. Run **Synthesize** → **Place & Route**.
3. Connect the Tang Nano 20K via USB-C.
4. Program the device (SRAM for testing, Flash for persistence).
5. After each power-up, read the LED pattern.

The active constraints file (`puf_constraints.cst`) maps the 6 response bits to the on-board LEDs and ties `clk` to the 27 MHz oscillator pin. Timing is constrained to a 27 MHz period in `timing.sdc`.

---

## Limitations & Future Work

- **UART link unreliable.** Response capture was manual. A re-validated UART path or JTAG-based readout would enable larger datasets and removes human error.
- **No environmental sweep.** Reliability was measured only at room temperature and nominal voltage. Temperature and supply-voltage sweeps would characterize real-world stability.
- **No error correction.** A fuzzy extractor or BCH/Reed-Muller helper-data scheme would convert the ~96% reliable response into a stable cryptographic key.
- **No ML-attack evaluation.** Susceptibility to modeling attacks (logistic regression, MLP, CMA-ES) is an open question for this layout.
- **Modest response width.** Only 6 bits are surfaced. Sampling all 16 ROs and comparing pairs would yield up to 120 challenge-response pairs from the existing oscillator pool.

---

## Authors

- **Atharva Prashant Kale** — kale.ath@northeastern.edu
- **Animesh Kashid** — kashid.an@northeastern.edu

Computer Hardware Security · ECE · Northeastern University · Boston, MA

---

## References

1. Gassend, B., Clarke, D., van Dijk, M., & Devadas, S. (2002). *Silicon physical random functions.* Proceedings of the 9th ACM Conference on Computer and Communications Security.
2. Gowin Semiconductor Corporation. *Tang Nano 20K Datasheet*, 2024.
3. MathWorks Documentation. *MATLAB R2024a Functions* (`de2bi`, `corrcoef`).
