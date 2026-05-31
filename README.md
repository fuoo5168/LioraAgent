# LioraAgent

LioraAgent 是一個自動化工作流工具專案，用來建立與管理教學或班級情境中的自動化流程。

## 工作模式

- 開始工作時說：「開工」
- 結束工作時說：「收工」
- 初始化或補齊專案設定時說：「新專案初始化」

固定規則記在 `AGENTS.md`。進度、下一步與踩坑紀錄記在 Obsidian：

```text
LioraAgent/專案工作流程.md
```

## 技術與服務

- GitHub repo: https://github.com/fuoo5168/LioraAgent
- 部署目標：GitHub Pages
- Firebase project id: `lioraagent`

## 安全原則

- 不提交 `.env`、token、API key、密碼或 Admin 憑證
- 若未來涉及學生資料，只存班級代號與座號，不存真名
