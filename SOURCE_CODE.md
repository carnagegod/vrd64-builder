# Corresponding source code

Several components of the VRD64 Builder are licensed under the GNU GPL or LGPL. Their complete corresponding source
code is published with every release, next to the Builder:

| Release asset | Contents |
| --- | --- |
| `VRD64Builder-sources.zip` | the folder `VRD64Builder-sources`: the upstream source archives (byte copies of the upstream files), grouped as `msys2`, `mingw`, `mips-toolchain`, `libdragon`, `libgme` and `build-scripts`; `SHA256SUMS` and `SOURCES.tsv` list every archive with its size, SHA-256 and upstream URL |

- `licenses\SOURCES.md` inside `VRD64Builder.zip` lists the same archives with their SHA-256 values and says which
  part of the package each group belongs to.
- The group `build-scripts` holds the scripts that compiled and installed the toolchain programs built for the
  package (see its `README.md`).
- The source of the music renderer (Game_Music_Emu / libgme 0.6.4) is also inside the package
  (`pipeline\pipeline.pak`, folder `tools/audio/music/gme`), and `licenses\libgme\BUILD.txt` explains how to rebuild
  the renderer with a modified libgme. The sources of the libdragon SDK host tools are in
  `sdk\native-env\sdk\opt\libdragon-preview\tools`.

The source code is offered for as long as the Builder is offered. Requests for the source code can also be made to
the distributor through this repository for at least three years after the distribution.

Check the download against [SHA256SUMS.txt](SHA256SUMS.txt), and each archive inside it against its `SHA256SUMS`.
