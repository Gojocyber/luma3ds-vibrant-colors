# Luma3DS v13.5 fs_patch 1.3 + Vivid OLED + Brightness

Unofficial Luma3DS build by **GoJo-San**, based on official **Luma3DS v13.5** with **Core-2-Extreme's fs boot-time patch 1.3**.

## What it adds
- **Vivid OLED** screen filter (Rosalina > Screen filters > Advanced configuration): endpoint-preserving curve — deeper midtone colours, black stays black, white stays white. This is an approximation, not true saturation: the 3DS PDC LUT cannot mix R/G/B channels, and an LCD cannot become a true OLED.
- **Brightness** control restored next to Vivid OLED (-0.30 to +0.30).

Suggested IPS settings: Temperature 6500K, Vivid OLED 1.10, Brightness -0.03, Enhance colors On, Invert Off. Too dark: Brightness -0.01. Whites too strong: -0.05. Stock look: Vivid OLED 1.00, Brightness 0.00.

## Install — payload-test first
1. Back up your current `boot.firm` (SD root) and the whole `luma` folder to your phone/PC.
2. Copy `Luma-v13.5_fs_patch_1.3-vivid-oled-brightness.firm` to `sd:/luma/payloads/`.
3. Hold START at boot and select it. Check Enable game patching is (x) if the config opens.
4. Set the filter, press B back to Rosalina main menu, choose Save settings.
5. Boot from payloads a second time; confirm HOME + a game work and settings persisted.
6. Only then replace SD-root `boot.firm` with this file (renamed `boot.firm`), keeping your backup.

**Rollback:** during payload stage, boot normally without START. If root `boot.firm` was replaced and something is wrong, restore your backup as `boot.firm`. Never touch NAND. Do not run a system update or install large titles with this modified build.

## Licence / source
Luma3DS is GPLv3. This build's changes are in `source/vivid-oled-brightness-full.diff` (against the v13.5 + fs_patch 1.3 tree) with the modified `screen_filters.c`; full corresponding source is the official Luma3DS v13.5 source plus Core-2-Extreme's fs patch plus this diff. Credits: Luma3DS team, Core-2-Extreme. Unofficial build — not affiliated with or endorsed by the Luma3DS team.

## Warning: fs_patch fast boot and free space

The fs_patch fast boot is mainly useful with large SD cards (64 GB and above). Warning: with fs_patch, the free space shown by the system may not be the real remaining space. Calculate your free space yourself and always keep a safety margin. Do not fill your SD card completely.
