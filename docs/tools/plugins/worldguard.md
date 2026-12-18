# WorldGuard

[WorldGuard 文件 Documentation](<https://worldguard.enginehub.org/en/latest/>)

可保護選取區域，避免被他人修改。

> **EN:** Protects selected regions from modification by others.

## 快速開始 Quick Start

1. 使用 WorldEdit 選取區域（長方體或含高度的多邊形）。
2. `/rg claim <region_ID>` 宣告區域；ID 不分大小寫且需唯一。
3. `/rg flag <region_ID> worldedit -g nonmembers deny` 禁止非成員使用 WorldEdit。

> **EN:** Select an area with WorldEdit (cuboid or polygon with height), claim it with `/rg claim <region_ID>`, then deny nonmembers WorldEdit with `/rg flag <region_ID> worldedit -g nonmembers deny`.

## 規則 Rules

1. 不可覆蓋同 ID 的既有區域。
2. 不可與他人擁有、且你非擁有者的區域重疊。

> **EN:** Regions cannot overwrite an existing ID or overlap regions you do not own.

## 其他指令 Other Commands

- `/rg remove <region_ID>`：移除區域 Remove a region
- `/rg redefine <region_ID>`：變更既有區域形狀 Change an existing region's shape
- `/rg list`：查看自己的區域列表 List your regions
- `/rg info <region_ID>`：查看區域資訊 Show region info
- `/rg flags <region_ID>`：查看區域旗標 Show region flags
- `/rg am <region_ID> [player1] [... <playerN>]`：新增成員 Add members
- `/rg rm <region_ID> [player1] [... <playerN>]`：移除成員 Remove members
- 若玩家離線，需輸入其 UUID，可在 [NameMC](<https://namemc.com/>) 查詢。

> **EN:** Use `/rg remove`, `/rg redefine`, `/rg list`, `/rg info`, `/rg flags`, `/rg am`, and `/rg rm` to manage regions. Offline players require their UUID (look up on NameMC).

## 區域魔杖 Region Wand

手持皮革並右鍵點擊方塊，可列出該位置的所有區域。

> **EN:** Hold leather and right-click a block to list all regions at that location.

示範 Demo：<https://imgur.com/HcCtyw0.mp4>