# FPGA Learning Journal

**Cyclone 10 GX on the Trenz TEI0006 module, TEIB0006 carrier and SPI mating board**

Herman · School of Electrical and Electronic Engineering, NTU · December 2026

> Text version of the Word journal. Schematics, simulation plots and scope photos are in the Word file (`docs/FPGA_Learning_Journal.docx`).

## Contents

- [1. Introduction](#1-introduction)
- [2. Project 1: LED Blink](#2-project-1-led-blink)
- [3. Project 2: Button-Controlled Blink Speed](#3-project-2-button-controlled-blink-speed)
- [4. Project 3: SPI Through the Mating Board](#4-project-3-spi-through-the-mating-board)
- [5. Summary and Next Steps](#5-summary-and-next-steps)
- [Appendix A: All Pins Used](#appendix-a-all-pins-used)

---

# 1. Introduction

## 1.1 Purpose of this journal

This journal records what I built and learned while bringing up an Intel (Altera) Cyclone 10 GX FPGA on Trenz Electronic hardware. It covers three projects, each building on the last:

- **Project 1:** blink an LED, to learn the tool flow (Quartus, pin assignment, timing constraints, programming) and how the board is wired.
- **Project 2:** use push-button S4 to switch the blink speed, to learn how to read an external input safely (synchronising, debouncing, edge detection).
- **Project 3:** connect my supervisor's mating board and send SPI signals through it, checked on an oscilloscope, to learn level shifting, signal tracing across several boards, and measurement.

For every project I include the hardware path with the pins used, the complete code with explanations, the problems I hit and how I fixed them, and a short summary of what I learned.

## 1.2 Hardware

**Table 1:** *Hardware used*

| Item | Part | What it does |
|---|---|---|
| FPGA module | Trenz TEI0006-04-ALE13A (chip marking 10CX105YF780E5G) | Cyclone 10 GX FPGA (U23), MAX 10 system controller (U18), 100 MHz oscillator (U17), Si5345 PLL (U14), four LEDs |
| Carrier board | Trenz TEIB0006, revision 02 | Power (12 V in), USB/JTAG programmer, buttons S3/S4, FMC connector J6, CRUVI header J14 |
| Mating board | "Trenz Mating Board" Rev 2 (supervisor's custom FMC card) | Three TXB0108 level shifters (1.2 V ↔ 3.3 V), 1.2 V and 3.3 V regulators, 50-pin FFC sensor connector J1A |
| FFC breakout | FPC-50P 0.5 mm adapter | Brings the 50 sensor-side pins out to 2.54 mm header pins for probing |
| Instruments | Rigol DS2302A oscilloscope, Fluke 115 multimeter | Waveforms, voltages and continuity |

## 1.3 Software and setup

**Table 2:** *Software and board setup*

| Item | Notes |
|---|---|
| Quartus Prime Pro 18.1 | Cyclone 10 GX is supported only in the Pro edition. It runs in free mode ("Enter free mode with limited device family support") with no licence needed. Installed to `D:\intelFPGA_pro\18.1`. |
| ModelSim Starter | Installed separately (ModelSimProSetup). Used for simulation. |
| Visual C++ runtimes | Quartus failed to start with "MSVCP120.dll missing" until I installed the Visual C++ 2013 x64 runtime (plus 2015–2022). |
| Programmer driver | Arrow USB Programmer2 (FTDI) driver from the Trenz wiki. |
| Board settings | S1-1 ON (Cyclone JTAG), 12 V into J12, USB into J8. |

> ⚠️ **Install problem I hit:** typing the install directory as `D:\` (with a trailing backslash) broke the installer's arguments. Running the installer directly and using `D:\intelFPGA_pro\18.1` fixed it.

## 1.4 How the boards fit together

*Figure 1: System overview: module, carrier and mating board (see the Word journal)*

The module plugs onto the carrier through three board-to-board connectors (module J1, J2, J3 mate with carrier J9, J10, J11 **pin for pin**, so J10-154 is the same signal as J2-154). The mating board plugs into the carrier's FMC connector J6. Some module I/O (the LEDs and buttons) pass through the MAX 10 controller rather than going straight to the Cyclone 10 GX.

### Documents I used to trace pins

- `SCH-TEI0006-04-ALE13A.pdf`: module schematic (LEDs p.5, J1 p.6, J2 p.7, Bank 2A p.12, Bank 2K p.14, MAX 10 p.22).
- `SCH-TEIB0006-02.pdf`: carrier schematic, **revision 02** to match my board (buttons p.1, J9 p.2, J10 p.3, J14 p.3, FMC p.7–8, power p.12).
- `6x8_series_pinout_tracelength.xlsx`: Trenz pinout spreadsheet. The useful sheets (`RAW_m_TEI0006_REV04`, `B2B`, `CALC_CONN_TEIB0006_REV02`) are hidden and must be unhidden.
- `mating.pdf`: the Rev 2 mating board schematic. `txb0108.pdf`: TI level-shifter datasheet.

> ✅ **Lesson:** always match the schematic revision to the board. I first opened the carrier rev 01 schematic; my board is rev 02. I also first assumed the module used the 220 device, but the chip marking says **10CX105YF780E5G**, so that is what Quartus must target.

# 2. Project 1: LED Blink

## 2.1 Aim

Make an LED blink at a visible rate using the on-board 100 MHz oscillator. This proves the whole flow works: writing Verilog, assigning pins, constraining timing, compiling, simulating and programming.

## 2.2 Hardware path

### Clock: oscillator to FPGA

*Figure 2: Clock path: U17 100 MHz oscillator to FPGA pin Y15 (CLKUSR) (see the Word journal)*

U17 is a SiT8918 100 MHz MEMS oscillator powered from 1.8VIO. Its output goes through series resistor R103 (33 Ω, which damps reflections on the fast edge) to FPGA pin **Y15**, the dual-purpose CLKUSR pin in Bank 2A. Because Bank 2A is powered at 1.8 V, the I/O standard is **1.8 V**.

The board also has an Si5345 PLL (U14), but its outputs are off until it is programmed over I²C through the MAX 10, so U17 is the simplest clock to use.

### LED: FPGA to LED D4

*Figure 3: LED path: FPGA AE10 through the MAX 10 to LED D4 (see the Word journal)*

FPGA pin **AE10** is the DATA0 configuration pin. On this module it is wired to MAX 10 pin N5, and the MAX 10 firmware passes it on to its pin B12 (net LED_FP_4), which drives LED D4 through R74 (470 Ω current-limiting resistor). The dashed arrow marks the part that happens inside the MAX 10 firmware, not in copper, so it depends on the firmware version.

**Table 3:** *Project 1 pin assignments*

| Signal | FPGA pin | Bank / standard | Where it goes |
|---|---|---|---|
| clk_usr | Y15 | 2A / 1.8 V | U17 100 MHz oscillator via R103 |
| led[0] | AE10 (DATA0) | 2A / 1.8 V | MAX 10 N5 → B12 → R74 → D4 |
| clk0 (unused) | AB16 | LVDS | Si5345 PLL output CLK0 |
| refclk_emif (unused) | L2 | LVDS | Reference clock |
| gxbl1d_refclk0/1, gxbl1c_refclk0/1 (unused) | R24, N24, W24, U24 | LVDS | Transceiver reference clocks |

My supervisor asked for all board clocks to be assigned, so the unused clock inputs are declared and given pins even though the design does not use them.

## 2.3 How I traced the pins

1. Searched the module schematic for the oscillator (U17) and followed its output net to the FPGA ball (Y15).
1. Searched for the LEDs (p.5) and followed LED_FP_4 back to the MAX 10 (B12), then found which FPGA pin reaches the MAX 10 (DATA0 on AE10 to N5).
1. Confirmed balls and nets in the hidden `RAW_m_TEI0006_REV04` sheet of the pinout spreadsheet.
1. Checked the bank voltage on the bank's power page to choose the I/O standard.

## 2.4 Code

**Listing 1:** *blink.v: LED blink with a counter as frequency divider*

```verilog
module blink #(
    parameter N = 27                 // LED toggles every 2^(N-1) clocks
) (
    input  wire clk_usr,             // Y15  - 100 MHz CLKUSR oscillator U17
    input  wire clk0,                // AB16 - Si5345 PLL output (not used)
    input  wire refclk_emif,         // L2   - (not used)
    input  wire gxbl1d_refclk0,      // R24  - transceiver ref clocks (not used)
    input  wire gxbl1d_refclk1,      // N24
    input  wire gxbl1c_refclk0,      // W24
    input  wire gxbl1c_refclk1,      // U24
    output wire [0:0] led            // AE10 - DATA0 -> MAX 10 -> LED
);
    reg [N-1:0] cnt = {N{1'b0}};     // free-running counter

    always @(posedge clk_usr)
        cnt <= cnt + 1'b1;           // +1 every 10 ns

    assign led[0] = cnt[N-1];        // top bit = divided clock

endmodule
```

### How it works

The design is a single N-bit counter that adds 1 on every rising edge of the 100 MHz clock. Each bit of a binary counter toggles at half the rate of the bit below it, so **bit k toggles every 2^k clock cycles**. Connecting the top bit `cnt[N-1]` to the LED turns the counter into a frequency divider:

**LED toggle time = 2^(N−1) / f_clk**

**Table 4:** *Effect of N on the blink rate*

| N | Toggle time (100 MHz) | Full blink period |
|---|---|---|
| 25 | 0.168 s | 0.34 s |
| 26 | 0.336 s | 0.67 s |
| **27 (used)** | **0.671 s** | **1.34 s** |
| 28 | 1.34 s | 2.68 s |
| 30 | 5.37 s | 10.7 s |

- `reg [N-1:0] cnt = {N{1'b0}};` declares the counter and gives it a power-up value of 0.
- `always @(posedge clk_usr)` means "on every rising clock edge". This describes flip-flops.
- `cnt <= cnt + 1'b1;` uses the **non-blocking** assignment `<=`, the correct choice for clocked logic: all flip-flops update together at the edge.
- `output wire [0:0] led` is a 1-bit **vector**, so it is written `led[0]`. I kept the name `led[0]` because the Assignment Editor rows already used it.
- For exact timings (e.g. 1 s on, 1 s off) a counter that compares against a value (`HALF_PERIOD = CLK_HZ`) and resets is better than a power-of-two bit.

### Timing constraints and pin file

**Listing 2:** *blink.sdc: timing constraints*

```tcl
create_clock -name clk_usr     -period 10.000 [get_ports clk_usr]
create_clock -name clk0        -period 10.000 [get_ports clk0]
create_clock -name refclk_emif -period 5.000  [get_ports refclk_emif]
derive_clock_uncertainty
set_false_path -to [get_ports {led[*]}]
# Project 2 adds:
set_false_path -from [get_ports btn]
```

`create_clock` tells the Timing Analyzer that clk_usr is 100 MHz (10 ns period). `set_false_path -to led` removes the "unconstrained output" warning: an LED does not need I/O timing.

**Listing 3:** *blink.qsf: device, configuration and pin assignments*

```tcl
set_global_assignment -name FAMILY "Cyclone 10 GX"
set_global_assignment -name DEVICE 10CX105YF780E5G
set_global_assignment -name TOP_LEVEL_ENTITY blink
set_global_assignment -name MIN_CORE_JUNCTION_TEMP 0
set_global_assignment -name MAX_CORE_JUNCTION_TEMP 100
set_global_assignment -name VERILOG_FILE blink.v
set_global_assignment -name SDC_FILE blink.sdc

# Configuration: needed so DATA0 (AE10) can be used as the LED pin
set_global_assignment -name STRATIXV_CONFIGURATION_SCHEME "ACTIVE SERIAL X4"
set_global_assignment -name USE_CONFIGURATION_DEVICE ON
set_global_assignment -name ACTIVE_SERIAL_CLOCK FREQ_100MHZ
set_global_assignment -name ENABLE_CONFIGURATION_PINS OFF
set_global_assignment -name ENABLE_BOOT_SEL_PIN OFF
set_global_assignment -name RESERVE_DATA0_AFTER_CONFIGURATION "USE AS REGULAR IO"

# Clocks (supervisor asked for all board clocks to be assigned)
set_location_assignment PIN_Y15  -to clk_usr
set_location_assignment PIN_AB16 -to clk0
set_location_assignment PIN_L2   -to refclk_emif
set_location_assignment PIN_R24  -to gxbl1d_refclk0
set_location_assignment PIN_N24  -to gxbl1d_refclk1
set_location_assignment PIN_W24  -to gxbl1c_refclk0
set_location_assignment PIN_U24  -to gxbl1c_refclk1
set_instance_assignment -name IO_STANDARD "1.8 V" -to clk_usr
set_instance_assignment -name IO_STANDARD LVDS    -to clk0
set_instance_assignment -name IO_STANDARD LVDS    -to refclk_emif
set_instance_assignment -name IO_STANDARD LVDS    -to gxbl1d_refclk0
set_instance_assignment -name IO_STANDARD LVDS    -to gxbl1d_refclk1
set_instance_assignment -name IO_STANDARD LVDS    -to gxbl1c_refclk0
set_instance_assignment -name IO_STANDARD LVDS    -to gxbl1c_refclk1

# LED
set_location_assignment PIN_AE10 -to led[0]
set_instance_assignment -name IO_STANDARD "1.8 V" -to led[0]
```

The Assignment Editor is just a table view of the `.qsf` file, so editing either one changes the other.

## 2.5 Simulation

**Listing 4:** *blink_tb.v: testbench*

```verilog
`timescale 1ns/1ps
module blink_tb;
    reg clk = 1'b0;
    always #5 clk = ~clk;            // 100 MHz

    wire [0:0] led;

    // N overridden to 4 so the LED toggles every 2^3 = 8 clocks
    blink #(.N(4)) dut (
        .clk_usr(clk), .clk0(1'b0), .refclk_emif(1'b0),
        .gxbl1d_refclk0(1'b0), .gxbl1d_refclk1(1'b0),
        .gxbl1c_refclk0(1'b0), .gxbl1c_refclk1(1'b0),
        .led(led)
    );

    initial #400 $finish;
endmodule
```

The testbench overrides N to 4, so instead of waiting 67 million clocks the LED toggles every 2^3 = **8 clocks**. In ModelSim I saw exactly this. Overriding a parameter is the standard way to make a slow design simulate quickly.

## 2.6 Problems and fixes

**Table 5:** *Project 1 problems and fixes*

| Problem | Cause | Fix |
|---|---|---|
| "Can't place multiple pins assigned to pin location AE10" | AE10 is the DATA0 configuration pin and is reserved by default | Configuration scheme Active Serial x4 and DATA0 set to "Use as regular I/O" |
| Testbench compiled into the design | blink_tb.v was listed as a VERILOG_FILE in the .qsf | Removed it: testbenches are for ModelSim only |
| "Unconstrained output" in Timing Analyzer | No timing requirement for the LED | `set_false_path -to [get_ports {led[*]}]` |
| Critical warning about CLKUSR | Quartus also uses CLKUSR to calibrate transceivers | Harmless: U17 is a free-running 100 MHz clock, which is what calibration needs |
| Pin tables not under "Resource Section" | Quartus Pro uses a different report layout | Fitter → Plan Stage → Input / Output Pins |

## 2.7 What I learned

> ✅ A counter is the simplest frequency divider (toggle time = 2^(N−1)/f). Pins are found by following nets through the schematic, and the I/O standard must match the bank's supply voltage. Dual-purpose configuration pins need extra settings before they can be used as normal I/O. On this module the LEDs are not wired straight to the FPGA: they pass through the MAX 10 firmware.

# 3. Project 2: Button-Controlled Blink Speed

## 3.1 Aim

Add push-button S4 so that each press switches the LED between a fast blink (N = 27, 0.67 s toggle) and a slow blink (N = 30, 5.37 s toggle).

## 3.2 Hardware path

*Figure 4: Button path: S4 on the carrier to FPGA pin AA13 (see the Word journal)*

S4 is on the carrier. R33 (12 kΩ) pulls the net USER_BTN2 up to 3.3 V, and pressing S4 shorts it to ground, so the button is **active-low**: released reads 1, pressed reads 0. The net leaves the carrier on J10 pin 154, which mates with module J2 pin 154, and arrives at MAX 10 pin B3 (MAX_IO8). The MAX 10 firmware passes it to its pin L4, which is wired to the FPGA's INIT_DONE pin **AA13**.

**Table 6:** *Project 2 added pin*

| Signal | FPGA pin | Standard | Path |
|---|---|---|---|
| btn | AA13 (INIT_DONE) | 1.8 V | S4 → USER_BTN2 → J10-154 = J2-154 → MAX 10 B3 ⇢ L4 → AA13 |

### How I traced it

- Carrier p.1: S4 drives USER_BTN2 with pull-up R33.
- Carrier p.3: USER_BTN2 is on J10 pin 154.
- Pinout spreadsheet `B2B` sheet: J10-154 ↔ J2-154. Sheet `RAW_m_TEI0006_REV04`: J2-154 = MAX_IO8 = U18 pin B3.
- Module p.22: MAX 10 pin L4 is the INIT_DONE net, which goes to FPGA AA13.

> ⚠️ **Firmware dependency:** the B3 → L4 link exists only inside the MAX 10 firmware, and Trenz documents differ between firmware versions. A quick hardware check is `assign led[0] = ~btn;`: the LED should light only while S4 is held.

## 3.3 Code

**Listing 5:** *blink.v with the S4 speed switch*

```verilog
module blink #(
    parameter N_FAST  = 27,   // toggles every 0.67 s
    parameter N_SLOW  = 30,   // toggles every 5.37 s
    parameter DB_BITS = 20    // ~10.5 ms debounce sample
) (
    input  wire clk_usr, clk0, refclk_emif,
    input  wire gxbl1d_refclk0, gxbl1d_refclk1, gxbl1c_refclk0, gxbl1c_refclk1,
    input  wire btn,          // AA13 INIT_DONE <- MAX 10 <- S4 (active-low)
    output wire [0:0] led     // AE10
);
    // 1. Blink counter (wide enough for the slow mode)
    reg [N_SLOW-1:0] cnt = {N_SLOW{1'b0}};
    always @(posedge clk_usr) cnt <= cnt + 1'b1;

    // 2. Two flip-flop synchroniser for the button
    reg [1:0] btn_sync = 2'b11;
    always @(posedge clk_usr) btn_sync <= {btn_sync[0], btn};

    // 3. Debounce + press detection + mode toggle
    reg [DB_BITS-1:0] db_cnt = {DB_BITS{1'b0}};
    reg btn_stable = 1'b1;
    reg slow_mode  = 1'b0;
    always @(posedge clk_usr) begin
        db_cnt <= db_cnt + 1'b1;
        if (&db_cnt) begin                         // every 2^20 clocks
            btn_stable <= btn_sync[1];
            if (btn_stable && !btn_sync[1])        // was 1, now 0 = pressed
                slow_mode <= ~slow_mode;           // toggle the mode
        end
    end

    // 4. Pick which counter bit drives the LED
    assign led[0] = slow_mode ? cnt[N_SLOW-1] : cnt[N_FAST-1];
endmodule
```

### Explanation, block by block

**1. Blink counter.** Same idea as Project 1, but 30 bits wide so both bit 26 (fast) and bit 29 (slow) exist.

**2. Two flip-flop synchroniser.** The button is not synchronised to the FPGA clock. If a flip-flop samples it exactly while it changes, the flip-flop can go **metastable** (an in-between value for a short time). Passing the signal through two flip-flops gives it a full clock cycle to settle, so `btn_sync[1]` is safe to use. It starts at `2'b11` because the released button reads 1.

**3. Debounce.** A mechanical button bounces for a few milliseconds. `db_cnt` is a 20-bit counter that rolls over every 2^20 × 10 ns ≈ **10.5 ms**. `&db_cnt` (AND of all bits) is true only on that one cycle, so the button is sampled about 95 times a second. Bounces shorter than 10.5 ms are never seen.

**4. Edge detection and toggle.** `btn_stable` holds the previous sample. The condition `btn_stable && !btn_sync[1]` means "was 1, now 0": the moment of pressing. Only then does `slow_mode <= ~slow_mode` flip the mode, so **one press = one change**. Holding the button does nothing more, and releasing it does not change the mode.

**5. Multiplexer.** `slow_mode ? cnt[N_SLOW-1] : cnt[N_FAST-1]` chooses which counter bit drives the LED.

### Constraints added

**Listing 6:** *Lines added to blink.qsf*

```tcl
# Added for Project 2 (button S4 -> MAX 10 -> INIT_DONE pin)
set_global_assignment -name ENABLE_INIT_DONE_OUTPUT OFF
set_location_assignment PIN_AA13 -to btn
set_instance_assignment -name IO_STANDARD "1.8 V" -to btn
```

INIT_DONE is a configuration output by default, so it must be turned off before AA13 can be an input. The `.sdc` gets `set_false_path -from [get_ports btn]` because a human button press has no timing requirement (Listing 2).

## 3.4 What I learned

> ✅ Any external input must be synchronised (two flip-flops) before use. Mechanical switches need debouncing, which can be done by sampling slowly. Acting on the **edge** of a signal (press) rather than its **level** (held) makes one press give exactly one action. A pull-up resistor makes a button active-low. Also, `[0:0]` declares a 1-bit vector while `[0]` selects bit 0 of a vector.

# 4. Project 3: SPI Through the Mating Board

## 4.1 Aim

Connect my supervisor's mating board to the carrier, send SPI signals from the FPGA through it, and check them on the oscilloscope. Along the way I had to understand the level shifter, fix a voltage mismatch, trace every signal across three boards, wire the power, and learn to measure correctly.

## 4.2 The mating board (Rev 2)

The schematic title block says "Trenz Mating Board". In report terms it is a **custom FMC mezzanine level-shifter board**: it plugs into the carrier's FMC connector and translates signals between the FPGA's 1.2 V I/O and the sensor's 3.3 V logic. My supervisor gave me two schematics; Rev 2 is the correct one for my board (Rev 3 had a 555 timer that Rev 2 does not).

**Table 7:** *Main parts of the mating board*

| Part | Function |
|---|---|
| J2 (ASP-134488-01) | FMC connector, plugs into carrier J6. Only signal pins are used: **no FMC power or ground pins are connected.** |
| IC2, IC3, IC4: TXB0108 | 8-bit level shifters. A side (VCCA = 1.2 V) faces the FPGA, B side (VCCB = 3.3 V) faces the sensor. |
| IC1: NCP114 (1.2 V) | Makes the 1.2 V for VCCA from +5 V |
| PS1: NCP114 (3.3 V) | Makes the 3.3 V for VCCB from +5 V |
| R1/R3/R5 (10 Ω), R2/R4/R6 (51 kΩ) | Series resistor and pull-down on each TXB0108 OE pin |
| J3 (7-pin header) | Pin 1 +5 V in, 2 = 3.3 V out, 3 = 1.2 V out, 4 GND, 5/6 UART RX/TX (3.3 V), 7 n.c. |
| J1A (FH50-50S) | 50-pin 0.5 mm FFC connector to the sensor |

### How the TXB0108 works

The datasheet title is "8-Bit Bidirectional Voltage-Level Translator with **Auto-Direction Sensing**". It has **no direction pin**, only OE. Each channel holds its outputs through weak (about 4 kΩ) drivers that an external driver can overpower, so whichever side is driven sets the direction. One-shot circuits detect each edge and switch on strong drivers for about 10 ns to speed up the edge (datasheet section 7.3.1). This is why one chip can carry sclk out to the sensor and sdata back in.

**OE (output enable):** high = translating; low = all A and B pins go to **three-state** (high impedance: the pin is connected to neither supply nor ground, as if the wire were cut). OE is referenced to VCCA: VIH ≥ 0.65 × 1.2 = 0.78 V, VIL ≤ 0.35 × 1.2 = 0.42 V (datasheet 5.3). On Rev 2 the 51 kΩ pull-downs hold OE low until the FPGA drives it high, so the shifters stay off during power-up.

> ⚠️ **Datasheet rules that affected my design:** pull-up or pull-down resistors on the data lines must be **greater than 50 kΩ** (section 7.3.5), so I must not enable the FPGA's weak pull-up on sdata. A-port input high must not exceed VCCI (section 5.3), and the absolute maximum on an A-port I/O is **VCCA + 0.5 V = 1.7 V** (section 5.1).

## 4.3 The 1.8 V versus 1.2 V problem

The FPGA pins that reach the FMC are in **Bank 2K**. A logic 1 from an FPGA output is the bank's supply voltage, VCCIO2K. On a stock carrier this is **1.8 V**, made by regulator U12:

**Vout = 0.6 V × (1 + R55 / R58) = 0.6 × (1 + 249 kΩ / 124 kΩ) ≈ 1.8 V**

But the TXB0108 A side runs at 1.2 V and its absolute maximum is 1.7 V, so 1.8 V from the FPGA would overdrive it. Coming back the other way, a 1.2 V logic 1 is barely above a 1.8 V input's threshold (about 1.17 V).

- **Setting the I/O standard to "1.2 V" in Quartus does not change the voltage.** It only tells Quartus what to expect; the carrier hardware sets the real VCCIO.
- **Connecting the grounds does not fix it either.** A common ground gives both boards the same 0 V reference; it does not lower a 1.8 V signal.
- The fix is in hardware: VCCIO2K must become 1.2 V (for example by changing R55 to about 124 kΩ, giving 0.6 × 2 = 1.2 V). My supervisor checked the board and confirmed the voltage was correct before I connected the mating board.

> ✅ **Lesson:** a constraint file describes the hardware; it cannot change it. Every interface must agree on logic voltage, and the datasheet's absolute maximum ratings decide what is safe.

## 4.4 Power and ground wiring

*Figure 5: Mating board power: two jumper wires from carrier J14 to mating board J3 (see the Word journal)*

The mating board needs only **+5 V**; it makes its own 1.2 V and 3.3 V. Because none of its FMC ground pins are connected, the ground must also be wired separately, otherwise the two boards would have no common reference. Carrier header **J14** (the CRUVI connector, 2 mm pitch) provides both:

**Table 8:** *Power wiring*

| From (carrier) | To (mating board) | Purpose |
|---|---|---|
| J14 pin 12 (5V) | J3 pin 1 (+5.0V) | Power for IC1 and PS1 |
| J14 pin 6 (GND) | J3 pin 4 (GND) | Common ground between the boards |
| (not connected) | J3 pins 2, 3 | These are regulator outputs: never feed power into them |
| (not connected) | J3 pins 5, 6 | UART to a PC through a 3.3 V USB-UART adapter: not needed for this test |

> ⚠️ J14 pin 5 is **AIN0** (a MAX 10 analog input), not ground. The "GND" next to J14 on the schematic belongs to the mounting hole. The only ground pin on J14 is pin 6.

## 4.5 Tracing the SPI signals

Each signal crosses four boards. I traced every hop with the method below, using sclk as the example:

**Table 9:** *Tracing method*

| Step | Where I looked | What I found (sclk) |
|---|---|---|
| 1 | Mating schematic, J1A | Pin 35 is net `sclk` |
| 2 | Mating schematic, IC2 | `sclk` is on B3 (pin 17); its partner A3 (pin 4) is `sclk_HSTL` |
| 3 | Mating schematic, J2-4 | `sclk_HSTL` is on FMC pin G27 |
| 4 | Carrier p.8, J6 | G27 is net B2K_LVDS19_P |
| 5 | Spreadsheet `CALC_CONN_TEIB0006_REV02` | B2K_LVDS19_P goes to J9-37 |
| 6 | Spreadsheet `B2B` | J9-37 mates with module J1-37 |
| 7 | Spreadsheet `RAW_m_TEI0006_REV04` | J1-37 = FPGA ball **D14** |

*Figure 6: sclk: FPGA D14 to sensor connector J1A pin 35 (see the Word journal)*

*Figure 7: sload (chip select): FPGA B15 to J1A pin 36 (see the Word journal)*

*Figure 8: sdata (MISO, input to the FPGA): J1A pin 34 to FPGA A12 (see the Word journal)*

*Figure 9: d_sdin (used for random data in Test C): FPGA C13 to J1A pin 31 (see the Word journal)*

*Figure 10: OE: FPGA A9 drives the level-shifter enable (see the Word journal)*

**Table 10:** *Complete SPI pin map (all Bank 2K, 1.2 V)*

| Signal | Dir. | FPGA | J1 = J9 | Carrier net | FMC | IC2 A → B | J1A / breakout |
|---|---|---|---|---|---|---|---|
| sclk | out | D14 | 37 | B2K_LVDS19_P | G27 | 4 → 17 | 35 |
| sload | out | B15 | 33 | B2K_LVDS21_N | H26 | 3 → 18 | 36 |
| sdata | in | A12 | 43 | B2K_LVDS23_P | H28 | 5 ← 16 | 34 |
| d_sdin | out | C13 | 49 | B2K_LVDS20_P | G30 | 7 → 14 | 31 |
| oe | out | A9 | 67 | B2K_LVDS4_P | G36 | pin 10 | – |

## 4.6 Continuity checks before power

With all power off, the Fluke 115 set to continuity (the `•)))` position, which beeps below a few ohms), I checked the wiring before applying power. A beep means connected. The meter cannot beep through a chip, so each side of IC2 is checked separately.

**Table 11:** *Continuity checks*

| Probe A | Probe B | Expected | What it proves |
|---|---|---|---|
| J3 pin 1 / 2 / 3 | J3 pin 4 | No beep | 5 V, 3.3 V and 1.2 V are not shorted to ground |
| IC2 pin 17 / 18 / 16 | Breakout 35 / 36 / 34 | Beep | Traces from IC2 through the FFC cable are good |
| IC2 pin 16 ↔ 17, 17 ↔ 18 | – | No beep | No shorts between neighbouring pins |
| IC2 pin 11 | J3 pin 4 | Beep | Confirms IC2 orientation (pin 11 = GND) |
| J14 pin 6 / pin 12 | J3 pin 4 / pin 1 | Beep | Jumper wires are on the right pins |
| J14 pin 12 | J3 pin 4 | No beep | 5 V and GND are not swapped |

IC2 pin 1 is marked by a dot on the package. TSSOP pins are numbered anticlockwise from pin 1 (1–10 down one side, 11–20 back up the other), so pin 17 sits opposite pin 4. On the FFC breakout, pin 50 (ground) is found by testing which end beeps to J3 pin 4.

## 4.7 Test A: continuous connection test

My first SPI design sent one 16-bit burst and stopped, which is hard to see on a scope. To test the wiring I wrote a design in which every line runs **continuously**: sclk at 1 MHz, sload as a 250 kHz square wave, and sdata sampled on every sclk rising edge, with the newest bit shown on the LED.

**Listing 7:** *spi_conn_test.v: continuous connection test*

```verilog
// =====================================================================
// spi_conn_test.v  -  Continuous SPI connection test
// Board : Trenz TEI0006 (Cyclone 10 GX) + TEIB0006 carrier
//         + Trenz Mating Board Rev 2 (TXB0108 level shifters)
//
// Unlike the 16-bit SPI master (which sends one burst and stops),
// this design runs CONTINUOUSLY so every line can be seen on a scope:
//
//   sclk_hstl  : free-running 1 MHz square wave        (never stops)
//   sload_hstl : 250 kHz square wave  (SLOAD_TOGGLE=1) -> proves the wire works
//                or held LOW forever  (SLOAD_TOGGLE=0) -> one endless SPI frame
//   sdata_hstl : sampled on EVERY rising sclk edge, forever
//   led[0]     : shows the last sampled sdata bit (live)
//   oe         : drives the TXB0108 OE pin high (Rev 2 has no 555 timer)
//
// Pins (all Bank 2K except the LED):
//   clk_usr    Y15   100 MHz oscillator U17
//   sclk_hstl  D14   -> FMC G27 -> IC2 A3/B3 (pin 4/17) -> J1A-35
//   sload_hstl B15   -> FMC H26 -> IC2 A2/B2 (pin 3/18) -> J1A-36
//   sdata_hstl A12   <- FMC H28 <- IC2 A4/B4 (pin 5/16) <- J1A-34
//   oe         A9    -> FMC G36 -> R1/R3/R5 -> IC2/IC3/IC4 pin 10
//   led[0]     AE10  -> MAX 10 -> LED (Bank 2A)
// =====================================================================
`timescale 1ns/1ps
module spi_conn_test #(
    parameter CLK_HZ       = 100_000_000,
    parameter SCLK_HZ      = 1_000_000,     // SPI clock frequency
    parameter SLOAD_TOGGLE = 1,             // 1 = square wave, 0 = held low
    parameter SLOAD_HZ     = 250_000        // only used when SLOAD_TOGGLE = 1
) (
    input  wire       clk_usr,      // 100 MHz
    output reg        sclk_hstl,    // SPI clock  (FPGA -> sensor)
    output reg        sload_hstl,   // chip select, active low (FPGA -> sensor)
    input  wire       sdata_hstl,   // MISO       (sensor -> FPGA)
    output reg        oe,           // level-shifter enable
    output wire [0:0] led           // AE10
);
    // ---------------------------------------------------------------
    // Derived constants: clocks per HALF period
    //   1 MHz   -> 100e6 / (2 * 1e6)   = 50   clocks high, 50 low
    //   250 kHz -> 100e6 / (2 * 250e3) = 200  clocks high, 200 low
    // ---------------------------------------------------------------
    localparam SCLK_HALF  = CLK_HZ / (2 * SCLK_HZ);
    localparam SLOAD_HALF = CLK_HZ / (2 * SLOAD_HZ);

    // ---------------------------------------------------------------
    // 1. Power-on reset: hold everything for 255 clocks after config
    // ---------------------------------------------------------------
    reg [7:0] por_cnt = 8'd0;
    wire      rst     = ~&por_cnt;          // 1 until por_cnt = 255
    always @(posedge clk_usr)
        if (rst) por_cnt <= por_cnt + 1'b1;

    // ---------------------------------------------------------------
    // 2. OE: enable the level shifters once reset is over
    //    (51k pull-downs on the mating board keep them off until then)
    // ---------------------------------------------------------------
    always @(posedge clk_usr)
        oe <= ~rst;

    // ---------------------------------------------------------------
    // 3. SCLK: free-running square wave, never stops
    //    sclk_rise = 1 for one clk_usr cycle when sclk goes 0 -> 1
    // ---------------------------------------------------------------
    reg [15:0] sclk_cnt  = 16'd0;
    reg        sclk_rise = 1'b0;
    always @(posedge clk_usr) begin
        sclk_rise <= 1'b0;
        if (rst) begin
            sclk_cnt  <= 16'd0;
            sclk_hstl <= 1'b0;                  // SPI mode 0 idles low
        end else if (sclk_cnt == SCLK_HALF - 1) begin
            sclk_cnt  <= 16'd0;
            sclk_hstl <= ~sclk_hstl;
            if (!sclk_hstl) sclk_rise <= 1'b1;  // it is about to go high
        end else begin
            sclk_cnt  <= sclk_cnt + 1'b1;
        end
    end

    // ---------------------------------------------------------------
    // 4. SLOAD (CS_n)
    //    SLOAD_TOGGLE = 1 : 250 kHz square wave so you can SEE the wire
    //    SLOAD_TOGGLE = 0 : held low = one never-ending SPI frame
    // ---------------------------------------------------------------
    reg [15:0] sload_cnt = 16'd0;
    always @(posedge clk_usr) begin
        if (rst) begin
            sload_cnt  <= 16'd0;
            sload_hstl <= 1'b1;                 // CS inactive during reset
        end else if (SLOAD_TOGGLE == 0) begin
            sload_hstl <= 1'b0;                 // always selected
        end else if (sload_cnt == SLOAD_HALF - 1) begin
            sload_cnt  <= 16'd0;
            sload_hstl <= ~sload_hstl;
        end else begin
            sload_cnt  <= sload_cnt + 1'b1;
        end
    end

    // ---------------------------------------------------------------
    // 5. SDATA: 2-FF synchroniser, then sample on every sclk rising edge
    //    shift_reg holds the last 16 bits received (visible in SignalTap
    //    or simulation); led[0] shows the newest bit.
    // ---------------------------------------------------------------
    reg [1:0]  sdata_sync = 2'b00;
    reg [15:0] shift_reg  = 16'd0;
    always @(posedge clk_usr) begin
        sdata_sync <= {sdata_sync[0], sdata_hstl};
        if (rst)
            shift_reg <= 16'd0;
        else if (sclk_rise)
            shift_reg <= {shift_reg[14:0], sdata_sync[1]};   // MSB first
    end

    assign led[0] = shift_reg[0];

endmodule
```

### How the code works

**Table 12:** *Test A code blocks*

| Block | What it does | Result on the scope |
|---|---|---|
| Parameters | `SCLK_HALF = 100 MHz / (2 × 1 MHz) = 50`, `SLOAD_HALF = 200` | Half-periods of 500 ns and 2 µs |
| 1. Power-on reset | `rst = ~&por_cnt` is 1 until an 8-bit counter reaches 255 (2.55 µs) | Outputs held in a safe state at start-up |
| 2. OE | `oe <= ~rst`: low during reset, then high forever | IC2 pin 10 steady at about 1.2 V |
| 3. SCLK | Counter flips sclk every 50 clocks, with no stop condition. `sclk_rise` pulses for one clock when sclk goes high. | Continuous 1 MHz, 50 % duty |
| 4. SLOAD | Same idea with 200 clocks per half (or held low if `SLOAD_TOGGLE = 0`) | Continuous 250 kHz, exactly 4 sclk cycles per sload cycle |
| 5. SDATA | 2-flip-flop synchroniser, then shifted into `shift_reg` on every `sclk_rise` | – |
| 6. LED | `led[0] = shift_reg[0]`, the newest sampled bit | On with pin 34 tied to 3.3 V, off with it tied to GND |

sdata is an **input**, so it never shows a waveform by itself: with nothing driving it, the TXB0108 just holds the last level. The LED is the only way to see what the FPGA actually received, which makes it the test for the input direction while the scope tests the outputs.

*Figure 11: Simulated waveforms of spi_conn_test.v at 100 MHz (sdata jumpered high from 9 to 13 µs) (see the Word journal)*

### Results on the oscilloscope

Scope settings: 1 MΩ input (not 50 Ω, which would load the weak TXB0108 outputs), probe and channel both 10×, DC coupling, 1 V/div, ground clip on breakout pin 50, trigger on the rising edge at 1.6 V.

- **sclk** on breakout pin 35: a continuous 1 MHz square wave was observed.
- **sload**: at first no signal appeared on pin 36. To find out whether the code or the hardware path was at fault, I swapped the two pins in the `.qsf` (sclk to B15, sload to D14), so the 250 kHz signal went out on pin 35's path.

*Figure 12: 250 kHz sload measured after the pin swap (left: 500 ns/div, the scope measures 250.0 kHz and a 4.000 µs period; right: 200 ns/div) (see the Word journal)*

The scope measured **250.0 kHz, period 4.000 µs**, exactly as designed, so the sload code is correct. On top of the square wave there are small spikes every 500 ns, one at each edge of the 1 MHz signal on the neighbouring wire. This is **crosstalk**: the two lines run side by side through IC2, the FFC cable and the breakout. The TXB0108 makes it visible because between edges it holds the line only through its weak 4 kΩ driver, so the neighbour's edge can push the line, which then recovers slowly (the curved tail after each spike, a time constant of roughly 4 kΩ × the cable and probe capacitance).

> ⚠️ **Still to check:** whether the 1 MHz signal appears on pin 36 after the swap. If it does, both paths work and the first failure was a measurement setup issue; if not, the pin-36 path (B15 → H26 → IC2 pins 3/18 → breakout 36) needs checking. Remember to swap the two pins back afterwards.

## 4.8 Test B: 16-bit SPI read

This is my original SPI master, updated for the Rev 2 board: every 100 µs it lowers sload, sends 16 clock pulses at 1 MHz, reads 16 bits of sdata (SPI mode 0, MSB first) and raises sload again.

**Listing 8:** *spi_master_rx.v: 16-bit receive-only SPI master*

```verilog
`timescale 1ns/1ps
// 16-bit SPI master, receive only. Mode 0 (sclk idles low, sample on rising edge), MSB first.
module spi_master_rx #(
    parameter CLK_HZ  = 100_000_000,
    parameter SCLK_HZ = 1_000_000,
    parameter NBITS   = 16
) (
    input  wire             clk,
    input  wire             rst,
    input  wire             start,      // 1-clock pulse starts one transfer
    input  wire             miso,       // sdata from the sensor
    output reg              sclk,
    output reg              cs_n,       // sload, active low
    output reg [NBITS-1:0]  data,       // received word
    output reg              done        // 1-clock pulse when data is valid
);
    localparam HALF = CLK_HZ / (2 * SCLK_HZ);   // 50 clocks = 500 ns

    localparam IDLE  = 2'd0,   // waiting for start
               SETUP = 2'd1,   // cs_n low, wait half a period before first edge
               XFER  = 2'd2,   // 16 sclk pulses
               HOLD  = 2'd3;   // wait half a period, then release cs_n

    reg [1:0]       state   = IDLE;
    reg [15:0]      cnt     = 16'd0;
    reg [5:0]       bit_cnt = 6'd0;
    reg [NBITS-1:0] shift   = {NBITS{1'b0}};

    // 2-FF synchroniser for the external input
    reg [1:0] miso_sync = 2'b00;
    always @(posedge clk) miso_sync <= {miso_sync[0], miso};

    initial begin
        sclk = 1'b0;
        cs_n = 1'b1;
        data = {NBITS{1'b0}};
        done = 1'b0;
    end

    always @(posedge clk) begin
        done <= 1'b0;
        if (rst) begin
            state   <= IDLE;
            sclk    <= 1'b0;
            cs_n    <= 1'b1;
            cnt     <= 16'd0;
            bit_cnt <= 6'd0;
        end else begin
            case (state)
            IDLE: begin
                sclk <= 1'b0;
                cs_n <= 1'b1;
                if (start) begin
                    cs_n    <= 1'b0;          // select the sensor
                    cnt     <= 16'd0;
                    bit_cnt <= 6'd0;
                    state   <= SETUP;
                end
            end

            SETUP: begin
                if (cnt == HALF - 1) begin
                    cnt   <= 16'd0;
                    state <= XFER;
                end else
                    cnt <= cnt + 1'b1;
            end

            XFER: begin
                if (cnt == HALF - 1) begin
                    cnt <= 16'd0;
                    if (!sclk) begin
                        sclk    <= 1'b1;                          // rising edge
                        shift   <= {shift[NBITS-2:0], miso_sync[1]}; // sample, MSB first
                        bit_cnt <= bit_cnt + 1'b1;                // bit count += 1
                    end else begin
                        sclk <= 1'b0;                             // falling edge
                        if (bit_cnt == NBITS)
                            state <= HOLD;                        // all 16 bits done
                    end
                end else
                    cnt <= cnt + 1'b1;
            end

            HOLD: begin
                if (cnt == HALF - 1) begin
                    cnt   <= 16'd0;
                    cs_n  <= 1'b1;            // release the sensor
                    data  <= shift;
                    done  <= 1'b1;
                    state <= IDLE;
                end else
                    cnt <= cnt + 1'b1;
            end
            endcase
        end
    end
endmodule
```

**Listing 9:** *spi_top.v for Test B*

```verilog
`timescale 1ns/1ps
module spi_top #(
    parameter CLK_HZ       = 100_000_000,
    parameter SCLK_HZ      = 1_000_000,
    parameter START_PERIOD = 10_000          // 100 us between transfers
) (
    input  wire       clk_usr,      // Y15
    output wire       sclk_hstl,    // D14 -> breakout 35
    output wire       sload_hstl,   // B15 -> breakout 36
    input  wire       sdata_hstl,   // A12 <- breakout 34
    output reg        oe,           // A9  -> IC2/3/4 pin 10
    output wire [0:0] led           // AE10
);
    reg [7:0] por_cnt = 8'd0;
    wire      rst     = ~&por_cnt;
    always @(posedge clk_usr) if (rst) por_cnt <= por_cnt + 1'b1;

    always @(posedge clk_usr) oe <= ~rst;

    reg [15:0] tick  = 16'd0;
    reg        start = 1'b0;
    always @(posedge clk_usr) begin
        start <= 1'b0;
        if (rst) tick <= 16'd0;
        else if (tick == START_PERIOD - 1) begin tick <= 16'd0; start <= 1'b1; end
        else tick <= tick + 1'b1;
    end

    wire [15:0] data;
    wire        done;
    spi_master_rx #(.CLK_HZ(CLK_HZ), .SCLK_HZ(SCLK_HZ), .NBITS(16)) u_spi (
        .clk(clk_usr), .rst(rst), .start(start), .miso(sdata_hstl),
        .sclk(sclk_hstl), .cs_n(sload_hstl), .data(data), .done(done)
    );

    assign led[0] = data[0];
endmodule
```

### State machine

**Table 13:** *SPI master states*

| State | What happens | Time |
|---|---|---|
| IDLE | sclk low, sload high, wait for `start` | Until the next 100 µs tick |
| SETUP | sload low, wait half a clock period before the first edge | 0.5 µs |
| XFER | Toggle sclk every 50 clocks. On each rising edge sample sdata into `shift` and add 1 to `bit_cnt`. After the 16th falling edge go to HOLD. | 16 µs |
| HOLD | Wait half a period, raise sload, copy `shift` to `data`, pulse `done` | 0.5 µs |

Expected on the scope (trigger on the falling edge of sload, 2 µs/div): sload low for **17 µs**, exactly **16** sclk pulses at 1 MHz inside it, flat lines between bursts, and bursts every **100 µs** (20 µs/div). With breakout pin 34 tied to 3.3 V the FPGA reads 0xFFFF and the LED is on; tied to GND it reads 0x0000 and the LED is off.

## 4.9 Test C: random data and loopback

To see real changing data rather than a constant, I extended the master to send as well as receive. Each transfer sends a new pseudo-random 16-bit word on the spare d_sdin line (breakout pin 31), generated by a linear feedback shift register (LFSR).

**Listing 10:** *spi_master.v: full-duplex SPI master*

```verilog
`timescale 1ns/1ps
// 16-bit full-duplex SPI master. Mode 0 (sclk idles low), MSB first.
//   MOSI changes on the FALLING edge, MISO is sampled on the RISING edge.
module spi_master #(
    parameter CLK_HZ  = 100_000_000,
    parameter SCLK_HZ = 1_000_000,
    parameter NBITS   = 16
) (
    input  wire             clk,
    input  wire             rst,
    input  wire             start,      // 1-clock pulse starts one transfer
    input  wire [NBITS-1:0] tx_data,    // word to send
    input  wire             miso,       // data in
    output reg              mosi,       // data out
    output reg              sclk,
    output reg              cs_n,       // active low
    output reg [NBITS-1:0]  rx_data,    // word received
    output reg              done        // 1-clock pulse at the end
);
    localparam HALF = CLK_HZ / (2 * SCLK_HZ);   // 50 clocks = 500 ns
    localparam IDLE = 2'd0, SETUP = 2'd1, XFER = 2'd2, HOLD = 2'd3;

    reg [1:0]       state    = IDLE;
    reg [15:0]      cnt      = 16'd0;
    reg [5:0]       bit_cnt  = 6'd0;
    reg [NBITS-1:0] tx_shift = {NBITS{1'b0}};
    reg [NBITS-1:0] rx_shift = {NBITS{1'b0}};
    reg [1:0]       miso_sync = 2'b00;
    always @(posedge clk) miso_sync <= {miso_sync[0], miso};

    initial begin
        mosi = 1'b0; sclk = 1'b0; cs_n = 1'b1; rx_data = {NBITS{1'b0}}; done = 1'b0;
    end

    always @(posedge clk) begin
        done <= 1'b0;
        if (rst) begin
            state <= IDLE; sclk <= 1'b0; cs_n <= 1'b1; mosi <= 1'b0;
            cnt <= 16'd0; bit_cnt <= 6'd0;
        end else begin
            case (state)
            IDLE: begin
                sclk <= 1'b0; cs_n <= 1'b1;
                if (start) begin
                    cs_n     <= 1'b0;
                    tx_shift <= tx_data;
                    mosi     <= tx_data[NBITS-1];     // first bit ready before 1st rising edge
                    cnt      <= 16'd0;
                    bit_cnt  <= 6'd0;
                    state    <= SETUP;
                end
            end
            SETUP: begin
                if (cnt == HALF - 1) begin cnt <= 16'd0; state <= XFER; end
                else cnt <= cnt + 1'b1;
            end
            XFER: begin
                if (cnt == HALF - 1) begin
                    cnt <= 16'd0;
                    if (!sclk) begin                                   // rising edge
                        sclk     <= 1'b1;
                        rx_shift <= {rx_shift[NBITS-2:0], miso_sync[1]};
                        bit_cnt  <= bit_cnt + 1'b1;
                    end else begin                                     // falling edge
                        sclk     <= 1'b0;
                        tx_shift <= {tx_shift[NBITS-2:0], 1'b0};
                        mosi     <= tx_shift[NBITS-2];                 // next bit
                        if (bit_cnt == NBITS) state <= HOLD;
                    end
                end else cnt <= cnt + 1'b1;
            end
            HOLD: begin
                if (cnt == HALF - 1) begin
                    cnt <= 16'd0; cs_n <= 1'b1; mosi <= 1'b0;
                    rx_data <= rx_shift; done <= 1'b1; state <= IDLE;
                end else cnt <= cnt + 1'b1;
            end
            endcase
        end
    end
endmodule
```

**Listing 11:** *spi_top.v for Test C: random data and loopback check*

```verilog
`timescale 1ns/1ps
// Top level: every 100 us send one RANDOM 16-bit word (LFSR) on d_sdin,
// read 16 bits from sdata, and check whether they match (loopback test).
module spi_top #(
    parameter CLK_HZ       = 100_000_000,
    parameter SCLK_HZ      = 1_000_000,
    parameter START_PERIOD = 10_000          // 100 us between transfers
) (
    input  wire       clk_usr,      // Y15
    output wire       sclk_hstl,    // D14 -> FMC G27 -> IC2 4/17  -> breakout 35
    output wire       sload_hstl,   // B15 -> FMC H26 -> IC2 3/18  -> breakout 36
    input  wire       sdata_hstl,   // A12 <- FMC H28 <- IC2 5/16  <- breakout 34
    output wire       d_sdin_hstl,  // C13 -> FMC G30 -> IC2 7/14  -> breakout 31 (random data out)
    output reg        oe,           // A9  -> FMC G36 -> IC2/3/4 pin 10
    output wire [0:0] led           // AE10: ON = received word matches sent word
);
    // Power-on reset
    reg [7:0] por_cnt = 8'd0;
    wire      rst     = ~&por_cnt;
    always @(posedge clk_usr) if (rst) por_cnt <= por_cnt + 1'b1;

    // Enable the level shifters
    always @(posedge clk_usr) oe <= ~rst;

    // Start pulse every 100 us
    reg [15:0] tick  = 16'd0;
    reg        start = 1'b0;
    always @(posedge clk_usr) begin
        start <= 1'b0;
        if (rst) tick <= 16'd0;
        else if (tick == START_PERIOD - 1) begin tick <= 16'd0; start <= 1'b1; end
        else tick <= tick + 1'b1;
    end

    // 16-bit LFSR: x^16 + x^14 + x^13 + x^11 + 1  -> new pseudo-random word each transfer
    reg [15:0] lfsr = 16'hACE1;                      // any non-zero seed
    wire       fb   = lfsr[15] ^ lfsr[13] ^ lfsr[12] ^ lfsr[10];
    always @(posedge clk_usr)
        if (start) lfsr <= {lfsr[14:0], fb};

    // Remember what was sent in this transfer
    reg [15:0] sent = 16'd0;
    always @(posedge clk_usr)
        if (start) sent <= lfsr;

    wire [15:0] rx_data;
    wire        done;

    spi_master #(.CLK_HZ(CLK_HZ), .SCLK_HZ(SCLK_HZ), .NBITS(16)) u_spi (
        .clk     (clk_usr),
        .rst     (rst),
        .start   (start),
        .tx_data (lfsr),
        .miso    (sdata_hstl),
        .mosi    (d_sdin_hstl),
        .sclk    (sclk_hstl),
        .cs_n    (sload_hstl),
        .rx_data (rx_data),
        .done    (done)
    );

    // Loopback check: LED on when the word read back equals the word sent
    reg match = 1'b0;
    always @(posedge clk_usr)
        if (done) match <= (rx_data == sent);

    assign led[0] = match;
endmodule
```

### How it works

- **LFSR:** a 16-bit shift register whose new input bit is the XOR of bits 15, 13, 12 and 10 (polynomial x^16 + x^14 + x^13 + x^11 + 1). Starting from 0xACE1 it gives 0x59C3, 0xB387, 0x670F, 0xCE1E… and repeats only after 65 535 words. It moves one step per transfer.
- **Sending (MOSI):** the first bit is placed on the line when sload goes low, and each following bit on a **falling** sclk edge, so the data is stable when the receiver samples on the **rising** edge (SPI mode 0).
- **Loopback check:** `sent` remembers the word sent; when `done` pulses, `match <= (rx_data == sent)`. With a jumper from breakout pin 31 to pin 34, every word sent is read straight back and the LED stays on. Without the jumper the LED is off.

*Figure 13: One 16-bit transfer sending 0xACE1 (from a cycle-accurate model of the code) (see the Word journal)*

Expected on the scope: CH1 on breakout pin 36 (sload, trigger on its falling edge), CH2 on pin 31 (d_sdin). While sload is low, CH2 shows 16 bit slots of 1 µs each, and the pattern is different in every burst. Pressing **Single** freezes one burst so the bits can be read and converted to hex.

## 4.10 Final project files

**Listing 12:** *Quartus settings and pins for Test C (key lines)*

```tcl
set_global_assignment -name FAMILY "Cyclone 10 GX"
set_global_assignment -name DEVICE 10CX105YF780E5G
set_global_assignment -name TOP_LEVEL_ENTITY spi_top
set_global_assignment -name MIN_CORE_JUNCTION_TEMP 0
set_global_assignment -name MAX_CORE_JUNCTION_TEMP 100

set_global_assignment -name VERILOG_FILE spi_top.v
set_global_assignment -name VERILOG_FILE spi_master.v
set_global_assignment -name SDC_FILE spi_conn_test.sdc

set_global_assignment -name STRATIXV_CONFIGURATION_SCHEME "ACTIVE SERIAL X4"
set_global_assignment -name USE_CONFIGURATION_DEVICE ON
set_global_assignment -name ACTIVE_SERIAL_CLOCK FREQ_100MHZ
set_global_assignment -name ENABLE_CONFIGURATION_PINS OFF
set_global_assignment -name ENABLE_BOOT_SEL_PIN OFF
set_global_assignment -name RESERVE_DATA0_AFTER_CONFIGURATION "USE AS REGULAR IO"

set_location_assignment PIN_Y15  -to clk_usr
set_instance_assignment -name IO_STANDARD "1.8 V" -to clk_usr
set_location_assignment PIN_AE10 -to led[0]
set_instance_assignment -name IO_STANDARD "1.8 V" -to led[0]

# Bank 2K - VCCIO2K must be 1.2 V in hardware
set_location_assignment PIN_D14 -to sclk_hstl
set_location_assignment PIN_B15 -to sload_hstl
set_location_assignment PIN_A12 -to sdata_hstl
set_location_assignment PIN_C13 -to d_sdin_hstl
set_location_assignment PIN_A9  -to oe
set_instance_assignment -name IO_STANDARD "1.2 V" -to sclk_hstl
set_instance_assignment -name IO_STANDARD "1.2 V" -to sload_hstl
set_instance_assignment -name IO_STANDARD "1.2 V" -to sdata_hstl
set_instance_assignment -name IO_STANDARD "1.2 V" -to d_sdin_hstl
set_instance_assignment -name IO_STANDARD "1.2 V" -to oe
```

**Listing 13:** *Timing constraints for the SPI tests*

```tcl
create_clock -name clk_usr -period 10.000 [get_ports clk_usr]
derive_clock_uncertainty
set_false_path -to   [get_ports {sclk_hstl sload_hstl d_sdin_hstl oe led[*]}]
set_false_path -from [get_ports sdata_hstl]
```

**Table 14:** *Compilation warnings for the SPI design (0 errors)*

| Quartus warning | Meaning | Action |
|---|---|---|
| clk_usr assigned to CLKUSR pin Y15 | Pin also used for transceiver calibration | None: harmless |
| Some pins have incomplete I/O assignments | Drive strength and slew left at defaults | None |
| 12 unused RX / TX channels | Transceivers not used | None |
| Found invalid Fitter assignments | Ignored Assignments showed only an internal "Create pin in top partition" for clk_usr | None: none of my pin assignments were ignored |

## 4.11 Problems and fixes

**Table 15:** *Project 3 problems and fixes*

| Problem | Cause | Fix |
|---|---|---|
| "Can't analyze file spi_conn_test.v – no such file" | Files saved in another folder or with a hidden `.txt` extension | Show file extensions in Explorer; keep .v, .sdc and .qsf in one folder; save with "All files" |
| Wrong device E6G picked in the wizard | E5G and E6G sit next to each other in the list | Set DEVICE 10CX105YF780E5G to match the chip |
| VERILOG_FILE lines missing from .qsf | Files not added to the project | Added the lines (or Project → Add/Remove Files) |
| ModelSim "vlog-7 Failed to open spi_conn_test_tb.v" | Testbench not in the ModelSim working folder | File → Change Directory, recreate the file there |
| Waves looked flat in ModelSim | Zoomed in to about 250 ns | Zoom Full (F); set the timeline units to µs |
| sload not seen on pin 36 | Under investigation | Pin-swap test showed the sload code is correct (Section 4.7) |
| Spikes on sload | Crosstalk from the neighbouring 1 MHz line, weak TXB0108 hold | Short ground clip, probe at IC2 to compare, 20 MHz bandwidth limit |

## 4.12 What I learned

> ✅ A level shifter needs the correct supply on both sides, and the FPGA bank voltage is set by hardware, not by the Quartus I/O standard. Signals can be traced across several boards by following net names and connector pin numbers, and board-to-board connectors mate pin for pin. Before powering anything: check for shorts and check wiring with continuity, measure supply voltages, and only then program. On the scope: 1 MΩ input with a 10× probe, ground clip only on ground and as short as possible, and trigger on the signal that marks the start of an event. A continuous test pattern is easier to debug than a single burst, and an LED is a simple way to see what an input pin receives. Swapping two signals between pins is a quick way to tell a code problem from a wiring problem.

# 5. Summary and Next Steps

**Table 16:** *Project status*

| Project | Status | Main skills |
|---|---|---|
| 1. LED blink | Working on the board, simulated in ModelSim | Quartus flow, pin and timing constraints, counter divider, schematic tracing |
| 2. Button speed switch | Working on the board | Synchroniser, debounce, edge detection, pull-up / active-low input |
| 3. SPI via mating board | sclk 1 MHz and sload 250 kHz measured on the scope; 16-bit and random-data tests ready | Level shifting, voltage domains, multi-board tracing, continuity checks, oscilloscope use |

### Next steps

- Confirm the 1 MHz signal on pin 36 after the swap test, then swap the pins back.
- Capture Test B (16 pulses, 17 µs sload) and Test C (random words, loopback LED on) on the scope and add the screenshots here.
- Find out the sensor part number. The signal names (sclk, sdata, sload, CDS and ADC clocks, 8-bit DataOut) look like a CCD signal processor, which would make sdata bidirectional, and I would then change it to an `inout`.
- Use the UART on J3 to send SPI results to a PC.

# Appendix A: All Pins Used

**Table 17:** *Every FPGA pin used in this journal*

| Signal | FPGA pin | Bank | I/O standard | Connects to | Project |
|---|---|---|---|---|---|
| clk_usr | Y15 | 2A | 1.8 V | U17 100 MHz oscillator | 1, 2, 3 |
| led[0] | AE10 | 2A | 1.8 V | MAX 10 N5 → B12 → D4 | 1, 2, 3 |
| btn | AA13 | 2A | 1.8 V | S4 via MAX 10 B3 → L4 | 2 |
| sclk_hstl | D14 | 2K | 1.2 V | FMC G27 → IC2 → breakout 35 | 3 |
| sload_hstl | B15 | 2K | 1.2 V | FMC H26 → IC2 → breakout 36 | 3 |
| sdata_hstl | A12 | 2K | 1.2 V | Breakout 34 → IC2 → FMC H28 | 3 |
| d_sdin_hstl | C13 | 2K | 1.2 V | FMC G30 → IC2 → breakout 31 | 3 (Test C) |
| oe | A9 | 2K | 1.2 V | FMC G36 → IC2/3/4 OE | 3 |
| clk0 and transceiver ref clocks | AB16, L2, R24, N24, W24, U24 | – | LVDS | Assigned but unused | 1 |

## Expected measurements

**Table 18:** *Voltages to expect*

| Point | Expected |
|---|---|
| J3 pin 1 / 2 / 3 (mating board) | 5.0 V / 3.3 V / 1.2 V |
| VCCIO2K (C59/C60 on carrier) | 1.2 V |
| IC2 pin 10 (OE) | About 1.2 V, steady |
| IC2 pins 3, 4 (A side) | 0 to 1.2 V square waves |
| Breakout 35, 36 (B side) | 0 to 3.3 V square waves |
