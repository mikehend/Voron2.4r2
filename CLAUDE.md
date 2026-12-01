# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Klipper/Moonraker configuration for a Voron 2.4r2 CoreXY 3D printer (300mm, dual CAN-bus MCUs).
This is not a software project — there is no build, lint, or test suite. The files are Klipper
INI-style config with embedded Jinja2 macros (`gcode:` sections). "Correctness" is validated by
deploying to the printer and checking Klipper/Moonraker's response, not by any local tool.

The repo lives at `~/printer_data/config` on the printer's host (a BTT Pi-equivalent, user `biqu`,
reachable historically at `192.168.7.236`) and is git-cloned there directly — this checkout *is*
the live config. Symlinks (`mainsail.cfg`, `print_area_bed_mesh.cfg`, `timelapse.cfg`) point at
sibling package installs under `/home/biqu/...` and will not resolve when the repo is checked out
elsewhere.

## Validating changes

There's no local Klipper install to test against. Ways to check work without a live printer:
- Config syntax/section correctness: read against the [Klipper config reference](https://www.klipper3d.org/Config_Reference.html) for the sections touched.
- Jinja2 macros: hand-trace the template logic — no sandbox available here.
- Real validation happens on the printer: Klipper reparses `printer.cfg` and reports errors via
  Moonraker/Mainsail on `RESTART`/`FIRMWARE_RESTART`, and macros are run interactively via the
  console.

## Architecture

`printer.cfg` is the entry point and `[include ...]`s everything else. Include order matters for
override macros (see below) since Klipper's `rename_existing` only works if the base macro was
already defined.

### Custom macro overrides

Several stock/plugin macros are wrapped using Klipper's `rename_existing:` pattern — the override
calls through to the renamed original plus custom logic. When editing these, preserve the
call-through or you silently break the base behavior:

- `PAUSE` / `RESUME` / `CANCEL_PRINT` (in `printer.cfg`) — add park/retract safety and LED status
  hooks around the stock pause/resume/cancel.
- `QUAD_GANTRY_LEVEL` / `BED_MESH_CALIBRATE` (in `klicky-quad-gantry-level.cfg` /
  `klicky-bed-mesh-calibrate.cfg`) — wrap the stock calibration routines with Klicky probe
  attach/dock.
- `M117` / `M118` (in `automation.cfg`) — wrapped purely to detect console/host activity for the
  idle-light timeout, not to change display behavior.

### Klicky dockable probe (`klicky-*.cfg`)

Vendored from [jlas1/Klicky-Probe](https://github.com/jlas1/Klicky-Probe) — `klicky-probe.cfg` is
the include manifest. `klicky-variables.cfg` (`_User_Variables`) holds all printer-specific tuning
(dock position, travel speeds, attach/dock movement offsets); `klicky-macros.cfg` is the large
vendored macro library (attach/dock, probe accuracy, homing integration) and should generally be
treated as upstream code — prefer changing behavior via variables or the printer-specific override
files rather than editing macros in place, to keep future upstream updates mergeable.

Also related: `[z_calibration]` in `printer.cfg` drives automatic Z-offset calibration against a
physical switch (SexBolt-style), coordinated with `ATTACH_PROBE`/`DOCK_PROBE`.

### LED system

Three independent NeoPixel-driven layers, wired together through small macro contracts:

- `led_effects.cfg` — defines `led_effect` animation layers (via the
  [klipper-led_effect](https://github.com/julianschill/klipper-led_effect) plugin) for the two
  physical strips: `hotend_rgb` (2 LEDs, Stealthburner) and `CabinetLights` (46 LEDs, chamber).
  Exposes `STATUS_*` (hotend state) and `CABINET_*` (solid cabinet colors/effects) macros as the
  public API other files call into.
- `led_groups.cfg` — splits the single 46-LED `CabinetLights` chain into three addressable zones by
  `INDEX` range: right (1–18), back (19–28), left (29–46), via `CABINET_RIGHT`/`CABINET_BACK`/`CABINET_LEFT`.
- `print_progress.cfg` — during printing, drives the back-cabinet zone (19–28) as a 10-segment
  progress bar reflecting `printer.display_status.progress`, refreshed via a self-rescheduling
  `delayed_gcode` (`UPDATE_PROGRESS_LEDS`, 5s cadence). Started/stopped by
  `START_PROGRESS_INDICATOR`/`STOP_PROGRESS_INDICATOR`, called from `PRINT_START`/`PRINT_END`.
- `automation.cfg` — idle-timeout light shutoff. Tracks activity state in the `_AUTOMATION_VARS`
  gcode_macro variables, polls via a self-rescheduling `delayed_gcode`
  (`CHECK_IDLE_TIMEOUT`, 60s cadence), and is reset by any wrapped `M117`/`M118` call or explicit
  `_LIGHTS_ACTIVITY`. Suspends itself during printing (`_PRINT_START_AUTOMATION`) and resumes after
  a 30s post-print cooldown (`_PRINT_END_AUTOMATION` → `_PRINT_COMPLETE_COOLDOWN`).

When changing LED behavior, trace calls across these four files — e.g. `CABINET_WHITE` (in
`led_effects.cfg`) is called from both the idle-automation and print-progress paths, so a change to
its meaning affects both.

### PRINT_START / PRINT_END (in `printer.cfg`)

`PRINT_START` reads `PRINT_MIN_X/Y`/`PRINT_MAX_X/Y` slicer params (OrcaSlicer-style bounding box)
and constrains the bed mesh probe area to the print bounds plus a 10mm margin, clamped to the
configured `[bed_mesh]` limits — this keeps mesh calibration from probing far outside the actual
print. It then homes, heats, quad-gantry-levels, re-homes Z, and calibrates a bed mesh scoped to
that computed area before priming. `PRINT_END` reverses cooling/parking and hands off to the LED
"print complete" automation.

### FilamATrix cutter (`filamatrix-cutter.cfg`)

Standalone filament-cutter macros (independent of AFC/Happy Hare). Cutter geometry is calibrated
per-printer in `_FILAMATRIX_VARS` (`cutter_x/y/z`, engage distance) — re-run `CALIBRATE_CUTTER`/
`TEST_CUTTER` after any physical mount changes before trusting `CUT_FILAMENT` in a print.

## Repo conventions

- Comments prefixed `MWH` mark Mike Henderson's deviations from upstream/stock config — keep this
  convention for new manual overrides so the printer-specific tuning stays distinguishable from
  vendored defaults.
- `printer-*.cfg` files are Klipper's auto-generated timestamped backups (created on `SAVE_CONFIG`).
  Historical ones are already committed; `.gitignore` now excludes new ones (`printer-*.cfg`) along
  with `*.bkp`/`.backup`/`.zip`/`.log` — don't re-add new backup snapshots to git.
  `#*# <---- SAVE_CONFIG ---->` blocks at the bottom of `printer.cfg` are Klipper-managed
  (PID/probe/mesh/input-shaper calibration results) — never hand-edit below that marker.
- `telegram_bot/telegram.conf` holds live bot credentials and is gitignored; `telegram.conf.example`
  is the tracked template — update the example, not the real file, when adding new config keys.
