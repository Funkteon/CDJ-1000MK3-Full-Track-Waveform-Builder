# Technical overview

[Back to README](../README.md)

The application is a native Go/Win32 Windows x64 GUI. MP3 decoding uses Windows Media Foundation; the executable does not need FFmpeg. Development builds use Go 1.23.2 with CGO disabled. The waveform implementation is derived from research into native Pioneer waveforms, PDJ records and DSP behaviour, and is an independent approximation validated against selected native reference outputs. It is not claimed to be bit-exact for every input.

## PDJ and collection identity

The application builds native-style `PIONEER INFO` databases containing W001 (50 coarse amplitude values per track) and W002 (100 fine amplitude values per track), plus index and checksum records. SD MP3 identity depends on raw FAT enumeration, collection characteristics and firmware-derived virtual sector addresses; it is distinct from each file's SHA-256 cache key. Raw SD reads are read-only. File changes require re-enumeration even if cached audio analysis can be reused. Current SD export uses one active collection and a 48-byte index. Optical export uses separate multi-disc indexing conventions; MP3 CDs share the MPJ folder and should not be mixed casually with SD MP3 libraries.

The writer checks existing layouts and backups, verifies output and attempts rollback on failure. Cue/history may be reset or become ambiguous when identities/layouts change; same-address reorderings are not always distinguishable from a PDJ alone. The application cannot repair firmware mounting bugs or FAT corruption.

## BPM analysis

A native offline estimator uses rhythmic energy, onset features, autocorrelation, spectral periodicity and harmonic evidence to resolve tempo candidates. It retains fractional tempo measurements and flags low confidence. The RC15.3 octave check addresses a documented half-time error while retaining the prior detector's other outputs in the tested collection. The approximate analysis range is 65–200 BPM. Complex subdivision, variable tempo and genuinely slow material remain limitations. Confidence is an internal heuristic, not a calibrated probability.

## Validation evidence

- RC15.8's recorded regression run reports 113 passing top-level tests across two packages and 11 optional skips. The Windows amd64 program and test executable cross-compiled successfully. These are development results, not a guarantee of end-to-end Windows or hardware behaviour.
- A comparison of the supplied RC15.2 and RC15.3 CSV exports, matched by full SHA-256, confirms that all 86 recordings matched and exactly one BPM/confidence pair changed: Wasteland from 65.00 to 130.00 BPM. The user confirmed 130 BPM on a physical CDJ. The other 85 pairs were unchanged. This demonstrates regression stability on that collection, not 100% verified accuracy across all 86 tracks.
- Earlier SD waveform playback was reported successful with Weamdreaver v2.64. Not all card capacities, filesystem variants, track counts, native waveforms or optical cases have been independently tested.
- The RC15.8 MP3packer import and verification paths were tested in the development suite, but actual repacker execution, full PCM verification on Windows and converted CDJ playback remain to be validated.

## Building from reviewed source

When the source is published, retain the required Go files, internal packages, `go.mod`, `build_windows.cmd`, and verified bundled mp3rgain executable and notices in `third_party/mp3rgain/`. The embed directives require those two files. Public test fixtures must be reviewed for redistribution and privacy; optional tests depend on additional local material, so a sanitised public source tree may need fixture replacements or explicit skips before its tests are reproducible.

On Windows with Go 1.23.2 installed, run `build_windows.cmd`. The script runs `go test -v ./...` and builds a GUI executable. On a Unix-like build host, the equivalent Windows build is:

```sh
go test -v ./...
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags='-H windowsgui -s -w' -o CDJ1000MK3_Waveform_Generator_v1.0_RC15.8.exe .
```

Cross-compilation does not test native UI or hardware integration. Keep local tests on backed-up cards and preserve regression data that is lawful to redistribute. No firmware binary is needed for normal compilation.
