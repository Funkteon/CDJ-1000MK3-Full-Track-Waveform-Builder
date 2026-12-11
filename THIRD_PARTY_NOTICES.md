# Third-party notices and acknowledgements

## Application code

The original application code is separate from the third-party components listed below. A public repository does not by itself grant a general open-source licence. The repository owner must decide the licence for the original code and confirm rights to publish before distribution. No licence for that code is declared by this document.

## mp3rgain v3.18.0

Upstream: https://github.com/M-Igashi/mp3rgain

A Windows x64 executable is embedded in the application and extracted into a temporary directory when needed. The supplied source archive includes an MIT licence notice under `third_party/mp3rgain/LICENSE.txt`. The notice credits Jesse Pinkman (JPHFA) and M-Igashi. Retain the complete notice with distributions. The bundled binary was pinned to the supplied executable; an independently authenticated publisher checksum was not available during development. Verify upstream provenance and any transitive dependency notices before public release.

## MP3packer v2.04-268

Original developer: Reed Wilson. Technical information: https://wiki.hydrogenaudio.org/index.php/MP3packer

The user-supplied distribution states GPL version 2 or later. RC15.8 does not embed or redistribute this binary. The optional conversion function imports a pinned local copy from the user's original ZIP. Do not add the ZIP or binary to public release assets without satisfying the applicable GPL distribution requirements, including providing corresponding source as required. The mirror https://github.com/hmage/mp3packer has not been verified as exact corresponding source for the pinned executable.

## Weamdreaver firmware

Thanks to Sean (Weamdreaver) for the modified CDJ-1000MK3 firmware and related technical information. Upstream: https://github.com/GitHibSimplethings/WeamDreaver

The application is independent of the firmware project. Link users to the firmware author's distribution. Do not redistribute Pioneer firmware, modified firmware or patcher files from the private research archive unless publication rights and applicable licences have been established.

## Other components and trademarks

The program uses Go and its standard library, native Windows APIs and Windows Media Foundation. Review the applicable Go runtime and other bundled dependency notices when packaging a public binary. Windows components are supplied by Windows rather than bundled by this project. Pioneer, Pioneer DJ, CDJ and AlphaTheta identify relevant products/companies; their respective rights remain with their owners. This is an independent, unofficial project.
