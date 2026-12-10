# EXPEED 6 body survey

December 10, 2026

## Method

- Firmware versions come from Nikon's download center product and firmware pages, fetched on this date. Nikon's "Latest Firmware for Z series" article (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB) could not be fetched directly (transport error). Its table was read from a search-engine copy that showed "Update 24/11/2026".
- Repositories were read only through `gh api`, `gh search` and web fetch. Nothing was cloned, run, or downloaded beyond text files.
- License status comes from each repo's `license` field and its LICENSE, NOTICE and THIRD_PARTY_NOTICES files.
- "Inference" marks a conclusion drawn from evidence. "Guess" marks a conclusion with weak evidence.
- Bodies we already have: Z 7 on C 3.80 and Z 7II on C 1.70 (https://github.com/Mitsugoshi/Aspeculum, `ports/z7-c380`, `ports/z7ii-c170`).

## Summary table

| Body | Latest C firmware | Public extension work (license) | QEMU | Recovery path | Closest body we have |
| --- | --- | --- | --- | --- | --- |
| Z 6 | C 3.80, 2025-05-13 | WonderLantern/WonderLantern-z6 (Wonder Lantern Community License); summershrimp/NikonUnlock (no license) | Yes: WonderLantern/z6-qemu (GPL-2.0) | None known | Z 7 (C 3.80) |
| Z 7 | C 3.80, 2025-05-13 | WonderLantern/wonder-lantern-z7 (MIT, some files Community); tylermcm/nikon-z7-extensions (no top-level license, mixed parts) | Yes: WonderLantern/z7-qemu (GPL-2.0) | None known | (we have it) |
| Z 6II | C 1.70, 2025-06-03 | xioi/z6iifw_patch (MIT, but holds 2 GPL-3.0 files); Findefor/Z6ModKit (MIT, research); xtd1145/Z62-Argus (no license) | Yes: abaeyens/qemu-expeed (GPL-2.0), plus others | None known | Z 7II (C 1.70) |
| Z 7II | C 1.70, 2025-06-03 | JKWTCN/z7ii-extensions (MIT) | Yes: nightglasses/z7ii-qemu (no license file) | None known | (we have it) |
| Z 5 | C 1.50, 2025-06-10 | youyli03/z5mod (MIT, excludes a mask file); WonderLantern/wonder-lantern-z5 (MIT); 11ly322/nextz5-fw (MIT) | Yes: WonderLantern/z5-qemu (GPL-2.0) | Proven: boot loader SAPP card path, Device 3 / Model 6 | Z 6 lineage (Inference); far from Z 7 code |
| Z 50 | C 2.60, 2025-04-23 | Origami-Forever/nikon-z50-3x3-grid (MIT); ha1vk/wonder-lantern-z50-firmware and Aristyo2006/z50-HighBitrate (no license); chen001-design/nikon-z50-downloads (MIT + GPL parts) | None found | None known | None close; DX family with Z 30 (Inference) |
| Z fc | C 1.81, 2026-06-02 (Nikon EU article still says 1.80) | PuzzleFF/zfc-patchkit (MIT); lIrrin67/wonder-lantern-zfc (MIT); WuYan-JH/Wonder-Lantern-Z-fc (no license) | None found | None known | None close; shares code with Z 30 |
| Z 30 | C 1.20, 2025-05-07 | WonderLantern/wonder-lantern-z30 (MIT, some files Community); WonderLantern/z30-sapp (MIT, docs only) | Yes: WonderLantern/z30-qemu (GPL-2.0) | SAPP path found (Device 3 / Model 10); one repair claimed on Reddit, code withdrawn | None close; DX family |

Z 7 and Z 7II rows are included for reference.

## Z 6

### Firmware

- Latest: C 3.80, released 2025-05-13, file `Z_6_0380.bin` (https://downloadcenter.nikonimglib.com/en/products/493/Z_6.html, https://downloadcenter.nikonimglib.com/en/download/fw/557.html).
- The Nikon EU article lists Z6 C 3.80, 13/05/2025 (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB). Verified.

### Public extension work

- WonderLantern/WonderLantern-z6: shutter sound, long exposure with countdown, framing guides on C 3.80 (https://github.com/WonderLantern/WonderLantern-z6). License is the "Wonder Lantern Community License": free distribution only, no selling, modified public versions must use the same license (https://github.com/WonderLantern/WonderLantern-z6/blob/main/LICENSE). GitHub reports `NOASSERTION` (https://api.github.com/repos/WonderLantern/WonderLantern-z6). The repo ships a modified main firmware `EG162080.BIN` (https://github.com/WonderLantern/WonderLantern-z6/blob/main/README.en.md). The old URL `vic2349/Wonder-Lantern` now redirects to this repo (https://github.com/vic2349/Wonder-Lantern).
- Plena258/Plena258-NIKON-Z6-BIN-restore: a fix to the cracked Z 6 firmware so Wi-Fi works again. No license. It ships `Grid.BIN` and `Shuttersound.bin` card files (https://github.com/Plena258/Plena258-NIKON-Z6-BIN-restore).
- summershrimp/NikonUnlock: HDMI RAW and language unlock over PTP for Z6/Z7 C 3.80, validated on one Z6. No license (https://github.com/summershrimp/NikonUnlock).
- iampaulc/nikon-z6-firmware-tools publishes a Ghidra decompile of Nikon firmware (https://github.com/iampaulc/nikon-z6-firmware-tools). Do not use (see License caveats).
- No MIT extension code for the Z 6 was found.

### QEMU

- WonderLantern/z6-qemu: "Experimental Nikon Z6 C 3.80 machine for QEMU 10.2.4", GPL-2.0-or-later. Its README says z7-qemu "provided the starting point for this Z6 port" (https://github.com/WonderLantern/z6-qemu).

### Recovery

- None known. No SAPP or rescue work for the Z 6 was found in the repos above.

### Closeness to a body we have (Z 7)

- Same version number and same release date: Z 6 and Z 7 are both C 3.80 on 2025-05-13 (https://downloadcenter.nikonimglib.com/en/download/fw/557.html, https://downloadcenter.nikonimglib.com/en/download/fw/558.html).
- Changelogs match word for word, with only the model name changed, for 3.50→3.60, 3.60→3.70, 3.70→3.80, 3.30→3.31, 3.31→3.40 and 3.00→3.10. Some entries differ (3.20→3.30, 2.20→3.00), and the Z 7 has extra 1.0x versions (same two pages).
- Nikon serves one online manual for both: `onlinemanual.nikonimglib.com/z7_z6/` (https://downloadcenter.nikonimglib.com/en/products/493/Z_6.html).
- NikonUnlock says "shared KEY tables established by firmware analysis" for Z6 and Z7 on C 3.80 (https://github.com/summershrimp/NikonUnlock).
- z6-qemu was built from z7-qemu (https://github.com/WonderLantern/z6-qemu).
- Inference: the Z 6 is the closest body to our Z 7 C 3.80 port. Addresses will still differ and need mapping.

## Z 7 (reference, we have it)

- Latest: C 3.80, 2025-05-13, `Z_7_0380.bin` (https://downloadcenter.nikonimglib.com/en/download/fw/558.html).
- WonderLantern/wonder-lantern-z7: MIT (https://github.com/WonderLantern/wonder-lantern-z7/blob/main/LICENSE). Its notices say files tagged `LicenseRef-Wonder-Lantern-Community` (grid and settings research) use the Community License (https://github.com/WonderLantern/wonder-lantern-z7/blob/main/THIRD_PARTY_NOTICES.md).
- tylermcm/nikon-z7-extensions (old name tylermcm/WonderLanternZ7 redirects here): no top-level license. It vendors MIT code from JKWTCN, GPL-2.0 z7-qemu, and Community-licensed sound files (https://github.com/tylermcm/nikon-z7-extensions/blob/main/UPSTREAMS.json).
- QEMU: WonderLantern/z7-qemu, GPL-2.0 (https://github.com/WonderLantern/z7-qemu).

## Z 6II

### Firmware

- Latest: C 1.70, released 2025-06-03, file `Z6_2_0170.bin` (https://downloadcenter.nikonimglib.com/en/products/556/Z_6II.html, https://downloadcenter.nikonimglib.com/en/download/fw/560.html). Matches the Nikon EU article (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB).

### Public extension work

- xioi/z6iifw_patch: SD module loader and modules for Z 6II C 1.70 (portrait UI, recording limit removal, video orientation, RAW video). Repo license MIT (https://github.com/xioi/z6iifw_patch/blob/main/LICENSE). Its loader is "ported from JKWTCN/z7ii-extensions" (https://github.com/xioi/z6iifw_patch/blob/main/docs/research-notes.md).
- License warning: `decrypt_firmware.py` and `repack_firmware.py` in xioi/z6iifw_patch have the same Git blob hashes as the GPL-3.0 files in WonderLantern/nikon-fw-key-tool (https://github.com/xioi/z6iifw_patch/blob/main/decrypt_firmware.py, https://github.com/WonderLantern/nikon-fw-key-tool/blob/main/decrypt_firmware.py). Inference: those two files are GPL-3.0 despite the repo's MIT label.
- Findefor/Z6ModKit: MIT, offline research on video, service protocol and recovery. It says it has no installable patch and no validated recovery procedure (https://github.com/Findefor/Z6ModKit).
- xtd1145/Z62-Argus: patch pack (pre-capture, burst, AF). No license (https://github.com/xtd1145/Z62-Argus).
- xtd1145/z6ii-fw-lab: analysis scripts and QEMU scaffold. No license (https://github.com/xtd1145/z6ii-fw-lab).
- summershrimp/NikonUnlock: experimental HDMI RAW for Z6 II/Z7 II C 1.70, no hardware validation. No license (https://github.com/summershrimp/NikonUnlock).

### QEMU

- abaeyens/qemu-expeed: "A QEMU emulator of the Nikon Z 6II digital camera and its dual Expeed 6 SoC processors", firmware 1.70, GPL-2.0 (https://github.com/abaeyens/qemu-expeed). Live view, menus, playback and silent stills work. AF, lens and EVF do not (same page).
- Others, all GPL-2.0: new-Beginner/z62-qemu (https://github.com/new-Beginner/z62-qemu), new-Beginner/nikon-z62-qemu (https://github.com/new-Beginner/nikon-z62-qemu), Fly-beep-256/z62_qemu (https://github.com/Fly-beep-256/z62_qemu).
- xioi/z6iifw_patch used qemu-expeed to test its loader and modules (https://github.com/xioi/z6iifw_patch/blob/main/docs/third-party-repos.md).

### Recovery

- None known. Findefor/Z6ModKit found no reproducible Z 6II fault-recovery demonstration and says "Recovery after interruption remains open" (https://github.com/Findefor/Z6ModKit/blob/main/docs/RESEARCH.md).

### Closeness to a body we have (Z 7II)

- Both use Dual EXPEED 6 per Nikon's FAQ (https://nij.nikon.com/support/faq/products/article?articleNo=000059926) and the qemu-expeed author's blog (https://arnebaeyens.com/blog/2026/doom-on-nikon-z6ii).
- The changelogs for 1.40→1.50, 1.50→1.60, 1.60→1.61, 1.61→1.62 and 1.62→1.70 match word for word, with only the model name changed. Earlier histories differ a little: Z 6II has 1.02, Z 7II has 1.31 (https://downloadcenter.nikonimglib.com/en/download/fw/560.html, https://downloadcenter.nikonimglib.com/en/download/fw/561.html).
- xioi ported the JKWTCN loader, checksums, relocation and portrait code to the Z 6II. Its notes say Z7II and Z6II RAM cannot be shifted by one uniform offset. Each function was matched by bytes, call graph and literal pools. The NEF subsystem has the same structure and layout at different addresses (https://github.com/xioi/z6iifw_patch/blob/main/docs/research-notes.md).
- Its third-party notes say Z7II release packages cannot be used on the Z6II as is, because code and RAM addresses differ (https://github.com/xioi/z6iifw_patch/blob/main/docs/third-party-repos.md).
- Inference: the Z 6II is the closest body to our Z 7II port. A public MIT port shows the Z 7II loader design works on it.

## Z 7II (reference, we have it)

- Latest: C 1.70, 2025-06-03, `Z7_2_0170.bin` (https://downloadcenter.nikonimglib.com/en/products/558/Z_7II.html, https://downloadcenter.nikonimglib.com/en/download/fw/561.html).
- JKWTCN/z7ii-extensions: MIT (https://github.com/JKWTCN/z7ii-extensions/blob/main/LICENSE). No nikon-fw-key-tool file names were found in its tree (https://api.github.com/repos/JKWTCN/z7ii-extensions/git/trees/HEAD?recursive=1).
- QEMU: nightglasses/z7ii-qemu, a diagnostic machine for Z7II C1.70. No license file was found (https://github.com/nightglasses/z7ii-qemu). Inference: as a QEMU derivative it carries GPL-2.0 obligations.
- Fenestra issue #23 asks about a Z7 II port and whether the Z 5 card rescue applies. It has no answer yet (https://github.com/WonderLantern/Fenestra/issues/23).

## Z 5

### Firmware

- Latest: C 1.50, released 2025-06-10, file `Z_5_0150.bin` (https://downloadcenter.nikonimglib.com/en/products/552/Z_5.html, https://downloadcenter.nikonimglib.com/en/download/fw/562.html). Matches the Nikon EU article (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB).

### Public extension work

- youyli03/z5mod: SD module SDK and firmware patcher for Z 5 C 1.50. MIT, except one 768-byte XOR mask derived from Nikon firmware and the third-party audio under `resource/` (https://github.com/youyli03/z5mod/blob/main/LICENSE).
- WonderLantern/wonder-lantern-z5: LUTs, histogram, grids, zebra and more. MIT (https://github.com/WonderLantern/wonder-lantern-z5/blob/main/LICENSE). It builds on z5mod's loader and SDK (https://github.com/WonderLantern/wonder-lantern-z5/blob/main/NOTICE.md).
- 11ly322/nextz5-fw: firmware container research and tooling. MIT (https://github.com/11ly322/nextz5-fw).
- PuzzleFF/nikon-z-region-unlock: language list unlock via service mode, verified on Z5 C 1.50. MIT (https://github.com/PuzzleFF/nikon-z-region-unlock).
- Warning from the Z 5 project: going back to stock with Nikon's full package also reflashes EX, VR and touch. One user's camera died after pulling the battery during that step (https://github.com/WonderLantern/wonder-lantern-z5/blob/main/README.en.md).

### QEMU

- WonderLantern/z5-qemu: experimental Z5 C 1.50 machine, GPL-2.0. Its NOTICE says it was adapted from z6-qemu, which builds on z7-qemu (https://github.com/WonderLantern/z5-qemu/blob/main/UPSTREAM-NOTICE.md).

### Recovery

- Proven on one camera. The Z 5 boot loader (`DSC BootLoader Ver.0.04`) loads `SAPP*.BIN` from card slot 1 when EX raises a GPIO. The file is recognized by its last 16 bytes: "SAPP", load address, device 3, model 6. There is no signature or CRC (https://github.com/WonderLantern/z5-sapp-rescue/blob/main/README.en.md).
- On a Z 5 bricked on purpose (MAIN block 1 erased), a rescue program rewrote the block and the camera recovered. Entry needs OK + MENU + zoom-in held while inserting the battery (same page).
- Limits: MAIN only. A broken boot block or EX needs a chip programmer. The camera-side programs were withdrawn on 2026-12-02. Only docs and offline log tools remain, under MIT (same page and https://github.com/WonderLantern/z5-sapp-rescue/blob/main/LICENSE).

### Closeness to a body we have

- The Z 5 emulator was made by regenerating source from a fixed z6-qemu revision (https://github.com/WonderLantern/z5-qemu/blob/main/README.md, https://github.com/WonderLantern/z5-qemu/blob/main/UPSTREAM-NOTICE.md). Inference: the Z 5 hardware model is close to the Z 6.
- Main module names: Z 5 `EG165050.BIN` (https://github.com/WonderLantern/wonder-lantern-z5/blob/main/README.en.md), Z 6 `EG162080.BIN` (https://github.com/WonderLantern/WonderLantern-z6). Guess: the shared "16xx" prefix points to one platform family.
- The Z 5 1.43→1.50 changelog has the same items as the Z 6II/Z 7II 1.62→1.70 changelog: power zoom support and Russian for Middle East units (https://downloadcenter.nikonimglib.com/en/download/fw/562.html, https://downloadcenter.nikonimglib.com/en/download/fw/560.html). Inference: this shows a shared release cadence, not shared code.
- xioi says the z5mod loader mechanism cannot be applied to the Z 6II directly (https://github.com/xioi/z6iifw_patch/blob/main/docs/third-party-repos.md).
- Inference: the Z 5 is not close to our Z 7 or Z 7II code. It is closest to the Z 6, which we do not have yet.

## Z 50

### Firmware

- Latest: C 2.60, released 2025-04-23, file `Z_50_0260.bin` (https://downloadcenter.nikonimglib.com/en/products/526/Z_50.html, https://downloadcenter.nikonimglib.com/en/download/fw/555.html). Matches the Nikon EU article (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB).

### Public extension work

- Origami-Forever/nikon-z50-3x3-grid: data-only grid patch for C 2.60. MIT (https://github.com/Origami-Forever/nikon-z50-3x3-grid/blob/main/LICENSE).
- ha1vk/wonder-lantern-z50-firmware: custom shutter sound on C 2.60. No license. It ships a patched module `eg1630_026000_patch.bin` (https://github.com/ha1vk/wonder-lantern-z50-firmware).
- Aristyo2006/z50-HighBitrate: data-only bitrate patch tested on a Z 50 C 2.60. No license (https://github.com/Aristyo2006/z50-HighBitrate).
- chen001-design/nikon-z50-downloads ("Z50 Lab"): sound and battery voltage. Root license is MIT, but the builder keeps GPL-3.0-only parts. It says "No unbricking procedure has been verified" (https://github.com/chen001-design/nikon-z50-downloads/blob/main/LICENSE-SCOPE.md, https://github.com/chen001-design/nikon-z50-downloads/blob/main/README.en.md).
- Fenestra issue #22 (open, 0 comments, opened 2026-12-02): a Z 50 owner (platform 1630, C 2.60) volunteers. They have used nikon-fw-key-tool to unpack `eg1630_026000.bi` and `ex1630_021000.bi`. They have no C or reverse-engineering experience. They offer to run RAM dumpers, test builds on hardware, and send logs (https://github.com/WonderLantern/Fenestra/issues/22).

### QEMU

- None found. Searches for Z50 QEMU returned nothing (https://github.com/search?q=z50-qemu&type=repositories).

### Recovery

- None known. Z50 Lab says no unbricking procedure has been verified (https://github.com/chen001-design/nikon-z50-downloads/blob/main/README.en.md).

### Closeness to a body we have

- Not close to Z 7 or Z 7II. It is a DX body (https://downloadcenter.nikonimglib.com/en/products/526/Z_50.html).
- The stock High bitrate table on the Z 50 (144/120, 56/48, 28/24) matches the Z 30 "Stock" column exactly. The patched values match the Z 30 "High quality" profile (https://github.com/Aristyo2006/z50-HighBitrate, https://github.com/WonderLantern/wonder-lantern-z30/blob/main/README.en.md). Inference: the Z 50 and Z 30 share encoder tables and likely more DX code.

## Z fc

### Firmware

- Latest: C 1.81, released 2026-06-02, file `Z_fc_0181.bin`. It fixes a blank monitor with "Prioritize viewfinder" (https://downloadcenter.nikonimglib.com/en/products/574/Z_fc.html, https://downloadcenter.nikonimglib.com/en/download/fw/593.html).
- The Nikon EU article still lists Zfc C 1.80, 23/04/2025 (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB). That is out of date. Public Z fc work targets C 1.81 (https://github.com/PuzzleFF/zfc-patchkit).

### Public extension work

- PuzzleFF/zfc-patchkit: camera-verified patches for C 1.81 (frame masks, zebra, shutter sound, video limits). MIT for original code only (https://github.com/PuzzleFF/zfc-patchkit).
- lIrrin67/wonder-lantern-zfc: Z fc port of the wonder-lantern-z30 module architecture. MIT for original code (https://github.com/lIrrin67/wonder-lantern-zfc/blob/main/LICENSE). It says the same kernel code builds for both Z fc C 1.81 and Z30 C 1.20 (https://github.com/lIrrin67/wonder-lantern-zfc).
- WuYan-JH/Wonder-Lantern-Z-fc: 24 features via a card patch, and it ships a loader firmware `EG198581.BIN`. No repo license. Its notices say it ports Z30 code, including Community-licensed parts (https://github.com/WuYan-JH/Wonder-Lantern-Z-fc/blob/main/THIRD_PARTY_NOTICES.md).
- PuzzleFF/nikon-z-region-unlock: language unlock verified on Z fc C 1.81. MIT (https://github.com/PuzzleFF/nikon-z-region-unlock).
- iampaulc/nikon-zfc-firmware-tools publishes a Ghidra decompile of `eg1985_018100` (https://github.com/iampaulc/nikon-zfc-firmware-tools). Do not use.

### QEMU

- None found (https://github.com/search?q=zfc+qemu&type=repositories).

### Recovery

- None known.

### Closeness to a body we have

- Not close to Z 7 or Z 7II. Its closest public relative is the Z 30, since one codebase builds for both (https://github.com/lIrrin67/wonder-lantern-zfc).

## Z 30

### Firmware

- Latest: C 1.20, released 2025-05-07, file `Z_30_0120.bin` (https://downloadcenter.nikonimglib.com/en/products/603/Z_30.html, https://downloadcenter.nikonimglib.com/en/download/fw/556.html). Matches the Nikon EU article (https://www.nikonimgsupport.com/eu/BV_article?articleNo=000066913&lang=en_GB).

### Public extension work

- WonderLantern/wonder-lantern-z30: loader firmware plus card patch with about 20 features. MIT, except the files listed in THIRD_PARTY_NOTICES (sound, menu framework, aspect, date stamp, portrait, tracking, LUT and others), which use the Community License (https://github.com/WonderLantern/wonder-lantern-z30/blob/main/LICENSE, https://github.com/WonderLantern/wonder-lantern-z30/blob/main/THIRD_PARTY_NOTICES.md).
- Note: the menu framework files (`features/menu/*.py`) are Community-licensed (same notices page). Those are the parts other ports reuse most.
- WonderLantern/z30-sapp: MIT. All code, data and reverse-engineering notes were removed. Only a design write-up remains (https://github.com/WonderLantern/z30-sapp/blob/main/README_EN.md).

### QEMU

- WonderLantern/z30-qemu: experimental Z30 C1.20 machine based on z7-qemu, GPL-2.0 (https://github.com/WonderLantern/z30-qemu).

### Recovery

- SAPP path found. The Z30 README says the boot region facts were "recovered from hardware": strap `0x0428201C` bit 9, `A:\SAPP*.BIN`, a 16-byte trailer with Device 3 / Model 10, then load and jump (https://github.com/WonderLantern/wonder-lantern-z30/blob/main/README.en.md).
- z30-sapp's description says "Bare-metal SAPP.BIN for Nikon Z30 (LCD bring-up from NOR BootLoader)" (https://github.com/WonderLantern/z30-sapp). Inference: custom code did run from the card on a Z 30.
- The `docs/BOOTLOADER.md` that the Z30 README points to is gone from z30-sapp, which now has one commit with only README and LICENSE (https://github.com/WonderLantern/z30-sapp).
- A Reddit post by the tool's author says it restored a Z 30 bricked by a failed firmware update (https://www.reddit.com/r/Nikon/comments/1yaxfgr/i_built_an_opensource_sapp_recovery_tool_to/). The code has since been withdrawn and no log or write-up of that repair is public. The Z 5 is the only body with a documented repair (https://github.com/WonderLantern/z5-sapp-rescue/blob/main/README.en.md).

### Closeness to a body we have

- Not close to Z 7 or Z 7II. Its emulator reuses z7-qemu (https://github.com/WonderLantern/z30-qemu). Inference: that shows shared EXPEED 6 peripherals, not shared camera code.

## Cross-body tools

- WonderLantern/nikon-fw-key-tool: key recovery and decryption for Z 5, Z 6, Z 6II, Z 7, Z 7II, Z 8, Z 9, Z 30, Z 50 and Z fc. Repacking with signatures only for Z 8 and Z 9. GPL-3.0 (https://github.com/WonderLantern/nikon-fw-key-tool).
- WonderLantern/Fenestra: modular runtime with a shared core and `.wlm` SDK. It targets ZR C1.10 and Z9 C5.32 (EXPEED 7) today. CC BY-NC-SA 4.0 (https://github.com/WonderLantern/Fenestra, https://github.com/WonderLantern/Fenestra/blob/main/LICENSE).

## License caveats

- WonderLantern/WonderLantern-z6 uses the Wonder Lantern Community License, not MIT. Verified: the LICENSE file allows use, change and sharing, but only free of charge, and modified public versions must keep the same license (https://github.com/WonderLantern/WonderLantern-z6/blob/main/LICENSE). It is not OSI open source, as the Z30 project's notices also say (https://github.com/WonderLantern/wonder-lantern-z30/blob/main/THIRD_PARTY_NOTICES.md).
- The same Community License covers listed files inside otherwise-MIT repos: wonder-lantern-z30 (https://github.com/WonderLantern/wonder-lantern-z30/blob/main/THIRD_PARTY_NOTICES.md) and wonder-lantern-z7 (https://github.com/WonderLantern/wonder-lantern-z7/blob/main/THIRD_PARTY_NOTICES.md). Check every file's SPDX tag before taking anything.
- Fenestra is CC BY-NC-SA 4.0. It is non-commercial and share-alike, so it is not MIT-compatible (https://github.com/WonderLantern/Fenestra/blob/main/LICENSE).
- GPL code: all QEMU repos (z5, z6, z7, z30 qemu, qemu-expeed, z62 emulators) are GPL-2.0. nikon-fw-key-tool is GPL-3.0. Z50 Lab has GPL-3.0-only parts (links above).
- xioi/z6iifw_patch is labeled MIT but holds two files identical to GPL-3.0 nikon-fw-key-tool files (https://github.com/xioi/z6iifw_patch/blob/main/repack_firmware.py, https://github.com/WonderLantern/nikon-fw-key-tool/blob/main/repack_firmware.py). Take only the loader and module code, after checking each file.
- No license at all (all rights reserved by default): summershrimp/NikonUnlock, ha1vk/wonder-lantern-z50-firmware, Aristyo2006/z50-HighBitrate, xtd1145/Z62-Argus, xtd1145/z6ii-fw-lab, WuYan-JH/Wonder-Lantern-Z-fc, Plena258/Plena258-NIKON-Z6-BIN-restore, nightglasses/z7ii-qemu (repo pages above). Read only. Do not copy.
- Repos that ship Nikon-derived binaries or decompiles: WonderLantern-z6 (`EG162080.BIN`), ha1vk (`eg1630_026000_patch.bin`), WuYan-JH release `EG198581.BIN`, and the iampaulc `*-firmware-tools` decompiles (links above). Do not use these as sources.
- MIT exclusions: z5mod excludes its Nikon-derived XOR mask and its audio (https://github.com/youyli03/z5mod/blob/main/LICENSE).
- Rule for Aspeculum: only MIT-compatible code may enter the core, SDK or modules. Never take GPL code (GPL-2.0 or GPL-3.0). Do not take Community-licensed or CC BY-NC-SA code either. Emulators can be used as separate tools, but their code must not be copied into Aspeculum (https://github.com/Mitsugoshi/Aspeculum).

## Next port, ranked

1. **Z 6II.** It is the near-twin of our Z 7II (Dual EXPEED 6, matching 1.40–1.70 changelogs). xioi/z6iifw_patch already moved the JKWTCN MIT loader to it, and qemu-expeed is the most complete EXPEED 6 emulator. Risks: no recovery path, addresses need mapping one by one, two GPL files in the xioi repo must be avoided, and we need a tester who owns the body.
2. **Z 6.** It shares version numbers, release dates, most changelog text and the online manual with our Z 7 C 3.80, and z6-qemu was built from z7-qemu. There is no MIT extension code to learn from (WonderLantern-z6 is Community-licensed) and no recovery path. We need a tester.
3. **Z 5.** It is the only body with a proven no-disassembly recovery (SAPP, Device 3 / Model 6), it has MIT prior art (z5mod, wonder-lantern-z5), and it has QEMU. Its code is far from our Z 7/Z 7II ports, so this is a new port, not a near-copy. We need a tester, and we must warn users about full-package restores.
4. **Z 30.** It has rich MIT prior art (with Community-licensed menu files to avoid), QEMU, and a SAPP path found on hardware (Device 3 / Model 10). A bricked-camera repair is not shown in public and the rescue code was withdrawn. It is a DX body far from our code. We need a tester.
5. **Z fc.** It has MIT work (zfc-patchkit, lIrrin67) and shares code with the Z 30. It has no QEMU and no recovery path. Note the current firmware is C 1.81, not 1.80.
6. **Z 50.** A volunteer tester exists (Fenestra #22), but they cannot write patches. There is no QEMU, no recovery path, and little MIT prior art (one data-only grid patch). Inference: work on the Z 30 port would carry over best, because the two bodies share encoder tables.
