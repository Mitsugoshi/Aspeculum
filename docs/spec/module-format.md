# `.apm` module format (draft)

December 10, 2026. Status: **draft for Phase 2.** Design only; no code implements
this yet. Field values may change until the first two modules (battery and grids)
load from `ASPEC\MODULES\` on a camera.

This spec covers one thing: how a feature becomes one `.apm` file that loads
unchanged on every port. See [the plan](../PLAN.md) for the reasons.

## Starting points

| Source | What we reuse |
| --- | --- |
| Phase 1a core validator (`core/module.c` in the Phase 1 work) | 64-byte header with magic, ABI, target, file size, image size, BSS size, entry, relocation count and CRC at words 0-8; CRC-32 over the file with the CRC word zeroed; sorted, 4-aligned, `R_ARM_ABS32`-style relocation list; all checks before the first write. |
| Phase 1b runtime (`core/runtime.c`) | Module names `[a-z0-9_]{1,16}`, unique per boot; claims for hooks, menu slots and buffers; staged registration and owner-only rollback during init; one worker and one after-paint list. |
| Phase 1b storage (`core/storage.c`) | Settings blob of 1-64 bytes at `ASPEC\SETTINGS\<name>.CFG` with `.TMP`/`.BAK`; numbered logs at `ASPEC\LOGS\<name>_nnnn.LOG`. |
| SDK `aspeculum.h` | Service IDs, `asp_query(id, min_version)`, versioned interfaces that start with `{version, size}`, and the context rules. |
| JKWTCN `Z72M` header (see [the host study](../research/z7ii-c170-host.md)) | Same word order for words 0-8. Same Thumb entry rule, CRC, relocation rules and 64-byte image alignment. |

### Where `.apm` differs from `Z72M` and the Phase 1 format

| Item | `Z72M` / Phase 1 | `.apm` | Why |
| --- | --- | --- | --- |
| Header size | 64 bytes | 128 bytes | Room for the module name and the service table, so the core can refuse a module before it allocates anything. |
| Word 2 | Camera target (`0x01700072`) | Module family (`0x00060001`, "EXPEED 6, Thumb-2") | A module has no camera. The family word only stops an `.apm` built for another CPU family. |
| Words 9-15 | Must be zero | Name, version, descriptor offsets, flags | `Z72M` reserved them; we use them. |
| Image start | File offset 64 | File offset 128 | Follows from the header size. |
| Entry | `z72_main(api)` / legacy `z7_main` | `asp_module_entry(const struct asp_entry_v1 *)` | Separate files cannot link to `asp_query`; the core passes it in. |
| Count | One module per boot | Up to `ASP_MAX_MODULES` per boot | One binary per feature. |
| Failed init | `Z72M`: image kept, never freed | Image freed when nothing was committed | Registrations commit only after init succeeds, so nothing points into a failed image. |

The core keeps one validator. The format policy (magic, family, header size,
limits) is a parameter, as in Phase 1a. The legacy Z 7 format stays available
through its shim until Phase 4.

## 1. File layout

```
0x000  header (128 bytes)
0x080  image (image_size bytes, multiple of 64)
....   relocations (relocation_count x 4 bytes)
```

`file_size = 128 + image_size + 4 * relocation_count`, exactly. Nothing else
may follow. All words are little-endian.

## 2. Header

| Offset | Size | Field | Rule |
| --- | --- | --- | --- |
| 0x00 | 4 | `magic` | `"ASPM"` (bytes `41 53 50 4D`, word `0x4d505341`). |
| 0x04 | 4 | `format` | Module format version. `1` for this spec. The core refuses any other value. |
| 0x08 | 4 | `family` | `0x00060001` = EXPEED 6, ARMv7-A Thumb-2, soft float. Same on every port. |
| 0x0C | 4 | `file_size` | Must equal the real file size. |
| 0x10 | 4 | `image_size` | Nonzero, multiple of 64. |
| 0x14 | 4 | `bss_size` | Zero-filled bytes after the image. |
| 0x18 | 4 | `entry` | Image offset of the Thumb entry. Even, `< image_size`. The core calls `base + entry + 1`. |
| 0x1C | 4 | `relocation_count` | Number of 4-byte relocation entries after the image. |
| 0x20 | 4 | `crc32` | zlib CRC-32 of the whole file with this word read as zero. |
| 0x24 | 16 | `name` | Module name, `[a-z0-9_]`, 1-16 bytes, NUL-padded. Used for settings and log file names. Must be unique per boot. |
| 0x34 | 4 | `module_version` | `major << 16 \| minor`. For logs and the version screen only. |
| 0x38 | 4 | `menu_offset` | Image offset of the menu declaration (section 7), or 0 for none. 4-aligned. |
| 0x3C | 4 | `flags` | Must be 0 in format 1. Unknown bits mean refuse. |
| 0x40 | 64 | `services[16]` | Service table (below). Unused entries are all zero. |

### Service table

Sixteen 4-byte entries at 0x40-0x7F:

| Byte | Field | Rule |
| --- | --- | --- |
| 0-1 | `id` | `enum asp_service_id`. 0 ends the table; every later entry must also be zero. |
| 2 | `min_version` | Lowest acceptable interface version, 1-255. |
| 3 | `flags` | bit 0 = required. Other bits must be 0. |

- Each `id` may appear once.
- A module that uses a service must list it, required or optional. **Inference:**
  this lets the core and tools see a module's full footprint from the header.
  Whether to enforce "listed before queried" at run time is an open question.
- `RESOURCES` and `LOG` are always available; modules still list them.

### Why there is no camera field

A module never names a camera. It names the **services** it needs. The port
decides what it can provide. The same file therefore loads on a Z 7 and a
Z 7II. If a port cannot provide something, the answer is "unavailable", never a
silent stub (CONTRIBUTING.md: "Unavailable means unavailable").

### How the core refuses a module that needs a missing service

Before it allocates memory or runs any module code, the core:

1. Validates the header, size, CRC and relocations (section 3).
2. For each entry with the required bit set, calls the port's
   `asp_query(id, min_version)`.
3. If any call returns NULL, refuses the module and logs
   `MISSING id=<id> v=<min_version>` for the first missing service.

Optional entries are not checked at load. The module queries them itself and
hides its feature, or shows "not supported on this camera", when one is absent.

## 3. Validation

All of these happen before the first byte is written to the load buffer. This
matches the Phase 1a rule "all validation, including every relocation, precedes
the first write".

- `magic`, `format`, `family` exact; `flags` and every reserved byte zero.
- `128 <= file_size <= max_file`; `file_size` matches the formula in section 1.
- `image_size` nonzero, multiple of 64; `image_size + bss_size <= max_module_memory`.
- `entry` even and `< image_size`.
- `name` valid and not already loaded this boot.
- Service table well formed (section 2).
- `menu_offset` is 0, or 4-aligned and inside the image with room for the
  declaration header.
- CRC matches.
- Each relocation offset is 4-aligned, `<= image_size - 4`, strictly greater
  than the previous one, and the word it points at is `< image_size + bss_size`.

## 4. Relocation and memory

- **Only `R_ARM_ABS32`.** The packer turns each into one image offset. At load
  the core adds the load base to the 32-bit word at that offset. Every other ELF
  relocation type fails the build.
- **Code model.** Thumb-2, cortex-a9 compatible ARMv7-A, soft float,
  position-independent with hidden visibility, freestanding, no undefined
  symbols. These match the `Z72M` build flags in the host study.
  **Inference:** the Z 7 and Z 7II cores are both EXPEED 6, so one code model
  serves both; this must be checked again for each new body.
- **No imports.** A module calls nothing in the core or firmware directly. All
  calls go through interfaces returned by `asp_query`.
- **Load base** is 64-byte aligned. BSS is zeroed by the core.
- **Cache.** After relocation the core cleans the data cache and invalidates the
  instruction cache for the module range before calling the entry. This is a
  port-provided operation.
- **Residency.** A module that loads stays in memory until power-off.

### Limits (format 1)

| Limit | Value | Note |
| --- | --- | --- |
| `max_file` | 1 MiB | Per `.apm`. |
| `max_module_memory` | 2 MiB | `image_size + bss_size` per module. Matches the Z 7 hardened resident limit. |
| Total for all modules | Port-defined | Each port states its heap budget. The core stops loading when the next module would exceed it, and logs `BUDGET`. |
| Modules per boot | 7 | `ASP_MAX_MODULES` is 8 in Phase 1b and slot 1 is the core. |

Large working buffers (RAW video, pixel shift) do not belong in BSS. They need
a future memory service with explicit size and lifetime. See the open questions.

## 5. Entry

```c
struct asp_entry_v1 {
    uint32_t version, size;                       /* 1, sizeof */
    const void *(*query)(uint32_t id, uint32_t min_version);
};
uint32_t asp_module_entry(const struct asp_entry_v1 *entry);
```

- Returns 1 on success, 0 on failure, like every Aspeculum call.
- The SDK provides an `asp_query` wrapper that calls `entry->query`, so feature
  source written for Phase 1 (for example `grids_aspeculum.c`) keeps its shape.
- The module checks `entry->version == 1` and `entry->size >= sizeof(...)`.

## 6. Lifecycle and contexts

| Stage | Who calls | Context | May do |
| --- | --- | --- | --- |
| **init** | Core, once, through `asp_module_entry` | Loader task | Query services, claim resources, register callbacks, rows and menu settings. No file I/O, no drawing. |
| **commit** | Core, after init returns 1 | Loader task | Core publishes the module's staged registrations. The module is not called. |
| **worker** | Core worker dispatch | Worker | Bounded work. Settings load/save and log writes happen only here. |
| **after-paint** | Core display dispatch | GUI | Draw through the display service. No I/O. Bounded. |
| **menu activate** | Native menu, through the core | GUI | Bounded; no I/O. Defer saves to the worker. |
| **settings-changed** | Core, after it saved a declared setting | Worker | Read the new value, apply it. One call per changed setting. |
| **shutdown** | Core, when the port reports power-off | Worker | Best effort, bounded. No promise it runs or that writes finish. |

Rules carried from `aspeculum.h`:

- Registration is init-only and once per module per kind.
- One owner per hook, row and buffer. A second claim fails; it never replaces
  the first owner.
- If init returns 0, or any staged registration fails, the core rolls back
  every claim the module made and frees its memory. Nothing was published, so
  nothing can call into the freed image.
- **No unload.** A loaded module stays until power-off. Removing a module means
  removing its file and restarting.

`settings-changed` and `shutdown` are registered through a new lifecycle
service (`ASP_SERVICE_LIFECYCLE`, proposed ID 10):

```c
struct asp_lifecycle_v1 { uint32_t version, size;
    uint32_t (*on_setting_changed)(void (*cb)(uint32_t setting_id));
    uint32_t (*on_shutdown)(void (*cb)(void));
};
```

## 7. Menu declaration

Modules declare *what*. Ports decide *where and how*, using native rows. This
matches the Menus section of the plan. The declaration lives in the image at
`menu_offset`. Its pointers are image addresses and are fixed by the normal
relocations.

```c
struct asp_menu_decl_v1 {
    uint32_t version, size;            /* 1, sizeof */
    uint32_t setting_count;            /* 1..16 */
    const struct asp_setting_v1 *settings;
};
struct asp_setting_v1 {
    uint16_t id;                       /* unique within the module, 1..65535 */
    uint8_t  type;                     /* asp_setting_type */
    uint8_t  flags;                    /* bit 0: sub-page; bit 1: hidden until available */
    const char *placement;             /* e.g. "display.grid" */
    const char *name;                  /* row name, ASCII, <= 31 bytes */
    const char *help;                  /* help text or NULL, <= 255 bytes */
    uint16_t parent;                   /* id of the sub-page row, 0 = top level */
    uint16_t default_value;
    uint16_t min, max, step;           /* number type only */
    uint16_t value_count;              /* list and picture types */
    const struct asp_value_v1 *values;
    uint16_t needs_service;            /* service id that must exist, 0 = none */
    uint16_t reserved;                 /* 0 */
};
struct asp_value_v1 {
    uint16_t value;
    uint16_t picture;                  /* picture type: port glyph id, else 0 */
    const char *long_label;            /* <= 31 bytes */
    const char *short_label;           /* <= 7 bytes; used when the long one does not fit */
};
enum asp_setting_type { ASP_SET_ONOFF=1, ASP_SET_LIST=2, ASP_SET_NUMBER=3,
    ASP_SET_PICTURE=4, ASP_SET_PAGE=5, ASP_SET_ACTION=6 };
```

### Placement keys

- Dotted, lower case, `[a-z0-9_.]`, at most 47 bytes.
- The first part names the native menu area: `photo`, `movie`, `af`,
  `display`, `playback`, `setup`, `controls`.
- The rest is a feature slot, for example `af.subject_detection` or
  `display.grid`.
- The port's placement table maps each key to a real native spot. On the Z 7,
  `af.subject_detection` maps to Custom Setting a15, where Nikon's newer bodies
  put it.
- An unknown key falls back to the port's default spot for that area. A
  separate "mods" menu is the last resort, only when nothing else fits.

### Labels and fitting

- The port picks the long label when it fits, else the short one.
- On the Z 7 the value column fits no wider than the word "Card" (75 px).
  Short labels should be written for that width.
- Labels are ASCII in format 1. Localized labels are an open question.

### Values and saving

- The core owns the value of every declared setting. It stores them with the
  module's blob under `ASPEC\SETTINGS\<name>.CFG` and calls
  `settings-changed` on the worker after each change.
- A setting whose `needs_service` is missing is hidden, or shown as "not
  supported on this camera", by the port.

### Conflicts

- Two modules may not claim the same native slot. The core refuses the second
  module's declaration, and with it the whole module (all-or-nothing).
- Every menu change needs emulator screenshots on each port before card tests.

### Relation to Phase 1

Phase 1b's `asp_menu_v1.register_row(label, activate)` stays as the low-level
row service. The declaration above sits on top of it. **Inference:** ports can
build declared rows from the same native row code Phase 1b uses on the Z 7 and
the JKWTCN menu-row code on the Z 7II.

## 8. Loading

### Order

1. The port loads the core (`Z7APP.BIN` on the Z 7 today; `Z72APP.BIN` on the
   Z 7II host).
2. Safety gates. The core loads no modules if:
   - an `EG*.BIN` or the camera's update file is in the card root, or
   - the port reports the skip key held at power-on.
3. The core lists `<drive>:\ASPEC\MODULES\*.APM` on the drive it was loaded
   from. It never assumes `A:`.
4. It sorts file names in byte order and takes at most 7.
5. For each file, in order: read, validate, check required services, allocate,
   relocate, publish caches, call init, then commit or roll back.
6. After the last module, the core starts worker dispatch.

The scan runs on the core's own task, not the host's start-up stack. The host
study warns the Z 7II host task has an 8 KiB stack.

### Conflicts

- First loaded wins. A later module that claims a taken hook, row, buffer or
  native menu slot fails its init and is rolled back whole.
- Duplicate `name`: the later file is refused before allocation.

### Failure logging

- The core logs under `ASPEC\LOGS\` as module name `core`, one numbered file
  per message (`core_nnnn.LOG`, as the Phase 1b store names them).
- Log writes only happen on the worker, so the loader queues messages in memory
  and the worker writes them after start-up.
- One line per module:

```
LOAD <file> <name> v<maj>.<min> OK
LOAD <file> - REFUSED <reason> [detail]
```

| Reason | Meaning |
| --- | --- |
| `HEADER` | Magic, format, family, sizes, flags or reserved bytes wrong |
| `CRC` | CRC mismatch |
| `RELOC` | Bad relocation list |
| `NAME` | Invalid or duplicate name |
| `MISSING` | Required service absent; detail `id=<n> v=<n>` |
| `BUDGET` | Not enough memory under the port budget |
| `INIT` | Init returned 0 |
| `CONFLICT` | A claim or menu slot was taken; detail names the slot and owner |
| `LIMIT` | More than 7 modules |

A refused module never stops the camera starting.

## 9. Open questions

1. **Header size.** 128 bytes allows 16 services. Is that enough for deep
   features, or should the service table move into the image?
2. **"Listed before queried".** Should `asp_query` refuse a service the module
   did not list in its header?
3. **Memory service.** RAW video and pixel shift need large buffers. What does
   a port-provided allocator look like, and who owns the budget?
4. **Module count.** Raise `ASP_MAX_MODULES` beyond 8? Each slot costs core RAM.
5. **Load order.** Is file-name order enough, or do modules need dependencies or
   priorities?
6. **Localized labels.** ASCII only in format 1. JKWTCN ships English and
   Chinese labels; how should `.apm` carry translations?
7. **Picture glyphs.** Port glyph IDs, or module-supplied bitmaps?
8. **Shutdown.** Can each port detect power-off early enough to call modules?
9. **Second processor.** On the Z 7II, can a module carry a slave image, or is
   that a port-only feature?
10. **Signing.** Format 1 has a CRC only. Do we want a signature or an
    allow-list later?
11. **File names.** The Z 7 and Z 7II use 8.3 names on FAT. Are module names
    longer than 8 characters a problem for `.CFG` and `.LOG` files?
12. **Settings size.** The Phase 1b blob limit is 64 bytes. Is that enough once
    the core stores declared menu values too?
