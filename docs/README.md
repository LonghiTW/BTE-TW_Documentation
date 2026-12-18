# 簡介 Introduction

**Build The Earth (BTE)** 是世界上最大的 Minecraft 專案計畫之一[*](https://www.guinnessworldrecords.com/world-records/734997-biggest-minecraft-project)，目標是以 1：1 的比例在 Minecraft 中重現整個地球；「BTE 臺灣」負責還原臺灣。

> **EN:** **Build The Earth (BTE)** is one of the world's largest Minecraft projects, aiming to recreate the Earth at 1:1 scale in Minecraft. BTE Taiwan is responsible for recreating Taiwan.


![Minecraft 復刻的西門町街景 Ximending in Minecraft](../.gitbook/assets/welcome-ximenting.png)

> 西門町｜建造者：團隊項目｜拍攝：@kiucfu

## 快速開始 Quick Start

- [關於 BTE 臺灣](about/README.md)
- [事前準備](getting-started/README.md)
- [申請加入](getting-started/apply.md)
- [開始建築](getting-started/start-building.md)
- [工具](tools/README.md)

## 地圖系統 Map System

要還原地球，首要問題是如何將「地球」攤平到 Minecraft 世界中，這就如同繪製地圖一般，需要透過投影法展開弧形的地球表面。BTE 採用特殊布局的類 Dymaxion 正形投影[*](https://youtu.be/0eyyuNvKNzw?si=LcRnx1L0bkN64wVz)，幾乎沒有形狀變形，面積變形也極小。建立座標系統的對應後，便能將地形、道路等資料匯入遊戲中。這項工作由 1.12 模組 [TerraPlusPlus](https://github.com/BuildTheEarth/terraplusplus)（T++）或 1.18+ 外掛 [TerraPlusMinus](https://github.com/BTE-Germany/TerraPlusMinus)（T+-）完成，BTE 臺灣伺服器採用 T+-。

> **EN:** To recreate the Earth, the first problem is flattening the globe into the Minecraft world. BTE uses a specially arranged Dymaxion-like conformal projection with almost no shape distortion and minimal area distortion. Once the coordinate system is established, terrain and road data can be imported into the game using the 1.12 mod TerraPlusPlus (T++) or the 1.18+ plugin TerraPlusMinus (T+-). BTE Taiwan uses T+-.

![BTE 投影 BTE Projection](../.gitbook/assets/bte-projection.png)

延伸閱讀 Further reading：[投影與變形 Projection and Distortion](mapping/README.md)

### 地圖資料 Map Data

| 資料類型 Data type | 資料來源 Source | 備註 Notes |
| :---: | --- | --- |
| 高程 Elevation | [20 公尺網格數值地形模型資料](https://data.gov.tw/datasets/search?p=1&size=10&s=_score_desc&rtt=2567) | BTE 臺灣目前使用的資料更新至 2022 年。除沒有資料的馬祖外，其餘地區地形較預設資料正確許多，但 20 公尺網格精度仍很差，需人工修正。若有解析度更高的 DTM，可生成[定製地形](https://github.com/BuildTheEarth/terraplusplus/wiki/Custom-terrain-dataset-guide)。 |
| 建築、道路、水流 Buildings, roads, waterways | [OpenStreetMap](https://www.openstreetmap.org/) (OSM) | 不建議透過修改 OSM 資料重新生成輪廓，因為資料似乎無法即時反應到遊戲中。若有需求可使用 [TerraSketch](https://app.terrasketch.codestian.com/)。 |
| 樹木 Trees | [treecover2000 v1.7](https://earthenginepartners.appspot.com/science-2013-global-forest/download_v1.7.html) | BTE 臺灣伺服器未啟用樹木生成。若有需求可使用 TreePack 2.0。 |
| 生態域 Biomes | [柯本氣候分類法](https://zh.wikipedia.org/wiki/柯本气候分类法) | BTE 臺灣伺服器未啟用生態域生成。雖可[定製生態域](https://github.com/BuildTheEarth/terraplusplus/wiki/Biome-Overriding)，但若有需求建議直接使用 WE 的功能更改生態域。 |

> **EN:** Elevation data is updated to 2022; 20 m grid accuracy is still low and needs manual correction. Editing OSM data is not recommended for regenerating outlines; use TerraSketch instead. Tree and biome generation are disabled on the BTE Taiwan server; use WE commands if needed.

延伸閱讀 Further reading：[高程資料 Elevation Data](mapping/data/README.md#高程資料-elevation-data)

## 建築高度 Building Height

Minecraft 的建築範圍有限：1.18 以前高度為 0～255，之後為 -64～319，對還原地球而言都不夠，因此需要透過其他方式解決。

> **EN:** Minecraft's build height is limited: 0–255 before 1.18 and -64–319 afterward—both insufficient for recreating the Earth, so workarounds are needed.

### CubicChunks (CC)

[CC](https://github.com/OpenCubicChunks/CubicChunks) 是改變 Minecraft 地圖資料儲存方式的模組，能提供近乎無限的建築高度；缺點是開發速度極慢，目前僅支援 1.12 版。

> **EN:** CubicChunks changes how Minecraft stores map data to provide nearly unlimited build height, but development is very slow and currently only supports 1.12.

### 資料包 DataPack

[資料包](https://zh.minecraft.wiki/w/%E6%95%B0%E6%8D%AE%E5%8C%85)的[維度類型](https://zh.minecraft.wiki/w/%E7%BB%B4%E5%BA%A6%E7%B1%BB%E5%9E%8B?variant=zh-tw)（Dimension types）在 1.17 後可將建築範圍修改至 -2032～2031，共 4064 公尺高度。BTE 臺灣伺服器目前採用這個方式。

> **EN:** Since 1.17, DataPack dimension types allow changing the build range to -2032 to 2031 (4064 m of height). The BTE Taiwan server currently uses this method.