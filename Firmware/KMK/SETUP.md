# MacroPad setup

How to get the MacroPad running from scratch.

**Status (2026-12-25): the corrected pin map in `main.py` has not been tested on the board yet.** It was checked against the schematic, not on the real hardware. Update this line once it works.

## What you need

- The MacroPad, with its Seeed XIAO RP2040.
- A USB-C cable that carries data. A charge-only cable will power the board, but no drive will appear.
- **CircuitPython 9.x** for the board: [9.2.9, US English](https://downloads.circuitpython.org/bin/seeeduino_xiao_rp2040/en_US/adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-9.2.9.uf2). The [board's page](https://circuitpython.org/board/seeeduino_xiao_rp2040/) puts the newest version first; older ones are under "Previous Versions of CircuitPython".
- **KMK**, the keyboard firmware: [GitHub repo](https://github.com/KMKfw/kmk_firmware) or [direct zip](https://github.com/KMKfw/kmk_firmware/archive/refs/heads/main.zip). This guide was checked against commit `8afe569`.
- **The Adafruit library bundle for 9.x**: [download page](https://circuitpython.org/libraries). Pick "Bundle for Version 9.x".

Why not CircuitPython 10 or newer? `main.py` starts the screen with `displayio.I2CDisplay`. That name was removed in version 10, so the code would stop with an error there.

## 1. Put CircuitPython on the board

1. Unplug the board.
2. Hold down the BOOT button on the XIAO (marked "B").
3. Keep holding it while you plug in the USB cable, then let go. A drive called `RPI-RP2` should appear.
4. Drag the CircuitPython `.uf2` file onto that drive.
5. The board restarts and the drive comes back as `CIRCUITPY`.

Seeed's own steps: [XIAO RP2040 with CircuitPython](https://wiki.seeedstudio.com/XIAO-RP2040-with-CircuitPython/).

## 2. Copy the files

1. Delete `code.py` from `CIRCUITPY` if it is there. CircuitPython runs `code.py` before `main.py`, so the MacroPad code would never start.
2. Unzip KMK and copy its `kmk` folder to the top of the drive.
3. Unzip the library bundle, open its `lib` folder, and copy the three items below into `lib` on the drive. Make the `lib` folder if it isn't there.
4. Copy `main.py` from this folder to the top of the drive.

The drive should look like this:

```text
CIRCUITPY/
├── main.py
├── kmk/
└── lib/
    ├── adafruit_display_text/
    ├── adafruit_displayio_ssd1306.mpy
    └── neopixel.mpy
```

Other files CircuitPython made itself, such as `boot_out.txt`, can stay.

## Pins

| Part | Name in `main.py` | RP2040 pin |
| --- | --- | --- |
| Key 1 (SW1) | D6 | GPIO0 |
| Key 2 (SW2) | D7 | GPIO1 |
| Key 3 (SW3) | D8 | GPIO2 |
| Key 4 (SW4) | D9 | GPIO4 |
| Left knob (SW5), A / B | A3 / A2 | GPIO29 / GPIO28 |
| Right knob (SW6), A / B | A1 / A0 | GPIO27 / GPIO26 |
| Screen, SDA / SCL | D4 / D5 | GPIO6 / GPIO7 |
| LEDs (two, in a chain) | D10 | GPIO3 |

## What it should do

| Part | Action |
| --- | --- |
| Keys, left to right | type a, b, c, d |
| Left knob | turn left: volume down; turn right: volume up |
| Right knob | turn left: page up; turn right: page down |
| Pressing a knob | nothing, the push switches aren't wired to the board |
| Screen | shows "DHIR MACROPAD" |
| LEDs | both on, a steady red-orange |

"Left" and "right" are how KMK names the two directions. Which one is really clockwise also depends on how the knob is wired inside, so only a test on the board settles it.

## Change what a key does

Edit `main.py` on the `CIRCUITPY` drive and save. The board restarts the code by itself.

The keys are this line under `keyboard.keymap`, in order from left to right:

```python
KC.A, KC.B, KC.C, KC.D,
```

For example, change `KC.A` to `KC.ENTER`. All the names are in KMK's [key list](https://github.com/KMKfw/kmk_firmware/blob/main/docs/en/keycodes.md). Copy your changes back to this repo too, so they aren't only on the board.

## Flip a knob's direction

If a knob works backwards, swap the first two keys on its line under `encoder_handler.map`. For the left knob, change

```python
(KC.VOLD, KC.VOLU, KC.NO),
```

to

```python
(KC.VOLU, KC.VOLD, KC.NO),
```

For the right knob, do the same with `KC.PGUP` and `KC.PGDN`. Leave `KC.NO` last; it is the unused knob press.

## If something doesn't work

- **See the error first.** Errors are printed to the serial console. Adafruit explains [how to open it](https://learn.adafruit.com/welcome-to-circuitpython/kattni-connecting-to-the-serial-console).
- **`ImportError: no module named ...`** A file is missing. `kmk` belongs at the top of the drive, the other three in `lib`.
- **Error about `I2CDisplay`.** The board has CircuitPython 10 or newer. Install 9.x.
- **Nothing happens at all.** Check that `code.py` is gone and that `main.py` is at the top of the drive.
- **A knob needs two clicks for one step.** Add this line just above `encoder_handler.pins = ENCODER_PINS`:

  ```python
  encoder_handler.divisor = 2
  ```

- **Blank screen.** Look in the serial console. The code expects the screen at I2C address `0x3C`, with SDA on D4 and SCL on D5. If the screen isn't found, the code stops there and the keys won't work either.
- **No `CIRCUITPY` drive.** Try another USB cable, then repeat step 1.
