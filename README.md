# 簡介
**Build The Earth (BTE)** 是一個世界最大的 Minecraft 專案計劃[*](https://www.guinnessworldrecords.com/world-records/734997-biggest-minecraft-project)，目標是以 1：1 的比例在 Minecraft 中重現整個地球。而「BTE 臺灣」就是負責還原臺灣的團隊。
## 地圖系統
要達到還原地球的目標，首要問題是如何將「地球」攤平到 Minecraft 世界中，這就如同繪製一張地圖一般，需要透過投影法，展開弧形的地球表面。BTE 採用的是特殊布局的類 Dymaxion 正形投影[*](https://youtu.be/0eyyuNvKNzw?si=LcRnx1L0bkN64wVz)，幾乎沒有形狀上的變形，面積上的變形也極小。以此建立起座標系統的對應後，便能將地形、道路等資料匯入到遊戲中。而這些工作交由 1.12 模組 [TerraPlusPlus](https://github.com/BuildTheEarth/terraplusplus)（T++）或 1.18+ 外掛 [TerraPlusMinus](https://github.com/BTE-Germany/TerraPlusMinus)（T+-）來達成，BTE 臺灣的伺服器採用的是 T+-。
![BTE Projection](.gitbook/assets/bte-projection.png)
延伸閱讀：[投影與變形](docs/projection.md)
### 地圖資料
| 資料類型 | 資料來源 | 備註 |
| :---: | --- | --- |
| 高程 | [20公尺網格數值地形模型資料](https://data.gov.tw/datasets/search?p=1&size=10&s=_score_desc&rtt=2567) | BTE 臺灣目前使用的資料更新至2022。除了沒有資料的馬祖外，其餘地區的地形相較於預設資料都正確許多。然而20公尺網格的精度依然非常差，需仰賴人工修正。若有解析度更高的 DTM 可生成[定製地形](https://github.com/BuildTheEarth/terraplusplus/wiki/Custom-terrain-dataset-guide)。 |
| 建築、道路、水流 | [OpenStreetMap](https://www.openstreetmap.org/) (OSM) | 不建議透過修改 OSM 資料的方法來重新生成這些輪廓，因為資料似乎無法即時的反應到遊戲中。若有相關需求可以使用 [TerraSketch](https://app.terrasketch.codestian.com/)。 |
| 樹木 | [treecover2000 v1.7](https://earthenginepartners.appspot.com/science-2013-global-forest/download_v1.7.html) | BTE 臺灣的伺服器未啟用樹木生成。若有相關需求可以使用 TreePack 2.0。 |
| 生態域 | [柯本氣候分類法](https://zh.wikipedia.org/wiki/柯本气候分类法) | BTE 臺灣的伺服器未啟用生態域生成。雖可[定製生態域](https://github.com/BuildTheEarth/terraplusplus/wiki/Biome-Overriding)，但若有相關需求建議直接使用 WE 的功能來更改生態域。 |

延伸閱讀：[高程資料](docs/data/README.md#高程資料)
## 建築高度
Minecraft 的建築範圍是有限的，高度方向的座標範圍限制：在 1.18 以前是 0 ~ 255；後來變更為 -64 ~ 319。然而兩者對於還原地球這個目標而言，完全都是不夠的，因此需要透過一些手段來解決這個問題。
### CubicChunks (CC)
[CC](https://github.com/OpenCubicChunks/CubicChunks) 是一個改變 Minecraft 地圖資料儲存方式的模組，能使 Minecraft 有近乎無限的建築高度。缺點是開發速度極慢，目前僅支援 1.12 版。
### 資料包（DataPack）
[資料包](https://zh.minecraft.wiki/w/%E6%95%B0%E6%8D%AE%E5%8C%85)的[維度類型](https://zh.minecraft.wiki/w/%E7%BB%B4%E5%BA%A6%E7%B1%BB%E5%9E%8B?variant=zh-tw)（Dimension types）在 1.17 後，可以將建築範圍修改至 -2032 到 2031，也就是說有 4064 公尺的高度可以使用。BTE 臺灣的伺服器目前便採用這個方式。