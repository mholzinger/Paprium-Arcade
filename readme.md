# Paprium - "Arcade Mode" IPS patch

![Arcade Paprium](paprium_arcade.png)

## What this patch does

- Forces Arcade Mode on - no Grand Stick III / DIP switches required.
- The title screen shows "ARCADE PAPRIUM" with the Insert Coin / credits display instead of the normal Original/Arcade menu.
- Maps a controller input to "insert coin", using the game's own real credit-increment logic.

Arcade Mode's main gameplay difference is friendly fire being enabled.
The main goal of this ROM hack is to actually play the game on a real arcade cabinet, by mapping a button to a coin input (coin door / coin mech), so Arcade Mode becomes usable as intended.

## Which patch do I want?

Both patches force Arcade Mode on identically. They differ only in **which controller input inserts a coin**:

| Patch | Coin input | Use when |
|-------|-----------|----------|
| [`paprium_arcade.ips`](paprium_arcade.ips) | **Mode** button (6-button pad, port 1) | Real hardware, or anything with a working 6-button controller read |
| [`paprium_arcade_3button.ips`](paprium_arcade_3button.ips) | **Hold Start + tap C** (port 1) | The MiSTer Mega Drive Paprium port, whose 6-button handshake is non-functional (so Mode / X / Y / Z are never seen) |

On the [MiSTer Mega Drive Paprium port](https://github.com/MisterPezz82/Paprium_MegaDrive_MiSTer), set the core's **"6 Buttons Mode" → OFF** (3-button) and use the 3-button patch.

## Applying the patch

The patches apply to your own Paprium ROM dump (not included - bring your own). Any IPS patcher works, e.g.:

    perl ips.pl your_paprium.md paprium_arcade_3button.ips

## Download

- [paprium_arcade.ips](paprium_arcade.ips) - Mode-button coin (6-button / real hardware)
- [paprium_arcade_3button.ips](paprium_arcade_3button.ips) - Start+C coin (3-button / MiSTer port)
- [technical_breakdown.md](technical_breakdown.md) - full technical writeup (disassembly, addresses, how it was found)
