# Installing to eMMC on the Orange Pi 5B — and cleaning it first

> **Orange Pi 5B from Plaid Pi 9.0:** the image is `Plaid-Pi-9.0-orangepi5b.img.zst` (KDE Plasma; 6.0's GNOME image was
> withdrawn). This guide and `flash-emmc.sh` were written with the 5B's images up to 6.0. Route A2 with `flash-emmc.sh`
> was run once with the 9.0 image (2026-12-26, from 9.0 on a microSD card): the maintainer reported that the script
> ended with its OK line and that the board, with the card removed, is up from the eMMC
> ([KNOWN-ISSUES HW-3](KNOWN-ISSUES.md#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested)).
> Nothing else in this guide was run with 9.0: not the plain `dd` line of A2, route A1 (Armbian's installer), Method B
> or the maskrom route.

> **Orange Pi 5 Plus (Plaid Pi Plus 6.5 to 9.0):** this guide and `flash-emmc.sh` were written for the 5B's onboard eMMC and
> have not been run on a 5 Plus. The test board boots from microSD; its eMMC module is found (HS400 Enhanced Strobe, 233 GiB)
> once seated firmly, and 7.0's kernel patch 0029 sets the eMMC pins the 5 Plus device tree left out (before it, the eMMC was
> found only when the boot loader had set them), but nothing has been installed to it yet (KNOWN-ISSUES HW-2). The steps
> should transfer (same boot ROM order, same `mmcblk` naming rules), but nobody has checked. If you try, report back in an issue.

The 5B's onboard eMMC is the best reason to own the board: faster and more reliable than any microSD.
Most "I installed it and the board misbehaves" reports trace back to **one mistake**, and it's easy to make.

> ## ⚠️ The trap, in one paragraph
> On RK3588 the **bootloader and the operating system can come from different places.** The boot ROM
> loads the bootloader from **eMMC before it looks at the SD card**, and Armbian's bootloader then boots
> whichever system it finds first — a microSD card wins when one is inserted. So with an old loader on the
> eMMC you can be running a **brand-new OS on top of years-old bootloader firmware**. That firmware
> initialises your RAM and manages power; stale versions are a documented cause of **crashes and
> spontaneous reboots under heavy load**, and because the loader is shared, *the problem follows you
> across distros* — which is why people report "it does it on Armbian too."
>
> **Copying a root filesystem onto the eMMC does not install a bootloader.** Only an installer that
> writes the loader, or writing the **whole image**, does.

---

## Which loader am I actually running?

The loader sits in the first megabytes of the device, before the partitions. Read its version string
(replace `mmcblk0` with the eMMC if yours is numbered differently; see the `lsblk` step below):

```sh
sudo head -c 16M /dev/mmcblk0 | strings -n 10 | grep -m1 'U-Boot SPL 20'
```

A Plaid Pi (4.0 or later) loader reports Armbian's build, which looks like
`U-Boot SPL 2017.09_armbian-2017.09-S39cd-…-Bxxxx (a 2026 date - …)`. The "2017.09" is what Rockchip's
U-Boot fork calls itself; the date and the `armbian` tag are what matter. (The pattern ends in `20`, the start of
the version number: the loader also holds the plain text `U-Boot SPL board init`, which the shorter pattern
`U-Boot SPL` prints instead; both were run against the 5B's 9.0 image file.) An Android or Rockchip vendor
string, a much older date, or nothing at all means you are booting a foreign loader — use **Method A**.

The package that owns the loader on a Plaid Pi system is `linux-u-boot-orangepi5b-vendor`; it is held,
so updates never replace it silently.

---

## Method A — the supported install, from a Plaid Pi running on microSD

Boot Plaid Pi from a microSD card first. Then identify the eMMC. **Do this carefully:**

```sh
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
findmnt /
```

- Your **microSD** is the one with `/` mounted on it — usually `mmcblk1`.
- The **eMMC** is the *other* `mmcblkN` with nothing mounted — usually `mmcblk0`.
- ⚠️ **If you're not certain which is which, stop.** Writing to the wrong one destroys the card you are
  running from.

Then pick one of the two routes.

### A1 — Armbian's installer (copies the system you are running)

```sh
sudo apt install armbian-config
sudo armbian-install
```

Choose *boot from eMMC — system on eMMC*. Armbian's installer writes the bootloader to the eMMC and copies
your running system onto it, including anything you have installed and set up since the first boot. When
it finishes: shut down, **remove the microSD**, power on.

(`armbian-config` is not in the Plaid Pi image; this installs it from Armbian's repository for the
occasion. It can be removed again afterwards.)

### A2 — the exact release image (a clean copy, nothing carried over)

```sh
sudo apt update && sudo apt install zstd   # needs the network; the 6.0 and 9.0 images have no zstd, and flash-emmc.sh needs it too
zstd -dc Plaid-Pi-9.0-orangepi5b.img.zst | sudo dd of=/dev/mmcblk0 bs=4M status=progress conv=fsync
sync
```

This writes bootloader, kernel and root filesystem exactly as released; the first boot on the eMMC runs the setup
wizard again. The `flash-emmc.sh` script published with each release does the same write with guard rails: put it in the
folder with the image and its `.sha256` file and run `sudo bash flash-emmc.sh`. Keep only the image you mean to write
in that folder: the script takes the first `Plaid-Pi-*.img.zst` it finds and shows its name before it asks. It refuses
the device you are running from, checks the image's SHA-256 first, asks for a typed confirmation and reads the eMMC
back to verify the write. (The copy published with 4.0 also asked for a second checksum file that was never uploaded;
use the copy from 5.0 or later.)

After either way of writing: shut down, **remove the microSD card**, power on. With the card left in, the board starts
from the card again (see the trap above). A card written from the same image file also carries the same filesystem ID
(UUID) as the eMMC; starting the board with that card in afterwards was not tried.

**From a PC instead:** put the board in **maskrom mode** (hold MASKROM while applying power, USB-C to the
PC) and write the image with Rockchip's `rkdeveloptool` or the RKDevTool GUI. Use this when the board won't
boot at all.

---

## Method B — wipe the eMMC first (when in doubt, or when things are weird)

If the eMMC previously held Android or another distro and you want a genuinely clean slate, zero the front
of the device before installing. That removes the partition table, the first-stage loader (`idbloader`,
at sector 64) and U-Boot (at sector 16384) in one pass.

From a microSD boot, **after** confirming the device with `lsblk` and `findmnt /`:

```sh
# ⚠️ CHECK TWICE. This is not reversible.
sudo dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=64 status=progress
sudo sync
```

Then follow **Method A**.

> **Why 64 MB?** It comfortably covers the GPT, `idbloader`, U-Boot and any leftover Android metadata,
> without spending time zeroing the whole device (which is unnecessary).

---

## Method C — the recovery net: maskrom

If the board won't boot at all — including after a bad flash — it is almost certainly **not bricked**.
RK3588 has a hardware recovery mode:

On a Linux PC (Windows: Rockchip's RKDevTool does the same steps with the same loader file):

1. Install the tools: `sudo apt install rkdeveloptool zstd git`.
2. Build the RK3588 loader from Rockchip's repository (one time):
   ```sh
   git clone --depth 1 https://github.com/rockchip-linux/rkbin && cd rkbin
   tools/boot_merger RKBOOT/RK3588MINIALL.ini      # writes rk3588_loader_v<version>.bin here
   ```
3. Power the board off, connect **USB-C to the PC**. Hold the **MASKROM** button, apply power, release after a
   few seconds. `sudo rkdeveloptool ld` should list one device in **Maskrom** mode.
4. Load the loader into the board's RAM: `sudo rkdeveloptool db rk3588_loader_v*.bin`.
5. Write the image to the eMMC (decompress it first) and restart:
   ```sh
   zstd -d Plaid-Pi-9.0-orangepi5b.img.zst
   sudo rkdeveloptool wl 0 Plaid-Pi-9.0-orangepi5b.img
   sudo rkdeveloptool rd
   ```
   For a clean slate first (Method B's reasons), run `sudo rkdeveloptool ef` before `wl`; it erases the whole eMMC
   and takes a while.

Boards recovered this way come back fully. Keep this section in mind *before* you experiment.

---

## After installing

- **The first boot takes longer** — the filesystem expands to fill the eMMC — and with route A2 the
  setup wizard runs again (user, password, computer name). If the screen stops at a text `login:` prompt (seen once
  on the test board with 9.0; whether the setup had started before that is not known), log in as `root` (password
  1234, or the root password you typed if the setup had already asked for it) and the setup starts again, as in the
  README's first-boot steps.
- Verify the loader with the **"Which loader am I actually running?"** command above. If it still reports
  something foreign, the loader sectors weren't written — repeat with **Method B**, then **A**.
- Keep a microSD with a known-good image around. It is the fastest way to rescue or re-flash an eMMC.

## Still crashing after a clean install?

Then it isn't the eMMC, and the next suspect is **power**. The 5B draws hard when the CPU, GPU and video
decoder spike together (rapid video seeking is the classic trigger). Use a supply rated for the board — a
marginal phone charger browns out under exactly that load, and it looks identical to a software crash. A
quick way to separate the two:

```sh
sudo apt install stress-ng
stress-ng --cpu 8 --timeout 600s
```

If the board reboots during that — with no video playing at all — it's power or firmware, not software.

---

*Questions or a board that won't cooperate: open an
[issue](https://github.com/defcom5-rockchip/pi-desktop/issues). Include your power supply, how you
installed, and the output of `lsblk` — that's usually enough to spot it.*
