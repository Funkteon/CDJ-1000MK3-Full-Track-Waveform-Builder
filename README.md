# CDJ-1000MK3 Full Track Waveform Builder

A portable Windows application for preparing music for the Pioneer CDJ-1000MK3, with support for original CD playback and SD MP3 playback using Weamdreaver's modified firmware.

The CDJ-1000MK3 normally builds its full-track waveform as the track plays. This utility analyses the music on a PC beforehand and creates the Pioneer PDJ waveform databases on an SD card, so the deck can display the waveform when a compatible track is loaded. It also provides tools for checking and preparing MP3 collections before playback.

**Current development version:** v1.0 RC15.8 (release candidate). This is an independently developed, unofficial project. Back up your SD card and music before using it.

## Features

- Pre-generates the CDJ's 100-column fine and 50-column coarse waveform data using a firmware-derived DSP implementation.
- Supports standard Audio CDs, MP3 CDs, supported ISO and BIN/CUE disc images, and SD MP3 collections for Weamdreaver's firmware.
- Displays estimated BPM to one decimal place, with an indication of low-confidence results, and colour-coded CBR (green) and VBR (red) detection.
- Provides track preview playback, waveform seeking, a stereo peak meter, live search and artist/album editing for supported SD MP3 tracks.
- Includes a manual, non-re-encoding MP3 gain editor with before/after waveform previews and clipping warnings, powered by embedded mp3rgain.
- Renames individual MP3 files and moves them between existing or new folders via a right-click menu.
- Offers lossless VBR-to-320 kbps CBR repacking using a one-time local MP3packer import, with strict audio verification before replacement.
- Reuses content-addressed waveform and BPM caches to speed up subsequent SD scans.
- Checks SD partition style and filesystem compatibility; exports track analysis to CSV; creates local backups before gain changes, conversions and applicable database updates.

## Requirements

Windows 10 or 11, 64-bit, with Windows Media Foundation available (Windows N editions may need the Media Feature Pack). A compatible SD card and reader are required for PDJ export. Use a backed-up MBR/FAT32 card for SD MP3 playback; FAT12/16 are detectable but not confirmed across firmware/card combinations. Administrator access may be needed for raw read-only disk access.

For MP3 playback directly from SD, install compatible Weamdreaver firmware on the CDJ separately. Version 2.64 has been used successfully during development. Original Pioneer firmware does not provide SD MP3 playback. Firmware is not installed or supplied by this application.

## Download and quick start

When a release is published, download the Windows executable from the repository's [Releases](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/releases) page. No installer, account, network connection or Go installation is required for normal operation. The optional MP3packer conversion feature requires a one-time ZIP import.

1. Back up your music and SD card. For SD MP3 mode, put your recordings in the root `MP3` folder, optionally using subfolders.
2. Launch the executable and select the SD card as the source. Click **Scan SD Card**. Review compatibility warnings and the analysed tracks.
3. Select the same card as the destination. Keep **Cache ON** unless you need to force fresh analysis.
4. Click **Generate waveforms & export**, check the destination and confirm. Wait for completion, then safely eject the card.
5. Insert the card in the CDJ and check playback and the waveform display before relying on it at a gig.

For optical media, select the disc drive or browse to a supported disc image, select the SD destination and generate/export the waveforms. The CDJ must play the corresponding original disc to use its stored waveform database.

## Documentation

| Document | Contents |
| --- | --- |
| [User guide](docs/USER_GUIDE.md) | SD setup, optical media, track editing, gain, CBR conversion and export |
| [Storage and backups](docs/STORAGE.md) | Local cache, backups, logs, temporary files and recovery precautions |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Compatibility, waveform recognition and diagnostic reporting |
| [Technical notes](docs/TECHNICAL.md) | PDJ structure, DSP, tempo estimation, cache and validation |
| [Changelog](CHANGELOG.md) | Development milestones |
| [Third-party notices](THIRD_PARTY_NOTICES.md) | Credits, dependencies and licences |
| [Contributing](CONTRIBUTING.md) | Bug reports and reproducible testing |

## Important limitations

BPM estimates are guides only. The CDJ-1000MK3 determines BPM dynamically during playback; this utility does not write its calculated BPM into MP3 or PDJ metadata. The waveform is a visual representation of selected signal characteristics, not a loudness or clipping meter. Generated waveforms aim to reproduce the deck's display, but exact agreement for every recording is not guaranteed.

SD MP3 export maintains one active collection; cue points and history may not survive all library changes. Keep a separate backup of the full card. VBR repacking is restricted to compatible MPEG-1 Layer III streams and is rejected if verification fails. RC15.8's full conversion workflow still requires Windows and physical-CDJ validation. Drag-and-drop, multi-track moves and automatic loudness normalisation are not implemented.

## Credits

Developed by **Funkteon**, with AI-assisted development and testing. Thanks to Sean (Weamdreaver) for extending the capabilities of the CDJ-1000MK3 and for the firmware information that helped make SD MP3 support possible. See the [Weamdreaver firmware project](https://github.com/GitHibSimplethings/WeamDreaver) and [firmware releases](https://github.com/GitHibSimplethings/WeamDreaver/releases).

Thanks also to the developers of [mp3rgain](https://github.com/M-Igashi/mp3rgain) and MP3packer. Pioneer and CDJ are used to identify compatible hardware. This project is not affiliated with, endorsed by or supported by Pioneer DJ, AlphaTheta or the firmware developers.

## Licence and use

See [Third-party notices](THIRD_PARTY_NOTICES.md). The repository owner's licence for the original application code must be established separately; third-party licences continue to apply to their respective components. Use the application on music you are entitled to modify, and keep independent backups. This release candidate is experimental software and comes with no guarantee of compatibility or recovery after a failed write.
