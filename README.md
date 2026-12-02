# hazard3-st7789v

An asynchronous `no_std` SPI driver for the **ST7789V 240×320 TFT LCD**,
part of the [Hazard3 Async ecosystem](https://github.com/jorgeandrecastro/hazard3-async)

[![Crates.io](https://img.shields.io/crates/v/hazard3-st7789v.svg)](https://crates.io/crates/hazard3-st7789v)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20or%20Apache--2.0-blue.svg)](https://opensource.org/licenses/MIT)
[![docs.rs](https://docs.rs/hazard3-st7789v/badge.svg)](https://docs.rs/hazard3-st7789v)

It supports RP2350 Hazard3 RISC-V cores through `hazard3-time` and ARM
targets through Embassy. It uses `embedded-hal` 1.0 and
`embedded-hal-async` 1.0.

The driver allocates no heap memory and forbids unsafe code. It supports both
direct drawing and an optional full-screen framebuffer.

## Features

- RGB565 colors, drawing primitives, and `blit_u16` for RGB565 pixel buffers.
- Built-in 5×7 bitmap font, scaled text, integers, floats and 1-bit bitmaps.
- Hardware or software reset, display orientation and color inversion.
- `St7789vBuffered` for composing a frame in RAM before sending it over SPI.
- RISC-V `riscv` backend using Hazard3 time and sync crates.
- ARM `arm` backend using Embassy time and sync crates.

## Hardware and wiring

The driver targets ST7789V panels with a 240×320 pixel area and a 4-wire SPI
interface. The following example uses an RP2350 Pico 2:

| Display | RP2350 signal | Pico 2 physical pin |
|---------|---------------|---------------------|
| VDD     | 3.3V          |                     |
| GND     | GND           |                     |
| SCL     | GP18 (SPI0 SCK)  | 24               |
| SDA     | GP19 (SPI0 TX)   | 25               |
| DC      | GP16             | 21               |
| CS      | GP20             | 26               |
| RESET   | GP17             | 22               |

Use SPI mode 0, MSB first. MISO is not used. Start at 10 MHz when debugging;
the driver documentation lists up to 40 MHz, subject to your display and wiring.
If RESET is held high externally, use `St7789v::new_no_rst`.

## Installation

The package is named `hazard3-st7789v`; its Rust import is `hazard3_st7789v`.

```toml
[dependencies]
hazard3-st7789v = "0.10"
```

Once this version is pushed to the Git repository, it can also be used directly:

```toml
[dependencies]
hazard3-st7789v = { git = "https://github.com/jorgeandrecastro/hazard3-st7789v" }
```

The default `riscv` feature enables `time-riscv` and `sync-riscv`, which select
`hazard3-time`, `hazard3-time-driver`, and `hazard3-sync`. Configure a
compatible Hazard3 executor, HAL, and linker for the RP2350 target. See the
[ecosystem quick start](https://github.com/jorgeandrecastro/hazard3-async#quick-start).

The individual RISC-V features are also available:

```toml
hazard3-st7789v = { version = "0.10", default-features = false, features = ["time-riscv", "sync-riscv"] }
```

### ARM: Embassy backend

To use the Embassy backend, disable the default features and enable `arm`:

```toml
[dependencies]
hazard3-st7789v = { version = "0.10", default-features = false, features = ["arm"] }
```

The `arm` feature enables `embassy-time` and `embassy-sync` through
`time-arm` and `sync-arm`. Do not enable `riscv` and `arm` together.

## Migration from `embassy-st7789v`

The former `embassy-st7789v` releases are yanked rather than deleted. Existing
lockfiles can still resolve yanked versions, but new dependency resolution
normally cannot select them. Migrate by changing the package and Rust import:

```toml
[dependencies]
hazard3-st7789v = "0.10"
```

```rust
use hazard3_st7789v::{Color, St7789v, St7789vBuffered};
```

For the RISC-V backend, replace old time feature selections with `riscv`
(or with `time-riscv` and `sync-riscv` when you select features individually).
For the ARM backend, use `arm`. The display API remains the same.
For other renamed crates, including the SSD1306 display stack, see the
[Hazard3 Async hub and migration table](https://github.com/jorgeandrecastro/hazard3-async).
Yanking is a crates.io release operation; updating this repository does not
itself yank or publish a package.

## Usage

Create an async `SpiDevice` with chip select managed by the device, plus
`OutputPin`s for DC and RESET. Initialize the display once before drawing:

```rust,no_run
use embedded_hal::digital::OutputPin;
use embedded_hal_async::spi::SpiDevice;
use hazard3_st7789v::{Color, St7789v, DEGREE};

async fn draw<SPI: SpiDevice, DC: OutputPin, RST: OutputPin>(
    spi: SPI,
    dc: DC,
    rst: RST,
) -> Result<(), SPI::Error> {
    let mut display = St7789v::new(spi, dc, rst);
    display.init().await?;
    display.fill_screen(Color::BLACK).await?;
    display.fill_rect(0, 0, 79, 79, Color::RED).await?;
    display.draw_rect(10, 90, 100, 150, Color::WHITE).await?;
    display.draw_pixel(120, 160, Color::YELLOW).await?;
    display.draw_hline(0, 200, 240, Color::CYAN).await?;
    display.draw_str(8, 220, b"HELLO", Color::WHITE, Color::BLACK).await?;
    display.draw_str(8, 230, &[b'2', b'3', DEGREE, b'C'], Color::WHITE, Color::BLACK).await?;
    display.draw_str_scaled(8, 250, b"OK", Color::GREEN, Color::BLACK, 2).await?;
    Ok(())
}
```

`draw_str` accepts bytes, not UTF-8. ASCII letters are rendered
case-insensitively; use the exported constants `LAMBDA`, `THETA`, `PI`,
`DELTA`, `DEGREE`, `PLUS_MINUS`, `TIMES`, `DIVIDE`, `SQRT`, `INFINITY`,
`APPROX`, `LE` and `GE` for the supported extended symbols. `draw_i16`,
`draw_u32` and `draw_f32` render numbers; `draw_bitmap` renders a 1-bit bitmap.
The async methods return SPI errors. The current driver does not propagate
errors from the DC and RESET pins.

For an already-composed RGB565 buffer, `blit_u16` writes a rectangular window.
Coordinates are inclusive and the buffer must contain exactly one pixel per
position in the window:

```rust,ignore
let pixels = [0xF800, 0x07E0, 0x001F, 0xFFFF];
display.blit_u16(0, 0, 1, 1, &pixels).await?;
```

`Color::rgb(r, g, b)` takes 5/6/5-bit components, while `Color::rgb8`
accepts 8-bit components. Common colors such as `Color::BLACK`, `WHITE`, `RED`,
`GREEN`, `BLUE`, `YELLOW`, `CYAN` and `MAGENTA` are provided.

### Framebuffer

`St7789vBuffered` stores **153,600 bytes (150 KiB)** for a 240×320 RGB565
frame. Ensure the application has enough RAM and stack space for construction.
Its `*_buf` methods draw into RAM; `flush` sends the composed frame in chunks.
This reduces visible incremental drawing, but does not guarantee tear-free
updates.

```rust,ignore
let mut display = St7789vBuffered::new(St7789v::new(spi, dc, rst));
display.driver().init().await?;
display.fill_screen_buf(Color::BLACK);
display.draw_str_buf(8, 10, b"HELLO", Color::WHITE, Color::BLACK);
display.draw_u32_buf(8, 20, 42, Color::YELLOW, Color::BLACK);
display.draw_str_scaled_buf(8, 40, b"OK", Color::GREEN, Color::BLACK, 2);
display.flush().await?;
```

Other buffered methods include `set_pixel`, `fill_rect_buf`, `draw_rect_buf`,
`draw_char_buf`, `draw_i16_buf` and `draw_char_scaled_buf`. Use `driver()` to
access initialization and display settings.

### Orientation and inversion

After initialization, inversion is enabled. Change it with
`display.set_invert(false).await?` if necessary. `set_orientation` accepts a
raw MADCTL byte, such as `0x00` for portrait or `0x60` for landscape. The
driver's drawing and framebuffer dimensions remain fixed at 240×320; check
your panel's offsets and coordinate mapping when changing orientation.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Blank or gray display | Power, backlight, SPI wiring, CS, DC and reset. |
| Incorrect colors | Try `set_invert(false)`; verify the panel's RGB565 settings. |
| Incorrect orientation | Try another MADCTL value and check panel offsets. |
| Corrupted image | Reduce SPI clock speed and check wiring. |
| Visible incremental drawing | Compose with `St7789vBuffered` or use `blit_u16`. |
| Time driver or linker errors | Use a matching backend and configure the application runtime. |

## 🛡️ License

Licensed under either of:

    MIT license (http://opensource.org/licenses/MIT)

    Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0)

at your option.

## 🦅 About

Developed by Jorge Andre Castro.