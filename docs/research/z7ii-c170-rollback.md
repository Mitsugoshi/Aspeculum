# Z 7II C 1.70 rollback options (before installing the JKWTCN host)

December 10, 2026. Public sources only. No camera, card or firmware file was used.
Claims carry a URL. Lines marked **Guess** or **Inference** are not backed by a
direct report.

Target body: Z 7II, firmware C 1.70, lens firmware LF 1.04. Plan: install the
JKWTCN `1.70-r5` host, then run the Aspeculum core as `Z72APP.BIN`. See
[the host study](z7ii-c170-host.md).

## Summary

1. **Same-version reflash is not supported by Nikon on paper, but works in
   practice for host packages.** Nikon lists C 1.70 as an update for C 1.00 to
   1.62 only. Yet every JKWTCN host is itself a C 1.70 package that owners flash
   onto C 1.70 cameras, and over older hosts. No public report shows stock
   C 1.70 being flashed over a host. That step is the one to confirm.
2. **JKWTCN documents no return to stock.** Their only rollback is "remove
   `Z72APP.BIN`": the host stays in the camera but idles. Host revisions are
   replaced by flashing a newer host. No rollback reports, good or bad, appear
   in their issues.
3. **No card recovery path is known for the Z 7II.** A boot-loader card path
   (`SAPP*.BIN`) is proven on the Z 5 and the Z 30. Nobody has shown it on a
   Z 7II. Until someone does, a failed flash on the Z 7II means Nikon service.

## 1. Does Nikon's updater accept C 1.70 over C 1.70?

### What Nikon says

- The C 1.70 package (`Z7_2_0170.bin`) lists "Supported camera firmware
  versions: C firmware versions 1.00–1.62".
  <https://downloadcenter.nikonimglib.com/en/download/fw/561.html>
- The same page says: "You will not need to download or install this update if
  the firmware listed above is already installed." It does not say the camera
  refuses it.
  <https://downloadcenter.nikonimglib.com/en/download/fw/561.html>
- The update is started from Setup menu > Firmware version > Update. The file
  must be in the card root, in the primary slot, and only one `.bin` file for
  the product may be on the card.
  <https://downloadcenter.nikonimglib.com/en/download/fw/561.html>,
  <https://nij.nikon.com/support/faq/products/article?articleNo=000056081>,
  <https://nij.nikon.com/support/faq/products/article?articleNo=000056090>
- Nikon Asia's FAQ says "Updates are forward-only" when asked about reverting.
  <https://www.nikon-asia.com/articles/keeping-your-mirrorless-camera-up-to-date-firmware-guide>
- Nikon service centers in Japan update firmware for free (shipping extra).
  <https://nij.nikon.com/support/faq/products/article?articleNo=000056081>

### What users report (Z series, any version)

- Z 6, 2020: an owner tried an older file and said the camera "only reckon[s]
  newer version of file".
  <https://www.dpreview.com/forums/threads/nikon-z-firmware-backward-downgrade-possible.4458372>
- The same thread, 2021: another owner says rollback is easy and reports
  rolling back for the first time.
  <https://www.dpreview.com/forums/threads/nikon-z-firmware-backward-downgrade-possible.4458372>
- Z 9, 2026: an owner says they "reinstalled previous firmware versions,
  several times".
  <https://www.dpreview.com/forums/threads/i-think-i-just-bricked-my-nikon-z5ii.4865679>
- Reports conflict and none is about the Z 7II or about reinstalling the same
  version.

### What the extension projects show

- The JKWTCN builder writes its output as `Z7_2_0170.bin`, built from the stock
  C 1.70 package, and owners flash it "following Nikon's standard firmware
  update procedure" on C 1.70 cameras.
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/README.en.md>,
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/quick-start.md>
- Hosts are replaced by flashing a newer host. Release notes ask owners to
  update to `1.70-r3`, then `1.70-r4`, then recommend `1.70-r5`.
  <https://github.com/JKWTCN/z7ii-extensions/releases/tag/build-master>,
  <https://github.com/JKWTCN/z7ii-extensions/releases/tag/v0.28.0>,
  <https://github.com/JKWTCN/z7ii-extensions/releases/tag/v0.32.0>
- Wonder Lantern Z7 flashes its loader onto C 3.80 bodies and tells owners
  "the new version number is still C 3.80"; stop if the Update item is missing
  or the target version is not 3.80.
  <https://github.com/WonderLantern/wonder-lantern-z7>
- Wonder Lantern Z30 says: "As long as the update page opens, you can return to
  stock firmware; every loader firmware the project hands out is checked for
  this first." It also records that "firmware updates are confirmed on camera"
  with the loader installed.
  <https://github.com/WonderLantern/wonder-lantern-z30/blob/main/README.en.md>

### Reading

- **Inference.** The Z 7II updater does accept a package that reports C 1.70 on
  a camera that already reports C 1.70. Otherwise no JKWTCN host could be
  installed on a C 1.70 camera, and no `r3` to `r5` upgrade could happen.
- **Inference.** If the version check is the only gate, stock C 1.70 over a
  C 1.70 host should be accepted the same way.
- **Unknown.** Whether the updater checks anything beyond the version (for
  example, refuses a file whose contents match what is installed). No public
  source answers this for the Z 7II.
- **Guess.** The Z 30 project's statement suggests the same holds on another
  EXPEED 6 body, but the Z 30 is a different model with a different loader.

## 2. How do JKWTCN users roll back to stock?

- Documented rollback: remove `Z72APP.BIN`. "Removing it restores the camera's
  original functionality." The host stays installed.
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/quick-start.md>
- Their quick start also says: remove `Z72APP.BIN` from the card before any
  firmware update, keep the battery charged, do not power off, and remove
  third-party lenses and adapters.
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/quick-start.md>
- Their README warns that flashing can brick the camera and may need
  professional repair. It offers no recovery path beyond that.
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/README.en.md>
- There is no document on reflashing stock C 1.70. The `docs/` folder has no
  such page.
  <https://github.com/JKWTCN/z7ii-extensions/tree/main/docs>
- Their issue tracker has three issues (a roadmap, a pixel shift bug and a
  portrait video bug). None mentions rollback, stock reflash or a failed flash.
  <https://github.com/JKWTCN/z7ii-extensions/issues?q=is%3Aissue>
- The owner points users to a QQ group for feedback. Reports there are not
  public.
  <https://github.com/JKWTCN/z7ii-extensions/issues/7>
- The release that shipped `1.70-r3` documents a host failure mode: the module
  could fail to load after reinserting the battery, leaving only stock menus.
  This was fixed by flashing a new host, not by returning to stock.
  <https://github.com/JKWTCN/z7ii-extensions/releases/tag/build-master>
- **Inference.** Every host owner who moved from `r1`-`r3` to `r4` or `r5` did a
  C 1.70-over-C 1.70 flash with no public failure reports. That is indirect
  evidence the update path itself is reliable on this body.

## 3. Is there a boot-loader or card recovery path for the Z 7II?

### Known on other bodies

- **Z 5 (C 1.50).** The boot loader (`DSC BootLoader Ver.0.04`) loads
  `SAPP*.BIN` from slot 1 when the body controller (EX) sets a GPIO at reset.
  The file is recognized only by a 16-byte trailer (`SAPP`, load address,
  Device 3, Model 6). There is no signature or CRC. A rescue program on this
  path repaired a deliberately broken MAIN on 2026-12-02 without opening the
  camera.
  <https://github.com/WonderLantern/z5-sapp-rescue>
- Entry on the Z 5: with power off, hold OK + MENU + zoom, then insert the
  battery. Turning the switch on is not enough once MAIN is broken.
  <https://github.com/WonderLantern/z5-sapp-rescue>
- The Z 5 notes say this "may also hold for other Nikon Z bodies with the same
  kind of boot loader, but each must be checked." It does not help if the boot
  block or EX firmware is damaged.
  <https://github.com/WonderLantern/z5-sapp-rescue>
- **Z 30 (C 1.20).** The same path exists: strap bit, `A:\SAPP*.BIN`, 16-byte
  trailer with Device 3 / Model 10. A SAPP rescue restored a Z 30 bricked by a
  failed update. The code has since been withdrawn; only the design notes
  remain.
  <https://github.com/WonderLantern/wonder-lantern-z30/blob/main/README.en.md>,
  <https://github.com/WonderLantern/z30-sapp>,
  <https://www.reddit.com/r/Nikon/comments/1yaxfgr/i_built_an_opensource_sapp_recovery_tool_to/>

### Known about the Z 7II

- The Z 7II package holds separate master and slave main images
  (`eg..._mas_...`, `eg..._sla_...`).
  <https://github.com/WonderLantern/nikon-fw-key-tool>
- The JKWTCN host patches both master and slave images.
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/README.en.md>
- No public source describes a Z 7II boot loader, a SAPP path, its trailer
  model ID, or a key combination. No Z 7II has been reported recovered by card.

### Not known

- Whether the Z 7II boot loader has a SAPP path at all. **Guess:** likely, since
  the Z 5 and Z 30 (both EXPEED 6) have one, but unproven.
- The entry condition and key combination on the Z 7II.
- How the second EXPEED 6 behaves on that path. A dual-processor body may need
  both images checked.
- Whether a failed host flash would damage only MAIN (recoverable in principle)
  or the boot area (needs a chip programmer).

## 4. What to confirm on the camera before flashing (read-only)

All of these only read. None writes to the camera.

1. **Firmware version screen.** Setup menu > Firmware version shows `C 1.70`
   and `LF 1.04`. Take a photo of the screen.
   <https://downloadcenter.nikonimglib.com/en/download/fw/561.html>
2. **No host already present.** The "Custom firmware version" item is added by
   the JKWTCN module, so it only appears when a host has loaded one. On a stock
   body it should be missing. **Inference** from their version history.
   <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/firmware-version.md>
3. **Stock package identity.** On the computer, the stock `Z7_2_0170.bin` is
   48,494,024 bytes with SHA-256 `fc0e94f5...9b6a`, matching the builder's checks.
   Keep this file; it is the rollback image.
   <https://github.com/JKWTCN/z7ii-extensions/blob/main/tools/build-master/src/firmware.rs>,
   <https://github.com/JKWTCN/z7ii-extensions/blob/main/tools/build.py>
4. **Same-version Update offer (the key test).** On a card formatted in the
   camera, put only the stock `Z7_2_0170.bin` in the root, in the primary slot.
   Open Firmware version. Note whether an Update item appears, and which
   version the confirmation screen shows. **Then choose No.** If stock C 1.70 is
   offered over stock C 1.70, the same should hold over the host.
   (**Inference**; the Wonder Lantern Z7 guide uses the same check:
   <https://github.com/WonderLantern/wonder-lantern-z7>)
5. **Primary slot.** Note which slot is primary. The update file must be in
   that slot; the JKWTCN host reads SD first.
   <https://nij.nikon.com/support/faq/products/article?articleNo=000056081>,
   <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/quick-start.md>
6. **Saved settings.** Use Save/load menu settings to write a settings file to a
   card, and copy it off. **Guess:** it restores after a same-version reflash,
   as other users report across versions.
   <http://www.uniquephoto.com/community/qa/can-a-nikon-z6-load-saved-settings-after-a-firmware-update-and-can-firmware-be-downgraded>
7. **Power and lens.** A full Nikon battery. A Nikon Z lens or no lens; no
   third-party lens or adapter.
   <https://www.digitalcameraworld.com/tutorials/how-to-update-your-nikon-cameras-firmware>,
   <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/quick-start.md>
8. **Paid RAW video upgrade.** Note whether the Nikon RAW video upgrade is
   installed. **Guess:** it may matter, since Wonder Lantern Z7 requires bodies
   without it; JKWTCN says nothing either way.
   <https://github.com/WonderLantern/wonder-lantern-z7>

## Open questions

- Has anyone flashed stock C 1.70 over a JKWTCN host? Worth asking JKWTCN
  directly.
- Does the Z 7II have the SAPP path, and with which model ID?
- Is there a known case of a failed host flash on a Z 7II, and what fixed it?
