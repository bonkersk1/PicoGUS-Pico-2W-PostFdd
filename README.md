# PicoGUS Pico 2 W – Wireless POST & Virtual Floppy

An experimental, non-commercial hobby side project of [PicoGUS Pico 2 PC/104](https://github.com/bonkersk1/picogus-pico2-pc104), based on Ian Scott (polpo)'s [PicoGUS](https://github.com/polpo/picogus) (upstream v4.2.0).

## Project overview

The project explores three functions on a single ISA card using a Raspberry Pi Pico 2 W on PicoGUS revision 1.2:

- **Gravis UltraSound emulation:** retaining the original sound card functionality.
- **Wireless POST diagnostics:** passively capturing BIOS POST codes from ISA port 80h and displaying them through a web interface hosted on the Pico 2 W, without requiring DOS or a network card on the vintage PC. POST monitoring is disabled when GUS is initialized using PGUSINI2.
- **Virtual floppy image drive:** uploading disk images through the browser, accessing them under DOS via an installable block device driver, and detaching and downloading modified images. The upper 4 MB of the 8 MB PSRAM is reserved for disk images, leaving the lower 4 MB for GUS operation. No conventional floppy controller resources (0x3F0, IRQ 6 or DMA 2) are required.

## Web interface preview

![Stage 2.2B web interface concept preview](docs/web-interface-preview.svg)

*Concept illustration based on the Stage 2.2B interface, with simulated POST codes and disk status. Not a live hardware screenshot.*

## Development status

The underlying functionality has been tested on a PC/104-based industrial PC. Stage 2.2B is the current experimental development version; final hardware validation is pending.

Known limitations:

- POST capture depends on the Pico 2 W startup time relative to the host BIOS. Codes emitted before the Pico is ready may be missed. Complete capture and compatibility with other motherboards are not guaranteed.
- DOS currently recognizes the virtual drive as an installable block device, not a conventional floppy drive. Native floppy recognition and formatting are not supported yet.

## Downloads – Stage 2.2 public development snapshots

Both versions are experimental 360 MHz test builds for the Pico 2 W adaptation.

| Version | Status | Firmware | Full package | Instructions |
| --- | --- | --- | --- | --- |
| Stage 2.2b | Current test snapshot | [UF2](Stage2.2b/PicoGUS-2W-Webdisk-POST-360MHz-Stage2.2b-public.uf2) | [ZIP](Stage2.2b/PicoGUS-2W-Webdisk-POST-360MHz-Stage2.2b-public.zip) | [Release notes](Stage2.2b/PUBLIC-RELEASE.md) · [Quick start](Stage2.2b/START-HERE-EN.txt) · [DOS drivers](Stage2.2b/DRIVERS.TXT) · [SHA-256](Stage2.2b/SHA256SUMS.txt) |
| Stage 2.2a | Earlier rollback candidate | [UF2](Stage2.2a/PicoGUS-2W-Webdisk-POST-360MHz-Stage2.2a-public.uf2) | [ZIP](Stage2.2a/PicoGUS-2W-Webdisk-POST-360MHz-Stage2.2a-public.zip) | [Release notes](Stage2.2a/PUBLIC-RELEASE.md) · [Quick start](Stage2.2a/START-HERE-EN.txt) · [DOS drivers](Stage2.2a/DRIVERS.TXT) · [SHA-256](Stage2.2a/SHA256SUMS.txt) |

Stage 2.2a adds safe ejection of the virtual disk image. Stage 2.2b additionally improves downloading under the original filename and offers byte-for-byte verification of a saved image. Browser confirmation is still required; automatic local file overwriting is not supported.

**Known limitations in both versions:** DOS FORMAT and BIOS/DOS recognition as a conventional floppy drive are not supported. Use an already formatted 1.44 MB FAT12 disk image with the provided DOS block driver. Hardware compatibility, simultaneous disk/audio operation and real browser behavior require further testing.

The public firmware uses the intentionally public WPA2 password `PicoGUS-Public` for the `PicoGUS-Disk` access point (http://192.168.4.1/). Only the embedded password bytes were replaced in the original UF2 builds; no other firmware bytes were changed. The public variants have been structurally checked but not independently rebuilt or hardware-tested. For private use rebuild with your own password following the build instructions.

The full ZIPs include the corresponding source trees, English documentation, DOS drivers, diagnostic tools, test disk image, license notices and checksums. See [Stage 2.2b architecture and build guide](Stage2.2b/README-EN.md) or [Stage 2.2a guide](Stage2.2a/README-EN.md).

## About this project

I am a vintage computing and electronics hobbyist, not a professional electronics engineer or software developer. Implementation has been carried out with AI assistance, alongside hands-on experimentation, troubleshooting and real-hardware testing. Feedback and constructive criticism are welcome.

## Credits and licensing

Credit for the original PicoGUS design and software belongs to Ian Scott (polpo) and the upstream contributors. This is an independent experimental extension, not an official PicoGUS release. The corresponding source packages include the upstream and third-party licenses and copyright notices.
