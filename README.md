# Meerya Speaker - Public Releases

This repository contains public releases of the Meerya Speaker Raspberry Pi images.

## Latest Release

Download the latest image from the [Releases](https://github.com/dcmcshan/meerya-speaker-releases/releases) page.

## What's Included

- Raspberry Pi OS 64-bit Lite (Bookworm)
- Custom kernel 6.12.x with WM8962 codec support
- Meerya WM8962 device tree overlay
- USB Audio Class 2 (UAC2) gadget mode
- USB bridge service (UAC2 → WM8962)
- Continuous boot tone for speaker verification
- Pre-configured I2C, I2S, and audio routing

## Installation

1. Download the latest `.img.xz` file from [Releases](https://github.com/dcmcshan/meerya-speaker-releases/releases)
2. Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
3. Choose OS → **Use custom** → select the downloaded file
4. Choose your SD card and write

## First Boot

- **Hostname:** `meerya`
- **Username:** `meerya`
- **Password:** `meerya`
- **SSH:** Enabled by default
- **Boot Tone:** Plays continuously to verify speaker

## Hardware Requirements

- Raspberry Pi Zero 2 W
- Meerya Speaker Rev B board with WM8962 codec
- 4GB+ microSD card
- Speaker connected to WM8962 output

## Source Code

The source code is maintained in a private repository. This repository is for releases only.

## Support

For issues or questions, contact the repository owner.

## License

See individual release notes for licensing information.
