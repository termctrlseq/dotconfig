# dotconfig

Personal configuration for Bash, Readline, and tmux.

## Keybinding reference

### Bash / Readline

| Key | Action |
|---|---|
| `Tab` | Complete text before cursor |
| `Alt-f` | Expand history expressions |
| `Alt-g` | Expand globs |
| `Alt-e` | Expand shell words |
| `Alt-z` | Correct spelling of current word |
| `Ctrl-t` | Transpose words |
| `Ctrl-l` | Clear screen |
| `Ctrl-e` | Move to end of line |
| `Ctrl-b` | Uppercase word under cursor |
| `Alt-h` | Show help for command before cursor |
| `Alt-r` | Start ptpython |
| `Alt-m` | Open custom completion menu |

### Directory history

| Key | Action |
|---|---|
| `Alt-;` | Display directory history |
| `Alt-,` | Go to previous directory |
| `Alt-.` | Go to next directory |
| `Alt-p` | Previous directory and display history |
| `Alt-n` | Next directory and display history |

Enter a number before invoking previous/next navigation to use a relative offset. An explicit numeric offset also promotes the selected entry to the end of the history. Use `0` to promote the current directory without changing directories.

### tmux

The tmux prefix is `Alt-/` (replaces the default `Ctrl-b`).

| Key | Action |
|---|---|
| `h`, `j`, `k`, `l` | Select adjacent pane |
| `H`, `J`, `K`, `L` | Move pane |
| `Ctrl-h/j/k/l` | Decrease pane size |
| `Alt-h/j/k/l` | Increase pane size |
| `v` | Toggle main-vertical / main-horizontal layout |
| `b` | Select last window |
| `c` | Create window in current directory |
| `X` | Kill all other panes |
| `t` | Open pane tree selector |
| `u` | Detach pane into its own window |
| `B` | Create a floating pane |
| `U` | Create a floating pane from another window |
| `*` | Create a floating pane in current directory |
| `a` | Activate/deactivate Python virtual environment |
| `r` | Reload tmux configuration |
| `F1` | Search tmux manual commands |
| `Ctrl-t` | Open a new session in a popup |

Copy mode uses Vi keys: `v` begins selection, `Ctrl-v` begins rectangular selection, and `y` copies.

## Configuration files

### `.bashrc`

- Vim-style command-line editing.
- Customized prompt showing exit status, current directory, background jobs, virtual environment, and SSH connection.
- Prompt adapts to terminal width.
- Command history and general shell behavior configured.
- Man page and file listing colors.
- Environment variables, PATH setup, and aliases.
- Optional integrations for uv, fzf, Mocword, Qtile, and libvirt.
- Loads `.bindrc` and `.cd_histrc`.

### `.bindrc`

Custom Readline functions and keybindings:

- **`upcase-word`** — Uppercases the word under the cursor.
- **`run-help`** — Finds the command before the cursor, tries common help invocation styles, and displays the result using `bat` or `less`.
- **`start-ptpython`** — Starts ptpython through [pt-live](https://github.com/termctrlseq/pt-live), using a prompt derived from the current Bash prompt.
- **`bash-auto-comp`** — Opens the custom completion menu provided by [bash-auto-comp](https://github.com/termctrlseq/bash-auto-comp) and inserts the selected completion into the command line.

### `.cd_histrc`

Custom directory history integrated with Bash and tmux.

- Tracks directory changes automatically.
- Supports backward and forward navigation through directory history.
- Removes duplicate and invalid entries.
- Displays history with relative positions and a current-directory marker.
- Shares history between shells belonging to the same tmux session.
- Supports numeric navigation offsets and promotion of selected entries to the end of the history.
- Restores the command line after navigation.

### `.inputrc`

- Vim editing mode and mode indicators.
- Cursor shape and color reflect the current editing mode.
- Customized completion behavior and display.

### `.dir_colors`

- Custom `LS_COLORS` settings based on the GNU dircolors database.
- File types grouped by color: archives, images, video, audio, backups, and executables.
- Overrides for regular files, symbolic links, executables, and writable directories.

### `.tmux.conf`

- Customized status line showing session information, SSH agent status, working directory, Git state, and running virtual machines.
- Adaptive window status formatting based on terminal width and session size.
- Custom pane layouts and split sizes.
- Floating pane support.
- Vi-style navigation and copy mode.
- Session, terminal, clipboard, and history settings.
- Session-level integration with Bash directory history.

## External projects

- [bash-auto-comp](https://github.com/termctrlseq/bash-auto-comp) — Custom Bash completion menu.
- [pt-live](https://github.com/termctrlseq/pt-live) — Interactive ptpython integration.

These configurations are personal and are not intended as a ready-to-use setup for other systems. They document the features and customizations currently in use; individual parts can be adapted independently.
