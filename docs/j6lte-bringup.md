# Galaxy J6 (SM-J600, j6lte) on the J7 Prime XNU

The J6 uses the same Exynos 7870 kernel as the J7 Prime. The boot image differs in the
scanout the device tree publishes and in the loader's early text.

## What the phone did

`j7-xnu-boot.img` (J7 Prime geometry) reached the Apple logo on a j6lte. The panel showed
horizontal lines, the logo was stretched, and the logo appeared twice. That image draws
1080×1920 frames with 4320-byte rows. The J6 bootloader keeps scanning a different buffer
shape at the same physical address, so each displayed row starts in the middle of the
previous one.

Run 46121281360 (commit `44d7e47`) built patch `0313` and the `j6lte` boot image on
top of it still reached the lock screen with a readable loader and boot terminal, and
with two stretched copies of the logo and the lock screen. The text consoles compare
device-tree results with `kSuccess`. `0313` compared them with `0`. In this XNU
`kSuccess` is 1 and `kIterationDone` is 0, so `AppleCLCD` threw the scanout away and
kept the compiled 1080×1920 stride of 4320.

A kernel with that comparison fixed then drew one Apple logo and a lock screen at
the right size and position. Power, volume and touch did nothing on that boot.
The command line still has `j7hw=1`, and that path starts the J7 Prime key and
touch drivers.

## Scanout

Upstream `exynos7870-j6lte` describes the bootloader framebuffer S-Boot leaves running:

- physical `0x67000000`
- 720×1480
- stride 2880 (720×4, no padding)
- `a8r8g8b8`

This is the same address the J7 Prime uses. It is taken from the Linux/U-Boot device tree
for this codename, not from a register dump of this handset. If a build with patch `0313`
and `--panel j6lte` still shears, the stride on that firmware is the value to measure.

iOS keeps rendering the iPhone 8 Plus canvas, 1080×1920, because that is the root this
boot image is built for (`d21ap`). UIKit has no layout for 720×1480, and a kernel that
reported that size left the loader text on screen and never drew the boot logo. Patch
`0317` scales the 1080×1920 frame down to the panel width (two thirds) so the whole
frame fits, with black bars above and below. The J7 Prime scanout is already 1080×1920,
so that path does not scale.

## Build

The logo is copied by `AppleCLCD`, which used to ignore the device tree and use the
compiled 1080×1920 size. Patch `0313` reads `a5xelte-fbcon` (the scanout) and `disp0`
canvas. A boot image built from an older kernel still draws the logo at 1080.

1. Actions > xnu, `machine_config` A5XELTE, from a tree that contains `0313`, `0314`, `0315`, `0316` and `0317`.
2. Actions > j7-boot with that run id and `panel` = `j6lte`. The artifact is `j6-xnu-boot`.
3. Flash only BOOT, the same way as the J7 Prime image.

`panel` = `j7prime` is unchanged: scanout and canvas are both 1080×1920, so the crop
offset is 0.

The early assembly console in the kernel still paints with the compiled 1080 stride until
the framebuffer console and `AppleCLCD` take over. The loader text (`J6LTE XNU LOADER`)
uses 720×1480.

## Panic after the logo

The J7 image draws the Apple logo, then panics. The fault is a kernel data abort:

- `esr 0x96000210`: synchronous external abort on a read (same class as the J7 PMU hole)
- `far` = a device mapping + `0x900`
- the saved registers hold five consecutive device pages, and `x8` is `0x10431000`

That is `a5xelte_touch_probe()`. It is the A5 (Exynos 7580) pin dump, on by default, and it reads CMU_MIF at physical `0x10430000` offset `0x900`. The J6 bootloader leaves that page as a hole. The line `handshake structure not initialized` is the panic printer complaining that S-Boot did not fill Apple's debug handshake. It is not the abort.

The J7 Prime image that reached the logo on this phone used `j7hw=1` (with `j7gpu=7` and `rd=emmcroot0 emmcroot=USERDATA emmcwrite=1`). `j7hw=1` returns before the CMU read, so that image did not take this abort. The abort matches a boot whose arguments left `j7hw` unset, which is the short command line the workflow used to default to.

A `panel=j6lte` image now carries the J7 Prime command line and adds `a5touchprobe=0`, so the read stays off even if `j7hw` is removed. `emmcroot=USERDATA` selects the GPT partition by name and writes only inside it, the same as on the J7 Prime. Patch `0314` also leaves the probe off when the device tree says `samsung,exynos7870`, unless `a5touchprobe=1` is set.

## Keys and touch

The first build of patch `0315` panicked with `esr 0x96000005` and `far 0`. That is a translation fault at address 0. `x0` and `x1` were 0 and `x2` was a stack slot, which is `SecureDTLookupEntry(NULL, NULL, &root)`. In xnu-8792 that function reads `pathName[0]` before it checks the pointer. The root entry is `SecureDTLookupEntry(NULL, "/", &root)`. The same call in `0314` had not run yet, because `j7hw=1` returned before it.

`j7hw=1` stays on the command line. On a boot image whose root compatible contains
`samsung,j6lte`, patch `0315` does not start the J7 Prime input drivers.

Keys are read from the ALIVE block at `0x139f0000`. The mainline `exynos7870-j6lte`
gpio-keys node, and the pinctrl bank table for this SoC, put them at GPA0 `0x40` and
GPA2 `0x80`:

- power, GPA0-0, active low, `sweet_hid_key` 0
- volume up, GPA2-0, active low, `sweet_hid_key` 1
- volume down, GPA2-1, active low, `sweet_hid_key` 2

That device tree has no home gpio. The J7 scanner required GPA1-7 as well, so on this
phone it matched no layout and reported nothing. The J6 path only arms the three pins,
and only when each one is already an input (`j6keys_force=1` skips that check).

Touch is a Zinitix BT532 at I2C6 `0x13890000`, 7-bit address `0x20`, on GPC2-0/1
(pinctrl `0x139c0000`, function 2). The I2C6 clock is CMU_PERI `0x101f0000` gate
`0x810` bit 19, plus the bus clock bit 3. The register sequence is the mainline one:
vendor power-on (`0xc000`, `0xc004`, `0xc002`, `0xc001`), then resolution 720×1480 and
the finger interrupt bits.

A kernel that presented 720×1480 never drew the boot logo: that size is not an iPhone
frame. The canvas stays 1080×1920. Patch `0317` scales it onto the 720-wide panel.
The phone confirmed that frame: it boots, the whole UI fits, and power, volume up
and volume down work. Touch still does nothing. A boot with `j6touch_pmic=1`
reached the lock screen, so the supply access did not freeze the machine.

Touch coordinates are panel pixels. `0317` maps them through that same scale onto the
iPhone frame.

LDO34 (`vdd_ldo34`, 3.3 V, s2mpu05 register `0x50`) is the touch supply and is not
marked boot-on. Patch `0316` writes that one register before the first touch
transaction. It does not write a buck. A boot with `j6touch_pmic=1` still had no touch. The old transfer gave up when
the power-controller read failed, so the rail was never written, and the touch
chip was only powered after it had already refused to answer. The rail is now
enabled before the first touch transaction. `j6touch_pmic=0` skips the write.
The log lines are `J6 TOUCH: PMIC id …` and `J6 TOUCH: LDO34 now …`.

`j6hw=0` selects the J7 Prime drivers again. `j6keys=0` and `j6touch=0` disable one
side. Same command line as the boot that reached the lock screen. Flash only BOOT.
Partition numbers are still not the J7 Prime map.
