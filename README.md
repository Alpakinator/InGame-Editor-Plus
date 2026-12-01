# InGame Editor+

An in-game editor for Civilization V with Vox Populi: change terrain, units, cities, players, technologies and policies while you play.

This is a fork of [InGame Editor+ v47](https://forums.civfanatics.com/threads/ingame-editor-for-vp.679650/) by N.Core, itself a fork of the original InGame Editor by DonQuiche.

## What v48 changes

- **Switching civilization is permanent.** The civilization selected when you close the editor is the one you play from then on, with full control, the same hand-over Vox Populi's observer mode does. The AI takes over the civilization you leave and finishes its turn. To edit another civilization without becoming it, select your own again before closing. Not in multiplayer or hotseat, where the editor returns you to your own civilization as before.
- **No crash on maps wider than 181 plots.** Revealing or covering the map and clearing plot highlights no longer use the engine calls that write past the map there.
- **Reveal map with the Vox Populi 64-bit patch.** On maps up to 181 plots wide the editor keeps the whole-map fog call that the patch's own fog follows.

## Install

Download [InGame-Editor-Plus.zip](https://github.com/Alpakinator/InGame-Editor-Plus/releases/latest/download/InGame-Editor-Plus.zip), put the folder inside it in `Documents/My Games/Sid Meier's Civilization 5/MODS/`, remove any older InGame Editor from there, and enable the mod in the game's Mods menu.

Needs the Community Patch and Vox Populi. No DLL changes: the mod is UI Lua and XML only.

## Credits and licence

Original mod by DonQuiche, the "Plus" fork by N.Core, translations by the people named in the mod's description. Released under the GPL v3, see [LICENSE](LICENSE).
