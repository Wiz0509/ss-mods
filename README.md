# ss-mods

Source archive and builds for the **SGClock** mod (Subway Surfers, Android arm64-v8a).

## Source

`source/` contains the encrypted source archive (`part-00.bin`) and its public
`manifest.json`. Inside: the mod source (`mod/host`, `mod/smali`, `mod/native`,
`mod/ui` without game maps), build and patch tools, `build.sh`, and the UI test
scripts (`harness` JS only).

To restore:

1. Download this repository (Code -> Download ZIP, or clone) and extract it.
2. Put the private `deobf.py` into the extracted folder (repository root or
   `source/`).
3. Run `python3 deobf.py` with no arguments. It finds `source/manifest.json`,
   checks every part, and extracts the source in place into `source/`:
   `source/mod`, `source/tools`, `source/build.sh`, ...

Not included: game maps (`mod/maps`), the decompiled game tree
(`.app-tree.tar.gz`), old builds, backups and notes. Building the APK also
needs the game tree (`.app-tree.tar.gz`), Android SDK/NDK and `mod/maps`.

## Releases

- **SGClock APK** — latest build.
- **OpenRecorder mod APK** — based on
  <https://github.com/NoneBaiano/OpenRecorder> (GPL-3.0).
