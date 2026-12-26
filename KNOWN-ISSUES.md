# Known Issues

Plaid Pi (formerly Pi-Desktop) is a niche distro with a single maintainer, running on the Rockchip vendor 6.1 kernel.
This file exists on purpose. We'd rather tell you what's rough than let you find out.

Current as of **Plaid Pi Plus 9.0** (the Orange Pi 5 Plus KDE image, 2026-12-24:
176 of 177 first-boot checks on the very first boot, the desktop 0.2 s past the check's 30 s limit while the card was
resized; 177 of 177 after a restart) and **Plaid Pi 9.0 for the Orange Pi 5B and 5** (the 5B's KDE image, 2026-12-25:
180 of 181 first-boot checks on the very first boot, the desktop past the check's 30 s limit while the card was
resized; [HW-3](#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested) has what was and was not tested),
with the findings of **Plaid Pi 6.0** (the last Orange Pi 5B GNOME image, 2026-10-26: 152 of 152; withdrawn) and of
8.5, 8.0, 7.5, 7.0, 6.5, 5.5, 5.0 and 4.0 kept where they still apply. The 2.0.x
sections further down are the retired line's history and stay as they were.

In this file "9.0" without a board means Plaid Pi Plus 9.0 on the Orange Pi 5 Plus; the image for the Orange Pi 5B
and 5 is called the 5B's 9.0 image.

---

## 4.0, 5.0, 5.5, 6.0, 6.5, 7.0, 7.5, 8.0, 8.5 and 9.0

Each entry applies to 4.0, 5.0, 5.5, 6.0, 6.5, 7.0, 7.5, 8.0, 8.5 and 9.0 unless its status line says otherwise;
GNOME-only entries (the dock, GDM, Settings, the screensaver service) do not apply to the 6.5, 7.0, 7.5, 8.0, 8.5 and
9.0 KDE images. The 5B's 9.0 image is a KDE image on the Panthor driver too: GNOME-only entries and entries about
Arm's Mali driver (VID-7, DSP-3 and DSK-1 among them) describe the 5B's images up to 6.0. Entries about the
KDE images were found on the 5 Plus (VID-13: on the 5B); expect them on the 5B's 9.0 image as well, unless they are
about the 5 Plus's own hardware. Few were checked again on a 5B:
[HW-3](#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested)
says which. Problems that 9.0 fixes are listed under [Fixed in 9.0](#fixed-in-90), those that 8.5 fixes under
[Fixed in 8.5](#fixed-in-85), those that 8.0 fixes under
[Fixed in 8.0](#fixed-in-80), those that 7.5 fixes under
[Fixed in 7.5](#fixed-in-75), those that 7.0 fixes under [Fixed in 7.0](#fixed-in-70), those that 6.5 fixes under
[Fixed in 6.5](#fixed-in-65), those that 6.0 fixes under [Fixed in 6.0](#fixed-in-60), those that 5.0 fixes under
[Fixed in 5.0](#fixed-in-50), each with the one-time fix for the earlier release where there is one.

### BOOT-4: The first login sets the time zone to "null" and hangs at "Generating locales" (6.0, 6.5; fixed in 7.0)

**Status:** found 2026-11-28; fixed in 7.0 · **Severity:** major at first boot · **Affects:** 6.0 and 6.5 images set up now

Armbian's first login looks the time zone up from the board's public IP address (ipinfo.io, then ipwhois.app). Since
November 2026 the second service can answer "Rate limit exceeded" instead. The first login then says the time zone setup
failed ("null"), enables every locale and generates them all: "Generating locales" sits there for several minutes. If
the board is restarted meanwhile, the first login is cut off and the desktop does not start. 7.0 does no lookup: it asks for
the time zone in a short menu and keeps English (US).

**On 6.0 or 6.5:** let "Generating locales" finish. Then, in a terminal, set your time zone and the language:

```
sudo timedatectl set-timezone America/New_York        # your own zone; timedatectl list-timezones shows them all
sudo update-locale LANG=en_US.UTF-8 LANGUAGE=en_US.UTF-8 LC_MESSAGES=en_US.UTF-8
```

and remove the empty `export LC_ALL=`, `export LANG=` and `export LANGUAGE=` lines the first login added at the end of
`~/.bashrc` and `~/.xsessionrc`; log out and in. (These steps were worked out from the first-login script and the 7.0
board, not tried on a 6.x board.)

---

### PWR-1: No suspend

**Status:** disabled on purpose · **Severity:** feature missing

Suspend, hibernate and hybrid sleep are masked and the desktop's automatic suspend is off, as in 2.0.x.
The 2.0.x Ethernet-after-sleep fix is in this kernel, but the sleep device-tree configuration and a
resume soak were never done on this image, and shipping sleep untested is worse than shipping none.
Shut down, or let the screensaver run.

---

### VID-5: 10-bit video in the browsers — hardware in Chromium and Chrome; in Firefox from 5.0 (software on 4.0)

**Status:** measured on the 4.0 release image, 2026-10-03; Firefox changes in 5.0 (last bullet) · **Severity:** performance · **Affects:** 10-bit files

This is the reverse of what 2.0.x did, so it is worth stating with the numbers. A 4K HEVC **Main 10** file, played
full-screen for 20 s on the release image (driver 2.2.0):

| | Chromium 154 (in the 4.0 image) | Firefox 156 (first-click install) |
|---|---|---|
| frames decoded / dropped | **595 / 0** | 571 / **26** |
| CPU | **~21 % across its processes** | 229 % + 121 % |
| video engine in use | **yes** | no |

- **Chromium and Chrome decode 10-bit HEVC on the video engine.** So does 8-bit HEVC, H.264 and VP9. Jellyfin's web
  client direct-plays 4K Main 10 in Chromium with no server transcode — nothing to install on the GNOME image, where it
  is the default browser (the KDE image installs Chromium on first click).
- **Firefox 156 decodes 10-bit in software — and that one is our bug, not Firefox's** (found 2026-10-05). The image
  ships a shim library so Firefox's graphics probe passes on the Mali driver, but the stock copy was parked in the same
  library directory under the same name and the loader picks it first, so the shim never loads and Firefox falls back
  to software for everything. Fixed in 5.0. On a 4.0 install, the fix is to move the parked stock file out of
  `/usr/lib/aarch64-linux-gnu/` and run `ldconfig`; after that Firefox hardware-decodes 10-bit HEVC and VP9 zero-copy.
  **Don't apply that by hand for now:** with the shim loaded, 10-bit plays zero-copy and draws near-black in Firefox and
  in mpv (VID-7), and 4.0's mpv settings then hit the screensaver decoder leak that 5.0 fixes.
- **Firefox decodes 8-bit video (H.264, VP9 profile 0 — YouTube) in software, and that one is Firefox's**
  ([Mozilla Bug 2078820](https://bugzilla.mozilla.org/show_bug.cgi?id=2078820), filed 2026-10-06 with a tested patch).
  Firefox imports the chroma plane of an 8-bit frame in a two-channel format the Arm Mali driver does not offer, the
  import fails, and the decoder re-initialises in software. 10-bit uses formats the driver does offer, which is why it
  imports once the shim loads (and then draws wrong, VID-7). As of 2026-10-18 a third version of the patch is with Mozilla's reviewer (the triage reviewer agreed with the approach on 2026-10-15); not merged. When
  Mozilla ships the fix it arrives as an ordinary Firefox update; whether 5.0's library (below) is then still needed
  will be re-tested.
- **AV1** is software in both on 4.0: the driver had no AV1 path, and Firefox has AV1 switched off so YouTube serves
  VP9. 5.0 ships rockchip-vaapi 3.5.0, which decodes AV1 on the video engine, and Firefox has it switched on (below).
  Measured on the development board: Firefox 157 playing YouTube 4K60 AV1 dropped 91–95 % of its frames with driver
  3.0.0, about 8 % with 3.5.0, and 1.2–1.5 % after start-up with the image's `media.video-queue.hw-accel-size=10`
  (about 4 % over a whole run); that needs the image's MPP build (`+pd33`; on a stock MPP the driver decodes AV1
  correctly but Firefox cannot keep 4K60, driver KNOWN-ISSUES KI-14). Chromium and Chrome: no green or stale frames at
  playback start in 10 of 10 measured first plays; a rare stale frame for one or two screen refreshes mid-stream, when
  the browser runs out of decoded pictures, remains open (driver KI-16). Firefox, mpv and ffmpeg are not affected by
  that one.
- **HDR** files play but look pale in both browsers: neither does HDR tone mapping on Linux (DSP-2). "Correct colours"
  for the browsers below means the picture is right apart from that, not the dark VID-7 pattern. mpv is the HDR player.

- **5.0: Firefox decodes on the video engine.** Plaid Pi's Firefox launcher loads libpidesktop-ffmali, a small LGPL
  library of ours, as Firefox's EGL/GL library; it works around both Mali import problems (the refused 8-bit chroma
  plane; VID-7's integer brightness plane) without modifying Firefox. Measured 2026-10-12 with Firefox 157.0 from the
  Mozilla Team PPA: 1080p 24 fps H.264 (8-bit), VP9 and AV1 (8- and 10-bit) test clips decode on the video engine;
  4K60 AV1 was measured afterwards with driver 3.5.0 (the AV1 bullet above). Not yet measured in Firefox: 10-bit 4K60
  smoothness, HEVC, and the picture against a reference (checked by eye
  only). `PIDESKTOP_FFMALI=0` (with Firefox closed) turns it off and restores 4.0's behaviour. The Firefox installer
  on the 5.0 image installs the Mozilla Team PPA's current Firefox (158 at release) and this library.

Evidence, including the test clip and the decoder log, is kept with the project notes. The picture is right too:
Chromium and Chrome both played a 10-bit HDR VP9 4K60 file on the video engine with correct colours, checked by eye on
2026-10-09. They probably hand the GPU the whole frame at once, which the Mali driver draws correctly (VID-7).

---

### VID-6: 10-bit 4K60 in mpv leaves little GPU headroom

**Status:** measured on the Orange Pi 5B images 2026-10-09 (5.0, mpv `0.41.0-2ubuntu4+pd1`) and 2026-10-24 (6.0), and
on the 5 Plus on 2026-12-09 (8.0), 2026-12-21 (the 8.5-based test image: 8.5 with kernel patch 0045) and 2026-12-22
and 2026-12-23 (the 9.0 test image: 9.0 with driver 7.0.0, 7.5.0's code and the script loaded for the tests), below;
on the 5 Plus worked around from 9.0, whose mpv script plays 4K and HDR video above 30 fps through the
desktop, and on the 5B from its 9.0 image, which has the same script (measured 2026-12-25, at the end of this
entry) · **Severity:** performance · **Affects:** 10-bit 4K video at 50-60 fps in mpv on the 5B's GNOME images (up
to 6.0). On the KDE images (the 5 Plus's, and the 5B's from 9.0; the wording below says 5 Plus, where it was
measured), mpv's default renderer (`gpu-next`) with HDR video above 30 fps at 4K, or at any size full screen, and with
the heaviest 4K60 scenes. Up to 8.5 that renderer is the default; on 9.0 it draws those videos only when it is chosen
(`--vo=gpu-next`, or `vo=gpu-next` in mpv.conf), when the script is switched off, when hardware decoding is off or
does not start, or outside a KDE Wayland session. On 4.0 (Orange Pi 5B), mpv plays 10-bit through copy-back, which
runs 10-bit 4K60 at about half speed.

5.0's mpv draws 8-bit and 10-bit video zero-copy (VID-7). Measured on the development board, full screen on a 4K@120 output,
with the image's settings, 20 s after a 5 s settle (frames dropped out of about 1,200; GPU load median):

| Video | Zero-copy (5.0 default) | Copy-back |
|---|---|---|
| 10-bit HDR10 HEVC 4K60 (a real HDR test clip) | 6-18 dropped, GPU 94-95 % | half speed (11 s of video in 20 s), 338-350 dropped |
| 10-bit HDR10 VP9 4K60 (the same clip re-encoded) | 16-48 dropped, GPU 89-96 % | half speed (11 s in 20 s), 268-347 dropped |
| 10-bit HLG VP9 4K24 (a concert, 30 s) | 1 dropped, GPU 38 % | not measured |
| 8-bit SDR H.264 4K60 (synthetic test pattern) | 4-12 dropped, GPU 28-36 % | 248 dropped |

At 10-bit 4K60 the GPU is close to its limit, and settings that add GPU work push it over (10-bit HDR10 HEVC 4K60):
`--deband=yes` 278 dropped; mpv's default colour scaler, lanczos, instead of the image's bilinear: 123; the older
`--vo=gpu` renderer: 396; `--video-sync=display-resample` instead of the image's audio sync: 13.5 s of video in 20 s.
10-bit at 24-30 fps has plenty of room. Chromium and Chrome also play 10-bit 4K60 on the video engine with a correct
picture (checked by eye, 2026-10-09).

5.5's mpv (`+pd2`, built with Ubuntu's compiler flags) was measured side by side with `+pd1` on 2026-10-21 on four 4K60
clips: the same dropped frames and GPU load, and pixel-identical pictures. That run had the output at 1080p60, so the
4K@120 table above is still `+pd1`'s.

**6.0, measured 2026-10-24** (driver 3.5.0; full screen on the 4K@120 output, the image's settings, the same clips): two runs each
with mpv `+pd2`'s binaries, which `+pd3` ships unchanged: 10-bit HDR10 HEVC 4K60 2 and 1 dropped, 10-bit HDR10 VP9
4K60 8 and 3, 8-bit H.264 4K60 0 and 1; one run with `+pd3` installed: 2, 1 and 0. The decoder dropped none. During a
later HEVC run sampled once a second, the GPU sat at 92-100 % load at its 1 GHz maximum (10 dropped in that run), so
the 10-bit HDR clips can hitch now and then. Watched by the maintainer: when playback starts full screen, the desktop
wallpaper shows in the top-right corner for a moment (mpv's window covers the screen a frame or two after it goes full
screen), then the picture is clean. That flash is the same on the 8-bit clip at 35 % GPU load, with the shell
extensions off or on, and with USB devices unplugged; it is cosmetic and not a decoding or GPU-load problem. The kernel
logged no display or decoder errors. mpv's binaries, the GPU driver and the kernel are the same as 5.5's, so this is
likely not new in 6.0, but 5.5 was never measured at 4K@120.

**On the Orange Pi 5 Plus images (Mesa's Panfrost driver), `gpu-next` drops close to half the frames of a 10-bit 4K60
VP9 video.** Everything above is from the Orange Pi 5B images, on the Mali blob driver; the desktop (GNOME there, KDE
here), mpv's version and the clips differ too. On 8.0 (2026-12-09), a downloaded 10-bit HDR10 VP9 4K60 YouTube video,
in a window on the 4K@120 output with the image's settings, dropped 529-534 of about 1,200 frames in 20 s with
`gpu-next`, and 3-5, all at the start, with `--vo=dmabuf-wayland`, where the desktop draws the video. The GPU ran at
its 1 GHz maximum in both (87-88 % busy with `gpu-next`, 97-98 % with `--vo=dmabuf-wayland`), so the desktop's way has
little to spare too. An 8-bit AV1 4K60 video (3840x1600) dropped 21 frames with `gpu-next`, 16 of them in the first 5
s (counted, not watched; heavier 8-bit AV1 4K60 scenes drop far more, below). 10-bit HEVC at 4K60 was not measured on
this image. VID-9 has the AV1 numbers.

**Why, measured for 9.0** (2026-12-21 and 2026-12-23, mpv `~pd6`, the same build in 8.5 and 9.0): on Mesa's
Panfrost driver `gpu-next` takes 20 to 24 ms of GPU time to draw a frame of HDR video, nearly all of it in the pass
that maps HDR to the screen, and at 60 frames a second a frame has 16.7 ms. The pass is drawn at the size of the
screen, so an HDR video at 1080p or 1440p played full screen costs as much as a 4K one. Cheaper tone-mapping settings
left it above 16.7 ms (17.9 ms at best); for HDR video the screen at 60 Hz instead of 120 Hz, and the memory held at
its top speed, changed nothing (the memory ran at its top speed in every sample anyway, its bus below 60 % busy). The
Orange Pi 5B images, on Arm's Mali driver, run the same pass in time (the tables above). An 8-bit frame takes 4 to 9 ms
to draw, yet the heaviest stretch of an 8-bit AV1 4K60 video still dropped frames in 20 s with `gpu-next`: 457 to 588
at 120 Hz on 2026-12-21, 214 to 254 at 120 Hz and 60 at 60 Hz on 2026-12-23; why is not pinned down.

**From 9.0 mpv picks the desktop's way by itself** (Orange Pi 5 Plus, KDE edition). The image's mpv script,
`/etc/mpv/scripts/pidesktop-fastvo.lua`, plays a file with `--vo=dmabuf-wayland` and mpv's decoder queue
(`--vd-queue-enable=yes --vd-queue-max-samples=8`) when all of these hold: mpv runs in KDE on Wayland, no output was
chosen (no `--vo` on the command line or in your mpv.conf), hardware decoding is on and the video engine decodes the
codec, the video runs above 30 frames a second, and it is 4K (at least as many pixels as 3840×1600, known before the
file starts) or HDR (PQ or HLG, known from its first picture, so an HDR video below 4K switches output once as it
starts). mpv's terminal then says "zero-copy output". If hardware decoding does not start, the script goes back to the
default renderer, which shows software-decoded pictures.

Dropped frames of about 1,200 in 20 s runs on the 4K@120 output (2026-12-21, the 8.5-based test image with driver
6.0.0):

| Video | `gpu-next` | with the script |
|---|---|---|
| 10-bit HDR10 AV1 4K60 (the YouTube video under VID-9) | 524-604 | 7-9 |
| 10-bit HDR10 VP9 4K60 (the same video's VP9 version) | 487-558 | 1-8 |
| 8-bit AV1 4K60, its heaviest stretch | 457-588 | 5-10 |
| 8-bit AV1 4K60, a light stretch | 20-27 | 9 |
| 10-bit HDR10 HEVC 1080p60, full screen | 519-556 | 7-8 |
| 10-bit HDR10 HEVC 1440p60, full screen | 486-511 | 10-15 |
| 8-bit AV1 1080p (the script leaves it to `gpu-next`) | 1 | 1 |

Also run that day: seeks, pause, frame steps, full screen on and off, a playlist of 4K60, 1080p and 4K60 files (the
output follows each file), `--vo=gpu-next` and the off switch (both respected), and the driver told to hide AV1, so
that hardware decoding could not start (back to `gpu-next`). Those runs counted frames. With driver 6.0.0, 10-bit
video through this output showed two frames at once where the picture moved; 9.0's driver, 7.5.0, fixes that ([Fixed
in 9.0](#fixed-in-90)). With 7.5.0's code (2026-12-23, the 9.0 test image, full screen, KDE's HDR setting off), a
10-bit HDR10 VP9 4K60 clip dropped 4 of about 1,200 frames at 60 Hz and 8 at 120 Hz with plain `--vo=dmabuf-wayland`
(without the script's decoder queue), and 467 to 492 with `gpu-next` in the same session (five runs, some with other
settings; `gpu-next` on 7.0.0, its HDR pass costs the same with every driver). Watched by the maintainer the same day
on the 9.0 test image, with 7.5.0's code and the script, on an 81-minute 10-bit HDR10 VP9 4K60 file: no flicker; mpv
counted no frame dropped by the decoder and 11 by the output (how long it ran was not recorded), and the colours
(shown as SDR) looked good to the maintainer (compared with plain `--vo=dmabuf-wayland`; whether against `gpu-next`
side by side was not recorded). On the test images, 8-bit 4K60 video and 10-bit HEVC and AV1 through the script were measured (frame counts, and the
flicker meter in [Fixed in 9.0](#fixed-in-90)), not watched. On the 9.0 release image (2026-12-24) the maintainer watched two 4K60 HDR files (VP9 and AV1) in plain mpv, full
screen: no flicker; a heavy 8-bit 4K60 AV1 stretch looked great (10-bit HEVC was not watched). Through `gpu-next` the
VP9 file's colours looked as good to the maintainer as through the zero-copy output (one after the other). In short
logged runs of the same files mpv printed "zero-copy output" for each, and a 1080p 24 fps clip stayed on `gpu-next`.

What the script costs:

- KDE draws these videos, not mpv: mpv's scaling filters, shaders, debanding and tone-mapping settings, and Cinemosk's
  choices, do not apply to them. KDE scales the picture, and KDE's HDR setting is off on the image, so KDE shows HDR
  video tone-mapped to standard range (SDR); HDR output was not tried.
- The GPU has little to spare: KDE's compositing kept it 99-100 % busy in the 2026-12-23 runs.
- The decoder queue holds up to eight more decoded pictures (more memory; how much was not measured).
- Subtitles and mpv's on-screen display show (a text subtitle was tried, not judged by eye); `screenshot video` works,
  and a window screenshot shows what KDE drew.
- HDR at 24 to 30 frames a second stays with `gpu-next`, whose pass fits the 33-42 ms such a frame has; so do DVDs,
  Blu-rays and films at 24 fps, and Cinemosk works for them as before.
- To play a file with mpv's own renderer: `mpv --vo=gpu-next FILE`. Any `--vo=`, on the command line or in your
  `~/.config/mpv/mpv.conf`, wins over the script. To leave the script out of one run:
  `mpv --script-opts=pidesktop_fastvo-enable=no FILE`. To leave it out of every run, *Play with mpv*'s included
  (which passes mpv no `--vo` or `--script-opts`), run
  `mkdir -p ~/.config/mpv/script-opts && echo enable=no > ~/.config/mpv/script-opts/pidesktop_fastvo.conf`
  once (not tried that way).

**What we got wrong:** the 8.0 and 8.5 README said a 10-bit 4K60 VP9 video "plays smoothly" with
`--vo=dmabuf-wayland`, and VID-6 and VID-9 suggested that output for 10-bit 4K60. That came from counting frames, not
from watching. Watched on 2026-12-22 (the 9.0 test image), 10-bit video through that output flickered on the right
side and at the bottom, where the picture moved, with drivers 6.0.0 and 7.0.0. 8.0's and 8.5's drivers, 5.0.0 and
5.5.0, make the same copy (read in their source; not run). On an 8.5 board, play 10-bit video with mpv's default
output, or install driver 7.5.0 ([Fixed in 9.0](#fixed-in-90)).

Plaid Pi's mpv is held. If Ubuntu's mpv replaces it anyway (after `apt-mark unhold mpv` and an upgrade), dpkg
installs Ubuntu's own `/etc/mpv/mpv.conf` without asking, because the file still matches Plaid Pi's package. That
file says `hwdec=vaapi` (10-bit near-black, VID-7) and has no `gpu-api=opengl` (mpv falls back to software
rendering). Fix it by setting `hwdec=vaapi-copy` and adding `gpu-api=opengl` and `video-sync=audio`, or reinstall
Plaid Pi's mpv package from the release.

**The Orange Pi 5B on its 9.0 image, measured 2026-12-25.** One 5B with the same screen, video driver (7.5.0) and mpv
(`0.42.0-1~pd6`) under two test builds of the 9.0 recipe: a GNOME one (Arm's Mali driver, the screen at 4K 60 Hz) and
the KDE test image (4K 120 Hz, KDE's own pick; HW-3 says how it differs from the release image). mpv played HLS copies
of 4K60 clips full screen, 60 s measured after 20 s to settle; frames dropped out of about 3,600, mpv's own counter
added up second by second:

| Clip, 4K60 | GNOME build, mpv's renderer (its default) | KDE image as shipped (the script) | KDE image, mpv's renderer chosen (`--vo=gpu-next`): screen at 120 Hz / 60 Hz |
|---|---|---|---|
| 10-bit HDR10 HEVC | 1,062 (29.5 %) | 0 | 1,358 / 1,384 |
| 10-bit HDR10 VP9 | 1,149 (31.9 %) | 0 | 1,433 / 1,400 |
| 10-bit HDR10 AV1 | 1,220 (33.9 %) | 0 | 1,565 / 1,500 |
| 8-bit AV1, a heavy stretch | 611 (17 %) | 2 | 281 / 40 |
| 8-bit H.264 | 32 (0.9 %) | 0 | 2 / not run |

So on the 5B too the gain for HDR video is the script's path through KDE, not the GPU driver: mpv's own renderer
drops more HDR frames on Mesa's Panfrost driver than on the Mali driver (and fewer of the 8-bit clips). With the
script mpv's processes used 53 to 59 % of one CPU core. A 1080p60 stream and a 24 fps HDR film stayed on mpv's
renderer on the KDE image, as the script intends (13 and 1 frames dropped). The maintainer watched the KDE runs on
the screen, the GNOME runs ran unattended; the counts are mpv's. During the HEVC clip on the GNOME build the GPU ran
at its top clock at 93 to 100 % load. That build dropped far more than 6.0 did on 10-bit HDR HEVC and VP9 (above: 1
to 8 of about 1,200 frames; AV1 was already poor on 6.0: VID-9). The two were not compared like for like (6.0: files,
20 s, the screen at 120 Hz, driver 3.5.0, mpv 0.41), and why they differ is not known.

The script's output was also run on the GNOME build, set by hand (`--vo=dmabuf-wayland --vd-queue-enable=yes`), in
unattended runs. On the three 10-bit HDR clips and the 24 fps HDR film it dropped 0 frames (counted, not watched: whether the 10-bit
picture was right on the Mali driver was not seen, VID-7), with mpv's processes at 34 to 62 % of one core. On the three 8-bit streams (the 1080p60 ladder, 4K60 H.264 and the heavy AV1 stretch) the desktop
refused mpv's pictures (mpv's log: "failed to import supplied dmabufs: Arguments are inconsistent") and mpv stopped
answering, so no frames were counted; nobody was at the screen. That output therefore could not be the default on the
GNOME build as it was; why GNOME refused the 8-bit pictures was not looked into. Under KDE, on Mesa's driver, the same output plays
8-bit and 10-bit video (the table).

---

### VID-7: Zero-copy 10-bit video draws near-black on the Mali driver

**Status:** found and root-caused 2026-10-09; open in the driver, worked around in Plaid Pi's mpv and, from 5.0, for
Firefox · **Severity:** wrong picture · **Affects:** Firefox on 4.0 with the manual fix in VID-5, and on 5.0 only if
its library is switched off (the launcher then hides 10-bit); Ubuntu's mpv when zero-copy is on (4.0's settings once
the shim loads, or set by hand)

*Zero-copy* hands the video engine's frame straight to the GPU. *Copy-back* copies it into ordinary memory first:
slower, but it always draws correctly.

Seen first as a 10-bit HDR test file that played "really dark with reds, never a bright clean screen". Colour bars
show the pattern: yellow, green and cyan go almost black while red, blue and magenta keep their hue. That is a picture
with no brightness (luma) and only colour (chroma) left.

The cause is in the Arm Mali driver (`libmali` g24p0), measured with a stand-alone probe that leaves the video driver
and the players out. A 10-bit frame reaches the GPU as two planes: brightness as 16-bit samples (`DRM_FORMAT_R16`),
colour as pairs of 16-bit samples (`GR1616`). The Mali driver imports the colour plane as an ordinary normalised
texture, which samples correctly, but imports the brightness plane as an *integer* texture (`GL_R16UI`). Video shaders
read textures as fractions between 0 and 1, and an integer texture read that way returns 0. The data itself is intact:
read as integers, every sample is exact, and the same bytes uploaded as an ordinary texture (copy-back) draw correctly.
Every VA-API driver version tested shows it (2.1.5, 2.2.0, 2.2.1~pre2), and so does Ubuntu's stock mpv: it is the Mali driver's import, not the VA-API driver's.

What the image does about it now:
- mpv: Plaid Pi's own mpv samples the integer-format plane as what it is (and copies the refused 8-bit chroma
  plane), so 8- and 10-bit draw zero-copy (8-bit identical to copy-back; 10-bit within one 8-bit step on about 5 % of
  pixels, no bias). It is held, because Ubuntu's mpv would
  draw 10-bit near-black with zero-copy on. With any other mpv the recipe keeps copy-back and a profile that switches
  10-bit files to copy-back; the first-boot check confirms which case the image is in.
- Firefox (5.0): the launcher loads libpidesktop-ffmali, which copies a plane the driver imported as an integer
  texture into an ordinary 16-bit texture on the GPU as Firefox binds it (the copy described below); Firefox is
  unmodified. In a stand-alone test that imports the planes the way Firefox does, every sampled texel then matches the
  source; with the library off the brightness plane reads ~0. 1080p 10-bit VP9 and AV1 decode on the video engine in
  Firefox 157 (2026-10-12); the picture was checked by eye only and 10-bit 4K60 is not measured. The copy costs about
  2.2–2.5 ms per 4K frame in the test. With `PIDESKTOP_FFMALI=0` the launcher hides 10-bit as on 4.0 (software,
  correct picture, verified 2026-10-09). Firefox's own setting for turning zero-copy off does not help: its copy goes
  through the same texture import (checked with screenshots); 5.0 locks that setting on.
- Chromium and Chrome are not affected: they draw 10-bit correctly (checked by eye with a 10-bit HDR file), probably
  because they hand the GPU the whole frame at once, which the Mali driver converts correctly (shown in the probe).

The fix in a player: either sample the plane as the integer texture it is, with the right scaling (what Plaid Pi's
mpv now does for the brightness plane: no copy), or copy it on the GPU into an ordinary 16-bit texture before drawing
(a few milliseconds per 4K frame). The copy gives a picture bit-identical to copy-back; integer sampling is within one
8-bit step of it on about 5 % of pixels with no bias (rounding between the GPU's normalised read and an exact integer
read). Sampling it in mpv's older `vo=gpu` renderer exposed a precision bug in that renderer's integer path (a 1/65535
factor folded into a multiplier that is printed with six decimals: 2 % dark); the patch fixes that too.

---

### VID-8: H.264 and HEVC streams the hardware path got wrong — fixed in 6.0 except the cases below

**Status:** fixed in 6.0 (rockchip-vaapi 4.0.0) for most streams; open for the cases below · **Severity:** was a wrong
picture or a stall on specific streams · **Affects:** every release before 6.0 (driver 3.5.0 and earlier); in 6.0 the
remaining cases below and the weaved output of interlaced H.264

Measured on 2026-10-23 (driver 3.5.0) and 2026-10-25 (4.0.0) with the H.264 and HEVC conformance suites (Fluster,
`ffmpeg -hwaccel vaapi`), against the suites' reference checksums; everyday web video and the test clips elsewhere in these notes were never affected. Driver
4.0.0, which 6.0 ships, fixes the causes:

- **H.264 streams with custom scaling matrices** (x264 `--cqm`, many Blu-ray and broadcast encodes) decoded slightly
  wrong at every bit depth: the driver now writes the stream's matrices into the headers it rebuilds (driver KI-17).
- **HEVC whose slices use reference-picture sets stored once in the stream's sequence header (SPS)** decoded with wrong references or stalled the
  decoder; the driver now rewrites those slices with the sets spelled out (driver KI-5), and rebuilds the HEVC picture
  parameters for every picture, with the stream's scaling lists (KI-22).
- **H.264 streams that change settings between pictures, use several CAVLC slices per picture, or are 10-bit (High 10)**
  could decode wrong (driver KI-17, KI-21).
- **Interlaced H.264** (field, PAFF, MBAFF: TV recordings, some DVD and Blu-ray sources) was mostly refused; it now
  decodes on the video engine (driver KI-20), **weaved**: the two fields come out as one frame and deinterlacing is up to
  the player. In mpv you see comb lines on moving edges unless you start it with `--deinterlace=yes`, which deinterlaces
  in software (checked by eye on 6.0; about 1.1–1.5 cores for 1080i on the 5B, decode still on the video engine). On
  6.5, discs opened as folders get the deinterlacer switched on by the Cinemosk script; other interlaced files still need the
  option.
  Firefox should decode it on the video engine and show it weaved, as its software decode did (not measured);
  Chromium and Chrome decode interlaced H.264 in software, as before.

Conformance streams decoded bit-exact on the hardware, 3.5.0 → 4.0.0: H.264 74 → 111 of 135, the High-profile 4:2:0
streams 6 → 48 of 48 (the suite's 4:2:2 streams are decoded by ffmpeg in software with any driver), HEVC 17 → 141 of 147.
Still failing conformance in 6.0: H.264 streams that use an uncommon frame-numbering mode (picture order count type 1;
nine test streams, five of them interlaced), long-term references with reordering (eight test streams), one interlaced
stream not yet investigated, and features of the Baseline and Extended profiles that real files rarely use (FMO, ASO, SP
slices; no hardware path); two HEVC picture sizes the hardware refuses, and four HEVC test streams that ffmpeg's own
software decoder also gets wrong. The driver's KNOWN-ISSUES (KI-5, KI-17, KI-20, KI-21, KI-22) has the lists and the test
runs.

If a film shows blocking, wrong colours or stops in mpv, try it with hardware decoding off (`mpv --hwdec=no`); if that
plays correctly, it is one of the remaining cases. Browsers have no such switch; play the file in mpv that way instead.

---

### VID-9: AV1 at 4K60 10-bit drops most frames in mpv

**Status:** open on the Orange Pi 5B's GNOME images (6.0) and on the 5 Plus up to 8.5; worked around by the mpv script
in [VID-6](#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom) on the 5 Plus from 9.0 and on the 5B from its 9.0
image (2026-12-25, the 5B's 9.0 test image: none of about 3,600 frames of a 10-bit HDR10 AV1 4K60 clip dropped) · measured 2026-10-24 on the 6.0 test
image (Orange Pi 5B, Mali driver, mpv `+pd2` binaries = `+pd3`'s, MPP `+pd35`, rockchip-vaapi 3.5.0), 2026-12-09 on
8.0 (Orange Pi 5 Plus, Mesa's Panfrost driver, mpv `0.42.0-1~pd4`, MPP `+pd36`, rockchip-vaapi 5.0.0), 2026-12-10 with
8.5's mpv and 2026-12-21 with the script · **Severity:** performance · **Affects:** 10-bit AV1 at 4K and 50-60 fps in
mpv: on the 5B's GNOME images, on the 5 Plus up to 8.5, and on 9.0 (either board) with mpv's default renderer when it draws the video
(VID-6's Affects line lists when); on 7.5 a user measured about the same as on 8.0; other releases were not measured.

**On 6.0 (Orange Pi 5B, Mali driver):** a 20 s 4K60 10-bit AV1 test clip (SVT-AV1, with film grain, tagged HDR10)
played full screen on the 4K@120 output: in the 10 s after warm-up mpv dropped 408-476 of about 600 frames, with
either of its renderers (`gpu`, `gpu-next`). Retagged as SDR, and played without the grain, it dropped as many. The
decoder dropped nothing and decoded about 60 frames a second, and on that image same-size HEVC and VP9 clips dropped
only a handful (VID-6), so most of the cost came after the decoder; one suspect was the driver's conversion of 10-bit
AV1 output.

**On 8.0 (Orange Pi 5 Plus, Panfrost, 2026-12-09)** we measured a 4K60 HDR10 YouTube video that a user reported, in
its AV1 and its VP9 version, from downloaded copies without sound: 20 s per run (about 1,200 frames), in a window on
the 4K@120 output, with the image's settings. The AV1 version dropped 912 frames with mpv's default renderer
`gpu-next` and 215 with `--vo=dmabuf-wayland`, where the desktop draws the video. The VP9 version dropped 529-534 with
`gpu-next` (VID-6) and 3-5, all at the start, with `--vo=dmabuf-wayland`. Decoding alone, with no picture shown, ran
at 67-72 frames a second for the AV1 version and about 150 for the VP9 version: at 60 frames a second the AV1 decoder
has little to spare, the VP9 decoder plenty. In earlier runs without the image's mpv settings for KDE (they load only
in the desktop session), less HDR work in `gpu-next` (no peak detection, clipped tone mapping, no dithering) and the
older `gpu` renderer dropped as many frames of the AV1 version as the default renderer did. This video has no film
grain, so grain is not the cause here. An 8-bit AV1 4K60 video (3840x1600) dropped 21 frames with `gpu-next`, 16 of
them in the first 5 s (counted, not watched; heavier 8-bit AV1 4K60 scenes drop far more: VID-6). Browsers were not
measured with 10-bit AV1 at 4K60.

**On 8.5,** mpv (`~pd6`) has upstream pull request 18767: it holds back four hardware-decoded frames before the video
output. On the 5 Plus, 30 s of a 10-bit AV1 4K60 test clip (about 1,800 frames) with the default renderer dropped
793 and 807 frames, against 1,388 and 1,391 with 8.0's mpv, and played at full speed instead of 0.87 times full speed (2026-12-10,
with the test build `~pd5`, which has the same change; the user's video above was not measured again). That is still
close to half the frames.

**On 9.0 (Orange Pi 5 Plus, KDE edition)** mpv plays 4K and HDR video above 30 fps through the desktop by itself (the
script in [VID-6](#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom), which has what it costs; KDE's HDR setting is off
on the image, so HDR video is shown as SDR). The AV1 version of
the user's video above dropped 7-9 of about 1,200 frames with the script and 524-604 with `gpu-next` (2026-12-21, 20 s
runs, the 8.5-based test image with driver 6.0.0, whose 10-bit pictures through that output were fixed later: 9.0 has
7.5.0). A 10-bit AV1 4K60 file that is not HDR is taken by the script too, being 4K; that case was not measured.

**YouTube in mpv on 9.0:** yt-dlp is in the image (the nightly build, in `/usr/local/bin`; Pro Updates offers each new
nightly when its window opens), and YouTube also needs Deno, which Pro Updates offers to install the first time its
window opens. Open a link with `mpv 'URL'` (the link in place of `URL`), or with *Play link with mpv* in Chrome or
Chromium. The script's test with a YouTube link asked for streams of up to 2160 lines, the height of a 4K screen; mpv
then played the video's 4K60 HDR10 AV1 stream and dropped 9 of about 1,200 frames in a 20 s run, all at the start
(2026-12-21, the 8.5-based test image, driver 6.0.0; counted, not watched):

```bash
mpv --ytdl-format='bestvideo[height<=?2160]+bestaudio/best' 'URL'
```

To make that the choice of every mpv window, *Play with mpv*'s included, put the line
`ytdl-format=bestvideo[height<=?2160]+bestaudio/best` in `~/.config/mpv/mpv.conf` (not tried that way).

**On 8.0** a 10-bit AV1 file on disk has no way round this: `--vo=dmabuf-wayland` drops fewer frames than the
default renderer, but still about one in six (8.0's mpv). **On 8.5** the way round is driver 7.5.0 with 9.0's mpv
script added by hand ([Fixed in 9.0](#fixed-in-90)); 8.5 has 9.0's mpv, but that was not tried on an 8.5 board.

For a 10-bit 4K60 YouTube video on 8.0 and 8.5, the advice was to ask mpv for the VP9 version and let the desktop
draw it, with the command below. That advice is superseded: 10-bit video through `--vo=dmabuf-wayland` flickered
where the picture moved with drivers 6.0.0 and 7.0.0 (watched), and 8.0's and 8.5's drivers make the same copy (read
in their source; VID-6, What we got wrong); and YouTube in mpv needs a current
yt-dlp and Deno, which those images lack (Ubuntu's yt-dlp, 2026.03.17, can be too old for YouTube, and Ubuntu's
archive has no Deno; getting both onto an 8.0 or 8.5 board was not tried). 9.0 has the yt-dlp nightly, and its Pro
Updates offers Deno (above). Kept for reference:
with the video's link in place of `URL`, the command picks the 4K60 HDR10 VP9 stream of the video above (format 337),
and for a video with no VP9 stream up to 2160 lines its best stream up to 2160 lines, usually AV1.

```bash
mpv --vo=dmabuf-wayland --ytdl-format="bv*[vcodec~='^vp0?9'][height<=2160][protocol=https]+ba/bv*[height<=2160]+ba/b" 'URL'
```

The stream choice was checked with yt-dlp, and with the image's mpv, on a PC; a downloaded copy of the VP9 stream
played this way on the Orange Pi 5 Plus with 8.0. Streaming it on the board, a desktop with HDR turned on and the
Orange Pi 5B images (GNOME, Mali driver) were not tried, and we counted frames without checking the picture by eye.

---

### VID-10: Chrome and Chromium flicker in the lower picture in demanding 4K60 AV1 scenes (7.5)

**Status:** fixed in 8.0 (rockchip-vaapi 5.0.0, with the kernel's `vgem` module loaded at boot); open on 7.5 · found
and measured 2026-12-02 on the 7.5 release image (Chrome 158, rockchip-vaapi 4.5.0) · **Severity:** visible flicker ·
**Affects:** 7.5: Chrome and Chromium (Chromium seen by eye only) playing 4K60 AV1 (YouTube) in its most demanding
scenes. In every case we saw, YouTube had started the video in VP9 or
H.264 and then switched to AV1; at such a switch the browser hands the driver its own picture buffers. Whether it also
happens without a switch was not checked. With 7.0's driver the picture froze at that switch instead (fixed in 7.5).
Firefox is not affected.

In the hardest scenes of a demanding 4K60 AV1 video the picture flickers, mostly in its lower part: for one screen
update it shows an earlier picture, usually from less than half a second before, while the rest already shows the new
one. When the decoder falls behind, the browser shows each picture as soon as it has it, and the driver copies the
picture into the browser's buffer from the top down; the browser can show that buffer before the copy has finished.
A recording of what the screen showed at every update (read from the display's own buffers) caught 152 such updates in
about 30 seconds of the test video's hardest scenes and 30 in another heavy scene, and none in its calm scenes. The
recording adds load and may raise the count; by eye the flicker is plainly visible without it. Firefox, which waits
for each picture, showed none in the same scenes. It is the same timing problem as the rare stale frame noted under
VID-5 (the driver's KI-16); with the browser's own buffers, which the driver copies each picture into, it shows up as
this flicker in demanding scenes.

A driver setting that makes the browser wait for every picture (`RKVA_PACE_START=all` in the browser's environment)
removed the flicker by eye in our test, but costs frames in exactly those scenes: on the test video 12–25 % of the
frames dropped where the default dropped 0–1 %; in its hardest scene, which drops 21 % even by default, 39 %; and in one
of our two runs YouTube stalled to buffer. That is why it is not the default. Firefox plays these videos without the
flicker; a lower YouTube quality is lighter for the decoder but was not measured.

**Fixed in 8.0.** Video driver rockchip-vaapi 5.0.0 Number Nine "Imagine 128" puts a write fence on the browser's
buffer before the picture goes to the decoder and signals it once the copy has landed, so the GPU, the compositor and
the display controller wait for the finished picture while the decoder goes on. The fence comes from the kernel's
`vgem` module: the 8.0 kernel builds it and the image loads it at every boot (`/etc/modules-load.d/vgem.conf`); 7.5's
kernel has none. AV1 only; the other codecs keep 4.5.0's path. Measured on an Orange Pi 5 Plus with an 8.0 build that
has the release image's video stack (Chrome 158, Mesa 26.2.4, MPP `+pd36`, a six-minute stretch of the test video's
hardest scenes at 3840×2160 and 120 Hz, a recorder reading every composited screen update): 134 flashes of an older
picture with the fence switched off, 0, 2 and 0 with it on in three runs, 0.9–1.0 % of the frames dropped. On the 8.0
release image Chrome 159 played YouTube's 4K60 AV1 (2026-12-09; its dropped-frame count stopped at 64, from the
start). Chromium takes the same path in the driver but was not measured. Details: the driver's
[KI-16](https://github.com/defcom5-rockchip/rockchip-vaapi/blob/v5.0.0/KNOWN-ISSUES.md#ki-16-av1-in-chromechromium--a-band-of-an-old-frame-in-demanding-scenes-composited-before-the-picture-had-landed--fixed-in-v500).
**On a 7.5 board:** the driver's
[v5.0.0 release](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.0.0) has the 5.0.0 package and a
`vgem` module for 7.5's kernel;
[issue #2](https://github.com/defcom5-rockchip/rockchip-vaapi/issues/2#issuecomment-7494384568) has the steps.

---

### VID-11: Firefox drops frames in the heaviest 4K60 AV1 scenes (8.0)

**Status:** open · measured 2026-12-09 on the 8.0 release image (Firefox 162, Mesa 26.2.4, rockchip-vaapi 5.0.0, MPP
`+pd36`), and on an Orange Pi 5B on 2026-12-25 (the 5B's 9.0 test image and a GNOME test build, driver 7.5.0; last
paragraph: heavy scenes drop about 70 % there, and a 10-bit 4K60 AV1 picture froze); not measured again on the 5
Plus's 8.5 or 9.0 image (with driver 5.5.0 a shorter 4K60 AV1 run dropped about as many
frames as with 5.0.0: the driver's [5.5.0 notes](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.5.0)) ·
**Severity:** performance · **Affects:** Firefox playing 4K60 AV1; earlier releases were not measured on
the same video. Chrome is not affected (Chromium was not measured).

The test: five minutes of the six-minute stretch of hard scenes that VID-10 was measured on (a local copy of YouTube's
4K60 AV1 stream), in a fresh Firefox profile, full screen on the 4K@120 output. Firefox dropped 103 frames in the
first 50 seconds (51 in the first 10), 4 from 80 to 100 s and none from 100 to 160 s or from 210 to 240 s, and dropped
them in bursts in the three heaviest stretches: 20.6 % over the five minutes, and in the heaviest 50 seconds playback
fell behind. The video engine did the decoding (one decoder interrupt per frame). Decoding the same stretches flat
out, the decoder manages 85–87 pictures a second in the lighter parts and 70–77 in the heavy ones; Chrome drops far
fewer there (0.9–1.0 % over the whole stretch, most of them in its heaviest 13 seconds), Firefox falls behind. Firefox
161 on 7.0, on YouTube, dropped about 2 % all the way through; on this test the lighter minutes after the first 100
seconds dropped nothing. VP9 4K60 in Firefox dropped 1.2 % over three minutes, nearly all in the first two minutes;
HEVC Main 10 4K30 dropped 1.1 %. Meanwhile Chrome plays the heaviest 4K60 AV1 videos better (on 8.0 only until
Chrome 160: VID-12, fixed in 8.5).

**On an Orange Pi 5B, 2026-12-25** (Firefox 162.0.2, driver 7.5.0; hls.js 1.7.5 in a kiosk window with a fresh profile
for each run, local HLS copies of 4K60 clips, 60 s measured after 20 s; the counts are the page's own). A heavy 8-bit
AV1 stretch dropped 69 % of its frames on the 5B's 9.0 test image (KDE, the screen at 120 Hz; 71 % at 60 Hz) and 72 and
73 % in two rounds on a GNOME test build of the same recipe (Arm's Mali driver). A 10-bit HDR10 AV1 clip dropped
99.7 % on both: on the GNOME build Firefox's own counters showed 54 pictures presented while its decoder went on to
4,295, a frozen picture; the KDE runs gave the same 99.7 % (their presented count was not read). Every run decoded on
the video engine. These are one-minute runs of hard scenes, so their percentages do not compare with the five-minute
test's 20.6 %. Other codecs in the same runs: 10-bit HDR10 VP9 4K60 dropped 58 and 57 % on the GNOME build and 4.9 %
on the KDE image (2.2 % at 60 Hz); 10-bit HDR10 HEVC 4K60 2.7 and 5.0 % against 2.6 % (1.8 %); 8-bit H.264 4K60 2.0
and 2.7 % against 1.9 %. Chrome and Chromium on the same clips: [VID-13](#vid-13-chrome-and-chromium-drop-frames-of-10-bit-hdr-4k60-video-on-the-kde-image-90-measured-on-the-orange-pi-5b).

---

### VID-12: Chrome and Chromium 160 will decode video in software with driver 5.0.0 (8.0)

**Status:** fixed in 8.5 (video driver 5.5.0); open on 8.0 and earlier from Chrome 160, due on the stable channel
2027-01-05 (one-time fix under [Fixed in 8.5](#fixed-in-85)) · **Severity:** hardware video lost in those
browsers · **Affects:** Chrome and Chromium 160 and later with rockchip-vaapi 5.0.0 or earlier, so every Plaid Pi
image before 8.5 until its driver is updated (Chrome updates itself from Google's repository, Chromium from the xtradeb PPA).

From version 160 Chrome and Chromium clear each new picture buffer with a VA-API video-processing call (Chromium
commit d9e60b9bd889, "Clear newly allocated decode VASurfaces via VPP"). Driver 5.0.0 and earlier do not support
that call, so it fails and the browser decodes in software, on the CPU. Firefox and mpv are not affected.
Driver 5.5.0 (released 2026-12-16, in the 8.5 image) answers the call, for Chrome and Chromium only. On an Orange Pi 5
Plus with a test image (8.0 with 8.5's kernel and mpv) and the 5.5.0 code, Chrome Beta 160 decoded 4K60 VP9 and AV1
in hardware and dropped 3 to 11 of about 7,500 frames in two minutes (2026-12-16; 11 in one AV1 run with the 8.5
image's own driver binary; the driver's
[5.5.0 notes](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.5.0) list what was and was not
tested). Chromium 160 takes the same path but has not been tried.

---

### VID-13: Chrome and Chromium drop frames of 10-bit HDR 4K60 video on the KDE image (9.0, measured on the Orange Pi 5B)

**Status:** open · measured 2026-12-25 on an Orange Pi 5B with the 5B's 9.0 test image (Chromium 156, Chrome 159,
video driver 7.5.0, Mesa 26.2.4 on the Panthor driver, KWin 6.6.7); the Orange Pi 5 Plus's 9.0 has the same desktop,
GPU drivers and video driver and was not measured with this test · **Severity:** performance · **Affects:** 10-bit
HDR video at 4K and 60 fps in Chrome and Chromium on the 5B's 9.0 image; 8-bit 4K60 video came out about the same as
on GNOME, and a 24 fps HDR film dropped nothing

The test: hls.js 1.7.5 playing local HLS copies of 4K clips in a kiosk window, full screen, with a fresh profile for
each run; 60 s measured after 20 s to settle; the dropped frames are the page's own count
(`getVideoPlaybackQuality()`). The same board, screen, video driver and browser versions ran two test builds of the
9.0 recipe: a GNOME one (Arm's Mali driver, the screen at 4K 60 Hz, two rounds) and the KDE test image (4K 120 Hz,
KDE's own pick, one round, and one round at 60 Hz of the clips that differed). Frames dropped, in %:

| Clip | Chromium, GNOME | Chromium, KDE 120 Hz | Chromium, KDE 60 Hz | Chrome, GNOME | Chrome, KDE 120 Hz | Chrome, KDE 60 Hz |
|---|---|---|---|---|---|---|
| 10-bit HDR10 HEVC 4K60 | 0.9, 0.3 | 6.6 | 5.1 | 0.8, 0.4 | 7.2 | 5.4 |
| 10-bit HDR10 VP9 4K60 | 0.8, 0.3 | 15.0 | 12.6 | 0.9, 0.4 | 15.4 | 13.1 |
| 10-bit HDR10 AV1 4K60 | 0.9, 7.0 | 18.6 | 14.6 | 1.1, 6.2 | 18.1 | 14.9 |
| 8-bit AV1 4K60, a heavy stretch | 2.0, 2.9 | 3.7 | 2.6 | 2.3, 2.6 | 4.3 | 2.9 |
| 8-bit H.264 4K60 | 7.7, 0.3 | 0 | not run | 0.5, 0.6 | 0 | not run |
| 10-bit HDR10 AV1 film, 3840×1600 at 24 fps | 0, 0 | 0 | not run | 0.2, 0 | 0 | not run |

Every run decoded on the video engine. In the 10-bit runs the GPU sat near its top clock on both builds (about 973
of 1,000 MHz on average on KDE, 976 to 1,000 on the GNOME build), so the clock alone does not explain the drops; the
cause was not taken apart. The 120 Hz screen explains only a little of it. The maintainer watched the KDE runs, the
GNOME runs ran unattended; the counts are the browsers'.

**Workaround:** mpv plays such video without the drops: *Play link with mpv* on a link to it, or `mpv` with the
stream's address (how the test ran). On the same test image mpv, as the image ships it, dropped none of about 3,600
frames of each 10-bit clip
([VID-6](#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom)). The maintainer tried *Play with mpv* from Chrome on
one video on that image (2026-12-25); a page with an hls.js player was not tried.

---

### DSP-2: HDR looks pale — on the monitor we have, it is the monitor

**Status:** monitor-side · **Severity:** cosmetic

GNOME's HDR switch produces a correct HDR10 signal (EOTF ST 2084, BT.2020, static metadata — read back
from the driver), but the maintainer's 32-inch 300-nit "HDR ready" monitor (EDID name "XHS XR32UMH")
never switches into HDR and the picture goes pale. GNOME 50.4/50.5's HDR-metadata fix was backported
onto Ubuntu's mutter and tested: the metadata is now complete, the monitor still does not enter HDR.
Leave HDR off. A report from a monitor that is known to enter HDR from another source would settle it.

---

### USB-1: Bus-powered optical and hard drives need the combo USB port or a powered hub

**Status:** hardware · **Severity:** informational

Measured with a bus-powered USB Blu-ray writer: the USB-C port and the top USB 3.0 port could not power
it; the lower "USB 2.0 / shared with Type-C" port can — and that port is USB 2.0 only. From the
schematic: the combo port's 5 V comes straight from the board rail with no limiter; the stacked
USB 3.0 + USB 2.0 pair shares one 1 A limit; USB-C gets about 1.45 A. Not fixable in software. For
full speed and for burning, use a powered USB 3 hub.

---

### DSP-1: Two display outputs; a passive HDMI-to-DisplayPort adapter cannot work

**Status:** hardware, not a bug · **Severity:** informational · **Affects:** DisplayPort-only monitors

The Orange Pi 5B has exactly two display outputs: the **HDMI 2.1 port** and **DisplayPort over
the USB-C port** (DP alt mode). There is no eDP: the chip's eDP lanes share the HDMI pins and go
to the HDMI connector (schematic page 8, "HDMI TX/eDP1.3 MUX Port0").

- **HDMI port → DisplayPort monitor: a passive adapter cannot work**, on this or any computer.
  HDMI cannot speak DisplayPort. You need an **active HDMI-to-DisplayPort converter** (usually
  USB-powered). 4K@120 through such a converter is not something we have verified.
- **USB-C → DisplayPort cable** is the native DP path. **USB-C → HDMI** adapters are active
  converters and ride the same path. On the RK3588 that path is **DP 1.4**: 4K@60 RGB, or
  4K@120 only at 4:2:0. 4K@120 RGB is the HDMI port's job.
- **We have not yet tested video over USB-C** on Plaid Pi. The driver is enabled and probes
  the port on hotplug. Reports with cable or adapter model welcome.

---

### BOOT-3: On 4.0 the first boot logs you in without asking; every boot after that shows a login screen

**Status:** 4.0: by design (Armbian's setup wizard); 5.0: the wizard's autologin is switched off at build time ·
**Severity:** cosmetic

Armbian's first-login wizard enables GDM autologin for the user it creates. On 4.0 a Plaid Pi service turns it
off at the next boot; verified on the 4.0 release image on 2026-10-03: the wizard boot auto-logs-in, the second boot
asks for the password. If you need the login screen before ever rebooting on 4.0, reboot once. 5.0 edits the
wizard so it never switches autologin on, and the login screen (with the Plaid Pi logo) is what you get after the
wizard; the service stays as a safety net.

---

### APP-1: What is not in the image, and why

**Status:** decisions · **Severity:** informational

- **VLC** is out: on this image VLC 3's video path is software-only (it runs under XWayland without the GPU),
  so it only duplicated mpv, badly. mpv is the video player, Rhythmbox the music player.
- **PeaZip** is not shipped. Archive Manager (file-roller) is in.
- **VS Code** is not offered: Microsoft's build has telemetry on by default. VSCodium is the
  first-click alternative.
- **Firefox, LibreOffice, GIMP, Inkscape, Thunderbird, VSCodium and Google Chrome** install on first
  click from their own repositories and need the network for that. All seven ran on the 5.0 release image on
  hardware (the first-boot check passed 133 of 133 afterwards); six were timed on 4.0 (45 s to 5 min on the
  test card), the Firefox installer was not timed. LibreOffice comes without Base (it drags in Java);
  `sudo apt install libreoffice-base` adds it.
- **libdvdcss** and AACS keys are not shipped. From 6.5, Cinemosk offers to build libdvdcss on the computer the first time a
  disc in a drive is played, and its "Disc support" section has the same install (Ubuntu's libdvd-pkg downloads the source
  and compiles it). On the 5 Plus it took 1 min 50 s from the "Disc support" button and 51 s from the first-time offer
  (one run each; it includes downloads, so it varies), and a bought DVD then played from its menu. On 6.0, or from a
  terminal:
  `sudo apt install libdvd-pkg && sudo dpkg-reconfigure libdvd-pkg`. Bought Blu-rays (AACS) cannot be played.

---

### NET-1: Films played straight from a NAS share (smb://) can skip, with the sound cutting out

**Status:** worked around in 5.5 (Network Drive) · **Severity:** moderate for NAS film libraries

Opening a film from a share in Files (`smb://…`) gives programs a GVfs path (`/run/user/…/gvfs/…`). GVfs reads such
files one small request at a time, as the program asks, with no read-ahead. If the NAS stops answering for several
seconds or more — a disk spinning up, another job on the NAS — Firefox has about two seconds of sound and half a second of
picture in hand, so the picture skips and the sound drops out together; Chrome holds about 12–14 seconds (10 seconds
of file read ahead plus about 2 seconds of unpacked video). It happens most in action scenes, where the film's
bitrate is highest. mpv is far less affected: it keeps minutes of a typical film in memory (on 5.0, about 30 seconds
of a 40 Mbit/s remux).

Seen on an Orange Pi 5B with a 4K24 AV1 film from a Synology NAS: on the GVfs path, two skips with the sound cutting
out in about 30 minutes in Firefox; a monitor later logged an 8-second NAS pause that Firefox rode out (probably the
page cache). From the same share as a network drive (kernel CIFS mount, 32 MiB read-ahead), 10 minutes of playback
with no decoder stall, the film arriving in bursts of about 35 MB every 26–70 seconds; the whole two-hour film then
played through with no decoder stall (2026-10-21).

**Fix in 5.5:** open **Network Drive** from Utilities, or in Files right-click the share (or an empty spot inside it)
and choose **Add as Network Drive…**. It mounts the share under `/mnt/<name>`, gives it its own entry in the Files
sidebar, connects when something opens it and disconnects after 15 idle minutes. Open films from that entry, not from
the Network page. From 5.5, Chromium and Chrome also start with a 60-second media buffer setting (per Chromium's
source up to 50 MiB, about 50 seconds of a typical 8–9 Mbit/s film; not yet measured). **On 5.0:** play NAS films in mpv, or mount the share by hand with `mount -t cifs`, the `cache=loose`
and `rasize=33554432` options (with the default `cache=strict` the read-ahead can silently do nothing) and a
root-only `credentials=` file (never a password typed into the mount command).

---

### APP-2: mpv cannot open smb:// links

**Status:** upstream · **Severity:** minor

mpv has no SMB support of its own (no smb:// stream in mpv 0.41). Opening the same file from Files works: Files hands
mpv a local gvfs path.

---

### APP-3: Cinemosk's "Open a film" plays a copied DVD folder without its menu (8.5)

**Status:** open (not fixed in 9.0); first listed in 8.5 · **Severity:** minor · **Affects:** Cinemosk
on the KDE images, choosing a copied DVD folder (the folder that holds `VIDEO_TS`) with **Open a film**

The file dialog of the KDE desktop hands Cinemosk the folder itself, and mpv plays a folder as a list of its files: the
film starts, without the disc's menu (seen 2026-12-16 on the 8.5 image). Use Cinemosk's other button, **Play a DVD or
Blu-ray folder**, for a copied disc: it finds the disc in the folder and plays it as a disc. On 2026-12-16, on a test
image (8.0 with 8.5's kernel and mpv) with the same disc player, a copied folder played full screen that way and a disc
in a USB drive played with its menu (by eye); the menu of a copied folder was not checked that day.

---

### DSP-3: GNOME picks 125% scale on a 32-inch 4K monitor; at 120 Hz that costs video frames

**Status:** GNOME default kept · **Severity:** performance at 4K@120 only

GNOME's own maths (138 dpi against a 110 dpi target) chooses 125%. At 4K@120, fractional scaling
made mpv drop about 211 frames in 19 s against 1 at 100%. The How-To on the desktop shows the
alternative: Scale 100% plus Settings ▸ Accessibility ▸ Seeing ▸ Text Size.

---

### PWR-2: Screensaver and lock notes

**Status:** open, low · **Severity:** cosmetic

- GNOME's own screen blank is locked off (Settings ▸ Power shows a Screensaver group instead). A
  blank at 4K@120 hard-hung the board before kernel patch 0010; the fix is in, the fence stays.
- Locking — Super+L, or when the screensaver ends with "Ask for Password Afterwards" on — turns the
  monitor off for a few seconds and relights it on the next input. That is stock GNOME, and since 0010
  it is safe at 120 Hz (this exact path used to hang the board; re-tested 2026-09-25).
- The screensaver's mpv has crashed after many hours of looping, with a kernel "GPU activity takes
  longer than time interval" message alongside. The service restarts it (at most 3 times per 10 min).
  Cause not found.
- KDE image (Plaid Pi Plus 6.5): KDE's own screen-off is on. After a while without input the monitor
  goes dark, and moving the mouse brings the picture back. Tested once at 4K@120 on the 5 Plus
  (2026-11-16, screen off for 87 s): the picture was back in about 5 seconds by eye; the HDMI link
  itself was up again in 0.33 s.
- KDE image: on our monitor (the only one tried), with other devices plugged into it, the screen lit
  up again by itself about 3 seconds after it went dark, twice. The monitor dropped its connection to
  the board a second or two after the picture stopped, and KDE switched the returning monitor back on.
  With the board as the only device on the monitor, the screen stayed dark until the mouse moved
  (tried once).

---

### AUD-1: Analog jack: 192 kHz is resampled to 96 kHz; headset microphone untested

**Status:** hardware ceiling / untested · **Severity:** informational

The ES8388 codec tops out at 96 kHz; 44.1, 48 and 96 kHz follow the file, 192 is resampled. The
jack's headset-microphone input has not been tested (needs a 4-pole headset).

---

### AUD-2: Short chirps in browser audio while the machine is busy

**Status:** cause found and verified 2026-10-07 · **Severity:** annoyance · **Affects:** Chrome/Chromium audio under heavy CPU load

A couple of brief chirps during a YouTube video while a build or a large install was running. The file was clean; the
chirps are buffer underruns. Cause: on this image the real-time permission for audio never reaches the desktop session.
The limits file grants it to a group the user is not in, and on a systemd-managed GNOME session that route does nothing
anyway — the shell, PipeWire and every launched app inherit their limits from the user's `systemd --user`, whose
real-time limit is zero. PipeWire survives on a fallback priority through rtkit; Chrome's audio thread runs as an
ordinary thread and gets starved. Firefox asks rtkit itself and was never affected.

Fixed in 5.0 with one drop-in, which also works on a 4.0 install (takes effect after a reboot):

```
sudo mkdir -p /etc/systemd/system/user@.service.d
printf '[Service]\nLimitRTPRIO=95\nLimitMEMLOCK=infinity\nLimitNICE=-15\n' | sudo tee /etc/systemd/system/user@.service.d/pidesktop-realtime.conf
sudo systemctl daemon-reload
```

After it, PipeWire runs at its configured FIFO 88 and Chrome's audio thread at RR 8, measured on the development board.

---

### AUD-3: Pure Audio — what to know (7.0)

**Status:** as designed, or understood · **Severity:** informational · **Affects:** Pure Audio on the 5 Plus (from
7.0), and on the 5B from its 9.0 image, where it first ran on 2026-12-25 ([HW-3](#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested))

- **What BIT-PERFECT covers.** The badge is green when nothing on the board changes the samples: the player's settings,
  the format and rate the DAC was opened with, and the DAC's own volume and mute. It cannot see the USB link, the adapter,
  the cable or what the DAC does with the signal. The bit-for-bit test was made on the board, through a loopback device.
- **The DAC must take the file's rate.** Only then is the output unchanged. For a rate the DAC does not take, the
  player resamples to one it does, and the page says so (an amber badge). The USB-to-optical adapter tested here takes 44.1, 48, 96 and
  192 kHz, not 88.2 or 176.4.
- **Short bursts of missed USB intervals** (10 to 12 at a time) show in the kernel log at track skips, album loads and
  once at a track change. Nothing was heard at those moments, and the seven track changes inside the 24/192 albums were
  clean. 7.0's kernel patches 0030–0037 bring the driver's recovery after such a miss in line with mainline (by reading
  the code); the bursts look the same before and after, and no difference has been measured.
- **No password on the phone page.** Anyone on your network can play, stop, download the music, restart or shut the
  board down while Pure Audio is on, and from 8.0 save, rename and delete playlists. Use it on a network you trust
  (SECURITY.md).
- **Select all picks the tracks listed in the open folder only** (an album's Disc or Side folders are listed with it).
  At a share's top level, which holds album folders, it selects nothing, and Play folder (and, from 8.0, Add folder)
  add nothing either: open an album, Select all or Add folder there, go back and open the next. Playlists are saved
  with the tracks' places in the music folder, so a playlist made in Pure Audio finds its tracks in the desktop's
  player only if its music folder holds the music at the same paths. Tapping a track, ▶ Play folder and ▶ Play now
  replace the queue (if it was saved or changed, Undo brings it back for ten seconds); save it first if you want to
  keep it.
- **The guide in the 8.0 image was written for 7.0.** "Pure Audio Guide.pdf" in the Documents folder has no playlists
  section and calls ▶ Play now "Play selected"; the page's ☰ and ⋮ menus hold the playlist actions. The newer guide,
  written for 8.0 and with a playlists section, is attached to the 8.0 release as `Pure-Audio-Guide-8.0.pdf`
  ([download](https://github.com/defcom5-rockchip/pi-desktop/releases/download/v8.0.0/Pure-Audio-Guide-8.0.pdf)).
  The 8.5 image has that guide with one more troubleshooting row (AUD-4); it is attached to the 8.5 release as
  `Pure-Audio-Guide-8.5.pdf`
  ([download](https://github.com/defcom5-rockchip/pi-desktop/releases/download/v8.5.0/Pure-Audio-Guide-8.5.pdf)).
  The 9.0 image has the same guide, byte for byte.
- **192 kHz over an optical cable.** Not every optical cable carries 192 kHz cleanly: a WiiM Ultra's optical input was
  silent or dropped out at 24/192 with the cable at hand, and played when the plug was held in place. The page still
  shows BIT-PERFECT then; the loss is in the cable.
- **Moving the DAC to another USB port:** switch Pure Audio off and on afterwards, so the DAC's interrupt is pinned again.
  Unplugging it from the USB-C port removes that port's USB controller until it is plugged back.
- **Tested with:** NFSv3 shares from a Synology, one USB-to-optical adapter (Realtek 0bda:4e27) and one board with 16 GB
  of memory. The guide's notes on 4 and 8 GB boards are arithmetic.
- **To start the board after Shut down, switch its power off and on.** The 5 Plus's power button turns it off but does
  not wake it.
- **An Emotiva XMC-1's own USB input** came up at USB full speed (16-bit, 44.1/48 kHz only) on every USB port of the 5 Plus
  with the cable at hand, also after a power cycle; the XMC-1's USB input needs a high-speed (UAC2) link for 24/192. That
  points at the cable or the XMC-1, not the board. The optical route (above) plays 24/192.

---

### AUD-4: Pure Audio stopped once with the USB adapter on the USB-C port (8.5)

**Status:** seen once (2026-12-16, on the test image: 8.0 with 8.5's kernel and mpv), cause unknown · **Severity:** minor (the
music stops until the adapter is plugged in again) · **Affects:** Pure Audio with a USB DAC or adapter on the Orange
Pi 5 Plus's USB-C port; a USB-A port has not been tried with the same adapter yet

During a listening session the sound stopped, and Pause then Play did not start it again. The adapter (the Realtek
USB-to-optical one under AUD-3) had stopped on that port: the audio position stood still, the USB-C port's USB
controller raised no more interrupts, and the kernel logged nothing. Unplugging the adapter for five seconds and
plugging it back in started the music again. The kernel has 7.0's USB-audio recovery patches (0030–0037, AUD-3); they
did not prevent it.

**If it happens:** unplug the adapter, wait five seconds and plug it back in. The Pure Audio guide of 8.5 and 9.0 has
this step in its troubleshooting table.

---

### AUD-5: After Pure Audio, CPU cores 6 and 7 lose their speed tuning until a restart (7.0 to 9.0 on the 5 Plus)

**Status:** open on Plaid Pi Plus 7.0 to 9.0 ([issue #11](https://github.com/defcom5-rockchip/pi-desktop/issues/11)); fixed in the 5B's 9.0 image; the 5 Plus gets
the fix with its next release · found 2026-12-25 on an Orange Pi 5B test image · **Severity:** performance, until the
next restart · **Affects:** the Orange Pi 5 Plus images 7.0 to 9.0, once Pure Audio has been used since the last
restart (the 5B's images up to 6.0 have no Pure Audio)

While Pure Audio plays, it sets CPU cores 6 and 7 (`PA_CPU=7` in `/etc/default/pure-audio`) to the "performance"
governor, which keeps them at full speed. Back on the desktop it sets them to "ondemand" again, which changes their
speed with the load. Linux starts "ondemand" again with its own default settings, so the tuning Armbian applies at
boot is gone from cores 6 and 7 until a restart:

| Setting on cores 6-7 | Armbian's tuning | After leaving Pure Audio |
|---|---|---|
| `io_is_busy` | 1 | 0 |
| `up_threshold` | 25 | 95 |
| `sampling_down_factor` | 10 | 1 |
| `sampling_rate` | 200000 | 10000 |

With Armbian's tuning a core goes to full speed at 25 % load and stays there for about 2 seconds; with the defaults it
waits for 95 % load and drops back sooner. Cores 6 and 7 are two of the four fast cores, so video on the desktop may
drop more frames; how many was not measured. Pure Audio's own playback is not affected: while it plays, the two cores
run at full speed. The values were read on an Orange Pi 5B test image after its first Pure Audio session; the 5 Plus
images have the same script (read in the recipe, not read off a 5 Plus).

**Check:** `cat /sys/devices/system/cpu/cpufreq/policy6/ondemand/up_threshold` prints 25 when all is well and 95 when
the board is affected.

**Workaround:** after using Pure Audio, restart the board with Restart on the Pure Audio phone page. It comes back to
the desktop with the tuning in place, also on a board that is set to start in Pure Audio (read in Pure Audio's code,
not tried).

**The fix:** Pure Audio saves the governor's own settings before it changes the governor and writes them back when you
leave. Checked on an Orange Pi 5B with the 5B's 9.0 release image (2026-12-25): after a Pure Audio session at
24-bit/192 kHz, cores 6 and 7 read 1 / 25 / 10 / 200000 again. A board that is already set up keeps its Pure Audio,
because Pure Audio is installed at the first login; the step that updates it will be posted in issue #11 when the
Plaid Pi Plus release with the fix is out.

---

### SYS-5: A network-core kernel bug lets a local program become root (ZDI-CAN-33367)

**Status:** worked around in 5.5; kernel fix not yet published (2026-10-22) · **Severity:** high (local privilege
escalation) · **Affects:** 4.0 and 5.0

A bug in the kernel's `skb_zerocopy()`, disclosed on 2026-10-22 with no fix yet, lets a program running as any user
gain root. In Plaid Pi's kernel only two modules call it: the Netfilter packet queue (`nfnetlink_queue`) and Open
vSwitch (`openvswitch`). Plaid Pi uses neither, but any user can get both loaded (openvswitch without even a user
namespace) and use them inside a user namespace (checked on an Orange Pi 5B with Plaid Pi's 6.1.189 kernel). 5.5 blocks both in `/etc/modprobe.d/99-defcom5-cve-mitigations.conf`, the file that already blocks the Dirty
Frag and PinTheft modules. The kernel fix replaces the block once it is published.

On 5.0 or 4.0, add the same two lines:

```
printf 'install nfnetlink_queue /bin/false\ninstall openvswitch /bin/false\n' | sudo tee -a /etc/modprobe.d/99-defcom5-cve-mitigations.conf
```

They apply at once to modules that are not loaded yet. `lsmod | grep -E 'nfnetlink_queue|openvswitch'` should print
nothing; reboot if it does. Programs that inspect packets through the queue, such as the OpenSnitch firewall or
Suricata in inline mode, stop working. If you need one of them, comment out just its line and reboot, knowing that
this reopens the bug:

```
sudo sed -i 's/^install nfnetlink_queue /#&/' /etc/modprobe.d/99-defcom5-cve-mitigations.conf
```

Open vSwitch users do the same for `openvswitch`.

---

### SYS-6: The first boot accepts an empty password

**Status:** root's half fixed in 8.0; open on 4.0 to 7.5, and on 8.0 to 9.0 for your own account · **Severity:** high if
either question got an empty answer on 4.0 to 7.5, or your account's question on 8.0 to 9.0 (local privilege escalation:
anyone or anything already on the board can become root); none if you typed both. No login over the network ·
**Affects:** 4.0 to 7.5; 8.0, 8.5 and 9.0 for your own account only, with a warning

The image is built with Armbian's default root password, `1234`. The first boot asks for a new root password and then
for your own account's, and it takes an empty answer to either:

- **Root:** press Enter at "Create root password" and again at "Repeat root password" and the setup goes on. It prints
  only "Warning: Weak password, it is WAY too short!"; the command that sets the password then fails with its message
  thrown away, and root keeps `1234`.
- **Your account:** an empty answer creates the account with no password. Armbian allows that on purpose.

What it means: with root on `1234`, anyone at the keyboard (a text console or the serial port takes root and `1234`),
and any program or person already logged in under any account, an SSH session included, can become root with `su`.
With no password on your account, `su` into it and `sudo` from it need none; the console and the login screen use the
same password check (not tested there). As the image ships, neither opens a way in over the network: root logs in over
SSH with a key only, and SSH refuses an empty password.

If you typed both passwords at the first boot, nothing is wrong. `passwd -S` shows `NP` as its second word when your
own account has none. For root there is no such test, so if you are not sure, set it:

```
sudo passwd root       # set a new root password (this removes 1234)
sudo passwd -l root    # optional, afterwards: lock it; no password works for root then, and sudo does the work
passwd                 # set your own
```

**From 8.0.** The image is still built with `1234`, and the first boot still asks. A typed root password replaces it
(one that `passwd` refuses goes the two-empty-answers way, with a warning). Two empty answers lock root when the setup
is finished: no password logs in as root, and `sudo` does the work. Until the setup is finished root keeps `1234`. If
it is cut short (a power cut, or a user name that is empty, starts with a digit or holds anything but letters and
digits) it starts again at the next login as root at the text prompt; if root is already locked by then, log in as
your own account and run `sudo -i` (read from the script, not replayed). If you press Ctrl-C at the user-name question
after two empty answers, it ends without an account and does not come back: it tells you that root still has `1234`,
and `passwd` sets a new one. If root cannot be locked at the end, the setup says so with a red "Warning:" and root
keeps `1234`. An empty answer for your own account's password is still accepted, and the setup now says what that
means; with root locked, `sudo` from such an account still needs no password. The name of a system account or group
(`root`, `daemon`, `nobody`, `users`, `sudo` and the like) is refused as a user name and asked again. `sudo passwd -S
root` shows `L` when root is locked. Checked on an Orange Pi 5 Plus with the 8.0 image (2026-12-09): two empty
answers, the setup ended with "Root is now locked", `passwd -S root` showed `L`, and it still did after updates and a
restart. The other paths (a typed password, refused names and passwords, Ctrl-C, a power cut) were replayed in a
virtual machine with the 7.5 image's files and the same edits (Ctrl-C and the power cut with an earlier version of
them, which differed in its messages and lacked three checks that the later runs replayed).

What we got wrong: until 2026-12-07 the README, the home page and the features page said "No default passwords. The
first boot has you set your own", and the README, the home page, the legal page and the 4.0 release notes said "no
default user or password". There is no default user; there is a default root password unless you replace it. Checked
on an Orange Pi 5 Plus that day with test accounts: the setup's own command, given two empty answers, left the password
as it was; `su` into an account with no password, and `sudo` from it, took an empty answer; such an account set its own
password with `passwd`; SSH is set to refuse both. The first-boot questions themselves, and root's login at a text
console and the serial port, were read in Armbian's scripts and the login settings, not replayed on a board.

---

### SYS-7: Every board written from the same image has the same machine ID (8.0 and 8.5)

**Status:** found 2026-12-21; fixed in 9.0 for boards set up from its image; a board set up from the 8.0 or 8.5 image
gets its own ID with the commands below (tested on an 8.5 board, 2026-12-24) · **Severity:** low (two boards can look
like one) · **Affects:** the 8.0 and 8.5 images (Orange Pi 5 Plus): their release images carry D-Bus's copy of the ID
(checked 2026-12-23). Found in the first 9.0 test build and in a test image built like 8.5 (8.5 with kernel patch
0045), and confirmed on a board running that test image. The 6.0 (Orange Pi 5B), 6.5, 7.0 and 7.5 release images were
checked too: they ship without the copy, so each of their boards makes its own at its first boot (read from the
images). 4.0 to 5.5 were not checked

Linux keeps a machine ID in `/etc/machine-id`: a random number made once for each installation, which systemd, D-Bus
and some programs use to tell one installation from another. The Armbian build framework leaves that file empty in the
image, so that each board makes its own at its first boot, and removes D-Bus's copy (`/var/lib/dbus/machine-id`).
Plaid Pi's part of the build runs after that and installs packages, and one of them made the D-Bus copy again. At the
first boot systemd found `/etc/machine-id` empty and took the ID from that copy instead of making a new one. So every
board written from one image got the same ID: the one made on the build computer when that image was built (each image
has its own).

What uses it: the system journal (its files are named after it), D-Bus, and network software that derives a DHCP
client identity from it (DHCPv6, and in some setups DHCP for IPv4), so two such boards on one network can be taken for
the same client; some applications also use it to tell devices apart. On the 8.5 image, NetworkManager's IPv4 DHCP
request on its automatic wired connection names the network card (its MAC address), not the machine ID (checked on
one board, 2026-12-24); Wi-Fi, IPv6, DHCPv6 and the other releases were not tested. The ID is not sent to the
maintainer. To see whether two boards share one, run `cat /etc/machine-id` on each: the same 32 characters means the
same ID.

**Fixed in 9.0.** The image ships with an empty `/etc/machine-id` and no D-Bus copy, and each board makes its own ID
at its first boot. Checked on an Orange Pi 5 Plus with the 9.0 test image (2026-12-22): at the first boot the board made
its own ID from the random generator and saved it to the card, and the D-Bus file is a link to it. On the 9.0 release
image (2026-12-24): the board made its own ID at its first boot, the D-Bus file is a link to it, and it kept that ID
after a restart.

**On a board set up from the 8.0 or 8.5 image**, first check whether it has the shared ID, in a terminal:

```
if grep -qsx -e f9659a69e76ad9b6f29914bc6b18651f -e b51ef65ad8de6e782e27ce446b22c8e0 /etc/machine-id; then echo "This board has the shared ID: give it its own (below)."; elif [ -s /etc/machine-id ]; then echo "This board's ID is not the shared 8.0 or 8.5 one: nothing to change for this issue."; else echo "This board has no machine ID: give it one (below)."; fi
```

If it printed "has the shared ID" or "has no machine ID", save your work, then run this line (`sudo` asks for your
password):

```
sudo sh -c 'rm -f /var/lib/dbus/machine-id /etc/machine-id /run/machine-id && systemd-machine-id-setup'
```

If it printed "Initializing machine ID from random generator.", restart the board straight away:

```
sudo reboot
```

If it printed anything else, do not restart or switch off the board, and ask in the project's
[issues](https://github.com/defcom5-rockchip/pi-desktop/issues) first: systemd treats a start without
`/etc/machine-id` as a first boot and redoes some of its first-boot set-up (`man machine-id`).

The `sudo sh -c` line removes the ID and its two copies and makes a new one from the random generator; the restart puts
everything on the new ID. `/run/machine-id` must go too: until the board has restarted once after its first boot,
systemd keeps the ID there and would write the shared one back. Running the line again only makes another new ID.

What changes:

- The logs from before stay on the card, in a folder named after the old ID (`ls /var/log/journal` shows one folder
  per ID). `journalctl` shows those from the restart on; the old ones can still be read with
  `sudo journalctl -D /var/log/journal/f9659a69e76ad9b6f29914bc6b18651f` (8.0) or
  `sudo journalctl -D /var/log/journal/b51ef65ad8de6e782e27ce446b22c8e0` (8.5).
- NetworkManager's automatic wired connection gets a new UUID (it is made from the machine ID), so the board asks for
  its address afresh. That IPv4 request names the board's network card (its MAC address), not the machine ID, and on
  our wired network the board got the same IPv4 address. IPv6 addresses were not checked.
- Programs that use the machine ID to tell devices apart may take the board for a new one (not tested).

Tested on an Orange Pi 5 Plus with the 8.5 release image (2026-12-24). First during its first boot, before it had
ever restarted (when `/run/machine-id` matters): after the restart the new ID stayed, the first-boot set-up did not run
again, no service failed, the desktop came up, Bluetooth was on and the board kept its IPv4 address. Then again on the
same board after that restart, the usual case (after a restart there is no `/run/machine-id`): it made another new ID,
which stayed after the next restart. A virtual machine of the 8.5 image also ran it, in its first boot and with the
shared ID (2026-12-24; it had no `/run/machine-id`, and the line was run without that name): the new ID stayed after
the restart, and that boot was not a first boot.

---

### SYS-3: Browsers could silently switch to Armbian's copies (4.0)

**Status:** fixed in 5.0; one-time fix below for 4.0 · **Severity:** policy / update source

Armbian's repository mirrors Firefox, Chromium, Chrome, Thunderbird, VS Code and VSCodium, rebranded, and its desktop
module installs a pin that prefers them. On 4.0 that pin outranked ours by sorting first, so an `apt upgrade` could
replace the Mozilla Team Firefox with Armbian's repackaged copy, and Chrome updates would come from Armbian's mirror instead of
Google. Plaid Pi's rule is that these come from their vendors only. On 4.0, run:

```
sudo sed -i 's/ resolute-desktop$//' /etc/apt/sources.list.d/armbian.sources
sudo rm -f /etc/apt/preferences.d/armbian-desktops
sudo apt update && sudo apt upgrade
```

then check `apt-cache policy firefox` shows the Mozilla Team candidate (the `apt upgrade` replaces an Armbian copy
that is already installed). 5.0 does this at the last step of the image build, plus a pin file that keeps Armbian's
copies at priority 1 (a negative pin would poison the identical version strings) and the vendors at 1001.

---

### BT-1: Bluetooth media buttons may not reach the browser

**Status:** untested side effect · **Severity:** minor

bluez's mpris-proxy is disabled because it relayed every YouTube ad as "stopped" and the Bluetooth
speaker muted for ten seconds. mpris-proxy is also what forwards play/pause from Bluetooth headsets to
desktop players, so those buttons may no longer work. Not measured; reports welcome.

---

### SYS-1: systemd-oomd margin on slow SD cards

**Status:** mitigated · **Severity:** rare

A big copy in Files used to get the whole session killed (Files ran inside the session bus's cgroup;
systemd issue #35270). Files now runs in its own unit and unwritten data is capped at 256 MB. In the
proof run — a multi-GB NAS-to-SD copy with Rhythmbox starting mid-copy — the session survived, but
memory pressure peaked at 44% against oomd's 50% threshold. Thin margin on a slow card; eMMC not
measured.

---

### SYS-2: Kernel log noise

**Status:** cosmetic · **Severity:** none

The vendor kernel logs the same harmless lines on every boot (venc devfreq, rkvdec2 "niu" resets,
debugfs duplicates, dhd prealloc, HS200 clock, vop2 OPP), and `dw-dp fde50000.dp: AUX timeout` about
ten times per HDMI hotplug (it probes the empty USB-C DisplayPort). None of these is an error.

---

### DSP-4: 4K at 120 Hz is on by default; how to turn it off

**Status:** by design · **Severity:** recovery note · **Affects:** HDMI monitors that accept 4K at 120 Hz

Plaid Pi enables HDMI 2.1 (FRL) modes with the boot argument `rockchipdrm.allow_frl=1`, so a capable monitor gets
4K at 120 Hz (on the Orange Pi 5 Plus only through the first HDMI output, HDMI-A-1; the second stops at 4K at 60 Hz,
HW-2). The fixes behind it (kernel patches 0008, 0010, 0011) were tested on one monitor and one cable. If a
monitor or cable shows a black screen or drops out at 120 Hz: on another computer, open the card's boot partition,
edit `armbianEnv.txt` and remove `rockchipdrm.allow_frl=1` from the `extraargs=` line. The board then offers at most
4K at 60 Hz, which needs none of this. Using HDMI at 120 Hz and DisplayPort over USB-C at the same time has not been
tested; both outputs draw their pixel clock from the same PLL (DSP-1).

---

### DSK-1: The Plaid dock and top bar; how to get Ubuntu's dock back (5.0)

**Status:** by design · **Severity:** note

5.0 uses the Dhruva dock (a GNOME Shell extension by NarkAgni) and our Plaid Panel top bar instead of
Ubuntu's dock. Dhruva's own settings are in the Extensions app (Dhruva → settings). To go back to Ubuntu's dock, switch
off Dhruva and Plaid Panel and switch on Ubuntu Dock in the Extensions app, or run
`gnome-extensions disable dhruva@narkagni; gnome-extensions disable plaid-panel@pidesktop; gnome-extensions enable ubuntu-dock@ubuntu.com`.
Apps pinned to the dock are not shown in the app grid on this desktop, which is why Killswitch sits in Utilities
rather than on the dock. The dock's music pill is off by default: when switched on, it looks up lyrics for every
track you play by sending the artist, title and length to lrclib.net (PRIVACY.md). Bugs in the dock itself belong
upstream at github.com/narkagni/dhruva; tell us too.

---

### DSK-2: The login-screen wordmark changes back to Armbian's after an update (6.0; fixed in 6.5)

**Status:** fixed in 6.5; one-time fix for 6.0 below · **Severity:** cosmetic · **Affects:** seen on a 6.5 test image; 6.0 and earlier set the same links the same way, so they are expected to be affected by the same `base-files` update

Plaid Pi points the greeter's wordmark links (`/usr/share/pixmaps/ubuntu-logo-text*`) at its own wordmark. Armbian's
`base-files` package owns those links and re-creates them whenever it is upgraded (the November 2026 update did, on a 6.5
test image), so the login screen shows Armbian's wordmark again. Nothing else changes. 6.5 diverts the links, so an upgrade
leaves Plaid Pi's alone. **On 6.0**, once, in a terminal:

```
for f in ubuntu-logo-text.png ubuntu-logo-text.svg ubuntu-logo-text-dark.png ubuntu-logo-text-dark.svg ubuntu-logo.svg; do
  sudo dpkg-divert --quiet --add --rename --divert /usr/share/pixmaps/$f.armbian /usr/share/pixmaps/$f
done
for v in "" -dark; do for e in png svg; do sudo ln -sfn plaid-pi-logo-text$v.$e /usr/share/pixmaps/ubuntu-logo-text$v.$e; done; done
sudo ln -sfn pi-desktop.svg /usr/share/pixmaps/ubuntu-logo.svg
```

---

### DSK-3: The terminal greeting shows "5.0" under its logo (6.0 to 9.0)

**Status:** found 2026-12-24; fixed in the 5B's 9.0 image, the first one built since (its image and first-boot checks
of the greeting pass, 2026-12-25; nobody compared it by eye), and for the 5 Plus's next image; one-time fix below · **Severity:** cosmetic · **Affects:** the
6.0 (Orange Pi 5B) and 6.5 to 9.0 (Orange Pi 5 Plus) images, checked from the images, and 5.5, whose recipe has the
same logo file (its image was not checked); on 5.0 the "5.0" is right; 4.0 is not affected (its logo says
"- P L A I D -")

A new terminal, and the console during the first login, greets you with the tartan π logo and the system's details
beside it. The logo file has "- 5 . 0 -" written in under PLAID PI, so every image from 6.0 to 9.0 shows 5.0 there; the
release itself is named in the text beside the logo. In KDE's terminal the greeting's BASE line also says "Kubuntu
26.04": fastfetch, which draws the greeting, guesses an Ubuntu flavour from the desktop. The images are built from
Ubuntu 26.04 packages. The next images show only the edition's name under the logo (PLAID PI on the Orange Pi 5B and 5,
PLAID PI PLUS on the 5 Plus), and BASE reads Ubuntu's version from `/etc/os-release`.

**On a board set up from 5.5 to 9.0**, in a terminal (`sudo` asks for your password; open a new terminal
afterwards):

```
sudo sed -i '/- 5 \. 0 -/d' /usr/share/pi-desktop/fastfetch/plaid.ans
sudo sed -i 's/"height": 21,/"height": 20,/' /etc/fastfetch/config.jsonc
```

**On an Orange Pi 5 Plus**, this line then puts PLAID PI PLUS under the logo:

```
sudo sed -i 's/              PLAID PI/           PLAID PI PLUS/' /usr/share/pi-desktop/fastfetch/plaid.ans
```

This line makes the BASE line say Ubuntu (KDE's terminal showed Kubuntu):

```
sudo sed -i 's/"format": "{name} {version-id}/"format": "Ubuntu {version-id}/' /etc/fastfetch/config.jsonc
```

Tested on an Orange Pi 5 Plus with the 8.5 image (2026-12-24 and 2026-12-25; the BASE line in KDE's terminal and over
SSH); running them again changes nothing. The logo file is the same in every image from 6.0 to 9.0 (compared byte for
byte), and each image's greeting settings have the two lines these commands change, once each.

---

### HW-2: Orange Pi 5 Plus — the board of the 6.5 image; what was not tested

**Status:** supported from 6.5 (its own image, tested on one board) · **Severity:** informational

The 6.5, 7.0, 7.5, 8.0, 8.5 and 9.0 images are built for the Orange Pi 5 Plus (RK3588, two 2.5 GbE ports, two HDMI outputs, HDMI
in, two M.2 slots) and were tested on one: on 6.5, 150 of 150 first-boot checks, 4K at 120 Hz on a 32-inch HDMI 2.1
monitor, hardware video in mpv (measured) and the browsers (by eye), Wi-Fi and Bluetooth audio on an Intel AX210 card
in the M.2 E-key slot; on 7.0, 164 of 164 first-boot checks, after one restart (163 of 164 on the first boot, which
also resizes the card and took 50 s to reach the desktop); on 7.5, 167 of 167 after one restart (166 of 167 on the
first boot, 31 s to the login screen while the card was resized); on 8.0, 171 of 171 on the very first boot and 172 of
172 after Pro Updates, the first-click apps and a restart, with 4K at 120 Hz and Bluetooth audio to a WiiM on the same
AX210 card (by ear); on 8.5, 170 of 171 on the very first boot (the card resize brought the desktop up 2.3 s past the
check's 30 s limit) and 171 of 171 after a restart; on 9.0, 176 of 177 on the very first
boot (the card resize again, 0.2 s past the limit) and 177 of 177 after a restart.

**The fan** (7.0). The fan table was tuned by ear and thermometer on one board with one small 2-pin 5 V fan, which may
have a cable rubbing on it: that fan does not turn below about 60 of 255 and needs a push to start at 75, so the driver
starts it with one second at 150. Your fan may behave differently. If it never turns below about 60 °C, or you hear a
short burst now and then, that is the fan's starting behaviour, not a fault, and the chip is protected either way: full
fan speed at 70 °C, the kernel slows the CPU (and, from 7.5, the GPU) at 85 °C and powers off at 115 °C. Right after the board starts, the fan can
run at full speed for some seconds. Fans with three or four wires are not driven properly by this two-pin header and
may only run at the higher speeds.

**Booting from NVMe** (7.0; tested after the release, 2026-11-29). It works on the test board, tested one way. With a
2 TB NVMe drive in the M.2 M-key slot (the link comes up at PCIe Gen 3, four lanes), the running 7.0 system was copied
from the microSD card to the drive by hand, and the board starts from the drive with the card taken out: one cold start
and three restarts so far, 18 to 21 s from the kernel's start to the login screen. What that test depends on:

- **A boot loader in the board's SPI flash.** The chip cannot start from NVMe by itself; the boot loader in the SPI flash
  finds the drive and loads the kernel from it. The test board's flash holds Orange Pi's U-Boot 2017.09 (build of
  2026-08-19). The 7.0 image does not write the SPI flash, so a board with nothing there cannot start from NVMe alone.
- **How the copy was made.** One GPT partition; an ext4 file system made with
  `-O ^64bit,^metadata_csum,^metadata_csum_seed,^orphan_file`, a precaution so that the old boot loader can read `/boot`
  (whether it is needed was not tested); `rsync -aHAXx` of the running system; then the new partition's UUID in the
  copy's `/etc/fstab` and in `rootdev=` in its `/boot/armbianEnv.txt`. No script for this is published yet.
- **A card in the slot should come first.** That boot loader tries the microSD card before the drive, so take the card
  out to start from the drive (not tested with a bootable card and the drive both in place).

Not tested on NVMe: `armbian-install`, a different boot loader in the SPI flash, and any other drive. With the M.2 slot
empty, the kernel logs a failed PCIe link, which is harmless.

Not tested:

- **Installing to eMMC.** The 5 Plus takes an eMMC module; the test board boots from microSD. Its module is found (HS400
  Enhanced Strobe, 233 GiB) once seated firmly, and 7.0's kernel patch 0029 sets the eMMC pins the device tree left out,
  and it works as plain storage (one ext4 partition, mounted at start-up), but Plaid Pi has not been installed to it or
  started from it. [EMMC-INSTALL.md](EMMC-INSTALL.md) and the
  `flash-emmc.sh` helper were written for the 5B's onboard eMMC and have not been run on a 5 Plus.
- **The Broadcom AP6275P Wi-Fi/Bluetooth module** (Orange Pi's optional card for this slot). The 6.5 recipe restores the
  configuration-file link Armbian's November firmware package broke, and the image file carries the fix, but no 5 Plus with
  that module has booted it. The 5B's helpers for that module are in the image and stand down when the module is absent.
- **HDMI input and the USB-C DisplayPort output.** 4K at 120 Hz was tested on the first HDMI output (HDMI-A-1). The
  second (HDMI-A-2) was also used here, at 4K at 60 Hz; it offers 120 Hz only up to 2560×1440 (2026-12-03).
- **Other Wi-Fi cards in the M.2 E-key slot.** Two cannot work with this image, judging by the image and the kernel source
  (no such card was tried): **MediaTek MT7922** (AMD RZ616) cards, because the image's firmware package has no MT7922
  firmware (only the MT7961 files that MT7921 cards use), and **Intel BE200**, because this 6.1 kernel's Intel Wi-Fi driver
  predates it. Intel AX200 and AX210 have their Wi-Fi and Bluetooth firmware in the image; the AX210 is the card tested.

The Orange Pi 5B and the original 5 have their own image: Plaid Pi 9.0 (KDE Plasma too; GNOME up to 6.0, whose image was
withdrawn). [HW-3](#hw-3-orange-pi-5b-and-5-on-90--kde-plasma-what-was-and-was-not-tested) has what was tested on a 5B with it.

---

### HW-3: Orange Pi 5B and 5 on 9.0 — KDE Plasma; what was and was not tested

**Status:** the 5B's image from 9.0 (2026-12-25), tested on one Orange Pi 5B on 2026-12-25 (eMMC install: 2026-12-26) · **Severity:** informational

Plaid Pi 9.0 for the Orange Pi 5B and 5 is the 5 Plus's 9.0 recipe built for the 5B: KDE Plasma 6.6 on Mesa's Panfrost
driver and the kernel's Panthor driver, where the 5B's images up to 6.0 were GNOME on Arm's Mali driver. The kernel
image in it is byte for byte the 5 Plus 9.0's. It is a new image: writing it erases the card, and a board that stays
on 6.0 keeps GNOME. Most of what it contains was tested on the 5 Plus, in the releases 6.5 to 9.0. On a 5B:

**Checked on the release image:**

- 180 of 180 checks of the image file; 180 of 181 first-boot checks on the very first boot (the desktop was up 46.6 s
  into the start, past the check's 30 s limit, while the card was resized; no second start was timed on this image).
- Pure Audio from NFS shares to a USB-to-optical adapter at 24-bit/192 kHz: the phone page showed BIT-PERFECT, played
  from memory, no missed-packet or underrun line in the kernel log, and the CPU tuning back afterwards
  ([AUD-5](#aud-5-after-pure-audio-cpu-cores-6-and-7-lose-their-speed-tuning-until-a-restart-70-to-90-on-the-5-plus)).
- Wi-Fi (the onboard AP6275P) joined a network that offers WPA2 and WPA3, with WPA3 on 5 GHz: a link rate of about
  1 Gbit/s and no packet loss to the router. Switched off and on twice, it rejoined within 5 s each time.
- Installing to the 5B's eMMC (2026-12-26, the maintainer, once): from this image running on a microSD card, with the
  release's `flash-emmc.sh` after `sudo apt install zstd` (the image has no `zstd`). The maintainer reported that the
  script ended with its OK line (the eMMC read back equal to the image) and that the board, with the card removed, is
  up from the eMMC; the script's output was not kept and the root device was not read back. During the first start
  from the eMMC the screen was at a text `login:` prompt; whether the setup had started and stopped before that was
  not noted. The README's step for that case was given (log in as `root`, password 1234 or the root password already
  typed); what the setup showed then was not recorded. No first-boot check was run on that install, and the plain
  `dd` line, Armbian's installer, the wipe (Method B) and the maskrom route were not tried
  ([EMMC-INSTALL.md](EMMC-INSTALL.md)).

**Checked on the test image** (built earlier the same day from the same recipe, except for Pure Audio's `tune` script:
AUD-5's fix):

- The video measurements in [VID-6](#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom),
  [VID-11](#vid-11-firefox-drops-frames-in-the-heaviest-4k60-av1-scenes-80) and
  [VID-13](#vid-13-chrome-and-chromium-drop-frames-of-10-bit-hdr-4k60-video-on-the-kde-image-90-measured-on-the-orange-pi-5b);
  the maintainer watched the KDE runs.
- The desktop up 14.7 s into its second start (systemd's count; the kernel's own 5 s is not included), and 4K at
  120 Hz picked by KDE itself on the HDMI 2.1 test monitor.
- The screen switched off and on through KDE 40 times at 4K 120 Hz: the mode read back over SSH was right every time
  (not watched), and KWin's memory grew by 3.1 MB over the first 20 and by 4 kB over the next 20.
- Wi-Fi (the onboard AP6275P): the radio switched off and on four times through NetworkManager and three times with
  airplane mode (rfkill); each time it was back within 2 s and found 18 or 19 networks on 2.4 and 5 GHz, with no
  restart needed. No network was joined on this image.
- Bluetooth: a scan, pairing with a streamer from the desktop, and music to it over A2DP, without stutter (the
  maintainer, by ear; the image prefers the SBC-XQ codec, and the codec in use was not read; Ethernet connected,
  Wi-Fi off). Switched off and on, Bluetooth came back by itself in 15 to 17 s.
- Pure Audio's first run on a 5B: 24-bit/96 kHz and 24-bit/192 kHz files, the phone page showed BIT-PERFECT, track
  changes without trouble by ear, and back to the desktop with the page's Desktop button.
- The first-click installs: Chrome, Chromium, Firefox, LibreOffice, VSCodium, Thunderbird, GIMP, Inkscape and the
  disc-support packages installed. The three browsers were then used in the tests; the others were not opened in a test.
- *Play with mpv* from Chrome's right-click menu (the maintainer, one video).

**Not tested on a 5B with this image:**

- The original Orange Pi 5 ([HW-1](#hw-1-orange-pi-5-the-original-not-the-b--supported-runs-the-5b-image-untested-by-us)).
- The DisplayPort output over USB-C.
- Cinemosk, DVDs and Blu-rays.
- HDR output. KDE's HDR setting is off on the image, so HDR video is shown tone-mapped to SDR.
- Spectacle on PrtScn, new in this image: the package and its shortcut are there (image and first-boot checks); the
  key was not pressed on the board.
- Sound over HDMI and the 3.5 mm jack, Netflix and Prime Video.
- Bluetooth music with Wi-Fi joined: the Bluetooth test ran on Ethernet with Wi-Fi off.

The 5B's Ethernet port is the chip's own network controller, not the Realtek card of the 5 Plus, so kernel patches
0044 and 0045 (the `r8169` driver) are in the kernel but do not concern it. The USB fixes (0030–0037) are in the same
kernel.

---

### NET-2: Wi-Fi is off after the first login on a wired board; a wrong WPA3 password keeps retrying (6.5)

**Status:** by design (the first); NetworkManager's behaviour as seen on the board (the second) · **Severity:** low

- **Wi-Fi off.** When Ethernet is connected and no Wi-Fi network was set up during the first login, Plaid Pi switches the
  Wi-Fi radio off and says so on the console: on the 5B a radio that searches without a network made Bluetooth audio
  stutter. To use Wi-Fi, click the network icon in the panel, switch Wi-Fi on and pick the network.
- **A mistyped password on a WPA3 network.** On the 5 Plus (6.5 test image), KDE saved the home network, which offers WPA2
  and WPA3, as WPA3 (SAE). With a mistyped password the router rejected each attempt, NetworkManager logged that the saved
  secrets were still there and kept retrying them instead of asking again. Fix the password in System Settings > Wi-Fi & Internet >
  the network > Wi-Fi Security, or remove the network there and join it again.

---

### NET-3: Wi-Fi and Ethernet on the same network: the wired port can lose its routes (7.0)

**Status:** seen once, under investigation · **Severity:** minor · **Affects:** a board with both Wi-Fi and Ethernet connected

Seen once on the 5 Plus: Wi-Fi was connected when the Ethernet cable went back in. The board answered requests for its new
wired address on the Wi-Fi interface as well (Linux does that by default), NetworkManager took that for an address
conflict, and five minutes later the wired port had its address but no routes; the traffic went over Wi-Fi. Pure Audio
then left Wi-Fi on, since it switches Wi-Fi off only while Ethernet carries the connection. It was seen on a 6.5-based
card, before the first 7.0 build, so 6.5 has it too. Whether a restart or reconnecting the wired connection brings the
routes back has not been checked yet; that the address-conflict report caused the loss is likely, not proven. On a wired board, leaving Wi-Fi off (the first login's default, NET-2)
avoids it.

---

### USB-2: A Logitech Unifying receiver in the stacked USB 2.0 ports loses the mouse

**Status:** observed, cause not pinned down · **Severity:** use another port · **Affects:** the Orange Pi 5 Plus test board (6.5);
the maintainer saw the same with the same receiver on an Orange Pi 5B

In the 5 Plus's two stacked USB 2.0 ports, the receiver's keyboard kept working while its mouse did nothing (and, once, Enter
presses were lost); in either USB 3.0 port both work. Measured on 2026-11-15 with the receiver in a USB 2.0 port: the host
controller delivered every report the receiver sent (173 keyboard reports in a minute, plus the receiver's idle reports on the
mouse's interface), but the receiver sent no mouse reports at all while the mouse was moved — with the board's Wi-Fi on and
with it switched off; in the other USB 2.0 port of the pair the mouse moved for about a second and stopped. So the USB side
is fine; the receiver hears the mouse only intermittently, or not at all, at that spot. The stacked ports sit next
to the M.2 Wi-Fi/Bluetooth card's antenna leads and the two Ethernet transceivers. Bluetooth audio was streaming during the test.
Use a USB 3.0 port for the receiver (the 5 Plus has two; the 5B has one, plus USB-C), or a short USB extension cable from the
USB 2.0 port. A wired mouse in the USB 2.0 ports was not tried.

---

### HW-1: Orange Pi 5 (the original, not the B) — supported, runs the 5B image; untested by us

**Status:** supported through issues, pull requests to the recipe and Discussions; not tested here · **Severity:** informational

The 5B's images (9.0 with KDE Plasma; 4.0 to 6.0 with GNOME) are built for the Orange Pi 5B. Readers reported (CNX Software comments, 2026) that the 2.0.x image boots on
the original Orange Pi 5; nothing from 4.0 on (4.0–6.0, or the 5B's 9.0 image) has been reported yet, and since 4.0 the bootloader differs
(Armbian's vendor U-Boot built for the 5B). That it should work fits: same SoC, and the 5B's device tree is the 5's plus the eMMC and the Wi-Fi/Bluetooth
module, minus the SPI flash, so display, video, audio, USB and the 5's M.2 NVMe slot are set up identically.
Supported means: nothing here is tested on a 5; reports from owners in [issues](../../issues), pull requests to the
[recipe](https://github.com/defcom5-rockchip/pi-desktop-recipe) and [Discussions](../../discussions) are taken seriously and fixes that can be made blind will be made; we will not buy a 5. What is different on a 5:

- No onboard Wi-Fi or Bluetooth. Use a USB adapter (the kernel carries the common Realtek USB drivers). From 5.0 the
  Bluetooth helpers notice the missing module (no Broadcom device on PCIe and no eMMC) and stand down;
  `cat /run/pidesktop-bt-absent` shows that they did. On 4.0 they retry for ever: a "Restoring Bluetooth adapter..."
  notice and, 45 s later, "Bluetooth could not be restored", about every two minutes while you are logged in.
- No eMMC. Install to microSD; [EMMC-INSTALL.md](EMMC-INSTALL.md) does not apply. NVMe can hold the root filesystem
  with the card left in for the bootloader (`armbian-install`); untested by us.
- The 5 has a 16 MB SPI flash for the bootloader, which the 5B does not; the 5B device tree does not describe it, so
  this image cannot see, write or erase it, and booting from SPI is not offered. If a bootloader is already in your
  5's SPI flash it runs before the one on the card; if the board will not boot our card, erase the SPI flash with
  Orange Pi's tools first (untested by us).
- The system still calls itself "Orange Pi 5B" (the device-tree model, shown by the terminal greeting and
  Settings ▸ About).
- The USB-C port is the same design on both boards (the same FUSB302 power-delivery controller, the same
  device-tree description), so expect the behaviour described in DSP-1.

We do not own a 5; if something is wrong there, report it and it will be looked at.

---

## Fixed in 9.0

- **10-bit video flickered in mpv's `--vo=dmabuf-wayland` output** (found 2026-12-22, after 8.5's release; video
  driver 7.5.0). Where the picture moved, its right side and its bottom showed a later picture than the top left;
  still areas looked clean. mpv's default output and Firefox were not affected. The driver copies each 10-bit picture
  into the buffer that mpv hands to KDE, and KDE's GPU could still be reading the previous picture from that buffer
  when the copy began; 7.5.0 first waits until the GPU has finished reading, at most 40 ms per picture. Measured on
  the 9.0 test image with clips that show their frame number in nine places, read from the picture on screen about 185
  times a second (2026-12-22 and 2026-12-23): with driver 7.0.0 a picture made of two frames in 24 to 40 % of the
  samples of a 10-bit VP9 HDR10 4K60 clip (16 to 37 % with 6.0.0), 18.5 % with 10-bit HEVC and 0.7 % with 10-bit AV1;
  with 7.5.0 none, in every codec and setting tried. Watched by the maintainer on the 9.0 test image (2026-12-23), on
  an 81-minute 10-bit VP9 HDR10 4K60 file (shown as SDR, KDE's HDR setting off): no flicker with plain
  `--vo=dmabuf-wayland` and 7.5.0's code loaded from a RAM disk (mpv counted 0 frames dropped by the decoder, 5 by the
  output; how long each test ran was not recorded), with the mpv script (0 and 11), and later with 7.5.0's own driver
  file, where 7.0.0 had flickered the day before. 10-bit HEVC was measured, not watched; 10-bit AV1 was measured, and watched on the release image (2026-12-24): no flicker. 7.5.0 makes the copy
  into Firefox's pictures wait too (a precaution: Firefox never showed a mixed picture). For Chrome's and Chromium's
  buffers (exported before their first decode) the driver keeps the earlier copy, without the wait: with 7.0.0 Chrome
  showed a mixed picture only in a few samples at a test clip's loop point (2 of 4 runs), and none in 7 runs on builds
  of the fix that leave Chrome's surfaces out; Firefox 162 on builds of the fix showed no mixed picture and about the
  same drops as 7.0.0. No browser ran on 7.5.0's own driver file, and Chromium and GStreamer were not run (the
  driver's
  [KI-34](https://github.com/defcom5-rockchip/rockchip-vaapi/blob/v7.5.0/KNOWN-ISSUES.md#ki-34-mpv---vodmabuf-wayland--10-bit-pictures-show-two-frames-at-once-under-kde-plasma-a-copy-into-a-buffer-the-compositor-still-reads--fixed-in-v750)).

  **On an 8.5 board:** play 10-bit video with mpv's default output (without `--vo=dmabuf-wayland`), or install driver
  7.5.0 (not tried on an 8.5 board; 7.5.0's code was tested on the 9.0 test image, which has 8.5's mpv and Mesa and
  8.5's kernel with patch 0045):

  1. Download `rockchip-vaapi_7.5.0-1_arm64.deb` and `SHA256SUMS` from the driver's
     [v7.5.0 release](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v7.5.0).
  2. In the folder you saved them to, check the package: `sha256sum -c SHA256SUMS` (it prints
     `rockchip-vaapi_7.5.0-1_arm64.deb: OK`; the package's sha256 begins `332c7899`).
  3. Install it: `sudo apt install ./rockchip-vaapi_7.5.0-1_arm64.deb --allow-change-held-packages` (8.5 holds the
     package; a note from apt that the download is performed unsandboxed as root is harmless).
  4. Restart mpv and the browsers.

  Nothing else is needed: 8.5 already loads the `vgem` module the driver's notes mention.
- **mpv dropped close to half the frames of HDR video at 60 fps and up to half in the heaviest 4K60 scenes on the 5 Plus**
  ([VID-6](#vid-6-10-bit-4k60-in-mpv-leaves-little-gpu-headroom),
  [VID-9](#vid-9-av1-at-4k60-10-bit-drops-most-frames-in-mpv); an mpv script in the KDE edition). From 9.0 mpv plays
  4K and HDR video above 30 fps through the desktop by itself; VID-6 says what that costs (KDE draws the picture, so
  mpv's picture settings and Cinemosk's choices do not apply to those videos, and with KDE's HDR setting off, as on
  the image, HDR video is shown as SDR) and how to turn it off. **On an 8.5
  board** the script can be added by hand, after driver 7.5.0 (above): with 6.0.0 and 7.0.0 (measured), and by its
  source with 5.5.0, 10-bit pictures through it flicker. 8.5 has the same mpv, but none of this was tried on an 8.5
  board.

  1. Download
     [`pidesktop-fastvo.lua`](https://raw.githubusercontent.com/defcom5-rockchip/pi-desktop-recipe/inputs-9.0/userpatches/overlay/pidesktop/etc/mpv/scripts/pidesktop-fastvo.lua)
     from the 9.0 recipe (right-click the link, *Save Link As*).
  2. In the folder you saved it to: `sudo install -Dm0644 pidesktop-fastvo.lua /etc/mpv/scripts/pidesktop-fastvo.lua`.

  To take it out again: `sudo rm /etc/mpv/scripts/pidesktop-fastvo.lua`. To keep it but leave it out of every mpv
  window: `mkdir -p ~/.config/mpv/script-opts && echo enable=no > ~/.config/mpv/script-opts/pidesktop_fastvo.conf`
  (not tried that way); for one run, VID-6 has the switch.
- **Every board written from the same image had the same machine ID**
  ([SYS-7](#sys-7-every-board-written-from-the-same-image-has-the-same-machine-id-80-and-85)): from 9.0 each board makes
  its own at its first boot. **On a board set up from the 8.0 or 8.5 image:** see SYS-7.
- **Rarer faults in the video driver** (drivers 6.0.0 and 7.0.0, both contained in 7.5.0; found after 8.5's release,
  while testing a user's report and in a review of the driver's code; measured on the 8.5-based test image, 2026-12-21
  and 2026-12-22). 10-bit video at a width that is not a multiple of 4 (YouTube's 480p HDR VP9 stream is 854×480), or
  at an odd height, made the kernel log a line for every picture, although the picture was right (seen with 8.5's
  driver, 5.5.0); such pictures are now repacked on the CPU. 6.0.0 also checks the RGA engine's 10-bit output against
  the CPU's before it trusts it: with an RGA library that lacks the engine's 10-bit mode, as some other systems have,
  10-bit pictures were green and purple (reproduced with 5.5.0 and librga 1.10.3; the image's own librga is not
  affected). The faults below were measured with 6.0.0; 5.5.0 was not run for them. VP9 pictures of odd width or
  height lost their last row of colour samples and the last colour sample of each row. A 10-bit VP9 clip at 1434×806
  ended FFmpeg with a segmentation fault in 13 of 30 runs; it now plays to its end, though its picture is still not
  right at that width. AV1 streams with order hints switched off (rare) did not decode. The driver also checks what a
  program hands it before using it. Details: the driver's
  [6.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v6.0.0) and
  [7.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v7.0.0) notes. **On an 8.5 board:** driver
  7.5.0, as in the first item.

## Fixed in 8.5

- **Chrome and Chromium 160 would decode video in software**
  ([VID-12](#vid-12-chrome-and-chromium-160-will-decode-video-in-software-with-driver-500-80); video driver 5.5.0).
  **On an 8.0 board**, before Chrome 160 reaches you: download `rockchip-vaapi_5.5.0-1_arm64.deb` from the driver's
  [v5.5.0 release](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.5.0), install it with
  `sudo apt install ./rockchip-vaapi_5.5.0-1_arm64.deb --allow-change-held-packages` (8.0 holds the package), then
  restart the browser. Leave 8.0's `vgem` module as it is. 5.5.0 was tested on the test image (8.0 with 8.5's kernel and
  mpv); the upgrade itself has not been run on an 8.0 board.
- **mpv's `--vo=dmabuf-wayland` showed 8-bit video out of order** (found 2026-12-13, after 8.0's release; video driver
  5.5.0, and mpv `~pd6`, which asks for every picture it shows and waits for it). mpv's default output and 10-bit
  video were not affected, but VID-6 and VID-9 suggested `--vo=dmabuf-wayland` for 4K60 (10-bit had another fault,
  [Fixed in 9.0](#fixed-in-90)): with 8-bit video (YouTube's VP9 is often
  8-bit) mpv showed a picture or two from before, then caught up again, many times a second. With a 4K60 HEVC clip
  (8-bit) that carries its picture number as a barcode, on the test image (2026-12-16, composited, four aspect
  changes): 158 steps backward in 6 s with driver 5.0.0 and 8.0's mpv, none with 5.5.0. **On an 8.0 board:** driver 5.5.0 (above) puts the pictures in order with 8.0's mpv as
  well (checked 2026-12-16 with 8.0's mpv on the test image). If you stay on 5.0.0, put `RKVA_ZERO_COPY=0` in front
  of the mpv command.
- **The Orange Pi 5 Plus's wired network could stop sending for up to two minutes** (found 2026-12-10, cause found
  2026-12-11, after 8.0's release; kernel patch 0044). Its Ethernet ports (Realtek RTL8125, `r8169` driver; one was
  measured) could stop transmitting for 5 to 110 seconds until the driver's watchdog reset the chip; in Pure Audio the
  phone page stopped answering while the next tracks were copied from an NFS share (the music already in memory
  played on). The driver's transmit clean-up could take a packet it had just handed to the chip for one already sent
  and clear it: a read barrier, which makes the processor read two values in the right order, was missing
  (mainline Linux 7.1 has the same code, without the barrier). On the test board, in one boot (2026-12-11), the patched driver stalled in
  none of 200 large NFS reads and the unmodified one in 3 of 40. Every 5 Plus image from 6.5 to 8.0 has the bug; the
  Orange Pi 5B's wired port uses another driver. **On an 8.0 board:** there is no one-time fix; the 8.5 image has the
  patched kernel.

## Fixed in 8.0

- **Chrome and Chromium flickered in the lower picture in demanding 4K60 AV1 scenes**
  ([VID-10](#vid-10-chrome-and-chromium-flicker-in-the-lower-picture-in-demanding-4k60-av1-scenes-75); video driver
  5.0.0 and the kernel's `vgem` module). **On a 7.5 board:** download `rockchip-vaapi_5.0.0-1_arm64.deb` and
  `vgem-plaid-pi-plus-7.5.zip` from the driver's
  [v5.0.0 release](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.0.0) and follow
  [issue #2](https://github.com/defcom5-rockchip/rockchip-vaapi/issues/2#issuecomment-7494384568); without the module
  the 5.0.0 driver works as 4.5.0 did.
- **Leaving both root-password prompts empty at the first boot left Armbian's root password, 1234**
  ([SYS-6](#sys-6-the-first-boot-accepts-an-empty-password), root's half): from 8.0 they lock root when the setup is
  finished. An empty answer for your own account is still accepted, now with a warning. **On 4.0 to 7.5:** `sudo
  passwd root` sets a new root password; `sudo passwd -l root` afterwards locks it, if you want none at all.

## Fixed in 7.5

- **Chrome and Chromium froze the picture when YouTube switched a video from VP9 to AV1** (video driver 4.5.0; the
  driver's KNOWN-ISSUES, KI-23): the picture stuck on the last pictures of the old codec while the sound played on.
  **On a 7.0 board:** install the driver by hand: download `rockchip-vaapi_4.5.0-1_arm64.deb` from the driver's
  [v4.5.0 release](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v4.5.0), then in that folder run
  `sudo apt install --allow-change-held-packages ./rockchip-vaapi_4.5.0-1_arm64.deb` (the image holds the driver so
  that updates leave it alone; the flag lets you replace it), and restart the browser. In the most demanding 4K60 AV1
  scenes Chrome and Chromium can then flicker instead ([VID-10](#vid-10-chrome-and-chromium-flicker-in-the-lower-picture-in-demanding-4k60-av1-scenes-75)). Plaid Pi 6.0 (Orange Pi 5B and
  5) has driver 4.0.0; whether its browsers freeze the same way was not checked, and 4.5.0 was not tried on that image.
- **The GPU was never slowed down for heat** (kernel 0043): with the Panthor driver it kept its full clock up to the
  115 °C shutdown. The fix is in the kernel and its board description (device tree); a 7.0 board needs the 7.5 image.
- **A GPU speed change while the GPU was going to sleep or waking up could freeze the board** (kernel 0042). On 7.0 that
  needed the GPU's limits changed by hand at that moment. No fix for a 7.0 board short of the 7.5 image; there, leave the
  GPU's limits alone.
- **The GPU's "performance" speed setting (governor) ran it at 200 MHz after its first idle moment** (kernel 0041, a fix
  queued in upstream Linux). The default setting was not measurably affected. **On a 7.0 board:** keep the default
  setting (`simple_ondemand`); there is no other fix short of the 7.5 image.
- **Network Drive's folder button asked for a password:** Dolphin restored its last session's tabs, and a tab on an
  `smb://` address asked for that share's password although Network Drive had mounted the drive with its stored login.
  **On a 7.0 board:** Configure Dolphin… ▸ Interface ▸ Folders & Tabs, and set "Show on startup" to a folder instead of
  "Folders, tabs, and window state from last time".

## Fixed in 7.0

- **The first login with a refused location lookup** (BOOT-4): 7.0 asks for the time zone in a short menu, with no lookup.
- **Blu-ray Java menus stayed black.** 6.5's "Disc support" installed the headless Java 21, which libbluray's Java menus
  cannot use. **On a 6.5 board:** `sudo apt install openjdk-21-jre`.
- **Blu-ray discs** play from the mounted disc (a Java menu read from the raw drive never loaded), with the region from the
  time zone and a message for encrypted discs. **On a 6.5 board** there is no one-time fix; 7.0's Cinemosk has them.
- **USB audio after a missed packet** (kernel 0030–0037): the 6.1 xHCI driver skipped every queued isochronous transfer
  after a Missed Service Error followed by a ring underrun. Kernel only; no fix for a 6.5 board short of 7.0's kernel.
- **The 5 Plus's fan stopped and started every few seconds at idle** (kernel 0038–0040): a new fan table with a margin
  and a start-up pulse. Kernel and device tree; no fix for a 6.5 board short of 7.0's kernel.

## Fixed in 6.5

- **The Wi-Fi/Bluetooth configuration link for the AP6275P.** Armbian's November firmware package ships the lowercase
  `nvram_ap6275p.txt` the driver loads as a 17-byte text file instead of a link to the real file. The 6.5 recipe diverts the
  text file and restores the link. **On a 6.0 board** the installed firmware package is older and unaffected; an update of
  `armbian-firmware` is held, so nothing to do.
- **DVD and Blu-ray folder copies** (VIDEO_TS, BDMV) play from Dolphin's right-click menu, a double-click on VIDEO_TS.IFO or
  Cinemosk, with the deinterlacer on; mpv 0.42 adds ISO images and the disc menus. **On 6.0**, mpv 0.41 opens the folder too
  (`mpv /path/to/folder`), but without the deinterlacer: add `--deinterlace=yes`.
- **The login-screen wordmark after a `base-files` update** (DSK-2). The console login banner (`/etc/issue`) is now put
  back after such an update too.
- **Two Wi-Fi interfaces for one card.** Rockchip's kernel added a second, unusable interface (`p2p0`) to every Wi-Fi card
  whose driver uses mac80211 and supports P2P; on the 5 Plus with an Intel AX210 both got the same name, and a saved
  network stopped reconnecting when the name moved. Kernel patch 0028 removes it. **On 6.0** the 5B's onboard Broadcom
  module is not affected (its driver does not use mac80211); a USB Wi-Fi adapter that uses mac80211 may show the extra
  interface (not tested).
- **Panel icons for VSCodium and Audacity** pointed at the apps' old menu-entry names (VSCodium 1.143 installs
  `com.visualstudio.CodeOSS.desktop`, XtraDeb's Audacity 4 is `org.audacityteam.Audacity.desktop`). **On 6.0** the dock
  still uses the old names (`codium.desktop`, `audacity.desktop`); neither was tried on a 6.0 board. 6.0 shipped
  Audacity 3.7.8 and updates bring XtraDeb's Audacity 4. If the dock's VSCodium or Audacity icon disappears or does
  nothing (after installing VSCodium, or after an update), add the app to the dock again from the app grid.
- **KDE's About this System** named the system "Plaid Pi 26.04"; it now names the edition and version.
- **Frame pacing on KDE** (the PulseAudio output clock and the compositor's internal vsync): `ao=pipewire,alsa` and the
  `[pidesktop-kde]` profile in `/etc/mpv/mpv.conf`. The GNOME image is not affected the same way (no KDE profile applies).

## Fixed in 6.0

- **Browser sign-ins and history lost on reboot** (once a whole Chrome profile). Browser profiles are kept in memory by
  profile-sync-daemon and written back to the card at shutdown; Ubuntu gave that 5 seconds, and the service's periodic
  sync part removed the in-memory copies before they were saved. 6.0 allows 60 seconds and keeps the copies until the
  write-back is done. **On 5.5**, run these commands in a terminal, then reboot:

  ```
  sudo mkdir -p /etc/systemd/system/user@.service.d && printf '[Service]\nTimeoutStopSec=60\n' | sudo tee /etc/systemd/system/user@.service.d/zz-psd-timeout.conf
  sudo mkdir -p /etc/systemd/user/psd-resync.service.d && printf '[Service]\nKillMode=process\n' | sudo tee /etc/systemd/user/psd-resync.service.d/keep-overlays.conf
  sudo systemctl daemon-reload; systemctl --user daemon-reload
  ```
  Background: [armbian/configng#1072](https://github.com/armbian/configng/issues/1072).
- **The first Chrome click on a fresh install said it could not download:** the system's own first-boot updates held
  the package lock. The installers now wait for it, up to 10 minutes, and say so. **On 5.5**, wait a few minutes after
  the first login and click again.
- **AV1 film grain was missing:** the hardware decoder's grain synthesis was never switched on, and mpv's default
  handed grain to a shader that does not compile on the Mali driver for 10-bit video (it also failed the first frame).
  6.0's MPP applies the grain in hardware (nyanmisaka's fix, which lukaszsobala posted in rockchip-linux/mpp issue #974)
  and mpv lets the decoder do it
  (`vd-lavc-film-grain=cpu` in `/etc/mpv/mpv.conf`). **On 5.5** that line stops the failed first frame; the grain itself
  needs MPP `+pd35` from its [release](https://github.com/defcom5-rockchip/mpp/releases/tag/pd35).

## Fixed in 5.0

- **SYS-4: 4.0 never installed updates by itself.** Armbian's BSP package switches apt's daily job off
  (`APT::Periodic::Enable "0"`), which also stops unattended-upgrades. 5.0 turns it on and keeps Armbian's own
  packages out of the automatic updates. On 4.0: the SYS-3 fix first, then the file and the check in
  [SECURITY.md](SECURITY.md#if-you-run-pi-desktop-40).
- **SYS-3: browsers from Armbian's copies** — see the entry above for the 4.0 fix.
- **Chromium and Chrome opened on armbian.com and said "Managed by your organization".** Armbian's desktop branding
  installs browser policies (homepage, startup page, a read-only bookmarks folder). 5.0 moves them out of the policy
  directories to `/usr/share/pi-desktop/parked-policies/`; renaming them in place is not enough, the browsers read
  every file there. On 4.0: `sudo mkdir -p /root/parked-policies && sudo mv /etc/chromium/policies/*/armbian.json*
  /etc/opt/chrome/policies/*/armbian.json* /root/parked-policies/`, then restart the browser.
- **BOOT-3: the first boot logged you in without asking** — 5.0 switches the wizard's autologin off at build time.
- **Rhythmbox could stop when seeking in FLAC files** ("Internal data stream error") that have no seek table: 5.0
  ships gst-plugins-good with the upstream flacparse fix (`ef0f9938`, GStreamer 1.28.8) until Ubuntu ships it.
- **AUD-2: chirps in browser audio under load** — see the entry above for the 4.0 fix.
- **Screensaver green frames after about an hour** (5.0 development only; 4.0 never loaded the graphics shim that
  exposed it) — VA-API driver 2.5.0 or later and a one-decoder screensaver.
- **Bluetooth off and airplane mode did not stay off.** On 4.0, add `ACTION=="add", ` at the start of the last line
  of `/etc/udev/rules.d/99-pidesktop-bt-unblock.rules`.
- **Bluetooth stayed dead after being switched off and on** (the switch cuts the chip's power, and 4.0's Bluetooth
  watchdog could miss a quick off-and-on). On 4.0: `sudo systemctl restart bluetooth-hciattach.service` brings it back
  in about a quarter of a minute. 5.0 restarts it by itself: after you turn Bluetooth on you see "Starting Bluetooth..." and,
  about a quarter of a minute later, "Bluetooth is on." Two more things on 4.0: its watchdog is switched off for as long as any command line contains
  `bt-revive` (a `journalctl -f -t bt-revive` or `tail -f /var/log/bt-revive.log` while troubleshooting), and each
  off/on writes about 200 MB of kernel log to the card before the adapter gives up. A different failure, the adapter
  reporting `command 0x1003 tx timeout` at boot, is not covered by this fix.
- **A second user account got no hardware video.** On 4.0, add the account to the `video` group
  (`sudo usermod -aG video NAME`, then log in again).

---

## 2.0.x — the retired line (history, unchanged)

## VID-1: Chromium-family browsers flicker; Firefox doesn't — so Firefox is the default

**Status:** two causes found; one fixed in 2.0.3, one is the GPU driver · **Severity:** cosmetic · **Affects:** Chromium, Chrome

This was two different faults that looked like one, which is why every single flag "almost" fixed it:

1. **Typing / text-field flicker — fixed in 2.0.3.** It only appeared when mutter put the browser's
   buffer straight onto a hardware plane (direct scanout). 2.0.3 composites those surfaces
   instead (`/etc/environment.d/60-pidesktop-mutter.conf`, `MUTTER_DEBUG=disable-direct-scanout`).
   Measured on hardware 2026-08-27; the split was confirmed 2026-09-22 when the same browser ran
   clean on a stack that composites by default. Cost: one extra composite pass for fullscreen
   windows. Delete the file to get direct scanout back.
2. **Thumbnail / image flicker — not fixable on this stack.** Modern Chromium renders through
   ANGLE (mandatory since ~M117), and ANGLE on panfork Mesa 23 mis-presents partial updates. The
   same Chromium on the ARM blob driver is clean, so it is the GL driver, not the browser and not
   the kernel (the kernel logged nothing during 30 s of reproduced flicker, and Chromium 114 was
   clean on the same kernel where 132 flickered).

**What we did about it:** Firefox is the default — Gecko/WebRender doesn't use ANGLE, so it's
flicker-free *and* hardware-decodes video. **Chrome ships flicker-free by default** (GPU compositing
off, which also means no hardware video in that launcher — 4K60 VP9 there is CPU decode). A second
launcher, **"Google Chrome (Hardware Video)"**, runs with GPU compositing and VA-API decode (see VID-4)
and shows (2) on image-heavy pages. Chromium 153 runs the hardware-video way and shows (2) too. The
cure for (2) is a different GL driver, which is what the successor image uses — see *Final release*.

---

## VID-2: AV1 is software-decoded in browsers

**Status:** won't fix on this stack · **Severity:** performance

The browser hardware paths (rkmpp V4L2 and our VA-API driver) carry H.264, VP8 and VP9 — no AV1.
YouTube increasingly serves AV1; if a 4K video pins your CPU, check *Stats for nerds* for `av01`.

**Workaround:** an extension that blocks AV1 (enhanced-h264ify, tick only "Block AV1") keeps
streams on the hardware decoder. The RK3588's AV1 block is real — the ffmpeg-rockchip stack can
use it — but no browser path reaches it on this kernel.

---

## VID-3: 10-bit video at 4K60 is not yet smooth in Firefox

**Status:** open, next driver phase · **Severity:** performance (10-bit 4K60 only)

As of 2.0.2, 10-bit HEVC and VP9 Profile 2 are hardware-decoded and displayed zero-copy in
Firefox and mpv (see *Fixed in v2.0.2*). One cost remains: the driver still repacks every
10-bit frame from the video engine's packed format to P010 on the CPU. That fits 4K at 30 fps
(4K Main10 features play in hardware end to end) and 1080p at any rate; at 4K **60** it can
stutter. Moving that step to the RGA hardware is measured at under 5 ms per 4K frame and is
the next driver phase. 8-bit content is unaffected.

Also expected, not a bug: HDR (PQ/BT.2020) files look pale in Firefox because Firefox on Linux
does no HDR tone mapping, whichever decoder produced the pixels. mpv tone-maps them correctly.

---

## VID-4: 10-bit HEVC in Chrome/Chromium is not hardware-decoded; 10-bit VP9 is

**Status:** partly fixed in 2.0.3 · **Severity:** performance · **Affects:** Chrome 153 (Hardware Video launcher), Chromium 153

2.0.3 moves Chromium from the V4L2 plug-in lane (132) to the same VA-API lane as Chrome and
Firefox (xtradeb 153). Measured on hardware: HEVC 8-bit, H.264 and **VP9 Profile 2 (10-bit) at
4K60** decode on the VPU in both browsers. HEVC Main10 is the exception: Chromium's own policy
does not attempt hardware HEVC 10-bit on Linux, so those files fall back to software or, in
Jellyfin, to a transcode. Firefox and mpv play HEVC Main10 in hardware, zero-copy.

---

## BOOT-2: On the very first boot, ssh takes about four minutes to come up

**Status:** fixed in 2.0.3 · **Severity:** first boot only

The image ships without ssh host keys (correct: every install gets its own), and a service
generates them on first boot. sshd starts before that finishes, fails, and systemd backs off
("start request repeated too quickly") until the keys exist, then it starts and stays up. On
image 5's first boot that window was 17:47 to 17:52; the second boot had zero failures. If you
install headless and ssh refuses at first, wait five minutes before assuming the worst. 2.0.3
makes key generation a hard prerequisite of sshd (the 2.0.1 unit only ordered itself `Before=`,
which socket-activated sshd ignored).

---

## BOOT-1: First boot is busy for a couple of minutes

**Status:** open · **Severity:** cosmetic

First boot runs the one-time setup and indexing. One systemd unit (`oem-config`) reports
"failed" on that first boot as it tears itself down — it's gone by the second boot, which comes
up with **zero failed units**. Give it a few minutes once; it does not recur.

---

## GPU-1: Rare GPU driver crash under heavy compositing

**Status:** 2.0.x history; possibly fixed in 4.x · **Severity:** rare but disruptive

The vendor Mali kernel driver (`kbase`) has a use-after-free on GPU-context teardown that can
crash the desktop session. Observed once on 2.0.x, recovered on its own. The 4.x and 5.0 kernels carry the vendor fix
"MALI: bifrost: Fix kctx kobj UAF" (Rockchip, June 2025); whether that is the same crash was not proven, and it
has not been seen on 4.x or 5.0. The permanent fix is mainline's Panthor driver.

---

## Fixed after v2.0.2, in the recipe only (never released — the line was retired first)

**v2.0.2 is the last published Pi Desktop image on this base.** The fork's final commit carries the
fixes below for anyone who builds it (`./build.sh --board=orangepi-5b --suite=noble --flavor=desktop`);
none of them was baked into a released image.


- **VID-1 (1)**: the Chromium typing/text-field flicker — mutter composites browser surfaces instead
  of direct-scanning them out.
- **Hardware video in Chrome and Chromium** (VID-4): a new "Google Chrome (Hardware Video)" launcher
  with the VA-API flag set plus a render-node override (the NPU registers as a second render node and
  Chrome picked it); the default Chrome launcher stays flicker-free. Chromium moves to xtradeb 153 on
  the same VA-API lane. HEVC 8-bit, H.264 and 10-bit VP9 at 4K60 measured on the VPU in both.
- **Ethernet dead after a long sleep** (kernel): `stmmac_resume()` started phylink before the MAC
  reset, so the Motorcomm YT8531 PHY came up with a corrupt advertisement (ANAR 0x0de0) and never
  linked. Backported the upstream reorder plus a PHY re-init on resume; 7/7 long-sleep wakes clean at
  1 Gbps on hardware (2026-09-08). Merged into Armbian's vendor kernel from our report the next day.
  *Suspend itself stays masked in this release* — the sleep-capable device tree it was soaked with
  was not baked in time, and shipping suspend without it would be untested. The fix is in the
  kernel for anyone who enables sleep by hand.
- **Bluetooth SCO use-after-free** (CVE fix that had been reverted in 1.x for a build conflict):
  re-applied, open-coded for this kernel. Kernel 6.1.0-1027.27 build of 2026-09-08.
- **BOOT-2**: sshd (service and socket) now hard-depends on the host-key generation unit, so it
  cannot start before the keys exist — a fresh install answers ssh on the first boot.
- **Video driver v2.1.5**: surfaces described by their created bit depth until decoded (fixes the
  "garbled, then green" 10-bit start in VA-API Chromium builds); libva finds the driver on
  Panthor/Panfrost stacks without `LIBVA_DRIVER_NAME`.
- **mpv**: `video-sync=display-resample` — 4K60 zero-copy went from 605 dropped frames in 900 to 0.
- **AP6275P Bluetooth**: the boot-race fix and the coexistence timing values, unchanged since 1.0,
  now documented as the canonical set (they were nearly lost in the successor image).

Not done, and now closed with the release: the RGA repack for 10-bit at 4K60 in Firefox (VID-3),
real 10-bit in the Chromium plug-in (VID-4), the ARMED-orange mpv icon.

---

## Final release — retired at v2.0.2

**Pi Desktop on Joshua Riek's `ubuntu-rockchip` is retired. v2.0.2 is its last image.** That project
is archived upstream; this fork kept it alive for the Orange Pi 5B for a year and goes out working:
4K, hardware video in both browsers, Bluetooth that survives WiFi, a kernel patched by hand for the
CVEs that mattered to a desktop. Thank you, Joshua — none of this existed without the base you built.

The successor is **Pi-Desktop 3.0** on the Armbian build framework: Ubuntu 26.04, GNOME 50, and
Rockchip's vendor kernel as Armbian tracks it (6.1.172 at the time of writing, against 6.1.75 here).
That trades a hand-maintained kernel for one that inherits a hundred stable releases of fixes — the
Ethernet-after-sleep fix from this fork is already in it, merged upstream — and Mesa panfork for the
ARM GL driver, which is what makes Chromium flicker-free there. What it does not do yet: Firefox 8-bit
video in hardware (the ARM driver lacks a two-channel 8-bit import format), and 4K@120 as a default.
Follow it in this organisation's repositories when it leaves test.

## Scope and horizon

Pi Desktop 2.x is built on the **vendor 6.1 BSP kernel** (6.1.75 base), because that is what did
4K@120 and hardware video on this SoC when the line started. The vendor line continues in
Pi-Desktop 3.0 on Armbian's much newer drop of the same kernel; the mainline world (Panthor, current
Mesa, merged RK3588 decoders) remains the long-term destination and is where VID-1 (2), VID-4 and
GPU-1 all fall at once.

---

## Fixed in v2.0.2

*Release soak: two boots on an Orange Pi 5B, swept against the 2.0.1 journal baseline — zero hand repairs, 0 failed units on the second boot, error-level message count identical to 2.0.1.*

- **HEVC is hardware-decoded — including in the browser.** The driver gained a real HEVC
  bitstream assembler (v2.1.0), verified pixel-identical to software decode; Firefox ships
  with HEVC enabled by policy. A 4K Main10 feature plays in hardware start to finish.
- **10-bit works: HEVC Main10, H.264 High 10 and VP9 Profile 2 are advertised and display
  zero-copy** in Firefox and mpv. The "GPU stack can't render 16-bit" story from 2.0.1 was
  wrong: the driver exported the chroma plane with a mistyped format code ("GR16", which does
  not exist). One byte (driver v2.1.3). Jellyfin's web client direct-plays 10-bit in Firefox
  in hardware; measured, not assumed.
- **H.264 ghosting with B-frames** (broadcast-style streams drifted after the first dozen
  frames): the synthesized PPS hard-coded a reference-count default real encoders don't use.
  Fixed in driver v2.1.2 by learning the value from the stream.
- **Chromium no longer loses its GPU process on 10-bit files** (see VID-4) and now plays 8-bit
  HEVC in hardware: our fork of the libv4l-rkmpp plug-in plus the HEVC flag.
- **Chrome/Chromium with the VA-API decoder ran out of decode surfaces at 4K** (garbled, then
  green). Pool raised, allocation failures now fail cleanly (driver v2.1.4).
- **mpv defaults to zero-copy VA-API** (`hwdec=vaapi,vaapi-copy`); the 10-bit "guard" profile
  from 2.0.1 is gone — it also fired on hardware-decoded 10-bit and quietly converted it to
  8-bit on the CPU.
- **Silent audio after a Bluetooth drop:** the board's unused analog codec (ES8388, silent on
  this kernel) could become the default sink. It is now deprioritized in WirePlumber.
- **Kernel: RGA driver 1.3.13** (from Rockchip's develop-6.1), the newest on any RK3588 image.
- **Leaner:** LibreOffice is Writer and Calc (Impress/Draw and an unused icon theme out,
  ~35 MB); Remmina, Shotwell and btop removed; `iw` added.

## Fixed in v2.0.1

- **Odd-resolution VP9 green screen.** Academy-ratio and other non-standard-width VP9 videos
  (e.g. 2970×2160 film-scan uploads) hardware-decoded to a solid green frame. Root cause: the
  driver exported frames at a 16-aligned stride where the GPU importer expects 64. Fixed in our
  driver fork (v2.0 "Reframe"), with a public reproducer.
- **The driver's codec menu now tells the truth** (see VID-3) — no more green walls from codecs
  that never worked; correct fallbacks instead.
- **Firefox default, flicker-free, hardware-decoded** — with enterprise-policy prefs that survive
  Firefox updates. Chrome scoped to DRM duty (Netflix verified). Vivaldi dropped (its Widevine
  can't legally ship; Chrome bundles its own).
- **mpv 0.38** — window drag-and-drop finally works on Wayland.
- **Betterbird actually installed** — v1.0's mail default pointed at a package that never made it
  into the image. Now real.
- **Pro Updates ships in-image** and reports green out of the box (apt sources moved to https).
- **A dormant second OS partition no longer appears in the Files sidebar.**
- *(driver nerd note)* `vaDeriveImage` used to return an empty buffer, so every "copy-back"
  video path silently produced black/zeros. It now fails honestly and clients use the working
  path instead.

## Reporting

Found something not listed here? [Open an issue](../../issues) — include which board (Orange Pi 5 or 5B) and its revision, how
you installed (SD / eMMC / NVMe), your monitor's resolution and refresh rate, and `uname -a`.
If it's video-related, a screenshot of `about:support` (Firefox) or `chrome://gpu` is worth a
thousand words.
