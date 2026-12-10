# FPGA Learning Journal: Cyclone 10 GX (Winter 2026)

Three hands-on projects bringing up an Intel Cyclone 10 GX FPGA on Trenz Electronic hardware, from blinking an LED to sending SPI signals through a level-shifter board and checking them on an oscilloscope.

The full write-up, with all the Verilog code, explanations of every block, the problems I hit and what I learned, is in **[JOURNAL.md](JOURNAL.md)**.

| | |
|---|---|
| **FPGA module** | Trenz TEI0006-04-ALE13A (Cyclone 10 GX `10CX105YF780E5G`, MAX 10 controller, 100 MHz oscillator) |
| **Carrier** | Trenz TEIB0006 rev 02 |
| **Add-on** | "Trenz Mating Board" Rev 2: FMC card with three TI TXB0108 level shifters (1.2 V ↔ 3.3 V) and a 50-pin FFC sensor connector |
| **Tools** | Quartus Prime Pro 18.1 (free mode), ModelSim, Rigol DS2302A oscilloscope, Fluke 115 multimeter |

---

## Project 1: LED blink

A counter clocked by the 100 MHz oscillator divides the clock down; its top bit drives the LED.

**LED toggle time = 2^(N−1) / 100 MHz** → N = 27 gives 0.67 s on, 0.67 s off.

| Signal | FPGA pin | Standard | Path |
|---|---|---|---|
| `clk_usr` | Y15 (CLKUSR) | 1.8 V | U17 SiT8918 100 MHz → R103 33 Ω |
| `led[0]` | AE10 (DATA0) | 1.8 V | MAX 10 N5 ⇢ firmware ⇢ B12 → R74 470 Ω → LED D4 |

Key lessons: AE10 is the DATA0 configuration pin, so it needs *Active Serial x4* and *DATA0 = Use as regular I/O*; the I/O standard must match the bank voltage; the module's LEDs pass through the MAX 10 firmware.

## Project 2: Button-controlled blink speed

Each press of S4 toggles between N = 27 (fast) and N = 30 (slow, 5.37 s).

| Signal | FPGA pin | Path |
|---|---|---|
| `btn` | AA13 (INIT_DONE) | S4 + R33 12 kΩ pull-up (active-low) → J10-154 = J2-154 → MAX 10 B3 ⇢ L4 → AA13 |

Techniques: two flip-flop synchroniser (metastability), debounce by sampling every 2^20 clocks (≈10.5 ms), edge detection (`was 1, now 0`), toggle flip-flop, multiplexer.

## Project 3: SPI through the mating board

### The voltage problem
FPGA Bank 2K drives the FMC pins at VCCIO2K, which is 1.8 V on a stock carrier (regulator U12: 0.6 V × (1 + R55/R58)). The TXB0108 A side runs at 1.2 V with an absolute maximum of VCCA + 0.5 V = 1.7 V. The Quartus I/O standard cannot change this, so VCCIO2K had to be set to 1.2 V in hardware before connecting.

### Wiring
The mating board needs only +5 V; its FMC ground pins are not connected, so ground is wired too:

| Carrier | Mating board |
|---|---|
| J14 pin 12 (5V) | J3 pin 1 (+5.0V) |
| J14 pin 6 (GND) | J3 pin 4 (GND) |

### Sensor connector J1A to FPGA pin map

| J1A pin | Signal | Dir (FPGA) | Through | FMC | FPGA pin | Bank |
|---|---|---|---|---|---|---|
| 4 | start | out | IC2 pin 1 → 20 | H25 | B14 | 2K |
| 22 | ADC_clk_P | out | direct | K7 | AH12 | 2J |
| 23 | ADC_clk_N | out | direct | K8 | AG11 | 2J |
| 24 | CCD_clk_P | out | direct | K10 | AG10 | 2J |
| 25 | CCD_clk_N | out | direct | K11 | AG9 | 2J |
| 26 | CDS_clk_P | out | direct | H13 | AH22 | 2J |
| 27 | CDS_clk_N | out | direct | H14 | AG21 | 2J |
| 30 | d_sclk | out | IC2 pin 8 → 13 | H31 | D9 | 2K |
| 31 | d_sdin | out | IC2 pin 7 → 14 | G30 | C13 | 2K |
| 32 | d_sync_n | out | IC2 pin 6 → 15 | H29 | A13 | 2K |
| 34 | sdata | in | IC2 pin 16 → 5 | H28 | A12 | 2K |
| 35 | sclk | out | IC2 pin 4 → 17 | G27 | D14 | 2K |
| 36 | sload | out | IC2 pin 3 → 18 | H26 | B15 | 2K |
| 37 | DataIn0 | in | IC3 pin 12 → 9 | G24 | C12 | 2K |
| 38 | DataIn1 | in | IC3 pin 13 → 8 | H23 | A26 | 2K |
| 39 | DataIn2 | in | IC3 pin 14 → 7 | H22 | A27 | 2K |
| 40 | DataIn3 | in | IC3 pin 15 → 6 | G21 | B19 | 2K |
| 41 | DataIn4 | in | IC3 pin 16 → 5 | H20 | B23 | 2K |
| 42 | DataIn5 | in | IC3 pin 17 → 4 | H19 | B24 | 2K |
| 43 | DataIn6 | in | IC3 pin 18 → 3 | G19 | A18 | 2K |
| 44 | DataIn7 | in | IC3 pin 20 → 1 | G18 | A19 | 2K |
| – | OE | out | R1/R3/R5 → IC2–IC4 pin 10 | G36 | A9 | 2K |

### Test A: continuous connection test
sclk runs at 1 MHz forever, sload toggles at 250 kHz, sdata is sampled on every rising sclk edge and shown on the LED.

Measured: **1.000 MHz** on sclk and **250.0 kHz, 4.000 µs period** on sload. The small spikes every 500 ns are crosstalk from the neighbouring 1 MHz line: between edges the TXB0108 holds its output only through a weak ~4 kΩ driver.

### Test B: 16-bit SPI read
Every 100 µs: sload low for 17 µs, 16 sclk pulses at 1 MHz (SPI mode 0, MSB first), 16 bits read from sdata.

### Test C: random data and loopback
A 16-bit LFSR (x^16 + x^14 + x^13 + x^11 + 1) produces a new word each transfer, sent on d_sdin. With a jumper from breakout pin 31 to pin 34 the word is read back and the LED lights when it matches.

---

## What I learned
- Following nets through schematics and Trenz's pinout spreadsheet to find FPGA pins across several boards
- A constraint file describes the hardware; it cannot change a bank voltage
- Level shifters, auto-direction sensing, output enable and three-state outputs
- Synchronisers, debouncing, edge detection, state machines and LFSRs in Verilog
- Checking continuity and supply voltages before power-up, and using a scope correctly (1 MΩ, 10× probe, short ground, sensible trigger)
- Swapping two signals between pins to tell a code problem from a wiring problem
