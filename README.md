# mcprack-sync-cursor

Keep **Cursor** IDE MCP server configuration up to date from a
[mcprack](https://github.com/VitexSoftware/mcprack) catalog.

## Install

```bash
sudo apt install mcprack-sync-cursor
```

## Setup

```bash
mcprack-sync-cursor configure \
  --url https://mcprack.example.com \
  --token mcr_your_token_here

mcprack-sync-cursor sync
mcprack-sync-cursor sync --dry-run
mcprack-sync-cursor status
```

Default target (Linux): `~/.config/Cursor/User/mcp.json` (falls back to
`~/.cursor/mcp.json` if that file already exists).

Only the `mcpServers` key is updated; local-only servers are preserved unless
you pass `--replace`.

## Agent Skills

`sync` also writes the skills you selected in mcprack into `~/.cursor/skills`.
A skill directory you made yourself is never overwritten or removed; only the
skills mcprack put there are. Skip skills with `sync --no-skills`.

Scripts inside skills are programs your agent may run, so they are synced only
after `mcprack-sync-cursor configure --allow-skill-scripts` on that machine.

## Server groups

Only the mcprack server groups you choose are registered, one entry
`mcprack-<group>` per group (create groups at `<mcprack>/groups`).

```bash
mcprack-sync-cursor sync                 # asks which groups, then for confirmation
mcprack-sync-cursor sync --group NAME    # no questions; repeatable
```

The choice is remembered. Unattended runs use it and never add a group by
themselves; without a confirmed choice they change nothing. After a sync in a
terminal you are offered the hourly systemd user timer.

## Timer

```bash
systemctl --user enable --now mcprack-sync-cursor.timer
```

## Windows

In PowerShell:

```powershell
winget install --id astral-sh.uv -e
```

Then in a new PowerShell window, where `uv` is on `PATH`:

```powershell
uv tool install mcprack-sync-cursor
uvx mcprack-sync-cursor configure --url https://mcprack.example.com
uvx mcprack-sync-cursor sync
```

`configure` asks for your personal API token; do not put it on the command line.
A `sync` in a terminal offers an hourly scheduled task. To remove it:

```powershell
schtasks /Delete /TN mcprack-sync-cursor /F
```

- Synced configuration: `%USERPROFILE%\.cursor\mcp.json`
- Tool settings, including the token: `%USERPROFILE%\.config\mcprack\client.env`

These files are protected by the permissions of your user profile; there are no
Unix file modes on Windows.

## License

MIT
