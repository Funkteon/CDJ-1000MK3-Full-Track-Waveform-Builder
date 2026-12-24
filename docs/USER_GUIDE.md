# User guide: v1.0.0

This guide applies to the first public standalone Windows x64 release. The application manages MP3 libraries and builds full-track waveform databases for the Pioneer CDJ-1000MK3.

## 1. Before starting

- Download the EXE from [Releases](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/releases) (or the [v1.0.0 release](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/releases/tag/v1.0.0)).
- On Windows 10 or 11 (64-bit), right-click the EXE and select **Run as administrator**. Approve the Windows UAC prompt. Windows Media Foundation is required; Windows N editions may require the Media Feature Pack.
- Keep independent backups of your PC music and the SD card. Use a card and reader known to work in your deck. A 1 GB SDSC card with MBR/FAT32 worked in development. Recognition by Windows does not establish CDJ compatibility.
- SD MP3 playback requires compatible Weamdreaver modified firmware installed separately on the deck. For normal optical playback, the original Pioneer firmware can use the corresponding waveform database. This application does not install firmware or format SD cards.

No extra executable is required for ordinary waveform generation, synchronisation, track moves, native gain editing or verification. The public EXE is unsigned; download it from the official project release and check its SHA-256 against the release notes if desired.

## 2. Scan and generate SD waveforms

1. Insert the SD card. Select it as both **Source** and **SD card destination**. Use **Refresh drives** if necessary.
2. Click **Scan SD Card** to read the native catalogue and display track names, artist/album tags, and any matching saved waveforms and BPM estimates. This metadata-only scan does not write PDJ files or verify all audio bytes. For a new card, use the sync workflow below or organise MP3s under the root MP3 folder.
3. Click **Generate waveforms & export** to analyse missing or changed tracks and prepare the Pioneer waveform databases. Cached results can be reused. The grey-to-amber progress display shows processing progress; the final waveform shows the calculated 100-column heights. Both progress bars and the session log give additional status information.
4. Review the result. If the stored waveforms are already up to date, the application may finish without writing anything. A no-change result does not replace a full SD verification.
5. After your final edit, safely eject, reconnect the card and click **Verify SD card...** in the main action row. If the application requires a saved sync/export record, follow the prompt and complete the necessary operation first. Verification reads the card through both Windows file access and an independent raw read path, and checks layout, hashes and Pioneer files against the saved evidence. It does not change SD files.
6. Safely eject again, then check playback, track browsing order and waveforms in the CDJ.

Keep the waveform/BPM cache enabled via **Settings** for normal use. A cached analysis is not proof of the card's present physical integrity. Verification time depends on card/reader throughput and library size; in development, two full reads of approximately 264 MiB took around 49 seconds on a 1 GB test card.

## 3. Synchronise a PC MP3 collection to SD

**Sync from PC...** prepares a collection directly from your PC master music folder, including its subfolders. This is the recommended workflow for organising a new library and keeping the PC originals available for future edits.

1. Select a compatible removable SD card as the destination. Back it up first.
2. Click **Sync from PC...** and choose your PC music folder. Choose the destination within the SD card's MP3 tree as appropriate. First-time setup creates the necessary MP3 and Pioneer folders.
3. Choose the sort field and direction (filename, artist, title, album, BPM or modified date). The selection controls the planned native browsing order, subject to the existing layout and sync plan; this is not an arbitrary drag-and-drop playlist editor.
4. Choose the sync mode. Merge keeps existing unrelated tracks in the selected scope; Mirror can remove or replace files in the selected destination to match the PC source. Review the plan and any recovery prompts carefully. Do not select Mirror unless the proposed changes are intended.
5. Prepare the sync, review the confirmation, then approve it only if the source, destination, order and planned operations are correct. Leave the card connected until the operation finishes.
6. Review the completion report and track list. Follow the verification and CDJ checks in section 2 after the last modification.

Keep the source folder and its originals available. The tool uses verified PC copies, recovery journals and saved associations to coordinate later edits. Do not delete these records or casually overwrite the PC masters. Leave experimental reuse options at their defaults unless deliberately testing them.

## 4. Organise existing tracks

Select tracks in the list and use their right-click menu. The available commands depend on the operation, selection, card state and matching PC originals.

- **Move to folder** or **Move to new folder**: move one or multiple selected tracks to an existing or newly created folder, with corresponding PC organisation when verified originals are available.
- **Rename file...**: rename an eligible individual file.
- Open the available PC or SD file location to inspect a track.

Review each destination and any prompts to locate or confirm PC originals. The application does not permit unsafe overwrites. A successful move refreshes the Pioneer databases and can reuse unchanged waveform data.

**Quick Move** is the normal automatic fast path for eligible moves backed by valid saved evidence. Look for **Quick Move: ready.** in the card status area. If evidence is missing, invalid or incompatible, the application may use more comprehensive checks or decline an unsafe operation. Quick Move is not full SD audio verification. Cue points and playback history may be reset when the library layout changes; follow the confirmation and keep backups.

After the last move, safely eject, reconnect and use **Verify SD card...** before CDJ use.

## 5. Native MP3 gain editing

For an eligible individual MP3 with a verified matching PC original, right-click and choose **Edit track gain...**. Adjust gain in the supported 1.5 dB steps and use **Preview** to inspect the waveform and clipping indication. Keep **Allow possible clipping** unchecked unless you explicitly intend to override the warning.

Select **Apply to PC and SD** only after reviewing the proposed gain and destination. The native editor adjusts eligible MP3 frame gain without a lossy audio re-encode; it records recovery information. **Undo last gain adjustment** and **Restore original gain** are available when the necessary matching evidence exists. Some encodings cannot be safely edited. Always keep independent originals and repeat the final SD verification and physical deck check.

The older mp3rgain workflow is retired; it is not required or supplied in v1.0.0.

## 6. Track information and preview

- The list displays artist and album tags, estimated BPM, CBR/VBR mode and waveform results as available. CBR is green and VBR red. A question mark on BPM indicates reduced confidence.
- Search filters the displayed tracks. Preview playback, waveform seeking and the stereo peak meter are available for supported tracks.
- Direct artist/album tag editing and lossless VBR-to-CBR repacking are **not available** in v1.0.0. CBR/VBR detection remains available. If external tag edits or conversion are needed, work on a backed-up PC copy and sync the desired file back to the SD card.
- BPM is an estimate for display and sorting, not a value written into the CDJ's playback tempo metadata. Waveform heights are not a clipping or loudness measurement.

## 7. Audio CDs, MP3 CDs and disc images

Select the optical drive or **Browse image...** for a supported ISO or BIN/CUE image. Select the backed-up SD card as the destination and generate/export waveforms. The waveform database must correspond to the disc the CDJ actually plays; a different pressing, layout or disc image may not match. SD MP3-specific file management is not available for optical sources.

## 8. Settings, storage and diagnostics

- **Settings** contains cache, worker controls, CSV export and advanced/experimental analysis tools. Auto worker selection is recommended unless testing.
- **Export track CSV...** exports the available analysis information; it is not a backup of the audio or a playlist controlling the deck.
- **Storage** opens Storage & Maintenance. Clear saved waveform/BPM results only if you intend to recompute them; preserve recovery and sync records.
- The session log records operation messages and detailed timings. Use **Expand** to read it in a larger window and **Copy** to copy the full report. It is saved across application restarts for this version. **Clear** starts a fresh log; copy any information you need first.
- Experimental FFmpeg testing is not needed for ordinary use and requires a separately supplied executable. The standard decoder remains Windows Media Foundation.
- Debug Test Run is a developer diagnostic, not a normal library operation. Use only a dedicated empty, deck-compatible test card and review its prompts. It cannot automate physical ejection, application restart or playback on the real CDJ.

See [storage and backups](STORAGE.md), [troubleshooting](TROUBLESHOOTING.md) and [technical notes](TECHNICAL.md).
