This repository adds M17 support back to [G4KLX's MMDVM firmware](https://github.com/g4klx/MMDVM), which removed it in August 2025, and adds M17 packet mode.

## Branches

- **`master`** follows G4KLX's current `master`, with M17 restored on top. It works with both the `master` and `v1.0` branches of [M17-Project/MMDVMHost](https://github.com/M17-Project/MMDVMHost): the serial protocol is the same.
- **`archived-master`** is this repository's previous `master`: G4KLX's code from January 2025 with M17 packet support. It is kept for reference and no longer updated.

**If you cloned this repository before November 2026:** `master` was replaced with a new history, not updated, so `git pull` on an old clone will fail. If you have no local changes to keep, run:

    git fetch origin
    git checkout master
    git reset --hard origin/master

## Building

`build-all.sh` builds the firmware for each supported board from the configurations in `Configs/` and puts the images in `release/`, which WPSD and the M17 hotspot installer use. It needs the ARM GCC toolchain (`gcc-arm-none-eabi` on Debian) and the STM32 library submodules (`git submodule update --init`).

## Releases for Pi-Star

`scripts/release_build.sh` builds every board in `boards.json` and writes `firmware.json`, the manifest Pi-Star's firmware updater reads, with `SHA256SUMS`. It comes from [MW0MWZ/MMDVM](https://github.com/MW0MWZ/MMDVM), Andy Taylor's fork that Pi-Star uses, so the board ids and the manifest format are the same. The Firmware workflow builds on every push; pushing a tag of G4KLX's firmware version from `Version.h` with `-m17` (`v20260424-m17`; `v20260424-m17.2` for a later M17 release of the same version; `v20260424-m17.test.1` for a pre-release; Pi-Star ignores tags with a second hyphen) publishes the images, `firmware.json` and `SHA256SUMS` as a GitHub release.

Pi-Star updates full MMDVM boards from MW0MWZ/MMDVM releases, which have no M17. To get this firmware instead, set the repository in `/etc/pistar-mcp/pistar-mcp.ini`:

    [firmware]
    repo_mmdvm=M17-Project/MMDVM

## Original README from upstream

This is the source code of the MMDVM firmware that supports D-Star, DMR, System Fusion, P25, NXDN, M17, dPMR (experimental), POCSAG, and FM modes.

It runs on the Arduino Due, the ST-Micro STM32F4xxx and STM32F7xxx processors, as well as the Teensy 3.5/3.6. What these platforms have in common is the use of an ARM Cortex-M3, M4, or M7 processors with a minimum clock speed greater of 80 MHz, and access to at least one analogue to digital converter, one digital to analogue converter, as well as a number of GPIO pins.

In order to build this software for the Arduino Due, you will need to edit a file within the Arduino GUI and that is detailed in the BUILD.txt file. The STM32 support is supplied via the ARM GCC compiler. The Teensy support uses Teensyduino.

This software is licenced under the GPL v2 and is primarily intended for amateur and educational use.

Portions of the ARM support code include the following copyright:

   Copyright (c) 2011 - 2013 ARM LIMITED

   All rights reserved.
   Redistribution and use in source and binary forms, with or without
   modification, are permitted provided that the following conditions are met:
   - Redistributions of source code must retain the above copyright
     notice, this list of conditions and the following disclaimer.
   - Redistributions in binary form must reproduce the above copyright
     notice, this list of conditions and the following disclaimer in the
     documentation and/or other materials provided with the distribution.
   - Neither the name of ARM nor the names of its contributors may be used
     to endorse or promote products derived from this software without
     specific prior written permission.

   THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
   AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
   IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
   ARE DISCLAIMED. IN NO EVENT SHALL COPYRIGHT HOLDERS AND CONTRIBUTORS BE
   LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
   CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
   SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
   INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
   CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
   ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
   POSSIBILITY OF SUCH DAMAGE.
