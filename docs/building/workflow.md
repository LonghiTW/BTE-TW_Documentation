# 建築流程 Workflow

本流程以「還原」為核心：先確認座標對應，再選擇適合的位置還原方式，最後以貼圖決定方塊種類並檢查成果。

> **EN:** This workflow centers on reconstruction: confirm the coordinate mapping, choose an approach for positions, then decide block types through texturing and verify the result.

## 1. 理解座標對應 Understand the Coordinate Mapping

- 經緯度 → XZ：見 [投影與變形](../mapping/README.md)。
- 高程 → Y：見 [圖資校準](../mapping/data/calibration.md)。
- 確認使用的圖資與 Google 3D 圖資的偏移量。

> **EN:** Latitude/longitude maps to XZ (see Projection and Distortion); elevation maps to Y (see Calibration). Confirm offsets between your map data and Google 3D map data.

## 2. 準備圖資 Prepare Map Data

- 圖資類型與性質：見 [圖資](../mapping/data/README.md)。
- 平台與教學：見 [圖資平台與介接服務](../mapping/data/platforms.md)。
- 常用工具：見 [工具](../tools/README.md)。
- 其他圖資：見 [臺北市歷史圖資展示系統](https://www.historygis.udd.gov.taipei/urban/)。

> **EN:** Learn map data types, platforms, and tools before building.

## 3. 還原位置 Reconstruct Positions

依資料完整度與工具選擇方式：

- **直接轉換 Direct conversion**：使用伺服器預生成地形、Terra++ 地形更新、TerraSketch。
- **投影視覺參照 Projected visual reference**：使用 TerraRenderer 投影 2D／3D 圖磚，照著投影放置方塊。
- **逐點轉換 Point-by-point**：以 `/tpll` 轉換特徵點，再依 [幾何](geometry.md) 化簡為線、面、體。

> **EN:** Choose based on available data and tools: direct conversion (pre-generated terrain, Terra++ datasets, TerraSketch), projected visual reference (TerraRenderer), or point-by-point conversion (`/tpll` plus geometric simplification).

## 4. 決定方塊種類 Choose Block Types

透過 [貼圖 Texturing](texturing.md) 決定每個位置的方塊種類，例如分色、隨機變化、漸層與光影考量。

> **EN:** Use [Texturing](texturing.md) to decide block types—color separation, random variation, gradients, and lighting.

## 5. 實作細節 Implementation Details

### 整地 Terraforming

伺服器已套用 **20 公尺網格數值地形模型（DTM）**，精度不高但大致正確；如有必要，請查閱圖資自行調整，或使用 [地形更新](../mapping/data/terrain-dataset.md) 重新生成。

> **EN:** The server uses a 20 m grid DTM. Accuracy is limited but generally correct; adjust manually or use the terrain dataset to regenerate.

- 平原區 Plains：依地形圖與 DTM 調整。
- 山稜區 Ridges：依等高線與高程點調整。

### 建模 Modelling

依 [幾何](geometry.md) 的點、線、面、體順序建立形體；或直接依圖資 [按圖施工](outlining.md)。

> **EN:** Build geometry from points, lines, planes, to volumes, or trace directly from map data.

### 修飾 Detailing

補上細部結構、門窗等細節，並確認 [建築準則](guidelines.md)。

> **EN:** Add details such as doors and windows, and check the Building Guidelines.

## 6. 檢查與修正 Verify and Fix

- 檢查座標與輪廓是否偏移或變形。
- 檢查高度是否符合比例（見 [投影與變形](../mapping/README.md)）。
- 從不同距離與角度檢查貼圖效果。

> **EN:** Check for coordinate or outline offsets, confirm height proportions, and review texturing from different distances and angles.