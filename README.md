# Wagon · v1.0.0

Unofficial community mod by 21baronth for **UNDER the SAND · Update 36 · Steam Windows build 27473603**.

Drive the Huntress and Outback. Each installation requires one matching return-home patch.

[**PAK**](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_Wagon_v1.0.0_23_P.pak) · [**Windows installer**](https://github.com/21baronth/utswagon/releases/download/v1.0.0/utswagon_v1.0.0_Installer.zip) · [Mod Hub](https://21baronth.github.io/utsmods/) · [Screenshots and guide](https://21baronth.github.io/utsmods/wagon.html) · [Report a bug](https://21baronth.github.io/utsmods/report.html)

Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and our [policy notice](MODDING_POLICY.md) before using or distributing mods. A purchased copy of the game is required.

## Changes in 1.0

- Both Outback and Huntress now have six working cassette storage slots in addition to the player. Stored tapes keep their individual slots through tunnel travel, returning home and reloading.
- The four doors on each car now reference the correct model in both fitment lists. Loose doors identify the model, front or rear position and side. Hoods, the Outback liftgate and the Huntress tailgate identify the matching model too.
- Existing vehicle and part IDs are unchanged. The update cannot recover items already missing from an old save.

## Installation

**In-game mod list and patch warnings** · The installer includes the shared menu PAK and an offline repair app in `UnderTheSandREDUX/Content`. If a **PATCH WARNING** appears, choose **Exit & Fix Patches**. The app waits for the game to close, backs up conflicting patches and restores the required ones. Reopen the game after confirmation. With just the [menu PAK](https://21baronth.github.io/utsmods/downloads/UnderTheSand_BaronInstalledMods_40_P.pak), the button opens [Hub repair](https://21baronth.github.io/utsmods/?repair=1#web-install). Choose the game folder and review changes in desktop Chrome or Edge. Keep the original PAK names. Remove the menu PAK and BaronPatchRepair EXE with the last mod. The optional [Spawn Shortcuts PAK](https://21baronth.github.io/utsmods/addons/UnderTheSand_BaronSpawnShortcuts_41_P.pak) adds a guide to the pause menu. Place it in `UnderTheSandREDUX/Content/Paks`.

> **Compatibility warning** · Wagon requires exactly one return PAK. Use the one that matches your setup. Add the camper or combined patch when needed. Missing or conflicting patches can affect pickups, returning home or cat interactions.

Close the game and back up %LOCALAPPDATA%/UnderTheSandREDUX/Saved/SaveGames. Use one method.

- **Windows installer** · Extract each ZIP to its own folder outside the game and run Install.cmd. Install the mods you want in any order. Each installer adds required patches and backs up obsolete ones offline. Never copy the entire Patches folder.
- **Manual PAK** · Move earlier versions out of UnderTheSandREDUX/Content/Paks. Copy the main PAK and only the matching files below into that folder. Keep their original filenames. [Select your mods to see every required patch](https://21baronth.github.io/utsmods/#patch-finder).
- **Changing mods** · After changing mods by hand, choose Exit & Fix Patches if a warning appears. Repair.cmd is also available in each ZIP. This updates patches without installing the parent mod. Backups go to UnderTheSandREDUX/Content/ModHubBackups. Check the console for warnings before starting the game.

## Manual compatibility PAKs

Use exactly one of the three Wagon return files. The camper or combined patch is additional.

- [Wagon return · Stock PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_Wagon_Return_Stock_27_P.pak) · Use with Wagon when neither Sierra nor UTTAF is installed.
- [Wagon return · Sierra PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_Wagon_Return_Sierra104_27_P.pak) · Use with Wagon and Sierra without UTTAF. The Sierra104 file also fits Sierra 1.1.1.
- [Wagon return · UTTAF PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak) · Use with Wagon and UTTAF, even with Sierra installed.
- [Wagon + Kangaroo PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_Wagon_Kangaroo_v36.1_35_P.pak) · Keeps the correct car and camper together on return. Skip this file if using all five mods.
- [All five · Combined PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_BaronCombined_v36.1_35_P.pak) · Only for all five current mods. Keep Sierra + UTTAF, Wagon return · UTTAF and the Kangaroo spare wheel patch. Remove the two standalone camper interaction patches.

## Combining all five mods

Use UTTAF Beta 17, Sierra 1.1.1, Wagon 1.0.0, Kangaroo 0.5.1 and Road Rituals 1.0.1. Current installers handle the full set automatically. Manual installs require exactly four extra files alongside the five main PAKs.

[Kangaroo spare wheel PAK](https://github.com/21baronth/uttaf/releases/download/v2.0.0-beta17/UnderTheSand_Kangaroo_UTTAF17_Spare_42_P.pak) · [Sierra + UTTAF PAK](https://github.com/21baronth/utssierra/releases/download/v1.1.1/UnderTheSand_Sierra_v1.1.1_UTTAFbeta15_34_P.pak) · [Wagon return · UTTAF PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak) · [All five · Combined PAK](https://github.com/21baronth/utswagon/releases/download/v1.0.0/UnderTheSand_BaronCombined_v36.1_35_P.pak)

Remove Stock, Sierra104 and the standalone camper and cat patches when using the full set. Other versions or mods that override these files may conflict.

## Driving the wagons

On foot, face at least 10 metres of open ground. Use Ctrl+1 for the Outback or Ctrl+4 for the Huntress. The number pad also works. Each shortcut checks whether that model already exists.

- The Huntress dashboard has a raised ivory wordmark with charcoal edging. The trunk has a matching charcoal wordmark with ivory edging.
- The Huntress cargo basket and roof rails have fitted collision shapes. The Huntress and Outback use the held steering wheel mesh for the placement preview.
- The Huntress has a shovel mount on the tailgate.

## Testing and rollback

On Update 36 each wagon towed Kangaroo through a tunnel with all five mods installed. The isolated runs started on the approach road, returned home and reloaded in a fresh game process. Checks covered six stored tapes plus the player, the hitch, wheels and body panels. Separate checks covered the three return patch selection graphs, the Stock spawn shortcuts and loading with Sierra.

To roll back, close the game, move the new files out of Paks and restore the previous mods and matching save together. Avoid loading your only save without its required mods.

## SHA-256 checksums

- `UnderTheSand_Wagon_v1.0.0_23_P.pak` · `c75af5ebda2abf2d4675038ebcd1479978b17041961b7ec53d385523bcb7906a`
- `utswagon_v1.0.0_Installer.zip` · `bfef72fd19246a4fa025bf90e60c53203c9db2d419789603b67cfd2f750fa0c0`
- `UnderTheSand_Wagon_Return_Stock_27_P.pak` · `1b4af2d5638130e193be72d118873b0a225aebe9403dc4256d2345bbda443a9d`
- `UnderTheSand_Wagon_Return_Sierra104_27_P.pak` · `d74a0d079355c3556b4fca00beb1ba93ab8179615938512456ab328b6fa26d00`
- `UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak` · `5d41ca2a6db97ecd1a2303db22609c2c9bbb6adc9826fc5907901d87c69854ec`
- `UnderTheSand_Wagon_Kangaroo_v36.1_35_P.pak` · `cc54447454e75e51eab2968df8d48ad60d00939270be4993981112ee70d3b726`
- `UnderTheSand_BaronCombined_v36.1_35_P.pak` · `54f835fab410074c3ef94a1732c20602977e775be56d788b42dd425c7da35ee8`

## Credits

Original 3D model · [Stylized Cartoon Wagon Car 80s](https://www.cgtrader.com/3d-models/car/car/stylized-cartoon-vagon-car-80s) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Wagon by Baron.

UNDER the SAND belongs to IndieMax. Mod design by Baron, with implementation and testing assistance from OpenAI Codex (GPT-6). Third-party model and texture rights remain with their owners.
