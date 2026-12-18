# 圖資 Map Data

要準確還原現實建築，勢必需要參照圖資。圖資種類繁多，沒有一種能完美應對所有情境，因此需了解各種圖資的性質，視情況選用最適當的圖資。

> **EN:** Accurate reconstruction requires reference map data. No single type of map data fits every situation, so understand each type's characteristics and choose the most suitable one.

## 圖資類型 Map Data Types

### 高程資料 Elevation Data

> 高程資料的詞彙於全球各地沒有統一定義，尤其 DEM 和 DTM 的意思可能完全相反，使用時須注意。本文以內政部定義為準。

> **EN:** Terminology for elevation data is not standardized worldwide; DEM and DTM may even have opposite meanings. This document follows the definitions of Taiwan's Ministry of the Interior.

| 類型 Type | 意義 Meaning |
|---|---|
| 數值表面模型（DSM）Digital Surface Model | 展現地表所有實際存在地物的地貌特徵 Includes all features on the surface |
| 數值高程模型（DEM）Digital Elevation Model | 不包含建築物、植被等地物的裸露地表 Bare earth without buildings or vegetation |
| 數值地形模型（DTM）Digital Terrain Model | DSM 與 DEM 的統稱 General term for DSM and DEM |

![DSM、DEM、DTM 比較 Comparison](../../../.gitbook/assets/dsm-dem-dtm.png)

### 三維模型 3D Models

#### 網格模型 Mesh Model

網格模型可視為可視化的 DSM，分為影像密匹配或 Google 的擬真成像技術。BTE 主要使用 Google 3D 圖資，可透過 [Google 地圖](https://maps.google.com/)、[Google 地球](https://earth.google.com/web)或 [Google 地球專業版](https://www.google.com/intl/zh-TW/earth/about/versions/#earth-pro)使用。Google 3D 模型可直觀查看建築外型並方便取得座標；Google 地球可查看高程，專業版可直接量測高度，對 BTE 助益很大，BTE 臺灣也以 Google 3D 圖資的座標系統為準。然而 Google 3D 圖資在臺灣覆蓋不廣，僅雙北、桃園、臺中部分地區具備，且資料來自 2018 年初，部分區域解析度不足，故仍須搭配其他圖資。[多維度國家空間資訊服務平臺](https://3dmaps.nlsc.gov.tw/)近年也逐步釋出更多影像密匹配模型，具一定潛力。

> **EN:** Mesh models are essentially visualized DSMs, produced by dense image matching or Google's photorealistic technology. BTE mainly uses Google 3D map data via Google Maps, Google Earth, or Google Earth Pro. Google 3D data is intuitive for viewing building shapes and extracting coordinates, and BTE Taiwan uses its coordinate system as the reference. However, coverage in Taiwan is limited to parts of Taipei, New Taipei, Taoyuan, and Taichung, and the data dates from early 2018. Other map data is still needed. The NLSC 3D Map Service is gradually releasing more dense image matching models.

#### 實體模型 Solid Model

內政部國土測繪中心推動的三維國家底圖計畫建置建物三維實體模型，成果可於[多維度國家空間資訊服務平臺](https://3dmaps.nlsc.gov.tw/NLSC/Entrance.aspx)查看。實體模型有利於分析應用，但對 BTE 沒有特別優勢；高品質模型曠日廢時，現有模型多是從地形圖輪廓與樓高擠出的積木模型，品質極差，反而不利於 BTE 利用，僅少數中、高細緻度模型可作參考。

> **EN:** The NLSC's 3D national base map project builds solid 3D building models, viewable on the NLSC 3D Map Service. Solid models are useful for analysis but offer little advantage for BTE; high-quality models take a long time to produce, and most existing models are crude extruded block models, which are of limited use to BTE.

### 二維影像 2D Imagery

#### 航照影像 Aerial Imagery

泛指衛星、直升機或無人機等在地表之上拍攝的影像。航照影像會受拍攝角度與地形起伏影響而變形，優勢是覆蓋範圍廣，且能提供相對即時且真實的影像。

> **EN:** Imagery captured from satellites, helicopters, drones, etc. Aerial imagery is distorted by camera angle and terrain relief, but offers broad coverage and relatively current, realistic imagery.

#### 正射影像 Orthophoto

航照影像會因地勢起伏而變形；若知道地形起伏，即可逆向矯正。正射影像依據 DTM，透過拉伸、縮放等方式矯正變形並套用座標系統。常見的全球性地圖如 [Google 地圖](https://maps.google.com/)、[Bing 地圖](https://www.bing.com/maps/)都有正射影像矯正，但出於地形資料精度與成本考量，準確性不如[國土測繪圖資服務雲](https://maps.nlsc.gov.tw/)、[臺北市歷史圖資展示系統](https://www.historygis.udd.gov.taipei/)等本土服務；本土服務在部分地區也提供更清晰的航照影像。若矯正基底是 DSM，可得到如同從物體正上方拍攝的真實正射影像（True Orthophotos）。

> **EN:** Orthophotos correct aerial imagery for terrain relief using a DTM and apply a coordinate system. Global maps such as Google Maps and Bing Maps are orthorectified, but their accuracy is lower than local services such as the NLSC Map Service and the Taipei Historical Map System. If a DSM is used instead of a DTM, true orthophotos can be produced.

#### 地形圖 Topographic Map

地形圖以航照正射影像為基礎，描述地貌、地物、地形（高程）等國土基本狀態的數值地圖。大比例尺（1/1000）地形圖能提供更清楚、準確的建築地表輪廓，部分地區有等高線利於還原地形。然而地形圖補繪時可能偏離實際情況，也有時效性問題，故仍需參照航照正射影像。

> **EN:** Topographic maps are digital maps describing landforms, features, and elevation, based on orthophotos. Large-scale (1/1000) topographic maps provide clearer, more accurate building footprints, and contour lines in some areas help reconstruct terrain. However, updates may deviate from reality and data may be outdated, so cross-check with orthophotos.

### 其他 Other

#### 街景服務及 360 度相片 Street View and 360° Photos

「街景服務由數十億張全景圖像構成，以虛擬實境方式呈現周遭環境。」（[Google 街景](https://www.google.com/intl/zh-TW/streetview/)）

街景服務是除了親臨現場外最適合作為還原細節依據的資料。更新時間不定，須注意。搭配 [Street View Add-On](../../tools/extensions/street-view-addon.md) 還可估算建築高度與所在座標。

> **EN:** "Street View is made up of billions of panoramic images, presenting the surroundings in virtual reality." Street View is the best reference for details besides visiting in person. Update times vary. With Street View Add-On, you can also estimate building height and coordinates.