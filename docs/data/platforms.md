此處蒐羅各大圖資平台，並以BTE的視角評估實用性。另外除了直接在圖資平台上查看圖資或使用平台功能外，有些圖資也提供介接服務，讓使用者可以在其他地方利用這些圖資。網路地圖圖磚服務(Web Map Tile Service, WMTS)就是一個常用的介接型式，BTE相關的模組或工具也多採用這種格式，因此亦有整理臺灣圖資的WMTS網址。
| 圖資平台 | 地形圖 | 3D地圖 | [CoordExtractor](https://github.com/LonghiTW/CoordExtractor) | 備註 |
|:--------|:-----:|:-----:|:----------------:|:-----|
| **🌏 全球** |  |  |  |  |
| [Google Maps](https://www.google.com/maps) | ❌ | ⭕ | ⭕ | * 3D地圖實用(僅限雙北、桃園、台中)<br>* [使用教學]() |
| [Google Earth](https://earth.google.com/web/) | ❌ | ⭕ | ❌ | 較 Google Maps 多了高程資訊 |
| [Google Earth Pro](https://www.google.com/intl/zh-TW/earth/versions/) | ❌ | ⭕ | ❌ | * 有3D測量等實用功能<br>* [使用教學]() |
| [Bing Maps](https://www.bing.com/maps) | ❌ | ❌ | ⭕ | 衛星圖可與 Google Maps 交互參照 |
| [Yandex Maps](https://yandex.com/maps/) | ❌ | ❌ | ⭕ | 衛星圖可與 Google Maps 交互參照 |
| **🇹🇼 臺灣** |  |  |  |  |
| [國土測繪圖資服務雲](https://maps.nlsc.gov.tw/) | ⭕ | ❌ | ⭕ | * 航照圖、地形圖實用<br>* [使用教學]()<br>* 介接服務：[EPSG:3857](https://wmts.nlsc.gov.tw/wmts)、[1/1000地形圖](https://maps.nlsc.gov.tw/wmtsTOPO01K/)、[UAS](https://maps.nlsc.gov.tw/wmtsUAS) |
| [多維度國家空間資訊服務平臺](https://3dmaps.nlsc.gov.tw/) | ⭕ | ⭕ | ⭕ | * 影像密匹配模型實用<br>* [使用教學]() |
| [BigGIS巨量空間資訊系統](https://gis.ardswc.gov.tw/) | ❌ | ⭕ | ⭕ | 圖資紛雜 |
| [臺灣百年歷史地圖](https://gissrv4.sinica.edu.tw/gis/twhgis/) | ❌ | ❌ | ❌ | 網站本身的歷史圖資沒用 |
| [三維空間資訊共構聯盟](https://portal-3dgdp.colife.org.tw/) | ❓ | ⭕ | ❌ | 💲💲 |
| [國土規劃地理資訊圖台](https://nsp.tcd.gov.tw/ngis/) | ❌ | ❌ | ❌ | 沒用 |
| [玉山國家公園3D整合圖台](https://ysnp.3dgis.tw/) | ❌ | ⭕ | ⭕ |  |
| [陽明山國家公園3D導覽](https://3dmap.ymsnp.gov.tw/map/TE4W/index.html) | ❌ | ⭕ | ⭕ |  |
| **🏙 臺北市** |  |  |  |  |
| [臺北市歷史圖資展示系統](https://www.historygis.udd.gov.taipei/) | ⭕ | ⭕ | ❌ | [歷史圖資圖磚服務](https://www.historygis.udd.gov.taipei/WMTS/) |
| [臺北市文化3D導覽](https://3d.taipei/culture/) | ❌ | ⭕ | ❌ |  |
| [智慧城市3D臺北](https://3d.taipei/) | ⭕ | ❌ | ❌ | 沒用 |
| [臺北市多維度測繪管理系統](https://3d.land.gov.taipei/) | ⭕ | ❌ | ❌ | 沒用 |
| **🌉 新北市** |  |  |  |  |
| [新北市城鄉資訊查詢平台](https://urban.planning.ntpc.gov.tw/) | ⭕ | ❌ | ⭕ |  |
| [新北市iMap](https://map.ntpc.gov.tw/) | ❌ | ❌ | ❌ | 沒用 |
| [新北市政府3D GIS圖臺](https://3dgisbim.ntpc.gov.tw/portal/home) | ❓ | ⭕ | ❌ | 需帳號登入 |
| **🍑 桃園市** |  |  |  |  |
| [桃園市都市計畫地理資訊網](https://urplanning.tycg.gov.tw/gisMap/Map.aspx) | ⭕ | ❌ | ⭕ |  |
| [桃園市地形圖查詢系統](https://tymap.tycg.gov.tw/tygispreview/Map) | ⭕ | ❌ | ❌ | 介接服務：[1/1000地形圖](https://uparcgis.tycg.gov.tw/server/rest/services/TYNLMAP/Taoyuan_topo/MapServer/WMTS/tile/1.0.0/TYNLMAP_Taoyuan_topo/default/GoogleMapsCompatible/{z}/{y}/{x}.png) |
| **🌇 臺中市** |  |  |  |  |
| [臺中市空間地圖查詢系統](https://gismap.taichung.gov.tw/) | ❌ | ❌ | ❌ | 沒用 |
| [臺中市都市發展資訊整合平台](https://mcgbm.taichung.gov.tw/tccgup/umap/index.html) | ❌ | ❌ | ❌ | 沒用 |
| **🌆 臺南市** |  |  |  |  |
| [府城南籍圈](https://landmap.tainan.gov.tw/into/) | ❌ | ❌ | ❌ | 沒用 |
| [台南市3D地圖展示平台](https://3d-gis.chuanhwa.com.tw/portal/home/item.html?id=73ab13a5533142059f204feca73a4aca) | ❓ | ⭕ | ❌ | 已移除 |
| **🌇 高雄市** |  |  |  |  |
| [高雄地圖網](https://gisdawh.kcg.gov.tw/) | ❌ | ❌ | ⭕ | 沒用 |
| [高雄市都市計畫地理資訊系統](https://urbangis.kcg.gov.tw/UBA/web_page/UBA010100.jsp) | ⭕ | ❌ | ⭕ |  |
| [高雄地籍圖資服務網](https://gisdawh.kcg.gov.tw/landeasy/) | ❌ | ❌ | ⭕ | 沒用 |
| [高雄市地理資料倉儲](https://gisdawh.kcg.gov.tw/Referral/index.cfm) | ⭕ | ❌ | ❌ | 僅提供府內單位介接申請 |
| **🌄 宜蘭縣** |  |  |  |  |
| [宜蘭在地生活地圖](https://lifemap.e-land.gov.tw/) | ❌ | ❌ | ❌ | 沒用 |
| **🏞 新竹縣** |  |  |  |  |
| [新竹縣智慧圖資雲](https://imap.hchg.gov.tw/) | ❌ | ❌ | ❌ | 沒用 |
| **🏙 新竹市** |  |  |  |  |
| [新竹市幸福宜居網](https://eghouse.hccg.gov.tw/) | ⭕ | ⭕ | ❌ |  |
| [新竹市都市發展資訊整合圖台](https://urbangis.hccg.gov.tw/HcUrbanMap/) | ⭕ | ❌ | ⭕ | 介接服務：<br>[112年航照圖(東區)](https://urbanmap.hccg.gov.tw/server/rest/services/Base/Base_ortho112/MapServer/tile/{z}/{y}/{x}?blankTile=false.png)、[109~111年航照圖](https://urbanmap.hccg.gov.tw/server/rest/services/Base/ortho109/MapServer/tile/{z}/{y}/{x}?blankTile=false.png)、[地形圖(112年東區)](https://urbanmap.hccg.gov.tw/server/rest/services/Base/Base_Topo1000_1/MapServer/tile/{z}/{y}/{x}?blankTile=false.png)、[地形圖(109~111年)](https://urbanmap.hccg.gov.tw/server/rest/services/Base/Topo1000_4/MapServer/tile/{z}/{y}/{x}?blankTile=false.png) |
| [新竹市都市發展3D資訊圖台](https://3dgis.hccg.gov.tw/Hccg3dMap/guest) | ⭕ | ⭕ | ⭕ |  |
| **🌾 苗栗縣** |  |  |  |  |
| [苗栗縣政府地政處栗智網](https://ailand.miaoli.gov.tw/into/) | ❌ | ⭕ | ❌ | 沒用 |
| [苗栗縣都市計畫資訊暨查詢系統圖台](https://urbanplan.miaoli.gov.tw/MAL_MAP/PMap.aspx) | ❌ | ❌ | ❌ | 沒用 |
| **🌾 彰化縣** |  |  |  |  |
| [彰化縣都市計畫地理資訊服務網](https://urbangis.chcg.gov.tw/map/) | ⭕ | ❌ | ⭕ |  |
| **🏞 南投縣** |  |  |  |  |
| [南投智慧地政空間服務網IG660](https://ig660.nantou.gov.tw/gis/) | ❌ | ⭕ | ❌ |  |
| **🌾 雲林縣** |  |  |  |  |
| [雲林縣圖資整合平台](https://map.yunlin.gov.tw/map/twins) | ❌ | ⭕ | ⭕ |  |
| **🌳 嘉義縣** |  |  |  | （目前無公開圖資平台） |
| **🏙 嘉義市** |  |  |  |  |
| [嘉義市3D空間資訊展示系統](https://3dmap.chiayi.gov.tw/gis/) | ⭕ | ⭕ | ❌ | * 部分地點有網格模型能測量高度，但無法取得座標<br>* [地圖圖磚服務](https://3dmap.chiayi.gov.tw/wmts/) |
| [嘉義市基礎圖資展示](https://3dmap.chiayi.gov.tw/arcgis/apps/webappviewer/index.html?id=a9b4409b170a46beb3d68cdda28712e6) | ⭕ | ❌ | ❌ | 沒用 |
| **🏝 屏東縣** |  |  |  |  |
| [屏東縣地理圖資整合系統](https://nsp.tcd.gov.tw/tcd_pingtung/) | ⭕ | ❌ | ⭕ |  |
| **🏝 臺東縣** |  |  |  |  |
| [臺東縣圖資雲端分享平臺](https://map.taitung.gov.tw/) | ⭕ | ⭕ | ⭕ | 介接服務：<br>[綠島正射影像](https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=綠島正射影像&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png)、[綠島1/1000數值地形圖](https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=一千分之一數值地形圖檔_BLACK&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png)、[蘭嶼正射影像](https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=TTGAIAS_TT_V2_WMTS_3&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png)、[蘭嶼1/1000地形圖](https://map.taitung.gov.tw/geo4Oracle/plugin/tiles/getTile.cfm?layer=TTGAIAS_TT_V2_CAD_WMTS&style=default&tilematrixset=EPSG%3A3857&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix={z}&TileCol={x}&TileRow={y}.png) |
| [臺東縣政府GIS分享平臺](https://landgis.taitung.gov.tw/ttgis_SP/) | ❌ | ❌ | ❌ | 沒用 |
| **🌊 花蓮縣** |  |  |  |  |
| [花蓮縣GIS整合應用平臺](https://map.hl.gov.tw/HLGIS) | ⭕ | ⭕ | ⭕ |  |
| [花蓮縣空間資訊倉儲平臺](https://map.hl.gov.tw/arcgis/home/index.html) | ❌ | ⭕ | ❌ |  |
| **⛴ 基隆市** |  |  |  |  |
| [基隆市都市計畫書圖查詢](https://upgis.klcg.gov.tw/kl_land/MapQuery/index.asp) | ⭕ | ❌ | ⭕ |  |
| [基隆全方位GIS](https://landgis.klcg.gov.tw/) | ❌ | ❌ | ❌ | 沒用 |
| **🏝 澎湖縣** |  |  |  | （目前無公開圖資平台） |
| **🏝 連江縣** |  |  |  | （目前無公開圖資平台） |
| **🏝 金門縣** |  |  |  |  |
| [金門圖資雲](https://urban.kinmen.gov.tw/kmgisweb/) | ⭕ | ❌ | ⭕ |  |
| [金門國家公園 Sketchfab](https://sketchfab.com/KinmenNationalPark) | ❌ | ⭕ | ❌ |  |