# Storage, cache, backups and recovery: v1.0.0

Select **Storage** in the main window to open Storage & Maintenance. Its pages show actual local storage usage, offer folder access and provide selected maintenance actions. No separate installer is needed.

## Current local storage

| Location | Purpose |
| --- | --- |
| %LOCALAPPDATA%\CDJ1000MK3\WaveformCache | Reusable waveform and BPM results |
| %APPDATA%\CDJ1000MK3\SD_Backups | Earlier Pioneer waveform database backups |
| %APPDATA%\CDJ1000MK3\Sync_Backups | Card-specific sync/edit receipts, verified PC associations, recovery evidence and native gain journals |
| %APPDATA%\CDJ1000MK3\Diagnostics\v1.0.0_SessionLog.txt | Cumulative session log, restored on restart for this version |
| %APPDATA%\CDJ1000MK3\Logs\last-error.txt | Latest error report; a temporary-directory fallback may be used if the roaming data directory is unavailable |

Older builds may also have left GainBackups, ConversionBackups, MetadataBackups and Tools in the roaming CDJ1000MK3 folder, and error reports under CDJWaveformGenerator. These can contain useful historical recovery material; their presence does not mean the retired tools are active.

The application may create temporary working files while processing a card; user-selected recovery folders can also contain backed-up music. Some recovery records reference copies outside the application's own storage folders.

## What can be cleared safely?

**Saved waveform & BPM results** > **Clear results** removes reusable analysis data and forces recomputation when needed. It does not remove the MP3s or Pioneer databases already stored on the SD card. Clearing this cache is useful when testing fresh decoding, but does not clear the Windows filesystem cache or guarantee a physically cold card read.

Use **Clear** in the session log only after copying reports you wish to retain. The advanced maintenance page can help inspect error reports and clean eligible temporary files. Read the prompts; do not manually delete unfinished transaction or recovery files.

## What should be preserved?

- Independent backups of your entire card and authoritative PC music folder.
- Pioneer database backups, sync receipts, PC path associations and native gain recovery records.
- Legacy gain, conversion and metadata backups, especially if they contain your only original copies.
- User-selected recovery folders and error/transaction evidence following an interrupted operation.

A native gain record is not necessarily a complete original MP3 backup; preserve the original separately. A successful backup or receipt does not guarantee recoverability after media failure. Deleting sync records can remove the evidence needed for Quick Move, undo or recovery.

Storage & Maintenance also provides access to utility licences, diagnostic data export and sync records. Review diagnostic exports and redact personal paths, track names or other private information before posting publicly. Do not send music or backup contents unless explicitly needed and you have permission to share them.

See the [user guide](USER_GUIDE.md) and [troubleshooting](TROUBLESHOOTING.md).
