# Future Development Goals

**Compatibility and stability first — features second.**

The primary goal of this PicoGUS adaptation is reliable sound card emulation across different ISA host implementations, including industrial PC/104 systems and conventional desktop PCs. The focus is on improving existing functionality rather than adding new emulations. These goals also apply to the related Pico 2 (non-W) firmware wherever appropriate.

## Development priorities

### 1. Gravis UltraSound (GUS) — highest priority

- Improve compatibility across ISA chipsets with different bus and DMA timing characteristics.
- Preserve the qualified DMA terminal-count (TC) correction and investigate platform-specific timing using reproducible measurements.
- Improve sample upload integrity and prioritize time-critical sample reads from PSRAM.
- Maintain reliable playback, avoiding audio underruns, corruption and excessive processing latency.
- Monitor FIFO occupancy, memory bandwidth, SRAM usage and CPU core load; prevent buffer overflows and data loss.
- Retain a safe default for TC timing and support user calibration where justified by the measurements.
- Keep GUS as the primary regression-test reference.

### 2. Sound Blaster (SB)

- Review DSP timing, DMA transfers and interrupt handling.
- Investigate host-dependent timing and compatibility with DOS software.
- Measure and address demonstrated weaknesses without unnecessarily changing working emulation code.

### 3. AdLib / OPL

- Review register access timing, timer behavior and compatibility with older DOS software.
- Check whether host speed, bus latency or internal scheduling affects emulation accuracy.
- Preserve existing sound quality while correcting reproducible issues.

### 4. Wireless webdisk and POST diagnostics

- Preserve the existing WLAN, virtual disk image and POST diagnostic functions on the Pico 2 W.
- Give real-time audio processing priority over non-critical background work.
- Where necessary, defer disk operations or signal busy rather than compromise audio or data integrity.
- Keep diagnostic overhead low in time-critical paths.

### 5. CD-ROM emulation — deferred

CD-ROM emulation is not a current development priority. No expansion is planned until higher-priority compatibility and stability goals have been addressed.

## Engineering principles

- Analyze and measure before optimizing. Establish a reproducible failure before attempting to calibrate a timing parameter.
- Preserve known-good firmware snapshots and change as few variables as possible during each test.
- Use targeted ARM assembly only where measurements demonstrate a meaningful benefit in a time-critical routine; verify the result against the existing implementation.
- Minimize logging and instrumentation in hot paths. Prefer separate diagnostic builds for detailed bus investigations.
- Retain useful lightweight diagnostic counters and web-interface reports where they do not interfere with real-time operation.
- Reuse existing, proven solutions where practical. Avoid redesigning functional components without a clear technical or economic benefit.
- Validate changes on different ISA implementations, using the LiPPERT PC/104 (AMD Geode LX800) and MSI MS-6154 v2 (Pentium III, VIA chipset) as the initial reference systems.
- Use MIDIDEMO and DOOM in GUS mode as practical regression tests, alongside targeted diagnostics.
- Document the reason for each timing change, the test conditions, results and remaining limitations.

These are long-term development objectives, not a release schedule or a claim that the proposed improvements have already been implemented.

## Project lineage

This project builds on Ian Scott (polpo)'s [PicoGUS](https://github.com/polpo/picogus). The related [PicoGUS Pico 2 PC/104 project](https://github.com/bonkersk1/picogus-pico2-pc104) shares the sound-emulation compatibility and stability objectives.
