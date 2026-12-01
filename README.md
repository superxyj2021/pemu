
<p align="center">
  <a href="https://github.com/superxyj2021/pemu/blob/master/README.md"><img src="https://img.shields.io/badge/Lang-English-blue"></a>
  <a href="https://github.com/superxyj2021/pemu/blob/master/README_CN.md"><img src="https://img.shields.io/badge/Lang-中文-red"></a>
</p>

## Portable FBNeo Plus

If you enjoy this emulator, you can buy me a coffee ☕✨
My inspiration and motivation come from these coffees~~~

<p align="center">
  <img width="45%" src="https://github.com/superxyj2021/pemu/blob/master/src/cores/pfbneo/data/common/romfs/donate/donate.png" alt="WeChat Reward">
  <img width="45%" src="https://github.com/superxyj2021/pemu/blob/master/src/cores/pfbneo/data/common/romfs/donate/donate-paypal.png" alt="PayPal Donate">
</p>
        
About This Emulator
This emulator is forked from Cpasjuste's pemu project on GitHub. Its current and future goal is to serve as a FBNeo frontend for Switch. There are no plans to add other cores to become an all-in-one RetroArch-style emulator.
The aim is to build the best FBNeo frontend with a polished UI and intuitive, user-friendly controls.







~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~







[![linux-release](https://github.com/Cpasjuste/pemu/actions/workflows/linux-release.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/linux-release.yml)
[![linux-dev](https://github.com/Cpasjuste/pemu/actions/workflows/linux-dev.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/linux-dev.yml)  
[![windows-release](https://github.com/Cpasjuste/pemu/actions/workflows/windows-release.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/windows-release.yml)
[![windows-dev](https://github.com/Cpasjuste/pemu/actions/workflows/windows-dev.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/windows-dev.yml)  
[![switch-release](https://github.com/Cpasjuste/pemu/actions/workflows/switch-release.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/switch-release.yml)
[![switch-dev](https://github.com/Cpasjuste/pemu/actions/workflows/switch-dev.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/switch-dev.yml)  
[![3ds-release](https://github.com/Cpasjuste/pemu/actions/workflows/3ds-release.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/3ds-release.yml)
[![3ds-dev](https://github.com/Cpasjuste/pemu/actions/workflows/3ds-dev.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/3ds-dev.yml)  
[![ps4-release](https://github.com/Cpasjuste/pemu/actions/workflows/ps4-release.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/ps4-release.yml)
[![ps4-dev](https://github.com/Cpasjuste/pemu/actions/workflows/ps4-dev.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/ps4-dev.yml)  
[![vita-release](https://github.com/Cpasjuste/pemu/actions/workflows/vita-release.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/vita-release.yml)
[![vita-dev](https://github.com/Cpasjuste/pemu/actions/workflows/vita-dev.yml/badge.svg)](https://github.com/Cpasjuste/pemu/actions/workflows/vita-dev.yml)

## pEMU: Portable Emulator

**<ins>Building</ins>**

- [Linux](https://github.com/Cpasjuste/pemu/blob/master/.github/workflows/linux-release.yml)
- [Windows](https://github.com/Cpasjuste/pemu/blob/master/.github/workflows/windows-release.yml)
- [Nintendo Switch](https://github.com/Cpasjuste/pemu/blob/master/.github/workflows/switch-release.yml)
- [Sony PS4](https://github.com/Cpasjuste/pemu/blob/master/.github/workflows/ps4-release.yml)
- [Sony PS VITA](https://github.com/Cpasjuste/pemu/blob/master/.github/workflows/vita-release.yml)

**<ins>Gamelists</ins>**

- "pEMU" emulators use some "gamelist.xml" files to manage your rom files and medias (EmulationStation/Recalbox format).
  Since version 7.0, the emulator will look inside your roms folders for a "gamelist.xml" file (which can be made
  with ["Skraper"](https://www.skraper.net/) for example).
  Please note that only the "\<image>" and "\<video>" media tags are supported, you should
  configure "["Skraper"](https://www.skraper.net/)" accordingly.

**<ins>Roms</ins>**

- You can add as many roms paths as you want in the emulators configuration file ("config.cfg"), and here is the format:
    ```
    NAME       SYSTEM    SYSTEM_ID     PATH
    ARCADE = ( "Arcade", "0x12341234", "/roms/fbneo/arcade/" );
    ```
  [Except for pfbneo](https://github.com/Cpasjuste/pemu/tree/master/src/cores/pfbneo), "NAME", "SYSTEM" and "SYSTEM_ID" can be anything (but a unique system id is required per path, for example "0x1", "0x2", ...).

**<ins>Skins</ins>**

- Default skins are [embedded (romfs)](https://github.com/Cpasjuste/pemu/tree/master/data/common/romfs/skins/default) in
  the application.
  You can overwrite parts of the default theme by creating a folder named "default" in the "skins" directory of the data
  folder, and adding
  a ["config.cfg.override"](https://github.com/Cpasjuste/pemu/tree/master/pgen/data/common/romfs/skins/default/config.cfg.override) (
  and/or
  a ["config.cfg.override.43"](https://github.com/Cpasjuste/pemu/tree/master/data/common/romfs/skins/default/config.cfg.override.43)
  for 4/3 screens) file.
  You can also create a new directory with a new name to create a new theme,
  the [default](https://github.com/Cpasjuste/pemu/tree/master/data/common/romfs/skins/default) one is a good start to
  look at.
  Please note that the theme code/api is subject to change without warning, do not loose too much time on this...

**<ins>Custom instructions</ins>**

- [pfbneo](https://github.com/Cpasjuste/pemu/tree/master/src/cores/pfbneo)
- [pgen](https://github.com/Cpasjuste/pemu/tree/master/src/cores/pgen)
- [pnes](https://github.com/Cpasjuste/pemu/tree/master/src/cores/pnes)
- [psnes](https://github.com/Cpasjuste/pemu/tree/master/src/cores/psnes)
- [pgba](https://github.com/Cpasjuste/pemu/tree/master/src/cores/pgba)

I use [JetBrains CLion](https://www.jetbrains.com/clion/) IDE for all my open sources projects, thanks to the support !
