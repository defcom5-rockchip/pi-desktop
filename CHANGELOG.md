# Changelog

## 9.0 for the Orange Pi 5B and 5 — 2026-12-25

The Orange Pi 5B and 5 edition, **Plaid Pi 9.0**: the 5 Plus's 9.0 (the next entry) built for the 5B. The 5B's image
moves from GNOME 50 on Arm's Mali driver (6.0, 2026-10-26, withdrawn) to KDE Plasma 6.6 on Mesa's open Panfrost
driver (Ubuntu's 26.2.4) on the kernel's Panthor driver. Ubuntu 26.04 packages, kernel `6.1.191-vendor-rk35xx` (tag
`pi-desktop-9.0`; the kernel image in the file is byte for byte the 5 Plus 9.0's), video driver rockchip-vaapi 7.5.0,
mpv `0.42.0-1~pd6` with the mpv script, Pro Updates 2.0.0, *Play with mpv*, the yt-dlp nightly, Pure Audio and
Cinemosk. One image, `Plaid-Pi-9.0-orangepi5b.img.zst` (1,462,478,463 bytes, 1.36 GiB), release tag
`v9.0.0-5b`; the Orange Pi 5 uses it too and is not tested here (HW-1). It is a new image: writing it erases the card,
there is no upgrade in place, and a board that stays on 6.0 keeps GNOME. On the Releases page the 5 Plus's 9.0 stays
the one marked Latest. In this entry "9.0" is this image; the 5 Plus's is called the 5 Plus's 9.0.

Checked on one Orange Pi 5B (2026-12-25): 180 of 180 checks of the image file; on the release image, 180 of 181
first-boot checks on the very first boot (the miss: the desktop was up 46.6 s into the start, past the check's 30 s
limit, while the card was resized; the release image was not restarted for a second count), and Pure Audio and the Wi-Fi join as below.
The other board tests ran earlier the same day on "the test image", built from the same recipe except for Pure
Audio's `tune` script (the fix below). The video figures come from "the GNOME test build" (the same recipe built with
GNOME 50 on Arm's Mali driver, the screen at 4K 60 Hz) and the test image (the screen at 4K 120 Hz, KDE's own pick),
on the same board, screen, video driver, browsers and mpv: 60 s measured after 20 s to settle, HLS copies of 4K60
clips played by mpv or by hls.js 1.7.5 in a kiosk window with a fresh profile. The maintainer watched the KDE runs,
the GNOME runs ran unattended; the counts are the players' own. KNOWN-ISSUES HW-3 lists what was and was not tested
on a 5B.

### Since 6.0, for the Orange Pi 5B and 5
- **KDE Plasma on the Panthor GPU driver, where 6.0 had GNOME on Arm's Mali driver.** The Plaid look on Plasma,
  Dolphin with the Network Drive and disc menus, SDDM as the login screen, Plasma's own power management in place of
  the GNOME image's screensaver. KDE picked 4K at 120 Hz by itself on the test monitor; the screen switched off and on
  40 times through KDE at 4K 120 Hz: the mode read back over SSH was right every time (not watched), and KWin's memory
  was flat over the second 20 (the test image). The test image had the desktop up 14.7 s into its second start; the
  GNOME test build's check read 20.0 s (which start that was is not on record; systemd's count, the kernel's own 5 s
  not included).
- **mpv plays 4K60 and HDR video without dropping frames (VID-6, VID-9).** The KDE edition's mpv script plays 4K and
  HDR video above 30 fps through KDE's video path. On the test image mpv dropped none of about 3,600 frames of 10-bit
  HDR10 HEVC, VP9 and AV1 4K60 clips and 2 of a heavy 8-bit AV1 stretch; mpv's default renderer on the GNOME test
  build dropped 29.5 %, 31.9 %, 33.9 % and 17 % of them. For HDR video the gain is the script's path through KDE, not
  the GPU driver: with mpv's own renderer chosen (`--vo=gpu-next`) the test image dropped 38 to 43 % of the 10-bit
  clips (of the heavy 8-bit AV1 stretch it dropped fewer than the GNOME test build: VID-6). The script's output (`--vo=dmabuf-wayland`), set by hand on the GNOME test build, also dropped none of the 10-bit
  frames (counted, not watched), but GNOME refused its 8-bit pictures, so it could not be the default there (VID-6). What the script costs is
  in VID-6: KDE draws those videos, and with its HDR setting off, as on the image, it shows HDR video tone-mapped to
  SDR. HDR output was not tried.
- **Firefox plays 10-bit VP9 at 4K60.** Firefox 162 dropped 58 and 57 % of a 10-bit HDR10 VP9 4K60 clip on the GNOME
  test build and 4.9 % on the test image (2.2 % with the screen at 60 Hz); 10-bit HEVC 2.7 and 5.0 % against 2.6 %.
  On the KDE image Firefox needs no helper library for 8-bit video (the GNOME images load one).
- **What the 5 Plus's releases added from 6.5 to 9.0,** where it is not about the 5 Plus's own hardware; each is
  described under its release below, and was tested on the 5 Plus unless this entry says otherwise. Pure Audio with
  playlists, and its guide; Cinemosk, DVD and Blu-ray folders and discs with their menus; *Play with mpv* in Chrome
  and Chromium; the yt-dlp nightly, kept current by Pro Updates 2.0.0; video driver 7.5.0 (6.0 had 4.0.0): the AV1
  write fence for Chrome and Chromium with the kernel's `vgem` module loaded at boot, hardware video kept in Chrome
  160 and later, and the fixes of 6.0.0 to 7.5.0; MPP `+pd36`; mpv 0.42; PipeWire 1.6.12; GStreamer 1.28.9; kernel
  6.1.191 with the recipe's 42 patches (6.0: 6.1.189 with 16), the USB audio recovery fixes (0030–0037) and the GPU
  fixes (0041–0043) among them; the first boot locking root when both root-password prompts are left empty; a
  machine ID of its own for each board; the firmware package pinned and trimmed; Chromium as a first-click install.
  Not for the 5B: the 5 Plus's boot firmware, fan table and eMMC pins, and kernel patches 0044 and 0045, which are in
  the kernel but concern the 5 Plus's Realtek network card (the 5B's port is the chip's own controller).
- **Checked on the 5B's own hardware.** Wi-Fi (AP6275P): on the release image it joined a network that offers WPA2 and
  WPA3, with WPA3 on 5 GHz, at a link rate of about 1 Gbit/s and with no packet loss to the router; switched off and
  on twice, it rejoined within 5 s each time. On the test image the radio switched off and on seven times over SSH,
  four with NetworkManager's Wi-Fi switch and three with the radio kill switch (rfkill), back within 2 s each time
  with 18 or 19 networks found and no restart needed (no network was joined on that image). Bluetooth: pairing and
  music to a streamer over A2DP, without stutter (the maintainer, by ear; the image prefers the SBC-XQ codec, and the
  codec in use was not read); off and on, it came back by itself in 15 to 17 s. Pure Audio ran on a 5B for the first
  time: 24-bit/96 kHz and 24-bit/192 kHz to a USB-to-optical adapter; the phone page showed BIT-PERFECT, from memory,
  with no missed-packet or underrun line in the kernel log (the test image, and 24-bit/192 kHz again on the release
  image). The maintainer played one video from Chrome with *Play with mpv* (the test image); a page with an hls.js
  player was not tried.

### New in this image (not in the 5 Plus's 9.0)
- **Pure Audio gives cores 6 and 7 their speed tuning back (AUD-5,
  [issue #11](https://github.com/defcom5-rockchip/pi-desktop/issues/11)).** Found on the test image after the 5B's
  first Pure Audio session: leaving Pure Audio switched the two cores' governor back by name only, and Linux restarted
  it with its defaults (`up_threshold` 95 instead of Armbian's 25, and three more settings) until the next restart.
  Pure Audio now saves the governor's own settings and writes them back. On the release image, after a session at
  24-bit/192 kHz, cores 6 and 7 read 1 / 25 / 10 / 200000 again. The 5 Plus's 7.0 to 9.0 have the fault; the fix comes
  with the 5 Plus's next release.
- **Spectacle, KDE's screenshot tool, on PrtScn** (and Super+Shift+S), with a section in the KDE How-To. The package
  and its shortcut are in the image (image and first-boot checks); the key was not pressed on the board.
- **The terminal greeting no longer shows "5.0" under its logo, nor "Kubuntu" (DSK-3).** The image's and the board's
  checks of the greeting pass; nobody compared it by eye.
- Ubuntu's updates up to 2026-12-25.

### Known
- **Chrome and Chromium drop frames of 10-bit HDR 4K60 video on KDE (VID-13).** Chromium 156 dropped 5.1 %, 12.6 % and
  14.6 % of 10-bit HDR10 HEVC, VP9 and AV1 4K60 clips with the screen at 60 Hz (6.6 %, 15.0 % and 18.6 % at 120 Hz),
  against 0.3 to 0.9 % on the GNOME test build (7.0 % in one of two AV1 rounds); Chrome 159 the same within a point.
  8-bit 4K60 video came out about the same on both, and a 24 fps HDR film dropped nothing. mpv plays such video
  without the drops: *Play link with mpv* on a link to it, or `mpv` with the stream's address (how the test ran). The
  maintainer tried *Play with mpv* from Chrome on one video; a page with an hls.js player was not tried. The 5 Plus's
  9.0 was not measured with this test.
- **Firefox still drops most frames of heavy 4K60 AV1 (VID-11).** A heavy 8-bit AV1 4K60 stretch: 69 % on the test
  image, 72 and 73 % on the GNOME test build. A 10-bit HDR10 AV1 4K60 clip: 99.7 % on both, a frozen picture by the
  page's counters on the GNOME build.
- **HDR output was not tried.** KDE's HDR setting is off on the image, so HDR video is shown tone-mapped to SDR.
- **Not tested on a 5B with this image (HW-3):** the original Orange Pi 5, the
  DisplayPort output, sound over HDMI and the headphone jack, Netflix and Prime Video, Cinemosk and discs, and HDR
  output (above).
- **Installing to the 5B's eMMC was tried after the release (2026-12-26):** once, with `flash-emmc.sh` from this image
  on a microSD card; the maintainer reported that the script's read-back check passed and that the board is up from
  the eMMC with the card out. The image has no `zstd`: run `sudo apt install zstd` first (EMMC-INSTALL.md).
- **YouTube in mpv needs Deno**, which is not in the image: Pro Updates offers it, ticked, the first time its window
  opens.
- As in the 5 Plus's 9.0: what the mpv script costs (VID-6); Cinemosk's *Open a film* plays a copied DVD folder
  without its menu (APP-3); the first boot accepts an empty password for your own account (SYS-6); in Pure Audio,
  Select all at the top of a share picks nothing, so open an album first (AUD-3).

## 9.0 — 2026-12-24

The Orange Pi 5 Plus edition, **Plaid Pi Plus 9.0**: 8.5 with video driver 7.5.0, an mpv script that plays 4K and HDR
video above 30 fps through KDE (HDR shown as SDR: KDE's HDR setting is off on the image), *Play with mpv* in the
right-click menu of Chrome and Chromium, the yt-dlp nightly with Pro Updates 2.0.0, kernel patch 0045, a machine ID of
its own for every board written from it, the firmware package pinned to the tested build, and Ubuntu's updates up to
2026-12-23. KDE Plasma 6.6 on Mesa's open Panfrost driver (still Ubuntu's 26.2.4) on the kernel's Panthor driver,
Ubuntu 26.04 packages, kernel `6.1.191-vendor-rk35xx` (tag `pi-desktop-9.0`, the same commit as 8.5's; the recipe
applies 42 patches, 0045 new). One image, `Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst` (1,458,991,752 bytes, 1.36 GiB). The Orange Pi 5B and 5 stay on 6.0, whose image is being rebuilt.

Checked: 173 of 173 checks of the image file (2026-12-23). Unless an item says otherwise, the board tests below ran
on one of two test images: the 9.0 test image of 2026-12-22 ("the test image": 9.0 with driver 7.0.0 and without the
mpv script; for the tests, 7.5.0's code and the script were loaded from a RAM disk), and, for Pro Updates, the yt-dlp
nightly and *Play with mpv*, an 8.5-based one (8.5 with kernel patch 0045, those files added by hand, 2026-12-20 and
2026-12-21). Compared with the test image, the release image has the same kernel, device trees, kernel modules,
initramfs, boot loader and firmware package, and differs in the video driver (7.5.0), the mpv script, the image
notice, the How-To and the build manifest, and in 41 files that change with every build (time stamps, caches, logs).
The release image on an Orange Pi 5 Plus (2026-12-24): 176 of 177 first-boot checks on the very first
boot; the miss is the desktop coming up 0.2 s past the check's 30 s limit while the card was resized. After a restart:
177 of 177, the desktop up in 15.2 s. Watched by the maintainer on the release image:
plain mpv, full screen, on two 4K60 HDR files (VP9 and AV1, shown as SDR), with no flicker, and on a heavy 8-bit
4K60 AV1 stretch, which looked great; the VP9 file's colours through mpv's own renderer (`--vo=gpu-next`) looked as
good as through the zero-copy output (watched one after the other). In short logged runs of the same files, mpv
printed "zero-copy output" for each, and a 1080p 24 fps clip stayed on mpv's renderer.

### Fixed
- **10-bit video flickered in mpv's `--vo=dmabuf-wayland` output** (found 2026-12-22, after 8.5's release). Where the
  picture moved, its right side and its bottom showed a later picture than the top left; still areas looked clean. The
  driver copies each 10-bit picture into the buffer that mpv hands to KDE, and KDE's GPU could still be reading the
  previous picture from it when the copy began. Video driver **rockchip-vaapi 7.5.0 Number Nine "Ticket to Ride"**
  first waits until the GPU has finished reading, at most 40 ms per picture. Measured on the test image from the
  picture on screen (clips that show their frame number in nine places, read about 185 times a second): with driver
  7.0.0 a picture made of two frames in 24 to 40 % of the samples of a 10-bit VP9 HDR10 4K60 clip (16 to 37 % with
  6.0.0), 18.5 % with 10-bit HEVC and 0.7 % with 10-bit AV1; with 7.5.0 none. Watched by the maintainer on the test
  image (2026-12-23), on an 81-minute 10-bit VP9 HDR10 4K60 file (shown as SDR, KDE's HDR setting off): no flicker
  with plain `--vo=dmabuf-wayland` and 7.5.0's code loaded from a RAM disk, nor with the mpv script, nor later with
  7.5.0's own driver file, where 7.0.0 had flickered the day before. 10-bit HEVC was measured, not watched; 10-bit AV1 was measured, and watched on the release image (2026-12-24): no flicker.
  mpv's default output and Firefox were not affected; 8.0's and 8.5's drivers, 5.0.0 and 5.5.0, make the same copy
  (read in their source, not run). 7.5.0 makes the copy into Firefox's pictures wait too (a precaution: Firefox never
  showed a mixed picture); Chrome's and Chromium's keep 7.0.0's copy. Firefox 162, and Chrome 159 on the builds that
  leave its pictures out, ran on builds of the fix (no mixed picture), not on 7.5.0's own driver file; Chromium was
  not run. Details: the driver's [7.5.0 notes](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v7.5.0)
  and KNOWN-ISSUES, Fixed in 9.0.
- **mpv dropped close to half the frames of HDR video at 60 fps and up to half in the heaviest 4K60 scenes on the 5
  Plus (VID-6, VID-9).** On Mesa's Panfrost driver mpv's default renderer, `gpu-next`, takes 20 to 24 ms of GPU time
  to draw a frame of HDR video, and at 60 frames a second a frame has 16.7 ms; full screen, the size of the video does
  not matter. A new mpv script in the KDE edition, `/etc/mpv/scripts/pidesktop-fastvo.lua`, plays 4K and HDR video
  above 30 fps with `--vo=dmabuf-wayland` and mpv's decoder queue instead, so KDE draws the picture; everything else
  keeps `gpu-next`. On 2026-12-21 (the 8.5-based test image with driver 6.0.0, 20 s runs of about 1,200 frames) a
  10-bit HDR10 AV1 4K60 video dropped 7-9 frames with the script and 524-604 without, its VP9 version 1-8 and 487-558,
  the heaviest stretch of an 8-bit AV1 4K60 video 5-10 and 457-588 (a light stretch 9 and 20-27), and 10-bit HDR10
  HEVC at 1080p60 full screen 7-8 and 519-556. With 7.5.0's code (2026-12-23, plain `--vo=dmabuf-wayland`, without the
  script's decoder queue) a 10-bit HDR10 VP9 4K60 clip dropped 4 of about 1,200 frames at 60 Hz and 8 at 120 Hz, and
  467 to 492 with `gpu-next` (`gpu-next` on 7.0.0; its HDR pass costs the same with every driver). The maintainer
  watched the script with 7.5.0's code on the 81-minute file on the test image: no flicker; mpv counted no frame
  dropped by the decoder and 11 by the output (how long it ran was not recorded). On the release image (2026-12-24) the maintainer also watched 10-bit HDR10 AV1 4K60 video through the script, with no flicker, and a heavy 8-bit AV1 4K60 stretch, which looked great; 10-bit HEVC through it was measured, not watched. The cost: KDE draws those videos: it scales them and, with its
  HDR setting off as on the image, shows HDR video tone-mapped to standard range (SDR; HDR output was not tried), so
  mpv's picture settings and Cinemosk's choices do not apply to them (24 fps films, DVDs and Blu-rays keep them). `mpv
  --vo=gpu-next FILE` plays a file with mpv's own renderer; KNOWN-ISSUES VID-6 has the rest.
- **Every board written from the same image had the same machine ID (SYS-7)** (found 2026-12-21). The build left
  `/etc/machine-id` empty, as it should, but a package installed later in the build made D-Bus's copy
  (`/var/lib/dbus/machine-id`), and at the first boot systemd took the ID from that copy: every board from one image
  had the ID made on the build computer. That was so for the 8.0 and 8.5 images; the 6.0, 6.5, 7.0 and 7.5 release
  images ship without the copy (checked 2026-12-23). The journal, D-Bus and some DHCP clients use it, so two such
  boards on one network can be taken for the same client (on the 8.5 image, an IPv4 DHCP request on the automatic
  wired connection names the network card instead, checked on one board on 2026-12-24; the rest was not tested). The
  9.0 image ships with an empty `/etc/machine-id` and no D-Bus copy. Checked on the test image (2026-12-22) and on the
  release image (2026-12-24): the board made its own ID at the first boot. Boards set up from 8.0 or 8.5 keep the
  shared ID until it is changed: two commands in SYS-7 (added after the release, 2026-12-25).
- **Rarer faults in the video driver** (drivers 6.0.0 and 7.0.0, found after 8.5's release while testing a user's
  report and in a review of the driver's code; 7.5.0 contains both; measured on the 8.5-based test image, 2026-12-21
  and 2026-12-22). 10-bit video at a width that is not a multiple of 4 (YouTube's 480p HDR VP9 stream is 854×480), or
  at an odd height, made the kernel log a line for every picture (seen with 8.5's driver, 5.5.0); such pictures are
  now repacked on the CPU. 6.0.0 also checks the RGA engine's 10-bit output against the CPU's before it trusts it:
  with an RGA library that lacks the engine's 10-bit mode, as some other systems have, 10-bit pictures were green and
  purple (reproduced with 5.5.0 and librga 1.10.3; the image's own librga is not affected). The faults below were
  measured with 6.0.0; 5.5.0 was not run for them. VP9 pictures of odd width or height lost their last row of colour
  samples and the last colour sample of each row. A 10-bit VP9 clip at 1434×806 ended FFmpeg with a segmentation fault
  in 13 of 30 runs (now it plays to its end; its picture is still not right at that width). AV1 streams with order
  hints switched off, which are rare, did not decode. The driver also checks what a program hands it before using it.
  Details: the driver's [6.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v6.0.0) and
  [7.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v7.0.0) notes.

### New
- ***Play with mpv*** (1.5.0, Plaid Pi's own) in the right-click menu of Chrome and Chromium: *Play link with mpv* on a
  link to a video (on YouTube, its thumbnail or title) and *Play page with mpv* on the page. The video opens in mpv's
  own window; a video in a playlist brings the whole playlist (> and < go to the next and the previous video). An
  extension and a small helper program (a native-messaging host) that hands mpv one http or https address, with
  certificate checks on, and takes requests from that extension only. Both browsers are first-click installs on the
  KDE image; once installed, each adds the extension by itself when it starts, without asking, and the entries
  are there from then on. Chrome's Safety Check may list *Play with mpv* as not from the Chrome Web Store: it
  is Plaid Pi's own, choose *Keep*. For Firefox the How-To recommends ff2mpv, which you install yourself; Plaid Pi
  does not ship it (its licence adds a restriction on use). Checked on an Orange Pi 5 Plus with 1.5.0 on the 8.5-based
  test image (2026-12-21): the maintainer played videos from both browsers' menus and went to the next video of a
  YouTube playlist; the helper's own test passes its 33 cases. On the test image's first boot the files were in
  place for both browsers and the helper started mpv when given an https address; the browsers were not started there.
- **yt-dlp in the image, the nightly build** (`/usr/local/bin/yt-dlp`, 2026.12.18.232715, unmodified). mpv opens
  YouTube links through it. YouTube changes break older yt-dlp releases every few weeks, so Pro Updates 2.0.0 (below)
  offers each new nightly when you open it. The build checks it with Pro Updates' own code and pins: the release's
  checksum list must carry a good signature from the yt-dlp signing key that Pro Updates pins, the file must match it,
  and its version must be no older than Pro Updates' minimum; otherwise the image is not made. YouTube also needs
  Deno, which is not in the image: Pro Updates offers it.

### Changed
- Video driver rockchip-vaapi 7.5.0 (was 5.5.0; 6.0.0 and 7.0.0 were in no released image); the kernel rebuilt with
  patch 0045 (42 patches, the same source commit).
- **Pro Updates 2.0.0** (was 1.5.0) has a section for two programs that live outside apt. The yt-dlp nightly: each
  time the window opens it looks up the newest nightly, checks its signature and offers the update; it never goes
  back to an older nightly. Deno, the JavaScript runtime yt-dlp needs for YouTube, at one pinned release (2.9.9, arm64,
  by the checksums of its download and of the program): offered, ticked, the first time the window opens. Each install
  downloads over https, checks the signature or the pins, runs the new program once as the `nobody` account to see
  that it names its version, and only then replaces the old one; on any failure the old file stays. A newer Deno pin
  comes with a newer Pro Updates, which on Plaid Pi comes with a new image. Checked on an Orange Pi 5 Plus with the
  8.5-based test image (2026-12-20, an earlier build of 2.0.0, from before the code reviews' fixes; the final
  package's own tests ran on the board too): Pro Updates' helper installed Deno 2.9.9 and the yt-dlp nightly
  (signature good), a second pass downloaded nothing, yt-dlp listed a YouTube video's formats through Deno, and mpv
  played that video's 2160p60 AV1 stream with 13 of about 3,400 frames dropped in 56 s; the maintainer: "looks
  great". The window's own buttons for the two programs
  were not pressed on a board; the helper they call was run there. On the test image's first boot
  yt-dlp was first on the `PATH` and ran, and Deno was not installed yet.
- **Kernel patch 0045** (`r8169`, the 5 Plus's Ethernet driver). When the driver resets its transmit ring it now frees
  the packet of every entry that holds one; before, an entry with a length of 0 kept its packet across the reset, and
  the packet was later counted twice (a kernel bug check) or leaked. No path in this kernel makes such an entry (one
  did before upstream commit c71e3a5cffd5, which this kernel has), so in use nothing changes: it is a guard. On a test
  build with that older fault put back and scatter-gather switched on, on the 5 Plus, the unpatched clean-up left
  packets behind 9 times, used them again and counted 2 twice; with 0045, none (it freed 579 such packets). Mainline
  Linux has the same clean-up code. On the 8.5-based test image (2026-12-20): 20 of 20 large NFS reads over a
  2.5 Gbit/s link, no transmit timeout, no kernel warning.
- **The firmware package is pinned.** The Armbian framework builds `armbian-firmware` from the newest commit of
  Armbian's firmware repository on the day of the build, and the first 9.0 test build picked up newer commits by
  itself that no card test had run with (new files for a Qualcomm Wi-Fi/Bluetooth card among them). From 9.0 the
  build takes commit 316863bc of 2026-12-12, the one 8.5's package was built from: 9.0 has 8.5's firmware package. The
  pin is in the recipe, `framework/config/sources/git_sources.json`, which the recipe README's build step copies into
  the framework checkout.
- **The KDE How-To** on the desktop has two new paragraphs: *Play with mpv* (with ff2mpv for Firefox and Deno for
  YouTube), and 4K and HDR video through KDE's video path. The image notice (`/usr/share/doc/pi-desktop/copyright`)
  lists the mpv script, yt-dlp and *Play with mpv*.
- **Ubuntu's updates up to 2026-12-23**, 30 packages built from 8 source packages: curl, Samba's libraries and tools,
  Perl, Kerberos, shadow (`passwd`, `login.defs`), libcaca, liberror-perl and linux-libc-dev (the kernel headers
  programs build against; the kernel itself is unchanged). Apart from these, the video driver, Pro Updates and the
  rebuilt kernel (8.5's version number, now with 0045), every package has the version 8.5 shipped.
- Mesa stays at Ubuntu's 26.2.4: Ubuntu has no Mesa 26.3 for 26.04, and a new Mesa series under the desktop, mpv and
  the browsers needs the full GPU tests first.

### Known
- **What the mpv script costs (VID-6).** KDE draws 4K and HDR video above 30 fps: mpv's scaling filters, shaders,
  debanding and tone-mapping settings, and Cinemosk's choices, do not apply to it, and the GPU has little to spare.
  KDE's HDR setting is off on the image, so KDE shows HDR video tone-mapped to standard range (SDR); HDR output was not
  tried. `mpv --vo=gpu-next FILE`, or
  `mpv --script-opts=pidesktop_fastvo-enable=no FILE`, plays a file with mpv's own renderer, as 8.5 did.
- **Boards set up from 8.0 or 8.5 keep their shared machine ID (SYS-7)** until it is changed; two commands give such
  a board its own (added after the release, 2026-12-25).
- **The terminal greeting shows "5.0" under its logo, and "Kubuntu" in KDE's terminal (DSK-3)**: cosmetic; a one-time
  fix is in KNOWN-ISSUES (added after the release, 2026-12-25).
- **YouTube in mpv needs Deno**, which is not in the image: Pro Updates offers it, ticked, the first time its window
  opens.
- Cinemosk's *Open a film* still plays a copied DVD folder without its menu (APP-3); not fixed in 9.0. Use *Play a
  DVD or Blu-ray folder* for copied discs.
- Firefox still drops frames in the heaviest 4K60 AV1 scenes (VID-11); not measured again on 9.0.
- As in 8.5: Pure Audio stopped once with the USB adapter on the USB-C port (AUD-4; a USB-A port has not been tried
  yet); to start the 5 Plus after Shut down, switch its power off and on; Wi-Fi and Ethernet on the same network can
  leave the wired port without routes (NET-3), seen once, under investigation; the first boot accepts an empty
  password for your own account (SYS-6); in Pure Audio, Select all at the top of a share picks nothing, so open an
  album first (AUD-3); installing to the 5 Plus's eMMC is untested (HW-2).

## 8.5 — 2026-12-16

The Orange Pi 5 Plus edition, **Plaid Pi Plus 8.5**: 8.0 with video driver 5.5.0, mpv `0.42.0-1~pd6`, kernel patch
0044 for the wired network, Cinemosk's *Open a film* full screen, the 8.0 Pure Audio guide (with one more
troubleshooting row) in the image, and Ubuntu's updates up to 2026-12-16. KDE Plasma 6.6 on Mesa's open Panfrost
driver on the kernel's Panthor driver, Ubuntu 26.04 packages, kernel `6.1.191-vendor-rk35xx` (tag `pi-desktop-8.5`,
the same commit as 8.0's; the recipe applies 41 patches, 0044 new). One image,
`Plaid-Pi-Plus-8.5-orangepi5-plus.img.zst` (1,453,505,142 bytes, 1.35 GiB). The Orange Pi 5B and 5 stay on 6.0, whose
image is being rebuilt.

Checked: 155 of 155 checks of the image file (2026-12-16). Unless an item says otherwise, the board tests below ran
on a test image, 8.0 with 8.5's kernel and mpv ("the test image"). Compared with it, the release image has the same kernel, device trees, modules
and boot loader; apart from the video driver, Cinemosk's *Open a film* change, the Pure Audio guide and the 8.5
names and notice, only Ubuntu's updates of 2026-12-14 to 2026-12-16 differ. The release image on an Orange Pi 5 Plus
(2026-12-16): 170 of 171 first-boot checks on the very first boot; the miss is the desktop coming up 2.3 s past the
check's 30 s limit while the card was resized. After a restart: 171 of 171, the desktop up in 14.5 s.

### Fixed
- **Chrome 160 would decode video in software (VID-12).** From version 160 (due on Chrome's stable channel
  2027-01-05) Chrome and Chromium clear each new picture buffer with a VA-API video-processing call; driver 5.0.0
  does not support that call, so the browser fell back to the CPU. Video driver **rockchip-vaapi 5.5.0** answers it,
  for Chrome and Chromium only. On an Orange Pi 5 Plus with the test image and the 5.5.0 code, Chrome Beta 160
  decoded 4K60 VP9 and AV1 on the video engine and dropped 3 to 11 of about 7,500 frames in two minutes (11 in one
  AV1 run with the image's own driver binary); Chrome 159 dropped none, as with 5.0.0. Chromium 160 takes the same
  path but was not tried. Details: the driver's
  [5.5.0 notes](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.5.0).
- **mpv's `--vo=dmabuf-wayland` showed 8-bit video out of order** (found after 8.0's release). mpv's default output
  and 10-bit video were not affected, but VID-6 and VID-9 suggest `--vo=dmabuf-wayland` for 4K60. With 8-bit video the driver gave
  mpv the decoder's own buffer for a picture instead of a copy ("zero-copy"); mpv kept that buffer and showed later
  pictures through it, so a picture or two from before came back many times a second. Driver 5.5.0 gives the player
  a copy unless it asks for every picture it shows and waits for each; mpv `~pd6` does, so it keeps zero-copy. With
  a 4K60 HEVC clip (8-bit) that carries its picture number as a barcode, four aspect changes, then 6 s of the
  composited screen read back on the test image (2026-12-16): 158 steps backward with driver 5.0.0 and 8.0's mpv;
  none with 5.5.0, with either 8.5's mpv or 8.0's.
- **The Orange Pi 5 Plus's wired network could stop sending for up to two minutes** (found 2026-12-10, after 8.0's
  release; kernel patch 0044). Its Ethernet ports (Realtek RTL8125, `r8169` driver; one was measured) could stop
  transmitting for 5 to 110 seconds until the driver's watchdog reset the chip; in Pure Audio the phone page stopped
  answering while the next tracks were copied from an NFS share (the music already in memory played on). The
  driver's transmit clean-up could take a packet it had just handed to the chip for one already sent and clear it: a
  read barrier, which makes the processor read two values in the right order, was missing; 0044 adds it. On the
  test board, in one boot (2026-12-11), the patched driver stalled in none of 200 large NFS reads and the unmodified
  one in 3 of 40. Every 5 Plus image from 6.5 to 8.0 has the bug.

### Changed
- **Cinemosk's *Open a film* plays full screen** (it opened mpv in a window). Watched on the 8.5 image. It also
  hands a file picked inside a `VIDEO_TS` folder to the disc player; that path has not been tested.
- **mpv `0.42.0-1~pd6`** (was `~pd4`; still held). It adds upstream pull request 18767: mpv holds back four
  hardware-decoded frames before the video output. On the 5 Plus the default renderer then dropped about 800 instead
  of about 1,390 frames in 30 s of a 10-bit AV1 4K60 clip, and played at full speed instead of 0.87 times full speed
  (measured 2026-12-10 with the test build `~pd5`, which has the same change). It costs about 100 MiB more memory
  while 4K video plays. It also has the `--vo=dmabuf-wayland` fix above.
- Video driver rockchip-vaapi 5.5.0 (was 5.0.0); the kernel rebuilt with patch 0044 (41 patches, the same source
  commit).
- **The Pure Audio guide in the image** is the 8.0 guide, with playlists, plus one troubleshooting row: "The music
  stops, and Pause then Play does not start it again": unplug the USB DAC or adapter, wait five seconds and plug it
  back in (AUD-4). It is attached to the release as `Pure-Audio-Guide-8.5.pdf`.
- **Ubuntu's updates up to 2026-12-16**, 95 packages built from 29 source packages: libva (the VA-API library), the
  GCC 16 runtime, CUPS, GnuPG, binutils, Avahi, Pango, libheif, Perl, libgphoto2, dpkg, APT, setuptools, OpenLDAP, jq,
  DjVuLibre, xdg-desktop-portal, xdg-dbus-proxy, wget, tar, sudo, rust-coreutils, rsyslog, popt, patch, libXi, libgd,
  libarchive and JPEG XL. Apart from these, the video driver, mpv, libmpv2 and the rebuilt kernel (8.0's version
  number, now with 0044), every package has the version 8.0 shipped.

### Known
- **New: Pure Audio stopped once with the USB adapter on the USB-C port (AUD-4).** During a listening session the
  sound stopped and Pause then Play did not start it again; the USB-C port's USB controller raised no more interrupts, and the
  kernel logged nothing. If it happens: unplug the adapter, wait five seconds and plug it back in; that started the
  music again. Seen once, cause unknown; a USB-A port has not been tried with the same adapter yet.
- **Newly listed: Cinemosk's *Open a film* plays a copied DVD folder without its menu (APP-3).** Use Cinemosk's
  *Play a DVD or Blu-ray folder* for copied discs; it finds the disc in the folder and plays it as a disc.
- Firefox still drops frames in the heaviest 4K60 AV1 scenes (VID-11); not measured again on 8.5. With driver 5.5.0
  a shorter run dropped about as many frames as with 5.0.0.
- As in 8.0: to start the 5 Plus after Shut down, switch its power off and on; Wi-Fi and Ethernet on the same network
  can leave the wired port without routes (NET-3), seen once, under investigation.

## 8.0 — 2026-12-09

The Orange Pi 5 Plus edition, **Plaid Pi Plus 8.0**: 7.5 with video driver 5.0.0 and the `vgem` module for its AV1
write fence, MPP `+pd36`, the first-boot root fix, playlists in Pure Audio, a correct GL line in the terminal banner
and Ubuntu's updates up to 2026-12-08, Mesa 26.2.4 among them. KDE Plasma 6.6 on Mesa's open Panfrost driver on the
kernel's Panthor driver, Ubuntu 26.04 packages, kernel `6.1.191-vendor-rk35xx` (tag `pi-desktop-8.0`, the same commit
as 7.5's, rebuilt with `CONFIG_DRM_VGEM=m`; the recipe applies the same 40 patches). One image,
`Plaid-Pi-Plus-8.0-orangepi5-plus.img.zst` (1,446,108,735 bytes, 1.35 GiB). The Orange Pi 5B and 5 stay on 6.0, whose
image is being rebuilt. Checked: 148 of 148 checks of the image file (2026-12-08), and on an Orange Pi 5 Plus
(2026-12-09) 171 of 171 first-boot checks, and 172 of 172 again after Pro Updates, the first-click apps and a restart.

### Fixed
- **Chrome and Chromium flickered in the lower picture in demanding 4K60 AV1 scenes (VID-10).** The browser composites
  each picture from its own buffer without waiting, and the driver copies the decoded picture into that buffer after
  it has handed the picture back; in heavy scenes the copy could still be running when the browser showed the buffer,
  so for one screen update the lower part showed an earlier picture. Video driver **rockchip-vaapi 5.0.0 Number Nine
  "Imagine 128"** puts a write fence on the buffer before the picture goes to the decoder and signals it once the copy
  has landed, so the GPU, the compositor and the screen wait for it. The fence comes from the kernel's `vgem` module:
  8.0's kernel builds it (`CONFIG_DRM_VGEM=m`) and the image loads it at every boot (`/etc/modules-load.d/vgem.conf`),
  before any browser starts. Checked on the 8.0 test image (Chrome 158, a local copy of YouTube's 4K60 AV1 stream at
  120 Hz, a six-minute stretch of hard scenes, a recorder that reads every screen update): 134 flashes of an older
  picture with the fence switched off, 0, 2 and 0 with it on in three runs, 0.9–1.0 % of frames dropped. On the
  release image Chrome 159 played a YouTube video at 4K60 in AV1, and its dropped-frame count stopped at 64, all at
  the start (not measured for flicker). Not checked: Chromium (it takes the same path). Details: the driver's
  KNOWN-ISSUES, KI-16.
- **The first boot left root on Armbian's `1234` when both root-password prompts were left empty (SYS-6).** The image
  is still built with `1234` and keeps it until the setup is finished. A typed root password replaces it, as before;
  two empty answers now lock root when the setup is finished, so no password logs in as root and `sudo` does the work.
  A setup that is cut short (a power cut, or a user name that is empty, starts with a digit or holds anything but
  letters and digits, which ends it) starts again at the next login as root, which still takes `1234` (or the root
  password you typed). Ctrl-C at the user-name question after two empty answers ends the setup without an account and
  leaves `1234`, with a warning. The name of a system account or group (`root`, `nobody`, `users` and the like) is
  refused as a user name, an account password that `passwd` refuses is asked again, and an account made without a
  password gets a warning. The image's copy of Armbian's first-login script (GPL-2.0) now says in its header that it
  was changed, and the image notice lists the edits. Checked on an Orange Pi 5 Plus with the release image: two empty
  answers, "Root is now locked", `passwd -S root` shows `L`, still locked after Pro Updates and a restart. The other
  paths (a typed password, refused names and passwords, Ctrl-C, a power cut) were replayed in a virtual machine with
  the 7.5 image's files and the same edits (Ctrl-C and the power cut with an earlier version of them).
- **Heavy 4K AV1 scenes decode faster** (MPP `+pd36`, our patch 0010). MPP's AV1 parser stepped over each tile's data
  one byte at a time and the decoder waited for it: about 9 ms before a 400 kB frame, 14.8 ms on average before frames
  of 400 kB or more. In the heaviest 13 seconds of a YouTube 4K60 stream the decoder went from 84 % to 96 % busy, and
  decoding flat out from 58.6 to 67.2 pictures a second. Pictures are bit-identical (276 conformance vectors, eight 4K
  clips, 284 raw files, both builds compared). Chrome still drops frames there: about 180 a run in those 13 seconds,
  most of its 0.9–1.0 % over the six-minute stretch.
- **A heap overflow on AV1 streams with Dolby Vision metadata** (MPP `+pd36`, Rockchip's commit c1ce7e1a by Yanjun
  Liao; reported by nyanmisaka in rockchip-linux/mpp issue #971). When a Dolby Vision metadata block followed a
  smaller HDR10+ one, MPP wrote past a heap buffer; the sample file in the report crashed the decoder. The same build
  has Rockchip's 122235c7, also by Yanjun Liao (HDR metadata copied into a picture only when the player asked for it),
  and UtsavBalar1231's pull request #1011 (an out-of-bounds read on layered AV1 streams; not yet merged upstream).
- **The terminal banner's GL line named libmali on the Panthor image.** It printed a fixed "libmali … · OpenGL ES 3.2"
  line, which on Mesa read "libmali · OpenGL ES 3.2", wrong on both counts. It now asks the GL stack in use: "Panfrost
  · Mesa 26.2.4 · OpenGL ES 3.1" on this image.

### New
- **Playlists in Pure Audio.** The queue on the phone page is a playlist: add to it, play next, move and remove
  tracks, undo, save, load, rename and delete playlists, sort, randomize, remove duplicates or missing files, shuffle
  by track or by album and repeat one or all, without stopping the track that is playing (loading a playlist stops it;
  removing the track that is playing starts the next). The shuffled order is worked out in advance, so the next tracks
  are still copied to memory and play gaplessly; Repeat one restarts a track after about a second of silence. The
  guide in the image's Documents folder was written for 7.0 and has no playlists section (AUD-3); the 8.0 guide, with
  playlists, is attached to the release as `Pure-Audio-Guide-8.0.pdf`. Saved playlists are `.m3u8` files in
  `~/.local/share/wiim-hires/playlists`, with tracks named by their place in the music folder; `.m3u` and `.m3u8`
  files already in the music folder can be loaded too. Checked: the app's own tests (79 API and 61 page checks, 18 of
  18 gapless track changes, a restart) and three review rounds; on the release image, a 12-track playlist made from
  the phone page and saved.

### Changed
- Video driver rockchip-vaapi 5.0.0 (was 4.5.0); MPP `1.5.0+git20260805.a8b19653+ds-0ubuntu1~rk1+pd36` (was `+pd35`);
  the kernel rebuilt with `CONFIG_DRM_VGEM=m` and `vgem` loaded at boot on this (Panthor) image.
- **Ubuntu's updates up to 2026-12-08**, 88 packages built from 24 source packages: Mesa 26.2.4 (was 26.0.8; it links
  LLVM 22, so `libllvm22` and `libz3-4` come in and `libllvm21` goes), libdrm 2.4.134, BlueZ, Xwayland, and security
  updates to glibc, D-Bus, OpenSSL, Samba, util-linux, Perl, ALSA, shadow (`passwd`), expat, GPGME, ICU, JPEG XL,
  nghttp2, OpenJPEG, parted, libsndfile, libtiff, zstd, rsyslog and the kernel headers package. Apart from these, the
  video driver, MPP and the rebuilt kernel, every package has the version 7.5 shipped.
- The image notice (`/usr/share/doc/pi-desktop/copyright`): the kernel patches carry the licence of the files they
  change (it said GPL-2.0 for all of them); the boot splash paragraph lists Plymouth's own copyright lines; a new
  paragraph lists the edits to Armbian's first-login script.

### Known
- **New: Chrome 160 and Chromium 160 will decode video in software with this driver (VID-12).** From version 160
  (Chrome's is due 2027-01-05) the browser clears each new picture buffer with a video-processing call; driver 5.0.0
  has no video-processing entry point, so the browser falls back to software decoding. A driver build that adds the
  entry point played Chrome Beta 160's video in hardware on 2026-12-07; when it is released it will be a package to
  install by hand.
- **New: Firefox drops frames in the heaviest 4K60 AV1 scenes (VID-11).** Measured on the release image with Firefox
  162 and the same six-minute stretch as Chrome (a local copy of the stream), five minutes of it: 103 frames dropped
  in the first 50 seconds (51 in the first 10), almost none in the other lighter minutes, bursts in the three heaviest
  stretches, 20.6 % over the five minutes. There the decoder manages 70–77 pictures a second flat out, against 85–87
  elsewhere; Chrome drops far fewer there (0.9–1.0 % over the whole stretch), Firefox falls behind. VP9 4K60 in
  Firefox: 1.2 % dropped over three minutes, nearly all in the first two minutes; HEVC Main 10 4K30: 1.1 %. All on the
  video engine.
- **Measured again: 10-bit 4K60 in mpv (VID-9, VID-6).** A downloaded 4K60 HDR10 YouTube video, 20 s per run (about
  1,200 frames): its AV1 version dropped 912 frames with mpv's default renderer `gpu-next` and 215 with
  `--vo=dmabuf-wayland`; its VP9 version 529–534 and 3–5. VID-9 has a command that plays a YouTube video's VP9 version
  with `--vo=dmabuf-wayland` (mpv opens YouTube links through yt-dlp, which is not on the image).
- In Pure Audio, Select all ticks only the tracks listed in the folder you are in (an album's Disc or Side folders are
  listed with it): at the top of a share, which holds only album folders, it ticks nothing. To queue a whole share,
  open its albums and use + Add folder.
- As in 7.5: to start the 5 Plus after Shut down, switch its power off and on (its power button turns the board off
  but does not wake it); Wi-Fi and Ethernet on the same network can leave the wired port without routes (NET-3), seen
  once, under investigation.

## 7.5 — 2026-12-03

The Orange Pi 5 Plus edition, **Plaid Pi Plus 7.5**: 7.0 with video driver 4.5.0, three GPU fixes in the kernel, one
Dolphin default and Ubuntu's updates up to 2026-12-01. KDE Plasma 6.6 on Mesa's open Panthor GPU driver, Ubuntu 26.04
packages, kernel `6.1.191-vendor-rk35xx` (tag `pi-desktop-7.5`, the same commit as 7.0's; the recipe applies 40 patches,
numbered 0001–0043 with gaps, of which 0041–0043 are new). One image, `Plaid-Pi-Plus-7.5-orangepi5-plus.img.zst`
(1,435,668,868 bytes, 1.34 GiB). The Orange Pi 5B and 5 stay on 6.0. Checked: 142 of 142 checks of the image file
(2026-12-01), and on an Orange Pi 5 Plus (2026-12-02) 167 of 167 first-boot checks after one restart; on the very first
boot 166 of 167, because resizing the card brought the login screen up after 31 s, 1 s past the check's limit.

### Fixed
- **Chrome and Chromium froze the picture when a video switched codec.** YouTube can start a 4K video in VP9 and move it
  to AV1 partway through (on our test video, about 20 seconds in, when it happened). In Chrome and Chromium the picture
  then stuck on the last pictures of the old codec while the sound played on; a reload helped only when the video then
  started on AV1. When the browser restarts its video decoder at the switch, it hands the driver the picture buffers it
  shows; the old driver ignored them and wrote into buffers of its own that nobody showed. Video driver
  **rockchip-vaapi 4.5.0 Number Nine "Pepper Pro"** puts each picture into the browser's buffers. Checked on an Orange
  Pi 5 Plus: across the switch the driver took every buffer Chromium 156 and Chrome 158 handed it (Chrome with a source
  build of the same driver code) and the picture kept moving; Firefox (VP9) and mpv still decode in hardware. On the
  7.5 release image, Chrome's picture kept moving through the switch (by eye), and Firefox played the test video's 4K60
  AV1 on the video engine (the AV1 decoder's interrupt rate showed it; smooth by eye). In the most demanding scenes Chrome and Chromium can now flicker instead (see Known below,
  VID-10). Not checked: a long browsing session, a 10-bit video that switches codec (YouTube sent the test video as
  8-bit), and the Plaid Pi 6.0 image for the Orange Pi 5B and 5 (driver 4.0.0). Details: the driver's KNOWN-ISSUES, KI-23.
- **The GPU was never slowed down for heat** (kernel 0043). With the Panthor GPU driver the kernel's heat protection
  left the GPU out: at 85 °C it slowed the CPUs, while the GPU kept its full clock up to the 115 °C critical shutdown.
  The GPU now has the same 85 °C limit as the CPUs. Checked with the limit set 2 °C above the board's temperature for a
  test: the GPU stepped down to 400 MHz with the CPUs; in an earlier test with the first form of this change it
  returned to full speed once the load stopped. Not checked: a board that reaches 85 °C by itself.
- **A GPU speed change while the GPU was going to sleep or waking up could freeze the board** (kernel 0042, our fix).
  The new speed was sent to the GPU's clock while that clock was switched off; the board froze and its watchdog (a
  timer that restarts a hung board) restarted it, with nothing in the logs. Now the change waits until the GPU wakes.
  On 7.0 this needed someone to change the GPU's limits by hand at that moment; in 7.5 the heat protection (0043)
  changes them on its own, so the two fixes ship together. Checked: a stress test that froze the board within seconds
  without 0042 (on a test kernel with 7.0's Panthor driver) ran 10 minutes without a freeze on 7.5's kernel (1.5
  million speed changes, none sent while the clock was off), and 30 minutes on an earlier test kernel with the same fix.
- **The GPU's "performance" speed setting ran it at 200 MHz** (kernel 0041). This matters only if you or a tool switched
  the GPU's speed setting (its "governor") away from the default. After the GPU's first idle moment, `performance` left
  it at its lowest clock, a fifth of its full 1 GHz (by reading the code, a fixed speed set with `userspace` had the
  same problem; not tested). A GPU benchmark run after a tool that selects `performance` (sbc-bench in review mode
  leaves it set) measured the GPU at that clock: glmark2 scored 994 instead of 2642. 0041 is a fix queued in upstream
  Linux for its next release and marked for its stable kernels. Now `performance` holds 1 GHz after idle and, by the
  code, `userspace` keeps the speed it was given. The default (`simple_ondemand`) was not measurably affected: it raises
  the clock again at its next check, and on 7.0 it still reached 1 GHz under load (glmark2 2642).
- **Network Drive's folder button asked for a password.** It opened the drive in Dolphin, and Dolphin also brought back
  the tabs of its last session; a tab that had browsed the NAS directly (an `smb://` address) asked for that share's
  password, although Network Drive had already mounted the drive with its stored login. Dolphin now opens just the
  folder it is asked for. To have it restore your tabs again: Configure Dolphin… ▸ Interface ▸ Folders & Tabs ▸ "Show
  on startup": "Folders, tabs, and window state from last time". On the 7.5 release image the folder button opened a
  drive with no password prompt (by eye).

### Changed
- Video driver: rockchip-vaapi 4.5.0 Number Nine "Pepper Pro" (was 4.0.0).
- **Ubuntu's updates up to 2026-12-01**, 16 packages from 12 sources: ca-certificates, expat, git, jq, libevent, Cyrus
  SASL, S-Lang, libsndfile, SQLite, rsync (3.5.2, was 3.4.1), rsyslog and zip. No package was added or removed; apart
  from these, the video driver and the rebuilt kernel, every package has the version 7.0 shipped.

### Known
- **New: Chrome and Chromium flicker in the lower picture in demanding 4K60 AV1 scenes (VID-10).** In the hardest
  scenes the browser can show a picture before the driver has finished copying it in, so for one screen update the
  lower part shows an earlier picture. Firefox is not affected. Making the browser wait for every picture removed it by
  eye in our test but dropped 12–25 % of the frames in those scenes, so it is not the default; the fix is planned for
  version 8.
- As in 7.0: to start the 5 Plus after Shut down, switch its power off and on (its power button turns the board off but
  does not wake it); Wi-Fi and Ethernet on the same network can leave the wired port without routes (NET-3), seen once,
  under investigation.

## 7.0 — 2026-11-29

The Orange Pi 5 Plus edition, **Plaid Pi Plus 7.0**: **Pure Audio**, the board as a quiet music player for a USB DAC that you
run from a phone, and eight USB driver patches that bring the kernel's error recovery for USB audio up to current Linux. KDE Plasma 6.6 on Mesa's open Panthor GPU driver, Ubuntu 26.04 packages,
kernel `6.1.191-vendor-rk35xx` (tag `pi-desktop-7.0`: 6.5's tree with patches 0029–0040 added). One image,
`Plaid-Pi-Plus-7.0-orangepi5-plus.img.zst` (1.34 GiB). The Orange Pi 5B and 5 stay on 6.0. Checked on an Orange Pi 5 Plus:
164 of 164 first-boot checks on the board, after one restart (163 of 164 on the first boot, which also resizes the card and took 50 s to reach the desktop), and 137 of 137 checks of the image file.

### Added
- **Pure Audio** (the Pure Audio menu entry, or `pure-audio on`). The desktop closes, with no restart, and the board plays
  your music to a USB DAC with mpv straight to the DAC: no PipeWire, no volume control on the board, no resampling when
  the DAC takes the file's rate, gapless, from copies of the coming tracks in memory. You browse (folders, albums, artists; Refresh
  picks up music just added), queue and control it from a phone or tablet at `http://<board>:8930/`; the page names the
  DAC it plays to. The page shows BIT-PERFECT when nothing on the board changes
  the samples, or says what changed: a rate the DAC does not take, a 24-bit file sent as 16-bit, a lossy or DSD file,
  the DAC's own volume turned down or muted. It cannot see the USB link, the cable or what the DAC does. The music
  comes from NFS shares (`pure-audio share NAS:/volume1/Music`: read-only, several at once, mounted on first use so the
  board boots without the NAS; Synology's `#recycle`, `#snapshot` and `@eaDir` folders are left out). While it plays,
  Wi-Fi is off when Ethernet carries the connection, Bluetooth is off, the player is pinned to one big core at real-time
  priority with the DAC's USB interrupt on the same core, no desktop audio server starts even when someone logs in, and
  the fan stays off until the chip reaches 70 °C (off again below 60 °C). The page's Desktop button switches back; Restart restarts
  the board to the desktop, also when Pure Audio is set to start at power-on (`pure-audio boot on`); Shut down turns it
  off. It is set up for the account made at first login and starts nothing by itself. "Pure Audio Guide.pdf" in that
  account's Documents folder has every step. The page has no password: anyone on your home network can use it
  (SECURITY.md). With a WiiM's address set (`WIIM_IP` in /etc/default/pure-audio), the page can also have that WiiM fetch
  and play the files over the network.
  What was tested, all on one Orange Pi 5 Plus: on 2026-11-20/21, before the release builds, the player's output
  captured through a loopback device on the board was bit-identical to the files for 16/44.1, 16/48, 24/88.2 (ALAC),
  24/96, 24/176.4 (AIFF) and 24/192 (FLAC, WAV), across gapless track changes and a 16→24-bit change; 32-bit float files
  come out exactly as FFmpeg converts them. Nothing was measured after the board's USB port. On 2026-11-27, with 7.0's
  kernel and a pre-release copy of the player, a USB-to-optical (S/PDIF) adapter on the USB-C port fed an Emotiva XMC-1
  for about 2½ hours of 24/192 and 16/44.1: the page showed BIT-PERFECT, the XMC-1 showed the file's rate and playback was
  gapless. Two drops were heard in the first session, while a monitoring script logged in every minute and each login
  started the desktop audio server; with no logins none was heard, and Pure Audio now keeps that server off. That
  adapter takes no 88.2 or 176.4 kHz: such files are resampled, and the page says so. Into a WiiM Ultra's optical input
  16/44.1 played; 24/192 was silent or dropped out with the optical cable at hand, and played when its plug was held in
  place. The release build itself (2026-11-29) played 24/96 and 16/44.1 into a WiiM Ultra's optical input with the badge green, and the build before it, with the same player, 24/192 and 16/44.1 with a gapless track change and an album switched mid-song (by ear; nothing measured at the cable).
- **"Playing DVDs and Blu-rays.pdf"** in the first account's Documents folder: turning on disc support, playing a disc,
  the region, the keys.

### Fixed
- **The first login when the location lookup is refused.** Armbian's first login looks the time zone up from your public
  IP address; the lookup service now answers "Rate limit exceeded", and the first login then set the time zone to "null",
  enabled every locale and spent many minutes generating them, so it looked hung (and a restart left the board without its
  desktop). 7.0 asks for the time zone in a short menu (US zones, UK and Ireland, Central Europe, China, Taiwan, Japan,
  Australia East, UTC, or the full list) and keeps English (US), changed later in System Settings. No location lookup:
  the first-login questions contact nothing. 6.5 and 6.0 still have it: KNOWN-ISSUES BOOT-4.
- **USB audio after a missed packet** (kernel 0030–0037). After a Missed Service Error followed by a ring underrun, the
  6.1 xHCI driver skipped every queued isochronous transfer, and USB audio lost packets with no ALSA xrun to show for it.
  Seven mainline fixes (6.11 to 6.15) are backported, with one 6.1-only fix (0037); this failure was found by reading the
  driver, not seen on the board. The 5 Plus's controller still reports short bursts of 10 to 12 missed intervals, at
  track skips, album loads and once at a track change, before and after the patches alike; nothing was heard at those
  moments, and the seven track changes inside the 24/192 albums were clean.
- **Blu-ray discs** (Cinemosk). Java menus need the full Java 21 runtime: 6.5's "Disc support" installed the headless
  one, and a Java menu stayed black (6.5 boards: KNOWN-ISSUES). A disc now plays from its mounted copy instead of the raw
  drive (a Java menu read from the raw drive never loaded), the region follows the time zone (libbluray's default, region
  B, refused a region-A disc), the pop-up and top-menu keys show on screen when a disc starts, and an encrypted disc gets a
  message instead of "couldn't open". Plaid Pi includes nothing to decrypt commercial DRM Blu-rays.
- **The 5 Plus's fan no longer stops and starts** (kernel 0038–0040). The fan table ran it at a speed a small fan cannot
  hold (PWM 50) from 50 °C and at an audible one (100) from 55 °C, with no margin between stepping up and down, and the
  board idles at 51 to 57 °C: the fan stopped and started every few seconds. Now: one quiet speed (75) from 45 °C, the next
  steps only under load (100 from 60 °C, full speed from 70 °C as before), a 5 °C margin before stepping down, and a
  one-second start-up pulse, because a small fan can hold a speed it cannot start at. Measured on one board with one
  2-pin fan: steady at 49 to 53 °C idle; 61 to 63 °C with all eight cores busy, the CPU at full speed. Unloading the fan
  driver also crashed the kernel's temperature monitor (a missing unregister in Rockchip's driver); fixed. KNOWN-ISSUES
  HW-2 has what to expect with other fans.
- **The 5 Plus's eMMC pins** (kernel 0029). Its device tree enables the eMMC controller without the pin settings, so the
  eMMC was found only when the boot loader had set them. 0029 adds them. On the test board a module is found at HS400
  Enhanced Strobe (233 GiB); installing Plaid Pi to it is still untested (HW-2).
- **Tested after the release (2026-11-29): booting from NVMe.** The running system, copied by hand from the card to a
  2 TB NVMe drive, starts with the card taken out on the test board, using the boot loader already in its SPI flash.
  KNOWN-ISSUES HW-2 has the method and what it depends on; `armbian-install` is not tested.
- **Boot firmware** (5 Plus): Rockchip's DDR init v1.24 and BL31 v1.56, with Rockchip's high-temperature memory-refresh
  change; four CPU/NPU voltage errors no longer appear at boot.

### Changed
- **PipeWire 1.6.12** (was 1.6.10): upstream's bugfix release, among them the pulse server's ring-buffer wrap (#5601),
  link permission checks, data-loop and thread-loop start/stop races, a JACK shutdown deadlock, and ALSA plugin and
  GStreamer fixes, plus 1.6.11's (Bluetooth fixes, an ALSA drain fix). The CVE-2026-14330 patch is kept. WirePlumber
  stays 0.5.18. Listened to on the 5 Plus's desktop (Rhythmbox, to a USB S/PDIF adapter): nothing wrong heard.
- **USB S/PDIF adapters start on "Digital Stereo"** on the desktop. PipeWire listed a USB-to-optical adapter as "Analog
  Stereo" first, though it has no analog output. A WirePlumber rule now prefers Digital Stereo for USB adapters named
  S/PDIF (keeping an input if the adapter has one); the sound is the same either way, and a profile you pick by hand
  is still remembered.
- **Ubuntu's updates up to 2026-11-28**, 89 packages besides PipeWire: most of KDE Plasma to 6.6.7 (was 6.6.6), fwupd 2.1.6,
  NetworkManager, ALSA's library, Kerberos, SQLite, tzdata 2026f. Plasma 6.6.7 brings Qt's location module with it.
- **A smaller image.** Firmware for chips this kernel has no driver for (Qualcomm phone SoCs, Wi-Fi 7 cards, other SoCs'
  video and DSP firmware) and the kernel package's second copy of every device tree are left out, about 536 MB on disk;
  dpkg keeps them out on updates. Every Wi-Fi, Bluetooth and network family this kernel drives stays.
- **Armbian's "agentic desktop" stays out.** Armbian now publishes a Hyprland desktop with an AI-agent panel and, for
  every release including Ubuntu 26.04, the claude-code, codex and grok-cli packages for it. An apt pin keeps all of them
  from apt.armbian.com; anyone who wants one of those tools can get it from its maker.

- **No more connection check to Ubuntu.** NetworkManager asked `connectivity-check.ubuntu.com`, over plain HTTP, whether the
  board was online, when a network connected and every few minutes after, so Ubuntu saw the board's public IP address
  each time. 7.0 switches the check off. A hotel or café Wi-Fi login page is no longer detected by itself: open a browser
  to reach it. PRIVACY.md says how to switch it off on 6.5 and earlier, and how to turn it back on.
- **Each board makes its own self-signed certificate.** Ubuntu's ssl-cert package made one while the image was built, so
  until 6.5 every board had the same one, private key included; nothing in the image uses it. 7.0 boards make their own
  on the first boot, as they already did their SSH keys.

### Known
- **To start the 5 Plus after Shut down, switch its power off and on.** Its power button turns the board off but does
  not wake it.
- **Wi-Fi and Ethernet on the same network** (NET-3): seen once on the 5 Plus. With Wi-Fi connected, the board answered
  for its new wired address on its Wi-Fi interface too; five minutes later the wired port had no routes and the traffic
  went over Wi-Fi. Under investigation. On a wired board, leaving Wi-Fi off (the first login's default) avoids it.

## 6.5 — 2026-11-17

The Orange Pi 5 Plus edition, **Plaid Pi Plus 6.5**. KDE Plasma 6.6 on Mesa's open Panthor GPU driver, Ubuntu 26.04
packages, kernel `6.1.191-vendor-rk35xx` (Armbian's vendor tree merged with upstream stable 6.1.191, tag `pi-desktop-6.5`).
One image, `Plaid-Pi-Plus-6.5-orangepi5-plus.img.zst`, for the Orange Pi 5 Plus. The Orange Pi 5B and 5 stay on 6.0 (GNOME) until their
6.5 image has been through the same tests. Checked on an Orange Pi 5 Plus: 150 of 150 first-boot checks on the board
 (151 of 151 after Pro Updates, the first-click apps and a reboot), and 115 of 115 checks of the image file.

### Boards
- **Orange Pi 5 Plus** (RK3588, two 2.5 GbE ports, HDMI 2.1): the board this release is built for and tested on. 4K at
  120 Hz over HDMI works (kernel patch 0020 gives its display controller the clock tree the 5B got in 4.0, patch 0005). The test board's
  M.2 E-key slot holds an Intel AX210 (Wi-Fi 6E and Bluetooth); the Broadcom module the 5B has onboard was not tested on
  a 5 Plus. The test board boots from microSD; installing to the 5 Plus's eMMC socket is untested (KNOWN-ISSUES HW-2).

### Fixed
- **Wi-Fi/Bluetooth configuration file for the AP6275P.** Armbian's November firmware package ships the lowercase
  `nvram_ap6275p.txt` the driver loads as a 17-byte text file instead of a link to the real file; the driver would read
  that text as its configuration. The recipe restores the link. Checked in the image file; the 5 Plus test board has no
  AP6275P, so the on-air proof is owed to the next 5B image.
- **Login-screen wordmark lost after an update.** Armbian's `base-files` package owns the `ubuntu-logo-text*` links the
  greeter shows and re-creates them on every upgrade; a Pro Updates run on a 6.5 test image put Armbian's wordmark back.
  The links are now diverted (`dpkg-divert`), so an upgrade leaves ours alone. 6.0 has the same exposure: KNOWN-ISSUES
  DSK-2 has the one-time fix.
- **Kernel 6.1.191.** The upstream stable fixes since 6.1.189, among them the ext4 e4b bitmap fix (CVE-2026-45942), whose
  6.1.y backport tests for an error pointer where 6.1 still returns NULL: on an unpatched 6.1.191 any allocation after the
  buddy bitmap left the page cache was a kernel NULL dereference (patch 0027; an allocation test under `drop_caches` passed
  on the board, output not kept). An upstream Bluetooth MGMT use-after-free fix and its two follow-ups (0023–0025, by
  Luiz Augusto von Dentz, Pauli Virtanen and Wang Tao); the vendor-driver adaptation the merge needed: bcmdhd listed two
  cipher suites twice, which 6.1.191 rejects, so the 5B's Wi-Fi driver could not register and the board had no Wi-Fi
  (0021; sent to Armbian as linux-rockchip #620); and the upstream fix for the wired driver's statistics reset (0022, by
  Jisheng Zhang). The ext4 and stmmac fixes are also queued upstream for 6.1.193. Two inert hooks for compositor HDR
  experiments (0026: the standard "max bpc" property and a vop2 `hdr_passthrough` module parameter, both off by default).
- **One Wi-Fi interface per card.** Rockchip's kernel gave every Wi-Fi card whose driver uses mac80211 and supports P2P a
  second, unusable interface (`p2p0`). On the 5 Plus with an Intel AX210 both got the same name from udev, the one in use
  changed from boot to boot, and a network saved from KDE's settings stopped reconnecting when the name changed. Patch 0028
  reverts Rockchip's change (sent to Armbian as linux-rockchip #621): on the test board, four boots with one interface each
  and the saved network reconnecting after every reboot; a hotspot still works on that interface.
- **The edition's name everywhere.** KDE's About this System (and `kinfo`) said "Plaid Pi 26.04"; it now says "Plaid Pi
  Plus 6.5", like the login banner, the terminal greeting and the How-To. The console login banner (`/etc/issue`) is put
  back after Armbian's `base-files` upgrades rewrite it. The image's system partition is named `plaid_root` (Armbian's
  images call it `armbi_root`); the board finds it by its UUID, not by the name.
- **Panel icons for VSCodium and Audacity.** VSCodium 1.143 and XtraDeb's Audacity 4 renamed their menu entries
  (`com.visualstudio.CodeOSS.desktop`, `org.audacityteam.Audacity.desktop`), so the panel's icons for them pointed at
  names that no longer exist: Audacity's did nothing, and VSCodium's stopped working once VSCodium was installed. The
  panel's launcher list, the recipe's GNOME dock list (the 6.0 image keeps the old one) and VSCodium's first-click
  placeholder use the new names, and our release checks now verify that every pinned launcher has a menu entry.
- **DVD and Blu-ray folder copies play from the desktop.** mpv opens a VIDEO_TS or BDMV folder in place (0.42 adds ISO images
  and the disc menus): "Play DVD or Blu-ray" in Dolphin's right-click menu, a double-click on VIDEO_TS.IFO, or the button in
  Cinemosk start the longest title, and mpv's deinterlacer is switched on for discs opened this way (the `[protocol.dvd]`
  profile in Plaid Pi's mpv.conf only covers `dvd://` URLs). In a headless probe from the build PC (mpv 0.41), 53 of the 55
  DVD folders on the maintainer's NAS opened as discs; the two that did not are incomplete copies. Streets of Fire was watched
  on the 5 Plus. Plex does not support such folders (its documentation), and Jellyfin 12.4 glues the wrong VOB files together
  (from its source, not a live server).
- **The frame-pacing findings from the 5 Plus tests are in the defaults.** mpv's PulseAudio output clock dropped 11–19 % of
  4K60 frames on KDE: `ao=pipewire,alsa`. On KDE, `wayland-internal-vsync=no`, `dscale=bilinear` and
  `correct-downscaling=no`: a 4K60 file on a 1080p60 output went from 582 dropped frames in 60 s with 6.0's settings to 0.

### Added
- **Cinemosk**, a picture-settings window for films (in the Application Launcher and the panel). It sets how films smaller
  than the screen are enlarged — Smooth, Balanced or Sharp, with the GPU cost of each measured on this board shown next to
  the choice — and the DVD picture switches: banding clean-up, filling the screen for letterboxed 4:3 discs (after 45 s of a
  stable picture; lifted while DVD subtitles are on), and even motion for 24 fps films on 120 Hz screens (any multiple of
  23.976 Hz is handled; measured at 120 Hz). In mpv
  Alt+C overrides the choice for the film's folder, Alt+M shows the meter, Alt+F toggles the fill. Films start on Balanced:
  on the 5 Plus at 4K it is sharper than Smooth for the same GPU load (21 %); Sharp costs 28 %.
- **mpv 0.42** with libplacebo 7.387 and libdvdread 7.1.1, rebuilt from Ubuntu's and Debian's packaging with the Mali zero-copy patches,
  DVD-Audio enabled and the native PipeWire output; **GStreamer 1.28.9** (the FLAC seek fix 6.0 patched in is upstream, the
  decodebin3 crash fix, two security follow-ups Ubuntu 26.04 lacks). The AMR speech codecs are not built in GStreamer 1.28's
  "good" plugins (Ubuntu's choice; 6.0's rebuild still had them); AMR still decodes through gst-libav.
- **4K at 120 Hz on the 5 Plus** (`rockchipdrm.allow_frl=1`, as on the 5B since 4.0); the 5 Plus test image had kept it off.
- **KDE edition:** Plasma 6.6.6 with the Plaid look (Breeze Dark, the Plaid orange accent, the Plaid wallpaper on the desktop
  and the login screen), Dolphin with the Network Drive and disc menus, Chromium as a first-click install like the other
  apps, Discover not installed (Pro Updates and the first-click installers do that job), Firefox on the Mesa path (no Mali
  library needed).

- **Discs in a drive.** Cinemosk's "Play the disc in the drive" (shown while an optical drive is connected) plays a DVD
  through the drive, starting in the disc's own menu (mpv 0.42: arrows, Enter or the mouse choose; Ctrl+M goes back
  to the menu). A bought Norah Jones DVD played from a USB Blu-ray drive, menu included, on the 5 Plus, with the library
  below installed from Cinemosk's "Disc support" button.
  A data disc with folder copies on it is searched like any folder; an audio CD or a blank disc gets a message instead.
  Bought DVDs are encrypted and Plaid Pi cannot include the library that reads them: the first time, Cinemosk offers to
  build it on the computer (Ubuntu's libdvd-pkg downloads the source and compiles it), and Cinemosk's "Disc support" section
  has the same install, plus Java 21 and the Blu-ray menu module for Blu-ray menus written in Java. Bought Blu-rays stay
  encrypted. On the 5 Plus both ways were tried, each once on a fresh card: the install took 1 min 50 s from the
  "Disc support" button and 51 s from the first-time offer (it includes downloads, so it varies); both times the password
  prompt came up in front and the DVD then played in its menu. The Java install took under a minute.
  Blu-ray discs go through the same button (the longest title, or the menu when Java is installed); no Blu-ray disc was
  tested.

### Known
- **SD colour mapping was the hidden cost at 4K.** mpv's default perceptual gamut mapping for SD (BT.601) sources cost about
  850 dropped frames a minute on a 60 fps DVD-resolution video enlarged to 4K on the 5 Plus, at 60 Hz and at 120 Hz alike;
  Cinemosk's default SD colour setting ("Fast", gamut clip) brings the same file to 9 a minute at 4K@60 and 2 at 4K@120 on
  Sharp. Choosing "Accurate" SD colour brings the cost back; the meter (Alt+M) shows it.
- **Orange Pi 5 Plus notes** (HW-2): eMMC install untested; the Broadcom Wi-Fi/Bluetooth module untested on this board;
  MediaTek MT7922 cards have no firmware in the image, and this kernel's Intel Wi-Fi driver predates the BE200 (both from
  the image and the source; no such card was tried).
- **Wi-Fi is off after the first login on a wired board** (NET-2): when Ethernet is connected and no Wi-Fi network was set
  up during the first login, Plaid Pi switches the Wi-Fi radio off (a searching radio makes Bluetooth audio stutter on the
  5B). The network icon turns it back on. A mistyped password on a WPA3 network keeps retrying instead of asking again.
- **6.0 (GNOME) loses its login-screen wordmark after a `base-files` update** (DSK-2): cosmetic, one-time fix in KNOWN-ISSUES.

## 6.0 — 2026-10-26

Same base as 5.5 (Ubuntu 26.04, GNOME 50, kernel `6.1.189-vendor-rk35xx`, tag `pi-desktop-5.0`).

### Known
- **Interlaced H.264 comes out weaved** (KNOWN-ISSUES VID-8): it now decodes on the video engine, and deinterlacing is up
  to the player. mpv shows comb lines on moving edges unless started with `--deinterlace=yes`, which deinterlaces in
  software (checked by eye on 6.0, about 1.1–1.5 cores for 1080i). Chromium and Chrome decode interlaced H.264 in
  software, as before.
- **4K60 10-bit AV1 in mpv drops most frames** (the decoder keeps up; HEVC and VP9 at 4K60 are fine; browsers not yet
  measured): KNOWN-ISSUES VID-9, under investigation.
- **10-bit HDR 4K60 in mpv keeps the GPU at 92-100 %** on a 4K@120 desktop and can hitch now and then; starting any film
  full screen flashes the wallpaper in the top-right corner for a moment (VID-6; likely as on 5.5, which was not
  measured at 4K@120).

### Fixed
- **H.264 and HEVC streams the hardware path got wrong** (VID-8): video driver 4.0.0 "Pepper Pro" rebuilds the stream
  headers per picture, with the stream's scaling matrices, and handles interlaced H.264, HEVC that uses reference sets
  stored once in its sequence header (SPS), and per-picture HEVC parameter changes. Conformance streams decoded bit-exact on the hardware
  (Fluster, through ffmpeg): H.264 74 → 111 of 135, the High-profile 4:2:0 streams 6 → 48 of 48, HEVC 17 → 141 of 147.
  High 10 (10-bit) H.264 now decodes with the right picture in ffmpeg-based players (checked by eye in Firefox 159 on 6.0).
  An AV1 stream that grows mid-stream no longer crashes ffmpeg. Measured on the same board with mpv at 4K60 (H.264, 10-bit
  HEVC and VP9; AV1 not re-measured), drop counts match 3.5.0's within run-to-run noise.
- **Browser profiles lost on reboot** (sign-ins, history; once a whole Chrome profile). profile-sync-daemon, which keeps
  browser profiles in memory, could not finish writing them back at shutdown: Ubuntu's systemd gives the user session 5 s
  to stop, and the service's periodic-sync part (psd 7.00) removed the in-memory copies before they were saved. Two drop-ins (60 s session stop,
  `KillMode=process` on psd-resync) — verified across reboots on the test board; reported to Armbian (configng#1072).
- **"Could not download" on the first Chrome click** after a fresh install: the system's own first-boot updates held the
  package lock. The installers now wait for it (up to 10 minutes) and say so.
- **AV1 film grain** is now applied by the hardware decoder (MPP +pd35, with nyanmisaka's one-line fix, which lukaszsobala
  posted in rockchip-linux/mpp issue #974 and Rockchip later merged as `9b56348c`):
  the conformance film-grain vectors decode bit-exact; no other change in the AV1 suites. mpv +pd3 (the +pd2
  binaries with a new `mpv.conf`) lets the decoder apply it: mpv's default hands grain to a shader that does not compile
  on the Mali driver for 10-bit video, so the grain was lost and the first frame failed.

### Added
- **Protected video (DRM) in Chromium and Firefox once Chrome is installed.** Google's arm64 Chrome ships Widevine, the module
  streaming services use, in `/opt/google/chrome/WidevineCdm`; Chromium is built with Widevine support but ships
  without the module. Plaid Pi's `/etc/chromium.d/pidesktop-widevine`, which Chromium's launcher runs at every
  start, writes the one hint file Chromium reads (`~/.config/chromium/WidevineCdm/latest-component-updated-widevine-cdm`,
  the same JSON Chrome writes in its own profile) pointing at Chrome's folder. Nothing is copied or redistributed;
  the module stays Google's install under Google's licence. Firefox loads the same module from a folder named in
  `MOZ_GMP_PATH`: Plaid Pi's Firefox launcher keeps two links to Chrome's files in the user's cache, in a folder that
  must sit under one named `gmp-widevinecdm` (Firefox derives the library name from it; any other layout crashes its
  plugin process, and Netflix shows F7701-1003), and the prefs file makes the Widevine switch visible and on (Mozilla
  ships no Widevine for this platform, so Firefox hides it by default). `media.gmp.decoder.enabled=false` keeps
  Prime Video from freezing its Firefox tab: a Firefox deadlock when a trailer's decoder starts the media-plugin service
  while the page checks for Widevine (OpenH264 stays enabled for video calls). Checked on the 6.0 test builds
  (2026-10-23/24): Netflix plays in Chrome 156, Chromium 156 and Firefox 158, Prime Video in Firefox and Chrome, and the
  sign-ins survive a reboot; other Widevine services were not tried. Google's module decrypts and
  decodes in software at this level: Netflix sent 1080p at 24 fps (AV1 to Chrome), Prime Video standard definition.

## 5.5 — 2026-10-22

Same base as 5.0 (Ubuntu 26.04, GNOME 50, kernel `6.1.189-vendor-rk35xx`, tag `pi-desktop-5.0`).

### Boards
- **The original Orange Pi 5 is now listed as supported** next to the 5B. It uses the same image; we have none to test
  on, so it is supported through issues, pull requests to the recipe and Discussions (KNOWN-ISSUES HW-1). The Orange Pi 5 Plus is
  planned for a later release.

### Added
- **Network Drive** (Utilities, and **Add as Network Drive…** in the Files right-click menu on an `smb://` share or inside one):
  adds a NAS share as a network drive, a kernel CIFS mount under `/mnt/<name>` that reads ahead 32 MiB. In a two-hour
  test, a 4K AV1 film played from a network drive in Firefox with no decoder stall; 32 MiB covers about 30 seconds of
  an 8–9 Mbit/s film, less of a high-bitrate one (KNOWN-ISSUES NET-1). One `/etc/fstab` line per drive after a marker
  comment, mounted on first access by a systemd automount and unmounted after 15 idle minutes; it never blocks boot.
  The login is kept in `/etc/pidesktop/netdrive/<name>.cred` (root only, 0600); the window passes the password to the
  root helper on its standard input, never on a command line. Read-only by default. If the share refuses the login or
  doesn't answer, nothing is changed, and the window asks for the user name when only a password is typed (2026-10-22).

### Changed
- **MPP `+pd34`:** the VP9 fix in the form Rockchip's reviewer asked for in rockchip-linux/mpp PR #976: the frame
  label wraps within 1..0xffff on every SoC and the RK3588 exception is gone, so RK3588 decodes VP9 with MPP's default
  number of frames in flight. `+pd33` forced two. In Rockchip's test decoder (`mpi_dec_test`), synthetic 4K60 clips:
  214 / 233 fps (10-/8-bit) against 149 / 181 with the one-frame guard; 201,600 frames through three wraps with 0 resets; through rockchip-vaapi, ffmpeg, Firefox
  and Chromium past the wrap with 0 resets. Also published for Ubuntu 24.04 and 26.04 as the `pd34` release of
  defcom5-rockchip/mpp (2026-10-20).
- **mpv `+pd2`:** a larger cache for films on network shares (`demuxer-max-bytes=512MiB`,
  `demuxer-max-back-bytes=128MiB`, `cache-pause-wait=10`). mpv already caches GVfs, CIFS and NFS paths; the 150 MiB
  default lasted about 30 seconds at 40 Mbit/s. Local files are unaffected. `+pd2` is built with Ubuntu's standard
  compiler flags (link-time optimisation, frame pointers), like Ubuntu's own mpv; `+pd1` was built without them.
  Side by side on four 4K60 clips the two play the same: same dropped frames and GPU load, pixel-identical pictures
  (output at 1080p60, not 4K@120; 2026-10-21).
- **PipeWire 1.6.10 and WirePlumber 0.5.18** (from 1.6.9 / 0.5.17). PipeWire 1.6.10 is a bugfix release: crashes in the
  JACK layer, pops when draining unsigned formats, a regression in the rear-channel upmix delay, unbounded queuing
  for paused PulseAudio clients and the ALSA plugin's handling of xruns. WirePlumber 0.5.18 adds fixes and small
  improvements: profiles are ranked by which outputs are plugged in, HDMI outputs take the monitor's name, and a
  failing ALSA device is retried at most three times. Upstream 1.6.10 on Debian's 1.6.9-2
  packaging (its CVE-2026-14330 patch kept: the fix is not in 1.6.10) and Debian's WirePlumber 0.5.18-1, rebuilt for
  26.04 as `~pd55` with the same features as 5.0's packages. Tried on the test board before packaging, with Plaid Pi's
  audio settings: HDMI, the 3.5 mm jack, DisplayPort, a USB audio interface and a Bluetooth speaker on SBC-XQ played
  with no errors, and again with the packages in the 5.5 image (2026-10-22).
- **Chromium and Chrome** start with Chromium's media buffer setting at 60 seconds instead of 10
  (`JointMediaOptimizer:SrcMediaMultiBufferPreloadSeconds/60`, present in Chromium 155). Per Chromium's source that is
  up to 50 MiB ahead, about 50 seconds of a typical 8–9 Mbit/s film and less of a high-bitrate one; not yet measured
  on the board (2026-10-21).

### Security
- **skb_zerocopy (ZDI-CAN-33367), local privilege escalation, no upstream fix yet:** the two modules that call it,
  `nfnetlink_queue` and `openvswitch`, are blocked in the CVE-mitigation modprobe file. Any user could get both loaded
  (openvswitch without even a user namespace) and use them inside a user namespace; checked on the board.
  KNOWN-ISSUES SYS-5 (2026-10-22).

### Upstream
- **armbian/linux-rockchip#561 merged (2026-10-21):** patch 0006, WPA3 and WPA2/WPA3 networks in the AP6275P's
  `bcmdhd` driver, is merged into Armbian's vendor-kernel branch `rk-6.1-rkr7.2`. Plaid Pi keeps 0006 until its kernel base
  moves past the merge.

## 5.0 — 2026-10-19

A 4.5 was built on 2026-10-11 and passed its image checks but was never published: the same day the project was
renamed Plaid Pi and AV1 hardware decoding was pulled forward, so everything since 4.0 ships together as 5.0.

Ubuntu 26.04 and GNOME 50.1 as in 4.0, on a newer kernel: Armbian's Rockchip vendor tree merged with upstream stable
6.1.189, plus the recipe's 16 patches (13 are Plaid Pi's, 3 Armbian's).
Image `Plaid-Pi-5.0-orangepi5b.img.zst`, 1.38 GiB compressed (6.46 GiB
written), built 2026-10-19 on Armbian 26.11.0-trunk. Unless an item says otherwise, each was verified on the
development board. The 6.1.189 kernel (`6.1.189-vendor-rk35xx`) has run on that board since 2026-10-11: 4K at
120 Hz, hardware video decoding, Wi-Fi and Bluetooth. The release image passed its 49 build-time checks and, on
the board, the first-boot check (133 of 133), again 133 of 133 after installing all seven first-click apps and
running Pro Updates; the login screen and the branding were checked by eye. Dates are when each item was found and
fixed. The release documents went through a multi-agent review before publishing.
Four review passes went over the recipe and these documents before publishing: recipe code and privacy, build
reproducibility, every claim against the measurements, and wording. They found no privacy leak; they did find that the
shipped copyright file called the Dhruva dock unmodified although it carries one Plaid Pi change (fixed, and the image
was rebuilt), that the recipe's input downloader asked GitHub for file names it does not use (fixed), and about a dozen
wrong or stale statements in these documents, including a mis-cited Mali commit and the kernel patch count (fixed).

**The project is now called Plaid Pi.** The tartan logo had become the identity, so the name follows it: what would
have been "Pi-Desktop 5.0 Plaid" is "Plaid Pi 5.0", and "Plaid" is no longer a release codename. Only what people see
changed (the OS name, the greeting, the default computer name `plaidpi` and the `<user>-plaidpi` suggestion, the
desktop How-To, the image file name, the documents and the website); the services, scripts and settings inside the
image keep their `pidesktop` names, as do the repositories and their URLs, so nothing that worked on 4.0 breaks.
Earlier releases keep their names in history. The Settings ▸ Power sentence about the screensaver was rebuilt into
our Settings package with the new name (+pd3.4, 2026-10-11).

### Fixed

- **Chromium and Chrome opened on armbian.com and said "Managed by your organization".** Armbian's desktop branding
  adds browser policies: armbian.com as the homepage and startup page, and a read-only "Armbian" bookmarks folder,
  which is what made the browsers report they were managed. 5.0 moves these files out of the policy directories
  (to `/usr/share/pi-desktop/parked-policies/`), so both browsers start with their own defaults; the Chrome installer
  does the same on older installs. Renaming them in place is not enough: Chrome and Chromium read every file in
  `policies/managed` and `policies/recommended`, whatever its name. On 4.0: `sudo mkdir -p /root/parked-policies &&
  sudo mv /etc/chromium/policies/*/armbian.json* /etc/opt/chrome/policies/*/armbian.json* /root/parked-policies/`,
  then quit and restart the browser.
- **Updates never installed by themselves.** Armbian's BSP package, which the image holds, switches apt's daily job
  off (`APT::Periodic::Enable "0"`), and with it unattended-upgrades: a 4.0 install never upgraded on its own (a 4.0
  test board had sudo, libxml2, libpng, poppler, librsvg, BlueZ, LibreOffice and Chrome updates waiting). 5.0 turns
  the job on and lets it install Ubuntu's security updates plus new versions of anything installed from the xtradeb
  and Mozilla Team PPAs and Google's repository (Chromium, Firefox, Thunderbird, Chrome …), without Armbian's own
  packages (2026-10-09). 4.0 users: three steps in [SECURITY.md](SECURITY.md#if-you-run-pi-desktop-40).

- **The terminal greeting wrapped over its logo with larger text.** fastfetch added the configured logo width on top
  of its own measurement, so the greeting was 131 columns wide and fitted only Terminator's default window at normal
  text size; with Large Text (or any narrower window) its lines wrapped across the logo. It is now 97 columns wide
  and switches to the logo on top in narrower terminals. Terminator's default window is taller, so the top of the
  logo no longer scrolls off with Large Text, and the greeting waits for the window's real size before choosing a
  layout (Terminator can start the shell at 80×24 and resize it a moment later) (2026-10-11).

- **Bluetooth off and airplane mode did not stay off.** A rule that clears a stale Bluetooth block when the radio
  appears also ran on every later block event and undid it. It now runs only when the device appears (2026-10-09).

- **Bluetooth could stay dead after being switched off and on.** The Bluetooth switch is the chip's power pin:
  turning it off and on restarts the AP6275P without its firmware, the kernel keeps talking to it at the old speed,
  and the adapter never comes back by itself (the kernel logged "Frame reassembly failed" about 420,000 times in
  15 s while trying). Plaid Pi's Bluetooth watchdog service (`bt-sentinel`) was meant to reload the firmware but
  only looked at the switch's state after each change, so a quick off-and-on went unseen, including the one the udev
  rule in the previous item caused on 4.0. The 5.0 watchdog acts on the switch events themselves: turn Bluetooth on and
  you see "Starting Bluetooth..." then, about a quarter of a minute later, "Bluetooth is on."; the log flood is a few thousand lines.
  A `tail -f` on `/var/log/bt-revive.log` no longer switches the watchdog off (its "repair already running" check
  matched any command line containing `bt-revive`; it now matches the process name). Patch 0017 rate-limits the
  kernel's error line (ten lines per burst instead of thousands, measured). On 4.0:
  `sudo systemctl restart bluetooth-hciattach.service` brings the adapter back in about a quarter of a minute (2026-10-11).

- **Orange Pi 5 (the original, without the B).** Readers of the CNX Software article reported that the earlier 2.0.x
  image boots on it; nobody has reported 4.x yet, whose bootloader is different. From 5.0 it is listed as "supported
  as reported": owners say it works, we have not run it ourselves. It is a fair expectation: same chip, and the 5B's
  device tree is the 5's plus the eMMC and the Wi-Fi/Bluetooth module, minus the SPI flash, so display, video, audio,
  USB and the M.2 NVMe slot are set up the same way. What a 5 owner does not get: onboard Wi-Fi or Bluetooth (use a
  USB adapter) and eMMC (install to microSD; NVMe boot untested). The Bluetooth helpers now notice the missing module
  and stand down instead of showing "Restoring" and "could not be restored" notices every couple of minutes, and the
  system still calls itself "Orange Pi 5B". We do not own a 5; problems will be dealt with as they are reported
  (2026-10-11).

- **Hardware video for a second account.** The video engine's device nodes were opened to the `video` group only; an
  account added in Settings is not in it and fell back to software decoding. The active user now gets access as
  well (`uaccess`), like the GPU's render node (2026-10-09).

- **Screensaver green frames after about an hour.** mpv's global configuration listed zero-copy VA-API before
  copy-back. Once the desktop loads the graphics shim, mpv's zero-copy attempt reaches the VA-API driver, and every
  abandoned attempt left a handful of frame buffers mapped in the video decoder's IOMMU. The screensaver reloaded its clip, and so re-created the decoder,
  every 60 s; after roughly 55 loops the IOMMU was full, every later decode failed, and the picture went green. Found and
  measured 2026-10-07 (five leaked buffers per decoder start, zero with copy-back requested directly). The screensaver
  now keeps one decoder for the night (`--loop-file`) and asks for copy-back; until driver 2.5.0 the global mpv
  configuration used copy-back only (with 2.5.0 and Plaid Pi's mpv it tries zero-copy first again, see Changed);
  verified over a full night. 4.0 is not affected because its desktop never loaded the shim; 5.0 loads it on every install, so this fix is required
  there. The leak itself is fixed in the VA-API driver from 2.5.0 on; 5.0 ships 3.5.0.

- **FLAC seeking in Rhythmbox.** Ubuntu 26.04's GStreamer 1.28.2 could stop playback with "Internal data stream
  error" when seeking in a FLAC file without a seek table, which is common for vinyl rips and downloads. 5.0 ships
  Ubuntu's gst-plugins-good with the three-line upstream fix from GStreamer 1.28.8 (`1.28.2-2ubuntu0.4+pd1`). Built and
  tested on the board: the package's 116 tests pass, the parser assertions behind the error go to zero (8 and 2 → 0), other formats are
  unchanged, and a 24-bit/192 kHz album without seek tables seeks cleanly in Rhythmbox (2026-10-08). Not held, so a
  newer Ubuntu security update still installs; the first-boot check reports which build is present. A request for
  Ubuntu to ship the fix to every 26.04 user is drafted.

- **mpv frame timing.** mpv now uses audio-clocked frame timing. The display-resample timing chosen on the 2.0.x
  stack is the wrong default on this one: on a 10-bit HDR 4K60 file it played 13.5 s of video in 20 s, where audio
  sync keeps the right speed (VID-6). Colour is upscaled with `cscale=bilinear` instead of mpv's default
  lanczos, which kept the GPU saturated at 4K60 and dropped frames (VID-6). The renderer is pinned to OpenGL (`gpu-api=opengl`: the Mali driver's Vulkan cannot present, and
  mpv's automatic choice fell through to software rendering), and a hwdec change made by a profile or a key lasts for
  one file only (`reset-on-next-file=hwdec`).

### Changed
- **AV1 is decoded on the video engine, in the browsers too.** VA-API driver 3.5.0 (`rockchip-vaapi 3.5.0-1`,
  Number Nine "Pepper SGT", released 2026-10-19) adds AV1 to the H.264, HEVC and VP9 of 4.0, and the image's MPP
  build (`librockchip-mpp1 … +pd33`) adds the entry point the driver uses to decode each AV1 picture once (a VA-API
  client such as Firefox syncs every picture early, which otherwise costs a second decode). Measured on the
  development board with Firefox 157 (Mozilla Team PPA): YouTube 4K60 AV1 dropped 91–95 % of its frames with driver
  3.0.0, about 8 % with 3.5.0, and 1.2–1.5 % after start-up with the image's Firefox setting
  `media.video-queue.hw-accel-size=10` (about 4 % over a whole run). Chromium and Chrome: no green or stale frames at
  playback start in 10 of 10 measured first plays; a rare stale frame mid-stream remains (driver KNOWN-ISSUES KI-16).
  On a stock MPP build the driver still decodes AV1 correctly, but Firefox cannot keep 4K60 (KI-14). Firefox has AV1
  switched on in 5.0, so YouTube serves it AV1 where it used to get VP9. 3.5.0 also carries 2.5.0's fixes for
  abandoned decoders, several decoders on one display and multi-threaded clients.
- **VP9 decodes on both decoder cores.** MPP's VP9 parser labels frames with a counter that never wrapped, and the
  RK3588's two decoder cores behave as if they compare those labels in 16 bits, so VP9 on both cores broke after 65,536
  frames in one session (`resetting for err 0x23/0x107` in the kernel log, frames silently lost); upstream had hidden
  this by running VP9 on one core only, which is what 4.0 shipped. The `+pd33` MPP wraps the counter at 16 bits and
  runs VP9 on both cores again on the RK3588: 25–29 % more VP9 decode throughput (`mpi_dec_test`, 4K: 197.6 vs
  155.4 fps 10-bit, 229 vs 177 fps 8-bit), 0 resets across the wrap in Chromium, Firefox and mpv soaks; the same
  change ran clean on a second board (RK3588, Orange Pi 5 Plus). Submitted upstream as
  [rockchip-linux/mpp#976](https://github.com/rockchip-linux/mpp/pull/976) (open). Patches and changelog are in the
  MPP source package published with the release (2026-10-17).
- **Chromium 155** (xtradeb PPA, `155.0.8059.79`); its configuration-file prompt is answered at build time.
- **Plaid Pi branding on the login screen.** The greeter showed Armbian's logo and the first user got it as the
  account icon; both are now the Plaid Pi logo. Armbian's Chromium and Chrome policies (start page, bookmarks) are
  out of the policy directories, kept under `/usr/share/pi-desktop/parked-policies/` (see Fixed). The LibreOffice
  installer icon rendered wrong (SVG element order); fixed (2026-10-18).
- **The login screen shows from the first boot.** Armbian's first-login wizard switches GDM automatic login on for
  the user it creates; 5.0 turns that switch off in the wizard at build time, instead of a service undoing it at the
  next boot as on 4.0 (2026-10-19).
- **Pro Updates 1.5.0 is in the app grid.** It lists pending apt and Flatpak updates, shows which repository each
  browser updates from and which packages are held, and applies the updates you tick after asking for your
  password, once per change. Held packages are never upgraded and apt never removes a package from it. It has no
  timer or autostart and connects to nothing until you open it. Its Ubuntu Pro section says "not checked" (the
  Ubuntu Pro client is not on the image), and Flathub is added only for your user, only if you choose a Flatpak
  install. 4.0 meant to ship
  it but its install step never ran; before 5.0 a review found shell strings run as root, a false "all
  clear" and a repair button that wrote a differently ordered pin file. All were fixed in 1.5.0, which now uses one
  root helper with fixed commands and the image's own pin file (2026-10-09).
- **The Plaid look is the default.** The look the maintainer uses on their own desktop, for every new install: the Dhruva dock
  (NarkAgni's GNOME Shell extension, with one Plaid Pi change: the dock's pressure barrier is rebuilt when the
  monitor geometry changes) in the wallpaper's navy and cream with the Plaid Pi logo on the
  Show Apps button, replacing Ubuntu's dock, which stays installed and can be switched back on in Extensions; a top
  bar in the same colours (our small Plaid Panel extension); dark mode with the orange accent, including
  GTK3 apps such as Rhythmbox; peach Plaid folder icons (Adwaita's, recoloured); a clean desktop with Trash and
  mounts on the dock (the dock's music pill is off: it would send each track's title and artist to a lyrics
  service); and the maintainer's dock order, now with Pro Updates and Audacity (2026-10-10).
- **Killswitch** is in the app grid's Utilities folder: it lists mounts, probes each one in a child process with a
  3-second timeout so a dead server shows up as STALE instead of freezing the window, and detaches the mounts you
  choose. It offers only network mounts, GVfs shares and mounts under /media, /mnt and /run/media, never the
  system's own filesystems or your home. A network mount gets one forced, lazy unmount after the administrator
  password, so programs stuck on the dead server get an error, and an automount underneath stays and brings the
  share back on the next access; other mounts get a normal unmount; GVfs shares unmount through gio without a
  password (2026-10-10).
- **The Extensions app is installed**, for the Dhruva dock's settings and the way back to Ubuntu's dock (KNOWN-ISSUES
  DSK-1).
- **GNOME Software is gone.** It duplicated what the daily apt job and Pro Updates do and downloaded updates in the
  background; apps still come from the first-click installers and apt. Flatpak stays installed, with no remotes
  (2026-10-10).
- **apt sources over https.** Ubuntu's ports archive and Armbian's repository were plain http in 4.0; both are https
  now (Armbian redirects to an https mirror; tested on the development board 2026-10-09).
- **Kernel: Linux 6.1.189.** 4.0's kernel was Armbian's vendor tree at Linux 6.1.172 (May 2026), and Armbian's branch
  is still on upstream 6.1.172. 5.0 merges upstream stable 6.1.189 (3 October 2026) into it: 5,900 upstream commits. Of
  4,263 changed files, 21 conflicted with Rockchip's changes; each resolution is recorded, upstream fixes were ported
  by hand where the vendor driver differs (SPI controller removal, USB audio gadget, PDM audio clock order), and four
  vendor drivers were updated for upstream interface changes (the RK806 power chip's pin controller, Winbond SPI
  flash, the Broadcom Wi-Fi driver, Rockchip UFS). The recipe's patches apply on top: ten of 4.0's eleven, five for
  drivers on 6.1.189 (0012–0016; 0012–0014 are Armbian's) and one new one (0017, below).
  The CMA-size patch and the CMA part of the v0pll
  patch were dropped: the `cma=` boot argument overrides the device tree, so they never took effect. The VP1/VP2
  clock-limit change was dropped too: only HDMI 4K@120 on VP0 needs the higher limit, and the USB-C DisplayPort on
  VP2 stays at the stock 600 MHz. Every Plaid Pi patch says `Assisted-by: LLM`. 0012–0014 are Armbian's three Realtek
  rtw88 Wi-Fi patches (USB and SDIO dongles): 0012 lost one hunk, which 6.1.189 already contains, and 0013 and 0014
  are unchanged. The kernel also carries two build fixes
  for vendor and Armbian-added Wi-Fi drivers (aic8800, rtl8192eu, rtl8811cu, rtl8812au, rtl88x2bu, uwe5622) whose
  version checks did not expect two interface changes stable backported to 6.1 (the USB driver structure in 6.1.188,
  the TDLS callback in 6.1.189), plus a rate limit on the Bluetooth UART driver's "Frame reassembly failed" line,
  which a power-cycled chip otherwise logs several hundred thousand times (patch 0017, 2026-10-11; measured: ten lines per
  burst). The kernel also turns
  on Ubuntu's usual hardening (Yama ptrace restrictions, hardened usercopy, slab freelist hardening and
  randomisation, zeroing on allocation), and the Mali GPU kernel driver is now a release build instead of a debug
  build. Kernel updates still mean a new image.
- **Hardware watchdog on.** If the kernel or systemd itself hangs for 30 seconds, the board resets itself instead
  of staying frozen. A frozen desktop on an otherwise running system does not trigger it.
- **rpcbind off by default.** Port 111 listened from the first boot; it now starts only when an NFSv3 share is
  mounted.
- **Removed: `armbian-imager`** (Armbian's branded SD-card writer) and Ubuntu's text boot theme. A guard that checks
  what a removal would take with it had been refusing every removal since 4.0 because it misread apt's output.
- **mpv rebuilt for the Mali driver** (`mpv 0.41.0-2ubuntu4+pd1`: Ubuntu's mpv with two patches). The Mali GL driver
  refuses one video plane format and imports another as an integer texture (KNOWN-ISSUES VID-7); this build handles
  both, so 8-bit and 10-bit video draw zero-copy. 8-bit pictures are identical to copy-back; 10-bit ones are within one
  8-bit step on a few per cent of pixels, with no bias, because the brightness plane is sampled as the integer texture
  it is rather than copied each frame. The second patch fixes a precision bug in mpv's older `vo=gpu` renderer that drew
  such planes 2 % dark. With driver 2.5.0 or later (5.0 ships 3.5.0) the recipe turns zero-copy on and drops the
  10-bit copy-back profile.
  Frame-drop measurements: VID-6. Everything else is Ubuntu's build; the PipeWire audio output is off (audio goes
  through pipewire-pulse). Patches, build script and the patched source package: recipe `mpv/` and the release. Held:
  an Ubuntu update of mpv would replace it and draw 10-bit near-black with Plaid Pi's settings, so Ubuntu's mpv
  fixes arrive with Plaid Pi rebuilds (the libraries mpv uses, FFmpeg and libplacebo included, still update).
- **Firefox decodes 8- and 10-bit video on the video engine, Firefox unmodified** (KNOWN-ISSUES VID-5, VID-7). The
  launcher loads libpidesktop-ffmali (LGPL), which retries the 8-bit chroma plane the Mali driver refuses (Mozilla Bug
  2078820) in a format it accepts and copies the 10-bit brightness plane it imports as an integer texture. Measured
  2026-10-12, Firefox 157.0 (Mozilla Team PPA): 1080p 24 fps H.264 8-bit, VP9 and AV1 8/10-bit decode on the video
  engine; in a stand-alone test every sampled texel matches for all five plane formats. 4K60 AV1 (YouTube) in Firefox was
  measured later with driver 3.5.0 (see Changed: 1.2–1.5 % dropped after start-up). Not yet measured: 10-bit 4K60 in
  Firefox, and the picture against a reference (checked by eye). `PIDESKTOP_FFMALI=0` returns to 4.0's
  behaviour (10-bit hidden from the hardware decoder). mpv draws 10-bit correctly with Plaid Pi's build. Chromium and
  Chrome are not affected. The Firefox installer gets the Mozilla Team PPA's current Firefox (158 at release) and
  installs the library with it.
- First-boot check now has 133 checks, up from 79 at the 4.0 release (shim resolution, vendor-only browser sources,
  session real-time limits, the FLAC fix, the VA-API driver with RGA, Plaid Pi's mpv, mpv's hwdec matching the driver and
  mpv build, mpv drawing 10-bit correctly, the Firefox Mali video library in place, the 6.1.189 kernel, automatic updates,
  the watchdog, nothing on port 111, the Bluetooth rule, the hold list, https-only apt sources, Pro Updates, the
  Plaid look with the music pill off, Killswitch, GNOME Software gone). Checks that passed without testing anything
  were fixed, and one that always failed was removed. On the release image: 133 of 133 on the board, and 133 of 133
  again after all seven first-click installers and Pro Updates had run.

### Kernel (source: tag `pi-desktop-5.0` in defcom5-rockchip/linux-rockchip)
- `6.1.189-vendor-rk35xx`: Armbian `rk-6.1-rkr7.2` at `44bbd021` merged with upstream stable v6.1.189 (merge commit
  `7b6195db`, vendor-driver interface fixes `f3411423`), plus the recipe's patches 0001–0017 (0002 was dropped, see
  Changed; 0012–0014 are Armbian's rtw88 patches, 0015 and 0016 the two Wi-Fi build fixes;
  0017 the Bluetooth rate limit). All but 0016 are
  also commits on the tag; 0016 lives only in the recipe because it patches drivers Armbian adds at build time.
  Running on the development board since 2026-10-11.
- The kernel base is pinned to the commit 4.0 was built from (Armbian `rk-6.1-rkr7.2` @ `44bbd021`) plus the stable
  merge, instead of following Armbian's branch head. Armbian's newer commits include an Orange Pi 5 change that renames
  the Ethernet interface from `end1` to `end0` (armbian/linux-rockchip #575); 5.0 does not take it, so existing
  static network configurations keep working.

## 4.0 Plaid — 2026-10-03

Successor to the retired 2.0.x line, on a new base: Ubuntu 26.04 packages, GNOME 50.1, built with the Armbian
framework on Armbian's Rockchip vendor kernel 6.1.172 (`rk-6.1-rkr7.2`, armbian/linux-rockchip `44bbd021`) plus
eleven Pi-Desktop patches. Release candidate test9: 78/79 first-boot checks on an Orange Pi 5B, 2026-10-03 (the
one fail was a setting the tester had changed). Image about 1.5 GB compressed.

### Kernel (source: tag `pi-desktop-4.0` in defcom5-rockchip/linux-rockchip)
- 0001 `drm/rockchip: vop2: reject AFBC modifier (no-flicker 4K@120 variant)` — the 2.0.x flicker root cause.
- 0002 `arm64: dts: rockchip: orangepi-5: bump CMA pool 256M -> 1024M` and 0005 `arm64: dts: rockchip: orangepi-5:
  source vp0 dclk from v0pll; CMA 512M` — net effect 512 MiB CMA, also set by the `cma=512M` boot argument.
- 0003 `drm/rockchip: vop2: raise dclk ceiling to 1200MHz for RK3588 4K@120Hz`.
- 0004 `drm/rockchip: vop2: keep the HDMI-PHY-PLL dclk decision at the 600 MHz TMDS limit` — without it rkr7.2 keeps
  FRL modes on the PHY PLL and 4K@120 never trains.
- 0006 `net: wireless: bcmdhd: handle NL80211_WPA_VERSION_3 in wl_set_wpa_version()` — WPA3 and WPA2/WPA3 networks
  were refused (deauth reason 13) with wpa_supplicant 2.11; upstream PR armbian/linux-rockchip#561.
- 0007 `drm/rockchip: dw_hdmi_qp: optional cap on the FRL per-lane rate` (knob, off by default).
- 0008 `drm/bridge: dw-hdmi-qp: tunable FLT_update poll interval after FRL training` — polling off by boot argument:
  the 100 ms SCDC polling wedged the monitor's DDC and gave black screens after 14 min–3 h at 4K@120.
- 0009 `drm/rockchip: dw_hdmi_qp: hide HDMI 2.1 FRL modes unless allow_frl=1` — the off switch; the image boots with
  `rockchipdrm.allow_frl=1`.
- 0010 `phy: rockchip: samsung-hdptx: don't touch FFE registers while suspended` — the hard hang on screen-off/wake
  at 120 Hz (register writes to a runtime-suspended PHY); proven on hardware 2026-09-25.
- 0011 `drm/bridge: dw-hdmi-qp: retrain an FRL link after a short HPD drop` — black screen after a monitor
  power-cycle at 120 Hz; proven 2026-09-25 with cable-pull, DPMS-off and 60 Hz negatives.
- Config: RT_GROUP_SCHED off (real-time scheduling for audio under cgroup v2), lockup and hung-task detectors on.
  Kernel, DTB, headers, U-Boot, BSP and firmware packages are held.

### Display
- 4K@120 Hz over HDMI 2.1 FRL offered by default; 4K@60 unchanged. The maintainer's daily driver since 2026-09-25.
- Arm Mali user-space driver (libmali g24p0, wayland-gbm) on the vendor kbase driver; a libmali-hook shim provides
  `EGL_EXT_device_query` so Firefox's graphics probe passes. Chromium and Chrome flicker-free.
- Screensaver instead of screen blank: per-user service (content from `~/Pictures/screensaver`, penguin-drop loop
  video default, idle inhibitor while showing and while locked, crash restart), GNOME blank locked off, GDM greeter
  blank/suspend off, patched gnome-control-center 50.3 (`+pd3.3`) with a Screensaver group in Settings ▸ Power.
  Default delay 15 min; lock on demand (Super+L) kept.
- HDR: mutter's 50.4/50.5 metadata fix tested; the maintainer's monitor stays pale (DSP-2).

### Audio
- PipeWire 1.6.9 / WirePlumber 0.5.17 (Debian packaging rebuilt), PulseAudio daemon gone; rtkit real-time allowed
  for group `audio` regardless of login timing (RR 20 from boot).
- 3.5 mm jack works: the vendor es8323 driver's "OUT1 Switch" defaults off — a boot oneshot turns it on; a user
  service follows the jack (plug → headphones, unplug → previous output). Verified by ear; 44.1/48/96 kHz follow
  the file.
- Outputs named (HDMI / Headphones (3.5 mm) / DisplayPort (USB-C)); HDMI is the default sink.
- Rhythmbox 3.5.1 (newest upstream, all 13 meson features, dark by default; held) with GStreamer codecs; Audacity
  3.7.8 (xtradeb); Brasero + cdrkit + cdrdao for burning.
- Bluetooth: the 2.0.x AP6275P fixes (boot race; coexistence `btc_params`) ported with the bt-sentinel; bluez
  mpris-proxy disabled (it muted Bluetooth speakers ~10 s at every YouTube ad).

### Video
- rockchip-vaapi 2.2.0, MPP snapshot `a8b19653` (2026-08-05) and librga `26a50ef` rebuilt for 26.04; codec and
  2D-engine device nodes opened to group `video` (root-only on an Armbian rootfs).
- **10-bit HEVC decodes on the video engine in Chromium** (measured on the release image 2026-10-03: 4K Main 10,
  595 frames, 0 dropped, ~21 % CPU across its processes). Firefox 156 falls back to software for 10-bit on this
  build — the reverse of 2.0.x; see KNOWN-ISSUES VID-5.
- Chromium 154 (xtradeb) is the default browser, with VA-API flags and a render-node override (the NPU registers as
  a second render node and Chromium picked it).
- mpv 0.41: `video-sync=display-resample` for files; audio-sync (plus deinterlace for DVD) profiles for DVD and
  Blu-ray — the 123 drops/min at 120 Hz on DVDs were the every-vsync redraw, not the CPU.
- VLC removed (its video path on this image is software-only under XWayland, a worse duplicate of mpv; Armbian's
  desktop list re-installs it, the recipe purges it).

### Network
- WPA3 (patch 0006): verified WPA2/WPA3 mixed, WPA3-only + PMF, 2.4 and 5 GHz, Wi-Fi 6 rates.
- `.local` names resolve (mdns4_minimal in nsswitch); gvfs-fuse and cifs-utils for NAS shares from Files.
- SSH: root login key-only (Armbian ships "yes").

### Desktop
- First login asks for a computer name (suggests `<user>-pidesktop`); login screen at every boot after the first
  (Armbian's autologin off-switch never fired); Log Out shown in the power menu.
- GUI password prompts: polkit ≥ 126's socket-activated agent helper needs `SO_PEERPIDFD` (Linux 6.5); on 6.1
  every prompt hung and the retries ate the CPU. Socket masked, classic setuid helper restored via
  dpkg-statoverride. Proven by six first-click installs on a fresh image.
- Files runs in its own user unit and unwritten data is capped at 256 MB, so a big copy can no longer get the
  session killed by systemd-oomd (systemd#35270). Proven with a multi-GB NAS→SD copy.
- "Open in Terminator" in Files; Plaid Terminator look and fastfetch greeting; "Pi-Desktop How-To.txt" on the
  desktop (Chrome, the first-click apps, screen scaling at 120 Hz).
- Plaid wallpaper default; dock layout; persistent journal (200 MB).
- All overlay files installed root-owned (test3 had six user-writable `/etc` files, including `modprobe.d`).

### Apps on first click; image size
- Desktop tier "mid": Firefox, LibreOffice (Writer/Calc/Impress/Draw/Math, no Base/Java), GIMP, Inkscape,
  Thunderbird (Mozilla Team PPA), VSCodium (own repo, key pinned) and Google Chrome (Google's repo, key pinned) are
  placeholders that install on first click (pkexec; the placeholder is removed on success). test8 with the full
  tier was 2.26 GB, over GitHub's 2 GiB release limit; test9 is 1.55 GB. Six installers measured on hardware
  2026-10-03 (GIMP 45 s, VSCodium 297 s, LibreOffice 99 s, Inkscape 69 s, Thunderbird 138 s, Chrome 45 s).
- VS Code (Microsoft build, telemetry on) not shipped; VSCodium offered instead.

### Licensing and identity
- Google Chrome no longer in the image (Google's terms: personal licence, no redistribution) — first-click installer
  instead.
- Firefox no longer in the image (Mozilla's distribution policy covers unaltered builds only) — first-click
  installer; the Mali libGL shim, wrapper and VA-API prefs are applied as it installs.
- Code GPL-3.0-or-later, artwork CC BY-SA 4.0; new LEGAL.md (corresponding-source table), PRIVACY.md and
  SECURITY.md; the os-release home and privacy URLs point to the project website and About shows a Pi-Desktop logo.
- Kernel source published as tag `pi-desktop-4.0`; the recipe published as defcom5-rockchip/pi-desktop-recipe.

### Still not done
- Suspend stays masked (PWR-1). 10-bit video is hardware-decoded in Chromium, Chrome and mpv; Firefox decodes it in software (VID-5). Video over USB-C untested (DSP-1).

## Unreleased — post-2.0.2 fixes in the recipe (the line was retired at v2.0.2; nothing below shipped as an image)
- Hardware video in Chrome via a second launcher, "Google Chrome (Hardware Video)" (VA-API + render-node
  override); the default Chrome launcher stays flicker-free (software compositing, CPU video). Chromium moves
  from liujianfeng 132 (V4L2 lane) to xtradeb 153 on the VA-API lane. Measured: HEVC 8-bit, H.264, 10-bit VP9
  at 4K60 on the VPU in both.
- Chromium typing/text-field flicker fixed: mutter composites browser surfaces instead of direct scanout
  (`/etc/environment.d/60-pidesktop-mutter.conf`). The image-thumbnail flicker is ANGLE-on-panfork and stays;
  Firefox remains the default (VID-1).
- Kernel 6.1.0-1027.27 (2026-09-08 build): Ethernet-after-long-sleep resume race fixed (stmmac/phylink reorder
  + YT8531 re-init; upstreamed to Armbian); Bluetooth SCO use-after-free fix re-applied; RGA 1.3.13.
  Suspend stays masked (sleep device tree not baked).
- BOOT-2 fixed: ssh host keys generated before sshd on first boot.
- Video driver v2.1.5 (created-depth surface export; libva auto-detection on Panthor/Panfrost stacks).
- mpv `video-sync=display-resample`: 4K60 zero-copy drops 605/900 → 0.
- Documented the AP6275P Bluetooth fix set (boot race + coexistence values) as canonical.
- Pi Desktop on the ubuntu-rockchip base is retired at v2.0.2 (2026-09-23). Successor: Pi-Desktop 3.0 on Armbian
  (Ubuntu 26.04 / GNOME 50 / vendor 6.1.172).

## 2.0.2 — 2026-09-07
- HEVC hardware-decoded, including in Firefox (driver v2.1.0+, Firefox HEVC policy).
- 10-bit works: HEVC Main10, H.264 High 10, VP9 Profile 2 advertised and displayed zero-copy in Firefox and mpv (driver v2.1.3).
- H.264 B-frame ghosting fixed (driver v2.1.2); 4K surface-pool exhaustion in VA-API Chromes fixed (v2.1.4).
- Chromium no longer loses its GPU process on 10-bit files; plays 8-bit HEVC in hardware (libv4l-rkmpp fork + HEVC flag).
- mpv defaults to zero-copy VA-API; the 10-bit guard profile is gone.
- Kernel 6.1.0-1027 with RGA driver 1.3.13; ES8388 silent-codec rule; `iw` added.
- Leaner: LibreOffice Writer + Calc only; Remmina, Shotwell, btop removed.
- Known: first-boot ssh takes ~4 minutes to come up (BOOT-2).

## 2.0.1 — 2026-09-04
- Odd-resolution VP9 green screen fixed (driver v2.0 "Reframe"); honest codec menu; Firefox default,
  flicker-free, hardware-decoded; mpv 0.38; Betterbird actually installed; Pro Updates in-image.
