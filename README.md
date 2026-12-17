# Wagon · v0.3.11

Unofficial community mod by 21baronth for **UNDER the SAND · Update 36 · Steam Windows build 27473603**.

Drive the Huntress and Outback. This test release includes three return-home variants. Choose exactly one for your setup.

[**PAK bundle**](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_v0.3.11_Test.zip) · [**Windows installer**](https://github.com/21baronth/utswagon/releases/download/v0.3.11/utswagon_v0.3.11_Installer.zip) · [Mod Hub](https://21baronth.github.io/utsmods/) · [Screenshots and guide](https://21baronth.github.io/utsmods/wagon.html) · [Report a bug](https://21baronth.github.io/utsmods/report.html)

Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and our [policy notice](MODDING_POLICY.md) before using or distributing mods. A purchased copy of the game is required.

## Installation

1. Close the game and back up %LOCALAPPDATA%/UnderTheSandREDUX/Saved/SaveGames. Choose one download.
2. **Installer** · Extract the whole ZIP, run Install.cmd and confirm the game folder. The installer backs up recognized older versions.
3. **Manual** · Move earlier versions of this mod outside UnderTheSandREDUX/Content/Paks. Extract the PAK bundle into a temporary folder. Copy the main PAK and exactly one ReturnHome PAK from the table below into Paks.

| Return-home PAK | Setup |
| --- | --- |
| `Stock` | Wagon without Sierra or UTTAF |
| `Sierra104` | Sierra 1.0.4 without UTTAF |
| `UTTAFBeta14or15` | UTTAF 2.0 Beta 14, 15 or 15.1, with or without Sierra |

The return-home PAK overrides `CONT_Level`. Other Sierra and UTTAF versions are unverified. To roll back, remove the installed Wagon and return-home PAKs and restore the previous versions.

## Driving the wagons

On foot, face open ground. Use Ctrl+1 for the Outback or Ctrl+4 for the Huntress. The number pad also works.

- The Huntress dashboard has a raised ivory wordmark with charcoal edging. The trunk has a matching charcoal wordmark with ivory edging.
- The Huntress cargo basket and roof rails have fitted collision shapes. The Huntress and Outback use the held steering wheel mesh for the placement preview.
- The Huntress has a shovel mount on the tailgate.

## Combining all five mods

Only for UTTAF Beta 15.1, SIERRA 1.1.1 with its UTTAF compatibility file, Road Rituals 0.9.2, Wagon 0.3.11 with the UTTAFBeta14or15 return file, and Kangaroo 0.5.1 together. After installing those five, place the [combined compatibility PAK](https://github.com/21baronth/uttaf/releases/download/v2.0.0-beta15.1/UnderTheSand_BaronCombined_v36.1_35_P.pak) in Paks. It combines changes to the cat interactions and vehicle return logic. Remove the combined PAK before changing this set. Other combinations can conflict.

## Testing and rollback

An isolated game session loaded and wrote a test save with this mod. The complete five-mod setup loaded and saved three test profiles across restarts. These checks do not cover every interaction, full road trips or all combinations.

To roll back, close the game, move the new files out of Paks and restore the previous mods and matching save together. Avoid loading your only save without its required mods.

## SHA-256 checksums

- UnderTheSand_Wagon_v0.3.11_Test.zip  
  2d1178772291e72dc38b300f2d0273dddeb6e109be7883e3a1643a9fb9843f98
- utswagon_v0.3.11_Installer.zip  
  4c85ce0b6e1164bb08f2fe79ffbc65b297cb2e0adf056470d85016c0c8d2b0e6

## Credits

Original 3D model · [Stylized Cartoon Wagon Car 80s](https://www.cgtrader.com/3d-models/car/car/stylized-cartoon-vagon-car-80s) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Wagon by Baron.

UNDER the SAND belongs to IndieMax. Mod design by Baron, with implementation and testing assistance from OpenAI Codex. Third-party model and texture rights remain with their owners.
