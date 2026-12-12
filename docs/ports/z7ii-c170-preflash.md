# Z 7II C 1.70: pre-flash checklist (JKWTCN host)

December 10, 2026. For the owner, before the first firmware update on the
Z 7II. It installs JKWTCN's `1.70-r5` host, unchanged. Aspeculum adds no host
of its own. Background: [host study](../research/z7ii-c170-host.md) and
[rollback study](../research/z7ii-c170-rollback.md).

> **Result, December 11, 2026:** done on one Z 7II (C 1.70, LF 1.04). The
> camera **offered Update for the stock C 1.70 file** over C 1.70, so a
> same-version reinstall of stock firmware is available as a way back. The
> `1.70-r5` host, built from source with the SHA-256 that JKWTCN publish, then
> flashed normally and loads modules from the XQD/CFexpress card.

Work through the steps in order. Tick each box. If a **STOP** condition is
hit, do not flash. Report back (section 6) instead.

## 0. Why this matters

- JKWTCN documents no return to stock firmware. Their only rollback is
  removing `Z72APP.BIN`, which leaves the host installed but idle.
- No card recovery path is known for the Z 7II. A failed flash likely means
  Nikon service.
- So the main goal here is to show, before flashing, that the camera will
  accept stock C 1.70 again later.

## 1. Read-only checks on the camera

None of these writes to the camera.

- [ ] **Firmware version screen.** Setup menu > Firmware version. Expect
  `C 1.70` and `LF 1.04` (with the usual lens on). Photograph the screen.
  - **STOP** if C is not 1.70.
- [ ] **Card slots.** Note which cards are in which slot. On the Z 7II, `A:` is
  the CFexpress/XQD slot and `B:` is the SD slot.
- [ ] **Primary slot.** Note the "Primary slot selection" setting in the photo
  shooting menu. Nikon's update reads the file from the primary slot.
- [ ] **Battery.** A genuine Nikon battery, fully charged. Note the percentage
  shown in Setup menu > Battery info.
- [ ] **Lens.** A Nikon Z lens or no lens (body cap). No third-party lens, no
  adapter other than FTZ/FTZ II.
- [ ] **Paid RAW video upgrade.** Note whether it is installed. JKWTCN says
  nothing either way; we want it on record.
- [ ] **Settings backup.** Setup menu > Save/load menu settings > Save. Copy the
  file to the computer.

## 2. The stock-file test (the key test)

This tells us whether the camera offers stock C 1.70 while already on C 1.70.
It never starts an update.

- [ ] Download stock C 1.70 from Nikon's Z 7II page yourself:
  <https://downloadcenter.nikonimglib.com/en/download/fw/561.html>. Extract
  `Z7_2_0170.bin`.
- [ ] Check the file (section 4, "Inputs"). **STOP** if the size or hash differs.
- [ ] Format a card **in the camera**. Copy only `Z7_2_0170.bin` to its root.
  Nothing else in the root, no other `.BIN` file.
- [ ] Put it in the primary slot. Leave the other slot empty if you can.
- [ ] Open Setup menu > Firmware version.
- [ ] Note: does an **Update** item appear? If so, open it and note the version
  the confirmation screen shows.
- [ ] **Choose No.** Do not confirm.
- [ ] Power off. Remove the card.

| Result | Meaning | Next |
| --- | --- | --- |
| Update offered, shows 1.70 | Same-version flash is accepted. Stock C 1.70 can be put back later. | Continue. |
| Update not offered | The camera may refuse a same-version stock file. We would have no known way back. | **STOP.** Report. |
| Error or other version shown | Unknown state. | **STOP.** Report. |

## 3. Card rules

These apply to every update card, now and later.

- Format in the camera. Card root holds **only** the update file.
- No other `.BIN` in the root. Nikon says the camera will not recognize the
  update if more than one firmware file is present.
- **No active module during an update.** No `Z72APP.BIN`, `Z72SLV.BIN` or
  `ASPEC\` folder on **any** card in the camera. JKWTCN also asks to remove
  `Z72APP.BIN` before updating.
- Remember the host reads modules **SD first** (slot `B:`), then CFexpress
  (`A:`). After the flash, a module on the SD card wins even if the CFexpress
  card has one too.
- Keep a separate, labeled card for updates. Do not reuse a module card for an
  update without formatting it.

## 4. Build the host from source and check it

Build the host from JKWTCN's source with `tools/build.py`, instead of running
the prebuilt `build-master.exe`. Their script checks every input and output
against fixed hashes, so a successful build is itself proof that it matches
their published r5 package.

### Inputs

| Input | Must be |
| --- | --- |
| Stock package `Z7_2_0170.bin` | 48,494,024 bytes; SHA-256 `fc0e94f57500a1f0e287c6b9a036c81a5ffceccb8432a377d645b3fa35a19b6a` |
| Master member inside it (`eg1840_mas_...`) | SHA-256 `478caf02dba41fa9144c0c4b6e1a051dc556d40e51a79a308bdd1169efb9dbbe` (checked by the script) |
| Slave member inside it (`eg1840_sla_...`) | SHA-256 `e0d2589cf036bbf8ce6e4c32f5f2bab61fe35e863660bf6a0ee8082d8a64e1bb` (checked by the script) |
| JKWTCN source | A fixed commit. Our host study read `3fa532fc`. Record the commit you use. |
| Tools | Python 3.12; LLVM `clang`, `ld.lld`, `llvm-objcopy`, `llvm-nm` on PATH |

Sources: `tools/build.py` lines 17-24 and `tools/build-master/src/firmware.rs`
line 259 in JKWTCN/z7ii-extensions.

### Expected outputs (r5)

| Output | SHA-256 |
| --- | --- |
| Complete update package | `5620bc096b66f702106156711cbd0994bc876408081727b5dab1f1e0d8c9d91e` |
| Patched master | `49d8526e6d3f872660ab408887ff62a51b4170aae650e24e5af4baf2ed4a8bc3` |
| Patched slave | `495b5fffbf4ace89ab5fc9274f3c3ad372d351533c8d188d4d1e243e8729b6b7` |

### Steps

- [ ] Get the source at a fixed commit. Read `tools/build.py`, `host/host.c`
  and `tools/build_slave.py` before running anything.
- [ ] Hash the stock package (PowerShell: `Get-FileHash Z7_2_0170.bin`).
  **STOP** if it differs from the table.
- [ ] Run, writing to a new file name:
  `python -B tools/build.py --stock-package <stock> --output <new>.bin`
- [ ] The script refuses to finish if the compiled master, the slave or the
  complete package differs from the expected hashes. It also unpacks the result
  again and compares every member.
- [ ] Check the printed report and the `<new>.bin.json` next to it:
  `package_sha256` = `5620bc09...d91e`, `host_version` = `1.70-r5`,
  `roundtrip_verified` = `true`, `changed_members` = master and slave only.
- [ ] Hash `<new>.bin` yourself and compare with the table.
- [ ] Keep a distinct name on the computer so it is never confused with the
  stock file. Copy it to the update card as `Z7_2_0170.bin`, the name JKWTCN's
  build example uses.

**STOP** if the script fails for any reason, or if any hash differs. A
different compiler version may produce a different master. That is a stop,
not something to work around.

Note: the report says `camera_verified: false`. This only means the script ran
no camera test. JKWTCN reports r5 start-up and offload verified on their
camera.

## 5. Just before flashing

- [ ] Steps 1-4 complete, no STOP hit.
- [ ] Stock `Z7_2_0170.bin` (checked) and the settings backup are saved in two
  places on the computer.
- [ ] Update card: formatted in camera, root holds only the r5 package named
  `Z7_2_0170.bin`, in the primary slot. Other slot empty.
- [ ] Battery full. Nikon lens or body cap. Daylight, no hurry. Do not touch
  buttons or open doors during the update.

The flash itself follows Nikon's normal update steps. It is outside this
checklist.

## 6. What to report back

Send these, even if a STOP was hit:

1. Photo of the Firmware version screen (C and LF versions).
2. Primary slot setting and which cards were in which slot.
3. Stock-file test result: was Update offered, and which version was shown.
4. SHA-256 of the stock package.
5. JKWTCN commit used, tool versions (`python --version`, `clang --version`).
6. The build report JSON, or the exact error text if the build failed.
7. SHA-256 of the built package.
8. Whether the paid RAW video upgrade is installed.
9. Any STOP hit, at which step, and what the camera showed.

Do not include the camera serial number in shared reports.

## Sources

- Nikon Z 7II C 1.70 page (supported versions, card root, primary slot):
  <https://downloadcenter.nikonimglib.com/en/download/fw/561.html>
- Nikon Japan update guide (one firmware file per card, primary slot, do not
  touch the camera during update):
  <https://nij.nikon.com/support/faq/products/article?articleNo=000056081>
- JKWTCN quick start (remove `Z72APP.BIN` before updating, SD before CFB, lens
  and battery advice):
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/docs/quick-start.md>
- JKWTCN README (build from source, toolchain, r5 verification note):
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/README.en.md>
- JKWTCN `tools/build.py` (input and output hashes, round-trip check):
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/tools/build.py>
- JKWTCN `tools/build-master/src/firmware.rs` (stock package size):
  <https://github.com/JKWTCN/z7ii-extensions/blob/main/tools/build-master/src/firmware.rs>
