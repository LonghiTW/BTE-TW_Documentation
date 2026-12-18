# Street View Add-On

[GitHub](<https://github.com/LonghiTW/StreetViewAddOn>)

## 功能 Features

- 高度估算 Height estimation
- 座標估算 Coordinate estimation

## 使用方式 Usage

### 開發人員工具 DevTools

1. 開啟 Google 街景。
   > **EN:** Open Google Street View.
2. 開啟開發人員工具（F12）。
   > **EN:** Open DevTools (F12).
3. 複製 [commands.js](<https://github.com/LonghiTW/StreetViewAddOn/blob/main/commands.js>) 並貼到 Console。
   > **EN:** Copy commands.js and paste it into the console.
4. 關閉開發人員工具（F12）。
   > **EN:** Close DevTools (F12).

### 擴充功能 Extension

1. 下載 [ZIP](<https://github.com/LonghiTW/StreetViewAddOn/releases>) 並解壓縮。
2. 在 Chrome 新分頁輸入 `chrome://extensions`。
3. 開啟 **開發人員模式 Developer Mode**。
4. 點擊 **載入未封裝項目 Load unpacked**，選擇解壓後的資料夾。
5. 完成後開啟 Google 街景確認。

> **EN:** Download and unzip the release, open `chrome://extensions`, enable Developer Mode, click Load unpacked, select the extracted folder, then open Google Street View to verify.

## 原理 How It Works

1. 從街景 URL 取得**座標 Coordinates**、**偏航角 Yaw** 與**俯仰角 Pitch**。
2. 以相機高度（2.5 公尺）與拍攝物體與地面交點時的 Pitch 求出**距離 Distance**。
3. 以 Distance 與拍攝物體頂點時的 Pitch 求出**高度 Height**。
4. 以座標、Distance 與拍攝物體時的 Yaw 求出物體的**座標 Coordinates**。

> **EN:** Camera coordinates, yaw, and pitch come from the Street View URL. Distance is derived from camera height (2.5 m) and pitch at the object-ground intersection; height from distance and pitch at the object's vertex; object coordinates from camera coordinates, distance, and yaw.

## 注意事項 Notes

1. 物體與地面的交點和欲測量點必須在同一條鉛垂線上。
2. 相機座標不一定正確，尤其是 Street View Trekker 拍攝的影像；Yaw 與 Pitch 也可能有些微偏差。
3. 加上修飾鍵可處理相機高度不同等情況。

> **EN:** The ground intersection and measured point must be on the same vertical line. Camera coordinates are not always accurate, especially for Street View Trekker imagery, and yaw/pitch may have slight distortion. Modifier keys can handle cases with different camera heights.

![高度估算示意圖 Height Estimation](https://raw.githubusercontent.com/LonghiTW/StreetViewAddOn/main/Height%20Estimation.png)