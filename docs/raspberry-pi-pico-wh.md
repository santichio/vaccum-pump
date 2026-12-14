# Raspberry Pi Pico WH

First-generation wireless Pico with **pre-soldered headers**. Same silicon and edge pinout as **Pico W**. SKU **SC0919**. This board is the controller in [context.md](./context.md).

## Pinout

Official Raspberry Pi Pico W / Pico WH pinout (USB at the top). Pico WH adds headers and a keyed 3-pin SWD connector; the GPIO map is unchanged.

![Raspberry Pi Pico W / Pico WH pinout diagram](./photos/pico-w-pinout.png)

Source: [Raspberry Pi Pico W A4 pinout (PDF)](https://datasheets.raspberrypi.com/picow/PicoW-A4-Pinout.pdf), rendered into `photos/pico-w-pinout.png`. Raspberry Pi documentation is [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/).

Hold the board with the micro-USB port at the top. Physical pin **1** (GP0) is top-left. Pins **1–20** run down the left edge; pins **21–40** run up the right edge, with **VBUS** at top-right. Firmware uses **GP** numbers, not the 1–40 header numbers.

## Specifications

| Item | Value |
|------|--------|
| SKU / MPN | SC0919 |
| Family | Pico 1, wireless, headers fitted |
| MCU | RP2040 |
| CPU | Dual-core Arm Cortex-M0+, up to 133 MHz |
| SRAM | 264 kB on-chip |
| Flash | 2 MB QSPI on board |
| Wireless | Infineon CYW43439, 2.4 GHz 802.11n Wi-Fi, Bluetooth 5.2, on-board antenna |
| GPIO | 26 multifunction pins, 3.3 V logic |
| ADC | 3 external 12-bit channels (GP26 / GP27 / GP28) |
| Peripherals | 2× UART, 2× SPI, 2× I2C, 16 PWM channels |
| PIO | 8 state machines (2 blocks) |
| USB | Micro-USB, USB 1.1 device and host |
| Debug | 3-pin SWD, keyed JST-style connector (headers boards) |
| Input voltage | 1.8–5.5 V DC on VSYS; ~5 V on VBUS from USB |
| 3V3(OUT) load | Keep under 300 mA |
| Operating temperature | −20 °C to +70 °C (Pico W / WH) |
| PCB size | 21 mm × 51 mm |
| Headers | 2.54 mm (0.1 in) pitch, pre-soldered; 2× 20 pins |
| Overall height | About 12.9 mm with headers |
| Castellated edges | No (Pico W only) |
| Programming | UF2 drag-and-drop (BOOTSEL), MicroPython, C/C++ SDK |

Pico WH matches Pico W electrically. Differences vs Pico W: fitted headers, JST SWD instead of three through-hole pads, no castellated module edges.

## Power and control pins

| Pin | Name | Role |
|-----|------|------|
| 40 | VBUS | USB 5 V (0 V if USB unpowered) |
| 39 | VSYS | Main system rail, 1.8–5.5 V in. ~5 V out through a diode when USB-powered |
| 38 | GND | Ground |
| 37 | 3V3_EN | SMPS enable; pull low to shut down 3.3 V |
| 36 | 3V3(OUT) | Regulated 3.3 V for peripherals |
| 35 | ADC_VREF | ADC reference |
| 33 | AGND | Analog ground (use with ADC / pot) |
| 30 | RUN | Reset when driven low |

GPIO is **not 5 V tolerant**. Power OLED, encoder, and pot from **3V3**, never VBUS.

This project feeds VSYS from the 5 V rail through an SS14, as in [context.md](./context.md). Hookup: [wiring.md](./wiring.md).

## Pins used on the board (do not wire)

On Pico W / WH these RP2040 GPIOs serve the wireless chip. They are not on the 40-pin header as free I/O.

| GPIO | Function |
|------|----------|
| GP23 | Wireless power on (WL_ON) |
| GP24 | Wireless SPI data / IRQ |
| GP25 | Wireless SPI chip select |
| GP29 | Wireless SPI clock; also ADC3 (VSYS/3) |

The user LED is **WL_GPIO0** on the CYW43439, not GP25. In the C SDK use `CYW43_WL_GPIO_LED_PIN`. In MicroPython use `machine.Pin("LED")` or the `cyw43` LED pin.

## Header pin table

Default UART / I2C / SPI labels match the official diagram.

### Left edge (USB at top)

| Pin | Name | Default functions |
|-----|------|-------------------|
| 1 | GP0 | UART0 TX, I2C0 SDA, SPI0 RX, PWM0 A |
| 2 | GP1 | UART0 RX, I2C0 SCL, SPI0 CSn, PWM0 B |
| 3 | GND | Ground |
| 4 | GP2 | I2C1 SDA, SPI0 SCK, PWM1 A |
| 5 | GP3 | I2C1 SCL, SPI0 TX, PWM1 B |
| 6 | GP4 | UART1 TX, I2C0 SDA, SPI0 RX, PWM2 A |
| 7 | GP5 | UART1 RX, I2C0 SCL, SPI0 CSn, PWM2 B |
| 8 | GND | Ground |
| 9 | GP6 | I2C1 SDA, SPI0 SCK, PWM3 A |
| 10 | GP7 | I2C1 SCL, SPI0 TX, PWM3 B |
| 11 | GP8 | UART1 TX, I2C0 SDA, SPI1 RX, PWM4 A |
| 12 | GP9 | UART1 RX, I2C0 SCL, SPI1 CSn, PWM4 B |
| 13 | GND | Ground |
| 14 | GP10 | I2C1 SDA, SPI1 SCK, PWM5 A |
| 15 | GP11 | I2C1 SCL, SPI1 TX, PWM5 B |
| 16 | GP12 | UART0 TX, I2C0 SDA, SPI1 RX, PWM6 A |
| 17 | GP13 | UART0 RX, I2C0 SCL, SPI1 CSn, PWM6 B |
| 18 | GND | Ground |
| 19 | GP14 | I2C1 SDA, SPI1 SCK, PWM7 A |
| 20 | GP15 | I2C1 SCL, SPI1 TX, PWM7 B |

### Right edge (USB at top)

| Pin | Name | Default functions |
|-----|------|-------------------|
| 40 | VBUS | USB 5 V |
| 39 | VSYS | System 1.8–5.5 V |
| 38 | GND | Ground |
| 37 | 3V3_EN | 3.3 V regulator enable |
| 36 | 3V3(OUT) | 3.3 V out |
| 35 | ADC_VREF | ADC reference |
| 34 | GP28 | ADC2, SPI1 RX, I2C0 SDA, UART0 TX, PWM6 A |
| 33 | AGND | Analog ground |
| 32 | GP27 | ADC1, SPI1 TX, I2C1 SCL, PWM5 B |
| 31 | GP26 | ADC0, SPI1 SCK, I2C1 SDA, PWM5 A |
| 30 | RUN | Reset (active low) |
| 29 | GP22 | I2C1 SDA, SPI0 SCK, PWM3 A |
| 28 | GND | Ground |
| 27 | GP21 | SPI0 CSn, I2C0 SCL, UART1 RX, PWM2 B |
| 26 | GP20 | SPI0 RX, I2C0 SDA, UART1 TX, PWM2 A |
| 25 | GP19 | SPI0 TX, I2C1 SCL, PWM1 B |
| 24 | GP18 | SPI0 SCK, I2C1 SDA, PWM1 A |
| 23 | GND | Ground |
| 22 | GP17 | SPI0 CSn, I2C0 SCL, UART0 RX, PWM0 B |
| 21 | GP16 | SPI0 RX, I2C0 SDA, UART0 TX, PWM0 A |

SWD header (centre, below the MCU): **SWCLK**, **GND**, **SWDIO**.

## This project’s pin map

From [context.md](./context.md):

| GPIO | Pico pin | Function |
|------|----------|----------|
| GP4 | 6 | I2C0 SDA (OLED) |
| GP5 | 7 | I2C0 SCL (OLED) |
| GP10 | 14 | Encoder A |
| GP11 | 15 | Encoder B |
| GP12 | 16 | Encoder SW |
| GP13 | 17 | Button Start / Confirm |
| GP14 | 19 | Button Back / Cancel |
| GP15 | 20 | Red LED |
| GP16 | 21 | Green LED |
| GP20 | 26 | Pump 1 PWM (slice 2A) |
| GP21 | 27 | Pump 2 PWM (slice 2B) |
| GP26 | 31 | Reserved — pressure sensor (Phase 2) |
| GP27 | 32 | Optional 10-turn pot |
| 3V3(OUT) | 36 | OLED, encoder, pot |
| VSYS | 39 | 5 V rail via SS14 |

## Sources

- [Pico microcontroller boards](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) — Pico vs Pico H vs Pico W vs Pico WH
- [Pico W datasheet](https://datasheets.raspberrypi.com/picow/pico-w-datasheet.pdf)
- [Pico W product brief](https://datasheets.raspberrypi.com/picow/pico-w-product-brief.pdf)
- [Pico W A4 pinout PDF](https://datasheets.raspberrypi.com/picow/PicoW-A4-Pinout.pdf)
- [Pico W product page](https://www.raspberrypi.com/products/raspberry-pi-pico/?variant=raspberry-pi-pico-w)
- [pico.pinout.xyz (Pico W)](https://picow.pinout.xyz/)
