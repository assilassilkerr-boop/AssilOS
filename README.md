# AssilOS (Codenamed Aurès) 💾
[![Made in Algeria](https://www.madeinalgeria.dev/badge/assilos.svg)](https://www.madeinalgeria.dev/projects/assilos) [![License](https://img.shields.io/badge/License-bsd+patent-orange.svg)](https://opensource.org/licenses/BSD-2-Clause) [![Made in Algeria](https://img.shields.io/badge/Made%20in-Algeria-green.svg)](https://en.wikipedia.org/wiki/Batna,_Algeria)
[![Stand With Palestine](https://raw.githubusercontent.com/TheBSD/StandWithPalestine/main/banner-no-action.svg)](https://thebsd.github.io/StandWithPalestine)


AssilOS is monolithc boot-sector operating system that based on bootOS, is it not linux-based.

### license
AssilOS is released under BSD+Patent license, you can modify, sell, redistribute under BSD terms, see [License](LICENSE).

### screenshot
![screenshot](SCREENSHOT.PNG)

### requirements
- linux distros/BSD/macOS/windows/Android (via Termux)
- CSM enabled
- QEMU (recommanded)
- virtualbox (optional)
- DOSBox-X (optional)
- NASM assembler

### Can it run bootOS programs and bootOS games?
- yes!, it can run programs or games because AssilOS is based on bootOS, you can get them from [nanochess](https://github.com/nanochess/)
- also, you can create your own programs or games (they must fit to 512-bytes!) 
- avoid use DOS programs, as they won't fit into 512-bytes

### limitations
- USB and CD booting are not supported
- Legacy BIOS-only, no UEFI support
- 16-bits

### rules

- you can: study, modify, distribute AssilOS (with requirements), use it in commercial products, use it for retro computing.
- you cannot: remove copyright notice of nanochess or AssilOS Project, claim as your own, use it for illegal actions, use names and copyright holders name to endorse, or using trademarked logo/names of AssilOS 

### build instruction
nasm -f bin os.asm -l os.lst -o os.img

### Program example
- $enter+
- hbb 17 7c 8a 07 84 c0 74 0c 53 b4 0e bb 0f 00 cd+
- h10 5b 43 eb ee cd 20 68 65 6c 6c 6f 2c 20 61 73+
- h73 69 6c 0d 0a 00+
- h+
- *assil+
- $assil+
- hello, assil
- $

