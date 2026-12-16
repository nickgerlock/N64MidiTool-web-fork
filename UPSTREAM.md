# Upstream source

This repository is a copy of the `N64MidiTool/` folder of https://github.com/jombo23/N64-Tools,
commit bd3bb3cb369f005a037fa606559ccbf7ae829fb1, with the edits below. The upstream code is
public domain. It is the C++ source for the web port at
https://github.com/nickgerlock/web-n64-midi-tool, which includes it as a git submodule; the
MFC stand-ins it includes on non-Windows builds (`compat/afxcompat.h`) live in that repository.

Removed from the copy: prebuilt binaries in `Release/` (`*.exe`, `*.dll`, `*.lib`) and
Visual Studio per-user files. `Release/seq64.exe-link-and-license.txt` is kept as the
license note for seq64 (GPLv3, https://github.com/sauraen/seq64), which is not included.

## Edits to upstream files

Code changes (see `git diff 62d14e3`, the import commit), none of which change the Windows build:

- `stdafx.h` (library and reader): include `compat/afxcompat.h` when not on Windows.
- `MidiParse.cpp`, `GECompression.cpp`, `rnc_deco.cpp`: code that runs external programs
  is wrapped in `#ifndef _WIN32` and reports "not supported" instead.
- `N64MidiToolReader.cpp`, `N64MidiToolReader.h`: `#include` paths use `/` instead of `\`.
- `MidiParse.h`: removed a redundant `CMidiParse::` qualifier on a member declaration.

Data changes:

- `Release/gameconfigmidi.ini`: removed the `:` from the Majora's Mask song name
  "Zora guitar playing color dungeon music from the legend of zelda: link's awakening dx"
  (10 entries, one per Majora's Mask version). Song entries are parsed by counting colons,
  and for these games the entry includes the name, so the colon made the tool misread
  the entry and crash.
- `Release/gameconfigmidi.ini`: added `{Checksum1:…}` and `{Checksum2:…}` lines (the ROM
  header's CRCs, at 0x10 and 0x14) to the entries of the 29 ROMs in `tools/testroms.txt`,
  so the web page can identify those ROMs exactly. The original reads these lines for
  every entry, but only uses them for `Konami` types, which none of these are, so they
  change nothing in the original tool. The game and song lists of all test ROMs are
  identical before and after.
