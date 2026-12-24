# Changelog

A selected history of the major development milestones. Earlier release candidates were private development builds. Entries below v1.0.0 are historical; they describe functionality at the time, not necessarily features available in the public executable.

## v1.0.0 (24 December 2026)

- First public standalone Windows x64 release, based on RC16.2.58; no application source code is included.
- Native UI modernisation, compact drive controls, settings and storage menus, progressive waveform colouring, two progress indicators, cumulative session diagnostics and application icon.
- Content-addressed waveform/BPM cache, verified PC-to-SD synchronisation, multi-track folder moves, Quick Move and full verification.
- Reversible native gain editor, receipt-backed recovery, and improved decoder and I/O profiling. Waveform calculation and the established verification safeguards are retained.
- Retired direct SD editing helper executables (MP3packer and mp3rgain) are omitted. The active single-track native gain editor remains available. Direct ID3 tag editing and VBR-to-CBR conversion are disabled; artist/album display and CBR/VBR detection remain available.
- Automated verification: 246 regression tests passed, one optional skip; Windows x64 executable and icon resource verified. Prior RC16.2 physical-CDJ development tests succeeded.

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

## Earlier planned work (historical)

The private RC15.x roadmap included multi-track selection, folder movement, gain undo, storage/backup management and broader hardware testing. See the current release notes for delivered features and limitations.
