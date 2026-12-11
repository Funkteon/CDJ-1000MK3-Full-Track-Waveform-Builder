# Changelog

A selected history of the major development milestones. Release candidates remain experimental.

## v1.0 RC15.8

- Added optional lossless VBR-to-320 kbps CBR repacking for eligible SD MP3s, using a one-time user-provided MP3packer 2.04 ZIP import.
- Added strict decoded PCM, MPEG frame and external metadata verification, local original backups, and immediate or deferred rescanning.
- Retained the RC15.3 BPM algorithm and waveform/export architecture. End-to-end conversion on Windows and the physical CDJ remains unverified.

## v1.0 RC15.7

- Added native right-click track menu, filename editing, movement to existing/new folders, and opening the file location.
- Added non-overwriting file operations and automatic cache-aware SD rescans.

## v1.0 RC15.6

- Embedded mp3rgain v3.18.0 to eliminate the separate gain helper download.
- Added private temporary extraction and checksum verification.

## v1.0 RC15.5

- Added manual gain editor with original/adjusted waveform previews, sample peaks, clipping protection, backups and immediate/deferred rescans.
- Added read-only SD partition/filesystem checks, track search, one-decimal BPM display and BPM information button.

## v1.0 RC15.4

- Added green CBR and red VBR mode identification using MP3 frame information.

## v1.0 RC15.3

- Added targeted half-time ambiguity correction and updated the tempo cache version.

## v1.0 RC15.2

- Added CSV export with track names, metadata, duration, BPM, confidence and file hash.

## v1.0 RC15.1 / RC15

- Introduced offline BPM detection with separate content-addressed tempo cache.
- Refined uncertain tempo decisions using additional harmonic analysis.

## v1.0 RC14.4 / RC14.3

- Added safe handling of SD library layout changes and a single active SD MP3 database, with verified PC backups and read-back checks.

## Earlier development

- Reverse-engineered waveform file structures and disc/card identity calculations; introduced optical media and SD MP3 support.
- Implemented firmware-derived waveform DSP, parallel analysis, playback preview, stereo peak meter, ID3 editing and persistent waveform caching.

## Planned

- Multi-track selection and drag-and-drop folder movement.
- Automatic loudness recommendations and built-in gain undo.
- Storage and backup management interface.
- Broader hardware testing and review of dependency distribution.
