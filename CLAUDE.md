# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Purpose

Noodle is an installable layout bundle for the Herdr terminal app (tested on macOS, Herdr 0.1.15): a workspace-tree sidebar of spaces/agents, a Git-aware file browser and editor, a Changes/History/Graph/Stash/GitHub panel with AI commit/PR message generation (Codex, OpenCode), and a CLI-usage footer. There is no build step; the repo is copied into a Herdr home by a coding agent following `INSTALL.md`, `RECIPE.md` and `manifest.json`. `RECIPE.md` is the authoritative behavior/visual spec; keep it, `README.md` and `INSTALL.md` in sync with code changes.

## Commands

```sh
python3 -m unittest discover -s tests -p 'test_*.py'   # Python tests (stdlib only)
python3 -m unittest tests.test_github                    # single Python module
node --test tests/*.test.cjs                            # Node tests (Node only needed for dev)
node --test tests/commit.test.cjs                       # single Node test file
for mod in mods/*; do herdr-app check "$mod"; done      # Herdr initial-render check per mod
```

There are no package manifests, linters, CI workflows or dependencies to install. `herdr-app check` only covers the initial render.

## Architecture

- `manifest.json` declares the installable set: `layouts/noodle.json` (layout tree), `layouts/noodle.png` (Settings thumbnail), `helpers/noodle/`, seven personal mods, and shipped mods it reuses (`workspace-chrome`, `tabs`, `pane`, `menu`) but does not bundle.
- `mods/<name>/` are GPUI JavaScript views (not DOM/React/Node). They import from `gpui-kit`, `gpui-base` and `herdr` (`exec`, `shared`/`setShared`, `appHome`, `watchFolder`, `panes`, ...). `mod.json` holds placement/clone metadata.
  - `spaces-paths`: sidebar workspace tree + footer. `files-browser`: lazy file tree, opens `file-editor`. `changes-graph`: the big Git panel (main.js plus graph, stash, toolbar, GitHub panel/preview, PR composer, commit generator, repository discovery; `generate.py`, `repositories.py`). `git-file-preview`: diff/source/review/Markdown preview with search. `file-editor`: text editing with recovery drafts. `git-error`: overlay dialog. `workspace-usage`: quota footer, `collect.py` reads CLI sign-ins.
- Mods shell out to Python either via inline `python3 -c <script>` strings embedded in JS, or via `${appHome()}/helpers/noodle/workspace.py <action> <json>`. `helpers/noodle/*.py` (documents, files, github, review, search, storage, tasks, assets) import one another, so the whole directory must be installed.
- Previews/editors are opened as separate panes via `pane.split`/`pane.focus`; mods coordinate through `shared` state and `selectionKey` props.
- `native/` holds optional Herdr source patches and check mods for native search/gutter APIs; never part of a normal install. `prototypes/` are HTML design mockups with their own tests.

## Conventions and gotchas

- Herdr isolates imports per mod directory, so shared JS is duplicated: `fileIcons.js` in `files-browser`, `file-editor` and `git-file-preview` must stay byte-identical (enforced by `tests/test_bundle.py`). The `gutter.js` copies in `file-editor` and `git-file-preview` are also identical; keep them in sync.
- `test_bundle.py` also enforces that `mods/` contains exactly `manifest.json`'s `mods`, every layout mod is bundled or shipped, and `preview.png` equals `layouts/noodle.png` byte-for-byte.
- Node tests load mod sources into a `vm` context by regex-stripping `import` lines and rewriting `export default class`; renaming those top-level declarations can break tests.
- Preserve layout node IDs (`sidebar`, `spaces`, `tabs`, `main`, `panel`, `panel-body`, `files`, `changes`, `status`); shipped controls address them.
- Renaming a mod or helper folder requires updating layout refs, self-opening overlay names, asset paths and `helpers/noodle/` paths together.
- Python must stay stdlib-only, 3.9-compatible; helpers rely on Unix `fcntl`/`os.fchmod`.
- Native APIs (`EditorState.search`, `set_gutter_marks`, `TextViewState.markdown`) may be absent; feature-detect and degrade, never assume.
- Generation: keep source out of process args (stdin / loopback JSON), 1,200,000-byte limit with no silent truncation, no silent provider/model fallback. Only Generate's icon spins during generation; use native `.spin(900)`, not redraw timers.
- Respect documented bounds (200 commits, 1,000 change rows, 5,000-line source previews, etc.) when touching list/preview code.
- Tests use disposable temp repos; never exercise commit, push, stash, discard or reset on a real working repository, and never call AI providers or create real PRs in tests.
- Do not commit runtime state (`shared.json`, `data/`, `layouts/.state/`, generated `gpui-kit.d.ts`/`jsconfig.json`; see `.gitignore`).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
