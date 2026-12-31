# ss-mods

Source archive and builds for the **SGClock** mod (Subway Surfers, Android arm64-v8a).

## Source

`source/` holds the encrypted source archive (`part-00.bin` .. `part-03.bin`)
and its public `manifest.json`. Inside (109 files):

- mod source: `mod/host`, `mod/smali`, `mod/native`, `mod/ui` (no game maps)
- tools, `build.sh`, UI test scripts (`harness` JS only)
- `Subway Surfers.arm64-v8a.apk` — the **unmodified base game APK**
  (145.4 MB, md5 `3fd044d44e23feb6e5799d6c0d75d012`), for patching/building

To restore:

1. Download this repository (Code -> Download ZIP, or clone) and extract it.
2. Put the private `deobf.py` into the extracted folder (repository root or
   `source/`).
3. Run `python3 deobf.py` with no arguments. It finds `source/manifest.json`,
   checks every part, and extracts in place into `source/`: `source/mod`,
   `source/tools`, `source/build.sh`, `source/Subway Surfers.arm64-v8a.apk`, ...

The encryption date is in the header of the decryptor (`encrypted-at: ...`) and
in `source/manifest.json`.

Not included: game maps (`mod/maps`), the decompiled game tree
(`.app-tree.tar.gz`), old builds, backups and notes. Building the APK also
needs the game tree (`.app-tree.tar.gz`), Android SDK/NDK and `mod/maps`.

## Releases

- **SGClock APK** — latest build.
- **OpenRecorder mod APK** — based on
  <https://github.com/NoneBaiano/OpenRecorder> (GPL-3.0).
