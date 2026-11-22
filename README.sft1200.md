# OpenWrt 25.12 for GL.iNet GL-SFT1200 (Opal) — SiFlower SF19A28

**Community build. NOT official OpenWrt.**

## Download

Release `v6-sft1200-25.12`. The images in `images/` were built from the commit
the tag is based on (`git rev-parse v6-sft1200-25.12^`); the tagged commit
itself only adds the images and this documentation. Both images and the build
provenance are in `images/`; the release page points at the same tag:

https://codeberg.org/kjansik/openwrt-for-sft1200/releases/tag/v6-sft1200-25.12

- sysupgrade.tar (from a running OpenWrt):
  https://codeberg.org/kjansik/openwrt-for-sft1200/raw/tag/v6-sft1200-25.12/images/openwrt-siflower-sf19a2890-glinet_gl-sft1200-squashfs-sysupgrade.tar
- factory.img (U-Boot recovery only):
  https://codeberg.org/kjansik/openwrt-for-sft1200/raw/tag/v6-sft1200-25.12/images/openwrt-siflower-sf19a2890-glinet_gl-sft1200-squashfs-factory.img
- checksums and provenance:
  https://codeberg.org/kjansik/openwrt-for-sft1200/raw/tag/v6-sft1200-25.12/images/SHA256SUMS
  (`*.manifest`, `config.buildinfo`, `feeds.buildinfo`, `version.buildinfo`
  are published next to the images)

For a frozen link that never moves even if the tag is ever re-pointed, swap
`tag/v6-sft1200-25.12` for `commit/<sha>`, using the full SHA that
`git rev-parse v6-sft1200-25.12` prints: `raw/commit/<sha>/...` returns the
same bytes.

v2 shipped neither `luci-base` nor `uhttpd` because the LuCI feed was missing
from the build tree, although the config asked for it; `travelmate` and `tinc`
were missing for the same reason. v3 restores all of them. v4 only changes
the log level of the two txpower-table fallback lines, which are expected on
this board: no package or behaviour change.

v5 moves the driver to scada's `25.12-sft1200-v5` (`8a8a923f`) and keeps this
fork's travel-router package set. From V5 it takes the WPA3 external-auth
fixes, the 802.11r hint, the chanctx leak/reconnect fixes and the real station
statistics. It does not take the `extras-oc-not-recommended` branch: no CPU
overclock, no packet steering, no HNAT changes. Only the two 5 GHz repeater
pieces of that branch are included, as reviewable edits: the `vht_5g` module
parameter and the channel-width guard plus in-place chanctx resync.
travelmate, tinc, WireGuard, LuCI and the provenance files stay.

v6 turns the 5 GHz radio to VHT80 and leaves it there: `vht_5g=1` is now the
package default (`/etc/modules.d/0-sf_smac`), `siwifi_main.c` no longer
reports a phantom channel switch when the LMAC merges the AP into the STA's
80 MHz context, and the image defaults radio1 to `htmode=VHT80` on channel 36.
It also enables the firewall flowtable on first boot, and the first-boot
script stopped resetting a configured radio, which used to drop radio1 back to
HT40 after every sysupgrade.

Verify before flashing: download the two images, the four provenance files and
`images/SHA256SUMS` from the same ref, put them in one directory and run
`sha256sum -c SHA256SUMS` there. That in-repository file (six lines) is the
authoritative one.

Note on URL shapes (Forgejo): `raw/branch/<name>` works only for branches;
for tags use `raw/tag/<tag>`; for a frozen link use `raw/commit/<sha>`.

Note on hashes: the `.tar`/`.img` hashes in SHA256SUMS identify the exact build
tested on hardware. A rebuild from the same source produces different `.tar`/`.img`
hashes (squashfs timestamps), so compare `*.manifest`, `config.buildinfo`,
`feeds.buildinfo` and `version.buildinfo` from your own
`bin/targets/siflower/sf19a2890/` against the published ones under `images/`.

### What the released image says about itself

`/etc/openwrt_release` inside the published rootfs reports
`DISTRIB_REVISION='r0-3a85b49'` and `DISTRIB_DESCRIPTION='OpenWrt 25.12-SNAPSHOT
r0-3a85b49'`, and `images/version.buildinfo` records the same revision.

That string does not name the commit the images were built from.
`scripts/getver.sh` calls `git describe --tags --match 'v*'` and counts commits
against the upstream branch the tree tracks; the `sync` branch carries local
commits upstream does not have, so the counter falls back to `r0-` and the
revision names the merge base `3a85b49` (the v5 release) rather than the tip.
At build time `git describe` printed `v5-sft1200-25.12-2-g370d9e2`, two commits
past the v5 tag. Only the label is stale, not the contents: the images contain
the VHT80/flow-offload defaults described above, and they were verified on
hardware.

So use the provenance files, not the revision string, to identify a release:
`images/*.manifest`, `config.buildinfo`, `feeds.buildinfo` and
`version.buildinfo` come from the build that produced the images, and the tag
points at a commit whose parent is exactly the source that was built.

OpenWrt 25.12 image for the GL-SFT1200, including the driver and script fixes
needed to use it as a travel router with a working 5 GHz repeater.

## Branches

- `main` mirrors upstream (`scada/openwrt-for-sft1200`) and carries no build
  work. It is the upstream line as it stood at fork time, plus commits that
  were later rewritten, so it can both lack the patches below and contain an
  older variant of them. Do not read `main` as "the current tree".
- `sync` is the integration and build branch: upstream `main` plus the patches
  listed further down. The consistency workflow runs on pushes to it and this
  is the branch the images are built from.
- What you download is a tag (`v4-sft1200-25.12`, ...) rendered from `sync`.
  The links above use `raw/tag/<tag>`, so they keep serving the same bytes no
  matter what happens to any branch.

The fork's default branch is still `main`, so the repository front page shows
an upstream snapshot rather than this work; use the release page or the `sync`
branch to see the state the images were built from.

## Build

- Target: siflower / sf19a2890, device glinet_gl-sft1200, kernel 6.12.112
- Config used for releases: configs/sft1200-25.12.config

    cp configs/sft1200-25.12.config .config
    make defconfig
    make -j$(nproc) download
    make -j$(nproc) V=s

The host needs **gawk**, not mawk: include/scan.awk uses the gawk-only
`asort`, and with mawk the build stops at "function asort never defined"
before any rule is defined. On this machine the root-free host tools live in
~/work/.buildhost/root (usable via `source ~/work/.buildhost/env.sh`);
staging_dir/host/bin/awk symlinks to that gawk, and the binary carries the
RUNPATH `$ORIGIN/../lib/x86_64-linux-gnu` so it resolves libsigsegv.so.2
without the environment being set.

Images land in bin/targets/siflower/sf19a2890/.

## Continuous integration

The repository carries the full upstream OpenWrt CI in .github/workflows/.
Those workflows target upstream buildbot and do not build this port. Forgejo
(and therefore Codeberg) only reads the *first* workflow directory it finds,
checking .forgejo/workflows, then .gitea/workflows, then .github/workflows.
Because .forgejo/workflows now exists, the upstream workflows are not run
here at all.

- .forgejo/workflows/sft1200-consistency.yml (hosted runner, ~1 min)
  Runs on push to sync and on pull requests. It does not compile anything.
  It checks that images/ still matches SHA256SUMS, that
  configs/sft1200-25.12.config still enables the packages the sections above
  document, that the in-tree SiFlower fixes are still present **with their
  content** (the patched files are upstream code and survive an upstream sync
  even when the fix inside them is gone, so the job greps for the fixed line
  instead of only testing that the file exists), that no two paths collide
  when case is folded, and that .gitattributes keeps the * -text rule.

  A real buildroot build takes hours. Codeberg's hosted runners are capped at
  2/5/10 minutes and their policy rules out heavy pipelines, so no hosted job
  attempts to compile.

- .forgejo/workflows/sft1200-build.yml (self-hosted runner, manual only)
  Builds the images and collects the provenance files. It only runs through
  workflow_dispatch, never on push. It requires a runner registered on a
  machine you own, labelled sft1200; see the header of that file. It stops
  with an error when `make defconfig` rewrites the shipped config, and it
  compares the built `*.manifest` and `config.buildinfo` against the published
  ones instead of comparing image hashes - a rebuild rewrites the squashfs
  timestamps, so equal image hashes were never a reproducibility test.

## Provenance for the release

The release ships the images together with the build metadata. OpenWrt writes
*.manifest, config.buildinfo, feeds.buildinfo and version.buildinfo next to
the images in bin/targets/siflower/sf19a2890/, and those are what make a
release auditable. They cannot be reconstructed afterwards, so they have to
come from the build that produced the images. Since v3 they are published in
images/ alongside the images:

    scripts/sft1200-collect-provenance.sh

Run it on the build machine, from the top of the repository. It refuses to
copy anything unless the images it finds in the build output are byte
identical to the published ones, so provenance from an unrelated build can
never end up attached to this release. It then updates images/SHA256SUMS.

Either that, or run .forgejo/workflows/sft1200-build.yml on your own runner,
which produces the images and the provenance files together as an artifact.

## What works

- Switch (mxl-gsw1xx, GSW150 variant detection), LAN1/LAN2/WAN, 1 Gbps
- 2.4 GHz AP, 5 GHz AP
- 5 GHz repeater: STA uplink + AP on the same radio, both at 80 MHz (default)
- WPA3 (SAE) uplinks: the external auth request is zeroed and the AKM byte
  order is fixed, so the SAE commit reaches the AP instead of a random address
- 802.11r uplinks: needs `option ieee80211r '1'` on the client STA; the driver
  prints a warning in dmesg when the AP advertises a mobility domain
- `iw station dump` / LuCI report the real tx bitrate and rx bytes for a STA
  vif instead of 1.0 Mbit/s and a few hundred bytes
- TUN, WireGuard, OpenVPN, tinc
- LuCI web interface (uhttpd + luci-base, bootstrap theme)

## Measured throughput

Single client unless a row says otherwise; 5 GHz repeater (VHT80 AP + VHT80
STA on radio1) with the wired WAN also plugged in.

| path | result |
|---|---|
| Opal to notebook, wired, L2 through the main router | 395 Mbit/s |
| Opal to notebook, 5 GHz Wi-Fi uplink | 102 Mbit/s |
| Opal to internet, wired WAN | 64 Mbit/s |
| Opal to internet, 5 GHz Wi-Fi uplink | 72 Mbit/s |
| Opal to internet, 8 parallel streams | 58 Mbit/s (the ceiling, not per flow) |
| phone speedtest, before / after flow offload | 60/80 -> 127/159 Mbit/s |
| main router alone (curl) | 129 Mbit/s |

The last two rows are what identified the bottleneck. The link was fine: WAN
1 Gbit/s full duplex, 0 % loss, RTT 3.8 ms, MTU 1500, no shaping and no nft
limits on the main router, CPU ~90 % idle during transfers. The cost was the
forward path through conntrack, which the firewall flowtable removes; that is
why the image enables `firewall.@defaults[0].flow_offloading` on first boot
(see uci-defaults). Router-local traffic does not use the forward hook, so
downloading to the router itself is unaffected.

The remaining ceiling in the phone rows is the phone, a 1x1 client (433/325
Mbit/s PHY). A 2x2 client is the measurement still missing here.

## Known limitations

- 5 GHz runs VHT80 (~867 Mbit/s PHY, 2x2) by default, with the AP and the STA
  uplink on that one radio. Two things make that work. The width guard and the
  in-place chanctx resync keep both vifs in one 80 MHz context, and
  `siwifi_main.c` no longer calls `cfg80211_ch_switch_notify()` when the merge
  does not change the chandef. That notification made hostapd re-apply the
  BSS: clients discarded the cached PSK and re-asked for the passphrase, the
  AP stopped beaconing while it restarted, and CCA/ACS looped at step 6.
  Soak test with the guard: 30 s, beacons steady at ~9.8/s, no
  "should follow" and no "cca channel switch disabled" messages.

  What still does not work is changing the 5 GHz uplink or running
  `wifi reload` in a live boot. The driver removes phy1-sta0 and phy1-ap0 and
  cannot create them again in that boot:

      netifd: radio1 (…): command failed: Not supported (-122)
      hostapd: Could not read interface phy1-ap0 flags: No such device
      hostapd: nl80211 driver initialization failed

  `wifi down/up radio1` does not recover it, only a reboot does. So: apply the
  uplink change, then reboot.

  To go back to the old HT40 behaviour (for example because your uplink AP
  only does 40 MHz):

      echo 'options sf16a18_fmac vht_5g=0' >> /etc/modules.conf
      uci set wireless.radio1.htmode='HT40'
      uci commit wireless
      reboot

  The gate is in the driver capability, not only in hostapd: with
  `vht_5g=0` and htmode left at VHT80 hostapd never brings the AP up and logs

      nl80211: kernel reports: (extension) channel is disabled
      Could not set channel for kernel driver
      Interface initialization failed
- radio1 must use a fixed NON-DFS channel. With channel=auto the ACS picked a
  DFS channel (104/116), the AP never came up. Channels 36-48 and 149-165 are
  non-DFS; the image defaults to 36, the bottom of the VHT80 block that was
  tested. Not yet verified whether every non-DFS channel behaves the same.
- travelmate works on both bands. Before enabling it, remove the STA vif and the
  wwan interface that ship in this build:

      uci delete wireless.wifinet4      # or wifinet3 on radio0
      uci delete network.wwan
      uci commit

  travelmate then creates its own trm_uplink/trm_wwan. If the pre-configured
  STA is left in place, netifd and travelmate fight over the same radio and the
  link keeps being torn down.
- A WPA3 client on the 5 GHz AP does not connect (upstream V5 known issue):
  the 5 GHz firmware drops the AP's SAE reply while the 2.4 GHz firmware
  passes it on. WPA2 clients on 5 GHz are fine. This affects the AP side, not
  the WPA3 uplink fix above.
- AP and STA must never share one radio with different channel widths.
- 2.4 GHz is HT20 only.
- 2.4 GHz VHT is disabled too (8c6241b). This is a robustness fix, not a
  gate: without it the STA still associates, completes WPA and eventually
  gets a DHCP lease. What the enablement breaks is the low-band rate setup.
  The driver advertises VHT for the 2.4 GHz band, siwifi_send_me_config_req()
  forwards that to the LMAC as vht_supp, and the low-band firmware rejects
  the resulting rate configuration:

      lmac[0] rc_init: station_id=0 format_mod=4 ... max_bw=0
      lmac[0] lb:the value of mode (4) is not right

  (format_mod=4 is FORMATMOD_VHT, hal_desc.h; the string is inside the
  firmware binaries, tagged lb: in the log.) With the capability off the
  same line reports format_mod=2 (FORMATMOD_HT_MF) and the error is gone.
  Measured on an HT20 AP: 14-170 s to IPv4-up (median 24 s) with VHT
  advertised, < 1-7 s (median 2 s) without, 3/5 vs 6/6 HTTPS checks passing
  afterwards. Those
  await times are consistent with DHCP client retransmission backoff after
  lost exchanges, not with a hard link failure.
- iw dev phyX-staN link reports unreliable RX counters even while traffic
  flows; use /sys/class/net/*/statistics/.
- iw dev phyX-apN station dump is partly wrong on the AP side too:
  `tx bitrate` always reads the legacy lowest rate (1.0 MBit/s) because
  siwifi_dump_station_info() fills txrate from stats.last_tx_rate_config,
  which the TX completion path never updates, and `tx retries` / `tx failed`
  are copied from the per-device counters (siwifi_hw->stats), not per station.
  A client pulling 70 MBit/s shows "tx bitrate: 1.0 MBit/s" there. Judge the
  link by measured throughput and by the rx side, not by these fields.

## Flashing

- sysupgrade.tar  - from a running OpenWrt (LuCI -> Flash Firmware)
- factory.img     - U-Boot recovery only

NEVER flash mtd0-mtd3 (spl / u-boot / u-boot-env / factory).
factory holds the WiFi calibration and MAC addresses. Back it up first:

    dd if=/dev/mtd3ro of=/tmp/factory.bin
    scp root@<ip>:/tmp/factory.bin .

Keep GL.iNet U-Boot recovery (192.168.1.1 with reset held) available.

## Patches in this tree

- package/kernel/sf_smac/.../siwifi_mod_params.c
  `vht_5g` module parameter (from V5's extras branch): gates 5 GHz VHT and the
  widths the driver advertises. The kernel default stays 0; this package turns
  it on with `MODPARAMS.sf16a18_fmac:=vht_5g=1`, which OpenWrt writes into the
  autoload file `/etc/modules.d/0-sf_smac`, so kmodloader passes it on every
  boot for a fresh flash and a sysupgrade alike. 2.4 GHz VHT stays disabled
  (8c6241b): the low-band firmware rejects the VHT rate setup
  (`lmac[0] lb:the value of mode (4) is not right`).

- package/kernel/sf_smac/.../siwifi_main.c
  width check and ch_index bounds guard in check_vif_channel_same(): the
  firmware cannot run an AP and a STA at different widths on one LMAC, and
  moving the AP into an 80 MHz STA context made it stop beaconing.
  From V5: STA chanctx linked before connect, chanctx reuse without a CSA.
  On top of that, the merge no longer reports itself: the
  `cfg80211_ch_switch_notify()` call is skipped when the target chandef is
  identical to the one the vif already runs on, because the notification made
  hostapd re-apply the BSS (clients lost the cached PSK, beacons stopped).

- package/kernel/sf_smac/.../siwifi_utils.c
  in-place chan_def resync when the firmware narrows the width; skip chanctx
  recovery while the STA has carrier; recover a missing chanctx.

- package/kernel/sf_smac/.../siwifi_msg_rx.c (V5)
  zero the external auth request and fix the AKM byte order, so WPA3/SAE
  uplinks work; warn when an 802.11r uplink needs ieee80211r.

- package/kernel/sf_smac/.../siwifi_msg_tx.c (V5)
  take the ME config caps from the band the radio actually drives.

- package/kernel/sf_smac/.../fullmac/siwifi_rx.c (V5)
  count rx on a STA vif against its AP, so station dump shows real numbers.

## Checking a rebuilt image on a device

    dmesg | grep 'lb:the value of mode'    # nothing after a 2.4 GHz association
    cat /sys/module/sf16a18_fmac/parameters/vht_5g   # Y (1, VHT80 default)
    cat /etc/modules.d/0-sf_smac           # ... sf16a18_fmac vht_5g=1
    iw phy phy0 info | grep VHT            # nothing: 2.4 GHz VHT is off
    iw phy phy1 info | grep VHT            # VHT Capabilities, 80 MHz
    iw dev phy1-sta0 link                  # 5 GHz uplink, 80 MHz, VHT-NSS2
    uci get wireless.radio1.htmode         # VHT80
    uci get firewall.@defaults[0].flow_offloading   # 1
    iw dev phy1-ap0 station dump | grep 'tx bitrate'  # real rate, not 1.0 Mbit/s

For the DHCP path, follow the uplink coming up:

    logread -f | grep -i -e udhcpc -e dhcp # lease within a few seconds

If the low band regresses after flashing, the only commit that changes what
the driver sends to the firmware is the ME config band selection
(siwifi_msg_tx.c, siwifi_send_me_config_req()); `git revert` of that commit
returns the tree to the image that was released.

## Licence

GPL-2.0. The corresponding source for every released image is this
repository, including configs/sft1200-25.12.config.
