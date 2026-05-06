# Randomizer troubleshooting

## Install / runtime

### "Python not detected"

The runtime installation didn't complete or was manually removed. Return to the Archipelago page; if the runtime is missing, the Multiplayer view displays a banner offering **Download & install**. Allow both phases to finish (runtime and dependencies).

If only the dependency phase encountered issues, the banner changes to show **Python dependencies not installed** with an **Install Python dependencies** button for faster venv rebuilding.

### "ModuleNotFoundError: No module named 'X'" on generation

A pip dependency failed to install. Select **Install Python dependencies** on the runtime banner, or use **Refresh schemas** in the Custom APWorlds panel to reveal the error in logs. If the same module fails repeatedly, share the error on the [Discord](https://discord.gg/uTga4VJvHT), this typically indicates an APWorld depends on something outside the standard Archipelago manifest.

### Install hangs at "Setting up venv"

On Linux, this usually signals missing `python3-venv` or `python3-dev`. Install these packages (`sudo apt install python3-venv python3-dev`) and try again.

On Windows, antivirus software may quarantine venv files. Add Zephyr's data directory to your AV exclusions. The [[data locations|Data-Locations]] page provides the exact path.

## Generation

### Generation fails immediately

Check the console panel for error details. Common scenarios include:

- **Missing YAML field**, your YAML omits a required field. Open it in the configurator to see highlighted validation errors.
- **APWorld import error**, a custom APWorld cannot be imported. Run **Refresh schemas** (Custom APWorlds panel) and examine the log for the import error.
- **`logic_failure` or `fill error`**, the seed cannot be solved with your chosen options. Try reducing logic difficulty, increasing progression balancing, or removing restrictive options.

### Generation succeeds but produces no patch files

The APWorld may not support patch generation (some PC games are server-only with client-side patching). The `.archipelago` file remains important; connect using the slot name.

### Generated `.archipelago` file is huge

Multi-game sessions can produce seeds tens of MB in size, this is normal. Files exceeding 100 MB suggest a problem, often a multi-select option set to "everything" paired with misconfigured APWorld settings.

### Spoiler log is empty or missing

Some APWorlds disable spoiler generation. This cannot be addressed in Zephyr; consult the world's documentation.

## Hosting

### Server won't start, "Port already in use"

Another process occupies port 38281, typically a previous Zephyr server that didn't shut down cleanly. Options:

- Kill the orphan process: use `lsof -i :38281` on macOS/Linux or `netstat -ano | findstr :38281` on Windows, then terminate the PID.
- Modify the **Port** field in the Host block before clicking **Start server** and notify players of the new port number.

### Players can connect locally but not from the internet

Your router isn't forwarding the port. Use a tunnel service like Tailscale or Playit.gg, or host in Remote mode so archipelago.gg manages inbound connections.

### Server crashes randomly during play

Examine `randomizer/Players/host.yaml` (created on first host) for unusual settings. Random crashes typically originate from malformed YAML in one player's configuration, the server encounters the bug during their first item interaction. Check the console for tracebacks, identify the affected player slot, and regenerate without them or with simplified YAML.

If the crash reproduces consistently, file an issue on the Archipelago repository (not Zephyr) since Zephyr runs upstream code.

### Server runs but says "0 players connected"

Players must actively connect from their game client. Connection requires action, see [[Joining as a client|Joining-as-a-Client]].

## Configurator

### Option's dropdown is empty (no items / no choices)

For start inventory: the schema's `items` list is empty. Run **Refresh schemas** in the Custom APWorlds panel. For bundled worlds, ensure the runtime is current by deleting `randomizer/archipelago-runtime/` from your data directory and reinstalling from the Archipelago page.

For Choice/Select options: the APWorld author didn't define available choices, this is an APWorld bug beyond Zephyr's control.

### Form is greyed out / can't edit

No game was selected from the catalog. Click a game card first; the configurator only becomes active for a selected game.

### Saved YAML doesn't match what I see in the form

You're viewing a different game's YAML than what's currently loaded in the configurator. Verify the YAML's `game:` field at the top.

### Validation flags an option as invalid but it looks fine

The error tooltip identifies the validator. Frequent validators include:

- "Must be one of [...]", your value isn't in the allowed set. Select from the dropdown to resolve.
- "Conflicts with X", two options cannot both be set this way. The error identifies the conflicting option.
- "Required", empty value where input is needed. The form typically shows a red border on the field.

## Custom APWorlds

### "Not a valid apworld"

The file isn't a proper APWorld zip. Requirements:

- `.apworld` file extension.
- A zip containing one top-level directory with `__init__.py`.
- A `World` subclass defined in that `__init__.py`.

If the file works in standalone Archipelago (`Generate.py` recognizes it in `custom_worlds/`), it should work in Zephyr. Otherwise, the APWorld itself has issues.

### Installed but doesn't show in catalog

Run **Refresh schemas** in the Custom APWorlds panel. If still absent, expand the **Last output** disclosure under the schemas button and search for the world's name. Typical errors include:

- Missing dependency the world requires (`pip install` into the venv or wait for the author's fix).
- Python version mismatch (between Zephyr's bundled Python and the world's requirements).
- Syntax error in the world (contact the author).

## Performance

### Generation is slow

Typical games require 10-30 seconds; large multi-game seeds take 1-2 minutes. Single-game generation taking minutes suggests the APWorld performs expensive operations, check its documentation for "fill complexity" options.

### Server is laggy

Determine whether it's a network or CPU issue. Run `top` or Task Manager while playing. If `python.exe` runs at 100% CPU, the seed may struggle with one player's repeated reconnections, disconnect that player from the console and ask them to troubleshoot their client.

### App is slow to open the randomizer tab

Catalog loading scans every schema file. After refresh, the first open re-reads all files, while subsequent opens use cache. Chronic slowness may indicate hundreds of stale custom APWorld schemas, use the Custom APWorlds panel to uninstall unused worlds.

## Where to ask

- **#randomizer** channel on the [Zephyr Discord](https://discord.gg/uTga4VJvHT), quickest response.
- [Zephyr issues on GitHub](https://github.com/Prismo-Studio/Zephyr/issues), for reproducible Zephyr-specific bugs.
- [Archipelago Discord](https://discord.com/invite/8Z65BR2), for issues unrelated to Zephyr (same error in standalone Archipelago).
