# LioraAgent — AGENTS.md

## 專案入口

專案名稱：LioraAgent
專案用途：自動化工作流工具
主要工作目錄：/Users/shirley/Documents/Codex/LioraAgent
GitHub repo：https://github.com/fuoo5168/LioraAgent
預設 branch：main

## Obsidian 對應筆記

Obsidian vault：/Users/shirley/Library/Mobile Documents/com~apple~CloudDocs/2ndbrain
專案駕駛艙：LioraAgent/專案工作流程.md
收工時優先更新：LioraAgent/專案工作流程.md

> 注意：專案駕駛艙是 Obsidian vault 裡的一篇筆記，不是工作資料夾裡的 Markdown 檔。

## 工作桌 + 三個家

- 工作桌：/Users/shirley/Documents/Codex/LioraAgent
- GitHub：https://github.com/fuoo5168/LioraAgent
- Obsidian：/Users/shirley/Library/Mobile Documents/com~apple~CloudDocs/2ndbrain + LioraAgent/專案工作流程.md
- Firebase：lioraagent

## 同步規則

開工時：
- 使用 `startup-sync` 流程
- 讀本檔
- 讀 Obsidian 駕駛艙
- 檢查 Git 狀態
- 不自動 pull / commit / push

收工時：
- 使用 `shutdown-sync` 流程
- 更新 Obsidian 駕駛艙
- 如規則、路徑、專案邊界改變才更新本檔
- 需要時 commit + push GitHub

新專案初始化時：
- 使用 `project-init-sync` 流程

## 主要檔案

入口檔：index.html
設定檔：AGENTS.md、.gitignore
部署位置：GitHub Pages

## 安全與資料規則

- 不要把 API key、token、密碼寫進 repo
- 不要 commit `.env`、`.env.*`、`.codex/`、`.claude/`、credentials 或 secrets
- Firebase 前端 config 可以公開；Admin 憑證不可以公開
- 不要儲存學生姓名；正式資料只用座號與班級代號

## 不要做

- 不要把每日進度寫進 AGENTS.md
- 不要自動納入無關 git 變更
- 不要覆蓋 Obsidian 駕駛艙的既有紀錄
