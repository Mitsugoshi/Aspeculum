# Contributing

## Ground rules

- **Never commit firmware**, keys, dumps, or files generated from original
  firmware. Record a file's SHA-256 and how to obtain it instead.
- **Say what you tested and where.** Emulator results and camera results are
  different things; state which one each claim rests on.
- **Camera-specific code goes in `ports/`.** The core and modules must not use
  firmware addresses directly.
- **Unavailable means unavailable.** A port that lacks a service reports it as
  missing; it never returns success from a placeholder.
- **Keep the card root clean.** Everything a module reads or writes goes under
  `A:\ASPEC\`.

## Firmware updates

- Stage an update file on a card with no active modules and a clean root.
- Every port documents a known-good rollback image and its install steps.

## Licensing

Contributions are accepted under the MIT license. Code from other projects must
have an MIT-compatible license; keep its notice and add it to
`docs/UPSTREAMS.md`. GPL code cannot be merged into the core, SDK or modules.

## Pull requests

Describe the problem, what changed, and how it was checked, including the
camera, firmware version and whether it ran on hardware.
