# BTETerraRenderer

## 下載 Download

- [GitHub](<https://github.com/BuildTheEarth/BTETerraRenderer/releases>)
- [CurseForge](<https://www.curseforge.com/minecraft/mc-mods/bte-terrarenderer>)
- [Modrinth](<https://modrinth.com/mod/bte-terrarenderer>)

## 使用說明 User Guide

| 按鍵 Key | 功能 Function |
|---|---|
| `~` | 設定介面 Settings（已有中文翻譯 has Chinese translation） |
| `R` | 開關投影 Toggle renderer |
| `Y` / `I` | 上下移動投影平面 Move projection plane up/down |

按鍵可在按鍵設定中更改。

> **EN:** All keys can be changed in the key bindings settings.

## 注意事項 Notes

- 臺灣的圖資於地面有 `X = -0.625, Z = 0.3125` 的偏移量。
- 1/1000 地形圖描繪可能有誤，需參照實際航照。

> **EN:** Taiwan map data has a ground offset of `X = -0.625, Z = 0.3125`. 1/1000 topographic map depictions may be inaccurate; refer to actual aerial photos.

## 自訂圖資 Custom Maps

1. 查詢圖資並取得**圖層識別碼**（見 [圖資平台與介接服務](../../mapping/data/platforms.md)）。
2. 將 `custom_map.yml` 放至 `~\AppData\Roaming\.buildtheearth\config\bteterrarenderer\maps`。
3. 更改參數：
   - `{MapID}`：自訂地圖 ID。
   - `{Name}`：自訂顯示名稱。
   - `{Identifier}`：圖層識別碼。

> **EN:** Look up the map data layer ID, place `custom_map.yml` in `~\AppData\Roaming\.buildtheearth\config\bteterrarenderer\maps`, and fill in `{MapID}`, `{Name}`, and `{Identifier}`.

若有其他圖資需求，請參考 [YML_CONFIG.md](<https://github.com/tf2mandeokyi/BTETerraRenderer/blob/master/YML_CONFIG.md>)。