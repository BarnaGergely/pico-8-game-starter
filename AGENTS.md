# Project instructions

## Runtime

- Target only the latest PICO-8 native release.
- Use PICO-8/P8 Lua APIs and syntax. Do not use standard Lua APIs, another engine, web runtime, emulator, compatibility library, or legacy PICO-8 behavior.
- Do not substitute PICO-8 Education Edition, HTML exports, or web players for the native app.
- Consult `https://www.lexaloffle.com/dl/docs/pico-8_manual.html` before using an unfamiliar API or language feature; verify it against the latest PICO-8.
- Keep code within PICO-8's 8192-token limit and 128x128-pixel screen unless the task explicitly requires otherwise.

## Repository map

- `src/awesome_game.p8`: main cartridge and source of truth.
- `include/`: optional external Lua.
- `docs/`: design notes, assets and PICO-8 reference material.
- `README.md`: game description, controls, goal, credits, and license.
- `CONTRIBUTING.md`: instructions for developers, including setup, workflow, and validation.
- Preserve unrelated files and existing uncommitted changes. Make only focused changes needed for the request.

## Cartridge and asset handling

- Edit code only in the cartridge's `__lua__` section.
- Preserve every cartridge section header and unrelated `__gfx__`, `__gff__`, `__map__`, `__sfx__`, and `__music__` data.
- Do not reformat or replace graphics, map, sound, or music data unless explicitly requested.
- Save visual or audio changes in PICO-8 and keep the `.p8` cartridge valid.
- For external Lua, place files in `include/`, add a valid PICO-8 `#include` at the intended code location, and keep paths relative to the cartridge.

## Naming and code conventions

- Before editing, inspect all relevant `.p8` and Lua files for identifier casing, prefixes, suffixes, abbreviations, callbacks, constants, and table keys.
- Follow detected conventions instead of applying a general Lua or web-game style.
- Preserve existing names and callbacks, especially `_init()`, `_update()`, `_draw()`, `c_spr`, `c_flg`, `init_`, `upd_`, `draw_`, and `_coll_`, unless a repository-wide rename is requested.
- Use lowercase, concise, underscore-separated names. Prefer meaningful names over unexplained abbreviations, and use one abbreviation consistently for the same concept.
- Follow existing constant and flag grouping, such as `c_spr` and `c_flg`; do not introduce a competing organization.
- Avoid generic names such as `temp`, `data`, or `value` for persistent or gameplay state.
- Use tabs for indentation and stay near the configured 32-column ruler.
- Use local variables for temporary values; use globals only when PICO-8 state or existing code requires them.
- Use small functions and PICO-8-native patterns. Keep reset state in `_init()` and frame logic in `_update()` and `_draw()`.
- If renaming a symbol, find every reference and update them together.

## Change workflow

- Inspect the affected cartridge section and nearby code before changing it.
- Reuse existing APIs and patterns before introducing helpers or dependencies.
- Make the smallest complete change that satisfies the request.
- Update `README.md` when controls, goals, description, credits, or license change.
- Do not add package manifests, build systems, dependencies, or unrelated tooling.

## Validation

- The repository has no automated test suite or build command.
- Check for syntax/runtime errors, verify relevant controls and behavior, and test from a fresh launch.
- Only the developer can run the cartridge in the latest PICO-8 native app or in the [free PICO-8 Education web player](https://www.pico-8-edu.com/).
