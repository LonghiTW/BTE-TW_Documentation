# 文章風格指南 Style Guide

本文件規範 docs/ 內文件的語言、格式與用語，新增或整理文件時請遵循。

## 語言 Language

- 以**中文為主、英文為輔**，每個段落中文在前、英文在後。
- 英文翻譯使用 blockquote，並以 `**EN:**` 開頭：

`markdown
BTE 採用類 Dymaxion 正形投影，幾乎沒有形狀變形。

> **EN:** BTE uses a Dymaxion-like conformal projection with almost no shape distortion.
`

- 標題格式：`## 中文標題 English Title`。
- 表格欄位中英並列，例如 `| 圖資類型 Map data type | 校準方式 Calibration |`；長表格可只保留中文，英文說明放表格下方。
- 圖片 alt text 中英並列：`![BTE 投影 BTE Projection](...)`。
- 工具名、指令、平台名保留原文：`/tpll`、`FAWE`、`Google Earth Pro`。

## 用語 Terminology

- 統一使用 [術語對照表](glossary.md) 的翻譯。
- 中文使用全形標點；英文與數字使用半形標點；中英文之間加半形空格。
- 避免簡體字與中國大陸慣用譯名（例如使用「圖資」、「公尺」、「公尺網格」）。

## 格式 Formatting

- 每個工具頁固定包含：**簡介 Introduction**、**安裝方式 Installation**、**使用方式 Usage**、**注意事項 Notes**（不需要的欄位可省略）。
- 移除 Discord 頻道 mention（`<#...>`、`<@...>`）與會過期的 Discord 附件連結，改用正式連結或本地圖片。
- 圖片統一放在 `.gitbook/assets/`，檔名使用英文小寫與連字號。
- 未完成章節使用：

`markdown
> **待補 / To be added**
`

- 不要留下空標題或空表格。
- 引用外部資料時附上原始連結。

## 檔案與目錄 Naming

- 檔名使用英文小寫、連字號（例如 `google-earth-pro.md`）。
- 每個章節資料夾以 `README.md` 作為該章節首頁。
- 新頁面建立後需加入 [SUMMARY.md](SUMMARY.md)。