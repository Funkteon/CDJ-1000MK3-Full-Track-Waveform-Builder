# Storage, backups and privacy

[Back to README](../README.md)

RC15.8 uses the current user's Windows cache, configuration and temporary directories. The paths below assume ordinary Windows settings; environment variables can be redirected. Paste a path into File Explorer or press Win + R. Directories are created when needed, so not every folder will exist on a new installation.

## Permanent local data

| Location | Contents | Maintenance |
| --- | --- | --- |
| `%LOCALAPPDATA%\CDJ1000MK3\WaveformCache` | Waveforms, BPM estimates and confidence scores | Safe to clear when closed; analysis will be rebuilt |
| `%APPDATA%\CDJ1000MK3\SD_Backups` | Verified original PDJ backups in `backup-*` folders | Retain until the new database is tested |
| `%APPDATA%\CDJ1000MK3\GainBackups` | Original complete MP3s before gain changes, in `gain-*` folders | Retain if original gain may need restoration |
| `%APPDATA%\CDJ1000MK3\ConversionBackups` | Original complete MP3s before CBR conversion, in `gain-*` folders | Retain if original VBR versions may be needed |
| `%APPDATA%\CDJ1000MK3\Tools\mp3packer-2.04\mp3packer64.exe` | Imported MP3packer executable | Delete when closed if desired; reimport next time |
| `%APPDATA%\CDJWaveformGenerator\last-error.txt` | Last qualifying diagnostic error, overwritten by later errors | Can be deleted; retain for troubleshooting |

If Windows does not return the normal configuration directory, the error-log fallback is `%TEMP%\CDJWaveformGenerator\last-error.txt`. Not every error is logged. There is no cumulative activity log.

## Cache details

Waveform records (`.wave`, 182 bytes) store 150 amplitudes plus integrity checksum. Tempo records (`.bpm`, 48 bytes) store tempo, confidence and integrity checksum. The hierarchy is namespaced by the DSP and local decoder fingerprint, then sharded by two-character hash prefix. The current BPM subdirectory is `rc15.3-tempo-v3`. Names are based on the complete MP3 SHA-256, not track names. Identical file contents can be reused after rename or move. Metadata, gain or conversion changes can cause a cache miss. A populated cache contains about 230 logical data bytes per unique MP3 plus filesystem overhead; actual allocated space is higher. Old versions remain until removed. Cache OFF does not erase them. No automatic eviction is implemented.

## Temporary storage

| Pattern | Purpose |
| --- | --- |
| `%TEMP%\cdjwave-*` | Temporary staged audio during analysis |
| `%TEMP%\cdj-gain-*` | Original and preview copies and extracted mp3rgain.exe |
| `%TEMP%\cdj-packer-*` | Input/output copies and private MP3packer executable |

Normally these are removed after use. Unexpected shutdown may leave them behind; delete abandoned directories only when no instance or helper process is running. Do not clear the whole Windows temporary directory indiscriminately. Atomic-style staging files are also created in cache folders, the chosen CSV directory and alongside the MP3 being replaced. If a write fails, preserve any relevant files until recovery is complete.

## SD writes and backup policy

SD MP3 mode writes `PIONEER\MPJ\MPJINDX0.PDJ` and `MPJ00001.PDJ`; existing standard databases may be updated in place and obsolete indexed SD entries removed after verified PC backups. Optical MP3 CD export uses `PIONEER\MPJ`, Audio CD uses `PIONEER\CDJ`; optical exports may create temporary `.NEW` and timestamped `.BAK` index files. The program does not automatically format the card or write raw sectors. File writes through Windows still change the filesystem. Artist/album editing, rename/move, gain and CBR conversion modify the selected MP3s or their paths. Tag editing does not make a separate permanent MP3 backup. CSV exports are saved wherever the user chooses, with suggested name `CDJ_BPM_YYYYMMDD_HHMMSS.csv`.

MP3 and PDJ backup storage is not automatically pruned. Full MP3 backups can use many gigabytes after repeated changes. The programme's backups are not substitutes for a complete independent music/card backup. Cue and history data cannot always be safely mapped to changed track addresses. The app attempts recovery from certain failures but cannot guarantee atomicity across files or recovery following removal, power loss or media failure.

## Recovering an original

Close the application, stop playback and make a separate copy of the current card before attempting recovery. To undo an MP3 gain or CBR change, identify the correct original in the corresponding PC backup folder. Copy that original back to the intended card location after checking filename, version and contents; keep both versions on the PC. Then rescan and explicitly export the collection again. This is a manual recovery procedure, not a built-in undo command.

For a failed PDJ export, retain the failed card state, error log and original PDJ backup. Do not indiscriminately delete PIONEER or restore individual database files from different backup sets. If restoring an entire coherent backup, the music layout and metadata must correspond to that database. Seek help if uncertain. A file-level restore does not restore raw FAT allocation history.

## Privacy

Normal application processing is local; no app account, telemetry, network analysis or cloud storage is required. No application-specific registry settings or dedicated persisted preferences are currently implemented. Windows may independently keep system logs, recent-file history and executable security records. CSVs, logs and PDJ snapshots can expose filenames, paths, usernames, track hashes or card identifiers. Review and redact them before sharing publicly.
