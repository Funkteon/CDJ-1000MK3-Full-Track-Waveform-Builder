# Technical notes: v1.0.0

## Architecture and waveform fidelity

The public release is a native Go/Win32 Windows x64 application with Windows Media Foundation as its standard decoder. The original application source is not published. The downloadable EXE does not require Go, MP3packer or mp3rgain to run.

The analysis uses a firmware-derived DSP implementation that targets the CDJ-1000MK3's fine 100-column and coarse 50-column waveform representation. The fine display grid has seven dot heights. The Pioneer databases associate generated waveform records with the disc or SD MP3 catalogue and its corresponding identifier. The actual deck must recognise that catalogue/identity for the records to be usable.

The display approximates the firmware signal-processing results; exact agreement on every possible file or firmware revision is not guaranteed. The UI's progressive colouring reports processing progress and does not modify the calculated waveform heights.

BPM uses an independent offline estimate, with confidence information and ambiguity handling; it is not written as a CDJ playback BPM value. The waveform and BPM caches are content-addressed and separate from card integrity evidence.

## SD catalogue, synchronisation and verification

The active SD library management path uses conventional Windows filesystem operations, not the earlier experimental raw FAT sector reordering/re-bake workflow. The application checks removable-media identity and layout, builds a native FAT catalogue, plans the selected order and updates the associated Pioneer files. The application can read FAT12/16/32 layouts, but successful filesystem checks do not establish physical deck compatibility. The 1 GB MBR/FAT32 SDSC development card was physically tested successfully.

The tool distinguishes:

- Metadata-only scan: catalogue, tags, layout checks and matching saved analysis display; no PDJ writes or complete audio integrity check.
- Generate/export: analyse and reuse waveform/BPM results, plan the Pioneer files, then perform the checks required for the operation. A no-change result can avoid card writes and a second complete audio pass. Do not treat it as explicit full verification.
- PC-to-SD sync and edits: verify affected PC originals and destinations, use recovery/evidence records and check the resulting layout and Pioneer files before completing a transaction.
- Quick Move: eligible verified moves may reuse established SD audio hashes rather than reread all audio. Evidence is tied to the card and layout, and is checked again; invalid evidence triggers a more comprehensive path or a refusal. It is not interchangeable with the final explicit verification.
- Verify SD card: read-only checks of the recorded collection using Windows named files and independent raw reads, full audio SHA-256 checks, native order, allocation, mirrored FATs and Pioneer files. Verification after safe ejection and reconnection is recommended following the last edit.

The two full audio read paths provide independent evidence and are intentionally retained for full verification. On the development reader around 264 MiB per pass took roughly 24 to 25 seconds, so a final verification around 49 seconds was expected. Actual performance varies by card, reader, PC and operating-system caching; this is not a speed guarantee.

Changes to folder/file associations can reset playback history and cue data. Keep independent backups and do not bypass recovery prompts. A successful verification cannot establish the deck's firmware compatibility or predict future media failure.

## Decoder experiments

An optional experimental FFmpeg workflow can be used to compare candidate results with reference waveforms. Supply your own FFmpeg executable if using this testing option. The ordinary workflow uses Windows Media Foundation by default; matching results for particular test collections are not proof of identical outputs for every encoding. No separate decoder download is required for normal use.

The active native gain editor supports eligible single-track adjustments using MP3 frame gain fields with verified PC/SD copies, preview, clipping checks and recovery records. It does not use the retired mp3rgain executable. VBR-to-CBR repacking and direct artist/album tag editing from earlier private builds are disabled. CBR/VBR detection and artist/album display are still available.

## Release validation

v1.0.0 is based on private RC16.2.58. The final packaging was cross-compiled, the icon resource checked, and 246 automated regression tests passed with one optional test skipped. Earlier RC16.2 builds were repeatedly checked on the physical CDJ. The final public packaging was not separately run on a physical deck.

The release notes include the SHA-256 checksum of the public executable. See [third-party notices](../THIRD_PARTY_NOTICES.md) for dependency credits and licence information, and the [changelog](../CHANGELOG.md) for historical development milestones.
