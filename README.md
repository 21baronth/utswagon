# Wagon · v0.3.11

Unofficial community mod by 21baronth for **UNDER the SAND · Update 36 · Steam Windows build 27473603**.

Drive the Huntress and Outback. Each installation requires one matching return-home patch.

[**PAK**](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_v0.3.11_23_P.pak) · [**Windows installer**](https://github.com/21baronth/utswagon/releases/download/v0.3.11/utswagon_v0.3.11_Installer.zip) · [Mod Hub](https://21baronth.github.io/utsmods/) · [Screenshots and guide](https://21baronth.github.io/utsmods/wagon.html) · [Report a bug](https://21baronth.github.io/utsmods/report.html)

Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and our [policy notice](MODDING_POLICY.md) before using or distributing mods. A purchased copy of the game is required.

## Installation

**In-game mod list and patch warnings** · Installer 1.2.0 includes the shared menu PAK and an offline repair app in `UnderTheSandREDUX/Content`. If a **PATCH WARNING** appears, choose **Exit & Fix Patches**. The app waits for the game to close, backs up conflicting patches and restores the required ones. Reopen the game after confirmation. With just the [menu PAK](https://21baronth.github.io/utsmods/downloads/UnderTheSand_BaronInstalledMods_40_P.pak), the button opens [Hub repair](https://21baronth.github.io/utsmods/?repair=1#web-install). Choose the game folder and review changes in desktop Chrome or Edge. Keep the original PAK names. Remove the menu PAK and BaronPatchRepair EXE with the last mod. The optional [Spawn Shortcuts PAK](https://21baronth.github.io/utsmods/addons/UnderTheSand_BaronSpawnShortcuts_41_P.pak) adds a guide to the pause menu. Place it in `UnderTheSandREDUX/Content/Paks`.

> **Compatibility warning** · Wagon requires exactly one return PAK. Use the one that matches your setup. Add the camper or combined patch when needed. Missing or conflicting patches can affect pickups, returning home or cat interactions.

Close the game and back up %LOCALAPPDATA%/UnderTheSandREDUX/Saved/SaveGames. Use one method.

- **Windows installer 1.2.0** · Extract each ZIP to its own folder outside the game and run Install.cmd. Install the mods you want in any order. Each installer adds required patches and backs up obsolete ones offline. Never copy the entire Patches folder.
- **Manual PAK** · Move earlier versions out of UnderTheSandREDUX/Content/Paks. Copy the main PAK and only the matching files below into that folder. Keep their original filenames. [Select your mods to see every required patch](https://21baronth.github.io/utsmods/#patch-finder).
- **Changing mods** · After changing mods by hand, choose Exit & Fix Patches if a warning appears. Repair.cmd is also available in each ZIP. This updates patches without installing the parent mod. Backups go to UnderTheSandREDUX/Content/ModHubBackups. Check the console for warnings before starting the game.

## Manual compatibility PAKs

Use exactly one of the three Wagon return files. The camper or combined patch is additional.

- [Wagon return · Stock PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Return_Stock_27_P.pak) · Use with Wagon when neither Sierra nor UTTAF is installed.
- [Wagon return · Sierra PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Return_Sierra104_27_P.pak) · Use with Wagon and Sierra without UTTAF. The Sierra104 file also fits Sierra 1.1.1.
- [Wagon return · UTTAF PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak) · Use with Wagon and UTTAF, even with Sierra installed.
- [Wagon + Kangaroo PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Kangaroo_v36.1_35_P.pak) · Keeps the correct car and camper together on return. Skip this file if using all five mods.
- [All five · Combined PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_BaronCombined_v36.1_35_P.pak) · Only for all five current mods. Keep Sierra + UTTAF and Wagon return · UTTAF. Remove both separate Kangaroo patches.

## Combining all five mods

Use UTTAF Beta 15.1, Sierra 1.1.1, Wagon 0.3.11, Kangaroo 0.5.1 and Road Rituals 0.9.2. Current installers handle the full set automatically. Manual installs require exactly three extra files alongside the five main PAKs.

[Sierra + UTTAF PAK](https://github.com/21baronth/utssierra/releases/download/v1.1.1/UnderTheSand_Sierra_v1.1.1_UTTAFbeta15_34_P.pak) · [Wagon return · UTTAF PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak) · [All five · Combined PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_BaronCombined_v36.1_35_P.pak)

Remove Stock, Sierra104 and both separate Kangaroo patches when using the full set. Other versions or mods that override these files may conflict.

## Driving the wagons

On foot, face open ground. Use Ctrl+1 for the Outback or Ctrl+4 for the Huntress. The number pad also works.

- The Huntress dashboard has a raised ivory wordmark with charcoal edging. The trunk has a matching charcoal wordmark with ivory edging.
- The Huntress cargo basket and roof rails have fitted collision shapes. The Huntress and Outback use the held steering wheel mesh for the placement preview.
- The Huntress has a shovel mount on the tailgate.

## Testing and rollback

Installer 1.2.0 handles patch selection in all 120 installation orders. Repair was checked with all 32 selections. The five main mods are unchanged. The compiled warnings passed all 4,096 combinations of the five mods and seven patches. In-game checks covered missing, conflicting, duplicate and correctly installed patches. Before this menu update, the five mods and three compatibility patches completed an 18.06 km automated drive with a loaded camper, a tunnel crossing, return home and two reloads. Individual combinations have less gameplay coverage.

To roll back, close the game, move the new files out of Paks and restore the previous mods and matching save together. Avoid loading your only save without its required mods.

## SHA-256 checksums

- `UnderTheSand_Wagon_v0.3.11_23_P.pak` · `b370bbc3b48c04269babb1fe183d8861f294778651f9f72c6ab259501d0e4421`
- `utswagon_v0.3.11_Installer.zip` · `4f40414c47666b054c8eb522d661bcf4df7ac2eb9df202cf5924d10cc7fd3e04`
- `UnderTheSand_Wagon_Return_Stock_27_P.pak` · `1b4af2d5638130e193be72d118873b0a225aebe9403dc4256d2345bbda443a9d`
- `UnderTheSand_Wagon_Return_Sierra104_27_P.pak` · `d74a0d079355c3556b4fca00beb1ba93ab8179615938512456ab328b6fa26d00`
- `UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak` · `5d41ca2a6db97ecd1a2303db22609c2c9bbb6adc9826fc5907901d87c69854ec`
- `UnderTheSand_Wagon_Kangaroo_v36.1_35_P.pak` · `cc54447454e75e51eab2968df8d48ad60d00939270be4993981112ee70d3b726`
- `UnderTheSand_BaronCombined_v36.1_35_P.pak` · `54f835fab410074c3ef94a1732c20602977e775be56d788b42dd425c7da35ee8`

## Credits

Original 3D model · [Stylized Cartoon Wagon Car 80s](https://www.cgtrader.com/3d-models/car/car/stylized-cartoon-vagon-car-80s) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Wagon by Baron.

UNDER the SAND belongs to IndieMax. Mod design by Baron, with implementation and testing assistance from OpenAI Codex (GPT-6). Third-party model and texture rights remain with their owners.
