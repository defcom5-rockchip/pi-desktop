# Privacy

Plaid Pi collects nothing. There is no account, no telemetry of its own, no crash uploader of its own, and
nothing is sent to the maintainer. The image's privacy-policy link (`PRIVACY_POLICY_URL` in `/etc/os-release`)
points at this page.

What follows is what the image *does* send, by whom, and why, so you can judge it. It was checked on the 4.0
release image on 2026-10-03 by reading the installed configuration and services, not by assuming.
Rows marked 5.0 come from the 5.0 recipe; the 5.0 image's first-boot check (133 of 133 on 2026-10-19) confirms the
ones it covers (https apt sources, browsers from their vendors only, GNOME Software absent, Pro Updates present, the
dock's music pill off, nothing listening on port 111). Rows and items marked 9.0 come from the 9.0 recipe and Pro
Updates' source; their traffic was not recorded.

## What contacts the network by default

| When | What | Where | Why |
|---|---|---|---|
| First login (once), up to 6.5 | Armbian's setup wizard (`armbian-firstlogin`), Armbian code | `ipinfo.io` over HTTPS (learns your public IP), then `ipwhois.app` over **plain HTTP** (looks that IP up, so the address crosses the network unencrypted) | to suggest your time zone and language. **7.0's first-login questions contact nothing:** Plaid Pi asks for the time zone in a short menu, and the wizard's "is there internet?" test reads the board's own routes. |
| Boot, then continuously | chrony (NTP) | `1.ntp.ubuntu.com` … `4.ntp.ubuntu.com` with NTS, `ntp-bootstrap.ubuntu.com` | clock sync. Ubuntu's defaults. |
| Daily (5.0; on 4.0 only when you run apt, see SECURITY.md) | apt (`apt-daily` timers, `unattended-upgrades`) | over HTTPS in 5.0 (4.0: plain HTTP for the first two): `ports.ubuntu.com` (Ubuntu), `apt.armbian.com` (Armbian, which redirects to a mirror near you), `ppa.launchpadcontent.net` (the xtradeb/apps and mozillateam PPAs) — and, once you have installed them, `dl.google.com` (Chrome) and `download.vscodium.com` (VSCodium) | package lists; `unattended-upgrades` installs Ubuntu security updates on its own. The held kernel and boot packages are not touched. |
| In the background (4.0 only) | GNOME Software (PackageKit) | the same apt sources | checks for and downloads updates (`download-updates` is on). Ratings (ODRS) are off. **5.0 does not install GNOME Software**: updates come from the daily apt job and from Pro Updates when you open it. |
| Never by itself | Flatpak (installed, no remotes) | — | no Flatpak remote is configured, so Flathub is not contacted, until you add it: Pro Updates asks first and adds it for your user only. |
| When you open it (5.0) | Pro Updates (the update window) | DNS lookups of the update hosts it lists; your Flatpak remotes, if any (none by default); when you apply, the apt sources above; "Switch these to https" sends one HTTPS request to each mirror it is about to switch; `flathub.org` over HTTPS only if you agree to a Flatpak install, which adds Flathub for your user. From 9.0 (Pro Updates 2.0.0) also the newest yt-dlp nightly's tag, checksum list and signature from `github.com` over HTTPS (GitHub sends the files from `release-assets.githubusercontent.com`), and, when you apply, yt-dlp and Deno from the same GitHub hosts (the yt-dlp nightly repository and `denoland/deno`) | shows and applies updates on request. No timer or autostart; nothing is sent to the maintainer. It keeps a log of its root actions in `/var/log/pro-updates.log`, backups of changed apt files in `/var/backups/pro-updates`, and your choices in `~/.config/pro-updates`; from 9.0 a record of the yt-dlp and Deno it installed in `/var/lib/pro-updates/tools/`. |
| When you open a video with it (9.0) | mpv with yt-dlp, started from a terminal, the desktop or *Play with mpv* in Chrome and Chromium | the site of the video you opened, over HTTPS (or plain HTTP for an `http://` address: mpv opens one, and *Play with mpv*'s helper accepts `http://` as well as `https://` links) | to play it. yt-dlp asks the site for the video's streams (for YouTube it runs part of YouTube's player code in Deno to find them), and mpv fetches the stream. *Play with mpv* itself contacts nothing: it hands mpv the address you clicked. |
| Only if you switch it on | the Dhruva dock's music pill (off by default in 5.0) | `lrclib.net` over HTTPS; album-art addresses the playing app provides | when on, it looks up lyrics for every track you play (artist, title and length are sent to lrclib.net) and fetches album art. Plaid Pi ships it switched off; the rest of the dock contacts nothing. |
| Daily | `fwupd-refresh.timer` | `cdn.fwupd.org` (LVFS) | downloads the firmware catalogue. Nothing on this board is updated through it. |
| When a network connects, then every few minutes, up to 6.5 | NetworkManager's connectivity check (Ubuntu's default) | `connectivity-check.ubuntu.com` over **plain HTTP** | to tell a working connection from a hotel or café login page. Ubuntu learns your public IP address each time. **7.0 switches it off** (`/etc/NetworkManager/conf.d/20-connectivity-ubuntu.conf`, `enabled=false`): a Wi-Fi login page is then not detected by itself; open a browser to reach it. Delete that file to turn the check back on. On 6.5 and earlier, put the same two lines (`[connectivity]`, `enabled=false`) in a file of that name. |
| On the local network | Avahi (mDNS) | your LAN only | `.local` names. |
| Only while you switch it on (from 7.0) | Pure Audio | your LAN only: its phone page on port 8930 (no password), and the NFS shares you added | playing music; it contacts nothing on the internet. |

## What does not phone home

- **Crash reports.** Ubuntu's crash collector `apport` is installed and running; it writes crash data to
  `/var/crash` on the device. Nothing is uploaded: the GNOME crash dialog (`apport-gtk`) is not installed,
  "Send error reports to Canonical" is off, automatic reporting is off, and the uploader (`whoopsie`) is
  switched off twice — its systemd units are masked and `report_crashes=false` is set. It cannot be removed
  outright because Settings (gnome-control-center) depends on its preferences helper.
- **Location.** `geoclue` is installed but only runs when an application asks. GNOME's Location Services and
  Automatic Time Zone are off by default; submission of Wi-Fi scan data is off.
- **Online accounts.** GNOME Online Accounts is installed and contacts a provider only when you add one.
- **Plaid Pi's own tools (5.0).** Killswitch and the Plaid Panel top bar contact nothing. Killswitch reads the
  local mount table and probes each mount with a local `stat`; the dock (Dhruva) contacts nothing unless you switch
  its music pill on (see the table). 9.0's mpv script for 4K and HDR video contacts nothing either.
- **The machine ID (9.0).** Each board makes its own `/etc/machine-id` at its first boot; on 8.0 and 8.5 every board
  written from one image had the same one; a board set up from either gets its own with two commands, tested on an 8.5
  board, 2026-12-24
  ([SYS-7](KNOWN-ISSUES.md#sys-7-every-board-written-from-the-same-image-has-the-same-machine-id-80-and-85)). Plaid Pi
  sends it nowhere. Network software can derive a DHCP client identity from it, which your router would then see. On
  the 8.5 image, NetworkManager's IPv4 DHCP request on its automatic wired connection names the network card (its MAC
  address) instead (checked on one board, 2026-12-24); Wi-Fi, IPv6, DHCPv6 and the other releases were not tested.
- **Not installed:** `popularity-contest`, `ubuntu-report`, the Ubuntu Pro client, `snapd`, Armbian's
  `armbian-config`. Ubuntu's message-of-the-day news fetch (`motd-news`) is disabled. Armbian's daily
  `armbian-apt-updates` job only simulates an upgrade locally, and Armbian's `armbian-quotes` cron job (a quote of the
  day from `github.armbian.com`) is removed.
- **The login banner.** Armbian's message-of-the-day scripts include one that fetches your public address from
  `ipv4.whatismyip.akamai.com` at every console or SSH login. Plaid Pi switches that part off (`MOTD_DISABLE`),
  together with the rest of Armbian's banner; only a one-line Plaid Pi header and the pending-updates notice remain.
- **Plaid Pi's own services** — the screensaver, the Bluetooth sentinel, the hostname prompt, the
  headphone-follow and OUT1 services, the login-screen service, the os-release keeper — do not use the network.

## Browsers and the apps you install

- **Chromium** (xtradeb's build) is upstream Chromium and has Chromium's own network behaviour: Safe Browsing,
  component updates, Google sign-in through the API keys Debian's packaging carries. Google's privacy policy
  governs the Google services it talks to. Plaid Pi adds the hardware-video flags and, once Google Chrome is installed, a
  pointer to Chrome's Widevine module (below); Debian's defaults include `--disable-pings`.
- **Protected video (Widevine, 6.0).** Once you install Google Chrome, Chromium and Firefox load the Widevine module Chrome
  installed in `/opt/google/chrome/WidevineCdm`; Plaid Pi downloads and copies nothing, and Firefox's own Widevine download
  is switched off. The module talks to a streaming service's licence server only when a page plays protected video,
  under Google's and that service's policies.
- **The first-click installers** each contact one place: Google Chrome → `dl.google.com` (the signing key, checked
  against a pinned fingerprint, and the package; Google's apt repository then stays configured so Chrome updates
  from Google); VSCodium → `gitlab.com` (the repository key, pinned fingerprint) and `download.vscodium.com`;
  Firefox and Thunderbird → the Mozilla Team PPA on `ppa.launchpadcontent.net`; LibreOffice, GIMP and Inkscape →
  `ports.ubuntu.com`. The installer logs to `/var/log/pidesktop-install-app.log` on the device.
- **Once installed, those apps have their own policies**: Google (Chrome), Mozilla (Firefox, Thunderbird), the
  VSCodium project (VSCodium is VS Code with Microsoft's telemetry removed), The Document Foundation, GIMP,
  Inkscape. Plaid Pi ships a Firefox enterprise-policy file that turns off Firefox telemetry, studies, Pocket
  and the first-run pages.

## The website and the issue tracker

The website is GitHub Pages; the issue tracker is GitHub. GitHub's privacy statement applies to both. The website
itself has no analytics, no cookies, no scripts and no third-party fonts. The maintainer keeps no list of users
and no data about them.

## Changes

If a later release changes any of this, this page changes with it and the [CHANGELOG](CHANGELOG.md) says so.
