# Stage 2.4 — GUSTC: ISA DMA terminal-count fix

**30 December 2026 | Experimental development snapshot | Pico 2 W / RP2350 / 360 MHz**

Stage 2.4 is the full multi-mode firmware, based on the earlier DMA timer fix, WLAN handoff and FIFO test builds. It retains GUS, Sound Blaster and the other original PicoGUS modes, passive POST monitoring, the browser-based virtual disk and DOS block driver. This is an independent hobby-project extension of upstream PicoGUS v4.2.0, not an official upstream release.

## What was wrong

The original DMA PIO path sampled ISA terminal count (TC) at one point in a DACK transaction. A board-dependent timing difference could cause it to miss a valid TC even when bytes were transferred correctly. This could leave the last buffered data uncommitted and the guest waiting for the DMA completion interrupt. The problem was isolated with a dedicated ISA/PSRAM diagnostic firmware, not by guessing at a clock or changing the DOS driver.

## Evidence

| Standalone diagnostic | Result |
| --- | --- |
| LiPPERT PC/104 (AMD Geode LX800) reference, v1 | 70/70 runs passed; final 64 KiB CRC32 5F9A803C; 66/66 TC events |
| Failing v1 trace | Block 5: 1024 bytes received, 1008 written, TC absent, output CRC mismatch |
| MSI MS-6154 v2, v2 TC-WINDOW | 64/64 blocks of 1024 bytes: received and written; zero data errors |
| Legacy TC sample, same v2 run | 39/64 detected |
| New DACK-window TC observer, same run | 64/64 detected; 25 rescued, zero legacy-only events |
| Final readback | 65,536 bytes; CRC32 5F9A803C, expected and actual identical; mismatch=0 |
| FIFO peak / full pauses | 16/512 bytes / 0 |
| Maximum request-to-ISR delay in v2 | 5 µs |

The 25 rescued events (39.1% of the 64 terminal counts in this run) are evidence of the missing-TC mechanism on this machine, not a population-wide failure rate. The standalone v2 test did not run audio or virtual floppy emulation.

## What changed in GUSTC

- A separate 14-instruction, input-only PIO2 program (sw/isa/tc_watch.pio) observes DACK and TC (GPIO19/20) at system clock across the DACK window. It is armed before each DMA request. Legacy PIO0 detection remains; TC is the logical OR of both observations.
- Only one DMA request is outstanding. The ISR caches the data word and pairs it with the observer response immediately when available; otherwise the core-1 foreground worker completes pairing without busy-waiting in the interrupt. The next request waits for the pair. A missing observer response after data for 100 µs stops DMA; cancellation resets both PIO transactions. PIO2 is claimed before CYW43 initialization.
- The previous 512-byte sample-payload FIFO protection is retained. The worker groups contiguous bytes into aligned PSRAM bursts up to 16 B; at TC it stops requesting data, drains the FIFO, waits for SPI completion, reads back the final PSRAM byte and then completes the IRQ fence. This last-byte check is not a full memory-integrity test.
- No changes to the SB DMA algorithm, DOS driver, POST, Webdisk addresses or 360 MHz target. GUS-to-host DMA remains unsupported.
- The /timing.txt page exposes paired bytes, legacy TC, window TC, rescued TC, legacy-only TC and observer errors. Counters reset on a firmware/mode restart. Completed FIFO-fence TC can briefly lag the observer counters.

## Validation and release scope

The full integrated GUSTC build passed the recorded ARM build, FIFO model (157,836 accepted bytes), DMA alarm/cancellation/wrap tests and TC-observer model (310 pulse phases, including no-TC/outside-DACK tests). The original 5,673-block, 2,904,576-byte RP2350 UF2 was structurally verified. The project owner confirmed that the original integrated Stage 2.4 firmware works on the MSI MS-6154 v2 motherboard with a VIA chipset, including successful operation of DOOM in Gravis UltraSound mode. This is a practical application-level hardware test, distinct from the standalone diagnostic evidence above. A final per-application timing log was not provided. The LiPPERT PC/104 (AMD Geode LX800) standalone diagnostic v1 results remain a separate reference; integrated Stage 2.4 has not yet been validated on that platform. These results are not a claim of full application regression coverage.

The public UF2 differs from the original tested UF2 **only by two replacements of the embedded access-point password, using the same intentionally public password as previous releases**. The private original remains unchanged and is not distributed. Public file size, UF2 record metadata and all other payload bytes were verified. The public variant has not been separately hardware-tested. The source archive is the original corresponding GUSTC source snapshot, unchanged; historical bundled notes that say a hardware test is pending describe the pre-test state and are superseded by this release note.

The project is still experimental. No broad VIA chipset or ISA compatibility claim is made. POST capture is dependent on early Pico startup; DOS exposes the virtual disk as a block device (no native floppy recognition or FORMAT). The original filename may be unavailable after a browser page reload/mode switch; the retained image can still be downloaded under a generic name. Parallel audio/WLAN/disk and extended multi-board regression testing remain advisable.

## Downloads and installation

- GUSTC-public.uf2: public 360 MHz firmware; copy to a real DOS drive as GUSTC.UF2 for PGFLASH GUSTC.UF2, or use BOOTSEL.
- GUSTC-source.zip: corresponding full source, DOS drivers/tools, tests, build documentation and license notices.
- START-HERE-EN.txt: quick start and diagnostics.
- SHA256SUMS.txt: verify downloads before flashing.

See the repository README and original source/license notices for attribution. Preserve an earlier working snapshot for fallback.
