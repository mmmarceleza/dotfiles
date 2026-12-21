# herdr

Configuration for [Herdr](https://herdr.dev), the terminal workspace manager for AI
coding agents (Claude Code, Codex, OpenCode).

| Repo path | Stowed to |
|-----------|-----------|
| `herdr/.config/herdr/config.toml` | `~/.config/herdr/config.toml` |

Only `config.toml` is tracked. Everything else in `~/.config/herdr` (logs, sockets,
`session.json`, `session-snapshots/`) is runtime state and stays out of the repo.

## Apply

```bash
./stow.sh herdr
herdr config check            # validate
herdr server reload-config    # apply to the running server, no restart needed
```

Agent state hooks are installed separately, not by this package:

```bash
herdr integration install claude   # also: codex, opencode
herdr integration status
```

## Customizations

### Sidebar

| Setting | Value | Why |
|---------|-------|-----|
| `ui.sidebar_width` / `sidebar_max_width` | 34 / 40 | The default (26) truncated space and tab names in the agent panel. |
| `ui.sidebar.agents.rows` | space + agent on row 1, tab on row 2 | Gives the tab name its own line so it is no longer cut off. |
| `ui.sidebar.agents.rows_by_agent.claude` | space + tab on row 1, session title on row 2 | Claude Code sets the terminal title to a summary of the session; `terminal_title_stripped` shows it (dimmed) so you can tell what each agent is doing without naming tabs by hand. |
| `ui.status_indicators` | `dots` | Agent state icon style. |
| `ui.show_agent_labels_on_pane_borders` | `true` | Shows which pane holds the agent when a tab is split. |
| `ui.hide_tab_bar_when_single_tab` | `true` | Most spaces have one tab; gives that row back. |

### Keybindings

The prefix is the default `ctrl+b`.

| Key | Action |
|-----|--------|
| `prefix a` / `prefix shift+a` | Next / previous agent, in panel order. The panel is sorted by priority, so agents waiting on you come first. |
| `prefix alt+1..9` | Focus agent N in the panel. |
| `prefix shift+1..9` | Switch to space N. |
| `prefix ;` | Go back to the last focused pane. |
| `prefix alt+g` | `lazygit` popup. |
| `prefix alt+k` | `k9s` popup. |
| `prefix alt+f` | `yazi` popup. |

Popups open in the focused pane's working directory (Herdr exports it as
`HERDR_ACTIVE_PANE_CWD`) and close when the command exits, without changing the tab
layout.

`last_pane` uses `prefix ;` (the tmux last-pane key) rather than `prefix tab`, which
the Herdr docs suggest. `prefix tab` is already the default `cycle_pane_next`, and
binding it would remove pane cycling.

### Notifications and theme

- `ui.toast.delivery = "system"`: agent done/blocked toasts go to the desktop
  notification daemon (KDE) instead of inside the terminal.
- `theme.name = "catppuccin"` with `auto_switch = false`.

## Pasting screenshots into Claude Code

Claude Code on Wayland reads clipboard images through `wl-paste`, so install
`wl-clipboard` (`xclip` does not reliably see Wayland clipboard images):

```bash
sudo pacman -S wl-clipboard
```

In Spectacle, enable **Configure > General > After taking a screenshot > Copy image to
clipboard**. Then capture a region (`Meta+Shift+PrtSc`), focus the Claude Code pane,
and press `Ctrl+V`. Herdr passes `Ctrl+V` through locally; its `keys.remote_image_paste`
setting only matters when attaching to a remote Herdr over SSH.

## Not adopted (for now)

- **Git worktrees per agent** (`prefix shift+g`, `herdr worktree create --branch NAME`).
  Recommended when two agents work in the same repo at once, so they do not edit the
  same checkout.
- **Community plugins**, such as
  [herdr-reviewr](https://github.com/persiyanov/herdr-reviewr) (review an agent's diff
  and send comments back to it) and
  [herdr-file-viewer](https://github.com/smarzban/herdr-file-viewer). See
  [awesome-herdr](https://github.com/yigitkonur/awesome-herdr) for more.

## References

- [Herdr configuration docs (v0.9.5)](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/configuration.mdx)
- [Config key reference (v0.9.5)](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/data/config-reference.json)
- [Herdr: one terminal for all your AI agents (DEV Community)](https://dev.to/alexguardiola/herdr-one-terminal-for-all-your-ai-agents-with-your-own-shortcuts-and-plugins-17an)
- Configs that inspired these settings:
  [czepluch](https://github.com/czepluch/dotfiles/blob/f51ba8323dafeba2e2eed6f748d1c652a2392495/themes/templates/herdr-config.toml.tera),
  [dgokcin](https://github.com/dgokcin/dotfiles/blob/b64ea6fb7673b639852950e0ffd97772571ac2f0/other/herdr/config.toml),
  [ahonn](https://github.com/ahonn/dotfiles/blob/f938ab8eb5b61dd06449800aec557188626cf4cf/config/herdr/config.toml)
