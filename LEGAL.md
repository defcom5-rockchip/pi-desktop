# Legal notes

**This is a summary, not legal advice.** It says what Plaid Pi is made of, under which terms, and where the
source is. If something here is wrong or missing, [open an issue](../../issues).

## Names and trademarks

Plaid Pi (until 5.0 called Pi-Desktop) is an independent project by defcom5-rockchip. The source and recipe repositories, and the package, service and file names inside the image, keep the pi-desktop / pidesktop name internally. It names other projects and companies only to say what
it is built from or runs on (nominative use). None of them is affiliated with Plaid Pi or endorses it.

- **Plaid** in Plaid Pi is the pattern, after the tartan logo. Plaid Pi is not affiliated with Plaid Inc. or any other
  company of that name.
- **Ubuntu** is a trademark of Canonical Ltd. Plaid Pi is built from Ubuntu 26.04 packages and keeps Ubuntu's
  package identity (`ID=ubuntu`) so that Ubuntu tooling and PPAs keep working. It is not Ubuntu, and Canonical has
  not reviewed or approved it. **Ubuntu Pro** is Canonical's subscription service; Pro Updates names it to report
  what the Ubuntu Pro client lists, and is not affiliated with or endorsed by Canonical.
- **Armbian** is a trademark of the Armbian project. Plaid Pi is built with the Armbian build framework and uses
  Armbian's kernel branch and board-support packages as its base. It is not an Armbian image and does not use
  Armbian's logo.
- **Rockchip** and **RK3588** are marks of Rockchip Electronics Co., Ltd., the maker of the SoC, whose kernel
  branch, media libraries and boot binaries are used.
- **Arm** and **Mali** are marks of Arm Limited. The 6.0 (GNOME) image ships Arm's Mali user-space driver under Arm's
  licence (below); the 6.5 to 9.0 (KDE) images run Mesa's open driver and ship none of it. Plaid Pi does not use Arm's
  or Mali's marks to promote itself.
- **Orange Pi** is a mark of Shenzhen Xunlong Software Co., Ltd., the maker of the Orange Pi 5, 5B and 5 Plus that Plaid Pi
  targets. Plaid Pi is not made or endorsed by Xunlong.
- **Raspberry Pi** is a trademark of Raspberry Pi Ltd. **Plaid Pi is not a Raspberry Pi product.** It does not
  run on Raspberry Pi boards and has nothing to do with "Raspberry Pi Desktop".
- **Google Chrome** (Google LLC), **Firefox** and **Thunderbird** (Mozilla Foundation), **LibreOffice** (The Document
  Foundation), **GIMP**, **Inkscape** and **VSCodium** (their respective projects) are offered as first-click
  installers that download each program from its own repository. Plaid Pi does not ship them and uses their
  names only to label the installer. **VS Code** and **Microsoft** are marks of Microsoft Corporation; VS Code is
  not offered. For Firefox, Plaid Pi ships one small library of its own, libpidesktop-ffmali (LGPL-2.1-or-later),
  which its Firefox launcher loads so the unmodified Firefox can use the hardware video decoder with the Mali driver;
  it is not part of Firefox and is not made or endorsed by Mozilla.
- **Chromium** in the image is the xtradeb team's build of the open-source Chromium browser from their Launchpad
  PPA.
- ***Play with mpv*** (9.0) is Plaid Pi's own extension for Chrome and Chromium; it is not related to the Chrome Web
  Store extension of the same name. **mpv**, **yt-dlp** and **Deno** are their projects' programs: the image carries
  yt-dlp unmodified, and Pro Updates downloads Deno from Deno's own release. None of these projects is affiliated with
  Plaid Pi.
- **GNOME** is a trademark of the GNOME Foundation. **KDE** and **Plasma** are trademarks of KDE e.V. **Linux** is a
  registered trademark of Linus Torvalds.

## How the image is built

**Built on Armbian, by hook.** Plaid Pi images are built from pinned Armbian build-framework inputs. Armbian owns
the RK3588 boot chain: U-Boot, partition layout, kernel branch, device trees, modules, firmware, board-support
packages and the first-boot filesystem resize. Plaid Pi changes the kernel there: from 5.0 it merges upstream stable
fixes into Armbian's branch and applies its own and other people's patches (each names its author) through Armbian's
`userpatches` mechanism, all published with the source. Everything else is a userspace layer
applied through Armbian's late image hook, `customize-image.sh`, and every line of it is in the recipe repository.
There is no default user: the first boot creates yours. The image is built with Armbian's default root password, 1234.
On 4.0 to 7.5 it stays unless you set a new one when the first boot asks; from 8.0 the first boot replaces it with
yours or, after two empty answers, locks root when the setup is finished
([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password) has the exceptions). From 7.0 each board
makes its own SSH keys and self-signed certificate. Each board of 6.0 to 9.0 makes its own machine ID, except on 8.0
and 8.5 ([SYS-7](KNOWN-ISSUES.md#sys-7-every-board-written-from-the-same-image-has-the-same-machine-id-80-and-85)).

## Licence of Plaid Pi's own work

- **Code** — the recipe (build config, customize script, overlay scripts, systemd units, polkit actions, udev
  rules), the first-click installers, the screensaver daemon, the Files add-on, the Bluetooth and audio services,
  the package build scripts and, from 9.0, *Play with mpv* and the mpv script for 4K and HDR video — is
  **GPL-3.0-or-later** ([LICENSE](LICENSE)). So is the guide "Playing DVDs and
  Blu-rays" (from 7.0; its source is `userpatches/docs/playing-discs.html` in the recipe). Plaid Pi's patches to other projects carry the
  licence of the files they change (kernel: GPL-2.0-only, GPL-2.0-or-later, or a choice between GPL and MIT,
  depending on the file; mpv: LGPL-2.1-or-later).
- **Pure Audio** (from 7.0) — the headless music mode: its player and phone page, the `pure-audio` command, its tune
  script, systemd units and polkit rule, and its guide ("Pure Audio Guide.pdf") — is **MIT**, by the Plaid Pi maintainer.
  The licence text is next to its sources in the recipe (`userpatches/overlay/pidesktop/pure-audio/LICENSE`) and in the
  image (`/usr/local/lib/pure-audio/src/LICENSE`).
- **Artwork** — the Plaid wallpaper, the penguin-drop screensaver video (the script that renders it is not in the
  recipe), the tartan Plaid Pi logo and the installer icons — is **CC BY-SA 4.0**. Attribution: "Plaid Pi artwork by
  defcom5-rockchip, CC BY-SA 4.0".
- Everything else in this repository is under [LICENSE](LICENSE) unless a file says otherwise.

## Complete corresponding source

A Plaid Pi image is mostly other people's free software. For every copyleft component that Plaid Pi builds
or changes, the complete corresponding source — including the scripts that control compilation and
installation — is published at the places below.

| Component | Version (9.0, the Orange Pi 5 Plus KDE image; Plaid Pi 9.0 for the Orange Pi 5B and 5 carries the same builds, with the 5B's U-Boot; 8.5, 8.0, 7.5, 7.0, 6.5, 6.0, 5.5, 5.0 and 4.0 where noted) | Licence | Source |
|---|---|---|---|
| Linux kernel | 9.0: `6.1.191-vendor-rk35xx`: 8.5's tree (`ea135f2`) and the recipe's 42 patches, numbered 0001–0045 (8.5's 41 plus the `r8169` Ethernet driver's ring clean-up freeing every entry's packet, 0045), built with the `vgem` module. 8.5: `6.1.191-vendor-rk35xx`: 8.0's tree (`ea135f2`) and the recipe's 41 patches, numbered 0001–0044 (8.0's 40 plus a read barrier in the transmit clean-up of the `r8169` Ethernet driver, 0044), built with the `vgem` module. 8.0: `6.1.191-vendor-rk35xx`: 7.5's tree (`ea135f2`) and its 40 patches, built with the `vgem` module (`CONFIG_DRM_VGEM=m`) for the video driver's AV1 fence. 7.5: `6.1.191-vendor-rk35xx`: 7.0's tree (`ea135f2`), plus the recipe's 40 patches, numbered 0001–0043 (7.0's 37 plus three GPU fixes: the devfreq resume-frequency fix from upstream, 0041, the Panthor devfreq clock guard, 0042, and the Panthor GPU cooling map, 0043). 7.0: `6.1.191-vendor-rk35xx`: 6.5's tree (`ea135f2`), plus the recipe's 37 patches, numbered 0001–0040 (6.5's 25 plus the Orange Pi 5 Plus eMMC pins, 0029, eight USB xHCI isochronous error-recovery fixes, 0030–0037: seven backported from mainline 6.11 to 6.15, one for 6.1, and the fan driver and Orange Pi 5 Plus fan table, 0038–0040). 6.5: `6.1.191-vendor-rk35xx`: the Armbian commit below merged with upstream stable v6.1.189 and then v6.1.191 (merge `adcf1751`, vendor-driver interface fixes `ea135f2`), plus the recipe's 25 patches, numbered 0001–0028 (6.0's set plus the Orange Pi 5 Plus display clock, the bcmdhd adaptation to 6.1.191, the upstream stmmac statistics fix, three upstream Bluetooth MGMT fixes, the HDR max-bpc/passthrough hooks, the ext4 buddy-cache NULL fix and the revert of Rockchip's extra p2p Wi-Fi interface). 5.0, 5.5 and 6.0: `6.1.189-vendor-rk35xx`: Armbian `rk-6.1-rkr7.2` (armbian/linux-rockchip `44bbd021d7808cab93d1f2d64c1f092038257576`) merged with upstream stable v6.1.189 (merge `7b6195db`, vendor-driver interface fixes `f3411423`), plus the recipe's 16 patches, numbered 0001–0017 (the display, Wi-Fi and Bluetooth fixes, two Wi-Fi build fixes and Armbian's three rtw88 Wi-Fi patches); Armbian's build also adds its out-of-tree Wi-Fi drivers. 4.0: 6.1.172, the same Armbian commit plus 11 Plaid Pi patches. Who wrote which patch: [Kernel patches by release](#kernel-patches-by-release), below | GPL-2.0-only | [defcom5-rockchip/linux-rockchip](https://github.com/defcom5-rockchip/linux-rockchip): tag `pi-desktop-9.0` (9.0: the same commit, `ea135f2`, as `pi-desktop-8.5`, `pi-desktop-8.0`, `pi-desktop-7.5`, `pi-desktop-7.0` and `pi-desktop-6.5`; the patches are applied from the recipe at build time), tag `pi-desktop-8.5` (8.5: the same commit; likewise), tag `pi-desktop-8.0` (8.0: the same commit; likewise), tag `pi-desktop-7.5` (7.5: the same commit; likewise), tag `pi-desktop-7.0` (7.0: the same commit; likewise), tag `pi-desktop-6.5` (6.5: the 6.1.191 merge, `ea135f2`; the patches are applied from the recipe at build time), tag `pi-desktop-5.0` (5.0–6.0, the 6.1.189 merge plus the in-tree patches as commits), tag `pi-desktop-4.0` (4.0); all patches also in the recipe (`kernel/`, including the fix for the Armbian-added drivers, which exist only inside Armbian's build); the Armbian-added drivers come from the Armbian build framework (`lib/functions/compilation/patch/drivers_network.sh`) |
| U-Boot | Armbian's build of [radxa/u-boot](https://github.com/radxa/u-boot) branch `next-dev-v2024.10`, commit `39cd993e5d6296635438e84f4576b3a9bf76f86e`, unmodified by Plaid Pi (package `linux-u-boot-orangepi5b-vendor`; `linux-u-boot-orangepi5-plus-vendor` on the 5 Plus) | GPL-2.0-or-later | that repository and commit; Armbian's build configuration in [armbian/build](https://github.com/armbian/build) |
| The recipe | Armbian `userpatches/`: `config-pidesktop3.conf`, `customize-image.sh`, `overlay/`, `kernel/`, `bootenv/`, package build scripts. Plaid Pi's files there are GPL-3.0-or-later unless this page gives a different licence for them ("Licence of Plaid Pi's own work" above, and the other rows of this table). Other people's files in the repository keep their own licences: the recipe's SOURCES.md lists them under "Third-party files in this repository" | GPL-3.0-or-later and others (see left) | [defcom5-rockchip/pi-desktop-recipe](https://github.com/defcom5-rockchip/pi-desktop-recipe) |
| gnome-control-center | `1:50.3-0ubuntu0.2+pd3.4` (4.0: `+pd3.3`) — Ubuntu's source plus one patch (the Screensaver group in Power) | GPL-2.0-or-later | Ubuntu source package `1:50.3-0ubuntu0.2`; `pidesktop-power-screensaver.patch` and the build script `rebuild-settings.sh` in the recipe (`gcc/`) |
| Rhythmbox | `3.5.1-1~pd3` — the GNOME 3.5.1 release tarball, one patch (prefer the dark theme), one package replacing Ubuntu's split packages | GPL-2.0-or-later | the GNOME tarball (SHA-256 recorded), `0001-prefer-dark-theme.patch` and `build-rhythmbox-deb.sh` in the recipe (`rhythmbox/`) |
| PipeWire / WirePlumber | 7.0 to 9.0: `1.6.12-1~pd66` / `0.5.18-1~pd55` — upstream PipeWire 1.6.12 on Debian's `1.6.9-2` packaging, Debian's CVE-2026-14330 patch kept. 5.5 to 6.5: `1.6.10-1~pd55` / `0.5.18-1~pd55` (5.0: `1.6.9-2~pd31` / `0.5.17-1~pd31`) — upstream PipeWire 1.6.10 on Debian's `1.6.9-2` packaging (with Debian's CVE-2026-14330 patch, which 1.6.10 does not contain) and Debian's WirePlumber source package `0.5.18-1`, rebuilt for Ubuntu 26.04 arm64 | MIT | the source packages (`.dsc`, `.orig` tarball, `.debian.tar.xz`) published with the 7.0, 7.5, 8.0, 8.5 and 9.0 releases (PipeWire 1.6.12 and WirePlumber) and the 5.5 release (1.6.10); Debian's packaging at salsa.debian.org/utopia-team |
| rockchip-vaapi | `7.5.0-1` (Number Nine "Ticket to Ride", tag `v7.5.0`; 8.5: `5.5.0-1` ("Imagine 128"); 8.0: `5.0.0-1`; 7.5: `4.5.0-1`; 6.0 to 7.0: `4.0.0-1`; 5.x: `3.5.0-1`; 4.0: `2.2.0-1~pd3`) — Plaid Pi's VA-API driver for the Rockchip video engine, a fork of Eduardo García-Mádico Portabella's rockchip-vaapi (both hold copyright); it carries GStreamer's AV1 bit writer (Intel, LGPL-2.0-or-later) in `src/av1/` | LGPL-2.1-or-later | [defcom5-rockchip/rockchip-vaapi](https://github.com/defcom5-rockchip/rockchip-vaapi), release [v7.5.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v7.5.0) (8.5: [v5.5.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.5.0); 8.0: [v5.0.0](https://github.com/defcom5-rockchip/rockchip-vaapi/releases/tag/v5.0.0)) |
| libpidesktop-ffmali (5.0) | `1.1` — library Plaid Pi's Firefox launcher loads so the unmodified Firefox can use the hardware video decoder with the Mali driver | LGPL-2.1-or-later | `/usr/share/pi-desktop/firefox/` in the image; source, build script and test in the recipe (`userpatches/overlay/pidesktop/firefox/ffmali/`) |
| mpv | 8.5 and 9.0: `0.42.0-1~pd6` (`~pd4` plus upstream mpv pull request 18767 as two commits and Plaid Pi's `--vo=dmabuf-wayland` fix: five patches). 6.5 to 8.0: `0.42.0-1~pd4` (mpv and libmpv2: upstream mpv 0.42.0 on Ubuntu's packaging with the two Mali patches, DVD-Audio enabled, the native PipeWire output and Plaid Pi's `mpv.conf` as the conffile). Both come with libplacebo `7.387.0-1~pd2` (LGPL-2.1-or-later; Debian experimental's packaging without libdovi) and libdvdread `7.1.1-1~pd1` (GPL-2.0-or-later; Debian sid's packaging) — the three source packages are published with the 6.5, 7.0, 7.5, 8.0, 8.5 and 9.0 releases (8.5 and 9.0 with mpv `~pd6`) and the build kit is `userpatches/backports-2026-11/` in the recipe. 6.0: `0.41.0-2ubuntu4+pd3` (5.5: `+pd2`, 5.0: `+pd1`; the image installs the mpv package; libmpv2 is built from the same source) — Ubuntu's mpv source package `0.41.0-2ubuntu4` plus two patches (integer-format and refused video plane imports; a precision fix in `vo=gpu`'s integer-texture pass), Plaid Pi's `/etc/mpv/mpv.conf` (from 5.5 with a larger cache for network files; from 6.0 the decoder applies AV1 film grain — `+pd3` is `+pd2`'s binaries repacked with that file), PipeWire audio output off | mpv GPL-2.0-or-later; as built (linked with libcdio, GPL-3.0-or-later) conveyed under GPL-3.0-or-later; the patches LGPL-2.1-or-later | the patched source package (`.dsc`, Ubuntu's `.orig.tar.gz`, our `.debian.tar.xz`) published with the 6.0 release; patches and `build-mpv-deb.sh` in the recipe (`mpv/`) |
| GStreamer | 6.5 to 9.0: `1.28.9-0ubuntu0~pd1` — core, base, good, bad, ugly and libav (27 runtime packages): upstream 1.28.9 on Ubuntu 26.04's 1.28.2 packaging, built by the recipe's `backports-2026-11/` kit; the six source packages are published with the 6.5, 7.0, 7.5, 8.0, 8.5 and 9.0 releases. gst-plugins-good in 5.0, 5.5 and 6.0: `1.28.2-2ubuntu0.4+pd1` (gstreamer1.0-plugins-good, -gtk3, -pulseaudio) — Ubuntu's source plus upstream commit `ef0f9938` by Sebastian Dröge (flacparse: resync after a seek) | LGPL-2.1-or-later | Ubuntu source package `1.28.2-2ubuntu0.4`; the patch and `build-gst-plugins-good-deb.sh` in the recipe (`gst-plugins-good/`); the patched source package is published with the 5.0 release |
| librockchip-mpp (Rockchip MPP) | `1.5.0+git20260805.a8b19653+ds-0ubuntu1~rk1+pd36` (librockchip-mpp1, librockchip-mpp-dev, librockchip-vpu1; 6.0 to 7.5: `+pd35`, 5.5: `+pd34`, 5.0: `+pd33`, 4.0: `+pd31`) — Rockchip MPP snapshot `a8b19653` (2026-08-05) on Yi Ding's (yisding) `~rk1` Ubuntu packaging, with its VP9 presentation-queue fix, rebuilt for 26.04, plus thirteen patches, twelve for AV1 and one for VP9; nine are Plaid Pi's. For AV1: a padding-OBU tile-offset fix and the deferred reference refresh that rockchip-vaapi uses since 3.5.0 (two added exported functions, soname unchanged); from 6.0, hardware film-grain synthesis switched on, nyanmisaka's one-line fix, which lukaszsobala posted in [rockchip-linux/mpp#974](https://github.com/rockchip-linux/mpp/issues/974) and Rockchip merged as `9b56348c`; from 8.0, Plaid Pi's tile-data skip (the parser steps over each tile's data in one step, so the decoder is not left idle before large frames), two of Rockchip's own AV1 fixes by Yanjun Liao, for a heap overflow in the Dolby Vision metadata parser (`c1ce7e1a`, [rockchip-linux/mpp#971](https://github.com/rockchip-linux/mpp/issues/971)) and for legacy HDR metadata filled when HDR metadata is off (`122235c7`), and UtsavBalar1231's pull request [rockchip-linux/mpp#1011](https://github.com/rockchip-linux/mpp/pull/1011), which passes the operating point to the hardware as is (an out-of-bounds read on layered streams). For VP9: the frame label wraps within 1..0xffff on every SoC, so RK3588 decodes VP9 on both cores with MPP's default number of frames in flight, in the form Rockchip's reviewer asked for in [rockchip-linux/mpp#976](https://github.com/rockchip-linux/mpp/pull/976), accepted by that reviewer | Apache-2.0 (no source obligation; offered anyway) | upstream [rockchip-linux/mpp](https://github.com/rockchip-linux/mpp) at `a8b19653`; the patches (`debian/patches/0001`–`0013`) and the packaging in the source package published with the 8.0, 8.5 and 9.0 releases (the `+pd35` one with 6.0 to 7.5) and as the [pd36 release](https://github.com/defcom5-rockchip/mpp/releases/tag/pd36) of defcom5-rockchip/mpp, and in the recipe's SOURCES.md |
| librga | `2.2.0+git20260725.26a50ef-0ubuntu1~rk1` — librga fork at `26a50ef`, rebuilt for 26.04 | Apache-2.0 (no source obligation) | the librga fork at `26a50ef`, see the recipe's SOURCES.md |
| libmali-hook shim | the GPL part of the libmali package (`hook/*`), patched so Firefox's graphics probe passes (`EGL_EXT_device_query`) | GPL-2.0-or-later | `0001-libmali-hook-EGL_EXT_device_query-shim-for-Firefox-gfxtest.patch` in the recipe (`overlay/pidesktop/gpu/`); upstream: `hook/` on the `libmali` branch of [JeffyCN/mirrors](https://github.com/JeffyCN/mirrors/tree/libmali) (the package's own homepage, github.com/rockchip-linux/libmali, is no longer there). Which commit of that branch the shipped hook was built from is not recorded; the patch applies to the hook sources of the 1.9 package |
| Pro Updates | 9.0: `2.0.0` (1.5.0 plus the section that offers and installs yt-dlp nightlies and Deno, with the yt-dlp signing key and the Deno checksums it pins); 5.0 to 8.5: `1.5.0` — the update window, its command-line tool and root helper (`pro-updates`, `pro-updates-gui`, `/usr/libexec/pro-updates/pro-updates-helper`), with its own icon | GPL-3.0-or-later | [defcom5-rockchip/pro-updates](https://github.com/defcom5-rockchip/pro-updates), tag `v2.0.0` (5.0 to 8.5: `v1.5.0`); the `.deb` carries its copyright file |
| yt-dlp (9.0) | the nightly build `2026.12.18.232715` from [yt-dlp/yt-dlp-nightly-builds](https://github.com/yt-dlp/yt-dlp-nightly-builds), unmodified (`/usr/local/bin/yt-dlp`; Pro Updates replaces it with newer nightlies); it bundles yt-dlp-ejs 0.9.0, which carries astring 1.9.0 and meriyah 7.4.2 | The Unlicense; yt-dlp-ejs: the Unlicense; astring: MIT; meriyah: ISC (their notices are inside the file, `yt_dlp_ejs/yt/solver/lib.min.js`) | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) at commit `5069ada7332af7fa0f9ac3c770f402489621cbd7`; the file itself is a build input in the recipe's `inputs-9.0` release, with its signed checksum list. Deno, which Pro Updates offers for YouTube, is not part of the image: Pro Updates downloads it from Deno's own release |
| Plaid Pi services and scripts | screensaver daemon, first-click installers, hostname prompt, OUT1 and headphone-follow services, Bluetooth hciattach/sentinel, Files add-on, os-release keeper; 5.0: Killswitch (mount list and stale-mount detach) and the Plaid Panel top-bar extension; 5.5: Network Drive (window, root helper, polkit action, Files menu entry); 6.5: Cinemosk (the picture-settings app `cinemosk`, its mpv script `pidesktop-cinema.lua` and the disc player `cinemosk-play`), the Dolphin service menus; from 7.0: the guide "Playing DVDs and Blu-rays" (`/usr/share/doc/pi-desktop/Playing-DVDs-and-Blu-rays.pdf`, linked into each new account's Documents folder); 9.0: the mpv script that picks the output for 4K and HDR video (`/etc/mpv/scripts/pidesktop-fastvo.lua`, KDE edition) and *Play with mpv* 1.5.0 (the Chrome and Chromium extension, `/usr/share/pi-desktop/chrome/play-with-mpv.crx`, a zip of its source behind a signed header, and its native-messaging host, `/usr/libexec/pi-desktop/play-with-mpv-host`) | GPL-3.0-or-later | the recipe overlay (*Play with mpv*: `overlay/pidesktop/play-with-mpv/`; the signed CRX is a build input in the recipe's `inputs-9.0` release); the guide's source is `userpatches/docs/playing-discs.html` in the recipe |
| Armbian's first-login script | `/usr/lib/armbian/armbian-firstlogin` from Armbian's `armbian-bsp-cli` package, edited when the image is built: the computer-name question, the time-zone menu, no automatic desktop login, the Wi-Fi radio rule, Pure Audio for the new account and, from 8.0, root's password and the user-name and account-password checks; its header says it was changed | GPL-2.0 (Armbian's build framework) | the script in [armbian/build](https://github.com/armbian/build/blob/1f1ea656b4a875ac27fa9cd0ea6be23e430f34f7/packages/bsp/common/usr/lib/armbian/armbian-firstlogin) at the commit the recipe pins; the edits in the recipe's `customize-image.sh` |
| Pure Audio (from 7.0) | the headless music mode, at the commit recorded in the recipe's `overlay/pidesktop/pure-audio/SOURCE-COMMIT`: its player and phone page (`/usr/local/bin/pure-audio-player`), the `pure-audio` command, its tune script, systemd units and polkit rule (installed for the first account at its first login), and its guide (`/usr/share/doc/pure-audio/Pure-Audio-Guide.pdf`, linked into each new account's Documents folder), by the Plaid Pi maintainer | MIT | the recipe overlay (`overlay/pidesktop/pure-audio/`, with its LICENSE); in the image `/usr/local/lib/pure-audio/src/`; the guide's PDF is a build input in the recipe's `inputs-7.0`, `inputs-7.5`, `inputs-8.0`, `inputs-8.5` and `inputs-9.0` releases (8.5 and 9.0: the 8.0 guide with one more troubleshooting row) |
| The Plaid look for Plasma (6.5 to 9.0, KDE images) | the look-and-feel package `org.plaidpi.desktop` and the Plaid Pi Dark colour scheme, derived from KDE's Breeze Dark as Ubuntu 26.04 ships it: the Plaid orange accent, the Plaid wallpaper and Plaid Pi's panel launchers | GPL-2.0-or-later (as Breeze) | the recipe overlay (`kde/look-and-feel/`); the image's `/usr/share/doc/pi-desktop/copyright` |
| Dhruva (the dock, 5.0–6.0 GNOME images; not in the 6.5 to 9.0 KDE images) | 3.1 by NarkAgni, [narkagni/dhruva](https://github.com/narkagni/dhruva) commit `95462d4`, with one Plaid Pi change (`src/core/autohide/EdgeDetection.js`, 2026-10-13: the dock's pressure barrier is rebuilt when the monitor geometry changes), built with the project's own `manage.sh pack` plus its LICENSE file | GPL-3.0-or-later | that repository at that commit; the source tarball of that commit (including the translation sources behind the compiled `.mo` files) and the Plaid Pi change as a patch (`dhruva-plaid-pi-EdgeDetection.patch`) are published with the 5.0 release; `/usr/share/pi-desktop/look/README` records how it was built |
| Plaid icon theme (5.0) | the Adwaita icon theme's folder icons (GNOME Project, adwaita-icon-theme 50.0) recoloured to the Plaid palette, plus 16 px renders | CC BY-SA 3.0 US or LGPL-3.0-only, at your option, as Adwaita | `/usr/share/icons/Plaid` and its COPYING; the recolouring script `/usr/share/pi-desktop/look/make-plaid-icons.sh` |
| Boot splash (Plymouth theme) | `pi-desktop.plymouth`: Plymouth's `spinner.plymouth` as Ubuntu 26.04 ships it, plus the firmware-logo lines of Plymouth's `bgrt.plymouth`. Plaid Pi's edits: the name and description, the fonts, the Plaid colours, the image folder and the watermark position (unused: the build removes the watermark). The centred logo, `bgrt-fallback.png`, is Plaid Pi's (the Artwork row, below). The theme's other pictures are copied unchanged from Ubuntu's spinner theme at build time. The spinner frames and three of the password-prompt pictures (`entry.png`, `lock.png`, `keyboard.png`) are Ubuntu's own, which Ubuntu's packaging installs in place of Plymouth's; the other three (`bullet.png`, `capslock.png`, `keymap-render.png`) are Plymouth's | GPL-2.0-or-later: Plymouth's licence, and the one Ubuntu's `plymouth` package states for its own files | the recipe overlay (`overlay/pidesktop/branding/pi-desktop.plymouth`); Plymouth's files and Ubuntu's pictures are in Ubuntu's `plymouth` source package |
| Artwork | wallpaper, screensaver video, logo, installer icons | CC BY-SA 4.0 | the recipe overlay (`overlay/pidesktop/backgrounds/`, the installer icons, and `…/branding/` except `pi-desktop.plymouth`); the screensaver video is published with the recipe's input releases (`inputs-*`), and the script that renders it is not in the recipe |

Everything not in the table is an unmodified binary package from Ubuntu 26.04 (`ports.ubuntu.com`), the
`xtradeb/apps` and `mozillateam/ppa` PPAs on Launchpad, or Armbian (`apt.armbian.com`, source at
[github.com/armbian](https://github.com/armbian)), at the versions listed in the manifest published with each
release (also `/etc/pi-desktop-manifest.txt` in the image). Their source is available from those archives
(`apt source <package>`). If a source package named here is missing from the recipe repository, open an issue
and it will be added.

### Kernel patches by release

The patches are in the recipe (`userpatches/kernel/rk35xx-vendor-6.1/`), and each file names its author.

| Release | Patches | Plaid Pi's | Armbian's | Upstream fixes, carried as backports |
|---|---|---|---|---|
| 9.0 | 42, numbered 0001–0045 (8.5's 41 and 0045) | 27 | 3 | 12, 8.5's |
| 8.5 | 41, numbered 0001–0044 (8.0's 40 and 0044) | 26 | 3 | 12, 8.0's |
| 8.0 | 40, numbered 0001–0043 (7.5's) | 25 | 3 | 12, 7.5's |
| 7.5 | 40, numbered 0001–0043 | 25 | 3 | 12: 7.0's 11 and 0041 (Arun Iyengar; from the devfreq maintainer's tree, not in a released kernel when 7.5 was built) |
| 7.0 | 37, numbered 0001–0040 | 23 | 3 | 11: 6.5's 4, 0030 (Niklas Neronin) and 0031–0036 (Michal Pecio), from mainline 6.11 to 6.15 |
| 6.5 | 25, numbered 0001–0028 | 18 | 3 | 4: 0022 (Jisheng Zhang), 0023 (Luiz Augusto von Dentz), 0024 (Pauli Virtanen), 0025 (Wang Tao) |
| 5.0, 5.5 and 6.0 | 16, numbered 0001–0017 | 13 | 3: 0012 and 0013 (Patrick Yavitz), 0014 (SuperKali) | none |
| 4.0 | 11, numbered 0001–0011 | 11 | none | none |

0002 was dropped after 4.0, and 0018 and 0019 were never in a release. Armbian's three are its rtw88 Wi-Fi patches: 0012 is
the upstream rtw88 driver as of Linux 6.7.4, backported by Patrick Yavitz, and the driver's authors are named in the
files it adds; 0013 (Patrick Yavitz) brings over a FreeBSD change by Bjoern A. Zeeb (FreeBSD commit `e140d551b786`),
which the patch links; 0014 is by SuperKali, and mainline has the same fix as `58de1f91e033`, by Ping-Ke Shih. Of Plaid
Pi's patches, 0003 is based on jamautt's work in
[Joshua-Riek/ubuntu-rockchip#1326](https://github.com/Joshua-Riek/ubuntu-rockchip/pull/1326), and 0028 reverts a
Rockchip commit.

## Third-party binary components

| Component | What it is | Terms |
|---|---|---|
| Arm Mali user-space driver (6.0 GNOME image only) | `libmali-valhall-g610-g24p0-wayland-gbm` 1.9-1: Rockchip's packaging of Arm's proprietary graphics libraries (OpenGL ES, EGL, Vulkan) for the Mali-G610, plus a GPL-2.0-or-later hook library | Arm's End User Licence Agreement for the Mali userspace driver (LES-PRE-20769, 25 November 2015), reproduced in `/usr/share/doc/libmali-valhall-g610-g24p0-wayland-gbm/copyright` in the image. It allows redistribution with the notices intact and grants no right to use Arm's marks. The driver itself is binary-only; the hook source is `hook/` on the `libmali` branch of [JeffyCN/mirrors](https://github.com/JeffyCN/mirrors/tree/libmali). |
| Rockchip boot binaries | the DDR-initialisation blob and the BL31 binary (Rockchip's build of Arm Trusted Firmware-A; TF-A itself is BSD-3-Clause) embedded in `idbloader.img` and `u-boot.itb`, from Rockchip's `rkbin`, as bundled by Armbian's U-Boot package; on the Orange Pi 5 Plus from 7.0, DDR init v1.24 (`rk3588_ddr_lp4_2112MHz_lp5_2400MHz_v1.24.bin`) and BL31 v1.56 (`rk3588_bl31_v1.56.elf`) from rockchip-linux/rkbin commit `3e288fe8`, supplied by the recipe (`userpatches/rkbin/`, build inputs in its `inputs-7.0`, `inputs-7.5`, `inputs-8.0`, `inputs-8.5` and `inputs-9.0` releases) in place of Armbian's pair | Rockchip's terms. Armbian's pair: the "Binary Software License Agreement" that Armbian's rkbin carries as [`LICENSE.TXT`](https://github.com/armbian/rkbin/blob/98f106532c684c1741c10d027566bfd3662a4698/LICENSE.TXT). The 5 Plus pair from 7.0: the [`LICENSE`](https://github.com/rockchip-linux/rkbin/blob/3e288fe814e059dd06833495f845cab04ac20a5c/LICENSE) file of rockchip-linux/rkbin at commit `3e288fe8`, with a copy in the recipe (`LICENSE` in `userpatches/rkbin/`) and another next to that pair in the `inputs-7.0`, `inputs-7.5`, `inputs-8.0`, `inputs-8.5` and `inputs-9.0` releases, as `rkbin-LICENSE`. `LICENSE.TXT` and `LICENSE` are different texts; read both. |
| Radio and GPU firmware | package `armbian-firmware` 26.11.0-trunk — Armbian's bundle of vendor firmware for many boards (Broadcom/Cypress/Infineon, Realtek and others); 8.5 and 9.0 have the same build of it, from Armbian's firmware repository at commit `316863bc` (2026-12-12), to which the 9.0 build is pinned (the pin is in the recipe, `framework/config/sources/git_sources.json`, which the recipe README's build step copies into the framework checkout). On the Orange Pi 5B the files in use are the AP6275P Wi-Fi/Bluetooth firmware (`fw_bcm43752a2_pcie_ag.bin`, `clm_bcm43752a2_pcie_ag.blob`, `nvram_AP6275P.txt`, `BCM4362A2.hcd`). On the Orange Pi 5 Plus images (6.5 to 9.0) the Panthor GPU driver loads Arm's Mali CSF firmware from this package (`mali_csffw.bin` in `arm/mali/arch10.8/`). On the 5B and 5 with the GNOME images (up to 6.0) the kernel driver for the Mali GPU loads no firmware file; Plaid Pi 9.0 for the 5B and 5 (KDE) uses the Panthor driver and that firmware file, as the 5 Plus images do. On the GNOME images the firmware is built into the kernel, and the `mali_csffw.bin` in `/usr/lib/firmware/` of the 6.0 image belongs to the libmali package (first row of this table) | Proprietary vendor firmware, taken from Armbian's `armbian-firmware` package. From 5.0 on, the package's `LICENSES/` folder under `/usr/lib/firmware/` holds licence texts for some NVIDIA, Qualcomm and Amlogic firmware (the 4.0 image has no such folder); it holds none for the Broadcom files or the Mali CSF file named here. The Mali CSF file the Panthor driver loads is the same file, byte for byte, as the one in linux-firmware, which lists it as redistributable under `LICENCE.mali_csffw_vpu`. Plaid Pi appends three Bluetooth-coexistence parameters to the AP6275P NVRAM text file (diverted, so firmware updates keep them). |
| Widevine (6.0) | Google's DRM module, which streaming services require. Plaid Pi ships none of it: Google Chrome, once the user installs it from Google, brings `/opt/google/chrome/WidevineCdm`; Plaid Pi's Chromium snippet and Firefox launcher only point those browsers at that folder (a hint file in Chromium's profile, two links in Firefox's cache folder). Nothing is copied or redistributed. | Google's terms, as part of the user's Chrome installation |

## Corrections

Corrected in December 2026. Until then:

- This page, the README, the changelog, SECURITY.md and the site called the kernel patch set "the Plaid Pi patches"
  or "Plaid Pi's patches". In 7.5, 15 of the 40 are Armbian's or upstream fixes. The list of 6.5's patches, here and
  in the changelog, counted one of them, the stmmac statistics fix, as a driver adaptation of ours.
- The AV1 film-grain fix was counted among "nine Plaid Pi patches" to MPP. It is nyanmisaka's, posted by lukaszsobala.
- The artwork row put the recipe's whole `branding/` folder under CC BY-SA 4.0. The boot splash descriptor in it is
  Plymouth's, edited, and GPL-2.0-or-later. The same row named a `screensaver/` folder and a generator script that the
  recipe does not have.
- The firmware row said "Each file under its vendor's redistribution terms" and that Armbian's firmware package ships
  no licence texts. From 5.0 on it ships some, and none for the files the row names. The row also named a Mali
  firmware file as in use on the 5B; on the 5B's GNOME images the kernel driver for the Mali GPU has its firmware
  built in.
- The boot-binaries row pointed at rockchip-linux/rkbin for the terms of both pairs of boot blobs. Armbian's pair
  comes with a different Rockchip licence text.
- The recipe's `inputs-7.0` and `inputs-7.5` releases carried an older Rockchip licence text, the one Armbian's rkbin
  has, next to the two 5 Plus boot blobs, as `rkbin-LICENSE.TXT`; the `inputs-7.0` release note called that file
  Rockchip's licence for the two blobs, and the `inputs-7.5` note called it "the rkbin licence". The blobs come from
  rockchip-linux/rkbin, whose `LICENSE` file is a different text; the releases carry that file now, as
  `rkbin-LICENSE`.
- The recipe row gave GPL-3.0-or-later for everything in the recipe. Other people's files there keep their own
  licences.
- This page did not say that rockchip-vaapi is a fork of Eduardo García-Mádico Portabella's driver.
- This page said "Plaid Pi is distributed under the GNU General Public License". The GPL covers part of Plaid Pi,
  not all of it.
- This page said a patch to another package "is under that package's licence". A patch carries the licence of the
  files it changes; for mpv the two differ.
- This page said Plaid Pi's kernel patches are under "the kernel's GPL-2.0-only", and the recipe's README said
  "GPL-2.0 for the kernel". They carry the licence of the files they change: GPL-2.0-only for some files,
  GPL-2.0-or-later for others, a choice between GPL and MIT for others.
- The Mali hook's source link was dead.
- The Plaid icon theme's licence was given as "CC BY-SA 3.0 US or LGPL-3.0", without "only" after the LGPL and
  without "at your option".
- The README, the home page and this page did not say that kernel patch 0003 is based on jamautt's work.
- The GStreamer row named the upstream commit of the FLAC seek fix in 5.0 to 6.0 and not its author, Sebastian Dröge.
- `LICENSE` in this repository was a copy that carried another project's example notice.

The notice inside the 7.0 and 7.5 images, `/usr/share/doc/pi-desktop/copyright`, still calls the kernel patches Plaid
Pi's, still counts the film-grain fix among nine Plaid Pi patches, still says "vendor licences" for the firmware, and
has no paragraph for the Plymouth files. The notice inside the 4.0 image says "vendor licences" too, and has no
paragraph for the Plymouth files either. In all three images the notice also gives GPL-2.0 for the kernel patches. The
corrected notice is in the recipe and goes into images built from it. The 8.0, 8.5 and 9.0 images have it. Its MPP line says "ten
patches" and then lists three more after "plus" (two Rockchip commits and an open pull request); the package has
thirteen in all, nine of them Plaid Pi's. The recipe's release tags (`inputs-7.5` and earlier) keep the old statements
too; the corrected ones are on the recipe's `main` branch and at `inputs-8.0`, `inputs-8.5` and `inputs-9.0`. At the `inputs-7.0` and `inputs-7.5`
tags the recipe also keeps the older Rockchip text, as `userpatches/rkbin/LICENSE.TXT`.

## No warranty

Plaid Pi's own code is under the licences given above. For the part under GPL-3.0-or-later, the GNU General Public
License says (version 3, section 15):

> THERE IS NO WARRANTY FOR THE PROGRAM, TO THE EXTENT PERMITTED BY APPLICABLE LAW. EXCEPT WHEN OTHERWISE STATED
> IN WRITING THE COPYRIGHT HOLDERS AND/OR OTHER PARTIES PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY OF ANY KIND,
> EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS
> FOR A PARTICULAR PURPOSE. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM IS WITH YOU. SHOULD
> THE PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

Section 16 (Limitation of Liability) applies likewise; the full text is in [LICENSE](LICENSE). The same holds for
the image as a whole, to the extent the law allows. Flashing an image can destroy the data on the target device;
read [EMMC-INSTALL.md](EMMC-INSTALL.md) before writing to eMMC.

## Support

Plaid Pi has one maintainer and is maintained on a best-effort basis. Security updates for the Ubuntu packages come
from Ubuntu's repositories for the life of Ubuntu 26.04. The kernel is Armbian's Rockchip vendor tree (merged with
upstream stable 6.1.189 for 5.0–6.0 and 6.1.191 for 6.5 to 9.0 by Plaid Pi); it, the device tree, bootloader and
board-support packages are held in the image and refreshed only with Plaid Pi releases. Plaid Pi's own packages are
updated with releases. There is no guaranteed support period and this is not a commercial product. Problems:
[issues](../../issues); security problems: [SECURITY.md](SECURITY.md).
