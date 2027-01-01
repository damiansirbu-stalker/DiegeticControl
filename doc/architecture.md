# DiegeticControl Architecture

## Summary

DiegeticControl sets the volume of in-world sound sources apart from the game's audio sliders.
It covers the radios and megaphones that vanilla's `ph_sound` scheme plays, and the guitar and harmonica the player plays through Daiviey's Guitar Animation addon.
It acts in two ways:
- Wrap: `ph_sound.snd_source.update` gains a volume write after vanilla's and a scaled pause between sounds.
- Replace: the addon's `guitar_anim.play_guitar` and `harmonica_anim.play_harmonica` play at the configured volume, or play nothing when switched off.

It runs on the `ph_sound` scheme update of every online sound object and on the player's use of an instrument. A settings change applies on the next update.
It builds on xlibs for the logger and the MCM config, and on the vanilla `ph_sound` and `xr_sound` scripts for the sound objects.

```
ph_sound scheme (vanilla) -> snd_source:update, wrapped -> sound object volume and pause
instrument item use (Guitar Animation addon) -> play_guitar or play_harmonica, replaced -> sound_object at the configured volume
```

## Glossary

- Sound source: `ph_sound.snd_source`, the vanilla scheme a physical object runs to play a themed sound.
- Theme: `st.theme`, the source's sound theme from its `snd` key, the name the category comes from.
- Category: radio, megaphone or other, found by `get_theme_category` from substrings of the theme name and cached in `st._dc_cat`.
- Snapshot: `snap`, the module table holding every setting, refreshed from MCM by `update_snapshot`.
- Volume multiplier: master x the category's volume, or 0 for a switched-off category. The other category takes master alone.
- Pause multiplier: the category's frequency setting, which scales `st.pause_min` and `st.pause_max`, the silence between sounds.
- Base volume: `st.volume`, the volume condlist from the source's section, which vanilla resolves on each update.

## Core model

- The category is fixed per source on its first update and cached on the source's storage.
- After vanilla's update, a playing source's volume becomes the base volume x the volume multiplier. At a multiplier of 1.0 the write vanilla made stands.
- Before vanilla's update, the pause becomes the original pause x the pause multiplier. The originals sit in `st._dc_pmin` and `st._dc_pmax`, and 1.0 restores them.
- An instrument plays one random track at master x its volume. Switched off, it calls the addon's `restore` and plays nothing.

## Principles

- Compose over the base layer. The mod patches functions at `on_game_start` and ships no vanilla or addon file.
- Inert without the target. A missing `ph_sound` logs a WARN line and leaves radios and megaphones alone. A missing addon leaves its instrument unpatched.
- No MCM read on the update path. The wrapper reads the snapshot, and the snapshot refreshes on a settings event.

## Boundaries

```
xray-monolith (C++): sound_object, the object scheme update, game.play_hud_motion
  -> anomaly scripts: ph_sound (the source scheme), xr_sound (the theme sound objects), xr_logic (the condlist)
  -> Guitar Animation addon: guitar_anim, harmonica_anim
    -> DiegeticControl: dc_diegetic (the wrapper and the instruments), dc_mcm (the settings)
xlibs: xlog (the logger), xmcm (the config), the gate's dependencies
```

- `dc_diegetic` writes only the sound object's volume and the source's pause fields.
- `dc_mcm` writes only MCM values, through the reset button.

## Container: the MCM tree

The container level is the MCM tree in `dc_mcm.script`, 1:1 in grouping, order and names.

```
tab               page          module                    trigger
DiegeticControl   General       dc_diegetic               the source update, the instrument play
                  Development   dc_diegetic, dc_mcm       on_option_change, the reset and update buttons
```

## Runtime

```
ph_sound scheme, each online sound object's update: update_snd_source -> the category, first time only -> the pause scaled
  -> vanilla snd_source.update -> a playing source with a multiplier other than 1.0: the condlist base x the multiplier -> played_sound.volume
instrument use: play_guitar or play_harmonica -> play_instrument -> off: the addon's restore
  -> on: input off -> sound_object at master x the instrument volume -> the show motion -> a time event holsters after the track length
dc_diegetic.on_game_start: update_snapshot -> the version line -> apply_hooks; update_snapshot again at actor_on_first_update, on_option_change, mcm_option_restore_default
_dc_init.on_game_start: the xlibs and modded exes asserts -> the platform line to xray_*.log -> the update checks, unless Check for updates at launch is off -> the trace on the tick after the first frame
```

- The holster time event returns true, which ends it, once the addon's `can_play_anim` allows the holster.

## Rules and invariants

- A theme matching the radio list is a radio, even when it also matches the megaphone list. The radio list is checked first.
- Master applies to every `ph_sound` source, the other category included.
- A multiplier of 1.0 leaves vanilla's volume and pause untouched.
- Absent by design: per-source settings, saved state, an engine hook.

## General

Does: one master multiplier, then a switch, a volume and, for radios and megaphones, a pause multiplier per source category, the footer with the version and the update line.
Changes: the volume of every playing `ph_sound` source, the pause of radios and megaphones, the volume of the two instruments.
Stops: a switched-off radio or megaphone plays at volume 0, and a switched-off instrument plays nothing.

## Development

Does: the debug switch, the Log level and the flush switch, the reset to defaults and the update check.
Changes: the log output, and on reset every setting, written back through `axr_main.config` by `dc_mcm`'s `_apply_defaults`.

- `diegeticcontrol.log`: the `DiegeticControl` logger, created by `dc_diegetic.script` and by the gate `_dc_init.script` under the same name.
  Its level follows the MCM Log level, WARN by default, applied by `update_snapshot` through `log.apply_options`, and the logger runs at DEBUG until then.
  At WARN it records a missing `ph_sound`. INFO adds the version line and the gate's platform line, and DEBUG adds the update checks.
  With the debug switch on and the level at DEBUG, it adds each source's theme and category at first sight, and the volume of each adjusted source on every update.

## Hooks

The mod consumes no engine hook, and it patches `ph_sound.snd_source.update`, `guitar_anim.play_guitar` and `harmonica_anim.play_harmonica` at `on_game_start`.

## Extension points

- A source category: a predicate beside `is_radio` and `is_megaphone`, a branch in `get_settings`, its snapshot keys in `update_snapshot`, and its settings in `dc_mcm`.
- An instrument: an `INSTR` entry with its track count, sound path and motions, and a patch line in `apply_hooks`.

## Cross-cutting

- Compatibility floor: `_dc_init.script` asserts xlibs 1.10.1 or later and the modded exes, demonized 20250908 or later or AOEngine, at boot. `_dc_manifest.script` holds the identity.
- Persistence: the mod saves nothing. Its settings are MCM values.

## File and config layout

```
DiegeticControl/gamedata/
  scripts/
    dc_diegetic.script            the source wrapper and the instrument play
    dc_mcm.script                 the MCM tree, the defaults and the reset
    _dc_manifest.script           identity (name, version, xlibs)
    _dc_init.script               the dependency gate and the compatibility floor
  configs/text/eng, text/rus      the MCM strings
```
