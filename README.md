# FFXIV Replay Converter

**V1.2 · Windows · Game support through 7.58**

Convert supported older FFXIV Duty Recorder files for newer game versions. Original files are preserved, and conversions stay local.

## Use

Download a [release](https://github.com/nirjiang/ffxiv-replay-converter/releases), run the tool, and import `.dat`, `.dat.old`, `.zip`, or `.zip.backup` files.

Older-version conversion is experimental. Verify playback in-game. See the [version list](%E6%94%AF%E6%8F%B4%E7%89%88%E6%9C%AC.txt) for details.

## Build

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Requires Windows with .NET Framework 4.x. Output: `dist/`.

Unofficial tool. Data: [opcodediff](https://github.com/xivdev/opcodediff) and [FFXIVOpcodes](https://github.com/karashiiro/FFXIVOpcodes); see the included third-party license files.
