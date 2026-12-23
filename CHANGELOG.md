# Changelog

## v1.0.1
- Probe mode: diagnose any archive without its index (layout, embedded/side index, content blocks, coverage, content-type breakdown).
- Carve mode: extract blocks from index-less patch archives (`Patch##.mpk`) with correct extensions and real paths where the data carries them.
- Fixed carve overwriting files that share a path; duplicates are suffixed instead.
- Clearer "no index found" guidance.
- Improved name recovery; smaller native build (8.99 MB).

## v1.0.0
- First public release: extract, inspect and rebuild current `.mpk` archives and `.mpkinfo` indexes.
- Real file/folder name recovery, content-based extension detection, audio scanner, integrity checker, patch database viewer, GUI and CLI.
