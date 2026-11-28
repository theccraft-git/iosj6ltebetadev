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
boot image is built for (`d21ap`). The panel shows the center 720×1480 of that frame,
one canvas pixel per panel pixel (`fOffX` 180, `fOffY` 220). The logo sits in that center,
so it should appear once, without stretch. The home screen is the middle of an iPhone 8
Plus layout, with the left and right edges cropped.

## Build

The logo is copied by `AppleCLCD`, which used to ignore the device tree and use the
compiled 1080×1920 size. Patch `0313` reads `a5xelte-fbcon` (the scanout) and `disp0`
canvas. A boot image built from an older kernel still draws the logo at 1080.

1. Actions > xnu, `machine_config` A5XELTE, from a tree that contains `0313`.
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

A `panel=j6lte` image now carries the J7 Prime command line and adds `a5touchprobe=0`, so the read stays off even if `j7hw` is removed. `emmcroot=USERDATA` selects the GPT partition by name and writes only inside it, the same as on the J7 Prime. Patch `0314` also leaves the probe off when the device tree says `samsung,exynos7870`, unless `a5touchprobe=1` is set. The kernel that already reached the logo honors both boot arguments, so this panic does not need a new kernel. The unstretched logo still needs patch `0313` in the kernel. `j7hw=1` still starts the J7 Prime touch driver; this phone's controller is a different part, and that driver stops when the controller does not answer.

## Not this step

The J6 touch controller is a Zinitix BT532 (720×1480), not the J7 Prime part. Patch `0313`
makes the digitizer coordinates use the same crop as the panel, but it does not probe that
controller. Partition numbers are not the J7 Prime map. Do not write anything except BOOT
until those are checked on the phone.
