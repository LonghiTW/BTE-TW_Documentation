# 貼圖 Texturing

## 貼圖的目的 Purpose of Texturing

[還原](README.md) 包含兩個問題：**位置**與**種類**。位置由座標轉換解決；貼圖則決定每個位置的**方塊種類**，也就是如何用 Minecraft 的方塊呈現現實中的材質、顏色與光影。

> **EN:** [Reconstruction](README.md) has two parts: **position** and **block type**. Positions are solved by coordinate conversion; texturing decides the **block type** at each position—how to represent real-world materials, colors, and lighting with Minecraft blocks.

## 基本原則 Principles

1. **以整體效果為準**：貼圖好不好看，要從遊戲中的正常視距判斷，而非只盯著單一方塊。
2. **距離決定細節**：遠看以整體色塊為主，近看再補上材質變化與細節。
3. **考慮光影**：受光面、陰影面、屋簷下與地面的明度不同，可用不同明度的方塊表現。
4. **避免單調**：同一色系可混用多種相近方塊，但不要過度隨機而顯得雜亂。
5. **材質重於功能**：不要拘泥於方塊原本的功能，例如合成台可以放在屋頂、紡織機可以作為窗戶。

> **EN:** Judge texturing from normal in-game viewing distance. Let distance determine detail: broad color blocks from afar, finer material variation up close. Consider lighting—sunlit faces, shadows, eaves, and ground have different brightness. Avoid monotony with similar blocks, but do not make it too noisy. Material appearance matters more than a block's original function.

## 分色 Color Separation

### 純色 Solid Color

觀察近似顏色，以單一方塊填充。

> **EN:** Observe the approximate color and fill with a single block type.

- 優點 Advantages：方便快捷 Fast and easy
- 缺點 Disadvantages：顏色不準確、不自然 Inaccurate and unnatural colors

### 隨機 Random

以多個顏色相近的方塊隨機填充，增加自然變化。

> **EN:** Randomly fill with multiple blocks of similar colors to add natural variation.

- 優點 Advantages：方便快捷、呈現自然斑駁感 Fast and easy, natural mottled look
- 缺點 Disadvantages：顏色有時較混亂、不準確，未必適用所有情況 Sometimes chaotic or inaccurate; not always suitable

### 排列 Arrangement

以特定排列的方塊填充。

> **EN:** Fill using blocks in a specific arrangement.

- 優點 Advantages：可滿足特定圖樣 Can achieve specific patterns
- 缺點 Disadvantages：顏色有時不準確、不自然 Colors may be inaccurate or unnatural

### 匹配 Matching

以不同顏色呈現不同地方的區別。

> **EN:** Use different colors to distinguish different areas.

- 優點 Advantages：顏色較豐富、準確且美觀 Richer, more accurate, and visually appealing
- 缺點 Disadvantages：較花時間，需要觀察力 Takes more time and observation

### 漸層與明暗 Gradient and Shading

依高度、受光或陰影變化，使用明度不同的方塊漸層過渡。

> **EN:** Use blocks of different brightness to create gradients based on height, lighting, or shadow.

### 圖樣與材質 Pattern and Material

FAWE 提供圖樣與遮罩，可快速套用隨機、漸層或指定材質組合：

- [圖樣 Pattern](../tools/plugins/fawe/基礎%20Foundation/圖樣%20Pattern)
- [遮罩 Mask](../tools/plugins/fawe/基礎%20Foundation/遮罩%20Mask)
- [//replace](../tools/plugins/fawe/commands/區域%20Region/replace)

> **EN:** FAWE patterns and masks can quickly apply random, gradient, or specific material combinations.

## 方塊選擇 Block Selection

- **擷取顏色**：可使用 [BlockDropper](../tools/extensions/blockdropper.md) 從現實照片或網頁擷取顏色，找出最接近的 Minecraft 方塊。
- **建立色板 Palette**：同一個建築先選定一組主色、輔色與陰影色，避免臨時挑選造成不一致。
- **注意材質特性**：木材、石材、混凝土、陶土、玻璃等在不同光照下呈現的質感不同，需搭配使用。
- **考慮版本與資源包**：不同版本或資源包可能改變方塊外觀，以伺服器實際使用的版本為準。

> **EN:** Use BlockDropper to pick colors from photos and find the closest Minecraft blocks. Build a palette of primary, secondary, and shadow colors before building. Consider material properties—wood, stone, concrete, terracotta, and glass look different under lighting—and the server's Minecraft version/resource pack.

## 檢查與調整 Review and Iterate

- 退後或從不同角度觀察整體效果。
- 檢查對比是否過強、顏色是否偏離現實。
- 必要時使用 FAWE `//replace` 批次調整方塊種類。

> **EN:** Step back and review from different angles. Check for excessive contrast or inaccurate colors, and use FAWE `//replace` to adjust blocks in batches if needed.

## 常見問題 Common Issues

| 問題 Issue | 可能原因 Cause | 調整方向 Fix |
|---|---|---|
| 看起來太花 Too noisy | 隨機比例過高或顏色差異太大 | 減少相近色數量、降低對比 |
| 看起來太單調 Too flat | 只用單一純色 | 加入同色系變化或明暗漸層 |
| 與現實差距大 Unlike reality | 色板未從參考圖擷取 | 用參考圖重新取色 |
| 遠看糊成一團 Blurry from afar | 細節過多、缺少大色塊 | 先建立整體色塊再補細節 |

> **EN:** Balance randomness and contrast to avoid noise; add same-hue variation and shading to avoid flatness; sample palettes from reference images; build large color blocks before fine details.