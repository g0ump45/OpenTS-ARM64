# OpenTS-ARM64

**OpenTS-ARM64** brings *Command & Conquer: Tiberian Sun* and its *Firestorm* expansion to ARM64 Linux handhelds. It’s a free, unofficial port of [OpenTS](https://github.com/OpenTS-Developers/OpenTS), maintained by **GEARS0FUMP45**, alongside [OpenTS-A for Android](https://github.com/g0ump45/OpenTS-A).

Play the original campaigns and skirmishes with handheld controls or a mouse and keyboard. Multiplayer includes LAN matches and experimental public lobbies, with room codes, chat, player profiles and match history.

**Co-Commanders** is a campaign co-op mode where two players share a faction while using independent cameras and colour-coded selections. Check the release notes for available missions, matching builds and testing limits.

## Install on ARM64 Linux

1. Use an **ARM64 Linux handheld with a 64-bit userspace, glibc 2.34 or newer, and firmware-provided SDL2**. This uses a PortMaster-style folder layout; it is an unofficial community port.
2. Get the ARM64 **ZIP** under **Assets** on the [Releases page](https://github.com/g0ump45/OpenTS-ARM64/releases). The latest controls build is **v0.2.2**, supplied as `OpenTS-ARM64-controls-20261212-r2.zip`. It is currently an **unpublished draft** for review; only authorised reviewers can access it until it is published.
3. Extract the ZIP into the device’s `ports/` folder, keeping `OpenTS-A.sh` beside the `opentsa/` folder.
4. Copy a complete Tiberian Sun installation into `ports/opentsa/data/`, with `TIBSUN.MIX` directly inside `data`. Include the Firestorm data to play the expansion. Copy the game files themselves, rather than another enclosing installation folder.
5. Refresh the Ports list and launch **OpenTS-A**.

Game data is not included. Keep the complete installation’s filenames and directory structure; one MIX file alone is not enough. Campaign movies are optional, but both multiplayer peers should use matching content.

If the launcher or engine needs executable permissions, open a terminal in the device’s **Ports folder** and run:

```sh
chmod +x "OpenTS-A.sh" opentsa opentsa/Game
```

For updates, close the game, back up `opentsa/`, and extract the new ZIP into the existing Ports folder. Replace the supplied program files while keeping `opentsa/data/` and `opentsa/user/`. Saves and settings are stored under `opentsa/user/`; do not delete the installation first.

## Controller and mouse controls

| Control | Action |
| --- | --- |
| Left stick / D-pad | Move the cursor |
| Right stick | Pan the battlefield |
| A | Select, issue move/attack orders or confirm a button |
| Hold A and move the cursor | Draw a selection box |
| B | Cancel, right-click or go back |
| X | Select units of the same type |
| Y | Attack-move at the cursor |
| L1 / R1 | Zoom out / in |
| Select / Back | Open groups and base controls |
| Start | Open Options |

These are SDL controller button names; physical labels and firmware mappings can differ. Open **Options → Game Controls** to remap buttons and adjust cursor speed. Mouse and keyboard input are also supported, including drag selection and mouse-wheel zoom.

The tactical panel has **Menu | Base | Info** above **Groups + | Orders +**. Expand Orders for Attack Move, Stop, Guard, Deploy and Cancel. Press **Info**, then choose a build icon or an owned unit; holding a production icon does not open information.

Open **Menu → Game Controls → Tactical Buttons / Help** to adjust button size, spacing and top/bottom/hidden placement, or open help. The guide appears only when requested.

## Display settings

Open **Options → Game Controls → Display** for Auto, Native Display, Safe 640 × 480, common sizes or a custom resolution. Restart the game to apply a change. Menus and fullscreen movies scale separately from the battlefield.

If a display setting makes the menus unusable, close the game and put `safe` on the first line of `ports/opentsa/user/display.cfg`, then relaunch.

## Multiplayer

For LAN, connect both devices to the same network and open the LAN menu. For public games, open **Internet**, choose **Host Lobby → Public** on one device, and **Browse Public Rooms** on the other. Wait for both players to appear and select Ready before starting.

Cross-platform play with Android, PS4 and the other Linux port requires matching **protocol 13** builds and the same game data, maps and expansion selection. The corrected Android **1.4.4, version code 47** includes its public-lobby configuration. Older protocol 11/12 builds are incompatible.

Public lobbies are experimental. Physical four-platform matches and the previously reported Android desync still need tester confirmation; matching protocol numbers alone do not guarantee a desync-free game.

## Reporting a problem

Please [raise an issue](https://github.com/g0ump45/OpenTS-ARM64/issues) with the device model, firmware, ZIP filename, mission/map and steps to reproduce the problem. For multiplayer, include the other builds and which device hosted.

Attach `ports/opentsa/opents.log`; the previous launch is retained as `opents.previous.log`. Include a photo for display or control problems. Earlier builds were tested on an R36S Clone and Retroid Linux setup; the latest controls revision still needs physical-device acceptance and wider firmware testing.

## Building from source

Use the corresponding **source archive attached to the same release or draft** as your ZIP. For v0.2.2 this is `OpenTS-ARM64-controls-20261212-r2-source.zip`. It includes the engine, build files and dependency notices; the default branch is not the source snapshot for this build.

## Support

Support is optional. All features stay free. Donations do not buy game files or content. Support development on [Ko-fi](https://ko-fi.com/gears0fump45) or [GitHub Sponsors](https://github.com/sponsors/g0ump45). You can also find **Support Development** under **About OpenTS-A** in the game.

## Special thanks

A big thank-you to **Mark Feuerborn** for his ideas, suggestions, testing and bug reports across the OpenTS ports. His detailed logs and screenshots have helped improve controls, display scaling, minimap movies and cross-platform multiplayer.

Mark also ported **Dune II to an ESP32 microcontroller**. Check out his project on [Mark Feuerborn’s GitHub](https://github.com/MarkFeuerborn).

## Credits and licence

Thanks to the [OpenTS developers](https://github.com/OpenTS-Developers/OpenTS) for the engine behind this port.

**Westwood Studios** created Tiberian Sun and Firestorm, and **Electronic Arts** published them. This is an unofficial community project, independent of Electronic Arts. Game names and assets belong to their respective rights holders.

See [LICENSE.md](LICENSE.md) for GPLv3 and additional terms. Third-party notices are included in the release’s source and package.
