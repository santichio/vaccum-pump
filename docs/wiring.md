# Wiring

Hookup for the vacuum station: Raspberry Pi Pico WH, SSD1306 OLED, controls, and two low-side MOSFET pump channels.

Pin assignments come from [context.md](./context.md). Board specs: [raspberry-pi-pico-wh.md](./raspberry-pi-pico-wh.md), [ssd1306-oled.md](./ssd1306-oled.md).

> [!WARNING]
> Keep mains inside the closed 5 V charger. Pico GPIO is 3.3 V, not 5 V tolerant. Every LED needs a series resistor. Fit the MOSFET gate pull-downs before the pumps. A reversed flyback diode shorts the 5 V rail when PWM turns on.

## Build order

| Stage | What you wire | Power | Test |
|-------|----------------|-------|------|
| **A** | Pico, OLED, buttons, encoder, LEDs | Pico USB only | `hw_check.py` in [context.md](./context.md#9-breadboard-check-no-pump--hw_checkpy) |
| **B** | USB-C sink, MTS-102, polyfuse, bulk cap, SS14 into VSYS | 5 V charger, pumps **off** | Meter 5 V and VSYS |
| **C** | Pump 1 MOSFET channel | 5 V, PWM off until the channel is complete | Short dry run, then motor |
| **D** | Pump 2 | Same as C | Same as C |

Do not skip stages. Stage A needs no 5 V rail and no MOSFETs.

## Diagrams

Complete pin map, power path, both pump channels, and the netlist:

![Complete vacuum station wiring: power path, Pico WH pin map, OLED encoder buttons LEDs, two MOSFET pump channels](./photos/wiring-complete.png)

Vector: [photos/wiring-complete.svg](./photos/wiring-complete.svg).

Breadboard placement on an 830-point board (Pico in columns **C** and **H**, rows **1–20**, USB off the top):

![830-point breadboard map with Pico WH in rows 1–20 and zones for OLED, buttons, LEDs, encoder, pot, and two MOSFET channels](./photos/wiring-breadboard.png)

Vector: [photos/wiring-breadboard.svg](./photos/wiring-breadboard.svg).

```mermaid
flowchart TB
    AC[100–240 VAC] --> CHG[5 V 3 A USB-C charger]
    CHG --> SINK[USB-C sink<br/>5.1 kΩ on CC1/CC2]
    SINK --> SW[MTS-102]
    SW --> F[polyfuse 2.5 A]
    F --> RAIL[+5 V rail<br/>470 µF + 100 nF]
    RAIL --> DSYS[SS14]
    DSYS --> VSYS[Pico VSYS pin 39]
    RAIL --> P1[Pump 1 + SS14 + 100 nF]
    RAIL --> P2[Pump 2 + SS14 + 100 nF]
    P1 --> Q1[Q1 AO3400A / IRLZ44N]
    P2 --> Q2[Q2 AO3400A / IRLZ44N]
    Q1 --> GND((GND))
    Q2 --> GND
    PICO[Pico WH] --- VSYS
    PICO -- GP20 PWM --> Q1
    PICO -- GP21 PWM --> Q2
    PICO -- GP4/GP5 I2C --> OLED[SSD1306]
    PICO -- GP10/11/12 --> ENC[EC11]
    PICO -- GP13/GP14 --> BTN[Start / Back]
    PICO -- GP15/GP16 --> LEDS[Red / Green LED]
```

## Wire colours

Use this if you have a mixed jumper kit. Labels on the breadboard beat colour if they disagree.

| Colour | Net |
|--------|-----|
| Red | +5 V rail |
| Orange | 3.3 V from Pico pin 36 |
| Black | GND |
| Green | OLED SDA · GP4 · pin 6 |
| Blue | OLED SCL · GP5 · pin 7 |
| Yellow | Encoder A · GP10 · pin 14 |
| White | Encoder B · GP11 · pin 15 |
| Grey | Encoder SW, START, BACK |
| Purple | Pump PWM / MOSFET gates |
| Pink | Red LED |
| Green (LED run) | Green LED |

22 AWG (or JST-PH 2-pin) for the pumps. Dupont jumpers for signals.

## Master netlist

Firmware uses **GP** numbers. Header numbers are the 1–40 pins with USB at the top.

### Power

| From | To | Notes |
|------|----|-------|
| USB-C sink VBUS | MTS-102 center | 5 V from the charger |
| MTS-102 one outer pin | polyfuse | Meter which throw is ON |
| polyfuse | +5 V rail | Left `+` rail on the breadboard |
| USB-C sink GND | GND rail | Both blue rails, jumpered together |
| 470 µF `+` and 100 nF | +5 V rail | Electrolytic stripe is **−** |
| 470 µF `−` and 100 nF | GND | Close to the pump wiring |
| SS14 anode | +5 V rail | |
| SS14 cathode (stripe) | Pico **pin 39 VSYS** | Stripe toward the Pico |
| Pico **pin 36 3V3** | 3.3 V rail | Right `+` rail. OLED, encoder module, pot |
| Pico **pin 38 GND** (and 3, 8, 13, 18, 23, 28) | GND rails | Use several GND pins |

> [!IMPORTANT]
> Leave **VBUS pin 40** open. Feeding the 5 V rail into VBUS back-powers USB. VSYS through the SS14 is the external-supply pin.

> [!IMPORTANT]
> Most 830-point boards **split** the + and − rails at mid-board. Jumper each rail across that gap, or feed 3.3 V and GND on both halves. Do not join 5 V and 3.3 V.

### OLED — GM009605, pin 1 left, display facing you

| OLED | Pico | GP |
|------|------|----|
| 1 GND | pin 38 GND | — |
| 2 VDD | pin 36 3V3 | — |
| 3 SCK (SCL) | pin 7 | GP5 |
| 4 SDA | pin 6 | GP4 |

SCK on this board is I2C SCL. Address **0x3C**. Full pinout: [ssd1306-oled.md](./ssd1306-oled.md).

### Encoder

**Bare EC11** (5 pins, no PCB):

| EC11 | Pico | GP |
|------|------|----|
| A (one outer of the 3-pin row) | pin 14 | GP10 |
| C (middle of the 3-pin row) | GND | — |
| B (other outer) | pin 15 | GP11 |
| SW (either of the 2-pin row) | pin 16 | GP12 |
| SW (other) | GND | — |

If counts run backwards, swap A and B.

**KY-040 module** (GND, +, SW, DT, CLK):

| Module | Pico | GP |
|--------|------|----|
| GND | GND | — |
| + | pin 36 3V3 | — |
| SW | pin 16 | GP12 |
| DT | pin 15 | GP11 |
| CLK | pin 14 | GP10 |

Power the module from **3V3**, never 5 V.

### Buttons

| Button | Pico | GP | Other leg |
|--------|------|----|-----------|
| START / Confirm | pin 17 | GP13 | GND |
| BACK / Cancel | pin 19 | GP14 | GND |

12×12 tactile switches have four legs: two pairs, each pair internally shorted. Take one leg from each pair. Firmware uses the internal pull-up; pressed reads `0`.

### LEDs

| LED | Pico | GP | Wiring |
|-----|------|----|--------|
| Red | pin 20 | GP15 | GP15 → 150 Ω → anode → cathode → GND |
| Green | pin 21 | GP16 | GP16 → 150 Ω → anode → cathode → GND |

Long lead is the anode. Flat on the body is the cathode. GPIO max 12 mA; 150 Ω is about 9 mA for a red LED. If the green LED is a bright InGaN type (Vf ≈ 3.0 V), 47 Ω is acceptable — measure Vf first. Set `USE_LEDS = False` in `hw_check.py` until the resistors are in.

### Optional 10-turn pot

| Pot | Pico | GP |
|-----|------|----|
| Pin 1 | pin 36 3V3 | — |
| Pin 2 wiper | pin 32 | GP27 |
| Pin 3 | pin 33 AGND | — |

Tie AGND to GND at the Pico. If the knob feels backwards, swap pins 1 and 3. Enable with `USE_POT = True` in `hw_check.py`.

### Pump channels

Each channel is identical. PWM is 20 kHz. Firmware caps duty at 80 % until the bench test in [context.md](./context.md#8-pump-bench-test-power-bench) allows 100 %.

| Channel | Pico | GP | PWM |
|---------|------|----|-----|
| Pump 1 gate | pin 26 | GP20 | slice 2A |
| Pump 2 gate | pin 27 | GP21 | slice 2B |

Per channel:

| Connection | Detail |
|------------|--------|
| Motor + | +5 V rail |
| Motor − | MOSFET drain |
| SS14 flyback | Cathode (stripe) on motor + / +5 V; anode on motor − / drain |
| 100 nF ceramic | Across the motor terminals, at the MOSFET |
| MOSFET source | GND |
| Gate resistor | GPIO → 100 Ω → gate |
| Gate pull-down | Gate → 10 kΩ → GND (source) |

```mermaid
flowchart LR
    GPIO[GP20 or GP21] --> RG[100 Ω]
    RG --> G[Gate]
    G --> RPD[10 kΩ] --> GND((GND))
    V5[+5 V] --> MP[Motor +]
    MP --- MOT[Pump]
    MOT --- MN[Motor −]
    MN --> D[Drain]
    S[Source] --> GND
    FB[SS14 stripe to +5 V] -.across.- MOT
    SN[100 nF] -.across.- MOT
```

**IRLZ44N** (TO-220, printing toward you, pins down): left **G**, centre **D**, right **S**. The metal tab is drain — keep it off other nets. Easier on a breadboard. At 3.3 V gate it is on, with higher Rds(on) than at 5 V; keep stall tests ≤ 2 s.

**AO3400A** (SOT-23, pin-1 mark): pin 1 **G**, pin 2 **S**, pin 3 **D**. Preferred electrically at 3.3 V gate. Needs a SOT-23-to-DIP adapter on the breadboard; fine on perfboard later.

> [!CAUTION]
> Flyback stripe to **+5 V**. Stripe to drain puts the diode across the rail when the MOSFET turns on.

## Pico on the breadboard

Hold the Pico with USB at the top. Physical pin 1 (GP0) is top-left.

Seat it across the trough:

- **C1** = pin 1 (GP0)
- **H1** = pin 40 (VBUS) — leave unused
- Rows **1–20** are the Pico
- Left header (pins 1–20) is column **C**
- Right header (pins 21–40) is column **H**

Same row, columns A/B/D/E are the left pin. F/G/I/J are the right pin.

| Breadboard row | Column C (left) | Column H (right) |
|----------------|-----------------|------------------|
| 1 | pin 1 GP0 | pin 40 VBUS — leave open |
| 2 | pin 2 GP1 | pin 39 VSYS ← SS14 |
| 3 | pin 3 GND | pin 38 GND |
| 5 | pin 5 GP3 | pin 36 3V3 → right + rail |
| 6 | pin 6 GP4 OLED SDA | pin 35 ADC_VREF |
| 7 | pin 7 GP5 OLED SCL | pin 34 GP28 |
| 8 | pin 8 GND | pin 33 AGND |
| 9 | pin 9 GP6 | pin 32 GP27 pot |
| 10 | pin 10 GP7 | pin 31 GP26 Phase 2 |
| 14 | pin 14 GP10 ENC A | pin 27 GP21 pump 2 |
| 15 | pin 15 GP11 ENC B | pin 26 GP20 pump 1 |
| 16 | pin 16 GP12 ENC SW | pin 25 GP19 |
| 17 | pin 17 GP13 START | pin 24 GP18 |
| 19 | pin 19 GP14 BACK | pin 22 GP17 |
| 20 | pin 20 GP15 LED red | pin 21 GP16 LED green |

Suggested component rows (below the Pico):

| Rows | Parts |
|------|-------|
| 21–24 | OLED |
| 26–28 | START |
| 30–32 | BACK |
| 34–38 | LEDs + 150 Ω |
| 40–44 | Encoder |
| 46–48 | Optional pot |
| 50–56 | Q1 pump 1 |
| 57–63 | Q2 pump 2 |

## Stage A - UI on USB

No 5 V rail. No MOSFETs. No pumps. Power from the Pico micro-USB.

1. Seat the Pico in C1 / H1. USB hangs off the top.
2. Bridge both GND rails. Jumper **H5** (3V3) to the **right +** rail. Jumper **H3** (GND) to a blue rail. Bridge the rail split if your board has one.
3. OLED: GND, VDD, SCK, SDA into rows 21–24, jumpers to H3/H5/C7/C6. Follow the silkscreen **GND · VDD · SCK · SDA**.
4. START: one pair to **C17** (GP13), the other to GND.
5. BACK: **C19** (GP14) and GND.
6. Red LED: **C20** → 150 Ω → anode; cathode to GND.
7. Green LED: **H20** (pin 21 / GP16) → 150 Ω → anode; cathode to GND.
8. Encoder as in the netlist, commons to GND. Module `+` to 3V3 only.

Continuity, power off:

- 3V3 rail is not shorted to GND
- OLED VDD is on 3V3, not 5 V
- Each LED has its resistor

Power on USB, then [context.md §9](./context.md#9-breadboard-check-no-pump--hw_checkpy):

1. Hold BOOTSEL, plug USB, copy the Pico W MicroPython UF2.
2. `mpremote mip install ssd1306`
3. `mpremote run hw_check.py`

| Check | Expected |
|-------|----------|
| I2C scan | `['0x3c']` |
| OLED | `HW CHECK` and live values |
| START / BACK / encoder click | 0 → 1 while pressed |
| Encoder turn | ENC counts one way, the other way down |
| LEDs | Green blinks; red on while any button is down |

Empty I2C scan: pin order, GND/VDD swapped, or VDD not on 3V3. Do not add extra I2C pull-ups until that is ruled out.

## Stage B - 5 V rail and VSYS

Pumps still disconnected. MOSFET gates still open.

1. USB-C sink: 5.1 kΩ from CC1 to GND and CC2 to GND so a charger enumerates as a 5 V sink.
2. VBUS on the sink → MTS-102 **center**. One outer pin → 2.5 A polyfuse → left **+** rail.
3. Sink GND → GND rail.
4. 470 µF / 16 V on the 5 V rail, stripe to GND, plus 100 nF in parallel, near where the pumps will sit.
5. SS14: anode on the 5 V rail, **stripe on H2** (VSYS pin 39).

Switch **off**. Plug the charger. Then:

| Meter | Expect |
|-------|--------|
| 5 V rail to GND, switch off | ~0 V |
| 5 V rail to GND, switch on | ~5.0 V |
| VSYS pin 39 to GND, switch on | ~4.6–5.0 V (one Schottky drop) |
| 3V3 pin 36 to GND | ~3.3 V |
| 5 V rail to 3V3 | not 0 Ω |

USB for serial can go in after those readings. The SS14 and the Pico’s on-board VBUS diode OR the two 5 V sources.

## Stage C - Pump 1

Order: pull-down, gate resistor, MOSFET, flyback, snubber, then the motor.

IRLZ44N example in rows 50–56, column A:

| Row / hole | Part |
|------------|------|
| A51 | Gate. 10 kΩ from A51 to GND. 100 Ω from **H15** (GP20, pin 26) to A51 |
| A52 | Drain. Motor −, flyback anode, one side of 100 nF |
| A53 | Source to GND |
| 5 V rail | Motor +, flyback **stripe**, other side of 100 nF |

1. Fit the 10 kΩ pull-down. Confirm gate is 0 V to GND with the Pico running and GP20 not driven as an output yet.
2. Fit the 100 Ω, then the MOSFET. Source must read 0 Ω to GND.
3. Fit the SS14 (stripe to +5 V) and the 100 nF.
4. Diode-mode: red probe on drain, black on +5 V — you should see a Schottky drop (~0.3 V). Reverse the probes — open. A drop with black on drain means the flyback is backwards; fix it before the motor.
5. Mark the motor **+** from Test B in [context.md](./context.md#8-pump-bench-test-power-bench). Motor + to 5 V, − to drain. Prefer a JST-PH so the pump unplugs.

First run: PWM off (GP20 low). The pump must stay still. Then a low duty pulse, 1–2 s. Then the stall bound from the bench test, ≤ 2 s.

## Stage D - Pump 2

Same as Stage C on rows 57–63. Gate from **H14** (GP21, pin 27). Own flyback, snubber, 100 Ω, and 10 kΩ.

## First-power checklist

Work down this list once. Tick on paper.

- [ ] VBUS pin 40 open
- [ ] VSYS pin 39 through SS14, stripe on the Pico
- [ ] OLED / encoder / pot on 3V3, never 5 V
- [ ] Both GND rails common, rail splits jumpered
- [ ] 5 V rail and 3.3 V rail isolated
- [ ] LED resistors in series
- [ ] Each gate has 10 kΩ to GND **before** the motor is fitted
- [ ] Each flyback stripe on +5 V
- [ ] Electrolytic stripe on GND
- [ ] Motor + matches the original red lead
- [ ] `hw_check.py` I2C scan is `0x3c` before any PWM

## Troubleshooting

| Symptom | Likely cause |
|---------|----------------|
| I2C scan empty | OLED pin order, VDD on 5 V, missing GND, SDA/SCL swapped |
| OLED lit, garbage | Wrong I2C freq is rare; check `addr=0x3C` and SCK=SCL |
| Button stuck at 1 | Legs are the internally shorted pair; move one jumper to the other pair |
| Encoder skips / wrong way | Swap A/B; add 10 nF from A and B to GND if it bounces |
| LED dark | Resistor missing from the anode path, LED reversed, `USE_LEDS = False` |
| Pico resets when a pump starts | Bulk cap missing or far from the motor; 5 V charger below 3 A; duty too high |
| Pump runs at boot | Gate pull-down missing or not on the gate-source net |
| Pump silent, MOSFET hot | Flyback reversed, or motor stalled |
| 5 V collapses when PWM rises | Flyback reversed, or both motors stalled into a 1 A charger |
| Wi-Fi drops when pumps run | 100 nF snubber missing; keep motor wires short and away from the antenna end |

Do not wire **GP23, GP24, GP25, GP29** — those belong to the wireless chip. The user LED is `machine.Pin("LED")`, not GP25.

## Phase 2 - leave free

| Pico | GP | Later |
|------|----|-------|
| pin 31 | GP26 / ADC0 | XGZP6847A pressure |
| pin 32 | GP27 / ADC1 | 10-turn pot, or unused if the encoder is the UI |

Current sense (INA219) is I2C; it can share GP4/GP5 with the OLED at a different address.
