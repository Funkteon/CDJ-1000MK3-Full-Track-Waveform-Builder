# Contributing

Thank you for helping test and improve the CDJ-1000MK3 Full Track Waveform Builder. Feedback from physical decks and different SD cards is especially useful.

## Bug reports

Open an issue using the bug report template. Include exact application/firmware versions, Windows version, source type, card capacity, partition style, filesystem, cluster size, track/folder counts, cache setting and steps to reproduce. Describe what happened, what you expected, and whether the issue also happens on the deck without generated PDJs. If available, include a redacted last-error.txt and relevant screenshots.

Do not publicly attach commercial audio, proprietary firmware or full raw card snapshots. Remove personal paths and sensitive data. Use synthetic or redistributable samples wherever possible. Never test modifications on the only copy of your music.

## Feature requests

Explain your use case, the expected workflow and any effect on card identity, PDJ data, compatibility, or original audio files. State whether the request relates to original firmware or modified SD MP3 playback.

## Code changes (once source is published)

Keep changes narrowly scoped and include relevant regression tests. Preserve existing waveform/DSP, BPM cache, raw FAT addressing and PDJ validation behaviour unless the change explicitly addresses one of them. Avoid silent overwrites, destructive repairs, unverified helper binaries and genre-specific hard-coded tempo fixes. Cross-compilation is not a substitute for Windows and hardware testing. Document all optional skips, test limitations and any changes affecting cue/history. Confirm the repository's licence and rights to contribute before submitting code.
