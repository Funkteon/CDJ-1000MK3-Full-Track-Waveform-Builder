# Troubleshooting: v1.0.0

## The application cannot access the card

Right-click the trusted executable, choose **Run as administrator**, and approve the UAC prompt. Check that Windows recognises the reader and card and that you have selected the intended removable destination. Use **Refresh drives** after reconnecting. Do not select a system drive or force access to a device that is not recognised.

On Windows N editions, Windows Media Foundation may require the Media Feature Pack. The normal workflow does not require installing MP3packer, mp3rgain or FFmpeg.

## The CDJ reports UNFORMATTED or does not recognise the card

Windows recognition alone is insufficient. Use a card that is already known to work on your CDJ; a 1 GB SDSC MBR/FAT32 card was validated during development. Newer or larger cards, partitions and allocation sizes may not be compatible with the deck or its firmware.

Back up the card first. If a freshly prepared spare card containing MP3s fails in the CDJ even without running this application, investigate the card, formatting, reader and firmware rather than assuming the waveform export caused the error. SD MP3 playback requires compatible modified Weamdreaver firmware. This program does not install firmware or format media.

Stop if the application reports an integrity failure or pending recovery operation. Do not format or run repair utilities over a card containing the only copy of any music or recovery evidence.

## Waveform or track order is wrong

Check that the selected source is the intended card or original disc. For SD MP3s, review the native track order and subfolders and use the PC sync or move workflow when changing the collection. Generate/export if the library has changed or its Pioneer files are missing. Follow confirmation prompts about cue and history resets.

For optical playback, the disc must match the identifier and layout used when creating the waveform data. A different disc may not recognise the exported records.

After the final edit, safely eject, reconnect and select **Verify SD card...**. Safely eject again and test waveforms, browsing order and audio playback on the actual CDJ.

## Scanning is fast but verification is slow

**Scan SD Card** generally reads catalogue information and reuses matching saved results. It is not a whole-card audio check. **Generate waveforms & export** may reuse cached analyses and avoid writes if nothing changed. **Verify SD card** deliberately checks every recorded MP3 using both named file access and independent raw reads. Its elapsed time depends largely on media throughput. A roughly 49-second result for the 18-track, approximately 264 MiB development library was normal on the tested reader.

To test fresh waveform decoding, clear saved waveform and BPM results via **Storage**. This does not guarantee a cold OS or hardware cache. Check the detailed operation timings in the session log.

## Quick Move is not ready or a PC original cannot be found

Read the status and reason in the application. Quick Move needs valid saved recovery/verification evidence and matching card layout. A more comprehensive check may be used automatically, or the operation may be refused. Select the correct matching PC original if prompted; do not bypass a hash mismatch or substitute an unrelated file.

Keep verified PC originals and sync receipts. Follow any recovery instructions and do not disconnect during a write or delete interrupted transaction records.

## Gain, metadata or bitrate tools

Native gain editing is available for eligible individual tracks with verified PC/SD copies. Respect clipping warnings and any refusal to edit unsupported files. Undo and restore require valid saved evidence.

The earlier direct artist/album tag editor, MP3packer VBR-to-CBR repacking and legacy mp3rgain workflow are disabled in v1.0.0. The list still displays artist/album tags and detects CBR/VBR. If tag changes or conversion are needed, use an appropriate external tool on a backed-up PC copy and sync that copy afterwards.

BPM estimates can be uncertain, especially with ambiguous tempos. The deck calculates its own playback BPM; the PC estimate is not written into the deck's tempo metadata.

## Reporting a problem

1. Record v1.0.0, Windows version, reader type, card capacity, filesystem, cluster size, deck firmware and the exact action.
2. Use **Expand** and **Copy** on the session log to capture the full report and timings. Do this before clearing the log or performing further tests.
3. If an error report exists, inspect %APPDATA%\CDJ1000MK3\Logs\last-error.txt or use the error-report controls in **Storage**. A temporary-directory fallback may be used.
4. Describe whether the issue reproduces after a safe reconnect, whether the card verifies, and whether it occurs on the actual CDJ. Include the exact error message and a screenshot if useful.
5. Open a [GitHub issue](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/issues). Redact private paths, personal details and track names where appropriate. Do not upload music, PC originals or confidential backup data.

Do not repeatedly retry a failed destructive operation without preserving the recovery evidence. See [storage and backups](STORAGE.md).
