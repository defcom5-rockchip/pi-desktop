# Security

## Reporting a vulnerability

Use GitHub's private vulnerability reporting:
**<https://github.com/defcom5-rockchip/pi-desktop/security/advisories/new>**

Please don't open a public issue for something exploitable. Include the image version (`cat
/etc/pi-desktop-release`), how to reproduce it, and what you think the impact is. The same contact is published
machine-readably at <https://defcom5-rockchip.github.io/pi-desktop/.well-known/security.txt>.

## What to expect

One maintainer, best effort. You get an acknowledgement when the report has been read, a fix as a recipe change
and, when it matters, a new image, and an entry in [CHANGELOG.md](CHANGELOG.md) / [KNOWN-ISSUES.md](KNOWN-ISSUES.md)
saying what it was. Credit in the changelog if you want it. There is no bounty, no response-time guarantee and no
embargo process beyond what GitHub's advisory workflow provides.

## Scope

**In scope** — what Plaid Pi adds or changes:

- the kernel: Armbian's Rockchip vendor tree merged with upstream stable 6.1.191 (6.5 to 9.0) or 6.1.189 (6.0), the
  recipe's kernel patches (Plaid Pi's own, and the Armbian and upstream fixes it carries) and Plaid Pi's configuration
  changes;
- the recipe and overlay: services, the first-click installers (key pinning, repository files, the polkit
  actions), polkit rules, udev rules, sshd and apt configuration, the os-release keeper;
- the rebuilt packages: gnome-control-center `+pd3`, Rhythmbox 3.5.1, PipeWire/WirePlumber (PipeWire 1.6.12 `~pd66` in
  7.0 to 9.0), MPP (`+pd36` in 8.0 to 9.0), rockchip-vaapi (7.5.0 in 9.0, 5.5.0 in 8.5), librga, the libmali-hook shim,
  mpv (`0.42.0-1~pd6` in 8.5 and 9.0, `~pd4` in 6.5 to 8.0, with libplacebo `~pd2` and libdvdread `~pd1`; `+pd3` in
  6.0), GStreamer 1.28.9 `~pd1` (6.5 to 9.0) and gst-plugins-good `+pd1` (6.0);
- Cinemosk (6.5): the picture-settings window, its mpv script (it runs inside mpv with the user's rights) and the disc
  player `cinemosk-play`, plus the Dolphin service menus and the KDE look-and-feel package;
- the mpv script that picks the output for 4K and HDR video (`/etc/mpv/scripts/pidesktop-fastvo.lua`, 9.0, KDE
  edition), which also runs inside mpv with the user's rights;
- *Play with mpv* (9.0): the Chrome and Chromium extension and its native-messaging host
  (`/usr/libexec/pi-desktop/play-with-mpv-host`), which starts mpv for one http or https address sent by that
  extension;
- Pure Audio (from 7.0): the `pure-audio` command, its player and phone page (`pure-audio-player`), its tune script, the
  systemd units and the polkit rule that lets the account it is set up for start the four Pure Audio units without a
  password;
- Killswitch (5.0), which detaches a stale network mount with one `umount -f -l` through pkexec and never offers
  the system's own filesystems or your home; the Plaid Panel top-bar extension; the Dhruva dock as configured by
  Plaid Pi (the dock's own code is upstream's apart from one small Plaid Pi change, report its bugs there);
- Pro Updates, the update window, and its root helper (`/usr/libexec/pro-updates/pro-updates-helper`, started with
  pkexec): it can refresh the package lists, upgrade packages, hold packages and release the holds it made, install
  a local `.deb` or the flatpak package, switch named apt sources to https, and restore the browser pin file (which
  also removes the old pin files and drops Armbian's desktop component); from 2.0.0 (9.0) also download and install
  the yt-dlp nightly and Deno in `/usr/local/bin`, after checking the signature or the pinned checksums. Its own
  repository is [defcom5-rockchip/pro-updates](https://github.com/defcom5-rockchip/pro-updates);
- the website.

**Out of scope — report upstream instead:** bugs in unmodified Ubuntu, Armbian, GNOME, Chromium, Rockchip or Arm
components, in Google Chrome, Firefox, Thunderbird, LibreOffice, GIMP, Inkscape and VSCodium (upstream
builds installed on first click), and in yt-dlp and Deno (upstream builds, unmodified). If Plaid Pi's configuration is what exposes an upstream bug, tell us too.

## Security-relevant defaults (5.0; 6.5 to 9.0 where noted)

- **Kernel:** Linux 6.1.191 in 6.5 to 9.0 (7.0 adds patches 0029–0040, 7.5 the GPU fixes 0041–0043, 8.0 the `vgem`
  module, `CONFIG_DRM_VGEM=m`, which the video driver's AV1 fence needs, 8.5 the wired-network fix 0044, 9.0 a guard in
  the same driver's ring clean-up, 0045) and 6.1.189 in 6.0 (upstream stable) merged
  into Armbian's Rockchip vendor tree, with the recipe's patches (Plaid Pi's, Armbian's and upstream fixes). It adds
  Ubuntu's usual hardening: Yama ptrace restrictions, hardened usercopy, slab freelist hardening and randomisation,
  and zeroing memory on allocation. User namespaces stay on, because GNOME's image sandbox needs them. The kernel
  packages are held: kernel fixes arrive only with a new Plaid Pi image, which means reflashing (there is no in-place
  kernel update channel yet).
- **Updates install automatically:** each day apt refreshes its lists and `unattended-upgrades` installs Ubuntu's
  security updates plus new versions of anything installed from the xtradeb and Mozilla Team PPAs and Google's
  repository (Chromium, Firefox, Thunderbird, Chrome …). Armbian's own packages are left out. Armbian's own BSP
  package switches this daily job off; Plaid Pi 5.0 switches it back on (4.0 did not, see below).
- **Armbian's "agentic desktop" stays out** (from 7.0): an apt pin keeps Armbian's Hyprland desktop with its AI-agent panel,
  and the claude-code, codex and grok-cli packages Armbian publishes for it, from being installed from apt.armbian.com.
  Plaid Pi ships none of them; anyone who wants one of those tools can get it from its maker.
- **apt sources use https:** Ubuntu's ports archive and Armbian's repository were plain http on 4.0. Packages
  were always checked against signed indexes either way; https stops the network from seeing which packages and
  versions you download.
- **Pro Updates** (the update window) does nothing until you open it and press a button: no timer, no autostart.
  The window's root work goes through one helper with a fixed set of commands and checked arguments (no shell),
  and it asks for your password for each change (no remembered authorisation); apt never removes a package from
  it. A "Hold back" hold also stops the automatic security updates for that package until you release it; the
  system's own holds cannot be released from the window. It adds Flathub only for your user and only after
  asking. Its Ubuntu Pro section says "not checked": the Ubuntu Pro
  client is not on the image. From 2.0.0 (9.0) the window, each time it opens, asks GitHub for the newest yt-dlp
  nightly and offers it; it installs yt-dlp or Deno only when you apply, over https, after checking yt-dlp's checksum
  list against the yt-dlp signing key it pins (fingerprint `AC0C BBE6 848D 6A87 3464 AF4E 57CF 6593 3B5A 7581`) or
  Deno's download against the checksums it pins, and after one test run of the new program as `nobody`; it never goes
  back to an older yt-dlp nightly. A yt-dlp that something else put in `/usr/local/bin` is offered unticked and backed
  up before it is replaced. The pins change only with a new Pro Updates, which on Plaid Pi comes with a new image.
- **GNOME Software is not installed** (5.0): it duplicated the update path and downloaded updates in the background.
  Security updates come from the daily apt job; Pro Updates shows and applies the rest when you open it.
- **Killswitch** offers only network mounts, GVfs shares and mounts under /media, /mnt and /run/media, never the
  system's filesystems or your home. Each unmount of a network or local mount asks for the administrator password
  (the standard pkexec prompt for `umount`); GVfs shares unmount through gio without a password.
- **Held packages** do not update until a new Plaid Pi release: the kernel, device tree, boot loader, BSP and
  firmware; PipeWire and WirePlumber; the video stack (MPP, rockchip-vaapi, librga); mpv (and libmpv2 from 6.5); Rhythmbox;
  on the GNOME image also the Mali user-space driver and GNOME Settings (gnome-control-center). `apt-mark showhold` lists them.
- **GStreamer** is rebuilt (6.5 to 9.0: the 1.28.9 `~pd1` packages; 6.0: gst-plugins-good `+pd1`, a FLAC seeking fix)
  but not held: an Ubuntu security update of the same or a newer upstream version replaces Plaid Pi's build, which
  keeps you on Ubuntu's security fixes (and, on 6.0, drops the FLAC fix until Ubuntu ships it).
- **SSH** is on and listening from the first boot. Root may log in with a key only; your own account can log in
  with its password. Choose a strong password at the setup wizard, or set `PasswordAuthentication no` in
  `/etc/ssh/sshd_config.d/` if you don't need it.
- **Root's password.** The image is built with Armbian's default, 1234. On 4.0 to 7.5 it stays until the setup
  wizard's first question is answered with a new one; an empty answer keeps it. From 8.0 a typed answer replaces it
  (one that `passwd` refuses goes the two-empty-answers way, with a warning), and two empty answers lock root when the
  setup is finished (the setup says so, or warns if it could not); a setup that is cut short leaves 1234 until it is
  finished, and one ended with Ctrl-C at the user name leaves it until you run `passwd`. While root has it, 1234 works
  at the console and with `su` (in an SSH session too); root cannot log in over SSH with it. `sudo passwd root` sets a
  new one ([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password)).
- **Your own account's password.** The setup accepts an empty one (from 8.0 with a warning). Such an account's `su`
  and `sudo` need no password (the console and the login screen use the same check; not tested there), so anything on
  the board can become root; there is no login over the network with it. Type a password, or run `passwd` afterwards
  ([SYS-6](KNOWN-ISSUES.md#sys-6-the-first-boot-accepts-an-empty-password)).
- **No firewall is switched on.** The Orange Pi 5 Plus images (6.5 on) include `ufw`, switched off, and Plasma's
  settings page for it, and so does Plaid Pi 9.0 for the Orange Pi 5B and 5 (KDE); the 5B's 6.0 image (GNOME) had no `ufw`. rpcbind (port 111) is off by default; it starts on demand when you mount
  an NFSv3 share.
- ***Play with mpv*** (9.0): the helper takes messages from Plaid Pi's extension only (the browser checks the
  extension's ID against the host's registration), reads one message of at most 64 KiB and accepts only an address
  that starts with `http://` or `https://`, names a host and holds no unprintable character. It starts mpv detached,
  in the root folder, with the address after `--` (never read as an option), certificate checks on and only network
  streams allowed in a web playlist; anything else starts nothing. mpv, FFmpeg and yt-dlp then work on media the web
  page chose, outside the browser's sandbox, as they do for any address you open in mpv. Chrome's Safety Check may
  list the extension as not from the Chrome Web Store.
- **Each board has its own machine ID** (again from 9.0): the image ships with an empty `/etc/machine-id`, and the first
  boot makes it. On 8.0 and 8.5 every board written from one image had the same ID; a board set up from either
  gets its own with two commands (tested on an 8.5 board, 2026-12-24)
  ([SYS-7](KNOWN-ISSUES.md#sys-7-every-board-written-from-the-same-image-has-the-same-machine-id-80-and-85)).
- **Pure Audio** (from 7.0) starts nothing by itself (unless `pure-audio boot on` sets it to start at power-on). While it is
  on, its phone page listens on port 8930 on every network interface, with no password: anyone who can reach the board
  on your network can browse, play and download the music and use Desktop, Restart and Shut down: use it on a network you
  trust. It answers only to an IP address or the board's own name (a guard against DNS rebinding), refuses commands sent
  from other web sites' pages (JSON only, and the Origin must be its own), serves only audio files and cover images from
  the music folder (no symbolic link is followed out of it), and limits request sizes and idle connections. Its polkit rule lets the account it is
  set up for start exactly four units without a password: into and out of Pure Audio, restart and shut down. The NFS
  shares it adds are mounted read-only, with nosuid, nodev and noexec.
  From 8.0 the page also saves, renames and deletes playlists, so anyone who can reach it can change them: they are
  `.m3u8` files in the account's `~/.local/share/wiim-hires/playlists` and nowhere else (a name with a path separator,
  a leading dot or a control character is refused; at most 1,000 of them, 80 characters to a name; links are not
  followed).
- **Real-time audio limits:** every login session may use real-time priority up to 95 and lock unlimited memory,
  so PipeWire can run its audio thread without dropouts. A local program could use this to hog a CPU core or to
  lock a lot of memory; it does not grant any other privilege.
- **polkit:** the socket-activated agent helper of polkit ≥ 126 needs `SO_PEERPIDFD` (Linux 6.5), which the 6.1
  kernel lacks, so the socket is masked and the classic setuid-root helper is used instead (`dpkg-statoverride`).
  That is the pre-126 configuration every Ubuntu release before 26.04 ran with.
- **Third-party repositories** added by the first-click installers use pinned signing keys: Google's
  `EB4C1BFD4F042F6DDDCCEC917721F63BD38B4796`, VSCodium's `1302DE60231889FE1EBACADC54678CF75A278D9C`. A key that
  does not match is refused and nothing is installed.
- **Hardware video** device nodes (`/dev/mpp_service`, `/dev/rga`) are opened to group `video` and to the user at
  the screen (`uaccess`), so the desktop user can decode in hardware; they are root-only on a stock Armbian image.
- **Hardware watchdog:** if the kernel or systemd itself hangs for 30 seconds, the board resets itself. A frozen
  desktop on an otherwise running system does not trigger it.
- **Logs are in RAM:** Armbian keeps `/var/log`, the system journal included, on a 50 MB RAM disk and writes it to
  the card at a clean shutdown (or when it fills up). The journal survives a normal reboot; after a crash or a
  watchdog reset, the logs since boot are normally lost.
- **Closed components we cannot audit:** Arm's Mali user-space driver, Rockchip's boot binaries, the radio and GPU
  firmware (see [LEGAL.md](LEGAL.md)).

## If you run Pi-Desktop 4.0

4.0 never installed updates by itself: Armbian's BSP package switches the daily apt job off, and 4.0 did not switch
it back on. That same Armbian file also lets automatic updates install Armbian's own packages, including its
rebranded browser copies. So, in this order:

1. Apply the SYS-3 fix in [KNOWN-ISSUES.md](KNOWN-ISSUES.md) (it takes Armbian's browser copies out of apt's view).
2. Install the pending updates and write the same file 5.0 ships, which turns the daily job on and limits automatic
   updates to Ubuntu's security updates and the browser vendors (`#clear` drops Armbian's patterns):

```
sudo apt update && sudo apt upgrade
sudo tee /etc/apt/apt.conf.d/52pidesktop-unattended >/dev/null <<'EOF'
APT::Periodic::Enable "1";
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
#clear Unattended-Upgrade::Origins-Pattern;
Unattended-Upgrade::Origins-Pattern {
	"origin=LP-PPA-xtradeb-apps";
	"origin=LP-PPA-mozillateam";
	"origin=Google LLC";
};
EOF
```

3. Check: `sudo unattended-upgrade --dry-run -d 2>&1 | grep "Allowed origins"` must not list `origin=Armbian`.

The 4.0 kernel (6.1.172) gets no further fixes: install the 5.0 image for the 6.1.189 kernel.

## Known hazards that are not vulnerabilities

The vendor Wi-Fi driver bug fixed by patch 0006 failed closed (the association was refused); it never joined a
network with weaker security. Nothing in Plaid Pi's documentation asks you to lower your router's security
to work around it.
