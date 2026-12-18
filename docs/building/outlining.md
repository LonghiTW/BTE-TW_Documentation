# 按圖施工與輪廓描繪 Outlining and Tracing

從 [還原的核心概念](README.md) 來看，輪廓描繪只是取得方塊位置的一種方式。若有可直接轉換的資料，或能透過 TerraRenderer 將圖資投影到遊戲中，就不一定要從點開始畫。

> **EN:** From the perspective of [reconstruction](README.md), outlining is only one way to determine block positions. If data can be converted directly or projected with TerraRenderer, you do not have to start from points.

## 投影視覺參照 Projected Visual Reference

### TerraRenderer

[TerraRenderer](../tools/mods/terrarenderer.md) 可將圖資圖磚投影到 Minecraft 中，支援 Google 3D 地圖圖磚。這種方式接近「直接轉換」，差別在於由玩家看著投影放置方塊。

> **EN:** TerraRenderer projects map tiles—including Google 3D map tiles—into Minecraft. This is close to direct conversion, except the player places blocks while looking at the projection.

### 地形資料 Direct Terrain Conversion

DTM／DEM 等高程資料可直接轉換成地形；伺服器已預生成地形，個人也可透過 [地形更新](../mapping/data/terrain-dataset.md) 套用更精確的資料集。

> **EN:** Elevation data such as DTM/DEM can be converted directly into terrain. The server has pre-generated terrain, and you can apply a more accurate dataset locally via [Terrain Dataset](../mapping/data/terrain-dataset.md).

### TerraSketch

[TerraSketch](../tools/web/terrasketch.md) 可在網頁上描繪輪廓並輸出 schematic，再以 FAWE 匯入遊戲，屬於半自動的幾何化簡。

> **EN:** TerraSketch lets you trace outlines on the web and export schematics for FAWE import—a semi-automated form of geometric simplification.

## 逐點轉換與幾何化簡：使用 /tpll 描繪建築外框 Point-by-Point Conversion and Geometric Simplification

沒有完整 DEM 資料時，可以用 `/tpll` 加高度逐點轉換；由於建築幾何可化簡為面 → 線 → 點，通常只需轉換特徵點，再以 `//line` 連線、組成面與體（見 [幾何](geometry.md)）。

> **EN:** When direct data is unavailable or precise geometric outlines are needed, use geometric simplification: `/tpll` for points, `//line` for lines, then planes and volumes (see [Geometry](geometry.md)).

### 步驟 1：開啟 Google Maps 3D 模式 Step 1: Enable Google Maps 3D Mode

1. 前往 [Google Maps](<https://maps.google.com>)，點擊左下角的方框。

   > **EN:** Go to Google Maps and click the box at the bottom left.

   ![點擊左下角方框 Click the bottom-left box](../../.gitbook/assets/outlining-01.webp)

2. 若 3D 建築已出現，直接跳到下一步。

   > **EN:** If 3D buildings appear, skip to the next step.

   ![3D 建築已出現 3D buildings visible](../../.gitbook/assets/outlining-02.webp)

3. 若未出現，將游標移至左下角方框並點擊「更多 More」，勾選「地球視圖 Globe view」。

   > **EN:** If not, hover over the bottom-left box, click "More", and enable "Globe view".

   ![點擊更多 Click More](../../.gitbook/assets/outlining-03.webp)

   ![勾選地球視圖 Enable Globe view](../../.gitbook/assets/outlining-04.webp)

4. 若選項為灰色無法勾選，關閉所有 Google Maps 分頁（建議關閉瀏覽器）後，開啟 <http://maps.google.com/?force=webgl> 再試一次。

   > **EN:** If the option is greyed out, close all Google Maps tabs (preferably all browser windows) and try again at <http://maps.google.com/?force=webgl>.

   ![無法勾選選項 Greyed-out option](../../.gitbook/assets/outlining-05.webp)

### 步驟 2：取得座標 Step 2: Get Coordinates

**選項 1：Google Maps 3D 模式 Option 1: Google Maps 3D Mode**

1. 將游標移至建築物角落，右鍵點擊，點擊顯示的座標數字即可複製。按住 `Ctrl`（Windows）或 `Command`（Mac）並拖曳左鍵可調整視角。

   > **EN:** Hover over a building corner, right-click, and click the coordinates to copy them. Hold `Ctrl` (Windows) or `Command` (Mac) and drag with the left mouse button to adjust the view.

   ![複製座標 Copy coordinates](../../.gitbook/assets/outlining-06.webp)

   ![已複製到剪貼簿 Copied to clipboard](../../.gitbook/assets/outlining-07.webp)

2. 在 Minecraft 中輸入 `/cs tpll`（單人遊戲為 `/tpll`），按空白鍵後貼上座標。

   > **EN:** In Minecraft, type `/cs tpll` (or `/tpll` in singleplayer), press Space, and paste the coordinates.

   ![貼上座標 Paste coordinates](../../.gitbook/assets/outlining-08.webp)

按 Enter 後會被傳送到該角落的確切方塊。尚未生成的地點可能需要幾秒；若卡在虛空超過 5 分鐘請聯絡工作人員。

> **EN:** Press Enter to teleport to the exact block at that corner. Unexplored areas may take a few seconds to generate; contact staff if you are stuck in the void for over 5 minutes.

提示：可在經緯度後加上高度，格式為 `/tpll [緯度] [經度] [高度]`，避免卡在地底。

> **Tip:** Add altitude after latitude and longitude with `/tpll [lat] [long] [altitude]` if you get stuck underground.

**選項 2：Google Earth Pro Option 2: Google Earth Pro**

1. 開啟 Tools → Options。

   > **EN:** Open Tools → Options.

   ![Tools Options](../../.gitbook/assets/outlining-09.webp)

2. 在 3D View 分頁將 Show Lat/Long 設為 **Decimal Degrees**，按 OK。

   > **EN:** In the 3D View tab, set Show Lat/Long to **Decimal Degrees** and click OK.

   ![Decimal Degrees](../../.gitbook/assets/outlining-10.webp)

3. 將游標移至建築物角落，按 `Ctrl` + `Shift` + `C`（Mac 為 `Command` + `Shift` + `C`）複製座標。

   > **EN:** Hover over a building corner and press `Ctrl` + `Shift` + `C` (`Command` + `Shift` + `C` on Mac) to copy the coordinates.

   ![複製座標 Copy coordinates](../../.gitbook/assets/outlining-11.webp)

4. 在 Minecraft 中輸入 `/tpll` 並貼上座標。

   > **EN:** In Minecraft, type `/tpll` and paste the coordinates.

   ![貼上座標 Paste coordinates](../../.gitbook/assets/outlining-12.webp)

### 步驟 3：放置標記點 Step 3: Place the Dots

`/tpll` 的位置即為建築物角落，放置顯眼的方塊標記每個角落。

> **EN:** The `/tpll` position is the exact building corner. Place a recognizable block at each corner.

![標記角落 Marking corners](../../.gitbook/assets/outlining-13.webp)

### 步驟 4：使用 //line 連接 Step 4: Connect with //line

1. 手持木斧（WorldEdit wand），左鍵點擊一個角落，右鍵點擊下一個角落。

   > **EN:** Hold the WorldEdit wand, left-click one corner, and right-click the next.

   ![選取兩角 Select two corners](../../.gitbook/assets/outlining-14.webp)

2. 輸入 `//line <方塊 ID>` 連接兩點。

   > **EN:** Run `//line <block ID>` to connect the two points.

   ![使用 //line Use //line](../../.gitbook/assets/outlining-15.webp)

3. 重複直到連接所有角落。

   > **EN:** Repeat until all corners are connected.

   ![完成輪廓 Completed outline](../../.gitbook/assets/outlining-16.webp)

> **注意 Note:** 輪廓看起來不對稱時可手動微調，但**切勿**將原本不平行 Minecraft 軸的線條硬轉成平行。切勿直接跟隨地圖本身生成的建築外框與道路。

## 地形圖還原法 Topographic Map Outlining

不需要技術門檻，安裝 [BTETerraRenderer](../tools/mods/terrarenderer.md) 後，依照等高線放置方塊即可。

> **EN:** No technical skill required. Install BTETerraRenderer and place blocks along contour lines.