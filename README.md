# Aspeculum

**Extensions for mirrorless Nikon cameras built on EXPEED 6.**

*Speculum* is Latin for mirror; *a-* means without. Aspeculum: mirrorless.

Started by [tylermcm](https://github.com/tylermcm) as the next step of
[Nikon Z7 Extensions](https://github.com/tylermcm/nikon-z7-extensions), which
brought Starlight view, pixel shift, trap focus and more to the original Z 7.

> **Early planning.** Nothing here runs on a camera yet. The working Z7 code
> lives in its source project while it is split into a shared core and
> per-camera ports. See the [platform plan](docs/PLAN.md).

## What it is

- **Core**: camera-independent. Loads modules from the card, checks them, gives
  them versioned services, and keeps their settings and logs.
- **Ports**: one per camera model and firmware version. Each knows its
  firmware's hook points, native calls, update file format and emulator.
- **Modules** (`.apm`): one feature per file. The same file runs on every
  port. If a port lacks a service the module needs, the module hides itself or
  says "not supported on this camera".
- **Menus**: modules say what a setting is; each port places it in the
  camera's own menus, where Nikon would put it.

On the card everything lives in one folder, `A:\ASPEC\`. The card root stays
clean: a crowded root can hide the camera's firmware Update option.

## Cameras

| Port | Camera | Firmware | Status |
| --- | --- | --- | --- |
| `z7-c380` | Nikon Z 7 | C 3.80 | Planned. Working host and modules exist in the source project. |
| `z7ii-c170` | Nikon Z 7II | C 1.70 | Planned. |

The target is the whole EXPEED 6 family: Z 6, Z 7, Z 6II, Z 7II, Z 5, Z 50,
Z fc and Z 30. The other bodies are natural next ports. Each needs someone
with that body.

## Contributing

Ports, modules, testing and documentation are all welcome. Read
[CONTRIBUTING.md](CONTRIBUTING.md) first, especially the rules on firmware files.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
