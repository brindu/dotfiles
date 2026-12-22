# dotfiles

Personal dotfiles and machine setup, managed with [mise](https://mise.jdx.dev): `mise bootstrap` installs the packages and tools, links the dotfiles and starts the databases.

## Layout

Each top-level directory is a *package* (a mise dotfile group) whose internal structure mirrors `$HOME`:

```
dotfiles/
├── README.md
├── CLAUDE.md
├── setup.sh            # new-machine bootstrap (not a package)
├── mise/
│   └── .config/mise/config.toml   # → ~/.config/mise/config.toml: tools, packages, groups
└── zsh/
    └── .zshrc          # → ~/.zshrc
```

A file at `dotfiles/<pkg>/path/to/file` becomes `~/path/to/file` once the package is linked. The links are symlinks into this repo, so the repo must stay at `~/dotfiles` (`settings.dotfiles.root` in the mise config).

## Setup on a new machine

One file declares the machine: the `mise` package (`~/.config/mise/config.toml`). It has two parts:

| Part | Applied by | Content |
| --- | --- | --- |
| `[tools]`, `[env]`, `[settings]` | mise, all the time | Languages and CLIs (versions per user, in `~/.local/share/mise`), global environment variables |
| `[bootstrap.*]`, `[dotfile_groups.*]` | only `mise bootstrap` | Homebrew packages, git checkouts, dotfile links, launchd agents, hooks |

```sh
# HTTPS: a fresh machine has no SSH key yet. On a fresh Mac, this first `git`
# opens the Xcode Command Line Tools installer; let it finish, then run it again.
git clone https://github.com/brindu/dotfiles.git ~/dotfiles
~/dotfiles/setup.sh
```

`setup.sh` only gets mise onto the machine; each step skips itself when already done, so re-running is safe:

1. Check the Xcode Command Line Tools (git, clang).
2. Install mise to `~/.local/bin/mise`, and update it to ≥ 2026.11.10.
3. Install **Claude Code**, early on purpose: if a later step fails, the error message prints how to start it (`mise x claude@latest -- claude`) so it can help.
4. Link `~/.config/mise` to the `mise` package, so mise reads the config in this repo.
5. Move existing files that are in the way of a dotfile link to `~/.dotfiles-backup/<timestamp>/`. mise never replaces a real file with a link, and nothing is overwritten.
6. Run `mise bootstrap --yes`. It asks for the sudo password one time, to create `/opt/homebrew`.
7. Switch the `~/dotfiles` remote from HTTPS to SSH, when `ssh git@github.com` authenticates (after `gh auth login`). It adds GitHub's host keys from `gh api meta` to `~/.ssh/known_hosts` first. Without a working key, it skips and says so.
8. Print the manual steps left: git identity, logins (`claude`, `gh auth login`, `heroku login`, `codex login`), SSH key, tmux/nvim plugins, `workmux setup`, `mise trust` in project repos.

Output also goes to `~/.local/state/dotfiles-setup.log`. On failure, fix the cause (or ask Claude, pointing it at the log) and run `~/dotfiles/setup.sh` again.

### What `mise bootstrap` does

In this order (see `mise bootstrap --help`). Each part skips what already matches; preview with `mise bootstrap --dry-run`, compare with `mise bootstrap status`.

| Part | Config | Result |
| --- | --- | --- |
| Packages | `[bootstrap.packages]` | Homebrew formulae and casks (see below) |
| Hook | `[bootstrap.hooks.post-packages]` | `initdb` for Postgres (only when the cluster is missing), Redis data dir |
| Repos | `[bootstrap.repos]` | [TPM](https://github.com/tmux-plugins/tpm) in `~/.tmux/plugins/tpm` |
| Dotfiles | `[dotfile_groups.*]` | Symlinks for every package |
| Hook | `[bootstrap.hooks.post-dotfiles]` | Copies `settings.template.json` to `~/.claude/settings.json` and `config.template.toml` to `~/.codex/config.toml`, each only when that file is missing. Creates an empty `~/.gitconfig` |
| LaunchAgents | `[bootstrap.macos.launchd.agents.*]` | Postgres and Redis, started now and at each login |
| Tools | `[tools]` | `mise install` |
| Hook | `[bootstrap.hooks.post-tools]` | gh extensions: [`gh-stack`](https://github.com/github/gh-stack) (stacked PRs, `gh stack`) |

### spotDL

mise uses uv through its `pipx:` backend to install [spotDL](https://github.com/spotDL/spotify-downloader) in an isolated Python environment. Run `spotdl --help` to check the installation and `mise up pipx:spotdl` to update it.

### Homebrew packages, without Homebrew

mise downloads Homebrew formulae and casks itself and installs them into `/opt/homebrew`. The `brew` program is not installed and not needed. The rule in this repo:

- **`[tools]`** for languages and CLIs: versions per user, no sudo, pins possible.
- **`[bootstrap.packages]`** for servers, shared libraries, apps and fonts:

| Package | Used by |
| --- | --- |
| `brew:postgresql@18` | Rails projects. Keg-only (see Databases) |
| `brew:redis` | Rails projects (Sidekiq, cache) |
| `brew:imagemagick` | `mini_magick` (e.g. `variant_processor = :mini_magick`) runs `magick` from `PATH` |
| `brew:vips` | `ruby-vips` (Rails 7+ default variant processor): the `ffi` gem finds it in `/opt/homebrew/lib` |
| `brew:poppler` | `active_storage_validations` (`processable_file` on PDFs) runs `pdfinfo`; the Rails PDF previewer runs `pdftoppm` |
| `brew:ffmpeg` | Audio conversion for spotDL |
| `brew-cask:ghostty` | Terminal app, in `/Applications`. It updates itself; mise installs it one time |
| `brew-cask:font-hack-nerd-font` | **Hack Nerd Font**, in `~/Library/Fonts`: nvim (devicons, lualine, bufferline), workmux (`nerdfont: true`) and the `ghostty` package (`Hack Nerd Font Mono`) need a Nerd Font |

Limits to know:

- Only the current version of a formula is available. A versioned name (`postgresql@18`) pins the major version.
- mise does not put `/opt/homebrew/bin` on `PATH`: `.zshrc` does.
- Removing an entry from the config does not uninstall it. Run `mise bootstrap packages prune --dry-run`, then without `--dry-run`.
- `ruby.compile = false` stays in the mise config, so Ruby itself is always the prebuilt binary and never links against `/opt/homebrew`. Gems with native extensions (e.g. `pg`) do link against it.

```sh
mise bootstrap packages status
mise bootstrap packages use -g brew:<formula>   # add an entry and install it
mise bootstrap packages upgrade
```

On a new machine, run `setup.sh` from Terminal.app; Ghostty is in `/Applications` when it ends.

### Databases

Postgres and Redis come from Homebrew formulae and run as LaunchAgents (`~/Library/LaunchAgents/dev.mise.postgres.plist` and `dev.mise.redis.plist`), so they start at each login. mise has no `brew services`; the agents in the mise config replace it. launchd does not see the shell `PATH` or the mise `[env]`, so the agents use absolute paths.

| | Postgres 18 | Redis |
| --- | --- | --- |
| Data | `~/.local/share/postgres/18` (`PGDATA`) | `~/.local/share/redis` |
| Log | `~/Library/Logs/postgres.log` | `~/Library/Logs/redis.log` |
| Port | 5432, socket in `/tmp` | 6379 |

`postgresql@18` is *keg-only*: Homebrew does not link a versioned formula into `/opt/homebrew/bin`. The mise config adds `/opt/homebrew/opt/postgresql@18/bin` to `PATH` (`_.path` in `[env]`), so `psql`, `pg_ctl` and `pg_config` work in every shell.

The cluster is made by the `post-packages` hook (`initdb --encoding=UTF8`; superuser = your macOS user). The socket lives in `/tmp` (the libpq default), so Rails `database.yml` files without a `host` connect.

```sh
mise bootstrap macos launchd status                    # loaded / unloaded / differs
launchctl kickstart -k gui/$(id -u)/dev.mise.postgres  # restart
launchctl bootout gui/$(id -u)/dev.mise.postgres       # stop until the next `mise bootstrap` or login
mise bootstrap macos launchd apply                     # load again after a config change
```

For a new Postgres major version: change `postgresql@18` and the `18` data dir in the mise config (packages, `_.path`, `PGDATA`, hook, agent), then run `mise bootstrap`.

### Environment variables per project

mise replaces direnv. `mise activate` in `.zshrc` loads the `[env]` of every trusted mise config at or above the current directory, and unloads it when you leave:

```toml
# <project>/mise.local.toml (keep it out of git), then `mise trust`
[env]
DATABASE_URL = "postgres://localhost/app_dev"
_.file = ".env"          # or load a dotenv file
```

For projects that keep a direnv-style `.envrc` you cannot change, a machine-local config above them can source it. Example `~/Work/mise.toml` (not in this repo; needs `mise trust`), with a small script that prints the nearest `.envrc` at or above the current directory:

```toml
[env]
_.source = "{{ exec(command=config_root ~ '/.envrc-find.sh ' ~ cwd) }}"
```

The `.envrc` must hold only plain `export` lines: direnv functions (`source_env`, `layout`, `PATH_add`) do not exist there.

### Browser for system specs

Rails system specs that use Ferrum/Cuprite need Chrome. mise installs **Chrome for Testing** (`http:chrome-for-testing`, mac-arm64 only) and sets `BROWSER_PATH` to its binary, because on macOS Ferrum ignores `PATH` and looks only in `/Applications`.

The version is pinned once, in `[vars] chrome_version`. It is part of both the download URL and `BROWSER_PATH`, so `latest` cannot work. To upgrade, pick a version from [the Chrome for Testing dashboard](https://googlechromelabs.github.io/chrome-for-testing/), change `chrome_version`, and run `mise install`.

### TLS certificates

`.zshrc` sets `SSL_CERT_FILE=/etc/ssl/cert.pem`. macOS ships that CA bundle and updates it with the OS, so OpenSSL-based tools (mise Ruby, Python, gems, pip) verify TLS without the Homebrew `ca-certificates` formula.

### Claude Code

The `claude` package holds the global Claude Code setup:

| File | Purpose |
| --- | --- |
| `~/.claude/CLAUDE.md` | Global instructions for every project |
| `~/.claude/statusline.sh` | Status line: model, context %, git branch (needs `jq`) |
| `~/.claude/branch-guard/hook.sh` | PreToolUse hook: blocks `git commit` on `main`/`master`/`production`/`release`, only in repositories below `~/Work` (`BRANCH_GUARD_SCOPE` changes this; needs `jq`) |
| `~/.claude/skills/delegate/` | Skill: send file-changing subagent work to workmux worktree agents; keep the Agent tool for read-only work (needs `workmux`, tmux) |
| `settings.template.json` | **Not linked.** `setup.sh` copies it to `~/.claude/settings.json` only when that file is missing |

Two rules keep private data out of this public repo:

- **`settings.json` is a copy, not a symlink.** Claude Code writes to it (approved permissions with project paths, UI state). Edit the live file freely; when a setting should reach other machines, add it to `settings.template.json` by hand, without machine paths (use `~`).
- **The `claude` group links file by file.** It has no whole-directory entry, so directories under `~/.claude` stay real and hold per-file symlinks, so tools that install into `~/.claude/skills/` (e.g. `workmux setup --skills`) write real files there, not into the repo. Only `skills/delegate/SKILL.md` is a symlink.

Not in the package, by design: `workmux setup` installs the workmux skills (`coordinator`, `merge`, `open-pr`, `rebase`, `worktree`, `workmux`) and its status hooks for Claude Code and Codex (`~/.codex/hooks.json`, plus `[features] hooks = true` in `~/.codex/config.toml`); Claude Code itself manages `skills/synced/`, plugins (from `enabledPlugins` + `extraKnownMarketplaces` in the settings), sessions, history and credentials.

`workmux setup` installs hooks only for the agents it finds, by their config directory. Run it after `codex login`, which creates `~/.codex/`. If you install Codex or log in to it after `workmux setup` has run, run `workmux setup --hooks` again and restart the Codex agents that are running. Without these hooks, Codex status icons do not change in the workmux dashboard or sidebar.

### Codex

The `codex` package holds one file, `config.template.toml`: the default model and the reasoning effort. It is **not linked**. `mise bootstrap` copies it to `~/.codex/config.toml` only when that file is missing.

**`config.toml` is a copy, not a symlink.** Codex writes to it (trusted project paths, hook hashes, UI state). When a setting should reach other machines, add it to `config.template.toml` by hand, without machine paths.

### Upgrades

Upgrade tools with `mise up`, and the Homebrew packages with `mise bootstrap packages upgrade` (or both with `mise bootstrap --upgrade`). `mise up` does not upgrade Chrome for Testing, which is pinned (see above). Claude Code's own auto-updater is disabled in the mise config (`DISABLE_AUTOUPDATER`) so it does not install a second copy outside mise.

`mise bootstrap` clones [TPM](https://github.com/tmux-plugins/tpm) into `~/.tmux/plugins/tpm`. Launch tmux and press `prefix + I` (`Ctrl-a I`) to install configured plugins.

After the `nvim` package is linked, launch `nvim` once — [lazy.nvim](https://github.com/folke/lazy.nvim) bootstraps itself on first run and installs every plugin pinned in `lazy-lock.json`. To update those pins later, run `:Lazy sync` and commit the resulting `lazy-lock.json` change.

After the `git` package is linked, create `~/.config/git/config.local` with your identity. This file is intentionally **not** version-controlled — it holds the per-machine private bits that the public config `[include]`s:

```ini
[user]
	name = Your Name
	email = you@example.com

[github]
	user = your-github-username      # optional, used by some tools
```

Git is non-fatal about missing includes, so commits without identity will fail with a clear `Please tell me who you are` — the local file is the fix.

Commits are **not signed**: no GPG, no SSH signing. Do not put `signingkey` or `gpgsign` in `config.local`.

### Logins and SSH key

Run these once per machine, after `exec zsh`:

```sh
claude                                   # Claude Code asks you to log in on first start
codex login
heroku login
gh auth login --git-protocol ssh --web   # offers to generate an SSH key and upload it to GitHub
~/dotfiles/setup.sh                      # re-run: switches ~/dotfiles to the SSH remote
```

By hand, the re-run does this:

```sh
gh api meta --jq '.ssh_keys[] | "github.com " + .' >> ~/.ssh/known_hosts
ssh -T git@github.com                    # check: "Hi <user>! You've successfully authenticated"
git -C ~/dotfiles remote set-url origin git@github.com:brindu/dotfiles.git
```

`gh` makes `~/.ssh/id_ed25519`. If you give the key a passphrase, run `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` once so macOS keeps it.

### Project mise configs

Some repos declare their own tools in a tracked mise config (e.g. `mise/config.toml` or `mise.toml`). mise ignores a project config until you trust it, so after cloning such a repo run, inside it:

```sh
mise trust && mise install
```

Those tools are active only inside that repo. Do not copy them into the global config here.

## Private data and `*.local` files

Anything machine-specific or identity-bound — your name, email, keychain helper commands, API tokens, work-only hostnames — should **not** be committed. The convention here is to layer those in via a sibling `*.local` file that the public config `[include]`s (or sources) at runtime.

The `git` package is the working example:

| File | Status | What's in it |
| --- | --- | --- |
| `git/.config/git/config` | Tracked, public | Settings safe to publish + a final `[include] path = ~/.config/git/config.local` |
| `~/.config/git/config.local` | **Not tracked** (per-machine) | `[user]`, `[github].user`, etc. |
| `~/.gitconfig` | **Not tracked** (per-machine), created empty by `mise bootstrap` | What tools write with `git config --global` (for example a credential helper from a CLI login). Git writes there when the file exists; without it, the write goes to the tracked file. Git reads it last, so its values win: `git config --list --show-origin` shows them |

Most config formats support some equivalent:

| Tool | Layer-in mechanism |
| --- | --- |
| git | `[include] path = ~/.../something.local` |
| ssh | `Include ~/.ssh/config.local` at the top of `~/.ssh/config` |
| zsh | `[ -f ~/.zshrc.local ] && source ~/.zshrc.local` |
| mise | `mise.local.toml` next to a `mise.toml`, or `~/.config/mise/config.local.toml` |
| tmux | `source-file -q ~/.config/tmux/tmux.local.conf` |

When you add a new package whose live config has private bits, **split the file**: keep the public scaffolding in the repo, `[include]` (or source) the `.local` companion, and document what goes in it in this README. The repo's `.gitignore` already ignores `*.local` defensively.

**Verification pitfall**: when checking that a private value resolves correctly, use plain `git config <key>` — **not** `git config --global <key>`. The `--global` scope only reads the global config files directly and does **not** follow `[include]` directives, which produces a false negative.

## Adding a package

1. Create the directory: `mkdir foo`
2. Place files at the path they should land in `$HOME` (e.g., `foo/.config/foo/config` → `~/.config/foo/config`).
3. Add a group to the end of `mise/.config/mise/config.toml`:

   ```toml
   [dotfile_groups.foo]
   root = "foo"
   # Optional: link the whole directory, not each file. Files the application
   # creates there then land in this repo (gitignore them, or leave this out).
   [dotfile_groups.foo.entries]
   "~/.config/foo" = { mode = "symlink" }
   ```
4. `mise dot diff`, then `mise dot apply`.

## Commands

| Command | Purpose |
| --- | --- |
| `mise dot status --verbose` | List every link and its state |
| `mise dot diff` | Show what `apply` would change |
| `mise dot apply` | Create the missing links (run after adding a file to a file-by-file group) |
| `mise dot apply --prune` | Also remove links whose source file is gone |
| `mise dot unapply --group <pkg>` | Remove a package's links |
| `mise bootstrap --dry-run` | Preview the full machine setup |

Editing a file inside a package edits the live config — symlinks are transparent. A new file in a directory that is linked as a whole (`mode = "symlink"`) needs no command. `mise dot apply` never replaces a real file: move it into the package first (or use `mise dot add`).

## Tmux key bindings

Prefix is `Ctrl-a` (rebound from default `Ctrl-b`). Bindings below are the custom or override ones — defaults like `n`/`p`/`1`–`9` for window navigation, `c` new window, `s` choose session, `d` detach, `z` zoom pane, `q` show pane numbers, etc., remain in effect.

| Key | Action | Notes |
| --- | --- | --- |
| `Ctrl-a Ctrl-a` | Send literal `Ctrl-a` to the focused app | For apps that need it (e.g. emacs, zsh start-of-line) |
| `Ctrl-a a` | Toggle to last (most recently focused) window | |
| `Ctrl-a f` | Window picker (interactive tree with previews, type to filter) | Recovered from `Ctrl-a w`; replaces default `find-window` |
| `Ctrl-a \|` | Split pane horizontally, inherit cwd of current pane | Replaces default `Ctrl-a "` |
| `Ctrl-a -` | Split pane vertically, inherit cwd of current pane | Replaces default `Ctrl-a %` |
| `Ctrl-a h` / `j` / `k` / `l` | Resize pane left / down / up / right by 5 cells | Overrides default vim-style pane navigation |
| `Ctrl-a r` | Reload `~/.config/tmux/tmux.conf` in place | |
| `Ctrl-a P` | Save current pane's scrollback to a file (prompts for path) | Useful before agent output scrolls off |
| `Ctrl-a w` | Workmux dashboard in a 90% × 90% popup | Overrides default `choose-tree -Zw`; the picker now lives at `Ctrl-a f` |
| `Ctrl-a e` | Toggle the workmux sidebar split | Persistent until toggled off |

## Neovim

The `nvim` package is a Lua-only nvim 0.11+ config built on [lazy.nvim](https://github.com/folke/lazy.nvim). Layout:

```
nvim/.config/nvim/
├── init.lua                # loads each `config/*.lua` in order
├── .luarc.json             # tells lua_ls about the `vim` global
├── lazy-lock.json          # plugin commit pins (tracked)
└── lua/
    ├── config/             # imperative setup
    │   ├── options.lua     # vim.opt + autocmds (trim whitespace, Lazy cursorline)
    │   ├── mappings.lua    # general (non-LSP, non-plugin) keymaps
    │   ├── lazy.lua        # bootstrap lazy.nvim and load plugins/
    │   ├── lsp_config.lua  # mason + vim.lsp.config + LspAttach autocmd
    │   └── completion.lua  # nvim-cmp setup
    └── plugins/            # one file per plugin or domain; lazy auto-loads each
```

### Plugins

| Plugin | Purpose |
| --- | --- |
| **lazy.nvim** | Plugin manager |
| **tokyonight.nvim** | Colorscheme — `storm` style by default (variants: `night`, `moon`, `day`) |
| **lualine.nvim** | Statusline (auto-detects active colorscheme) |
| **bufferline.nvim** | Tabbed buffer line at the top (`<S-h>`/`<S-l>` to cycle) |
| **dropbar.nvim** | LSP-aware breadcrumb winbar above each split |
| **nvim-tree.lua** + nvim-web-devicons | Sidebar file tree |
| **telescope.nvim** + plenary.nvim | Fuzzy finder for files, grep, LSP results |
| **nvim-treesitter** + treesitter-endwise + ts-autotag | Syntax / indent / autoclose HTML and JSX tags |
| **mason.nvim** + mason-lspconfig + nvim-lspconfig | LSP server install + bridging |
| **nvim-cmp** + cmp-{buffer,path,nvim-lsp} + cmp_luasnip | Completion engine + sources |
| **LuaSnip** + friendly-snippets | Snippet engine + library |
| **vim-fugitive** | Git porcelain (`:G`, `:Git blame`, etc.) |
| **gitsigns.nvim** | Gutter signs for hunks + inline blame |
| **diffview.nvim** | Side-by-side diff and per-file history views |
| **neotest** + neotest-rspec + nvim-nio | Test runner UI for RSpec |
| **vim-rails** | Rails-aware navigation (`:Rmodel`, `:Rcontroller`, `:A`, etc.) |
| **nvim-surround** | Surround pairs (`ys`, `cs`, `ds`) |
| **vim-easy-align** | Column alignment by delimiter (`ga…`) |
| **rename.vim** | `:Rename newname.ext` for current file |
| **which-key.nvim** | Popup showing pending keymaps after `<leader>` |
| **nvim-autopairs** | Auto-close brackets/quotes; cmp-aware (adds `()` on function completion) |
| **todo-comments.nvim** | Highlight `TODO`/`FIXME`/`HACK` + `:TodoTelescope` |
| **indent-blankline.nvim** | Indent guides (no scope highlight) |
| **fidget.nvim** | LSP progress spinner |
| **flash.nvim** | 2-key jump motion (`s`, `S`) |
| **harpoon** (harpoon2) | Pin a handful of files for instant switching |
| **trouble.nvim** | Panel for diagnostics, LSP refs, quickfix |
| **conform.nvim** | Formatter runner (stylua, RuboCop, Prettier, shfmt); owns `<leader>F` with LSP fallback |
| **nvim-lint** | Linter runner (RuboCop on Ruby; runs on save / read / insert leave) |
| **oil.nvim** | Edit a directory as a buffer (rename = `:w`); `-` opens parent dir |
| **nvim-dap** + nvim-dap-ui + nvim-nio | Debug adapter UI (adapters wired per-language as needed) |

### Keybindings

Leader is `<Space>`. Tables below cover custom bindings; nvim 0.11 LSP defaults (`K`, `<C-S>`, `[d`/`]d`, `gO`, `gra`, `grn`, `grr`, `gri`, `grt`) are still available where not overridden.

#### General

| Mode | Key | Action |
| --- | --- | --- |
| n | `<C-h/j/k/l>` | Move between splits |
| n | `<S-h>` / `<S-l>` | Previous / next buffer (bufferline cycle order) |
| n | `<leader>bp` | Bufferline: pick a buffer by label |
| n | `<leader>bc` | Bufferline: pick a buffer and close it |
| n | `<leader>bo` | Bufferline: close all other buffers |
| n | `<leader>;` | Dropbar: pick a winbar breadcrumb segment |
| n | `<leader>[` / `<leader>]` | Resize current split height +2 / -2 |
| n | `<leader>-` / `<leader>=` | Resize current split width +2 / -2 |
| v | `<` / `>` | Indent left/right (re-selects range) |
| v | `<leader>,` / `<leader>.` | Move selection down / up one line |
| v | `p` | Paste without yanking the replaced text |
| n / x / o | `s` | Flash jump (overrides default `s` / `cl`) |
| n / x / o | `S` | Flash treesitter jump |
| n | `<leader>?` | which-key: show buffer-local keymaps |

#### LSP (active when a server attaches)

| Key | Action |
| --- | --- |
| `gd` | Definitions (Telescope picker) |
| `gr` | References (Telescope) |
| `gi` | Implementations (Telescope) |
| `gy` | Type definitions (Telescope) |
| `<leader>rn` | Rename symbol |
| `<leader>ca` (n, v) | Code action |
| `<leader>F` | Format buffer (conform.nvim; falls back to `vim.lsp.buf.format` for filetypes with no configured formatter) |
| `<leader>e` | Open diagnostic float for current line |

#### Telescope

| Key | Action |
| --- | --- |
| `<leader>ff` | Find files |
| `<leader>fg` | Live grep |
| `<leader>fb` | Open buffers |
| `<leader>fh` | Help tags |

Inside the picker: `<C-j>`/`<C-k>` move, `<CR>` open, `<C-x>`/`<C-v>`/`<C-t>` open in split / vsplit / tab, `<Esc>` close.

#### Git

| Key | Action |
| --- | --- |
| `<leader>gp` | Preview hunk under cursor (gitsigns) |
| `<leader>gtb` | Toggle inline blame |
| `<leader>gd` | Diffview vs HEAD |
| `<leader>gm` | Diffview vs `origin/main` |
| `<leader>gh` | Diffview file history (current file) |

Plus all of vim-fugitive: `:G`, `:Git blame`, `:Git log`, etc.

#### File tree

| Key | Action |
| --- | --- |
| `<C-n>` | Toggle nvim-tree |
| `<C-t>` | Reveal current file in tree |
| `-` | Open parent directory in oil (edit-as-buffer) |

Inside the tree: `<CR>` open, `a` create, `d` delete, `r` rename, `R` refresh, `H` toggle hidden.

Inside oil: `<CR>` enter, `-` go up, `<C-s>` open in vsplit, edit names freely and `:w` to apply.

#### Tests (Neotest)

| Key | Action |
| --- | --- |
| `<leader>tn` | Run nearest test |
| `<leader>tf` | Run current test file |
| `<leader>tl` | Run last |
| `<leader>ts` | Toggle summary panel |
| `<leader>to` | Open output for last run |

#### Harpoon

| Key | Action |
| --- | --- |
| `<leader>ha` | Add current file to harpoon list |
| `<leader>hh` | Toggle harpoon quick menu |
| `<leader>1`–`<leader>5` | Jump to harpooned file 1–5 |

#### Diagnostics / refs (Trouble)

| Key | Action |
| --- | --- |
| `<leader>xx` | Workspace diagnostics |
| `<leader>xX` | Buffer diagnostics |
| `<leader>xs` | Document symbols |
| `<leader>xl` | LSP defs/refs panel (right) |
| `<leader>xq` | Quickfix list |
| `<leader>xL` | Location list |

#### TODO comments

| Key | Action |
| --- | --- |
| `<leader>ft` | Telescope picker for `TODO`/`FIXME`/etc. |
| `]t` / `[t` | Next / previous todo comment |

#### Debug (DAP)

Adapters/configurations are language-specific and not pre-wired — install the adapter (e.g. `mason.nvim` → `debugpy`, `js-debug-adapter`) and add a `dap.configurations.<ft>` entry as needed.

| Key | Action |
| --- | --- |
| `<leader>db` | Toggle breakpoint |
| `<leader>dc` | Continue |
| `<leader>di` | Step into |
| `<leader>do` | Step over |
| `<leader>du` | Step out |
| `<leader>dr` | Open REPL |
| `<leader>dt` | Toggle dap-ui |

#### Surround / align

| Mode | Sequence | Action |
| --- | --- | --- |
| n | `ys{motion}{char}` | Surround `motion` with `char` (e.g. `ysiw)` → `(word)`) |
| n | `cs{old}{new}` | Change surround (`cs"'` → swap quotes) |
| n | `ds{char}` | Delete surrounding `char` |
| v | `S{char}` | Surround selection |
| n / v | `ga{motion}{delim}` | Align around `delim` (e.g. `gaip=` aligns paragraph by `=`) |

### Maintenance

| Task | Command |
| --- | --- |
| Plugin UI / status | `:Lazy` |
| Update all plugins (then commit `lazy-lock.json`) | `:Lazy update` |
| Reset to lock file | `:Lazy restore` |
| Remove orphaned plugins | `:Lazy clean` |
| LSP server installer UI | `:Mason` |
| Reinstall an LSP server | `:MasonUninstall <name>` then `:MasonInstall <name>` |
| LSP health | `:checkhealth lsp` |
| Update treesitter parsers | `:TSUpdate` |
| Install a parser by name | `:TSInstallSync <lang>` |
| Treesitter health | `:checkhealth nvim-treesitter` |
| Overall health | `:checkhealth` |

#### Adding things

- **A plugin** — drop a new file in `nvim/.config/nvim/lua/plugins/<name>.lua` returning a lazy.nvim spec, open nvim → Lazy auto-installs and bumps `lazy-lock.json`.
- **An LSP server** — append to `ensure_installed` in `nvim/.config/nvim/lua/plugins/lsp.lua`. Restart nvim → mason fetches it. Per-server overrides go through `vim.lsp.config("server_name", { … })` in `lua/config/lsp_config.lua`.
- **A treesitter parser** — append to `ensure_installed` in `nvim/.config/nvim/lua/plugins/tree_sitter.lua`. Restart, or `:TSInstallSync <lang>` immediately.

#### Gotchas

- **`ruby-lsp` + frozen Gemfile** — ruby-lsp wants to write `.ruby-lsp/Gemfile.lock`, which Bundler refuses in frozen mode. Either add `ruby-lsp`/`ruby-lsp-rails`/`debug` to the project Gemfile (preferred — team-wide), or per-machine: `mkdir -p <project>/.ruby-lsp/.bundle && printf -- '---\nBUNDLE_FROZEN: "false"\n' > <project>/.ruby-lsp/.bundle/config`.
- **Mason gems with stale interpreter paths** — Mason captures the Ruby/Node binary in the gem shebang at install time. After switching mise versions, reinstall affected packages from a shell where `which ruby`/`which node` resolves correctly.
- **Markdown treesitter is intentionally skipped** (`ignore_install` + `disable` in `tree_sitter.lua`) because upstream query files reference grammar nodes the parser doesn't expose. Revisit if a future release fixes it.
- **First nvim launch on a new machine** — accept the lazy-bootstrap prompt, wait for plugins to install. `:Mason` to confirm `lua-language-server` and `ruby-lsp` are installed (the `ensure_installed` list will trigger them automatically on first run for the matching filetype). `:TSUpdate` once if treesitter health complains.
