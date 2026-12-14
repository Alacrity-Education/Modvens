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

- **U2 – Nordic nRF52840** (QFN-48), the main microcontroller, with a 2.4 GHz radio for Bluetooth LE and Nordic's Enhanced ShockBurst (ESB)
- **U3 – Nordic nRF7002** (QFN-48), Wi-Fi companion chip
- **U4 – Microchip MCP1825S-3302** (SOT-223), 3.3 V LDO regulator fed from `+4V`, making the `+3V3` rail
- **U5 – Vishay SiP32431DNP3-T1GE4** (TDFN4), load switch between `+3V3` and the nRF7002's IOVDD
- **Y1** – 32 MHz crystal (ECS-320-8-37B-CKY-TR) for the nRF52840
- **Y2** – 40 MHz crystal (Abracon ABM12W-40.0000MHZ-8-B1U-T3) for the nRF7002
- **J4 – GCT FFC3A20-15-G**, the same 15-pin flat flex connector as J1 on the interface board, for the cable to the LED matrix (see [LED matrix connection](#led-matrix-connection) below)
- Decoupling capacitors and DC/DC and RF matching inductors, following Nordic's reference layouts
- RF front end: see [Antennas and RF switching](#antennas-and-rf-switching) below

#### LED matrix connection

J4 has the same pinout as J1 on the interface board, so the cable runs straight through. The matrix signals go to these nRF52840 pins:

| Signal | J4 pin | nRF52840 (U2) | Matrix pin (U1) | Purpose |
|--------|--------|---------------|-----------------|---------|
| LED_CLK | 8 | P0.11 | Clk | Serial clock |
| LED_DA | 10 | P0.12 | DA | Serial data |
| LED_LA | 6 | P0.13 | Latch | Latches the shifted data into the outputs |
| LED_OE | 4 | P0.05 | EN | Output enable |
| LED_MIC | 2 | P0.04 (AIN2) | MIC | Microphone signal, on an analog-capable pin |

CLK and DA can be driven by an SPIM peripheral (with no MISO pin). LA and OE are plain GPIOs.

#### nRF52840 ↔ nRF7002 connections

The nRF52840 controls the nRF7002 over QSPI, using the nRF52840's usual fast QSPI pins:

| Signal | nRF52840 (U2) | nRF7002 (U3) | Purpose |
|--------|---------------|--------------|---------|
| QSPI_CLK | P0.19 | 35 | QSPI clock |
| QSPI_SS | P0.20 | 36 | QSPI chip select (active low) |
| QSPI_DATA0–2 | P0.21–P0.23 | 37–39 | QSPI data |
| QSPI_DATA3 | P1.00 | 40 | QSPI data |
| IRQ | P0.24 | 46 (HOST_IRQ) | Interrupt from the nRF7002 to the host |
| BUCKEN | P0.29 | 30 | Turns on the nRF7002's internal regulator (100k pull-down, R1) |
| IOVDD_EN | P0.31 | 48 (IOVDD), through U5 | Turns on the nRF7002's I/O supply (100k pull-down, R2) |
| COEX_REQ | P0.07 | 42 | Wi-Fi/nRF52840 radio coexistence |
| COEX_STATUS0 | P0.08 | 41 | Wi-Fi/nRF52840 radio coexistence |
| COEX_GRANT | P1.08 | 43 | Wi-Fi/nRF52840 radio coexistence |
| SW_CTRL0 | – | 44 | Controls the shared-antenna switch U6, through Q1 (100k pull-down, R6; see below) |
| RF_CTRL | P0.02 | – | Controls the Bluetooth antenna switch U7 (100k pull-down, R5) |

#### Antennas and RF switching

The board has two antennas. The Wi-Fi antenna can also be shared with the nRF52840's radio. Here "Bluetooth" means the nRF52840's 2.4 GHz radio, whether it runs Bluetooth LE or ESB; the RF hardware is the same for both.

- **AE1 – Johanson 2450AD18A6050001E**, a 2.4/5/6 GHz chip antenna for Wi-Fi (and Bluetooth in shared mode)
- **AE2 – Johanson 2450AT18D0100001E**, a 2.4 GHz chip antenna for Bluetooth only

```
nRF7002 TXRF0 (2.4 GHz) ─────────── U6 RF1 ─┐
                                             ├─ U6 ── FL1 (2.4 GHz) ─┐
nRF52840 ─┬─ U7 RF2 ── J3 ── RF ──── U6 RF2 ─┘                       ├─ FL1 ── J2 ── AE1
          │                                                          │
          │  nRF7002 TXRF1 (5 GHz) ─────────────── FL1 (5 GHz) ──────┘
          │
          └─ U7 RF1 ── AE2
```

- **FL1 – Murata LFD182G45DCJD247**, a 2.4/5 GHz diplexer. It joins the nRF7002's 2.4 GHz port (TXRF0, pin 9) and 5 GHz port (TXRF1, pin 7) onto AE1.
- **U6 – Infineon BGS12SN6**, an RF switch on the 2.4 GHz side of FL1. It gives AE1 to either the nRF7002's 2.4 GHz Wi-Fi or the nRF52840 (the `RF` net). This is Nordic's "single antenna" coexistence setup. The nRF7002 drives it with `SW_CTRL0`, through Q1 (AO3400A) and a 100k pull-up (R3). R6 (100k) holds Q1's gate low when the nRF7002 is off. Q1 inverts the signal: `SW_CTRL0` high connects the nRF7002 (RF1), and `SW_CTRL0` low or undriven connects Bluetooth (RF2). The coexistence firmware has to use this polarity.
- **U7 – Infineon BGS12SN6**, a second RF switch. It sends the nRF52840's radio either to its own antenna AE2 (RF1) or to the shared antenna through U6 (RF2). The nRF52840 drives it from P0.02 (`RF_CTRL`). R5 pulls it low, so during reset U7 connects the nRF52840 to AE2.
- **J2, J3 – Murata MM8130-2600**, switched coaxial test connectors (pad 1 = In, pad 2 = Ext) on the AE1 and shared-Bluetooth paths. Plugging in a probe disconnects the antenna side for conducted RF measurements.
- Matching networks: L7, C50 and C51 (with R4, 0 Ω) for AE1, and L8, C52 and C53 for AE2. Shunt capacitors C49, C54 and C55 sit next to FL1, U7 and J3. Most values are placeholders until the antennas are tuned on the real board.
- nRF52840 output matching and harmonic filter, between the ANT pin and U7, from Nordic's QFAA reference: C56 (1.0 pF shunt), L9 (4.7 nH), C48 (1.2 pF shunt), L4 (2.2 nH).

#### Bluetooth LE and ESB

The nRF52840 can use Bluetooth LE, ESB, or both, taking turns on the radio (MPSL timeslots in nRF Connect SDK). ESB is a simple, low-latency 2.4 GHz protocol between Nordic chips. It suits cube-to-cube links, but phones and PCs can't use it, so Bluetooth LE is still needed for anything talking to a phone.

The hardware is the same for both, but ESB needs extra care in firmware:

- **Coexistence:** with Bluetooth LE, Nordic's radio stack drives `COEX_REQ`, `COEX_STATUS0` and `COEX_GRANT`. The ESB driver doesn't, so the firmware has to request the radio and wait for the nRF7002's grant itself. This matters most in shared-antenna mode, where U6 only switches AE1 to the nRF52840 after the grant.
- **Channels:** ESB stays on fixed channels unless the firmware hops. Pick channels away from the nRF7002's 2.4 GHz Wi-Fi channel, or run Wi-Fi on 5 GHz.
- **Simultaneous use:** on its own antenna (AE2, U7's default) ESB can run while Wi-Fi is active. On the shared antenna they take turns.
- **Certification:** ESB doesn't hop or check whether the channel is free, so under EN 300 328 (EU) it falls under stricter airtime limits than Bluetooth LE.

See the ESB samples in nRF Connect SDK (`samples/esb/`).

Still to do on the main board:

- Add a programming header for the nRF52840. SWDIO, SWDCLK and RESET aren't connected yet.
- Add a power input. `+4V` feeds the LDO and goes out through J4 to the matrix, but nothing supplies it yet.
- Put a no-connect flag on the nRF7002's `SW_CTRL1` (pin 45) and on the unused nRF52840 and nRF7002 pins.
- Add PWR_FLAG markers on `+4V`, `VLED` and the nRF7002's IOVDD (U5 output) to clear the ERC errors. The OTPVDD error is a symbol issue: PWRIOVDD (pin 34) supplies OTPVDD but the symbol marks it as an input.
- Check that the MCP1825S-3302 (3.3 V, 500 mA) can supply both the nRF52840 and the nRF7002's Wi-Fi transmit peaks.
- Connect AE2's ground pads (2–4). The symbol only has the feed pin.
- Choose values for the placeholder RF capacitors and inductors.
- Check the FL1 pinout against the Murata datasheet (pin 1 = 2.4 GHz, pin 3 = 5 GHz, pin 6 = antenna).
- Update the PCB from the schematic.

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
- Nordic nRF52840 and nRF7002 product specifications, QFAA reference layouts and the nRF7002 DK hardware files, in [`Reference/`](Reference/)
- Datasheets for the RF parts, including the Johanson 2450AD18A6050001E antenna, also in [`Reference/`](Reference/)
