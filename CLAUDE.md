# CLAUDE.md — hyprlua

Read `AGENTS.md` first: it is the primary instruction file for
this repo. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Repo shape, from its own README: HyprLua is a lua_ls addon
  providing full LuaCATS annotations for the Hyprland ≥ 0.55 Lua
  config API (Lua 5.4, Neovim-compatible, published via LuaRocks),
  with a `Makefile`, a `CMakeLists.txt`, a rockspec, and a Nix
  flake in the tree.
- Skills discovery: `.claude/skills/` is the Claude Code skills
  slot; no skills directory was in evidence at authoring time, so
  check for one before relying on it.
- Memory: current-work notes live at `.agents/memory/current.md`.
  It records mirror standing rules for this tree — Apache-2.0
  licensing and no code pushes without explicit direction — so
  read it before assuming this repo takes ordinary feature work.
- Entry points in evidence: the `Makefile` carries `build`,
  `test`, `lint` (including `lint-lua`), `format`, and `docs`
  targets; the flake header names `nix develop` for the dev shell
  and `nix flake check` as the hermetic gate this stack supports.
