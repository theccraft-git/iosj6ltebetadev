# Galaxy J6 (SM-J600, j6lte) on the J7 Prime XNU

The J6 uses the same Exynos 7870 kernel as the J7 Prime. The boot image differs in the
scanout the device tree publishes and in the loader's early text.

## What the phone did

`j7-xnu-boot.img` (J7 Prime geometry) reached the Apple logo on a j6lte. The panel showed
horizontal lines, the logo was stretched, and the logo appeared twice. That image draws
1080×1920 frames with 4320-byte rows. The J6 bootloader keeps scanning a different buffer
shape at the same physical address, so each displayed row starts in the middle of the
previous one.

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

## Not this step

The J6 touch controller is a Zinitix BT532 (720×1480), not the J7 Prime part. Patch `0313`
makes the digitizer coordinates use the same crop as the panel, but it does not probe that
controller. Partition numbers are not the J7 Prime map. Do not write anything except BOOT
until those are checked on the phone.
