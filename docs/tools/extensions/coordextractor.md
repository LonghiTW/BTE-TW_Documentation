# CoordExtractor

[GitHub](<https://github.com/LonghiTW/CoordExtractor>)

圖資平台用的瀏覽器擴充功能，可偏移經緯座標並使用快捷鍵複製。

> **EN:** A browser extension for map platforms that offsets coordinates and copies them with a hotkey.

## 功能 Features

### 設定偏移 Offset Settings

於擴充功能彈出視窗設定偏移方式與偏移量。

> **EN:** Configure the offset method and amount in the extension popup.

### 提取座標 Copy Coordinates

- [Google Maps](<https://www.google.com/maps>)：同原本複製座標的方式。
- [Bing Maps](<https://www.bing.com/maps>)、[Yandex Maps](<https://yandex.com/maps/>)：進入原本複製座標介面，改用 `Alt` + `C` 複製。
- 其他：直接使用 `Alt` + `C` 複製座標。

> **EN:** On Google Maps use its normal copy method; on Bing/Yandex Maps open the copy interface and press `Alt` + `C`; on other sites press `Alt` + `C` directly.

## 使用方式 Usage

### 開發人員工具 DevTools（功能不全 Limited）

1. 開啟圖資平台。
2. 開啟開發人員工具（F12）。
3. 複製 [commands.js](<https://github.com/LonghiTW/CoordExtractor/blob/main/commands.js>) 並在 Console 貼上。
4. 關閉開發人員工具（F12）。

> **EN:** Open the map platform, open DevTools (F12), paste commands.js into the console, and close DevTools.

### 擴充功能 Extension

1. 下載 [ZIP](<https://github.com/LonghiTW/CoordExtractor/releases>) 並解壓縮。
2. 在 Chrome 新分頁輸入 `chrome://extensions`。
3. 開啟 **開發人員模式 Developer Mode**。
4. 點擊 **載入未封裝項目 Load unpacked**，選擇解壓後的資料夾。
5. 完成後開啟圖資平台使用。

> **EN:** Download and unzip the release, open `chrome://extensions`, enable Developer Mode, click Load unpacked, and select the extracted folder.

## 支援平台 Supported Platforms

- [Google Maps](<https://www.google.com/maps>)
- [Bing Maps](<https://www.bing.com/maps>)
- [Yandex Maps](<https://yandex.com/maps/>)
- [國土測繪圖資服務雲](<https://maps.nlsc.gov.tw/T09/mapshow.action>)
- [多維度國家空間資訊服務平臺](<https://3dmaps.nlsc.gov.tw/>)
- [BigGIS 巨量空間資訊系統](<https://gis.ardswc.gov.tw/>)
- [玉山國家公園管理處 3D 整合圖台](<https://ysnp.3dgis.tw/>)
- [陽明山國家公園 3D 導覽](<https://3dmap.ymsnp.gov.tw/map/TE4W/index.html>)
- [新北市城鄉資訊查詢平台](<https://urban.planning.ntpc.gov.tw/>)
- [桃園市政府都市計畫地理資訊服務網](<https://urplanning.tycg.gov.tw/gisMap/Map.aspx>)
- [高雄地圖網](<https://gisdawh.kcg.gov.tw/>)
- [高雄市都市計畫地理資訊系統](<https://urbangis.kcg.gov.tw/UBA/web_page/UBA010100.jsp>)
- [高雄地籍圖資服務網](<https://gisdawh.kcg.gov.tw/landeasy/>)
- [新竹市都市發展資訊整合圖台](<https://urbangis.hccg.gov.tw/HcUrbanMap/>)
- [屏東縣地理圖資整合系統](<https://nsp.tcd.gov.tw/tcd_pingtung/>)
- [花蓮縣地理資訊整合應用平台](<https://map.hl.gov.tw/HLGIS>)
- [臺東縣圖資雲端分享平臺](<https://map.taitung.gov.tw/>)
- [基隆市都市計畫書圖查詢](<https://upgis.klcg.gov.tw/kl_land/MapQuery/index.asp>)
- [金門縣圖資雲系統](<https://urban.kinmen.gov.tw/kmgisweb/>)

> **EN:** Supported map platforms include Google/Bing/Yandex Maps, NLSC services, and various Taiwan city/county GIS platforms.

## 常見問題 FAQ

### 複製到的座標與網頁顯示的不同 Copied coordinates differ from the page

1. 確認有沒有啟用座標偏移。
2. 若該網站提供精度更高的 TWD97 二度分帶座標，擴充功能會採用 TWD97 座標再轉為 WGS84 經緯度，因此會有差異。
3. 儲存小數時受二進制與十進制轉換影響，會產生些微誤差（JavaScript 特性）。

> **EN:** Confirm offset is enabled. If the site provides higher-precision TWD97 coordinates, the extension converts them to WGS84, which may differ slightly. Minor floating-point differences are normal in JavaScript.