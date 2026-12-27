# PonWrt for Nokia XG-040G-MD (main router)

Custom cloud build of [pbs05/ponwrt](https://github.com/pbs05/ponwrt) for the
Nokia XG-040G-MD (AN7581, UBI layout), pinned to **snapshot-20261219** (`c2dec6df`).

## What's included
- PON stack + NPU firmware (hardware flow offload)
- PPPoE dial, firewall4 + hardware/software offload + full-cone NAT, dnsmasq
- LuCI (HTTPS, 简体中文) + **Argon** theme, dropbear SSH
- UBI/NAND health (ubihealthd), uboot-envtools
- Optional: **UPnP**, **ttyd** web terminal, **nlbwmon** per-client traffic stats

## What's deliberately NOT included
IPTV, proxy plugins (OpenClash/HomeProxy/...), Samba/USB/NAS, VPN mesh,
IPv6 apps, SQM (kept hardware offload instead), DDNS, WOL.

## Build
Run the **Build_PonWrt_XG-040G-MD** workflow (Actions → Run workflow).
Output: `...nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb` in the workflow
artifact and a GitHub Release.

Flash with `sysupgrade -n` (do not keep settings when coming from another
firmware). PON identity (bosa/ri) lives in separate UBI volumes and is not
part of this image.