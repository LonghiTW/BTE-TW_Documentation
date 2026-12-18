# BTEMoreEnhanced

為 BTE 製作的 Bukkit 插件，可簡單建立自訂樹木。

> **EN:** A Bukkit plugin for BTE that makes creating custom forests easier.

## 指令 Commands

### `/wood`、`//wood`、`//w`

以樹木圖檔在選取區內生成樹林，間距為樹木平均半寬或半高取大者。支援長方體、角柱體、多面體等所有選取區，亦可使用 `//undo` 與 `//redo`。

用法：`/wood <樹木圖檔路徑> <方塊遮罩> [標記]`

- `<樹木圖檔路徑>`：schematics 資料夾中的路徑；路徑後加 `/*` 會隨機使用該資料夾與子資料夾中的檔案。
- `<方塊遮罩>`：要種上樹木的方塊，支援反向遮罩 `!`。
- `-includeAir`：相當於 `//paste` 不加 `-a`（預設忽略空氣）。
- `-dontRotate`：停用方塊圖檔隨機旋轉（以 90 度為單位）。
- `-r:x`：指定樹木間最小間距為 x。

範例：

- `/wood trees/oak/M/* grass_block,moss_block`：使用 `plugins/WorldEdit/trees/oak/M/` 與子目錄中所有樹木圖檔，只種在草地方塊與苔蘚方塊上。
- `/wood trees/snow/S/Pine_Snowy_Small !lime_wool -dontRotate -r:6`：只使用該圖檔，在淺綠色羊毛以外的方塊上不旋轉、以半徑 6 為間距植樹。

> **EN:** Generates a forest from tree schematics within the selection. Supports cuboid, poly, convex selections and `//undo`/`//redo`. Flags: `-includeAir`, `-dontRotate`, `-r:x` (minimum spacing).

### `/treebrush`、`/tbr`、`//tbr`、`/treebr`

樹木專用筆刷。

用法：

- `/treebrush <樹種> <高度> <寬度> [厚度]`
  - 參數參閱 [BTE 樹包](<https://www.dropbox.com/s/4qumknrhivmk4jw/Tree%20Pack%20info.xlsx>)。
- `/treebrush -s <樹木圖檔檔名>`：指定使用的樹木圖檔。

範例：`/treebr oak M any thin`、`/treebr -s general01`。

> **EN:** Easy-to-use tree brush. Use `/treebrush <type> <height> <width> [thickness]` or `/treebrush -s <schematicName>`.

### `//dell`、`/dellast`、`/dell`、`//dellast`

刪除最後選取的點，支援角柱體與多面體選取區。

用法：`//dell [數量]`，`[數量]` 預設為 1。

> **EN:** Deletes the last point(s) in the selection; supports poly and convex selections. Default amount is 1.

### `//delp`、`/delpoint`、`/delp`、`//delpoint`

刪除特定選取的點，支援角柱體與多面體選取區。

用法：`//delp <數字>`，刪除第幾個點。

> **EN:** Deletes the `<num>`-th point in the selection; supports poly and convex selections.