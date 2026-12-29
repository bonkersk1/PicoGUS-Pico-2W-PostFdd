# Public Stage 2.2a snapshot — rollback candidate

**Experimental 360 MHz firmware for Raspberry Pi Pico 2 W / compatible PicoGUS ISA hardware.** This is a hobby project, not an official PicoGUS release. Not a hardware-qualified release.

Adds safe Eject Disk Image, explicit dirty-media confirmation and reinsert/media-change handling.

Known limitations: DOS FORMAT does not work; DOS/BIOS does not recognize this as a conventional floppy drive (A:/B:). Use preformatted 1.44 MB FAT12 images via the supplied DOS block driver. POST capture is board/startup-timing dependent. Concurrent I/O/audio compatibility and full hardware validation remain open. No changes to the original sound mode controls are intended.

Connect to SSID **PicoGUS-Disk** using the intentionally public WPA2 password **PicoGUS-Public** and open http://192.168.4.1/. This password is shared publicly; use only in a controlled environment and build with your own unique password for private use.

The UF2 is the existing Stage 2.2a build with only its embedded 14-byte AP-password field replaced, across UF2 payload boundaries as required. All other bytes, UF2 headers and addresses were checked unchanged. The public variant has not been recompiled or tested on hardware; the documented historical build tests apply to the original snapshot. The included source allows a clean rebuild using PICOGUS_AP_PASSWORD. Original private firmware and credentials are not distributed.

Public UF2 SHA-256: `b365ec46920dfd1e1fd427f78bfaff98bfdafa59f667c9886229e8b7b6849a5f`

Read README-EN.md and START-HERE-EN.txt in the full package for installation, tests, recovery, build instructions and credits. DRIVERS.TXT explains DOS software. Corresponding source, original upstream notices and third-party licenses are included in the ZIP.
