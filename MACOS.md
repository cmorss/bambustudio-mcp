# macOS use (fork notes)

This is a fork of [subhashdasyam/bambustudio-mcp](https://github.com/subhashdasyam/bambustudio-mcp) (AGPL-3.0-or-later, licence and notices unchanged) with a few patches so the server runs against a **macOS** Bambu Studio. The branch is `macos-experiment`; it is the fork's default branch. Upstream is Linux x86-64 only and pinned to Studio 02.08.04.57. Tested here with Studio **02.08.02.61** on Apple Silicon (macOS 26).

## What the patches change

| Env var / area | Change |
|---|---|
| `BAMBUSTUDIO_ALLOWED_VERSIONS` | Comma list of extra Studio versions to accept (for example `02.08.02.61`). The pinned version stays valid. `get_environment` reports `compatible` (CLI contract works) and `rules_match` (build equals the one the option catalog and warning rules were made from; `false` on any other build, so warning recognition may miss messages). |
| Profiles | `Contents/Resources/profiles` inside the app bundle is found automatically; `BAMBUSTUDIO_PROFILES` still overrides. |
| Job liveness | `_process_ticks` falls back to `ps(1)` when `/proc` is missing. Without it every job was reported "interrupted" on macOS. |
| `_rels/.rels` | Written with the relationships namespace as the default (no `ns0:` prefixes). Studio 2.8.2 answered "Loading of a model file failed" to every project the server edited. |
| `BAMBUSTUDIO_SKIP_LAYER_RANGE_TESTS=1` | Skips `test_real_studio_roundtrip`, which crashes Studio 02.08.02.61 (see below). |
| `platform` | `get_environment` reports `sys.platform` instead of a constant. |

## Running it

```bash
uv sync
BAMBUSTUDIO_EXECUTABLE=/Applications/BambuStudio.app/Contents/MacOS/BambuStudio \
BAMBUSTUDIO_PROFILES=/Applications/BambuStudio.app/Contents/Resources/profiles \
BAMBUSTUDIO_ALLOWED_VERSIONS=02.08.02.61 \
BAMBUSTUDIO_WORKSPACE=$HOME/bambu-mcp-work/workspace \
uv run --frozen bambustudio-mcp
```

Register it with Claude Code on the machine that has Studio (`claude mcp add -s user bambu -- ...`), or from another machine over SSH stdio (`ssh host 'cd ~/code/bambustudio-mcp && ... uv run --frozen bambustudio-mcp'`). All paths in tool calls are paths on the machine running the server.

The server never reads or writes `~/Library/Application Support/BambuStudio` (your presets and login); each job gets a private `--datadir`.

## Tests

```bash
BAMBUSTUDIO_SKIP_LAYER_RANGE_TESTS=1 uv run --frozen pytest
```

Without Studio the live tests are skipped (about 181 pass, 5 skip). `tests/test_presets.py::test_concurrent_creators_do_not_overwrite` failed once in four runs on macOS (a `.mcp-preset.lock` race in upstream code); it passed on rerun.

## Known issues with Studio 02.08.02.61

- **Segfault on layer-height profile plus height-range input** (`layer_height_profile_from_ranges`, null `memcmp`). Each crash pops a dialog. Triggered by `test_real_studio_roundtrip` and reachable through the `edit_regions` tool with `layer_heights` or `height_range`. Avoid those, or only use them on a model taller than the profile with a `layer_height` in every range. Probably fixed in later Studio releases; not tested.
- `rules_match: false` on any build other than 02.08.04.57.
- Do not call `open_in_studio`; it launches the Studio GUI on that machine.
- `analyze_geometry` on parts with thousands of small holes returns a huge result; read the summary.

## Keeping up with upstream

```bash
git remote add upstream https://github.com/subhashdasyam/bambustudio-mcp   # once
git fetch upstream && git rebase upstream/main
```
