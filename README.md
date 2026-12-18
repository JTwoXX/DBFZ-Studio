# ![DBFZ Studio][banner]

<p align="center">
  <a href="https://github.com/JTwoXX/DBFZ-Studio/releases/latest/download/DBFZStudio-win-Setup.exe"><strong>Download DBFZ Studio for Windows x64</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/JTwoXX/DBFZ-Studio/releases/latest">Release notes &amp; SHA-256</a>
  &nbsp; · &nbsp; <a href="https://github.com/JTwoXX/DBFZ-MODS-Releases/releases/latest">JTwoXX mods</a>
</p>

**DBFZ Studio** is a standalone mod manager for the Steam edition of **Dragon Ball FighterZ**. Add up to **31 fighters** and **10 stages** without replacing the originals. Switch between a training setup and a custom lineup for local matches, or choose **Vanilla** to play the unmodded game.

## Install your first mod

1. Close FighterZ and any open copy of Studio, then run **DBFZStudio-win-Setup.exe**. Open **DBFZ Studio** from the Start menu. If prompted, select the **DRAGON BALL FighterZ** folder that contains `RED`.
2. Open **Browse mods → JTwoXX**. Choose a mod and select **Install**.
3. Open **Gameplay**, enable the mod and select **Launch game** for offline play.

| JTwoXX mods | GameBanana |
| :---: | :---: |
| ![Better Training Tools and DBFZ Tag Cancel in the JTwoXX catalog][jtwoxx] | ![Community stages and skins in Studio’s GameBanana browser][community] |

- **Better Training Tools** lets you take over a replay, save a missed punish as a clip and practice it from either side.
- **DBFZ Tag Cancel** (Active Tag) lets you spend one bar to take control of an assist that’s already on screen.

For JTwoXX mods, Studio verifies the catalog signature and each ZIP’s SHA-256 before installation. For community mods, open GameBanana, Nexus Mods, ModDB or itch.io in the same browser.

## Build your roster

Studio starts with an empty mod library and the expanded grids already enabled. Select a **+** under **Characters** or **Stages** and assign a compatible mod. Two mods based on the same fighter can each have their own slot.

| 31 extra fighter slots | 10 extra stage slots |
| :---: | :---: |
| ![Character grid with the original cast and an extra fourth row][characters] | ![Stage grid with ten open slots for additional arenas][stages] |

**Already have mods?** Drop a mod archive or folder onto Studio. If you use Unverum, choose **Import from Unverum** to copy selected mods into Studio’s library. Your original files and loadout stay in place.

## Save and share setups

Save your lineup under **Presets**. To share it, choose **Play together → Share setup** and send a friend the `.slotstudio` file. It lists your settings and mod fingerprints. Each player needs their own copies of the mods.

Your friend can drop the file onto Studio to see what’s missing. Once everything matches, **Match & launch once** applies your setup for one session. Their saved lineup stays intact.

## Customize colors and music

If you have the optional local catalogs, open **Settings → Connect catalogs**. You can then edit outfit colors in **Fighter Hub** and preview fighter and stage themes in **Music**. The installer doesn’t include these catalogs.

| Custom colors | Music previews |
| :---: | :---: |
| ![Editing the color of Goku’s outfit with a live character preview][colors] | ![Browsing fighter themes and previewing Goku’s original track][music] |

## Updates and Windows signing

The installer is the only file you need from [Releases](https://github.com/JTwoXX/DBFZ-Studio/releases). Studio checks for updates on startup, downloads them in the background and installs them when you close it. To update sooner, choose **Restart to update**. You can also check manually in **Settings → Check for updates**.

**Upgrading from v1.0.0?** Run the installer once to enable automatic updates. Your library and presets stay in place.

The installer is self-signed by **JTwoXX**. Windows may show an unknown publisher or SmartScreen warning. You can compare the installer’s SHA-256 with the [published checksum](https://github.com/JTwoXX/DBFZ-Studio/releases/latest). You don’t need to install a certificate or change Windows security settings.

[banner]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/banner.png
[jtwoxx]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/jtwoxx.png
[community]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/community.png
[characters]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/characters.png
[stages]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/stages.png
[colors]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/custom-colors.png
[music]: https://raw.githubusercontent.com/JTwoXX/DBFZ-Studio/47e1c5e812062c6ff8cc3e74aeefb2cd716036e0/music.png
