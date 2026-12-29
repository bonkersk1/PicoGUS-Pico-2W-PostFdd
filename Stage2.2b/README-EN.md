# PicoGUS 2 W: POST/Webdisk Stage 2.2b (360 MHz)

**Status: compiled hardware-test candidate, not hardware-validated release.** Stage 2.1 remains the known read-working fallback. No wiring change, no new READY program, no change to GUS resources. Disk protocol remains version 1 (ports 2A0h–2A4h); POST is passive at port 80h. The existing PGUSINI2.EXE recognizes the firmware name picogus-gus-post-r2.2b.

## Stage 2.2b — 29 December 2026: local image write-back

The user confirmed that exporting to a new filename works, but saving over the original Windows file with the same name leaves it unchanged. The actual Windows/browser cause is not yet demonstrated.

The web UI now reads the complete selected file into a RAM byte array on Insert Image, clears the file input before sending that byte array, and retains only the original basename after confirmed insertion. Before Download Current Image it clears any pending local selection. The download uses the inserted filename (fallback diskette.img if no name is known, e.g. after page reload); the mounted Pico image remains available and is never automatically ejected or discarded. The filename is local to this page session, not stored by the Pico. Use one browser session for insertion/export.

The HTTP download itself cannot force or observe local replacement. Enable the browser's save-location prompt, select the original folder, choose the original filename and confirm Replace. The UI explicitly reports download requested, not saved. After the browser finishes, select the actual saved original with Verify saved file against the last download. This reopens the file and compares all 1,474,560 bytes to the exact exported snapshot; mismatching bytes and alternate names are reported. This verifies selected content, not the full local path (which the page cannot see). If the selected file differs, keep the modified image on the Pico and use Save As under a new name. The original symptom is not yet proven fixed on Windows. The direct secure-context file picker is not available on the normal Pico HTTP page; do not weaken browser security settings.

Build: Pico SDK 2.3.1, ARM GCC 14.2.1, 360 MHz, firmware identification picogus-gus-post-r2.2b, 4337 blocks, 2220544 bytes, original private-build SHA-256 619fa4b4ade42e7ab20eb23caa9fc63790b43c17923529c91e8c41bfb5bfae64. Full host regression, HTTP and DOM/JS tests passed, including original filename, released input, stale/renamed/short files, and no automatic eject. UF2 payload, vectors, POST SRAM, and exact embedded HTML checked. DOS binaries, network configuration and disk/HTTP/board source are unchanged. Real Chromium test could not launch (binary missing); real browser/Windows overwrite and hardware regression remain untested. Stage 2.2a, 2.2 and 2.1 remain intact; no GitHub changes.

## Stage 2.2a — 29 December 2026: Eject Disk Image

In the Floppy Drive tab, click **Eject Disk Image**. The disk is logically removed immediately if idle and clean; modified media requires explicit confirmation. Download the image first to keep DOS changes. Close DOS files and finish disk operations before ejecting. The button is disabled for an empty/busy drive. Server-side checks refuse active DOS ownership, upload, download, commit or outstanding worker activity, and reject dirty media unless discard was explicitly requested. Eject sends POST with a one-byte body; GET cannot eject. The existing media-change flag is asserted, the media-present/dirty flags are cleared, and subsequent DOS opens fail until a fresh image is inserted and acknowledged. PSRAM is not erased; the old contents are no longer accessible via disk operations. The 360 MHz clock, WLAN, DOS binaries and disk protocol are unchanged.

Validation: ARM build and UF2 structural verification passed (4325 blocks, 2214400 bytes, SHA-256 23f9cbc4c0e1db80638b7b764b10e617b1aa50d8c0c987fc3bb2d0f17ba4781b). Full existing regression suite plus threaded ownership/eject, HTTP malformed requests and refusal, clean/dirty ejection and reinsertion, and JavaScript confirmation tests passed. Hardware tests remain pending, including DOS media-change behavior and audio timing. Stage 2.2 and Stage 2.1 remain intact.

## Files

- PicoGUS-2W-Webdisk-POST-360MHz-Stage2.2b-public.uf2: newly compiled RP2350 MULTIFW firmware (bootloader + GUS, AdLib, MPU, PSG, SB, USB).
- PGUSINI2.EXE: existing integrated READY/GUS initializer, not rebuilt; actual executable tested against new firmware identification.
- PGDISK.SYS / PGSAFE.SYS: adaptive and conservative R/W drivers rebuilt from the WIP checkpoint; each written sector is confirmed by DOS readback. Load exactly one driver.
- PGDLY.SYS: unchanged Stage 2.1 delayed read-only fallback; PGDOLD.COM is the old direct diagnostic, PGDTEST.COM is adaptive diagnostic 2.2, PGDWAIT.COM is the previous quiet-wait test. Direct diagnostics are read-only but acknowledge media change.
- POSTFDD.IMG: reusable 1.44 MB disposable FAT12 reference; boot-sector CRC16=2125h, signature 55AAh, README.TXT (73 bytes), PATTERN.BIN (4096 bytes).
- START-HERE-EN.txt, PUBLIC-RELEASE.md, DRIVERS.TXT, SHA256SUMS.txt: instructions, public AP password, DOS driver information and checksums.
- source/PicoGUS-2W-Disk: full current PicoGUS and DOS source, previous Stage 2.1 notes for provenance, new tests and raw results. SDK and compiler are external dependencies.

## Firmware repair

Previously Core 0's disk_service masked interrupts during PSRAM DMA, including frequent disk transfers. ISA PIO waits for the CPU's first address-match response before asserting IOCHRDY; this is a plausible explanation for the 0xFF reads seen on hardware. Stage 2.2 removes runtime FDD PSRAM work from Core 0 (including web upload/download/commit). Core 0 owns ISA/POST/control state and handles only SRAM bytes, state changes and a single release/acquire job mailbox. It avoids IRQ masking on the idle service path. Core 1 runs a worker before READY and in the GUS loop after READY. The 1 MiB GUS RAM full write/verify/clear after READY request has also moved to Core 1 and interleaves with disk work. The original short cold-start PSRAM detection probes are unchanged.

The mailbox is single-slot with monotonically changing request ID and explicit EMPTY/POSTED/DONE states. Core 1 exclusively owns the sector buffer while POSTED. Read data is published only after the entire sector; verified writes only become idle after all 512 bytes are committed and independently reread by firmware. An abandoned READ is cancelled on the next worker step; CLOSE during a posted write defers owner release until verification finishes. New DOS/HTTP owners cannot reuse a live request or buffer. Invalid commands enter D_FAILED; partial or failed writes are dirty (not automatically rolled back). Web uploads verify staging, and the final fixed-slot commit copies/validates each 16 B. A failed commit invalidates the active image so it cannot be exported as valid. The existing 8 MiB PSRAM layout is unchanged: GF1 0–0xFFFFF; active disk 0x400000; staging 0x600000. Image contents remain volatile.

The PSRAM bus still has its original spinlock. The new worker tries that lock without waiting behind another core; it defers if any PSRAM DMA or previous wire frame is still active. Its command frames are local, separate from GUS command buffers. Each successful worker step is a single at-most-16-byte aligned SPI transaction. IRQs remain masked on Core 1 only while that wire transaction is in progress, preventing IRQ reentry and corruption. The actual wire-frame end is checked, not just TX DMA completion. CORE0 GUS direct DRAM port access remains under the original protected GUS path. Existing async GUS DMA frame reuse is protected from editing the frame before DMA consumed it. The audio PWM ISR and ISA DMA ISR priorities are unchanged. During active ISA DMA, disk worker work defers; otherwise the worker starts only when PWM is not pending and the remaining sample time exceeds a provisional 6–12 microsecond guard. This intentionally trades peak disk throughput for audio margin. Web callbacks remain synchronous at the HTTP layer, waiting for the worker **with IRQs enabled**; the actual SRAM buffer remains valid until completion.

A 16-byte read is 40 command/dummy bits + 128 data bits = 168 SCK bits. At nominal 100 MHz SCK (360 MHz / 1.8 PIO divider / 2 instructions per bit), wire time is approximately 1.68 microseconds; write about 1.60 microseconds. This is a calculation, not measured IRQ-exclusion time: DMA/arbitration and code overhead add to it. Individual bus transactions still use blocking DMA/PIO completion under the lock: catastrophic hardware stalls are not newly recovered. Overclocking remains experimental. Real latency, throughput, audio overrun and no-FF behavior cannot be confirmed until board tests.

### Timing counters

http://192.168.4.1/timing.txt (also linked in the Floppy Drive tab):
- PSRAM bursts: completed worker bursts (including READY RAM test).
- busy retries: avoided transfers because the common lock or PSRAM hardware was busy.
- max masked us / bursts >6us: timer-resolution estimate of the worker IRQ-mask duration, including successful bus acquisition and wire completion.
- PWM max entry ticks: maximum PWM counter at audio IRQ entry (360 ticks/us at configured 360 MHz); not an absolute ISA latency measurement.
- PWM overruns: PWM wrap pending again at the end of the audio ISR. Counters start at zero on app restart; compare before/after runs and listen for glitches.

The existing ISA PIO instruction sequence was deliberately not altered; no global wait-state insertion on unowned ISA reads. If FF persists after this revision, capture IOR, IOW, ADS, IOCHRDY and PSRAM-CS, investigate remaining Core 0 IRQ masking including WiFi/flash and early probe, and consider selective FDD-port IOCHRDY logic rather than modifying every bus cycle.

## Build and test

Local verified build: Arm GNU 14.2.1 (14.2.Rel1); Pico SDK 2.3.1 commit 079c6f39023649b154152db30f1d781e884879bc; Pico Extras tag sdk-2.3.1 commit 52fd7a786ce47c989afeaee67e0c6aebee56ed2d (also tagged sdk-2.3.0); CMake 4.5.2, Ninja 1.13.2, Python, actual SDK lwIP/CYW43 submodules. Set PICO_SDK_PATH, PICO_EXTRAS_PATH, PATH and PICOGUS_AP_PASSWORD to a private 8–63-character WPA2 password. Then run from the source directory:

    sh build-webdisk-360.sh

Build settings: pico2_w, PROJECT_TYPE=MULTIFW, PICOGUS_WEBDISK=ON, 360000 kHz, RP2350 overclock explicitly enabled, Release, PICO_NO_PICOTOOL=ON. Do not publish firmware containing private credentials. The public binary uses the intentionally public password PicoGUS-Public. See PUBLIC-RELEASE.md for the password-only modification and public checksum.

To run the tests, build libx86emu (local run used commit ce81129c57fdfbf690bebc210a8db97d926cc5e7), set SIM_DIR to the source directory with built libx86emu, and execute:

    sh tests/webdisk/stage22/run.sh

Tests use the package-root POSTFDD.IMG and PGDOLD.COM. Actual DOS program code is run by the real-mode emulator, with production disk.c and modeled storage/bus; the pthread test executes the same production state machine on two real host threads. Full results are in tests/webdisk/stage22/results. Results include full actual-SYS 2880-sector read/write/readback/export, injected FF/failure/corruption/missing-byte rejection, FAT12 root and file reads against POSTFDD, fast legacy direct probe, delayed/stale completion and ownership tests, PGUSINI2 MZ and POST tests, actual HTTP callbacks and JavaScript tests. The UF2 checks verify all 4337 blocks, binary payload, all seven start vectors, and retained POST SRAM region. GUS ISA/PWM handlers and disk ISR routines are in SRAM. These are host and structural checks, not hardware audio or ISA timings.

## Hardware acceptance (pending)

Follow START-HERE-EN.txt exactly. Test before and after READY; preserve Stage 2.1 and use a disposable image. Evidence to record: PGDOLD normal and paced (phase 00 / CRC 2125), adaptive PGDTEST FF count, DIR/TYPE and PATTERN.BIN, verified DOS file write/readback and downloaded image comparison, time to mount/export, GUSMIDIDEMO and concurrent web transfers, timing.txt before/after, POST early history and frozen status. Test DOS I/O with playback if a background-capable player is available. Never infer absence of glitches from successful host tests. Stage 2.2 is not a finished production release before these tests.
