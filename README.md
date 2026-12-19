# BLOKMASTER

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/BlokMaster.png" height="380" alt="BloKMaster in VCV Rack">

A full mastering chain in one panel. Tone section with low cut, low and high shelves, tilt and air. A glue compressor with soft knee, sidechain high-pass, external sidechain and parallel mix. Then saturation, punch, a three-band leveler, mid and side gain, width and mono bass, and a look-ahead limiter with ceiling and release. A spectrum analyzer with momentary, short-term and integrated loudness sits beside a vectorscope with correlation and level and gain-reduction meters. Bypass, mono check and side solo buttons, plus CV for threshold, drive and width.

## In this repo

Module: **BloKMaster**. Code as in SynTHBloK 2.4.1:

- [`src/BloKMaster.cpp`](src/BloKMaster.cpp)
- [`src/BloKMaster_layout.hpp`](src/BloKMaster_layout.hpp)
- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/ModulePictures.hpp`](src/ModulePictures.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-BlokMaster/commits): from when BLOKMASTER was its own plugin, then these updates from SynTHBloK
- [Every change to `src/BloKMaster.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/BloKMaster.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
