# Modvens
Inspired by IKEA’s Frekvens, this project turns individual LED matrix cubes into building blocks. You can combine them into a custom-sized display for scrolling text, animations and data visualizations.

## Hardware

Each cube has two boards connected by a 15-pin flat flex cable:
- **Interface board** – soldered to the back of the Frekvens LED matrix; adapts its pads to the FFC connector and filters the LED supply.
- **Main board** – sits inside the cube and drives the matrix *(in progress)*.

### Interface board

A small adapter board (32 × 48.5 mm) that attaches to the back of the original Frekvens LED matrix PCB and breaks its signals out to a flat flex cable. The cable connects to the main board inside the cube.

The KiCad project lives in [`CAD/modvens/`](CAD/modvens/).

#### Front side (F.Cu) – matrix interface

The custom footprint `Project_Components:frekvens` (U1) mirrors the row of pads on the edge of the Frekvens LED matrix PCB, so the two boards can be soldered pad-to-pad. The pad positions and spacing come from measurements of the original board:

| Pin | Signal | Notes |
|-----|--------|-------|
| 1 | GND | |
| 2 | Latch | |
| 3 | Clk | |
| 4 | DA | Serial data |
| 5 | EN | Output enable |
| 6 | VCC | Fed from the filtered `VLED` rail |
| 7 | MIC | |
| 8 | CH6 | Not connected |

#### Back side (B.Cu) – connector and power filter

- **J1 – GCT FFC3A20-15-G**, a 15-pin flat flex connector carrying the matrix signals and power:

  | J1 pin | Signal |
  |--------|--------|
  | 1, 3, 5, 7, 9, 11, 12 | GND |
  | 2 | MIC |
  | 4 | EN |
  | 6 | Latch |
  | 8 | Clk |
  | 10 | DA |
  | 13, 14, 15 | +4V |

  Each signal sits between ground pins to reduce crosstalk along the cable.

- **LC filter** between the incoming `+4V` supply and the `VLED` rail that powers the matrix:
  - Input (`+4V`): 100 µF electrolytic (C12), 2 × 10 µF 1812 (C13, C14), 10 µF 0603 (C15)
  - Series inductor: 10 µH TaiTech TMPC1265 (L1)
  - Output (`VLED`): 3 × 1000 µF electrolytic (C9–C11), 4 × 10 µF 1812 (C5–C8), 4 × 10 µF 0603 (C1–C4)

  The bulk capacitance on `VLED` buffers the large current spikes from the multiplexed LEDs, and the inductor keeps them from going back onto the shared supply.

### Main board *(in progress)*

The main board schematic lives on the `modvens_main.kicad_sch` sheet. Parts placed so far:

- **U2 – Nordic nRF52840** (QFN-48), the main microcontroller (BLE)
- **U3 – Nordic nRF7002** (QFN-48), Wi-Fi companion chip
- **U4 – Microchip MCP1825S** (SOT-223), LDO regulator fed from `+4V`
- **Y1** – 32 MHz crystal (ECS-320-8-37B-CKY-TR) for the nRF52840
- **Y2** – 40 MHz crystal (Abracon ABM12W-40.0000MHZ-8-B1U-T3) for the nRF7002
- Decoupling capacitors and DC/DC and RF matching inductors, following Nordic's reference layouts

#### nRF52840 ↔ nRF7002 connections

The nRF52840 controls the nRF7002 over QSPI, using the nRF52840's usual fast QSPI pins:

| Signal | nRF52840 (U2) | nRF7002 (U3) | Purpose |
|--------|---------------|--------------|---------|
| QSPI_CLK | P0.19 | 35 | QSPI clock |
| QSPI_SS | P0.20 | 36 | QSPI chip select (active low) |
| QSPI_DATA0–2 | P0.21–P0.23 | 37–39 | QSPI data |
| QSPI_DATA3 | P1.00 | 40 | QSPI data |
| IRQ | P0.24 | 46 (HOST_IRQ) | Interrupt from the nRF7002 to the host |
| BUCKEN | P0.29 | 30 | Turns on the nRF7002's internal regulator |
| COEX_REQ | P0.07 | 42 | Wi-Fi/Bluetooth coexistence |
| COEX_STATUS0 | P0.08 | 41 | Wi-Fi/Bluetooth coexistence |
| COEX_GRANT | P1.08 | 43 | Wi-Fi/Bluetooth coexistence |

Still to do on the main board:

- Connect the nRF7002 supply labels: `VBAT?` (2.9–4.5 V, including pin 13), `VDDIO?` (I/O supply, must match the nRF52840's I/O voltage) and `PWRIOVDD?`. `VDD_BUCK?` is the nRF7002's own regulator output and only needs renaming.
- Check the nRF7002 power-up order (VBAT, then BUCKEN, then IOVDD) against its product specification.
- Add the Wi-Fi antenna circuit on the nRF7002 RF pins (7 and 9), and an antenna for the nRF52840 `RF` net.
- Decide whether `SW_CTRL0` and `SW_CTRL1` (external RF switch control) are needed.
- Connect Y2's ground pins and C23 pin 1.

Custom symbols, footprints and 3D models are in [`CAD/modvens/libraries/`](CAD/modvens/libraries/). The `metadata/` folder records where each imported part came from.

## Status

- [x] Interface board design
- [ ] Main board design
- [ ] Send boards to manufacturing
- [ ] Assembly
- [ ] Write the firmware
- [ ] Test the firmware on the boards

## References

- [hlord2000/nordic-lib-kicad](https://github.com/hlord2000/nordic-lib-kicad) – KiCad library for Nordic Semiconductor parts
- Nordic nRF52840 and nRF7002 product specifications, QFAA reference layouts and the nRF7002 DK hardware files. Keep these in a local `Reference/` folder. It's git-ignored because the files are large and third-party.
