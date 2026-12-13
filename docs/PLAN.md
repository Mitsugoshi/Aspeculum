# Aspeculum platform plan

December 10, 2026. Updated December 13, 2026.

## Status

- **Paused.** Multi-body work is on hold while the maintainer works on Z 7II
  features directly in JKWTCN/z7ii-extensions.
- **Z 7:** one camera test (Phase 1c): battery percentage and grids ran
  through the services API, with two open bugs. Grid settings did not survive
  a restart, and the grid drew under menus.
- **Z 7II:** nothing from Aspeculum runs on it yet.
- **No code has moved to this repository yet.** Today Aspeculum is a plan,
  a draft module format and research notes, not a working multi-body platform.

## Scope: what is shared and what is per body

"Runs on every port" means a module's feature logic, written against the core's
services, needs no per-body changes. It does not mean hooks or addresses carry
over. What we have seen so far (see also Mitsugoshi/Aspeculum#1):

- The Z 7 (C 3.80) and Z 7II (C 1.70) have the same kinds of hooks (RAM
  function-pointer slots for live update, input, live keys and display
  packets), but every address is body- and version-specific. Public Z 6II
  work reports no uniform offset from the Z 7II either: functions are matched
  one by one.
- Feature logic has moved between our Z 7 and Z 7II code fairly well. Code
  touching capture, DMA or menus has needed real porting work each time.

So the shared part is the module format, loader checks, build toolchain,
safety rules (fail closed, validate before taking any hook, a bad module never
stops the camera) and a small services interface. Hooks, native entry points,
RAM layouts and dual-EXPEED messaging live in each port. Deep features
(capture pipeline, ring buffers, menus) may stay per-body ports of shared
logic rather than one module binary.

## Decision

Aspeculum is an extension platform for Nikon's EXPEED 6 bodies: Z 6, Z 7,
Z 6II, Z 7II, Z 5, Z 50, Z fc and Z 30. It is split into **modules** (one per
feature), one shared **core**, and **ports** (one per camera model and firmware
version). Each module is one binary that runs on every port. It is separate
from WonderLantern/Fenestra: not a fork, and not a contribution to it.

Why a separate platform:

- **License.** Fenestra is CC BY-NC-SA 4.0. We stay MIT, so our MIT inputs
  (JKWTCN z7ii-extensions, WonderLantern wonder-lantern-z7, our own code) keep
  their terms, and nothing limits commercial use by others.
- **Hardware.** Fenestra's supported bodies are EXPEED 7 (Z9, ZR) and its v1.0
  design (keyless AnyZCam packages, NOR overlays, card-boot loader) is built
  around that generation. EXPEED 6 bodies (Z 6, Z 7, Z 6II, Z 7II, Z 5, Z 50,
  Z fc, Z 30) are a separate set with their own firmware layout.
- **Pace.** Their v1.0 rewrite (PR #24, about 28,700 lines) is still open, and
  no outside port has been merged. We would wait on decisions we don't control.
- **Two bodies to test on.** The maintainer has a Z7 (C 3.80) and a Z7 II (C 1.70). Having
  two bodies from day one keeps camera-specific code from leaking into the core.

We may keep the module interface loosely similar to Fenestra's ideas
(capability queries, versioned services, explicit ownership), written from
their public documentation. We do not copy their headers or code.

## What exists today

Everything below is in the WonderLanternZ7 source project and works on the Z7 now. Paths are relative to that project.

| Piece | Where | Size | Notes |
| --- | --- | --- | --- |
| Firmware host for Z7 C 3.80 | `z7-native-modules/host/z7_380.c`, `.h` | ~1,500 lines | Card loader, worker task, display, GUI, info, highlight, navigation, touch and graphics bridges. API grows by prefix (API40 to API92). |
| Module validator | `z7-native-modules/host/module.c` | 94 lines | Checks and relocates a module in a caller buffer. Already camera-independent. |
| SDK headers | `z7-native-modules/sdk/` | 18 headers | `module.h`, `worker.h`, `display.h`, `gui.h`, `information.h`, `navigation.h`, `touch.h` and more. Mix of generic and Z7-specific. |
| Module packer | `tools/build_z7_module.py` | 203 lines | ELF to sealed module with relocations. Generic apart from names. |
| Host builder | `tools/build_z7_module_host.py` | 724 lines | Patches the stock Z7 image. Entirely Z7 C 3.80 specific. |
| Firmware container | `z7-firmware-extensions/` | | Stock container decode and checks for Z7 (and Z30). |
| Features | `z7-native-modules/plugins/` | 253 files | Compiled together into **one** combined `Z7APP.BIN`. |
| Emulator | `z7-qemu/` | | Boots the Z7 image; used for screens and probes. |
| Checks | `tools/` | 399 files, 237 audits | Mostly per-feature audits tied to Z7 addresses. |

The Z7 II reference, JKWTCN `z7ii-extensions` (MIT, C 1.70), already has a
camera-tested host with the same model: a flashed loader host plus `Z72APP.BIN`
on the card. It adds a second-processor loader (`slave_loader.c`,
`Z72SLV.BIN`) for the dual EXPEED 6, and an SDK split into `abi`, `core`,
`display`, `menu`, `movie`, `network`, `playback`, `settings` and `storage`.
Settings live on the card under `EXTENSIONS/`.

## What is missing

1. **One module only.** Every feature is compiled into one binary for one
   host. There is no registry, no per-module enable or disable, and no way to
   ship a feature by itself.
2. **The SDK mixes core and camera.** Headers like `display.h` expose Z7
   addresses, layout bytes and paint walks directly. A module written for the
   Z7 cannot build for the Z7 II without edits.
3. **The API version is a byte count.** Hosts grow by prefix (API44, API48 and
   so on). That works for one host but cannot express "this port has touch but
   not highlights."
4. **Card layout.** Module, settings, logs and parked files all sit in the card
   root. On December 10 a root with 221 entries hid the firmware Update option
   entirely; the same file showed Update on a card with 5 entries. Everything
   the platform writes must live in its own folder.
5. **Ports aren't a concept yet.** Hook addresses, native calls and the
   container format are spread through the host, builder and audits.

## Target structure

```
core/          camera-independent C: loader, module registry, services table,
               settings store, log, menu model, worker scheduling
ports/z7-c380/ hooks, native calls, container, QEMU profile, port audits
ports/z7ii-c170/
sdk/           what modules include: versioned services and capability queries
modules/       one folder per feature, each built to its own file
tools/         build, pack, stage, QEMU runners; per-port audits under ports/
```

### Core

- Loads several modules from the card folder at start-up, checks each one
  (seal, ABI, target, required services), and loads them in a fixed order.
  A bad module is skipped and logged. It never stops the camera starting.
- Offers services through one table: `query(service, version)` returns a
  versioned interface or "unavailable." No placeholder that pretends success.
- Owns shared resources so two modules can't take the same hook, menu slot or
  buffer; conflicts are reported and the later module is refused.
- Owns settings (one file per module), logs and the menu model. Ports draw it
  with native menu rows.

### Ports

A port is everything that knows a camera and firmware version:

- firmware identity (full SHA-256 of the stock package and main image);
- hook points with their original instructions, continuation and context;
- native calls (allocate, file I/O, paint, present, sound, keys);
- container handling and update file packing;
- QEMU profile and the port's own audits;
- which services it provides, and at which versions.

### Modules

- **One binary per feature.** Each feature is one `.apm` file that loads on
  every port unchanged. It has no camera addresses. It talks to the core only
  through the services table (`asp_query`).
- This works because all EXPEED 6 bodies use the same ARM CPU family, and the
  module format is identical on every port.
- Declare required and optional services. All are queried at run time.
- Deep features (pixel shift, trap focus, pre-capture, RAW video) still ship
  as one module. They rely on port-provided services, for example "shift
  sensor by half a pixel" or "burst capture".
- A port that cannot provide a service reports it unavailable. The module then
  hides itself or shows "not supported on this camera".
- Ten features on six cameras means ten modules and six ports, not sixty
  builds.
- Existing features become modules: grids, information pages, battery
  percentage, focal length, pixel shift and merge, trap focus, splash,
  pre-capture, RAW video and so on.

### Menus

Modules declare *what*. Ports decide *where and how* it appears, natively.

**The module declares:**

- setting ID and name;
- type: on/off, list, number or picture choice;
- values, each with a long and a short label;
- a semantic placement key, for example `af.subject_detection`,
  `display.grid`, `playback.*`, `movie.*` or `setup.*`;
- sub-pages, help text and availability rules.

The core saves values under `ASPEC\SETTINGS\` and notifies the module when
one changes.

**The port owns:**

- A placement table that maps keys to real native spots. On the Z 7, features
  go where Nikon's newer bodies put them, for example subject detection at
  Custom Setting a15.
- Native drawing with Nikon's own rows, fonts, value column, sub-pages and
  help screen.
- Fitting rules. On the Z 7 no value may be wider than the word "Card"
  (75 px); the port picks the short label when needed.
- A fallback to a logical native spot. Never a separate "mods" menu unless
  nothing else fits.

**Rules:**

- Two modules cannot claim the same native slot. The core refuses the second.
- Every menu change gets emulator screenshots on each port before card
  testing.

**Existing work carries over.** The Z 7 project's native placement decisions
and row style become the Z 7 port's placement table. JKWTCN's Z 7II menu-row
code is the base for the Z 7II port's menu service.

### Card layout

```
A:\EG161080.BIN           (only while updating; never with active modules)
A:\ASPEC\CORE.APM         core, loaded first
A:\ASPEC\MODULES\*.APM    feature modules, one per file
A:\ASPEC\SETTINGS\*.CFG   one settings file per module
A:\ASPEC\LOGS\            logs, numbered
A:\ASPEC\MEDIA\           splash clip, shutter sounds, NP3 presets
```

The root holds nothing of ours except the update file during an update, and
one exception on the Z 7II: the JKWTCN host only loads `Z72APP.BIN` from the
card root, so the core sits there under that name while everything else stays
under `ASPEC\`. On the Z 7II, `A:` is CFexpress and `B:` is SD, so the core
uses the drive it was loaded from, never a fixed letter. See
[the Z 7II host study](research/z7ii-c170-host.md).

## Two ways to run the core

**A. Core inside the host.** The core is part of the flashed host, as on the
Z7 today. Fastest start-up, but every core change needs a firmware update.

**B. Core as the first card module.** The flashed host stays a small, fixed
loader. It loads `CORE.APM` from the card, and the core loads the feature
modules. Core changes become card swaps; firmware updates only happen when a
port needs a new hook.

Plan: **B** on both bodies. On the Z7 II, the existing JKWTCN host already
loads `Z72APP.BIN` from the card, so our core can run as that module. The Z7 II
then needs only one firmware update, to install that existing, camera-tested
host, and no custom host of our own at first. On the Z7, our current host
already does the same with `Z7APP.BIN`.

## Phases

Each phase ends with a camera test, not a long audit run (fast checks only:
build, the touched audit section, unit tests).

### Phase 0: decisions (done)

- Name: **Aspeculum**. Modules are `.apm` files; the card folder is `A:\ASPEC\`.
- License: MIT for the core, SDK and ports.
- Z7 II: firmware C 1.70, lens firmware LF 1.04. The JKWTCN host is not
  installed yet, so the first Z7 II test needs one firmware update.
- Repository: published early, so others can follow and join.

### Phase 1: split the Z 7 code in place

Work inside the WonderLanternZ7 project so nothing is lost while the shape
settles, then copy the result here.

**1a (done).** First split of the core out of the Z 7 code, with the first
services (battery).

**1b (in progress).** Make the log, settings and menu-row services real on the Z 7, move hook and resource ownership into the core, and put grids on the services API as the second feature. Finish the split:

1. Move the rest of the camera-independent code into `core/`: module
   validation, relocation, settings, logs and the menu model.
2. Move Z 7 addresses, hooks and native calls into `ports/z7-c380/`.
3. Replace the byte-count API with the services table (`asp_query`), keeping a
   compatibility layer so today's combined module still builds unchanged.

**1c (next).** First camera test on the Z 7: battery percentage and grids
running on the services API. Exit: both work on the camera as they do today.
The installed host is unchanged.

### Phase 2: several modules and the card folder

1. Core loads several modules from `A:\ASPEC\MODULES\` with the conflict rules.
2. Battery percentage and grids ship as two separate `.apm` files.
3. Move settings and logs into `A:\ASPEC\`.
4. Menus go through placement keys and the Z 7 placement table.
5. Exit: on the Z 7, the core plus two separate modules run together, each can
   be removed alone, and a broken module is skipped without affecting start-up.

### Phase 3: Z 7II port

1. Read the JKWTCN host's module interface and native calls for C 1.70.
2. Build `ports/z7ii-c170/` so the core runs as `Z72APP.BIN` on their host.
3. Load the same two Phase 2 `.apm` files on the Z 7II, byte for byte.
4. Exit: on the Z 7II, the core and both modules load and work on the JKWTCN
   host with no custom host of ours, and the same module files run on both
   bodies.

### Phase 4: move the code into Aspeculum

1. Copy the core, SDK, Z7 port and tools into this repository from an explicit
   source list, so no private files, firmware or personal data move.
2. WonderLanternZ7 keeps working as the feature and research project until
   modules move over.
3. Exit: this repository builds both ports from a clean checkout.

### Phase 5: move features and add bodies

- Move features one at a time, highest-used first.
- Z 6 and Z 6II share much of their firmware structure with the Z 7 and Z 7II;
  ports for them are the natural next targets, then Z 5, Z 50, Z fc and Z 30.
  Each needs a tester with that body.

## Safety rules carried into the platform

- No active modules on a card used for a firmware update. The core refuses to
  load modules if `EG*.BIN` is in the root.
- Firmware updates are staged on a clean-root card.
- A held key at power-on skips all modules (stock start-up).
- The core checks the exact firmware identity and refuses an unknown one.
- Every port keeps a known-good rollback host and documents its install steps.
- Module load failures are logged and skipped; they never block start-up.

## Effect on current work

- The splash timing work continues on the Z7 as planned. The trace host
  (4579f962) measures start-up for any port design, so it stays useful.
- New features until Phase 2 keep going into the combined Z7 module, written
  so they can move into their own module later (no new direct address use
  outside port files).

## Risks and open questions

- **Second processor.** The Z7 II's second EXPEED 6 needs its own loader and
  messaging. The core must not assume one processor.
- **JKWTCN host interface.** Phase 3 depends on loading our core as their
  module. If their interface is too narrow, the Z7 II needs our own host, which
  means a firmware flash.
- **Two module sets.** Users of the JKWTCN modules and ours on the same Z7 II
  can't run both at once unless the core can host their module. Worth asking
  JKWTCN whether they'd want a shared interface.
- **Start-up time.** Loading several modules adds card reads during start-up;
  measure it with the trace host before choosing the folder layout for good.
- **Audit load.** Today's 237 audits are tied to Z7 addresses. Most stay
  per-port; only core checks become shared tests.
