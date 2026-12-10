# JKWTCN z7ii-extensions host study (for Aspeculum Phase 3)

Source: `JKWTCN/z7ii-extensions`, shallow clone at commit `3fa532fc` (2026-12-11 +0800),
read as data only (no scripts or binaries run). Paths below are relative to that repo.
Firmware: Nikon Z 7II C 1.70. Hosts in the wild: `1.70-r1`..`r5`; current module supports r4 and r5.

## 1. Module format the host accepts

Loader: `host/host.c` (`valid_header` 130-139, `read_module` 141-202, `load` 204-260).
Packer: `extensions/tools/module.py` (`from_elf` 224-285, `seal` 217-221). Linker script: `extensions/sdk/module.ld`.

| Item | Value | Where |
|---|---|---|
| File name | `B:\Z72APP.BIN` (SD) or `A:\Z72APP.BIN` (CFexpress), card root only, hard-coded | host.c:211 |
| Slot order | SD first, then CFexpress; first slot that has the file wins | host.c:375-384 |
| Header | 64 bytes, 16 LE words | dual_host.h:19, module.py:280 |
| w0 magic | `Z72M` = 0x4d32375a (`Z72S` for slave) | host.c:133, module.py:279 |
| w1 ABI | 1 (`Z72_ABI`) | abi/z72.h:5 |
| w2 target | 0x01700072 (C 1.70, Z 7II) | abi/z72.h:6 |
| w3 | total file size, must equal actual size | host.c:133,136 |
| w4 image size | nonzero, multiple of 64 | host.c:134 |
| w5 BSS bytes | image+BSS <= 12 MiB | host.c:134, dual_host.h:18 |
| w6 entry | even offset < image; host calls `image+entry+1` (Thumb) | host.c:117,135 |
| w7 reloc count | relocs follow image, 4 bytes each | host.c:135-136 |
| w8 CRC | zlib CRC-32 over whole file with w8 zeroed (native 0x105ad2d3) | host.c:90-97,149-151,200; module.py:217 |
| w9-w15 | must be zero (room for future fields) | host.c:137 |
| File size | 66 B .. 4 MiB | host.c:223, dual_host.h:17 |
| Relocations | only R_ARM_ABS32; list of sorted, unique, 4-aligned image offsets; each word must be < image+BSS; host adds load base | host.c:175-199, module.py:257-272 |
| Code model | clang `-mthumb -fPIC -fvisibility=hidden -ffreestanding`, cortex-a9, soft float, `--no-undefined` | module.py:298-307 |
| RAM placement | heap: native allocate `0x1034fe31(size+63,0)`, aligned up to 64; address not fixed | host.c:153-156, platform.h:8 |
| BSS | zeroed by host | host.c:240 |
| Cache | D-cache clean to PoU per line + ICIALLUIS + DSB/ISB before entry | host.c:99-112, 243 |

Entry and init contract (`abi/z72.h:8-20`, host.c:246-259):
- `u32 z72_main(const struct z72_api *api)`, called once on the host's own worker task
  (8 KiB stack, created from native task template 0x10005, host.c:412-423).
- Called only after the camera app state is up (polls 0xb1811e40, up to 100 x `delay(100)`, host.c:367-389).
- Return 0: image and BSS kept until power-off; no unload. Return nonzero: host records
  `MODULE_FAILED` but does **not** free the image (host.c:248-251), so a failed init must leave no hooks behind.
- Must return (the host task then goes dormant via tk_ext_tsk, host.c:401).

Number of modules: **exactly one** main module per boot. The host loads the first
`Z72APP.BIN` it finds and stops (host.c:383-386). The only other image is the optional
slave `Z72SLV.BIN` (section 5). Their "many features" are linked statically into the one
image through a compile-time registry (`extensions/build_modules.py` 56-159, `sdk/core/features.h` 263-312).

## 2. Host-to-module API

The host passes a single static struct (host.c:42; abi/z72.h:9-14):

| Field | Meaning |
|---|---|
| `abi, size, target` | 1, sizeof, 0x01700072. Module checks them (sdk/core/startup.c:144) |
| `system_mode()` | reads byte 0xb1818d28 (host.c:19) |
| `grid_table()` | legacy stub, always returns 0 (host.c:37-41) |

That is the whole service table. Everything else (allocation, files, tasks, menus, drawing,
time) is reached by the module through **fixed C 1.70 addresses** in the SDK headers
(`FN(addr, ...)` casts). Versioning is only `abi`/`size`/`target`; there is no capability
query. The pointer is valid for the module's lifetime, so nothing is init-only in a formal
sense; in practice the module installs all hooks inside `z72_main` (startup.c:174-197).

Extra host facts a module can read:
- Host revision: FNV-1a hash of the appended host code at 0x12497b78 plus copy size at
  0x1002c020 (`sdk/abi/host_version.h` 6-66). Detects r1, r2, r3, r4, r4-dev, r4-CFB, r5.
- Load slot and timings: anchor 0xb18aedb8 -> state; `load_diagnostics` at state+48
  (host.c:20-36, `abi/host_load_diagnostics.h`, host_version.h:31-45). r4/r5 only.

## 3. Can a module be a second-stage loader? Yes, with natives it already uses

Everything the host does to load Z72APP.BIN is available to a module at the same fixed addresses:

| Need | Native / method | Seen at |
|---|---|---|
| Find drive | slot 0x10509395(index) + ready query 0x10495c1d | sdk/storage/card_slots.h:10-17, host.c:262-267 |
| List folder | dir enumerate 0x104d3e93(path, 0x27, callback, 0xf00); 0x220-byte records | plugins/flexible_color/np3_sd_scan.h:9-20, 62-81 |
| Exists / mkdir | 0x104d3ef1(path) / 0x104d3ea5(path, 0x10) | sdk/settings/extension_settings.c:76-84 |
| Open / size / read / close | 0x104d3c01 init path, 0x104d3c05 open, size = file[6] (file[7] high word), 0x104d3d83 read, 0x104d3c91 close | sdk/storage/card_read.h:19-40, host.c:62-88 |
| CRC-32 | 0x105ad2d3(crc, data, n) | host.c:94 |
| Allocate / free | 0x1034fe31(size,0) / 0x1034fe7f(p); heap is executable (host runs the module from it; plugins run copied code from BSS) | platform.h:8-9, sdk/core/code_copy.h |
| D-cache invalidate / clean | 0x1034fa29 / 0x1034f9ed | card_read.h:9-17 |
| Publish code | inline `mcr c7,c11,1` per line + `mcr c7,c1,0` + DSB/ISB | host.c:99-112, code_copy.h:33-44 |
| Task to run the loader | template 0x103d3dff(0x10005), create 0x103dc46b, start 0x103606df | sdk/core/native_task.h:9-28 |

The host exposes none of these as services, but none is needed: the core can copy
`read_module` (host.c:141-202) almost verbatim and reuse the same Z72M header for `.apm`
files (the reserved words 9-15 can carry our extra fields; the core is the only reader).
Advice: do the module scan on the core's own task, not inside `z72_main` on the host's
8 KiB stack, or keep the scan small and stack-light.

## 4. Mapping to Aspeculum services

| Aspeculum service | What exists on Z 7II | Where |
|---|---|---|
| log | No host log. Host load diagnostics struct (above). Their log is a module feature writing `EXTENSIONS\Z72DGnnn.LOG` via file create 0x105beb2b, write 0x105bea79, close 0x105be9dd | plugins/diagnostics/export.c:12-16, 92-107 |
| settings | Module code: `?:\EXTENSIONS\<stem>.CFG` with `.TMP` and `.BAK`; magic + each word followed by its complement, up to 32 words; write temp, read back, rotate via rename 0x105beb5b / remove 0x105beb81. Drive = card the module loaded from | sdk/settings/extension_settings.h:8-18, extension_settings.c:10-18, 38-144 |
| worker | `z72_native_task_start` (8 KiB stack, chosen core byte); mutex natives 0x103d5919 / 0x103d58fb; sleep 0x103dc539(ms) | sdk/core/native_task.h, plugins/flexible_color/catalog.c:131,145 |
| display after-paint | RAM function-pointer slots, each checked to hold the native value before taking it: live update 0xb1821b38, live idle 0xb1821b5c/0xb1821b80, live key 0xb1821b30, input 0xb181d9fc, graphics task dispatch at 0xb1d413a8+0x24, display packets 0xb1d02098 / 0xb1d0da44, frame producers | sdk/core/live_hooks.h:10-18, display/graphics.c:7,41-60, display/display_packets.c:7-10,49-62, display/frame_producers.c |
| display present | No framebuffer present call. Drawing goes through native UI objects and painters, then a redraw request (e.g. 0x105218bb) | plugins/battery_percent/display.c:186-247 |
| native menu row | Copy the stock Setup menu rows (header 0xb1853e64) into module storage, add rows with dynamic ASCII label slots from 250 (label setter 0x10636a07), row ID 0x2fff-n, event table patched for 0x257/0x25c/0x270/0x27d, then republish header words 3-5 | sdk/menu/menu.h:6-14, 28-91; startup.c:160-174 |
| time | tick 0x1062e59d (ms), delay 0x103dc539 | platform.h:10-11, sdk/core/subject_af.h:49 |
| code patch (when no slot exists) | copy native code, rewrite BL calls to stubs, publish; or write through ROM alias 0xbaa00000 | sdk/core/code_copy.h, sdk/core/inline_call.c:8-60 |

Their one-owner rule matches ours: every hook install first checks the slot still holds the
native value and refuses otherwise (startup.c:144-157, graphics.c:52-53, display_packets.c:49-52).

## 5. Second processor (Z72SLV.BIN)

Only the `1.70-r5` ("dual") host has this (`-DZ72_DUAL_HOST`, tools/build.py:80).

1. Firmware: both members are patched. The slave image gets a hook at 0x100b5d22
   (`host/slave_entry.S`, `tools/build_slave.py` 17-19) that watches inter-processor service 0x42070001.
2. After the main module returns `LOADED`, the master host opens `Z72SLV.BIN` on the **same slot**
   (host.c:398, 309-353), reads the 64-byte header, and sends a request word through
   native 0x10388667(8, 'Z72S', 4, &request) (host.c:339).
3. Slave side (`host/slave_startup.c` 225-245) starts a loader task, allocates
   (0x10069db9), and publishes a receive address in its boot state at 0xc1017d60.
4. The master writes the file straight into slave RAM through the peer alias
   (0x40000000 maps slave 0xc0000000, 256 MiB) with clean-to-PoC per chunk (host.c:273-307, dual_host.h:21-59).
5. Slave loader checks the `Z72S` header (same layout, ABI 1, same target, own CRC),
   relocates, publishes caches, calls `z72_main(&{abi,size,target})` (host/slave_loader.c:67-124, abi/slave.h).

After that, master and slave talk only through shared memory: the slave image starts with a
`.z72_peer` header `{protocol, version, bytes, mailbox*}` (module.ld:4, abi/slave_peer.h:13-16,
core/subject_af_slave.c:9-11). The master finds it via the boot state and the alias
(slave_peer.h:43-55), then uses sequence numbers with explicit clean/invalidate and polling
(core/subject_af_peer.c:24-76). Slave natives used: task create 0x1003bc3c / start 0x1003c2f0,
sleep 0x10036009, exit 0x1003c5b4.

What our core needs: nothing to boot the slave (the host does it if the file is present).
To use it, ship a Z72S image built for cortex-a7 with a `.z72_peer` header and a mailbox
protocol; the core detects r5 and connects. The slave has no card access of its own, so
more slave modules would mean the master core copying code into slave RAM through the
alias and a small loader in Z72SLV.BIN. Defer this; it is not needed for Phase 3.

## 6. Install and recovery

| Item | Fact | Where |
|---|---|---|
| Builder | `build-master.exe` (prebuilt Rust GUI in `releases/`), or from source: `tools/build-master` (cargo), `tools/build-master.py`, `tools/build.py --stock-package ... --output ...` | README.en.md:96-134 |
| What it does | Decodes the stock package, patches master member `eg1840_mas_*` (one 10-byte jump at 0x1044e010 to code appended at 0x12497b78, plus two startup-copy/BSS words) and slave member `eg1840_sla_*`, re-packs, re-encodes | tools/build.py:13-16, 68-117; build-master/src/firmware.rs:155-300 |
| Identity | Input must be the exact C 1.70 package: size 48,494,024 B, SHA-256 `fc0e94f5...9b6a`; master `478caf02...dbbe`; slave `e0d2589c...b1bb` | firmware.rs:258-266, patch.rs:3-7, build.py:17-19 |
| Output | Fixed: package `5620bc09...d91e`, master `49d8526e...bc3`, slave `495b5fff...b6b7`; 20-byte header bound to that output; round-trip unpack check | patch.rs:58-59,368-372; build.py:20-24,166-192 |
| Source vs exe | `build.py` compiles `host/host.c` from source and must hit the same `R5_MASTER_SHA`, so a from-source build proves the exe's embedded bytes | build.py:170, patch.rs:60 |
| Flash | Copy output to card root, normal Nikon update; remove `Z72APP.BIN` from the card first; good battery | docs/quick-start.md:101-111 |
| Card layout | `Z72APP.BIN`, `Z72SLV.BIN`, data files at **root**; settings and logs under `EXTENSIONS\` on the card that supplied the module | quick-start.md:113-130, firmware-version.md:5-8 |
| Rollback | Documented only as: remove `Z72APP.BIN` (camera runs stock behavior with the host installed but idle). No documented re-flash to stock C 1.70, no recovery path for a hang beyond power-off and card removal | quick-start.md:125, README.en.md:92 |

Note: patch.rs:2 says the fixed data "does not claim camera validation"; README.en.md:98
says r5 companion startup and offload were verified on camera.

## 7. Verdict

**Yes: Aspeculum's core can run as their main module with no host change.** The host is a
plain loader with a near-empty API; it does not care what the module does. Requirements:

1. Build the core as a Z72M image (ABI 1, target 0x01700072), only ABS32 relocs, file <= 4 MiB,
   image+BSS <= 12 MiB, Thumb entry `z72_main` that checks `api` and returns 0 on success.
2. Name it `Z72APP.BIN` at the card root. The plan's `A:\ASPEC\CORE.APM` cannot be the host's
   target without a host change; keep everything else under `<drive>:\ASPEC\`.
3. Use the drive the core was loaded from, not a fixed `A:`. On the Z 7II, `A:` is CFexpress
   and `B:` is SD, and the host prefers SD. Read it from the r4/r5 diagnostics
   (host_version.h:31-45); on r1-r3 assume SD.
4. The port (`ports/z7ii-c170/`) supplies every service from fixed C 1.70 addresses, as
   tables 3 and 4 list. The core becomes the second-stage loader for `.apm` files.

Smallest host change, only if wanted later: make the path a parameter or add
`?:\ASPEC\CORE.APM` as a first choice. That costs a new firmware with new hashes and loses
the "already camera-tested host" benefit, so do not do it for Phase 3.

### Risks

| Risk | Note |
|---|---|
| One slot | Our core replaces their module; their features and ours cannot run together unless we port theirs as `.apm` |
| Init on host task | 8 KiB stack, runs after UI is live; heavy loading should move to our own task |
| No unload, failed image kept | A bad core init that left a hook installed returns nonzero but stays resident; core must install hooks only after all checks pass, and must validate every `.apm` before touching any slot |
| Heap budget unknown | Host takes up to 12 MiB for the core; extra `.apm` allocations come from the same native heap with no documented ceiling |
| Host revision drift | Only r4/r5 record the load slot; detection is by code hash (host_version.h). Refuse unknown hosts |
| Fixed addresses | Every native and slot is C 1.70-specific; the only runtime identity check is the target word plus slot-value checks. Port must check slot values before each hook, as they do |
| Rollback | No documented stock re-flash; recovery is "remove Z72APP.BIN". Confirm Nikon accepts a same-version C 1.70 re-flash before relying on it |
| Prebuilt exe | Prefer building r5 from source (`tools/build.py`), which is hash-bound to the same output |
| Root files | `Z72APP.BIN` (and `Z72SLV.BIN`) must sit at root; the plan's "nothing of ours at root" rule needs an exception |
| Slave | Needs r5 and a Z72S image; one slave image only; no card access on the slave |
