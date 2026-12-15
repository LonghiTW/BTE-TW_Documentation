# 地圖投影
攤平弧面必然伴隨形狀或面積的變形，沒有任何一種投影法能夠維持完美的比例，只能依不同需求選擇合適的投影法。對 BTE 而言，最注重的是避免形狀上的變形。
## Dymaxion 投影
Dymaxion 投影法將地球投影到二十面體上並展開。因地表被分割成多塊，減少了形狀與面積的變形程度。

![image](../.gitbook/assets/dymaxion-projection.png)
## 類 Dymaxion 正形投影
類 Dymaxion 正形投影則是在 Dymaxion 投影的基礎上應用正形技術，因此幾乎沒有形狀上的變形，只剩下面積的變形。

![dymaxion-like-conformal](../.gitbook/assets/dymaxion-like-conformal.jpg)
### 比較「Dymaxion 投影」與「類 Dymaxion 正形投影」[*](https://map-projections.net/compare.php?p1=dymaxion-fuller-projection&p2=dymaxion-like-conformal&w=1&sm=1&d=1)
![Comparison](../.gitbook/assets/dymaxion-comparison.gif)
## BTE 投影
BTE 投影只是改變類 Dymaxion 正形投影的布局而已，如分割並調換東西半球的位置、旋轉地圖南北朝向，使其看起來更接近傳統的地圖。

![BTE Projection](../.gitbook/assets/bte-projection.png)
# 面積變形
BTE 投影的變形程度如圖中的紅色帶所示。紅色帶最外圍的變形程度為 1.1，往內每層色帶增加 0.1 的變形程度。臺灣的變形程度約莫落在 1.05 ~ 1.1 之間。在遊戲中使用指令`/distortion`可以得知該地確切的變形程度。

![image](../.gitbook/assets/distortion.png)
## 建築高度
地表的面積變形直接影響到建築物的基地面積，因此高度也要相應的調整，才能維持正確的比例。也就是說「高度格數 = 實際高度 × 變形程度」。值得一提的是，地形資料的轉換，基於一些原因，並沒有考量高度上的變形，因此若有與地形息息相關（如依山而建）的建築，則可不必換算高度變形。