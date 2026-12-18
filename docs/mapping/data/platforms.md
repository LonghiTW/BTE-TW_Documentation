# 圖資平台與介接服務 Map Data Platforms and Services

此處蒐羅各大圖資平台，並以 BTE 的視角評估實用性。除了直接在圖資平台上查看圖資或使用平台功能外，有些圖資也提供介接服務，讓使用者可以在其他地方利用這些圖資。網路地圖圖磚服務（Web Map Tile Service, WMTS）是常用的介接型式，BTE 相關模組或工具也多採用這種格式，因此亦整理臺灣圖資的 WMTS 網址。

> **EN:** This page lists major map data platforms evaluated from BTE's perspective. Besides using platforms directly, some provide services such as Web Map Tile Service (WMTS), which BTE mods and tools commonly use. Taiwan WMTS endpoints are also listed.

## 圖例 Legend

| 符號 Symbol | 意義 Meaning |
|:---:|---|
| ✓ | 支援或提供 Available |
| — | 不支援或未提供 Not available |
| ? | 未確認 Unknown |
| 💲💲 | 付費 Paid |

> **EN:** ✓ = available, — = not available, ? = unknown, 💲💲 = paid.

## 推薦平台 Recommended

- **[Google Maps](../../tools/web/google-maps.md)**：3D 地圖與座標取得（僅雙北、桃園、臺中部分地區）。
- **[Google Earth Pro](../../tools/desktop/google-earth-pro.md)**：高程查看、3D 測量、等高線。
- **[國土測繪圖資服務雲](https://maps.nlsc.gov.tw/)**：本土航照、地形圖、WMTS 介接。
- **[多維度國家空間資訊服務平臺](https://3dmaps.nlsc.gov.tw/)**：3D 建物（LOD3 以上）與影像密匹配模型。
- **[臺北市歷史圖資展示系統](https://www.historygis.udd.gov.taipei/)**：臺北市航照與歷史圖資。

> **EN:** Recommended platforms: Google Maps, Google Earth Pro, NLSC Map Service, NLSC 3D Map Service, and Taipei Historical Map System.

## 平台比較 Platform Comparison

### 全球 Global

| 平台 Platform | 地形圖 Topo map | 3D 地圖 3D map | CoordExtractor | 備註 Notes |
|:--------|:-----:|:-----:|:----------------:|:-----|
| [Google Maps](https://www.google.com/maps) | — | ✓ | ✓ | 3D 地圖實用（僅限雙北、桃園、臺中）；[使用教學](../../tools/web/google-maps.md) |
| [Google Earth](https://earth.google.com/web/) | — | ✓ | — | 較 Google Maps 多了高程資訊 |
| [Google Earth Pro](https://www.google.com/intl/zh-TW/earth/versions/) | — | ✓ | — | 有 3D 測量等實用功能；[使用教學](../../tools/desktop/google-earth-pro.md) |
| [Bing Maps](https://www.bing.com/maps) | — | — | ✓ | 衛星圖可與 Google Maps 交互參照 |
| [Yandex Maps](https://yandex.com/maps/) | — | — | ✓ | 衛星圖可與 Google Maps 交互參照 |

> **EN:** Global platforms: Google Maps/Earth/Earth Pro, Bing Maps, and Yandex Maps.

### 臺灣中央 National

| 平台 Platform | 地形圖 Topo map | 3D 地圖 3D map | CoordExtractor | 備註 Notes |
|:--------|:-----:|:-----:|:----------------:|:-----|
| [國土測繪圖資服務雲](https://maps.nlsc.gov.tw/) | ✓ | — | ✓ | 航照圖、地形圖實用；[使用教學](#國土測繪圖資服務雲-nlsc-map-service)；另有 [WMTS 介接服務](#wmts-介接服務-wmts-services) |
| [多維度國家空間資訊服務平臺](https://3dmaps.nlsc.gov.tw/) | ✓ | ✓ | ✓ | 影像密匹配模型實用；[使用教學](#多維度國家空間資訊服務平臺-nlsc-3d-map-service) |
| [BigGIS 巨量空間資訊系統](https://gis.ardswc.gov.tw/) | — | ✓ | ✓ | 圖資紛雜 |
| [臺灣百年歷史地圖](https://gissrv4.sinica.edu.tw/gis/twhgis/) | — | — | — | 網站本身的歷史圖資較不適合 BTE |
| [三維空間資訊共構聯盟](https://portal-3dgdp.colife.org.tw/) | ? | ✓ | — | 💲💲 付費 |
| [國土規劃地理資訊圖台](https://nsp.tcd.gov.tw/ngis/) | — | — | — | 較不適合 BTE |
| [玉山國家公園 3D 整合圖台](https://ysnp.3dgis.tw/) | — | ✓ | ✓ | |
| [陽明山國家公園 3D 導覽](https://3dmap.ymsnp.gov.tw/map/TE4W/index.html) | — | ✓ | ✓ | |

> **EN:** National platforms: NLSC Map Service, NLSC 3D Map Service, BigGIS, historical map archives, and national park 3D viewers.

### 北部 Northern Taiwan

| 地區 Region | 平台 Platform | 地形圖 | 3D 地圖 | CoordExtractor | 備註 Notes |
|:---|:---|:---:|:---:|:---:|:---|
| 臺北市 | [臺北市歷史圖資展示系統](https://www.historygis.udd.gov.taipei/) | ✓ | ✓ | — | 另有 [WMTS 介接服務](#wmts-介接服務-wmts-services) |
| 臺北市 | [臺北市文化 3D 導覽](https://3d.taipei/culture/) | — | ✓ | — | |
| 臺北市 | [智慧城市 3D 臺北](https://3d.taipei/) | ✓ | — | — | 較不適合 BTE |
| 臺北市 | [臺北市多維度測繪管理系統](https://3d.land.gov.taipei/) | ✓ | — | — | 較不適合 BTE |
| 新北市 | [新北市城鄉資訊查詢平台](https://urban.planning.ntpc.gov.tw/) | ✓ | — | ✓ | |
| 新北市 | [新北市 iMap](https://map.ntpc.gov.tw/) | — | — | — | 較不適合 BTE |
| 新北市 | [新北市政府 3D GIS 圖臺](https://3dgisbim.ntpc.gov.tw/portal/home) | ? | ✓ | — | 需帳號登入 |
| 桃園市 | [桃園市都市計畫地理資訊網](https://urplanning.tycg.gov.tw/gisMap/Map.aspx) | ✓ | — | ✓ | |
| 桃園市 | [桃園市地形圖查詢系統](https://tymap.tycg.gov.tw/tygispreview/Map) | ✓ | — | — | 另有 [WMTS 介接服務](#wmts-介接服務-wmts-services) |
| 新竹縣 | [新竹縣智慧圖資雲](https://imap.hchg.gov.tw/) | — | — | — | 較不適合 BTE |
| 新竹市 | [新竹市幸福宜居網](https://eghouse.hccg.gov.tw/) | ✓ | ✓ | — | |
| 新竹市 | [新竹市都市發展資訊整合圖台](https://urbangis.hccg.gov.tw/HcUrbanMap/) | ✓ | — | ✓ | 另有 [WMTS 介接服務](#wmts-介接服務-wmts-services) |
| 新竹市 | [新竹市都市發展 3D 資訊圖台](https://3dgis.hccg.gov.tw/Hccg3dMap/guest) | ✓ | ✓ | ✓ | |
| 基隆市 | [基隆市都市計畫書圖查詢](https://upgis.klcg.gov.tw/kl_land/MapQuery/index.asp) | ✓ | — | ✓ | |
| 基隆市 | [基隆全方位 GIS](https://landgis.klcg.gov.tw/) | — | — | — | 較不適合 BTE |
| 宜蘭縣 | [宜蘭在地生活地圖](https://lifemap.e-land.gov.tw/) | — | — | — | 較不適合 BTE |
| 苗栗縣 | [苗栗縣政府地政處栗智網](https://ailand.miaoli.gov.tw/into/) | — | ✓ | — | 較不適合 BTE |
| 苗栗縣 | [苗栗縣都市計畫資訊暨查詢系統圖台](https://urbanplan.miaoli.gov.tw/MAL_MAP/PMap.aspx) | — | — | — | 較不適合 BTE |

> **EN:** Northern Taiwan platforms, grouped by city/county.

### 中部 Central Taiwan

| 地區 Region | 平台 Platform | 地形圖 | 3D 地圖 | CoordExtractor | 備註 Notes |
|:---|:---|:---:|:---:|:---:|:---|
| 臺中市 | [臺中市空間地圖查詢系統](https://gismap.taichung.gov.tw/) | — | — | — | 較不適合 BTE |
| 臺中市 | [臺中市都市發展資訊整合平台](https://mcgbm.taichung.gov.tw/tccgup/umap/index.html) | — | — | — | 較不適合 BTE |
| 彰化縣 | [彰化縣都市計畫地理資訊服務網](https://urbangis.chcg.gov.tw/map/) | ✓ | — | ✓ | |
| 南投縣 | [南投智慧地政空間服務網 IG660](https://ig660.nantou.gov.tw/gis/) | — | ✓ | — | |
| 雲林縣 | [雲林縣圖資整合平台](https://map.yunlin.gov.tw/map/twins) | — | ✓ | ✓ | |
| 嘉義縣 | （目前無公開圖資平台） | — | — | — | |
| 嘉義市 | [嘉義市 3D 空間資訊展示系統](https://3dmap.chiayi.gov.tw/gis/) | ✓ | ✓ | — | 部分地點有網格模型能測量高度，但無法取得座標；另有 [WMTS 介接服務](#wmts-介接服務-wmts-services) |
| 嘉義市 | [嘉義市基礎圖資展示](https://3dmap.chiayi.gov.tw/arcgis/apps/webappviewer/index.html?id=a9b4409b170a46beb3d68cdda28712e6) | ✓ | — | — | 較不適合 BTE |

> **EN:** Central Taiwan platforms, grouped by city/county.

### 南部 Southern Taiwan

| 地區 Region | 平台 Platform | 地形圖 | 3D 地圖 | CoordExtractor | 備註 Notes |
|:---|:---|:---:|:---:|:---:|:---|
| 臺南市 | [府城南籍圈](https://landmap.tainan.gov.tw/into/) | — | — | — | 較不適合 BTE |
| 臺南市 | [台南市 3D 地圖展示平台](https://3d-gis.chuanhwa.com.tw/portal/home/item.html?id=73ab13a5533142059f204feca73a4aca) | ? | ✓ | — | 已移除 |
| 高雄市 | [高雄地圖網](https://gisdawh.kcg.gov.tw/) | — | — | ✓ | 較不適合 BTE |
| 高雄市 | [高雄市都市計畫地理資訊系統](https://urbangis.kcg.gov.tw/UBA/web_page/UBA010100.jsp) | ✓ | — | ✓ | |
| 高雄市 | [高雄地籍圖資服務網](https://gisdawh.kcg.gov.tw/landeasy/) | — | — | ✓ | 較不適合 BTE |
| 高雄市 | [高雄市地理資料倉儲](https://gisdawh.kcg.gov.tw/Referral/index.cfm) | ✓ | — | — | 僅提供府內單位介接申請 |
| 屏東縣 | [屏東縣地理圖資整合系統](https://nsp.tcd.gov.tw/tcd_pingtung/) | ✓ | — | ✓ | |

> **EN:** Southern Taiwan platforms, grouped by city/county.

### 東部與離島 Eastern Taiwan and Islands

| 地區 Region | 平台 Platform | 地形圖 | 3D 地圖 | CoordExtractor | 備註 Notes |
|:---|:---|:---:|:---:|:---:|:---|
| 臺東縣 | [臺東縣圖資雲端分享平臺](https://map.taitung.gov.tw/) | ✓ | ✓ | ✓ | 另有 [WMTS 介接服務](#wmts-介接服務-wmts-services) |
| 臺東縣 | [臺東縣政府 GIS 分享平臺](https://landgis.taitung.gov.tw/ttgis_SP/) | — | — | — | 較不適合 BTE |
| 花蓮縣 | [花蓮縣 GIS 整合應用平臺](https://map.hl.gov.tw/HLGIS) | ✓ | ✓ | ✓ | |
| 花蓮縣 | [花蓮縣空間資訊倉儲平臺](https://map.hl.gov.tw/arcgis/home/index.html) | — | ✓ | — | |
| 澎湖縣 | （目前無公開圖資平台） | — | — | — | |
| 連江縣 | （目前無公開圖資平台） | — | — | — | |
| 金門縣 | [金門圖資雲](https://urban.kinmen.gov.tw/kmgisweb/) | ✓ | — | ✓ | |
| 金門縣 | [金門國家公園 Sketchfab](https://sketchfab.com/KinmenNationalPark) | — | ✓ | — | |

> **EN:** Eastern Taiwan and outlying island platforms, grouped by county.

## WMTS 介接服務 WMTS Services

| 平台 Platform | 圖資 Map data | 介接網址 Endpoint |
|:---|:---|:---|
| 國土測繪圖資服務雲 | API 入口 | <https://maps.nlsc.gov.tw/S09SOA/> |
| 國土測繪圖資服務雲 | EPSG:3857 | <https://wmts.nlsc.gov.tw/wmts> |
| 國土測繪圖資服務雲 | 1/1000 地形圖 | <https://maps.nlsc.gov.tw/wmtsTOPO01K/> |
| 國土測繪圖資服務雲 | UAS | <https://maps.nlsc.gov.tw/wmtsUAS> |
| 臺北市歷史圖資展示系統 | 歷史圖資圖磚服務 | <https://www.historygis.udd.gov.taipei/WMTS/> |
| 桃園市地形圖查詢系統 | 1/1000 地形圖 | <https://uparcgis.tycg.gov.tw/server/rest/services/TYNLMAP/Taoyuan_topo/MapServer/WMTS/tile/1.0.0/TYNLMAP_Taoyuan_topo/default/GoogleMapsCompatible/{z}/{y}/{x}.png> |
| 新竹市都市發展資訊整合圖台 | 112 年航照圖（東區） | <https://urbanmap.hccg.gov.tw/server/rest/services/Base/Base_ortho112/MapServer/tile/{z}/{y}/{x}?blankTile=false.png> |
| 新竹市都市發展資訊整合圖台 | 109～111 年航照圖 | <https://urbanmap.hccg.gov.tw/server/rest/services/Base/ortho109/MapServer/tile/{z}/{y}/{x}?blankTile=false.png> |
| 新竹市都市發展資訊整合圖台 | 地形圖（112 年東區） | <https://urbanmap.hccg.gov.tw/server/rest/services/Base/Base_Topo1000_1/MapServer/tile/{z}/{y}/{x}?blankTile=false.png> |
| 新竹市都市發展資訊整合圖台 | 地形圖（109～111 年） | <https://urbanmap.hccg.gov.tw/server/rest/services/Base/Topo1000_4/MapServer/tile/{z}/{y}/{x}?blankTile=false.png> |
| 嘉義市 3D 空間資訊展示系統 | 地圖圖磚服務 | <https://3dmap.chiayi.gov.tw/wmts/> |
| 臺東縣圖資雲端分享平臺 | 綠島正射影像 | <https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=綠島正射影像&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png> |
| 臺東縣圖資雲端分享平臺 | 綠島 1/1000 數值地形圖 | <https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=一千分之一數值地形圖檔_BLACK&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png> |
| 臺東縣圖資雲端分享平臺 | 蘭嶼正射影像 | <https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=TTGAIAS_TT_V2_WMTS_3&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png> |
| 臺東縣圖資雲端分享平臺 | 蘭嶼 1/1000 地形圖 | <https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=TTGAIAS_TT_V2_CAD_WMTS&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png> |

> **EN:** WMTS endpoints collected from the listed platforms. Use the endpoint in BTE mods or tools that support WMTS.

## 平台教學 Platform Guides

### 國土測繪圖資服務雲 NLSC Map Service

<https://maps.nlsc.gov.tw/>

介接服務 API：<https://maps.nlsc.gov.tw/S09SOA/>

> **EN:** Taiwan's NLSC map service for browsing available map data. API: <https://maps.nlsc.gov.tw/S09SOA/>.

#### 圖層 Layers

進入地圖後，點選右上角的**圖層設定**與**圖層列表**。較符合 BTE 需求的圖資依序為：

1. **1/1000 地形圖**
2. **UAS**
3. **像片基本圖**

其他圖資也可作為參考。圖層識別碼可於[此表查詢](https://docs.google.com/spreadsheets/d/1cMYQKwTSbBPp5Zs47n4j4mkmTvPmU0X7b957dWCwnDY/edit?usp=sharing)（可用 Ctrl+F 搜尋）。

> **EN:** After opening the map, use Layer Settings and Layer List at the top right. The most useful layers for BTE are 1/1000 topographic maps, UAS, and aerial photo base maps. Layer IDs are listed in the linked spreadsheet.

#### 複製座標 Copying Coordinates

部分圖資（如空載光達正射影像）未提供介接服務，可使用系統的座標查詢功能。注意臺灣本土圖資需要**偏移**才能匹配 Google 3D 地圖，偏移量見 [圖資校準](calibration.md)。

1. 從右上角**系統功能**將**坐標顯示順序**改為**緯經 (N,E)**。
2. 將滑鼠移至定點，右鍵開啟**快速功能區**，選擇**點查詢**即可取得經緯座標。

> **EN:** Some layers such as LiDAR orthophotos have no tile service; use the coordinate query tool instead. Local map data requires an offset to match Google 3D maps (see Calibration). Set the coordinate order to Latitude/Longitude (N,E), right-click a point, and choose Point Query.

### 多維度國家空間資訊服務平臺 NLSC 3D Map Service

<https://3dmaps.nlsc.gov.tw/>

> **EN:** Taiwan's NLSC 3D map service.

#### 三維圖層 3D Layers

選擇三維圖層後，較有利用價值的是 **3D 建物**與**影像密匹配模型**。

> **EN:** Among the 3D layers, 3D buildings and dense image matching models are the most useful.

- **3D 建物**：僅細緻度等級 **LOD3** 以上的模型才有用。
- **影像密匹配模型**：用途與 Google 3D 地圖相近。

> **EN:** For 3D buildings, only models at LOD3 or higher are useful. Dense image matching models serve a similar purpose to Google 3D maps.

#### 取得座標 Getting Coordinates

右鍵選擇**點查詢**即可取得滑鼠所在位置的座標。

> **EN:** Right-click and choose Point Query to get the coordinates under the cursor.