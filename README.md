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

## Planned publication

Public development snapshots will start with Stage 2.2. Source code, firmware, DOS drivers, build instructions and an English DRIVERS.TXT explaining installation and usage will follow after review. No firmware or driver downloads are available here yet.

## About this project

I am a vintage computing and electronics hobbyist, not a professional electronics engineer or software developer. Implementation has been carried out with AI assistance, alongside hands-on experimentation, troubleshooting and real-hardware testing. Feedback and constructive criticism are welcome.

## Credits and licensing

Credit for the original PicoGUS design and software belongs to Ian Scott (polpo) and the upstream contributors. This is an independent experimental extension, not an official PicoGUS release. The applicable upstream and third-party license terms and copyright notices will be reviewed and included with the corresponding source distributions before publication.
