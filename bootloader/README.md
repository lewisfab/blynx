# Blynx controller bootloader (modified Optiboot)

This is the bootloader of the Blynx turn signal and brake controller (Rev C, ATtiny3217). It is
Optiboot as distributed with megaTinyCore (`optiboot_x`, commit
`b23f91aca966e4fce509aeb3507ad3a99fe7bbe8`, https://github.com/SpenceKonde/megaTinyCore), by Peter
Knight, Bill Westfield and Spence Konde, licensed under the **GNU General Public License,
version 2 or later** (see the header of `optiboot_x.c`; the licence text is in `COPYING`). The modified source is published here as
the licence requires. The controller's application firmware is a separate program and is not
covered by this licence.

## What was changed (2026-12-04)

All changes are in `optiboot_x.c`, under `APP_START` and `TSC_HAZ_ENTRY`; `pin_defs_x.h` and
`stk500.h` are unchanged.

1. **Application address:** the application starts at `APP_START` (0x300; a 768 B boot section,
   fuse BOOTEND = 0x03) instead of the fixed 0x200.
2. **Recovery entry (hazard button):** at a power-on or brown-out reset, if the hazard input
   (PA3, pulled up to +5 V, the button pulls it to ground) is held low for 100 ms and USB is
   connected (PA2, the USB-serial chip's TXD through a buffer: idles high with USB, held low
   without), the bootloader stays active. Otherwise it starts the application as before, so a
   hazard switch left on with no USB never delays a normal start beyond those 100 ms.
3. **30 s limit:** in that recovery mode it waits up to 30 s for the first byte (timed by the RTC
   at 1.024 kHz, with the watchdog kicked meanwhile), then resets into the application. Once
   traffic starts, the usual 1 s watchdog rule applies. It never stays in the bootloader
   indefinitely.
4. **Version:** `OPTIBOOT_CUSTOMVER` = 0x20, so the version reads 0x29.01 (major 9 + 0x20, minor
   1). Uploaders use it to tell this layout (application at 0x300) from the stock one (0x19,
   application at 0x200).

Unchanged: entry after a software reset (the application's `BOOT` command), 115200 baud on
USART0's alternate pins (PA1 TX, PA2 RX), the 1 s timeout, the reset cause handed to the
application in GPIOR0.

## Recovery steps for users

1. Disconnect the controller's 12 V supply (a running board is not reset by plugging in USB).
2. Hold the hazard button (setups without one: touch the HAZ wire to ground).
3. Plug in USB, then let go.
4. Within 30 s, start the update on the setup page (or with an STK500 uploader at 115200 baud).

## Building

avr-gcc (Microchip AVR 8-bit toolchain, GCC 15) with Microchip's ATtiny_DFP pack, from this
directory:

```
avr-gcc -g -Wall -Os -fno-split-wide-types -mrelax -DAPP_NOSPM -fno-inline-small-functions \
  -mstrict-X -fno-jump-tables -fno-tree-scev-cprop -DBAUD_RATE=115200 -DUARTTX=A1 -DLED=C5 \
  -DLED_START_FLASHES=0 -DENTRYCOND_REQUIRE=0x10 -DWDTTIME=1 -DAPP_START=0x300 -DTSC_HAZ_ENTRY \
  -DOPTIBOOT_CUSTOMVER=0x20 -Wl,-section-start=.text=0 -Wl,--section-start=.version=0x2fe \
  -Wl,--relax -nostartfiles -nostdlib -mmcu=attiny3217 -B<pack>/gcc/dev/attiny3217 \
  -I<pack>/include -o optiboot.elf optiboot_x.c
avr-objcopy -O ihex -j .text -j .version optiboot.elf optiboot.hex
```

The result is 586 B (0x0000-0x02FF). Fuses: `00 46 01 FF 00 F7 07 00 03` (WDTCFG to BOOTEND;
BOOTEND = 0x03), written with a UPDI programmer together with the bootloader; it cannot rewrite
itself or the fuses over USB.
