# JAVELIN-NX
Semi-Lightweight Custom Firmware Pack bundled with HorizonOC for Nintendo Switches. It has the essentials and some of the more useful apps that I would recommend to anyone.

![Banner](banner.jpg)

> [!NOTE]  
> The project is being developed for informational purposes showing the capabilities of the Switch hardware and is not aimed at extracting commercial benefits.

> [!WARNING]  
> ATTENTION! Overclocking the console does not lead to irreversible consequences, however it poses a risk to data due and the tool HorizonOC can be dangerous if misused. Therefore, it is strongly recommended to use overclocking exclusively in emuMMC and make backups. USE AT YOUR OWN RISK! 

## Community & support
 
Discord: [NSwitch 60FPS Cheats & Mods](https://discord.com/invite/UqN6FcepTQ) (channel #overclocking)
Discord: [Horizon OC](https://discord.gg/rCPYbypzg) (Channel #overclocking)

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [HomeBrew Menu](#homebrew-menu)
- [Supported Hardware](#supported-hardware)
- [Guides](#guides)
- [FAQ](#faq)
- [Included Content](#included-content)
- [Community & Support](#community--support)
- [Credits](#credits)

## Installation

1. Make a backup and remove everything except the `Nintendo` and `emuMMC` folders on the SD card.
2. Unpack [JAVELIN-NX](https://github.com/JAVELINx19/JAVELIN-NX/raw/main/JAVELIN-NX.zip) to the root of the SD card. Use a card reader, or `Hekate` → `Tools` → `USB Tools` → `SD Card`. 

## Usage

1. From `Hekate` → `Launch` choose `EMUMMC - (CFW)`
2. Opening the `Ultrahand` menu by the default button combination `ZR + ZL + Down`(This can be changed at anytime).
3. Use the `Horizon OC` overlay to manage overclocking settings. First you should refer to the [Guides](#guides) and before using any overclocks, you must not without enabling Undervolt modes first!
4. The lower the acceleration parameters, the safer and the fewer side effects. `Use wisely and refer to the Guides first!`
5. Recommended overclocking parameters for handheld mode and battery life on `Mariko`: CPU `1020 - 1428`, GPU `768 - 921`, Mem 2100Mhz-2400Mhz.
6. Handheld power draw will determine your clocks, this will depend on your battery life goals, but keep power draw under 8.5W-11W max.
7. Using an official Switch Charger/PD-Charger, you can use your desired clocks after you've completed overclock and undervolting setup for your switch.
8. This will take a considerable amount of stability testing so make sure learn your console's most stable settings first.

## HomeBrew Menu

To launch HomeBrew apps open the Album or any game icon whilst holding the `R` button. You can also install a forwarder application via `Sphaira` or `DBI`
I suggest using Sphaira and navigating to the hbloader.nro or sphaira.nro and pressing `X` and choosing `Install Forwarder` (Make Home screen forwarders ONLY in EmuMMC). 

Sphaira can also be used to replace the standard HomeBrew Menu. With Sphaira open, Press `Y(Menu)` → `Advanced Options` → `Replace hbmenu on exit`

## Supported Hardware

- Nintendo Switch V1 (Erista)
- Nintendo Switch V2 (Mariko)
- Nintendo Switch Lite (Mariko)
- Nintendo Switch OLED (Mariko)

## Guides

- [Mariko OC Guide](https://rentry.co/mariko/)  
- [Erista OC Guide](https://rentry.co/erista/)  
- [How to Test Stability](https://rentry.co/howtoteststability/)  

## FAQ

- If there are problems after installation(Macbook Users), try to fix the attributes: `Hekate` → `Tools` → `Arch Bit`
- For questions, help, wishes and suggestions, feel free to contact the Discord Server Partners [NSwitch 60FPS Cheats & Mods](https://discord.com/invite/UqN6FcepTQ) (channel #overlocking) and [Horizon OC](https://discord.gg/rCPYbypzg) (Channel #overclocking)

## Included Content
Custom packages.ini for Ultrahand to include an easy toggle for the FTP Server and for toggling USB3 Mode

![Example](example1.jpg) ![Example2](example2.jpg)

- [Atmosphere](https://github.com/Atmosphere-NX/Atmosphere)
- [Hekate](https://github.com/CTCaer/hekate)
- [Horizon-OC](https://github.com/Horizon-OC/Horizon-OC)
- [Sys-Patch](https://github.com/impeeza/sys-patch)
- [NX-Fancontrol](https://github.com/Lightos1/NX-FanControl)
- [SaltyNX](https://github.com/masagrator/SaltyNX)
- [FPSLocker](https://github.com/masagrator/FPSLocker)
- [ReverseNX-RT](https://github.com/ppkantorski/ReverseNX-RT)
- [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay)
- [Status Monitor](https://github.com/masagrator/Status-Monitor-Overlay)
- [sys-FTP](https://github.com/ppkantorski/ftpsrv)
- [DBI](https://github.com/rashevskyv/DBIPatcher)
- [SwitchBlade](https://github.com/exploitz86/SwitchBlade)
- [Lockpick RCM](https://github.com/s1204IT/Lockpick_RCM)
- [TegraExplorer](https://github.com/suchmememanyskill/TegraExplorer)

## Credits

| Contributor | Role |
|---|---|
| **Lightos's Cat** | Cat |
| **Souldbminer** | hoc-clk and loader development |
| **Lightos** | Loader patches, hoc-clk development, guides |
| **TDRR** | HOC logo design |
| **tetetete-ctrl** | Website design |
| **SciresM** | Atmosphere CFW |
| **CTCaer** | L4T, Hekate, proper RAM timings |
| **KazushiMe** | Switch OC Suite |
| **Hanai3bi (Meha)** | Switch OC Suite, EOS, sys-clk-eos |
| **NaGaa95** | L4T-OC kernel, Status Monitor fork |
| **B3711 (halop)** | EOS, contributions |
| **sys-clk team** (m4xw, p-sam, natinusala) | sys-clk |
| **Dominatorul** | Soctherm driver, guides, general help |
| **ppkantorski** | Ultrahand sys-clk & Status Monitor fork |
| **MasaGratoR** | Status Monitor & Display Refresh Rate driver |
| **MasaGratoR, ZachyCatGames** | General help |
| **Dominatorul, Samybigio, Arcdelta, Miki, Happy, Winnerboi77, Blaise, Alvise, agjeocach, frost, letum00, Xenshen** | Testing |
| **Samybigio2011, Miki** | Italian translations |
| **angelblaster** | Korean translations |
| **q1332348216-glitch** | Chinese translations |
| **Nvidia** | [Tegra X1 TRM](https://developer.nvidia.com/embedded/dlc/tegra-x1-technical-reference-manual), soctherm driver, L4T |
