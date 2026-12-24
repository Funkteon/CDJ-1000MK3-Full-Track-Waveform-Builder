# Troubleshooting and frequently asked questions

[Back to README](../README.md)

| Symptom | What to check |
| --- | --- |
| SD card absent from drive list | Refresh drives, check the reader and Windows drive letter; manually select the correct card if needed. Never select the system drive. |
| Access denied | v1.0.0 must be run as administrator. Close the application, right-click the trusted official EXE, choose **Run as administrator**, and approve the Windows UAC prompt. |
| GPT or unsupported filesystem warning | Back up the entire card. Check the partition style and filesystem. MBR/FAT32 is recommended for SD MP3 playback; do not format until the backup is verified. |
| CDJ displays MOUNT FAILED or an incomplete file count | Record firmware version, exact error, card layout and sequence. Preserve the failed state. Try a normal power cycle after safe removal/reinsertion if appropriate; consult the firmware project. Do not delete PIONEER or assume a PDJ fault. |
| Waveform absent on CDJ | Confirm the correct firmware, source/destination, successful export and matching disc/card identity. Rescan after changes and explicitly generate/export. Test a few tracks on a backed-up card. |
| Existing index/database refused | Keep the original files; do not force deletion. Unrecognised, inconsistent or corrupt PDJs and optical entries mixed with SD MP3 entries can block safe updates. |
| Scan takes a long time | Keep Cache ON, use Auto workers, a reliable reader and a reasonable collection size. Even cache hits require reading and hashing each MP3. |
| Gain preview rejected | Check the error, free space and file integrity. Requested gain can exceed the valid MPEG gain range or risk clipping. Use a smaller adjustment. |
| MP3packer ZIP rejected | Select the original pinned 2.04 x64 archive, not the GUI package. Do not bypass checksum verification. |
| Lossless conversion rejected | Only eligible MPEG-1 Layer III VBR is supported. Audio, frame or metadata verification can reject even a technically valid repack. The original should remain unchanged. No lossy fallback. |
| BPM seems wrong | Compare with listening, the physical deck and reliable reference data. `?` indicates lower confidence. Dynamic/slow tempos and subdivisions can confuse estimators. |
| Cannot export after edits | Complete a full successful rescan, then click Generate waveforms & export. CSV and PDJ export are blocked while a deferred rescan is pending. |
| Windows N cannot decode | Check the official Windows Media Feature Pack and Media Foundation availability. |

### Does it change my firmware?

No. It prepares music and writes compatible waveform files. Install firmware separately using the firmware author's instructions. Original firmware can read optical-disc waveform data from SD but cannot play SD MP3s.

### Does the BPM value get written to the CDJ?

No. The deck independently measures BPM in real time and can temporarily blank its reading. The app's offline estimate is for preparation and CSV reporting only.

### Can I make every waveform seven dots high?

Do not use waveform height as a loudness target. Kick content and other instrumentation can affect displayed heights and actual peak levels differently. Gain changes can cause clipping; the PCM sample-peak check is not a true-peak guarantee.

### Why do I need a separate MP3packer ZIP?

RC15.8 imports it locally because matching corresponding source for the distributed GPL binary has not been verified. The bundled mp3rgain utility has a separate MIT licence. Once imported, MP3packer is managed by the application; no sidecar executable is required.

### Reporting a problem

Use the repository Issues tab, providing application and firmware versions, Windows version, source type, SD capacity, MBR/GPT, filesystem, cluster size, approximate track/folder counts, Cache ON/OFF, exact steps and observed versus expected behaviour. Include the last error from `%APPDATA%\CDJWaveformGenerator\last-error.txt` if available. Redact personal paths and identifiers. Do not publicly upload commercial MP3s, proprietary firmware, full SD snapshots or unreviewed diagnostic archives. See [Contributing](../CONTRIBUTING.md).
