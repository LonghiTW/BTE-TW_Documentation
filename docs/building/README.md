# 建築 Building

## 還原的核心概念 Core Concept: Reconstruction

BTE 的建築本質是「**還原**」：把現實世界映射到 Minecraft 的方塊世界中。

> **EN:** Building in BTE is fundamentally about **reconstruction**: mapping the real world onto Minecraft's block grid.

Minecraft 官方定義一個方塊的尺寸為 1 立方公尺，因此可以概念性地想像現實世界被劃分成許多 1 公尺 × 1 公尺 × 1 公尺的立方體，每個 Minecraft 方塊對應其中一個立方體。不過，由於 [投影與變形](../mapping/README.md) 的影響，一個方塊實際對應的現實尺度並不見得剛好是 1 公尺（臺灣約為 1.05～1.1 倍），所以這個立方體劃分是**概念上的模型**，用來理解「方塊對應現實中的一塊空間」，而不是嚴格的固定尺度。

> **EN:** Minecraft officially defines one block as one meter, so conceptually the real world can be imagined as divided into 1 m × 1 m × 1 m cubes, each corresponding to a Minecraft block. However, because of [projection and distortion](../mapping/README.md), a block does not always correspond to exactly 1 m in reality (about 1.05–1.1× in Taiwan). The cube grid is therefore a **conceptual model**, not a fixed real-world scale.

因此還原的具體問題只有兩個：

1. **位置 Position**：這個方塊對應現實中的哪個位置？
2. **種類 Block type**：這個位置在現實中是什麼材質或物件？

> **EN:** Reconstruction therefore comes down to two questions: where the block is, and what block type it should be.

### 座標對應 Coordinate Mapping

- **經緯度 → XZ**：需要透過投影法將球面展開成平面，並處理面積變形，詳見 [投影與變形](../mapping/README.md)。
- **高程 → Y**：地形高程可直接對應 Y 座標，但需注意高程基準，詳見 [圖資校準](../mapping/data/calibration.md)；建築高程亦須考慮變形，詳見 [投影與變形](../mapping/README.md)。

> **EN:** Latitude/longitude maps to XZ through a projection and area distortion (see [Projection and Distortion](../mapping/README.md)). Terrain elevation maps directly to Y, but pay attention to the vertical datum (see [Calibration](../mapping/data/calibration.md)); building height also needs to account for distortion (see [Projection and Distortion](../mapping/README.md)).

## 位置：三種還原方式 Position: Three Approaches

三種方式本質上都是**透過座標把現實位置轉換成 Minecraft 方塊**，差別在於轉換所用的資料、工具與自動化程度：

> **EN:** All three approaches convert real-world positions into Minecraft blocks through coordinates. They differ in the data, tools, and degree of automation used.

### 1. 直接轉換 Direct Conversion

使用完整的高程資料（如 DEM／DTM），依既定規則直接將資料轉換成方塊。例如伺服器預生成的 20 公尺網格地形、Terra++ 自訂地形資料集，或 TerraSketch 將描繪結果輸出為 schematic。

> **EN:** With complete elevation data such as DEM/DTM, blocks are generated directly by fixed rules—for example the server's pre-generated 20 m grid terrain, Terra++ custom terrain datasets, or TerraSketch exporting traced outlines as schematics.

- 地形資料：見 [地形更新](../mapping/data/terrain-dataset.md)
- 網頁描繪：見 [TerraSketch](../tools/web/terrasketch.md)

### 2. 投影視覺參照 Projected Visual Reference

透過模組（如 [TerraRenderer](../tools/mods/terrarenderer.md)）將 2D／3D 圖磚轉換為座標並投影到遊戲中，玩家直接照著投影一點一點放置方塊。這種方式接近直接轉換，差別在於由玩家看著圖資施工，支援 Google 3D 地圖圖磚等來源。

> **EN:** A mod such as TerraRenderer converts 2D/3D tiles into coordinates and projects them into the game. The builder then places blocks while following the projection. It is close to direct conversion, except the player does the placement while looking at the map data; sources include Google 3D map tiles.

- 圖資來源：見 [圖資](../mapping/data/README.md) 與 [圖資平台](../mapping/data/platforms.md)
- 操作方式：見 [按圖施工與輪廓描繪](outlining.md)

### 3. 逐點轉換 Point-by-Point Conversion（/tpll）

邏輯上，每個方塊的位置都可以用 `/tpll` 加上高度逐點轉換；這相當於沒有完整 DEM 資料時，以人工方式一點一點轉換座標。由於建築幾何可以化簡為**面 → 線 → 點**，通常不需要真的對每個點使用 `/tpll`，只要找出特徵點，再由特徵點還原線、面與體即可。

> **EN:** Logically, every block position can be converted point by point using `/tpll` plus altitude—equivalent to manual conversion when no complete DEM is available. Because building geometry can be simplified into **plane → line → point**, you usually do not need to run `/tpll` for every point: find the feature points, then reconstruct lines, planes, and volumes from them.

- 幾何化簡：見 [幾何 Geometry](geometry.md)
- `/tpll` 操作：見 [傳送 Teleport](teleport.md) 與 [按圖施工與輪廓描繪](outlining.md)

## 種類：貼圖 Block Type: Texturing

上述三種方式只解決了「**位置**」；「**種類**」──也就是每個位置該放什麼方塊、如何呈現材質與色彩──屬於貼圖的範疇，詳見 [貼圖 Texturing](texturing.md)。

> **EN:** The three approaches above only solve **position**. Deciding what block type goes at each position—how to represent materials and colors—is texturing, covered in [Texturing](texturing.md).

## 如何選擇方法 Choosing an Approach

| 情境 Situation | 建議方式 Recommended approach |
|---|---|
| 有完整高程資料或圖磚 Complete elevation data or tiles | 直接轉換 Direct conversion |
| 有 2D／3D 圖磚可投影 2D/3D tiles available for projection | 投影視覺參照 Projected visual reference |
| 幾何規則明確、缺乏完整資料 Regular geometry, incomplete data | 逐點轉換＋幾何化簡 Point-by-point + geometric simplification |
| 複雜建築 Complex buildings | 混合使用 Mix approaches |

實務上通常會混合使用：以直接轉換或投影處理地形，以逐點轉換描繪精確輪廓，再以貼圖決定方塊種類。

> **EN:** In practice, approaches are combined: direct conversion or projection for terrain, point-by-point conversion for accurate outlines, and texturing to choose block types.

## 內容 Contents

- [建築準則 Guidelines](guidelines.md)
- [建築流程 Workflow](workflow.md)
- [幾何 Geometry](geometry.md)
- [按圖施工與輪廓描繪 Outlining and Tracing](outlining.md)
- [傳送 Teleport](teleport.md)
- [貼圖 Texturing](texturing.md)
- [旗幟 Banners](banners.md)
- [自訂樹木 Trees](trees.md)