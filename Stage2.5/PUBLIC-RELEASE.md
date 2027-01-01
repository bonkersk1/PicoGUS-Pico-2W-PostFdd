# Stage 2.5 — TCACTIVE: qualified ISA DMA terminal count

**1 January 2027 · Experimental development snapshot · Pico 2 W / RP2350 (ARM) / 360 MHz**

Stage 2.5 freezes the integrated TCACTIVE firmware that passed GUS playback tests on two very different ISA hosts. It retains the multi-mode PicoGUS firmware, passive POST monitoring, WLAN Webdisk and DOS block-driver support from the previous stages. The two diagnostic text endpoints remain available. This is an independent hobby-project extension of Ian Scott (polpo)'s PicoGUS v4.2.0, not an official upstream release.

## Why Stage 2.4 needed a further fix

ISA DMA terminal count (TC) identifies the last byte of a DMA transfer, not merely the arrival of another byte. The GUS sample-loading path must finish its PSRAM writes before reporting completion to the host. A missed TC can leave the final buffered data uncommitted and the guest waiting for completion; a falsely accepted TC can close a transfer early. Those are two separate failures of timing, even if the symptoms both sound like a broken audio buffer.

- **MSI MS-6154 v2 (Pentium III 700, VIA chipset):** the legacy PIO sample at IOW assertion missed real TC events because the signal timing differed. The standalone ISA/PSRAM diagnostic isolated the failure: 1,024 bytes received, only 1,008 committed, no observed TC and a CRC mismatch. The diagnostic TC-window build recovered 25 of 64 valid endings missed by the legacy sampler and passed the full 64 KiB CRC readback. Integrated Stage 2.4 (GUSTC) then made GUS DOOM work on this host.
- **LiPPERT PC/104 Cool Lite Runner 2 (AMD Geode LX800):** GUSTC's unqualified OR of legacy TC and every TC observation within DACK accepted extra indications that were not valid transfer endings. GUS sound stuttered and bubbled. Reverting to FIFOTEST without the active TC-window correction restored clean sound; the passive TCMON build confirmed that additional raw indications occur even during otherwise correct playback. The FIFO did not overflow. Optimizing the observer/measurement overhead alone did not eliminate this regression.

The lesson: a wide observation window is needed, but a raw event inside that window is not necessarily a valid terminal count. Neither a fixed delay for one chipset nor unconditional widening of the legacy sampler is sufficient.

## How we isolated the two cases

1. **Standalone ISA diagnostics:** deterministic local PSRAM patterns at multiple addresses, ISA I/O and DMA transfers, 1 KiB blocks, file-backed transfers, CRC/readback checks and bus timing capture. The MSI failure was linked to missing TC rather than simply a slow IDE drive or insufficient FIFO capacity.
2. **FIFOTEST / TCMON:** return to the known good GUS playback path; observe legacy and window TC in parallel without changing the actual completion decision. The LiPPERT recorded extra raw windows without audio corruption when they were ignored.
3. **TCPHASE:** a separate passive phase capture at 50 ns raster examined DACK, IOW and TC. In the recorded LiPPERT trace, all 96 captured genuine legacy endings showed TC throughout sampled IOW. None of the 90 extra raw observations showed TC during IOW; 24 showed a single high sample at 800 ns (IOW at 950 ns). The other 66 were not resolved in the sampled traces (45 complete windows, 21 truncated). These are sampled digital observations, not analog measurements of exact pulse width or electrical origin. See [phase capture](test-results/lippert-tcphase.txt).
4. **TCQUAL:** keep the original completion logic while qualifying the supplementary window. The LiPPERT DOOM run recorded 13.59 million paired bytes, 23,946 legacy endings qualified and 56,429 raw additional events rejected, with zero additional qualified events. See [passive qualifier log](test-results/lippert-tcqual-doom.txt).
5. **TCACTIVE:** enable only the qualified supplementary events, retain the legacy path, and verify actual completion and application sound on both hosts. MIDIDEMO and DOOM were then tested on each; the same firmware played cleanly according to the hardware tester.

## The firmware correction

- The input-only 15-instruction PIO TC qualifier (sw/isa/tc_qual.pio) samples DACK and TC together while DACK is asserted. At the 360 MHz target, five consecutive TC-high observations spaced 25 ns apart span 100 ns from first to fifth sample. A low observation resets the qualification. This is a sampled criterion, not a guarantee of an analog 100 ns pulse-width threshold.
- **Accept the legacy TC OR a valid qualified TC paired to the same reserved DMA byte.** Never reject the legacy observation. An unqualified extra event is recorded but cannot terminate DMA.
- One outstanding request and one held data word prevent a late observer result from being assigned to a subsequent byte. If the result is not ready in the DMA ISR, the existing foreground FIFO service completes pairing without spinning in the ISR or issuing another request. A 100 µs guard permits a legacy-only fallback once DACK is inactive; a stuck active DACK aborts without inventing TC. Cancellation/epoch checks reject stale observations.
- Preserve the 512-entry SRAM DMA payload FIFO and contiguous PSRAM write bursts (up to 16 bytes). Mark the terminal byte, stop further requests, drain the FIFO, wait for the SPI write and read back the final PSRAM byte before reporting TC/IRQ. The tail readback is a final-byte check, not a complete sample CRC.
- The diagnostic counters distinguish raw observations, qualification, active rescue decisions and rescued TCs that actually completed the FIFO fence. Neither dropped diagnostic records nor deferred pairing implies lost DMA data. The diagnostic traces are deliberately bounded; counters continue to accumulate without unbounded logging.
- No new hardware profile switch is required. Other modes, DOS driver, Webdisk and POST logic are not changed by this TC correction. The firmware remains a 360 MHz overclocked RP2350 build.

## ISA host chipset reference

| Host chipset / core logic | ISA/legacy DMA controller | Reference test host |
| --- | --- | --- |
| AMD Geode LX (integrated northbridge) | AMD Geode CS5536 I/O companion | LiPPERT PC/104, Geode LX800 |
| VIA Apollo Pro133 | VIA VT82C596B southbridge (PCI-to-ISA bridge); VT82C693A northbridge | MSI MS-6154 v2, Pentium III 700 |

The ISA DMA terminal-count results refer to these particular host configurations. The chipset identifications are based on the board documentation ([LiPPERT technical manual](https://www.manualzz.com/doc/37187184/lippert-cool-literunner-2-pc-104-cpu-board-technical-manual), [MSI VA693A manual](https://device.report/m/162fd601f164c4a607d0c8dd834732a06990018c155c1d7b668e424caa2064cd)); individual silicon revisions were not independently recorded. Other boards using these chipsets may have different ISA bus timing and BIOS configurations. The results are not a chipset-wide compatibility guarantee.

## Real-hardware validation

These are cumulative snapshots of the original tested firmware, not benchmark durations or additive totals. MIDIDEMO runs are comparable; DOOM captures are different lengths.

| Metric | LiPPERT MIDIDEMO | MSI MIDIDEMO | LiPPERT DOOM | MSI DOOM |
| --- | ---: | ---: | ---: | ---: |
| Observed/paired DMA bytes | 727,030 | 727,030 | 5,143,544 | 3,315,142 |
| Completed transfer ends (TC) | 724 | 724 | 7,700 | 4,129 |
| Legacy TC | 724 | 385 | 7,700 | 2,349 |
| Qualified additional TC, actually completed | 0 | 339 | 0 | 1,780 |
| Raw additional TC rejected | 3,572 | 0 | 23,464 | 0 |
| Maximum deferred-byte hold (µs) | 7 | 7 | 30 | 26 |
| Observer errors / timeout fallback / stuck DACK aborts | 0 | 0 | 0 | 0 |
| Listening result | Clean | Clean | Clean | Clean |

The two MIDIDEMO runs have the same total length and completion count. For the first **256 transfers**, comparison by transfer ID found identical ending byte index, cumulative byte position and PSRAM address on both hosts (256/256); **123 of those correct transfer endings on the MSI were recovered by the qualified supplemental path**. In the complete MSI MIDIDEMO capture 339/724 ends (46.8%) were rescued; in the DOOM snapshot 1,780/4,129 (43.1%). On the LiPPERT, none of the extra raw events was allowed to close a transfer. This is the strongest evidence that the fix recovers genuine endings on one host without prematurely ending transfers on the other.

The [raw diagnostic logs](test-results/) accompany this release. The LiPPERT MIDIDEMO timing snapshot is earlier (256,832 bytes, 256 TC, 1,355 rejected raw observations) than the final paired-byte trace above; its FIFO peak was 4 and overruns 1. MSI MIDIDEMO FIFO peak 5, PWM overruns 8; the two DOOM timing snapshots show FIFO peaks 5, PWM overruns 21/9, max timer lateness 3/3 µs. No alarm failures, FIFO overflows or tail readback mismatches were reported in the supplied timing snapshots. Live counters can differ by a few bytes when the web request is served during a transfer. Occasional nonzero PWM overrun counters remain; no unusual audible dropouts were reported by the tester. The snapshots do not establish hard real-time guarantees or zero underruns under every load.

## Web diagnostics (retained in Stage 2.5)

Connect to the Pico's **PicoGUS-Disk** access point (public WPA2 password: **PicoGUS-Public**) and open:

- [http://192.168.4.1/timing.txt](http://192.168.4.1/timing.txt) — cumulative timing/status counters: PSRAM bursts and interrupt masking, PWM overruns, DMA and FIFO activity, TC qualification, rescues, hold time and guard/error counts.
- [http://192.168.4.1/tcactive.txt](http://192.168.4.1/tcactive.txt) — detailed TC evidence: raw differences, actual legacy transfer endings and active rescue-decision records (bounded traces with overflow-of-log counters). The older /tcmon.txt and /tcqual.txt URLs are compatibility aliases of this endpoint.

Record both TXT files before restarting, along with board/chipset, GUS mode, IRQ, DMA, base port, application and listening result. In an idle or completed snapshot, investigate unexpected missing/invalid observations, guard fallbacks, stuck DACK aborts, FIFO overflow, tail mismatch, or a rescue decision not matched by a completed rescue. Raw extra TC and deferred-byte counts by themselves are not errors. The test-specific traces are accessible over the local AP; no external Internet connection is needed.

## Release files and scope

- **TCACTIVE-public.uf2:** 2,914,816 bytes, 5,693 UF2 blocks; flash with BOOTSEL or the existing PGFLASH DOS utility (copy to a real DOS drive as TCACTIVE.UF2).
- **TCACTIVE-source.zip:** byte-identical frozen source archive from the tested original, including firmware, DOS tools, build and software-test material and upstream license notices. Its internal Stage 2.4 candidate naming and pre-hardware-test notes are historical; this release note is authoritative for the Stage 2.5 test result. The ARM build and recorded PIO, pairing, DMA/FIFO and UF2 structural tests passed before hardware tests.
- **START-HERE-EN.txt**, **SHA256SUMS.txt**, **test-results/**: instructions, checksums and measured evidence.

As for earlier public snapshots, the *public* UF2 differs from the original hardware-tested binary only in two equal-length embedded AP password fields (26 changed bytes). The same public credential is used as previous releases. UF2 metadata and all other bytes were verified unchanged. No firmware code was rebuilt or changed after the successful tests; the public AP variant has not been separately flashed. The private original remains unchanged and is not distributed. The source archive was checked for the private AP credential; none was found.

Only GUS MIDIDEMO/DOOM were newly validated on both machines with this final integrated candidate. This is not a full Sound Blaster/other-mode, POST, concurrent Webdisk/audio, operating-system or ISA chipset compatibility regression test. The virtual drive is a DOS block device, not a BIOS floppy controller; native floppy recognition and FORMAT remain unsupported. Earlier Webdisk filename/UI limitations and startup-dependent POST capture still apply. The 360 MHz target is an overclock; keep an earlier working snapshot. See the repository README and original licenses for attribution.
