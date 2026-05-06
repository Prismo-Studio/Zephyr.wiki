# Sharing profiles

A profile is the recipe for a mod setup: the list of mods at exact versions plus your edited configs. Zephyr lets you share that recipe through a short profile code or an `.r2z` file. The mod binaries are **not** part of the recipe, the recipient's Zephyr re-downloads them from Thunderstore/CurseForge.

## Profile codes

The primary sharing method:

1. Open the Mods page with your desired profile active.
2. Click **Share Profile** in the page header to generate a code copied to your clipboard.
3. Share the code via Discord or any other channel.
4. Recipients click **Import Code**, paste the code, and choose whether to create a new profile or overwrite their active one.

## Profile files

`.r2z` profile files can be imported through two methods:

- Double-clicking the file (Zephyr registers as the handler).
- Dragging the file onto the Zephyr window.

Both approaches open the same import dialog as the code workflow.

## Recipe contents

Shared profiles include:

- Mod list with exact versions and sources (Thunderstore / CurseForge / local).
- Per-mod edited configurations.
- Custom load order if configured.
- Profile metadata (name, optional icon).

Locally imported mods are bundled into `.r2z` files since no external source exists for re-downloading them.

## Tips

- Pin versions explicitly for co-op sessions to prevent player desync.
- Use descriptive profile names to help others quickly identify relevant configurations.
