# OrcaSlicer presets

My OrcaSlicer user presets for the three printers (backup and reference; the live copy is in Orca cloud sync).
Snapshot 2026-12-11, OrcaSlicer 2.5.3.

| Folder | Presets |
|---|---|
| `machine/` | `24 0.5` (Voron 2.4 350, 0.5 nozzle), `K3 0.5` (Annex K3, 0.5 nozzle), `PB 0.4` (Pandora's Box, 0.4 nozzle) |
| `process/` | `<printer> 0.20mm Standard / Wide / PC-CF / PPS-CF` |
| `filament/` | `<printer> <brand> <material>` |

These are Orca's own files: each holds only the settings that differ from the system preset it `inherits`
(Voron printers, `0.20mm Standard @Voron`, Orca's generic filaments), so they need the Voron and generic system
profiles that ship with Orca.

## How they tie into the Klipper side

- The machine start G-code calls `PRINT_START` from
  [klipper-common](https://github.com/EricZimmerman/klipper-common) (`print.cfg` documents its parameters).
- Accel caps and jerk equal each printer's Klipper `max_accel` / `square_corner_velocity` (24: 8500 / 10,
  K3: 15000 / 20, PB: 7800 / 12).
- Per filament (Setting Overrides and Advanced): retraction, pressure advance (24 Fusion ABS-HT also has an adaptive
  PA table), flow ratio, max volumetric speed, chamber temperature.
- Per-filament first-layer Z: Filament start G-code `SET_GCODE_OFFSET Z_ADJUST=<mm> MOVE=1`, added to the
  printer's base `z_offset` (+ = higher).
- Z-hop: 0.4 Slope Lift on all three printers.

Filament presets inherit Orca's generic preset for their material (`Generic ABS`, `Generic ASA`, `Generic PC`;
PPS-CF uses `Generic PPA-CF`, the closest high-temperature CF profile). The 24 presets are the reference: 24 Fusion
ABS-HT is fully calibrated (temperature, flow, PA with an adaptive table, retraction, first layer, dimensions). The
K3 and PB filament presets start as copies of the 24's, to be tuned per printer; the PB keeps its own PA, flow, max
volumetric speed, chamber and fan values (0.4 nozzle, different hotend and enclosure).

## Restore

Close Orca, copy the `.json` files into `~/.config/OrcaSlicer/user/<user id>/<machine|process|filament>/` (or
`user/default/` when not logged in), then start Orca. Bed model paths in the machine presets point to my own
Windows drives; reset them in Printer Settings if needed.
