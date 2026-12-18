# 圖資校準 Calibration

不同圖資可能面臨不同基準或圖面變形的問題，因此需要校準以維持座標一致性，方能準確還原。

> **EN:** Different map data may use different datums or have geometric distortions. Calibration keeps coordinates consistent for accurate reconstruction.

| 圖資類型 Map data type | 校準方式 Calibration |
|---|---|
| Google 3D 圖資 Google 3D map data | 直接使用 Use directly |
| 本土地形圖 Local topographic map | 定值校準 Fixed-value calibration |
| 本土航照正射影像 Local orthophoto | 定值校準／參照校準 Fixed-value / reference calibration |
| 其他圖資 Other map data | 參照校準 Reference calibration |

## 大地基準 Geodetic Datum

### 平面控制 Horizontal Control

Google 3D 圖資在歐美覆蓋廣泛、操作直觀便利，是 BTE 的主流工具。Google 重新開放臺灣 3D 圖資後，也成為 BTE 臺灣的首選，本土圖資則是後來才逐步研究利用。Google 3D 圖資多直接複製座標；本土圖資則多透過 TerraRenderer 介接使用，且可自由偏移投影。因此以 Google 3D 圖資為基準、本土圖資配合偏移較為方便。

> **EN:** Google 3D map data is widely available in Europe and North America and easy to use, making it the main tool for BTE. After Google reopened 3D data for Taiwan, it became BTE Taiwan's primary choice; local map data was studied later. Google 3D data is used by copying coordinates directly, while local data is usually accessed through TerraRenderer with free projection offsets. Using Google 3D data as the datum and offsetting local data is therefore more convenient.

> 雖然 [CoordExtractor](../../tools/extensions/coordextractor.md) 已可在 [Google Maps](https://www.google.com/maps) 複製座標時加入偏移量，但考量一般玩家便利性，仍以 Google 3D 圖資為準。

> **EN:** Although CoordExtractor can add offsets when copying coordinates in Google Maps, Google 3D map data remains the reference for ease of use by general players.

### 高程控制 Vertical Control

Google 3D 圖資的高程為相對值，因此 BTE 臺灣採用本土圖資的高程標準，也便於配合 DTM 與地形圖還原地形。

> **EN:** Elevation in Google 3D map data is relative, so BTE Taiwan uses the local elevation standard, which also aligns with DTM and topographic maps for terrain reconstruction.

## 定值校準 Fixed-Value Calibration

臺灣本土圖資相當準確，但可能因座標系統不同等原因，與 Google 3D 圖資存在固定偏差，東西向約 0.65 公尺。本土航照正射影像的地面部分與地形圖，在 TerraRenderer 與 [CoordExtractor](../../tools/extensions/coordextractor.md) 上皆須設定「X = -0.625, Z = 0.3125」的偏移量。

> **EN:** Local map data in Taiwan is accurate, but differences such as coordinate systems create a fixed offset from Google 3D map data—about 0.65 m east-west. For local orthophotos (ground level) and topographic maps, set the offset "X = -0.625, Z = 0.3125" in TerraRenderer and CoordExtractor.

## 參照校準 Reference Calibration

一般航照影像的正射矯正與實際座標仍有偏差；即使是較好的本土正射影像，也只有地面部分座標正確，地物仍受傾斜拍攝的透視變形影響；本土影像密匹配模型的座標基準更有待商榷。這些偏差不定，因此須找出參照點校準。

> **EN:** Orthorectified aerial imagery still deviates from actual coordinates. Even good local orthophotos are only accurate at ground level; features still suffer perspective distortion from oblique capture. The datum of local dense image matching models is also questionable. These deviations vary, so reference points are needed for calibration.

以航照影像的透視變形為例：建築與地面的交點才能代表實際位置，但受視角或陰影遮擋影響，難以取得所有特徵點的實際座標。此時可先從較清晰的樓頂平面輪廓下手，忽略平面尺寸的些微變形，偏移後即可得到其位於地面的位置。

> **EN:** For perspective distortion in aerial imagery, the intersection of a building and the ground represents its true position, but viewpoint and shadows make it hard to obtain true coordinates for every feature. Start from the clearer rooftop outline, ignore minor distortion in footprint size, and offset it to the ground position.

![透視變形 Perspective distortion](../../../.gitbook/assets/calibration-perspective.png)

偏移方式依工具而定：可複製樓頂特徵點座標並在 Minecraft 中以方塊標示，再依參照點一併移動；使用 TerraRenderer 則直接偏移投影；或在 [CoordExtractor](../../tools/extensions/coordextractor.md) 中以參照點座標設定偏移量。

> **EN:** The offset method depends on the tool: copy rooftop feature coordinates and mark them with blocks in Minecraft, then move them to the reference position; offset the projection in TerraRenderer; or set the offset from reference point coordinates in CoordExtractor.

其他圖資的校準同理，差別在於參照點的選擇不如建築輪廓直觀，且哪個特徵點才正確也是一門課題。原則上以 Google 3D 圖資或經定值校準的本土地形圖為準；即使經過上述透視變形矯正，也須注意地面位置不一定準確，尤其是正射矯正不佳的非本土航照影像。

> **EN:** Calibration for other map data is similar; reference point selection is less intuitive than building outlines. In principle, use Google 3D map data or fixed-value calibrated local topographic maps as the reference. Even after perspective correction, ground positions may still be inaccurate, especially for non-local aerial imagery with poor orthorectification.