# 幾何 Geometry

## 逐點轉換與幾何化簡 Point-by-Point Conversion and Geometric Simplification

還原的本質是把現實世界映射到 Minecraft 的方塊網格（見 [建築總覽](README.md)）。沒有完整 DEM 資料時，邏輯上可用 `/tpll` 加高度逐點轉換每個方塊的位置；而建築幾何可以化簡為**面 → 線 → 點**，因此只需轉換特徵點：

1. **點**：用 `/tpll` 取得現實特徵點對應的 Minecraft 位置（經緯度 → XZ、高程 → Y）。
2. **線**：用 FAWE `//line` 連接兩點。
3. **面**：由線圍成輪廓，或使用網格重劃法建立整齊的平面。
4. **體**：由平面向上堆疊高度，或使用 `//generate` 生成特殊形體。

這個方法只是還原的一種特例；若地形或圖資可以直接轉換，或可透過 TerraRenderer 按圖施工，就不一定要從點開始。

> **EN:** Reconstruction maps the real world onto Minecraft's block grid (see [Building](README.md)). When direct data is unavailable or precise outlines are needed, simplify geometry into **plane → line → point**: use `/tpll` for points (lat/lon → XZ, elevation → Y), FAWE `//line` for lines, lines for planes, and stacking or `//generate` for volumes. This is only one special case of reconstruction.

## 前言 Foreword

點、線、面是最基本的建築元素，但在蓋正建築時太直觀而容易被忽略。打好基礎可以幫助你面對各種建築。斜建築的容錯率極低，稍微加寬就需要大幅調整，因此事前由點、線、面依序規劃很重要，不要急著把「體」蓋出來。

> **EN:** Points, lines, and planes are the most basic building elements. They are easily overlooked when building orthogonal structures, but mastering them helps with all kinds of buildings. Oblique buildings have very low tolerance for error, so plan carefully from point to line to plane before building the volume.

## 點 Point

### 功能 Functions

1. **標記 Marking**：使用 `/tpll` 取得位置。
2. **決定比例 Determining scale**：Minecraft 的基本單位是 1 個方塊，邊長為 1 公尺；BTE 為 1：1 還原，無法自訂比例。

> **EN:** Use `/tpll` to mark positions. One block equals one meter, and BTE is built at 1:1 scale.

### 尺寸參考 Reference Measurements

- 人的身高約 1.7 公尺。
- 一層樓高約 3～4 公尺。

建築時可據此推估高度。

> **EN:** A person is about 1.7 m tall and one floor is about 3–4 m. Use these to estimate heights.

## 線 Line

任意兩點可連成一線，可使用 FAWE 的 [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) 指令。掌握後即可不受正東西南北向的限制。

> **EN:** Any two points form a line; use FAWE's [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) command. Once you master it, you are not limited to cardinal directions.

![線的範例 Line example](../../.gitbook/assets/geometry-01.webp)

![線的範例 Line example](../../.gitbook/assets/geometry-02.webp)

斜線較難掌握的地方在於延伸、平移，以及判斷兩條線是否平行或垂直；掌握斜率觀念即可解決。

> **EN:** Diagonal lines are tricky when extending, translating, or checking whether two lines are parallel or perpendicular. Understanding slope solves these problems.

### 懶人包：斜率 = 方塊排列 Lazy Guide: Slope = Block Arrangement

**延伸 Extending**：依相同的方塊排列方式延伸斜線。

> **EN:** Extend a diagonal line by repeating the same block arrangement.

![延伸斜線 Extending a diagonal line](../../.gitbook/assets/geometry-03.webp)

但方塊排列的規律不一定容易看出，延伸時可能出現誤差。建議手動延伸後，將端點與起點重新以 [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) 連線並比較，有問題就微調。

> **EN:** Patterns are not always obvious and errors can accumulate. After extending manually, reconnect the endpoint and start point with [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) and compare with the original line; adjust as needed.

**平行 Parallel**：兩條線的方塊排列規律相同即為平行。

> **EN:** Two lines are parallel when their block arrangement pattern is the same.

![平行線 Parallel lines](../../.gitbook/assets/geometry-04.webp)

**垂直 Perpendicular**：將相同的方塊排列方式轉 90 度。

> **EN:** Rotate the same block arrangement by 90° for perpendicular lines.

![錯誤示範 Incorrect example](../../.gitbook/assets/geometry-05.webp)

下圖這樣才對。

> **EN:** This is correct.

![正確示範 Correct example](../../.gitbook/assets/geometry-06.webp)

**平移 Translating**：先決定位移方向與基準點，做出位移路徑，再移動線段。

> **EN:** Decide the displacement direction and reference point, create the displacement path, then move the line segment.

![位移路徑 Displacement path](../../.gitbook/assets/geometry-07.webp)

路徑完成後即可移動線段，可搭配 [`//copy`](../tools/plugins/fawe/commands/剪貼簿%20Clipboard/copy)、[`//cut`](../tools/plugins/fawe/commands/剪貼簿%20Clipboard/cut)、[`//paste`](../tools/plugins/fawe/commands/剪貼簿%20Clipboard/paste) 等指令。

> **EN:** Once the path is ready, move the segment using commands such as [`//copy`](../tools/plugins/fawe/commands/剪貼簿%20Clipboard/copy), [`//cut`](../tools/plugins/fawe/commands/剪貼簿%20Clipboard/cut), and [`//paste`](../tools/plugins/fawe/commands/剪貼簿%20Clipboard/paste).

![移動線段 Moving the line segment](../../.gitbook/assets/geometry-08.webp)

此時可發現線段各點的距離都相同。同理，紫色與藍色線段也可視為要位移的線段；橫向移動時，各線段的路徑如黃金方塊所示。

> **EN:** The distance between points on the segment stays the same. The purple and blue segments can be translated the same way; for horizontal movement, the paths are shown by the golden blocks.

![橫向移動 Horizontal movement](../../.gitbook/assets/geometry-09.webp)

**進階 Advanced**：使用 [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) 畫線不一定總是最佳解。

> **EN:** Using [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) to draw lines is not always the best approach.

![進階範例 Advanced example](../../.gitbook/assets/geometry-10.webp)

相同距離的兩點，直接以 [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) 連線會得到上方線段；下方線段不一定是錯的，因為兩條線的斜率不同。畫出完整線條會更容易理解。

> **EN:** Two points at the same distance connected with [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) produce the upper segment; the lower segment is not necessarily wrong because the slopes differ. Drawing the complete lines makes this clearer.

![完整線條 Complete lines](../../.gitbook/assets/geometry-11.webp)

下方金色部分只是其中一個線段，因此那樣的方塊排列並沒有錯；直接用 [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) 反而可能產生較大誤差。

> **EN:** The golden section below is just one segment, so that arrangement is not wrong; using [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) directly can introduce larger errors.

## 面 Plane

### 輪廓 Contour

以 `/tpll` 找點、[`//line`](../tools/plugins/fawe/commands/區域%20Region/line) 連線可得到最基礎的建築輪廓，但直接使用通常只是勉強及格。

> **EN:** Use `/tpll` for points and [`//line`](../tools/plugins/fawe/commands/區域%20Region/line) to connect them for a basic outline, but using it directly is often only barely acceptable.

![正交輪廓 Orthogonal contour](../../.gitbook/assets/geometry-12.webp)

正建築只要有一個角跑掉就很明顯；在 BTE 蓋斜建築時常被忽略。輪廓完成後都要檢查，`/tpll` 出現誤差時要記得修正。

> **EN:** A single misplaced corner is obvious in orthogonal buildings, but this is often overlooked for oblique buildings in BTE. Always check the outline and correct `/tpll` errors.

![輪廓誤差 Outline error](../../.gitbook/assets/geometry-13.webp)

小輪廓容易看出問題，大輪廓則不太明顯；可用前一節的觀念檢證，前提是輪廓方正或較工整，特殊形狀另當別論。

> **EN:** Errors are easy to spot in small outlines but not in large ones. Use the concepts above to verify, assuming the outline is rectangular or regular; special shapes need a different approach.

![大輪廓 Large contour](../../.gitbook/assets/geometry-14.webp)

### 網格重劃法 Grid Method

1. 以 `/tpll` 找出建築最長與最寬的邊。
2. 依平移的方式畫出最大範圍的矩形。
3. 在矩形內切割出水平與鉛垂線，建立自訂格線。

> **EN:** Find the longest and widest sides with `/tpll`, draw a bounding rectangle using the translation method, then cut horizontal and vertical lines inside it as a custom grid.

![自訂格線 Custom grid](../../.gitbook/assets/geometry-15.webp)

### 直接用 /tpll vs 網格重劃法 Direct /tpll vs Grid Method

![直接用 tpll vs 網格重劃法 Direct /tpll vs Grid method](../../.gitbook/assets/geometry-16.webp)

網格重劃法較繁複但效果好，適合筆直馬路與結構連續的花圃等，由廣而細處理。例如中正紀念堂的方正俯視圖。

> **EN:** The grid method is more work but effective for straight roads and continuous flower beds. For example, the square top view of Chiang Kai-shek Memorial Hall.

![中正紀念堂俯視圖 Chiang Kai-shek Memorial Hall](../../.gitbook/assets/geometry-17.webp)

### 斜面 Slopes

<https://imgur.io/a/woZLTdQ>

## 體 Volume

一般建築只要完成平面輪廓，再向上堆疊高度即可。造型特殊的建築通常也能拆解為基本幾何形狀，重點在於觀察與思考。

> **EN:** Most buildings only need an outline plus stacked height. Special shapes can be decomposed into basic geometry; observation and thinking are key.

![體積 Volume](../../.gitbook/assets/geometry-18.webp)

若需生成特殊形體，可使用 FAWE 的 [`//generate`](../tools/plugins/fawe/commands/區域%20Region/generate)（`//g`）表達式，例如倒圓錐：

> **EN:** To generate custom shapes, use FAWE's [`//generate`](../tools/plugins/fawe/commands/區域%20Region/generate) (`//g`) expression, such as an inverted cone:

![倒圓錐 Inverted cone](../../.gitbook/assets/geometry-19.webp)

`//g <圖樣> x^2+z^2<(0.5*(y+1))^2`

詳見 [FAWE 指令](../tools/plugins/fawe/README.md)。