# 地形更新 Terrain Dataset

## 台灣、澎湖、金門地形更新 Taiwan Terrain Dataset

1. 確保 [Terra++](<https://jenkins.daporkchop.net/job/BuildTheEarth/job/terraplusplus/job/master/>) 為最新版。
2. 下載 `heights.json`，放至 `~\.buildtheearth\terraplusplus\config\heights`。
3. 下載[圖磚檔](<https://drive.google.com/file/d/1mu9ZEvKUBj_PY0ot3h0kDlgC9ZyUGCsj/view?usp=sharing>)，解壓後將整個資料夾放到 D 槽，路徑為 `D:\DEMg_20m_TW+PH+KM`。
4. 若圖磚檔路徑不同，請修改 `heights.json` 中 `file:` 後的路徑。
5. 在單人遊戲開啟 BTE 地圖（預設），即會套用更新後的地形。

> **EN:** Make sure Terra++ is up to date. Download `heights.json` and place it in `~\.buildtheearth\terraplusplus\config\heights`. Download and unzip the tiles to `D:\DEMg_20m_TW+PH+KM`; if the path differs, edit the path after `file:` in `heights.json`. Open the Build The Earth world in singleplayer to see the updated terrain.

## 教學 Tutorial

- 建立 BTE 地圖 Create a BTE world：<https://cdn.discordapp.com/attachments/724329424341827655/822547778990374922/newworld.gif>
- 完整做法 Full guide：<https://github.com/BuildTheEarth/terraplusplus/wiki/Custom-terrain-dataset-guide>

## heights.json 範例 Example

``json
[
  {
    "dataset": {
      "urls": [
        "file://D:/DEMg_20m_TW+PH+KM/13//.png"
      ],
      "projection": {
        "web_mercator": {
          "zoom": 13
        }
      },
      "resolution": 256,
      "blend": "CUBIC",
      "parse": {
        "parse_png_terrarium": {}
      }
    },
    "bounds": {
      "minX": 118.1436817,
      "maxX": 122.0096477,
      "minZ": 21.8940019,
      "maxZ": 25.2980174
    },
    "zooms": {
      "min": 0,
      "max": 3
    },
    "priority": 100
  }
]
``