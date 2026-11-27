# IntelliJ: nvim-work bindings

`ideavimrc` is the shared config; `~/.ideavimrc` links to it. IdeaVim is
already installed locally. Neovim's Lua config is not loaded by IntelliJ.

## Activate or reload

1. Enable **Tools → Vim** in IntelliJ.
2. Restart IntelliJ; IdeaVim loads `~/.ideavimrc` automatically at startup.
3. In a code editor, press `Esc`, then `Space Space` to check that **Go to File** opens.

To apply config edits without restarting, press `Esc` in a code editor and
run `:source ~/.ideavimrc`. This is an IdeaVim command, **not a Terminal/shell
command**. You do not need to source the config every session.

`install.conf.yaml` includes the symlink for future dotfiles installations.
On a new machine, install IdeaVim and Which-Key before loading the config.

## Daily bindings

`Space` is the leader. These mappings are Normal-mode bindings unless noted.

### Files and search

| Keys | IntelliJ behavior |
| --- | --- |
| `Space Space`, `Space ff` | Go to File |
| `Space ,`, `Space fb`, `Space fr` | Recent Files (not a buffer-only list) |
| `Space e` | Toggle Project tree; `j`/`k` move, `l` opens, `h` selects parent, `q` closes |
| `Space fc` | Open `~/.ideavimrc` |
| `Space /`, `Space sg` | Find in Files |
| `Space sw` | Find in Files with the word selected; also works on a Visual selection |
| `Space sb` | Start `/` search in the current file (not a fuzzy line picker) |

### Code and diagnostics

| Keys | IntelliJ behavior |
| --- | --- |
| `gd`, `gD` | Go to Declaration or Usages |
| `gr` | Find Usages |
| `gT` | Go to Type Declaration |
| `K` | Quick Documentation |
| `Space cr` | Rename symbol and references |
| `Space ca` | Context actions / quick fixes |
| `Space cs` | File Structure popup |
| `Space sd`, `Space xx` | Problems tool window (no automatic current-file filter) |

### Editing and windows

| Keys | IntelliJ behavior |
| --- | --- |
| `gcc`, `gc{motion}`, Visual `gc` | Toggle comments via commentary |
| `gbc`, Visual `gb` | Toggle block comment via IntelliJ |
| `ys`, `cs`, `ds`, Visual `S` | Surround operations |
| `Space sh`, `Space sv` | Horizontal / vertical editor split, retaining the file in both panes |
| `Space s<` | Move editor divider left, making the right pane wider |
| `Space s>` | Move editor divider right, making the left pane wider |
| `Space z` | Toggle Zen mode (full-screen, distraction-free) |
| `Space Z` | Maximize current editor split / equalize panes |
| `Ctrl-h/j/k/l` | Move left / down / up / right between editor splits, in Normal mode |
| `Space bd`, `Space qd` | Close current editor tab |
| `Space qq`, `Space qw`, `Space qx` | Close editor / save / save and close |
| `zR`, `zM` | Expand / collapse all folds |
| `Ctrl-\` | Toggle Terminal: open/focus from the editor; hide and return to the editor from Terminal (IDE-wide) |

The resize keys move the divider by about 50 pixels per press. They resize
editor splits, not Terminal or other tool windows.

`Space z` keeps editor splits. `Space Z` uses uppercase `Z` (`Space`, then
`Shift+Z`); toggling it back equalizes split sizes rather than restoring
previous custom widths.

### Histories and discovery

| Keys | IntelliJ behavior |
| --- | --- |
| `Space :`, `Space sc`, `Space s/` | Command history / command history / search history |
| `Space sC`, `Space sk` | Find Action / list Vim mappings |
| `Space s"`, `Space sj`, `Space sm` | Registers / jumps / marks |

## Terminal toggle

`Ctrl-\` belongs to IntelliJ, not IdeaVim. It opens/focuses Terminal from the
editor and hides it when Terminal has focus, returning to the editor.
Hiding Terminal does not stop the shell or its running commands.

`intellij/keymaps/nvim-work.xml` extends IntelliJ's macOS keymap and adds the
shortcut to `ActivateTerminalToolWindow`. The existing `Option-F12` shortcut
is retained. `ideavimrc` hands `Ctrl-\` to the IDE in every Vim mode.

The keymap is linked into this Mac's IntelliJ IDEA 2026.2 profile and selected
in its local settings. Restart IntelliJ to load both changes together.

For a new IntelliJ profile or a different installed version:

1. Update the versioned JetBrains keymap path in `install.conf.yaml`.
2. Link `intellij/keymaps/nvim-work.xml` into that profile's `keymaps` folder.
3. Restart IntelliJ and select **nvim-work** under **Settings → Keymap**.

## Deliberate differences

- Snacks, Trouble, tmux, lazygit, and Neovim AI plugins are not embedded in
  IntelliJ. The config ports core editing and navigation, not their Lua APIs.
- `Space sh` means horizontal split. The Neovim config also assigns it to a
  Snacks help picker; this config resolves that conflict in favor of splits.
- Block-comment operators such as `gb{motion}` and Comment.nvim's
  `gco`/`gcO`/`gcA` extras are not ported. Use `gbc` or Visual `gb` for blocks.
- Indentation and format-on-save remain controlled by IntelliJ's **Editor →
  Code Style** and **Tools → Actions on Save** settings. Neovim's two-space
  indent and Conform setup do not transfer automatically. Use `:set wrap` if
  you want soft wraps; the Neovim Markdown-only wrap rule is not ported.
- Split navigation does not reach tmux panes or IDE tool windows. The terminal
  toggle is an IntelliJ shortcut; the shell's configuration is unchanged.

## Conflicts and key hints

The config assigns the split shortcuts to Vim only in Normal mode and the
terminal shortcut to the IDE in every mode. For other shortcut conflicts, use
**Settings → Editor → Vim** to choose Vim or IDE ownership.

The separate JetBrains
[Which-Key plugin](https://plugins.jetbrains.com/plugin/15976-which-key) is
enabled with `set which-key`. In Normal mode, press `Space` and pause to see
your leader bindings; press `f`, `s`, or another prefix to narrow the list.
The mapping timeout is five seconds (`timeoutlen=5000`), giving you time to
read the hints before an unfinished sequence expires.

To discover an IDE action ID, run `:actionlist Rename` (replace `Rename` with
the action you want). Map IDE actions with `nmap ... <Action>(ID)`, **not**
`nnoremap`; IdeaVim's action expansion requires recursive mappings.

[IdeaVim documentation](https://github.com/JetBrains/ideavim)
