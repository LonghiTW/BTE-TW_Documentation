# 投影與變形 Projection and Distortion

攤平弧面必然伴隨形狀或面積的變形，沒有任何投影法能維持完美比例，只能依需求選擇合適的投影法。對 BTE 而言，最重要的是避免形狀變形。

> **EN:** Flattening a curved surface inevitably distorts shape or area. No projection preserves perfect proportions, so the right projection depends on the need. For BTE, avoiding shape distortion is most important.

## Dymaxion 投影 Dymaxion Projection

Dymaxion 投影將地球投影到二十面體上並展開。因地表被分割成多塊，減少了形狀與面積的變形程度。

> **EN:** The Dymaxion projection maps the Earth onto an icosahedron and unfolds it. Splitting the surface into multiple faces reduces shape and area distortion.

![Dymaxion 投影 Dymaxion projection](../../.gitbook/assets/dymaxion-projection.png)

## 類 Dymaxion 正形投影 Dymaxion-like Conformal Projection

類 Dymaxion 正形投影在 Dymaxion 投影的基礎上應用正形技術，因此幾乎沒有形狀變形，只剩面積變形。

> **EN:** The Dymaxion-like conformal projection applies conformal techniques to the Dymaxion projection, leaving almost no shape distortion and only area distortion.

![類 Dymaxion 正形投影 Dymaxion-like conformal projection](../../.gitbook/assets/dymaxion-like-conformal.jpg)

### 比較 Comparison

[比較「Dymaxion 投影」與「類 Dymaxion 正形投影」](https://map-projections.net/compare.php?p1=dymaxion-fuller-projection&p2=dymaxion-like-conformal&w=1&sm=1&d=1)

![比較 Comparison](../../.gitbook/assets/dymaxion-comparison.gif)

## BTE 投影 BTE Projection

BTE 投影只改變類 Dymaxion 正形投影的布局，例如分割並調換東西半球的位置、旋轉地圖南北朝向，使其看起來更接近傳統地圖。

> **EN:** The BTE projection only changes the layout of the Dymaxion-like conformal projection—splitting and swapping hemispheres and rotating the map—so it looks closer to a conventional map.

![BTE 投影 BTE Projection](../../.gitbook/assets/bte-projection.png)

## 面積變形 Area Distortion

BTE 投影的變形程度如圖中紅色帶所示。紅色帶最外圍的變形程度為 1.1，往內每層色帶增加 0.1。臺灣的變形程度約在 1.05～1.1 之間。遊戲中可使用指令查詢該地確切的變形程度：1.12 版為 `/terra distortion`，1.20 版為 `/distortion`。

> **EN:** Distortion levels are shown by the red bands. The outermost band is 1.1, increasing by 0.1 per band inward. Taiwan's distortion is about 1.05–1.1. Use `/terra distortion` (1.12) or `/distortion` (1.20) in game to check the exact value at a location.

![面積變形 Distortion](../../.gitbook/assets/distortion.png)

### 建築高度 Building Height

地表的面積變形會直接影響建築基地面積，因此高度也要相應調整以維持正確比例：

**高度格數 = 實際高度 × 變形程度**

> **EN:** Area distortion affects the building footprint, so height must be adjusted accordingly: **block height = real height × distortion ratio**.

地形資料的轉換並未考量高度變形，因此與地形息息相關（如依山而建）的建築可不必換算高度變形。

> **EN:** Terrain data conversion does not account for height distortion, so terrain-dependent buildings (such as those built on slopes) do not need height conversion.