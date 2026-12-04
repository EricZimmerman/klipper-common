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

Hardware (steppers, MCUs, Beacon, heaters, fans) stays in each printer's own `config/` folder and repository.

| File | What |
|---|---|
| `common.cfg` | Entry point: includes the rest; `sensors.cfg` only when `filament_sensor: true` |
| `print.cfg` | PRINT_START, PRINT_END, CANCEL_PRINT, SQUIGGLY_PURGE, PARK/CENTER_NOZZLE, WIPE_NOZZLE |
| `filament.cfg` | Pause park settings (Fluidd PAUSE/RESUME), LOAD/UNLOAD/PURGE_FILAMENT, COLD_PULL, PREHEAT, HEATSOAK |
| `lights.cfg` | LED effects (heater gauges, nozzle flame, print progress, cool-down, part ready) |
| `mpc.cfg` | Per-material MPC filament feed-forward |
| `heater.cfg`, `spoolman.cfg`, `sensors.cfg` | SET_CHAMBER, Spoolman spool, filament sensors |
| `helpers.cfg`, `diag.cfg` | BACKUP_CFG, calibration helpers, TEST_SPEED |

## Editing

- Edit in Fluidd (the `common` folder) or in this repository. `BACKUP_CFG` on the printer you edited commits and pushes `common/` too. The other printers then update `klipper-common` from Fluidd's update panel and restart Klipper.
- `{! var !}` and `{!% if ... %!}` are Kalico include templates, rendered when the config loads. Macros keep their normal `{ }` / `{% %}` Jinja. Never write the include delimiters inside a comment, because Kalico parses comments too.
- Include variables are text: compare with `== "true"`, and use `|float` for numbers.
- A new variable needs a value in all three `printer.cfg` files, or Klipper won't start.
- Changes need a Klipper restart. `RELOAD_GCODE_MACROS` doesn't re-render includes.
