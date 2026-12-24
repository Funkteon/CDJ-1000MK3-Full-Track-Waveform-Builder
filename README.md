# CDJ-1000MK3 Full Track Waveform Builder

A free, portable Windows **MP3 library manager and full-track waveform generator** for the Pioneer CDJ-1000MK3. Prepare and organise your PC music collection, synchronise it to an SD card in your chosen track order for the deck's browser, manage files and folders, and pre-generate waveforms. Supports original CD playback and SD MP3 playback using Weamdreaver's modified firmware.

The CDJ-1000MK3 normally builds its full-track waveform as the track plays. This utility analyses the music on a PC beforehand and creates the Pioneer PDJ waveform databases on an SD card, so the deck can display the waveform when a compatible track is loaded. It also provides tools for checking and preparing MP3 collections before playback.

**Latest public release:** [v1.0.0](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/releases/tag/v1.0.0) (24 December 2026). Free for users to download as a standalone Windows executable. This is an independently developed, unofficial project. Back up your SD card and music before using it.

**[Download v1.0.0 for Windows x64](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/releases/download/v1.0.0/CDJ1000MK3_Waveform_Generator_v1.0.0.exe)**

> [!IMPORTANT]
> **Administrator access is required.** In Windows File Explorer, right-click `CDJ1000MK3_Waveform_Generator_v1.0.0.exe`, choose **Run as administrator**, and approve the Windows User Account Control prompt. Always launch the trusted executable this way so it can access the SD card directly for synchronisation, waveform export and verification.

## Features

- Pre-generates the CDJ's 100-column fine and 50-column coarse waveform data using a firmware-derived DSP implementation.
- Supports standard Audio CDs, MP3 CDs, supported ISO and BIN/CUE disc images, and SD MP3 collections for Weamdreaver's firmware.
- Displays estimated BPM to one decimal place, with an indication of low-confidence results, and colour-coded CBR (green) and VBR (red) detection.
- Provides track preview playback, waveform seeking, a stereo peak meter, live search and artist/album metadata display for supported SD MP3 tracks.
- Includes a reversible native MP3 gain editor for matched PC originals and SD copies, with waveform previews and clipping checks.
- Renames MP3 files and moves selected tracks between existing or new folders, coordinating verified PC originals and SD copies.
- Synchronises MP3 collections from PC to SD using the chosen sort order for CDJ browsing, including Quick Move checks, recovery receipts and explicit read-only full SD verification.
- Reuses content-addressed waveform and BPM caches to speed up subsequent SD scans.
- Checks SD partition style and filesystem compatibility; exports track analysis to CSV; retains recovery records and backups where required.
- Modernised native Windows UI with compact drive selectors, Storage and Settings menus, progressive waveform colouring, two progress bars, and a detailed cumulative session log with Expand and Copy.

## Requirements

Windows 10 or 11, 64-bit, with Windows Media Foundation available (Windows N editions may need the Media Feature Pack). A compatible SD card and reader are required for PDJ export. Use a backed-up, deck-compatible SD card; a 1 GB SDSC card with MBR/FAT32 was successful during development. A card recognised by Windows is not necessarily compatible with the deck. Administrator access is required: always use **Run as administrator** when launching the application, including for independent raw SD verification.

For MP3 playback directly from SD, install compatible Weamdreaver firmware on the CDJ separately. Version 2.64 has been used successfully during development. Original Pioneer firmware does not provide SD MP3 playback. Firmware is not installed or supplied by this application.

## Download and quick start

Download the Windows executable from the repository's [Releases](https://github.com/Funkteon/CDJ-1000MK3-Full-Track-Waveform-Builder/releases) page. No installer, account, network connection or Go installation is required for normal operation. Optional experimental FFmpeg testing requires a separately supplied copy of FFmpeg. The executable is unsigned. The original application source code has not been published; GitHub's automatically generated source archives contain only public repository files.

1. Back up your music and SD card. For SD MP3 mode, use your existing SD card's root `MP3` folder (optionally with subfolders), or choose **Sync from PC...** to prepare an empty compatible card from a PC music folder.
2. Right-click the downloaded executable, select **Run as administrator**, approve the UAC prompt, and select the SD card as the source. Click **Scan SD Card**. Review compatibility warnings and the analysed tracks.
3. Select the same card as the destination. Keep the cache enabled in **Settings** unless you need to force fresh analysis.
4. Click **Generate waveforms & export** or use **Sync from PC** to prepare a collection. Check the destination and wait for successful completion.
5. After your last edit, safely eject and reconnect the SD card, select **Verify SD card**, then safely eject again. Insert it in the CDJ and check playback, track order and the waveform display before relying on it at a gig.

For optical media, select the disc drive or browse to a supported disc image, select the SD destination and generate/export the waveforms. The CDJ must play the corresponding original disc to use its stored waveform database.

## Documentation

The guides below describe the current public v1.0.0 release. Earlier private development builds are recorded separately in the changelog.

| Document | Contents |
| --- | --- |
| [User guide](docs/USER_GUIDE.md) | SD setup, optical media, PC-to-SD sync, track organisation, gain, verification and export |
| [Storage and backups](docs/STORAGE.md) | Local cache, backups, logs, temporary files and recovery precautions |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Compatibility, waveform recognition and diagnostic reporting |
| [Technical notes](docs/TECHNICAL.md) | PDJ structure, DSP, tempo estimation, cache and validation |
| [Changelog](CHANGELOG.md) | Development milestones |
| [Third-party notices](THIRD_PARTY_NOTICES.md) | Credits, dependencies and licences |
| [Contributing](CONTRIBUTING.md) | Bug reports and reproducible testing |

## Important limitations

BPM estimates are guides only. The CDJ-1000MK3 determines BPM dynamically during playback; this utility does not write its calculated BPM into MP3 or PDJ metadata. The waveform is a visual representation of selected signal characteristics, not a loudness or clipping meter. Generated waveforms aim to reproduce the deck's display, but exact agreement for every recording is not guaranteed.

SD MP3 export maintains one active collection; cue points and history may not survive all library changes. Keep a separate backup of the full card. Direct artist/album tag editing, VBR-to-CBR repacking and the legacy gain utility workflows are disabled in v1.0.0. CBR/VBR detection and metadata display remain available; edit tags or convert a copy of the PC original externally if required, then synchronise it. The current native gain editor remains available. Exact hardware compatibility is not guaranteed; the final public packaging was cross-compiled and checked with automated tests, not separately exercised on a physical CDJ.

## Credits

Developed by **Funkteon**, with AI-assisted development and testing. Thanks to Sean (Weamdreaver) for extending the capabilities of the CDJ-1000MK3 and for the firmware information that helped make SD MP3 support possible. See the [Weamdreaver firmware project](https://github.com/GitHibSimplethings/WeamDreaver) and [firmware releases](https://github.com/GitHibSimplethings/WeamDreaver/releases).

Thanks also to the developers of [mp3rgain](https://github.com/M-Igashi/mp3rgain) and MP3packer. Pioneer and CDJ are used to identify compatible hardware. This project is not affiliated with, endorsed by or supported by Pioneer DJ, AlphaTheta or the firmware developers.

## Licence and use

See [Third-party notices](THIRD_PARTY_NOTICES.md). The public download is provided free of charge; the original application source code has not been published or granted an open-source licence. Use the application on music you are entitled to modify, and keep independent backups. No guarantee of compatibility or recovery after a failed write is made.
