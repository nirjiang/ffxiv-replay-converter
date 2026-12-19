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

---

## 繁體中文

**V1.2 · Windows · 遊戲支援至 7.58**

將支援的舊版 FF14 任務回顧轉換為新版副本，全程本機處理，保留原檔。

從 [Releases](https://github.com/nirjiang/ffxiv-replay-converter/releases) 下載並開啟工具，匯入 `.dat`、`.dat.old`、`.zip` 或 `.zip.backup`。

較早版本屬試轉換，請在遊戲內確認播放；詳見[版本清單](%E6%94%AF%E6%8F%B4%E7%89%88%E6%9C%AC.txt)。

自行建置：執行上方指令，需要 .NET Framework 4.x，產物位於 `dist/`。

非官方工具。資料來源與第三方授權見上方連結及隨附授權檔。
