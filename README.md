# klipper-common

Shared Kalico macros for the 24 (Voron 2.4), K3 and PB (Pandora's Box). Each printer clones this repository to `~/printer_data/config/common` and includes `common.cfg` from its `printer.cfg`, passing its own values as include variables. The full list is in the header of `common.cfg`.

```ini
[include common/common.cfg]
printer_name: pb
chamber_heater: heater_chamber
leveling: Z_TILT_ADJUST
mesh: false
...
```

## Where to adjust what

| Setting | Where | Notes |
|---|---|---|
| Base first-layer Z offset | `z_offset` in the printer's `printer.cfg` | Applied in PRINT_START after the nozzle is at print temperature. + = higher. Babystep live, then write the total here. |
| Per-filament Z offset | Orca filament preset → Advanced → Filament start G-code: `SET_GCODE_OFFSET Z_ADJUST=<mm> MOVE=1` | Orca emits it right after PRINT_START, so it adds to `z_offset`. Presets are per printer (`24 …`, `K3 …`). |
| Chamber target | Orca filament preset (chamber temperature) → `CHAMBER=`; `chamber_default` when none is sent | PRINT_START starts within 10 C of it (PPS-CF waits for the full target) and turns the chamber heater off while probing. |
| Bed / nozzle temperature | Orca filament preset → `BED=` / `EXTRUDER=` | |
| MPC filament feed-forward (density, heat capacity) | `mpc.cfg` table, keyed by Orca's filament type (`MATERIAL=`) | Unknown types fall back to the `[extruder]` values. |
| Leveling, mesh on/off, mesh deviation check | `leveling`, `mesh`, `mesh_max_deviation` in `printer.cfg` | Mesh points, speed, Beacon mesh options: the printer's `config/bed_mesh.cfg` / `config/beacon.cfg`. |
| Purge line | `SQUIGGLY_PURGE` parameters in `print.cfg` (call in PRINT_START) | Adaptive: placed next to the first layer's objects. |
| Park position (PARK_NOZZLE, PAUSE) | `park_x`, `park_y` in `printer.cfg` | PAUSE lifts 5 mm first (`_CLIENT_VARIABLE` in `filament.cfg`). |
| End of print lift / retract | `end_lift`, `end_retract` in `printer.cfg` | |
| Nozzle brush wipe | `nozzle_brush` in `printer.cfg`; motion in `WIPE_NOZZLE` (`print.cfg`) | |
| Filament sensors | `filament_sensor` in `printer.cfg`; sensor names `switch_sensor` / `encoder_sensor` (`sensors.cfg`) | On only while printing. |
| Pressure advance, retraction, flow | Orca filament preset | Klipper's `pressure_advance` is only a fallback; `[firmware_retraction]` is not used. |
| Speeds / accelerations | Orca process + printer preset, capped by `max_accel` / `square_corner_velocity` in the printer's `config/printer.cfg` | Orca's caps and jerk match Klipper's. |
| Hardware (pins, steppers, heaters, MPC model values, Beacon) | the printer's own `config/*.cfg` | MPC values are written there by hand after `MPC_CALIBRATE`. |

Kalico bug (2026-05 build): `MPC_CALIBRATE` crashes when `[mpc_block_temperature]` / `[mpc_ambient_temperature]` exist. Comment them out in the printer's `config/temp_sensors.cfg` while calibrating, then restore them.

Hardware (steppers, MCUs, Beacon, heaters, fans) stays in each printer's own `config/` folder and repository.

| File | What |
|---|---|
| `common.cfg` | Entry point: includes the rest; `sensors.cfg` only when `filament_sensor: true` |
| `print.cfg` | PRINT_START, PRINT_END, CANCEL_PRINT, SQUIGGLY_PURGE, PARK/CENTER_NOZZLE, WIPE_NOZZLE |
| `filament.cfg` | Pause park settings (Fluidd PAUSE/RESUME), LOAD/UNLOAD/PURGE_FILAMENT, COLD_PULL, PREHEAT, HEATSOAK |
| `lights.cfg` | LED effects (heater gauges, nozzle flame, print progress, cool-down, part ready) |
| `mpc.cfg` | Per-material MPC filament feed-forward (`_SET_MPC_MATERIAL`, called by PRINT_START) |
| `heater.cfg`, `spoolman.cfg`, `sensors.cfg` | SET_CHAMBER, Spoolman spool, filament sensors |
| `helpers.cfg`, `diag.cfg` | BACKUP_CFG, manual calibration macros (PA, Beacon soak, mesh check), TEST_SPEED, _SEARCH_VARS |
| `orca/` | OrcaSlicer presets (printer, process, filament) for all three printers; see `orca/README.md`. Not loaded by Klipper. |

## Editing

- Edit in Fluidd (the `common` folder) or in this repository. `BACKUP_CFG` on the printer you edited commits and pushes `common/` too. The other printers then update `klipper-common` from Fluidd's update panel and restart Klipper.
- `{! var !}` and `{!% if ... %!}` are Kalico include templates, rendered when the config loads. Macros keep their normal `{ }` / `{% %}` Jinja. Never write the include delimiters inside a comment, because Kalico parses comments too.
- Inside a macro, indent the `{!% if %!}` / `{!% endif %!}` lines like the code around them and indent what they wrap one level more (a rendered tag is just a blank line there). At the top level of a file (like `common.cfg` around `[include sensors.cfg]`) they stay at column 0, because section headers can't be indented.
- Include variables are text: compare with `== "true"`, and use `|float` for numbers.
- A new variable needs a value in all three `printer.cfg` files, or Klipper won't start.
- Changes need a Klipper restart. `RELOAD_GCODE_MACROS` doesn't re-render includes.

## Credits

Some macros are adapted from other people's work:

| Macro | File | Source |
|---|---|---|
| `PRESSURE_ADVANCE_CALIBRATION` | `helpers.cfg` | community PA calibration macro, based on DonStauffer's method on the [Duet3D forum](https://forum.duet3d.com/topic/25161/my-pressure-advance-calibration) |
| `SQUIGGLY_PURGE` (adaptive placement) | `print.cfg` | derived from kyleisah's [KAMP](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging) (GPL-3.0) |
| `TEST_SPEED` | `diag.cfg` | Andrew Ellis, [Print Tuning Guide](https://github.com/AndrewEllis93/Print-Tuning-Guide) |
| LED effects | `lights.cfg` | uses Julian Schill's [klipper-led_effect](https://github.com/julianschill/klipper-led_effect) |
| Platform | | [Kalico](https://github.com/KalicoCrew/kalico) (Klipper fork), [Beacon](https://beacon3d.com) probe |

## License

GPL-3.0 (see `LICENSE`), matching KAMP (GPL-3.0) and Klipper/Kalico.
