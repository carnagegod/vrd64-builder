# Third-party notices

The VRD64 Builder package contains the third-party software listed below. The complete inventory (component, version,
location in the package, licence and licence-text file) is `licenses\THIRD_PARTY_INVENTORY.md` inside
`VRD64Builder.zip`; every licence and notice text is in its `licenses` folder. The file identities of the package are
in its `manifest` folder.

| Component | Version | Licence (summary) |
| --- | --- | --- |
| CPython, with Tcl / Tk | 3.15.2, Tcl / Tk 9.0 | PSF License 2.0; incorporated software under its own permissive licences; Tcl / Tk licence |
| NumPy (with OpenBLAS) | 2.5.4 (in two modules, the reference to the C++ runtime points to the system's MSVCP140.dll; see `licenses\numpy`) | BSD-3-Clause; GCC runtime libraries under GPL-3.0 with the GCC Runtime Library Exception |
| Pillow (with libaom in its AVIF module) | 12.3.0 | MIT-CMU (HPND); libaom BSD-2-Clause and the AOM Patent License 1.0 |
| MinGW.org GCC C compiler and binutils, with GMP, MPFR, MPC, ISL, libiconv, mingwrt, w32api | GCC 6.3.0, binutils 2.28 | GPL-3.0-or-later (GCC with the Runtime Library Exception); LGPL-3.0-or-later / LGPL-2.1-or-later; MIT; public domain |
| MSYS2 runtime and packages (bash, binutils, coreutils, GCC with its libraries, gettext libintl, GMP, ISL, libiconv, MPC, MPFR, w32api, util-linux, zlib, zstd and others) | MSYS2 runtime 3.6.12, GCC 16.2.0 | per package: GPL-3.0-or-later (Cygwin-derived runtime), LGPL, permissive |
| MIPS64 N64 toolchain: binutils, GCC (link and pack programs, libgcc), newlib, GMP, MPFR, MPC | binutils 2.45, GCC 16.2.0, newlib 4.4.0.20231231 | GPL-3.0-or-later (GCC with the Runtime Library Exception); LGPL-3.0-or-later; newlib licences |
| libdragon and its SDK host tools | libdragon `8ebe040a` | The Unlicense; `n64tool` and `ed64romconfig` GPL-2.0-or-later; libraries of `audioconv64` under their own licences |
| tiny3d | pinned commit | MIT |
| Game_Music_Emu (libgme), music renderer | 0.6.4 | LGPL-2.1-or-later; shipped as source code and compiled during each build (`licenses\libgme\BUILD.txt` explains how to rebuild with a modified libgme) |
| ymfm | pinned | BSD-3-Clause; shipped as source code and compiled during each build |
| Nuitka runtime library (in the compiled Builder application) | 4.4.1 | AGPL-3.0 with the Nuitka Runtime Library Exception 1.0; NOTICE and texts in `licenses\nuitka` |
| Zig compiler runtime (in the compiled Builder application) | 0.17.1 | MIT; mingw-w64 runtime licence |
| Resampling filter tables | – | measured from FFmpeg's libswresample 8.0.1; treated as data derived from LGPL-2.1-or-later code (https://ffmpeg.org); no FFmpeg program or code is in the package |

The corresponding source code of the GPL / LGPL components is described in [SOURCE_CODE.md](SOURCE_CODE.md).

Not included: the Microsoft Visual C++ runtime. The Builder uses the Microsoft Visual C++ v14 Redistributable (x64),
version 14.51.36247.0 or newer, which you install from Microsoft under Microsoft's own licence terms
(https://aka.ms/vc14/vc_redist.x64.exe).

Not included: the original game. The Builder needs your own copy of the *Virtua Racing Deluxe* (USA) 32X ROM; the
game data is created from it on your computer.
