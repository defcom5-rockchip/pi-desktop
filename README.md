# Plaid Pi (formerly Pi-Desktop)
### The Orange Pi 5, 5B and 5 Plus, as a desktop computer.

**Plaid Pi Plus 9.0** (Orange Pi 5 Plus) · **Plaid Pi 9.0** (Orange Pi 5B and 5; KDE Plasma, 2026-12-25) · [Download](#download) · [Every feature on one page](https://defcom5-rockchip.github.io/pi-desktop/features.html) · [Known issues](KNOWN-ISSUES.md) · [Changelog](CHANGELOG.md) ·
[Privacy](PRIVACY.md) · [Legal](LEGAL.md) · [Security](SECURITY.md) · [Website](https://defcom5-rockchip.github.io/pi-desktop/)

> The 2.0.x line on `ubuntu-rockchip` was retired at v2.0.2 (2026-09-23); 4.0 was its successor on a new base; 5.0
> (2026-10-19) continued it under the new name, then 5.5 and 6.0 (the Orange Pi 5B image); 6.5 (2026-11-17) added the
> Orange Pi 5 Plus with its own KDE Plasma image, 7.0 (2026-11-29) added Pure Audio to it, 7.5 (2026-12-03) fixed the
> picture that froze in Chrome and Chromium when YouTube switched a video's codec, and three GPU problems, 8.0
> (2026-12-09) all but ended the flicker of demanding 4K60 AV1 scenes in Chrome, made the first boot lock root when
> both root-password prompts are left empty and gave Pure Audio playlists, 8.5 (2026-12-16) kept Chrome 160 on the
> video engine and stopped the 5 Plus's wired network from stalling, and 9.0 (2026-12-24) lets mpv keep
> up with 4K and HDR video on the 5 Plus, adds *Play with mpv* to Chrome and Chromium and gives every board written
> from it its own machine ID. Plaid Pi 9.0 for the Orange Pi 5B and 5 (2026-12-25) is that 9.0 built for the 5B, which
> moves the 5B's image from GNOME to KDE Plasma — see the [CHANGELOG](CHANGELOG.md).

Two desktop images built from Ubuntu 26.04 packages with the Armbian build framework, on Armbian's Rockchip vendor
kernel merged with upstream stable Linux, plus kernel patches (Plaid Pi's own, Armbian's and, in 9.0, backported
upstream fixes): **Plaid Pi Plus 9.0** for the Orange Pi 5 Plus (RK3588; KDE Plasma 6.6 on Mesa's open Panfrost driver
on the kernel's Panthor driver, kernel 6.1.191) and **Plaid Pi 9.0** for the Orange Pi 5B and Orange Pi 5 (RK3588S;
the same desktop, GPU drivers and kernel, built for the 5B; up to 6.0 the 5B's image was GNOME 50 on Arm's Mali
driver with kernel 6.1.189, and 6.0's image was withdrawn). On this page "9.0" without a board means Plaid Pi Plus
9.0 on the Orange Pi 5 Plus; the other is called the 5B's 9.0 image. Not affiliated with or endorsed by
Canonical or Armbian. Not a Raspberry Pi product.

![The 6.0 GNOME image. Plaid Pi on a 32-inch 4K monitor at 120 Hz: tartan-canopied penguins parachuting over a dusk horizon under the Plaid top bar; the dock auto-hides until the pointer reaches the bottom edge.](docs/img/desktop.png)

*The picture shows the 6.0 GNOME image. From 9.0 the Orange Pi 5B and 5 have KDE Plasma, as the 5 Plus has.*

## What it is

Everything below was checked on an Orange Pi 5B: on the 5.0 release image (2026-10-19: 133 of 133 first-boot checks
passed, and again after all seven first-click apps and Pro Updates had run), again on the 5.5 release image
(2026-10-22: 147 of 147) and on the 6.0 release image (2026-10-26: 152 of 152), unless an item says it was measured on 4.0.
The 6.5 image was checked on an Orange Pi 5 Plus (2026-11-17: 150 of 150 first-boot checks, and again after Pro Updates
and all seven first-click apps); items marked 6.5 were measured there. The 7.0 image was checked on an Orange Pi 5 Plus
(2026-11-29: 164 of 164 first-boot checks, after one restart (163 of 164 on the first boot, which also resizes the card and took 50 s to reach the desktop)); items marked 7.0 were measured on that board, and each says on which build. The 7.5
image was checked on an Orange Pi 5 Plus (2026-12-02: 167 of 167 first-boot checks after one restart; 166 of 167 on the
very first boot, when resizing the card brought the login screen up 1 s past the check's 30 s limit); items marked 7.5
were checked on that board, and each says how. The 8.0 image was checked on an Orange Pi 5 Plus (2026-12-09: 171 of
171 first-boot checks on the very first boot, and 172 of 172 after Pro Updates, the first-click apps and a restart);
items marked 8.0 were checked on that board, and each says how. The 8.5 image was checked on the same board
(2026-12-16: 170 of 171 first-boot checks on the very first boot, when resizing the card brought the desktop up 2.3 s
past the check's 30 s limit, and 171 of 171 after a restart); items marked 8.5 were checked on that board, on
the 8.5 image or on a test image (8.0 with 8.5's kernel and mpv), and each says which. The 9.0 image was checked on the
same board (2026-12-24: 176 of 177 first-boot checks on the very first boot, when resizing the card brought the desktop
up 0.2 s past the check's 30 s limit, and 177 of 177 after a restart; watched by the maintainer on the release image:
4K60 HDR video (shown as SDR) in plain mpv, full screen, with no flicker, and heavy 8-bit 4K60 video, which looked
great); items marked 9.0 were checked on that board, on the 9.0 image or on
a test image (9.0 with driver 7.0.0, 7.5.0's code and the mpv script loaded for the tests, or 8.5 with kernel patch
0045), and each says which. Plaid Pi 9.0 for the Orange Pi 5B and 5 was checked on an Orange Pi 5B (2026-12-25: 180
of 180 checks of the image file, and 180 of 181 first-boot checks on the very first boot, when resizing the card
brought the desktop up 46.6 s into the start, past the check's 30 s limit; the release image was not restarted for a
second count). Most of its board tests ran earlier the same day on a test image built from the same recipe except
for one Pure Audio script (the fix in [AUD-5](KNOWN-ISSUES.md#aud-5-after-pure-audio-cpu-cores-6-and-7-lose-their-speed-tuning-until-a-restart-70-to-90-on-the-5-plus)); the first item below and
[KNOWN-ISSUES HW-3](KNOWN-ISSUES.md#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested) say what was checked on which, and what was not.

- **The Orange Pi 5B and 5 move to KDE Plasma (Plaid Pi 9.0 for those boards, 2026-12-25).** The 5B's image is now the
  5 Plus's 9.0 built for the 5B: KDE Plasma 6.6 on Mesa's open Panfrost driver and the kernel's Panthor driver, the
  same kernel, video driver 7.5.0, the mpv script, *Play with mpv*, Pro Updates 2.0.0, Pure Audio and Cinemosk. Up to
  6.0 it was GNOME on Arm's Mali driver. It is a new image: writing it erases the card, there is no upgrade in place,
  and a board that stays on 6.0 keeps GNOME. Why the change: measured on one Orange Pi 5B on 2026-12-25, a GNOME test
  build of the 9.0 recipe against the KDE test image, with the same board, screen, video driver, browsers and mpv
  (60 s per run of 4K60 streams, in mpv or in hls.js in a browser window; the counts are the players' own, and the
  maintainer watched the KDE runs, the GNOME runs ran unattended). mpv as each image ships it dropped 29.5 %, 31.9 %
  and 33.9 % of the frames of 10-bit HDR HEVC, VP9 and AV1 on GNOME and none on KDE, and 17 % against 2 frames of a
  heavy 8-bit AV1 stretch
  ([VID-6](KNOWN-ISSUES.md#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom)). Firefox 162 dropped 57 % of 10-bit VP9 on
  GNOME and 4.9 % on KDE. The KDE test image had the desktop up 14.7 s into its second start (the GNOME build's check
  read 20.0 s; systemd's count, the kernel's own 5 s not included). What got worse: Chromium 156 and Chrome 159 drop 5 to
  15 % of the frames of 10-bit HDR 4K60 video on KDE with the screen at 60 Hz, 7 to 19 % at 120 Hz (KDE's own pick on
  a 120 Hz screen), against 0.3 to 1.1 % on the GNOME build (about 7 % in one of its two AV1 rounds). mpv plays such
  video without the drops: *Play link with mpv* on a link to it, or `mpv` with the stream's address
  ([VID-13](KNOWN-ISSUES.md#vid-13-chrome-and-chromium-drop-frames-of-10-bit-hdr-4k60-video-on-the-kde-image-90-measured-on-the-orange-pi-5b)).
  Firefox's 4K60 AV1 is as bad on KDE as on GNOME
  ([VID-11](KNOWN-ISSUES.md#vid-11-firefox-drops-frames-in-the-heaviest-4k60-av1-scenes-80)). KDE's HDR setting is off on the image, so HDR
  video is shown tone-mapped to SDR; HDR output was not tried. Also checked on the 5B (2026-12-25): Wi-Fi joined a
  WPA2/WPA3 network with WPA3 on 5 GHz (a link rate of about 1 Gbit/s, no packet loss to the router) and, switched
  off and on twice, rejoined within 5 s each time (the release image); on the test image the Wi-Fi radio switched
  off and on seven times with no restart needed; Bluetooth music to a streamer without stutter (by ear); Pure
  Audio's first run on a 5B at 24-bit/192 kHz, the phone page showing BIT-PERFECT; the screen switched off and on 40
  times at 4K 120 Hz, the mode read back over SSH right every time (not watched); and *Play with mpv* from Chrome,
  on one video. Installed to the 5B's eMMC once after the release (2026-12-26, with `flash-emmc.sh`; the maintainer
  reported the board up from it). Not tested on a 5B with this image: the Orange Pi 5, the DisplayPort
  output, sound over HDMI and the headphone jack, Netflix and Prime Video, Cinemosk and discs, HDR output
  ([HW-3](KNOWN-ISSUES.md#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested)).
- **Pure Audio (new in 7.0 on the 5 Plus; on the 5B from its 9.0 image): the board as a quiet music player for a USB
  DAC that you run from a phone.** The Pure Audio menu entry (or `pure-audio on`) closes the desktop, with no
  restart, and mpv plays your music straight to a USB DAC: no PipeWire, no volume control on the board, no
  resampling when the DAC takes the file's rate, gapless,
  from copies of the coming tracks in memory. You browse, queue and control it at `http://<board>:8930/` on a phone or
  tablet; the page shows BIT-PERFECT when nothing on the board changes the samples, or says what changed (it cannot
  see the USB link, the cable or the DAC itself). From 8.0 the queue is a playlist: save and load it, shuffle by track
  or by album, repeat. The music comes from NFS shares, read-only (`pure-audio share NAS:/volume1/Music`). While it
  plays, Bluetooth is off, Wi-Fi is off when Ethernet carries the connection, the player is pinned to one big core at
  real-time priority, and the fan stays off until the chip reaches 70 °C. Tested on one 5 Plus before the release
  builds: the output captured through a loopback device on the board was bit-identical to the files at 16/44.1, 16/48,
  24/88.2, 24/96, 24/176.4 and 24/192 (FLAC, WAV, AIFF, ALAC), across gapless track changes (nothing was measured
  after the USB port); with 7.0's kernel and a pre-release player, a USB-to-optical adapter fed an Emotiva XMC-1 for
  about 2½ hours at 24/192 and 16/44.1, the page showing BIT-PERFECT and the XMC-1 the file's rate, gapless. The
  release build itself (2026-11-29) played 24/96 and 16/44.1 into a WiiM Ultra's optical input with the badge green,
  and the build before it, with the same player, 24/192 and 16/44.1 with a gapless track change and an album switched
  mid-song (by ear; nothing measured at the cable). That adapter takes no 88.2 or 176.4 kHz: such files are resampled,
  and the page says so. The page has no password: anyone on your network can use it while Pure Audio is on, saved
  playlists included ([SECURITY.md](SECURITY.md)). After its Shut down, switch the board's power off and on to start
  it again. "Pure Audio Guide.pdf" in the first account's Documents folder has every step; on 8.5 and 9.0 it is the
  guide written for 8.0, with playlists, plus one troubleshooting row (8.0's image has the 7.0 guide, without
  playlists). It is attached to the 8.5 release as
  [Pure-Audio-Guide-8.5.pdf](https://github.com/defcom5-rockchip/pi-desktop/releases/download/v8.5.0/Pure-Audio-Guide-8.5.pdf),
  and [KNOWN-ISSUES AUD-3](KNOWN-ISSUES.md#aud-3-pure-audio--what-to-know-70) has what to know (and
  [AUD-4](KNOWN-ISSUES.md#aud-4-pure-audio-stopped-once-with-the-usb-adapter-on-the-usb-c-port-85) the one time the
  music stopped in 8.5's testing). On the 5B, from its 9.0 image: the first run on a 5B (2026-12-25) played
  24-bit/192 kHz files to a USB-to-optical adapter; the phone page showed BIT-PERFECT, played from memory, and the
  kernel log had no USB underrun line
  ([HW-3](KNOWN-ISSUES.md#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested)).
- **The USB driver's recovery after a missed packet brought up to mainline (new in 7.0).** After a Missed Service Error
  followed by a ring underrun, the 6.1 xHCI driver skipped every queued isochronous transfer, so USB audio could lose packets
  with no ALSA xrun to show for it. Kernel patches 0030–0037 backport seven mainline fixes (6.11 to 6.15) and add one
  6.1-only fix. This was found by reading the driver; the short bursts of missed intervals the board reports look the
  same before and after, and no difference has been measured.
- **The 5 Plus's wired network no longer stalls (new in 8.5).** Its Ethernet ports (one was measured) could stop
  sending for 5 to 110 seconds until the driver's watchdog reset the chip; in Pure Audio the phone page stopped
  answering while the next tracks were copied from an NFS share (the music already in memory played on). The driver
  could take a packet it had just handed to the chip for one already sent and clear it, because a read barrier (it
  makes the processor read two values in the right order) was missing; kernel patch 0044 adds it. On the test board,
  in one boot (2026-12-11), the patched driver stalled in none of 200 large NFS reads and
  the unmodified one in 3 of 40 ([KNOWN-ISSUES](KNOWN-ISSUES.md#fixed-in-85)). 9.0 adds a guard to the same driver's
  clean-up (kernel patch 0045, [CHANGELOG](CHANGELOG.md)).
- **mpv keeps up with 4K and HDR video on the 5 Plus (new in 9.0).** On Mesa's Panfrost driver mpv's default renderer
  takes 20 to 24 ms of GPU time for a frame of HDR video, more than the 16.7 ms a frame has at 60 fps, so it dropped
  close to half the frames of HDR video and up to half in the heaviest 4K60 scenes. An mpv script in the KDE edition
  plays 4K and HDR video above 30 fps through KDE's video path instead (`--vo=dmabuf-wayland`). A 10-bit HDR10 AV1
  4K60 video dropped 7-9 of about 1,200 frames with it, against 524-604 without (2026-12-21, a test image with an
  earlier driver), and the maintainer watched an 81-minute 10-bit HDR10 VP9 4K60 file with it and 9.0's driver code on
  the 9.0 test image: no flicker (2026-12-23); on the release image (2026-12-24) the maintainer also watched 10-bit HDR10 AV1 4K60 video through it, with no flicker, and a heavy 8-bit AV1 4K60 stretch, which looked great; 10-bit HEVC through it was measured, not watched. The cost: KDE draws those videos: it scales them and, with its HDR setting off as on the image, shows HDR
  video tone-mapped to standard range (SDR; HDR output was not tried), so mpv's picture settings and Cinemosk's
  choices do not apply to them; `mpv --vo=gpu-next` plays a file the old way ([KNOWN-ISSUES
  VID-6](KNOWN-ISSUES.md#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom)). Video driver 7.5.0 made it possible:
  before it, 10-bit pictures through that output could show two frames at once ([Fixed in
  9.0](KNOWN-ISSUES.md#fixed-in-90)).
- ***Play with mpv* (new in 9.0).** In Chrome or Chromium, right-click a link to a video (on YouTube, its thumbnail or
  title) and choose *Play link with mpv*, or right-click the page and choose *Play page with mpv*: the video opens in
  mpv's own window, and a video in a playlist brings the whole playlist. Plaid Pi's own extension and helper hand mpv
  one http or https address from the page, with certificate checks on. Chrome and Chromium are first-click installs;
  each adds the extension by itself when it first starts. yt-dlp, which mpv uses for YouTube, is in the image as its
  nightly build; Pro Updates offers each new nightly when you open it. YouTube also needs Deno: before you play
  YouTube in mpv, open Pro Updates once and install Deno, which it offers, ticked. For Firefox the How-To recommends
  ff2mpv, which you install yourself. Checked by the maintainer in both browsers on a test image (8.5 with kernel
  patch 0045 and *Play with mpv* added, 2026-12-21), with a YouTube playlist.
- **An Orange Pi 5 Plus image (new in 6.5): KDE Plasma 6.6 on the open Panthor GPU driver.** The same video stack, the
  Plaid look on Plasma, Dolphin with the Network Drive and disc menus, 4K at 120 Hz on its first HDMI output; tested on one
  5 Plus here (what was not: [KNOWN-ISSUES HW-2](KNOWN-ISSUES.md#hw-2-orange-pi-5-plus--the-board-of-the-65-image-what-was-not-tested)).
  7.0 boots it with Rockchip's DDR init v1.24 and BL31 v1.56 (four CPU/NPU voltage errors no longer appear at boot) and
  sets the eMMC pins its device tree leaves out (kernel patch 0029).
- **DVDs and Blu-rays copied to folders play from the desktop (new in 6.5).** Right-click the folder in Dolphin ▸ *Play DVD
  or Blu-ray*, or double-click its VIDEO_TS.IFO; mpv opens the folder in place (0.42 adds ISO images and the disc menus). In a
  headless probe from the build PC, 53 of the 55 DVD folders on the maintainer's NAS opened as discs (the two that did not are
  incomplete copies); Streets of Fire was watched on the 5 Plus. Plex does not support such folders (its documentation), and
  Jellyfin 12.4 glues the wrong VOB files together (from its source).
- **A disc in a USB drive plays with its menu (new in 6.5).** Cinemosk's *Play the disc in the drive* starts a DVD in the
  disc's own menu (mpv 0.42). Bought DVDs need libdvdcss, which Plaid Pi cannot include: Cinemosk offers to build it on the
  computer. On the 5 Plus it took 1 min 50 s from Cinemosk's *Disc support* and 51 s from the first-time offer (one
  run each; it includes downloads, so it varies), and a bought DVD then played from the drive with its menu. Blu-ray discs
  go through the same button, and *Disc support* adds Java 21 for Blu-ray menus written in Java (from 7.0 the full
  runtime: 6.5's headless one left a Java menu black, [KNOWN-ISSUES](KNOWN-ISSUES.md#fixed-in-70) has the one-line fix).
  In 7.0 a disc plays from its mounted copy and the region follows the time zone. Plaid Pi includes nothing to decrypt commercial DRM Blu-rays. "Playing DVDs and Blu-rays.pdf" in the first account's Documents folder (7.0) has the steps and the keys.
- **Cinemosk (new in 6.5):** a picture-settings window for films. Smooth, Balanced or Sharp enlargement, with the GPU cost
  of each measured on the board shown next to the choice; banding clean-up, screen fill and even 24 fps motion (measured at
  120 Hz) for DVDs;
  per-folder overrides from inside mpv (Alt+C), a meter (Alt+M). From 8.5 *Open a film* plays full screen (watched on
  the 8.5 image); a copied DVD folder chosen there still plays without its menu, so use *Play a DVD or Blu-ray folder*
  for those ([APP-3](KNOWN-ISSUES.md#app-3-cinemosks-open-a-film-plays-a-copied-dvd-folder-without-its-menu-85)).
- **4K at 120 Hz over HDMI, out of the box** (the 5B since 4.0, the 5 Plus since 6.5). The vendor kernel reaches HDMI 2.1 FRL with our clock patches
  (0003 is based on jamautt's work in [ubuntu-rockchip#1326](https://github.com/Joshua-Riek/ubuntu-rockchip/pull/1326)).
  The three ways it failed on the way there — a black screen after 14 minutes to 3 hours, a hard hang when the
  screen turned off at 120 Hz, a black screen after the monitor was power-cycled — are fixed by kernel patches
  0008, 0010 and 0011, each re-tested on hardware. One boot argument hides 120 Hz again; 4K@60 needs none of this.
  On the 5 Plus, 4K at 120 Hz needs the first HDMI output (`kscreen-doctor -o` lists it as HDMI-A-1); if 3840×2160 at
  120 Hz is not offered, move the cable to the other HDMI output. The second output (HDMI-A-2) runs on a display channel
  that stops at 4K at 60 Hz, so there 120 Hz is offered only up to 2560×1440 (both outputs' limits checked on our board,
  2026-12-03). On the 5B's 9.0 test image KDE picked 4K at 120 Hz by itself, and the screen was switched off and on
  40 times at 4K 120 Hz; the mode read back over SSH was right every time (not watched), and KWin's memory was flat
  over the second 20 (2026-12-25).
- **A flicker-free desktop and browser.** On the 6.0 image the GPU's proprietary user-space driver instead of Mesa
  panfork, on the 6.5, 7.0, 7.5, 8.0, 8.5 and 9.0 images Mesa's open Panfrost driver on the kernel's Panthor driver, and AFBC
  scanout rejected in the kernel (patch 0001) on all of them. The Chromium typing and thumbnail flicker of 2.0.x is
  gone. Video in Chrome and Chromium on 7.5 was a separate matter, fixed in 8.0:
  [VID-10](KNOWN-ISSUES.md#vid-10-chrome-and-chromium-flicker-in-the-lower-picture-in-demanding-4k60-av1-scenes-75).
- **Hardware video, including 10-bit and AV1, in Chromium** (shipped on the 6.0 image, a first-click install on the 6.5,
  7.0, 7.5, 8.0, 8.5 and 9.0 KDE images). Our
  [rockchip-vaapi](https://github.com/defcom5-rockchip/rockchip-vaapi) driver (7.5.0 on 9.0, 4.0.0 on 6.0), on our
  build of Rockchip's
  MPP library. Measured on 4.0 (2026-10-03): Chromium decodes a 4K HEVC **Main 10** file on the video engine — 595
  frames, none dropped, about a fifth of the CPU (21 % across its processes) — so Jellyfin direct-plays 10-bit
  without transcoding, out of the box; Chromium is 155 in 5.0. H.264, 8-bit HEVC and VP9 likewise, and VP9 now
  runs on both decoder cores (see Dual-core VP9 below).
  **AV1** is new in 5.0: Firefox (first-click install; on the GNOME image with our small Mali library loaded by its
  launcher, on the KDE image on Mesa with nothing extra) plays
  YouTube 4K60 AV1 on the video engine with 1.2–1.5 % of frames dropped after start-up, where driver 3.0.0 dropped
  91–95 %; Chromium and Chrome start AV1 playback clean in 10 of 10 measured first plays (VID-5). mpv (0.41 in 6.0, 0.42 from 6.5) goes
  through VA-API, with profiles that keep DVDs and Blu-rays from stuttering at 120 Hz.
- **The Number Nine video driver.** Our VA-API driver, rockchip-vaapi (7.5.0 "Ticket to Ride" on 9.0, 4.0.0 "Pepper
  Pro" on 6.0), hands video to the RK3588's video engine, so Chromium, Chrome, Firefox and mpv decode H.264, HEVC, VP9 and
  AV1, 8- and 10-bit, in hardware (KNOWN-ISSUES lists the exceptions). 4.0.0 rebuilds the H.264 and HEVC headers per
  picture, so most of the streams earlier releases decoded wrong now decode bit-exact (VID-8: H.264 conformance 74 →
  111 of 135, HEVC 17 → 141 of 147). For AV1 it rebuilds the headers MPP needs from the VA-API parameters, and with
  our MPP build each picture is decoded once; in 8.0 that build (`+pd36`) keeps the AV1 decoder busier in heavy 4K60
  scenes (decoding flat out, about 67 pictures a second instead of about 59). 4.5.0 (7.5) puts each picture into the
  buffers a browser hands it, so the picture no longer freezes in Chrome and Chromium when YouTube switches a video
  from VP9 to AV1 (checked on the 5 Plus with Chromium 156 and Chrome 158, and in Chrome by eye on the 7.5 release
  image). On 7.5, in the most demanding 4K60 AV1 scenes, Chrome and Chromium could flicker instead, in the lower part
  of the picture
  ([VID-10](KNOWN-ISSUES.md#vid-10-chrome-and-chromium-flicker-in-the-lower-picture-in-demanding-4k60-av1-scenes-75)).
  5.0.0 (8.0) holds each AV1 picture back from the screen until the driver has finished copying it into the browser's
  buffer, with a fence from the kernel's `vgem` module, which 8.0 loads at boot: on our test video 0, 2 and 0 flashes
  of an older picture in three runs, against 134 without the fence, with 0.9–1.0 % of the frames dropped (Chrome 158).
  5.5.0 (8.5) answers the video-processing call with which Chrome and Chromium 160 clear each new picture buffer; with
  5.0.0 that call fails and they decode on the CPU
  ([VID-12](KNOWN-ISSUES.md#vid-12-chrome-and-chromium-160-will-decode-video-in-software-with-driver-500-80); Chrome
  Beta 160 dropped 3 to 11 of about 7,500 4K60 frames on the video engine, measured on a test image (8.0 with 8.5's
  kernel and mpv) with the 5.5.0 code; Chromium 160 takes the same path but was not tried). It also gives a player a
  copy of each 8-bit picture unless the player asks for every picture it shows and waits for it; mpv's
  `--vo=dmabuf-wayland` had shown some 8-bit pictures out of order (KNOWN-ISSUES,
  [Fixed in 8.5](KNOWN-ISSUES.md#fixed-in-85)). 6.0.0 checks the RGA engine's 10-bit output before it trusts it, and
  7.0.0 has the fixes of a review of the driver's code (VP9 at odd sizes, a 10-bit VP9 crash in FFmpeg at some widths,
  AV1 without order hints). 7.5.0 (9.0) waits until the desktop's GPU has finished reading a buffer before it copies
  the next picture into it, so 10-bit video through mpv's `--vo=dmabuf-wayland` no longer shows two frames at once
  (none in the samples, where 7.0.0 showed two frames in 24 to 40 % on a 10-bit VP9 clip:
  [Fixed in 9.0](KNOWN-ISSUES.md#fixed-in-90)).
  A fork of Eduardo García-Mádico Portabella's driver:
  [defcom5-rockchip/rockchip-vaapi](https://github.com/defcom5-rockchip/rockchip-vaapi). *Number Nine* is a tribute to
  the 1980s graphics-card maker, whose Pepper co-processor boards, Imagine 128 card and Ticket to Ride chip name the
  releases; not
  affiliated with or endorsed by Number Nine or the successors to its assets.
- **GPU fixes (7.5, kernel 0041–0043).** The GPU now slows down for heat at 85 °C with the CPUs; with the Panthor
  driver it kept its full clock up to the 115 °C shutdown. A speed change that arrives while the GPU is going to sleep or
  waking up now waits until the GPU is awake; before, it could freeze the board (our fix; a stress test that froze the
  board within seconds without it ran 10 minutes without a freeze on 7.5's kernel). Its "performance" speed setting
  (governor) holds full speed (1 GHz) after an idle moment instead of dropping to 200 MHz (a fix queued in upstream
  Linux); the default setting was not measurably affected.
- **Dual-core VP9.** The RK3588's two video decoder cores work on VP9 together again. A frame label that the hardware
  compares in 16 bits made both cores reset after 65,536 frames (about 18 minutes of 60 fps video), so upstream MPP
  and Plaid Pi 4.0 decoded VP9 on one core. Our fix wraps the label where the hardware does; Rockchip's reviewer
  accepted it ([rockchip-linux/mpp#976](https://github.com/rockchip-linux/mpp/pull/976)). In Rockchip's test decoder,
  4K60 VP9 runs 44 % faster for 10-bit and 29 % for 8-bit than on one core.
- **Full-screen video capable.** 4K video decoded on the video engine — H.264, HEVC, VP9 and AV1, 8- and 10-bit — and
  drawn zero-copy by mpv, full screen on a 4K monitor at 120 Hz; on the GNOME image the screensaver already loops a
  film full screen. On the 5B's GNOME images (up to 6.0) 10-bit 4K at 60 fps uses most of the GPU, and 4K60 10-bit AV1
  drops most frames in mpv ([VID-9](KNOWN-ISSUES.md#vid-9-av1-at-4k60-10-bit-drops-most-frames-in-mpv)); the 5B's 9.0
  image plays them through KDE, as the 5 Plus's does (the first item above). On the 5 Plus mpv's default
  renderer drops close to half the frames of HDR video at 60 fps; from 9.0 an mpv script plays 4K and HDR video above
  30 fps through KDE instead (HDR shown as SDR; above, and [KNOWN-ISSUES
  VID-6](KNOWN-ISSUES.md#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom)). What we got wrong: up to 8.5 this item
  said `--vo=dmabuf-wayland` plays a 10-bit 4K60 VP9 video smoothly. That was a frame count;
  watched with drivers 6.0.0 and 7.0.0, 10-bit video through that output flickered (8.0's and 8.5's drivers, 5.0.0 and
  5.5.0, make the same copy: read in their source, not run); driver 7.5.0 fixes it (VID-6).
- **Netflix and Prime Video in the browsers (new in 6.0).** Install Google Chrome with one click; Chromium and Firefox
  then use Chrome's Widevine module too, so keep Chrome installed (nothing is copied; it stays Google's install).
  Checked on the 6.0 test builds: Netflix plays in Chrome, Chromium and Firefox, Prime Video in Firefox and Chrome, and
  the sign-ins survive a reboot; other services using Widevine were not tried. Linux gets Widevine's software level,
  so the video is decoded by the CPU, not the video engine, and services choose the quality: Netflix sent 1080p at
  24 fps, Prime Video standard definition.
- **Films from a NAS without skips (new in 5.5).** **Network Drive** (Utilities, or right-click a share in Files ▸
  *Add as Network Drive…*) adds the share as a drive that reads 32 MiB ahead, so a short pause on the NAS doesn't
  interrupt the film; in a two-hour test a 4K AV1 film played from one in Firefox with no decoder stall
  ([KNOWN-ISSUES NET-1](KNOWN-ISSUES.md#net-1-films-played-straight-from-a-nas-share-smb-can-skip-with-the-sound-cutting-out)).
- **Wi-Fi joins WPA3 and WPA2/WPA3 networks.** Ubuntu 26.04's wpa_supplicant signals WPA3 in a way the vendor
  Wi-Fi driver never handled, so every modern home network refused the board. Patch 0006 fixes the driver, and
  Armbian merged it into its vendor-kernel branch on 2026-10-21
  ([armbian/linux-rockchip#561](https://github.com/armbian/linux-rockchip/pull/561)); Wi-Fi 6 rates measured on 5 GHz.
- **Bluetooth that survives Wi-Fi.** The two AP6275P fixes from 2.0.x — the boot race and the coexistence
  timing — are carried over with the self-healing sentinel. The ten-second mute at every YouTube ad on a
  Bluetooth speaker is gone (bluez's mpris-proxy was telling the speaker "stopped"; it is off).
- **Audio.** PipeWire 1.6.10 (1.6.12 from 7.0) and WirePlumber 0.5.18 with real-time priority from boot; GStreamer 1.28.9 from 6.5. The 3.5 mm jack works
  (the vendor codec driver shipped it switched off) and follows plugging like a laptop; HDMI is the default
  output (a USB audio device, when one is plugged in) and the outputs are named. Rhythmbox 3.5.1 — newest upstream, every feature on — Audacity (3.7.8 on 6.0, 4.0.2 on
  6.5) and Brasero, on both images.
- **A screensaver instead of screen blanking** on the GNOME image, with its own group in Settings ▸ Power (the KDE image
  uses Plasma's own power management); lock on demand; a login screen at every boot, with the Plaid Pi logo on it (GDM
  on the GNOME image, SDDM on the KDE image); Log Out back in GNOME's power menu.
- **Fixes you would otherwise find yourself.** GUI password prompts hang on Ubuntu 26.04 with a 6.1 kernel
  (polkit's new helper wants Linux 6.5) — fixed. A large file copy could get the whole session killed by
  systemd-oomd — fixed. The first boot asks for a computer name instead of every board having the same name. Every board
  also makes its own machine ID at its first boot (again from 9.0: on 8.0 and 8.5 every board written from one image
  had the same one); a board set up from either gets its own with two commands (tested on an 8.5 board, 2026-12-24)
  ([SYS-7](KNOWN-ISSUES.md#sys-7-every-board-written-from-the-same-image-has-the-same-machine-id-80-and-85)).
- **A small image; apps on first click.** 6.0: 1.39 GiB compressed (1,496,576,700 bytes); 6.5: 1.48 GiB (1,590,814,467 bytes);
  7.0: 1.34 GiB (1,437,802,726 bytes), with the firmware for chips its kernel has no driver for left out; 7.5: 1.34 GiB
  (1,435,668,868 bytes); 8.0: 1.35 GiB (1,446,108,735 bytes); 8.5: 1.35 GiB (1,453,505,142 bytes); 9.0:
  1.36 GiB (1,458,991,752 bytes); the 5B's 9.0: 1.36 GiB (1,462,478,463 bytes). Firefox, LibreOffice, GIMP,
  Inkscape, Thunderbird, VSCodium and Google Chrome sit in the app grid or the Application Launcher (Chrome and Firefox in
  the GNOME dock; Chrome, Chromium and Firefox in the KDE panel) as placeholders that download the real app from its own
  repository on the first click, then step aside; on the KDE image Chromium is one more such install. All seven
  ran on the 5.0 image on hardware (Firefox 158 from the Mozilla Team PPA, Chrome 155); six were timed on 4.0,
  45 seconds to five minutes. VS Code is not offered: Microsoft's build ships with telemetry on.
- **No snaps. No telemetry of our own.** What the Ubuntu and Armbian base still talks to is listed, with what we
  found, in [PRIVACY.md](PRIVACY.md). Armbian's browser policies (its start page and bookmarks, which made Chromium
  and Chrome say "Managed by your organization") are not applied since 5.0. From 7.0 an apt pin keeps Armbian's "agentic
  desktop" (a Hyprland desktop with an AI-agent panel) and the claude-code, codex and grok-cli packages it publishes for it
  from apt.armbian.com; anyone who wants one of those tools can get it from its maker.
- **Set both passwords at the first boot.** The image is built with Armbian's default root password, 1234; the first
  boot asks you to replace it and to choose your own. An empty answer for your account leaves it without a password
  (from 8.0 with a warning). Leaving the root password and its repeat empty leaves 1234 on 4.0 to 7.5; from 8.0 it locks root
  when the setup is finished ([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password)). Root cannot
  log in over SSH with a password, only with a key; system changes ask for your password, and Network Drive logins are
  stored readable by root only.
- **Updates that cannot undo the work.** Ubuntu's security updates and the browsers' own repositories update daily
  by themselves; Pro Updates (2.0.0 on 9.0, 1.5.0 before) shows and applies the rest when you open it, and from 9.0
  also offers each new yt-dlp nightly, and Deno, which yt-dlp needs for YouTube, checking each against
  the signature or the checksums Pro Updates pins. The kernel, device
  tree, bootloader, BSP and firmware packages are held and change only with Plaid Pi releases — otherwise
  Armbian's next release would replace the kernel and silently drop the patches. On 4.0 the daily automatic
  updates were switched off (Armbian's default): run `sudo apt update && sudo apt upgrade`, or turn them on as
  [SECURITY.md](SECURITY.md#if-you-run-pi-desktop-40) describes.

## Honest scope

**Supported boards:** the **Orange Pi 5 Plus** (the 9.0 image, like 6.5, 7.0, 7.5, 8.0 and 8.5, is built for it
and tested on it), the
**Orange Pi 5B**,
which Plaid Pi 9.0 (KDE Plasma; GNOME up to 6.0) is built for and tested on, and the original **Orange Pi 5**, which uses the 5B image: same chip, and the 5B's device tree is the 5's plus the eMMC and the
Wi-Fi/Bluetooth module, minus the SPI flash. We have no Orange Pi 5 to test on, so the 5 is supported through
[issues](../../issues), pull requests to the [recipe](https://github.com/defcom5-rockchip/pi-desktop-recipe) and [Discussions](../../discussions); readers
reported that the earlier 2.0.x image boots on it, and nobody has reported 4.0 or later on a 5 yet (see [KNOWN-ISSUES HW-1](KNOWN-ISSUES.md#hw-1-orange-pi-5-the-original-not-the-b--supported-runs-the-5b-image-untested-by-us)).
**Orange Pi 5 Plus:** its own image from 6.5 (KDE Plasma; the full RK3588, two 2.5 GbE ports), tested on one board here;
[KNOWN-ISSUES HW-2](KNOWN-ISSUES.md#hw-2-orange-pi-5-plus--the-board-of-the-65-image-what-was-not-tested) lists what was not tested (installing to eMMC, the Broadcom Wi-Fi module).
**Orange Pi 5B on 9.0:** [KNOWN-ISSUES HW-3](KNOWN-ISSUES.md#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested) lists what was and
was not tested on a 5B with the KDE image.

One maintainer, a vendor 6.1 kernel, best effort. It ships a [KNOWN-ISSUES](KNOWN-ISSUES.md) file on purpose —
we'd rather tell you what's rough than let you find out. Suspend is disabled. 10-bit video is hardware-decoded in
Chromium, Chrome and mpv, and in Firefox (on the GNOME image through our launcher library; VID-5, VID-7); AV1 in Chromium
can show a rare stale frame mid-stream; on 7.5, in the most demanding 4K60 AV1 scenes, Chrome and Chromium can flicker
in the lower part of the picture ([VID-10](KNOWN-ISSUES.md#vid-10-chrome-and-chromium-flicker-in-the-lower-picture-in-demanding-4k60-av1-scenes-75), fixed in 8.0; Firefox is not affected).
On the 5B's 9.0 image Chrome and Chromium drop 5 to 15 % of the frames of 10-bit HDR 4K60 video with the screen at
60 Hz, 7 to 19 % at 120 Hz (KDE's own pick on a 120 Hz screen;
[VID-13](KNOWN-ISSUES.md#vid-13-chrome-and-chromium-drop-frames-of-10-bit-hdr-4k60-video-on-the-kde-image-90-measured-on-the-orange-pi-5b); the 5 Plus was not
measured), and Firefox drops frames in heavy 4K60 AV1 scenes on both boards, most of them in the 5B's test
([VID-11](KNOWN-ISSUES.md#vid-11-firefox-drops-frames-in-the-heaviest-4k60-av1-scenes-80)).
With GNOME's HDR switch on, HDR on the maintainer's monitor stays pale, and that is the monitor
([DSP-2](KNOWN-ISSUES.md#dsp-2-hdr-looks-pale--on-the-monitor-we-have-it-is-the-monitor)); on the KDE images (the 5 Plus's, and the 5B's from 9.0) KDE's HDR
setting is off, so HDR video is shown tone-mapped to SDR; HDR output was not tried. The Orange Pi 5B and 5 have two display outputs,
HDMI 2.1 and DisplayPort over USB-C, nothing else (the 5 Plus adds a second HDMI output, which stops at 4K at 60 Hz, and an HDMI input, untested here:
HW-2); a passive HDMI-to-DisplayPort adapter cannot work on any computer
([DSP-1](KNOWN-ISSUES.md#dsp-1-two-display-outputs-a-passive-hdmi-to-displayport-adapter-cannot-work)).

Security updates for the Ubuntu packages come from Ubuntu's repositories for the life of 26.04. The kernel and
boot packages are built from Armbian's branch and refreshed with Plaid Pi releases: a new kernel means installing
the new image. Plaid Pi's own packages are updated with releases. There is no guaranteed support period
and no commercial product behind this. [SECURITY.md](SECURITY.md) says how to report a problem.

## Download

**Plaid Pi Plus 9.0 for the Orange Pi 5 Plus** — [its release page](../../releases/tag/v9.0.0):
`Plaid-Pi-Plus-9.0-orangepi5-plus.img.zst` (1.36 GiB; 6.61 GiB
written; a 16 GB card or more) and its `.sha256`.
**Plaid Pi 9.0 for the Orange Pi 5B and 5** — [release v9.0.0-5b](../../releases/tag/v9.0.0-5b):
`Plaid-Pi-9.0-orangepi5b.img.zst` (1.36 GiB; 6.62 GiB
written; a 16 GB card or more) and its `.sha256`. KDE Plasma; it replaces 6.0 (GNOME), whose image was withdrawn, and
it is a new image: no upgrade in place. On the Releases page the 5 Plus's 9.0 is the one marked Latest.
Verify the checksum, write the image to a microSD card or the eMMC (GNOME Disks, balenaEtcher or `dd`),
boot. The first boot grows the filesystem to the card, then asks (in a text console) for a root password, then a user,
a password and a computer name. Type both passwords: an empty answer is accepted
([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password)). If the setup stops before the desktop
appears (a power cut, say), log in at the text prompt as `root` (password 1234, or the root password you typed; if the
screen already shows a `root@` prompt, type `exit` first) and it starts again; not after Ctrl-C at the user-name
question ([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password)). Step by step on the [download
page](https://defcom5-rockchip.github.io/pi-desktop/download.html).

**Installing to eMMC? Read [EMMC-INSTALL.md](EMMC-INSTALL.md) first** (written for the 5B's onboard eMMC with the images up to 6.0; its `flash-emmc.sh` route was run once with the 5B's 9.0 image, on 2026-12-26: [HW-3](KNOWN-ISSUES.md#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested); untested on the 5 Plus). Copying a root filesystem onto eMMC does
*not* install a bootloader — the guide covers the correct install, wiping a factory-Android eMMC, and maskrom
recovery.

## The recipe is public

**Built on Armbian, by hook.** Plaid Pi images are built from pinned Armbian build-framework inputs. Armbian owns the
RK3588 boot chain: U-Boot, partition layout, kernel branch, device trees, modules, firmware, board-support packages
and the first-boot filesystem resize. Plaid Pi changes the kernel there: upstream stable 6.1.191 (6.5 to 9.0) or
6.1.189 (6.0) merged into Armbian's branch, and the recipe's patches (42 in 9.0, numbered 0001–0045 with gaps; 41 in
8.5, 0001–0044; 40 in 7.5 and 8.0, 0001–0043; 37 in 7.0, 0001–0040; 25 in 6.5, 0001–0028; 16 in 6.0, 0001–0017; of the
42, 27 are Plaid Pi's, 3 Armbian's and 12 upstream fixes) applied through Armbian's own `userpatches` mechanism, all
published with the source. Everything else is a userspace layer applied through Armbian's late image hook,
`customize-image.sh`, and every line of it is in the recipe repository. There is no default user: the first boot
creates yours. The image is built with Armbian's default root password, 1234. On 4.0 to 7.5 it stays unless you set a
new one when the first boot asks; from 8.0 the first boot replaces it with yours or, after two empty answers, locks
root when the setup is finished ([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password) has the
exceptions). From 7.0 each board makes its own SSH keys and self-signed certificate. Each board of 6.0 to 9.0 makes
its own machine ID, except on 8.0 and 8.5
([SYS-7](KNOWN-ISSUES.md#sys-7-every-board-written-from-the-same-image-has-the-same-machine-id-80-and-85)).

Don't trust the image; audit the recipe.

- **Recipe** — the Armbian `userpatches/` layer: build config, customize script, overlay (every service, rule
  and script), kernel patches, package build scripts:
  [defcom5-rockchip/pi-desktop-recipe](https://github.com/defcom5-rockchip/pi-desktop-recipe). The 5B's 9.0 is built
  from its branch `orangepi5b-9.0`, with the build inputs in its `inputs-9.0-5b` release.
- **Kernel** — Armbian's `rk-6.1-rkr7.2` at commit `44bbd021` merged with upstream stable v6.1.191 (9.0: tag
  `pi-desktop-9.0`, the same commit as 8.5's `pi-desktop-8.5`, 8.0's `pi-desktop-8.0`, 7.5's `pi-desktop-7.5`, 7.0's
  `pi-desktop-7.0` and 6.5's `pi-desktop-6.5`; the recipe's patches applied at build time; from 8.0 the kernel is built with `vgem`,
  `CONFIG_DRM_VGEM=m`) or v6.1.189
  (5.0–6.0: tag `pi-desktop-5.0`, all but 0016 also as commits on the tag; 0016 patches drivers Armbian adds at build
  time; 4.0: tag `pi-desktop-4.0`):
  [defcom5-rockchip/linux-rockchip](https://github.com/defcom5-rockchip/linux-rockchip).
- **Video driver** — [defcom5-rockchip/rockchip-vaapi](https://github.com/defcom5-rockchip/rockchip-vaapi),
  release [v7.5.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v7.5.0) (9.0;
  [v5.5.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.5.0) for 8.5,
  [v5.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.0.0) for 8.0,
  [v4.5.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v4.5.0) for 7.5,
  [v4.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v4.0.0) for 6.0).

[LEGAL.md](LEGAL.md) has the complete corresponding-source table, the licences and the trademark notes.

## The family

- **[Pi Studio](https://github.com/defcom5-rockchip/pi-studio)** — the audio-production sibling (Sonic Pi, Ardour,
  an offline NPU AI music copilot); its next release moves onto this kernel base.
- **Naked Network Pi** — the stripped, headless base *(coming)*.

## Credits

Built from Ubuntu 26.04 packages with the Armbian build framework, on Armbian's Rockchip vendor kernel; not
affiliated with or endorsed by Canonical or Armbian. The 1.x and 2.0.x line stood on the
[ubuntu-rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip) project — thank you.
Code GPL-3.0-or-later, artwork CC BY-SA 4.0. By defcom5-rockchip, with Claude as co-engineer.
