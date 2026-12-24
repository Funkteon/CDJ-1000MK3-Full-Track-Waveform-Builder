# User guide | v1.0 RC15.8

[Back to README](../README.md)

## 1. Before starting

Use a spare SD card or create a complete backup of the card, including music, PIONEER and existing cue/history data. Keep your master music collection separately. You need free space on the PC for temporary analysis files and original MP3 backups, and sufficient space on the card for modified files. Do not remove the card or edit it with another program during an operation.

Windows 10/11 x64 and Media Foundation are required. On Windows N, install the official Media Feature Pack if decoding is unavailable. No FFmpeg, Rust or Go runtime is required to run the executable. The program is currently unsigned; verify the release hash and origin before running it. Do not disable security controls to launch it or its helper utilities. For the public v1.0.0 release, administrator access is required. After verifying that you trust the official executable, right-click it in File Explorer, select **Run as administrator**, and approve the Windows UAC prompt before accessing the SD card.

## 2. SD MP3 preparation

SD MP3 playback requires compatible modified firmware (v2.64 was used during development). Consult [Weamdreaver's releases](https://github.com/GitHibSimplethings/WeamDreaver/releases) for firmware instructions. This app does not flash the deck. Use a single MBR/FAT32 partition as the recommended starting configuration. Do not assume that every SD card, capacity or cluster size is supported. Back up before any repartitioning or formatting; these operations erase data. No formatting is performed by this application.

Place MP3 files inside `MP3` in the root of the card. Example:

```text
H:\
  MP3\
    Track 01.mp3
    House\
      Track 02.mp3
    Techno\
      Track 03.mp3
  PIONEER\             (created or updated on export)
    MPJ\
      MPJINDX0.PDJ
      MPJ00001.PDJ
```

The scanner enforces up to 999 MP3s, 99 subfolders across the entire MP3 tree (including empty folders), and eight nesting levels below MP3. These are application limits, not guarantees of physical firmware support at the maximum. Native numbering beyond 511 tracks is not fully hardware validated. Prefer a simple folder structure and test a small collection first. Playback order follows native FAT directory enumeration; filenames and the filtered GUI are not authoritative sorting mechanisms.

## 3. Scan and export

1. Insert the card, launch the program and refresh the drive list if needed. Select the card as source. If the reader is presented as a fixed drive, enter the correct drive manually. Never select the system drive.
2. Click **Scan SD Card**. This checks MBR/GPT/RAW or unknown partition style, FAT12/16/32 or another reported filesystem, and cluster size where available. Investigate warnings rather than ignoring them. GPT and non-FAT filesystems may be incompatible with the firmware. Unknown results do not mean MBR.
3. Review the track list and analysis. Keep Cache ON for normal scans; Cache OFF bypasses both reads and writes to the analysis cache. All MP3 bytes must still be read to verify cache keys. Choose Auto for worker count unless testing another setting.
4. Select the same SD drive as destination. Click **Generate waveforms & export** and confirm the destination. The export rechecks the collection and maintains one active SD database. Unchanged exports can avoid writing PDJ files.
5. Wait for successful completion. Safely eject and test multiple tracks and folders on the CDJ. Do not delete or rename PIONEER to force a successful export. Use a dedicated SD MP3 card to avoid conflicts with MP3 CD databases in the same directory.

## 4. Audio CD and MP3 CD

Select the optical drive or use **Browse image...** for a supported MP3 CD ISO or CD Audio BIN/CUE. Select the SD card destination and click **Generate waveforms & export**. Optical export maintains multiple disc entries; an existing duplicate may be refused. Audio CD input requires 2–99 tracks; single-track disc identity is not supported. The CDJ uses the corresponding disc identifier to locate the waveform, so keep the physical disc that matches the analysed image. Optical recognition and image variations are not exhaustively hardware tested. Cache reuse is for native SD MP3 scans, not all optical modes. SD track editing tools are not available for optical media.

## 5. Understanding the track list

- **BPM:** estimate rounded to one decimal place. `?` after a value means lower confidence. The question mark beside the heading explains the distinction between offline estimates and the deck's live BPM reading.
- **Mode:** CBR in green, VBR (including ABR) in red, `?` if unknown. Blank for CD Audio. The detector uses audio frame information rather than just tags.
- **Waveform:** the Pioneer-style amplitude overview, with up to seven visible dot heights per column. A low-looking waveform can accompany high sample peaks or loud instrumentation. It does not measure overall perceived loudness.
- **Preview playback:** hover over an available track to reveal its play control; click the waveform to seek. The L/R peak meter helps assess playback levels.
- **Search:** filters filename/path, artist and album without changing export order or excluding non-matching tracks from export. Clear to restore the folder view.

Artist and album fields can be edited on supported SD MP3s when analysis is idle and no rescan is pending. Tag edits modify the original file and can invalidate its hash. There is no permanent full-MP3 backup for these tag edits; keep your own. Rescan after editing to refresh results and export.

## 6. Manual MP3 gain adjustment

Scan a backed-up card, hover over a completed waveform and click its gear icon, or right-click the track and choose **Edit track gain...**.

1. Select a manual gain change (nominal steps of 1.5 dB; exact MPEG gain step is approximately 1.505 dB).
2. Click **Preview**. The embedded mp3rgain helper adjusts a temporary copy without re-encoding. The application checks the permitted frame changes, decodes the adjusted copy and generates the predicted CDJ waveform and sample peaks. The original remains untouched during preview.
3. Review both waveforms and peak levels. Avoid clipping; do not attempt to force all tracks to seven dots. The sample-peak check is conservative, uses decoded PCM16, and is not a true-peak or perceived-loudness measurement. It cannot undo clipping already present in the source. An invalid/out-of-range gain is refused even if clipping is allowed.
4. Choose **Apply & Rescan** for one edit, or **Apply & Rescan Later** for several edits. Both modify the original MP3 and create a verified PC-side original backup. Gain changes can alter file hashes, size or timestamps. Cache ON can preserve the preview's analysis under the new hash; unchanged files may be cache hits.
5. If deferring, finish the remaining edits and click **Rescan SD Card**. Export is blocked until successful reanalysis. The pending state is session-local; after restarting, scan and export normally.
6. Explicitly click **Generate waveforms & export** to update PDJs. A rescan alone does not update them. Keep the card connected until the operation succeeds.

No separate mp3rgain.exe download is needed. Automatic ReplayGain target recommendations and built-in undo are not available. To recover an original, see [Storage and backups](STORAGE.md).

## 7. Rename and move tracks

With a completed, idle SD scan, right-click an MP3 row (including waveform) and select **Rename file...**, **Move to folder**, **Move to new folder...**, or **Open file location**. Confirm the new location. File moves are confined to the scanned MP3 tree, the extension is preserved, and overwriting an existing file is refused. Case-only renames are not supported. A new folder is an immediate child of MP3. Rename/move is unavailable while a deferred rescan is pending. A successful change triggers cache-aware reanalysis; explicitly export again to refresh PDJs. Drag-and-drop and multiple-track operations are not available in RC15.8. Cue/history retention is not guaranteed after moves.

## 8. Lossless VBR to CBR repacking (experimental)

This feature aims to improve compatibility with legacy playback hardware without re-encoding. It cannot recover information lost in the original MP3. A 320 kbps CBR output may be much larger than the VBR input.

- Download the original **MP3Packer 2.04** ZIP (`mp3packer_v2.04.zip`) from the second download on [this page](https://www.free-codecs.com/winmp3packer_download.htm). Do not download the graphical WinMP3Packer package. The app only accepts the pinned x64 2.04-268 build, which requires SSE4.1. Verify the archive's origin; the local hash pin is not a publisher signature.
- Right-click a completed red VBR SD track and choose **Convert VBR to CBR (lossless)...**. Select the ZIP on first use. The app manages a local copy and rechecks its hash on subsequent uses. No MP3packer binary is bundled in the release.
- The confirmation uses Yes for convert and rescan now, No for convert and rescan later, Cancel for no changes. Only compatible MPEG-1 Layer III files can be converted. The tool operates on temporary copies, targets 320 kbps and does not re-encode.
- The app refuses replacement unless frame count, sample rate, channels, external ID3/APEv2 tags and decoded PCM16 hashes and lengths match, and the output is valid 320 kbps CBR. Decoder/gapless interpretation differences may reject a valid repack. A verified backup is required. No lossy fallback is performed.
- Complete the rescan and explicitly export PDJs. Test playback, seeking and immediate waveforms on the actual CDJ. Windows end-to-end repacking remains unverified as of RC15.8.

## 9. CSV analysis export

After analysis, select **Export CSV...** and choose a PC location. All tracks are included in native order, regardless of search or collapsed folders. The file is UTF-8 CSV with BOM, containing filename, relative folder path (`.` for root), artist, album, duration in seconds, BPM (two decimal places), internal confidence score as a percentage, and SHA-256. Missing estimates/durations may be blank. Confidence is not a probability of accuracy; VBR durations may be approximate. Keep the source connected for duration retrieval. The CSV reflects the completed scan, so rescan after changes. Treat filenames and tags as plain text when importing untrusted metadata into a spreadsheet.

See [Storage and backups](STORAGE.md) for the PC locations and [Troubleshooting](TROUBLESHOOTING.md) for errors.
