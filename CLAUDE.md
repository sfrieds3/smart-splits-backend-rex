# smart-splits-backend-rex

A Rex backend for smart-splits.nvim v3 (backend protocol 3.0.0). See `README.md` for what it does and how users set it up.

## Layout

- `lua/smart-splits-backend-rex/init.lua`: the protocol surface: `name`, `protocol_version`, `setup`, `detect`, `move`, `resize`, `health`, plus the non-protocol `cycle`.
- `lua/smart-splits-backend-rex/rex.lua`: everything that talks to Rex, through `rex --autostart=false --timeout … api call -s "$REX_BLOCK" …` for session methods and `rex block call -b "$REX_BLOCK" …` for pane size via `vim.system`.
- `lua/smart-splits-backend-rex/layout.lua`: pure helpers over `session.view` layout trees.
- `rex/smart-splits-backend-rex.lua`: the Rex half, for Rex's server Lua (gopher-lua, Lua 5.1, the `rex` global): `setup`, and `focus`/`resize`/`cycle` handlers to bind. Keep it plain Lua 5.1 with no Neovim APIs.
- `tests/backend.lua`: mocks `vim.system`, so it needs no Rex server, and runs smart-splits' protocol suite when `SMART_SPLITS_PATH` or an installed smart-splits.nvim is available. `tests/rex.lua` covers the Rex half with a stubbed `rex` global (it uses `dofile`, since `require` under `nvim -l` would find the Neovim module of the same name). `tests/live.lua` with `tests/test_live.py` is the opt-in test against a running Rex server.

## Behaviour to keep

- Protocol functions return `false` on every failure, never error, and never start a Rex server. `detect()` must not spawn processes.
- Every Rex call is scoped to the session of `$REX_BLOCK`, bounded by `timeout_ms`, and acts only when Rex's active window focuses this Neovim's `$REX_BLOCK`.
- A move counts as done only if the session revision moved on and focus actually left this pane.
- Supports Neovim 0.11 and newer, the same as smart-splits v3.
- Rex handlers return `false` whenever they leave a key alone, including on missing or failing process data, so the key reaches the pane.
- Keep the README's Rex example loading cleanly with `rex config check`.

## Checks

```sh
nvim --headless -u NONE -l tests/backend.lua
lua tests/rex.lua
stylua --check lua rex tests
python3 -m unittest tests.test_release -v
RUN_REX_LIVE_TESTS=1 python3 -m unittest tests.test_live -v   # needs a running Rex server; never touches the user's sessions
```

## Commits and releases

- Use Conventional Commits: `<type>(<scope>): <description>` with `feat`, `fix`, `refactor`, `docs`, `test`, `chore` or `ci`.
- Each push to `main` runs CI; when it passes, `feat`, `fix` and breaking commits since the last tag produce a new tag and GitHub release (`.github/scripts/next-version.sh`). Before 1.0, breaking changes bump the minor version.
- Use generic names and fixtures in tests and docs; never reference real projects, hosts or people.
