# RE:FORM（938 團隊）

**RE:FORM** 是一款結合反向思維、限時陷阱與階段轉折的互動網頁遊戲（以 Google Apps Script + Google Sheets 為後端，已移除結業證書階段）。

## 完整流程

`Gate 大門` → `RebelIsland 反叛島` → `Index 反對遊戲（預備關 + 7 題輪抽 + 雙魔王關）` → `渡口交涉（「買路財」）` → `Rehab 感化院（5 關正向矯正特訓）` → `Leaderboard 排行榜（CRUD）`

## 專案目錄結構

```text
reform-github-repo/
├── README.md
├── .gitignore
├── appsscript.json
├── src/
│   ├── Code.gs
│   ├── Gate.html
│   ├── RebelIsland.html
│   ├── Index.html
│   └── Rehab.html
└── docs/
    ├── REFORM_Architecture.md
    └── uml/
        ├── diagrams/
        │   ├── 01_use_case_diagram.png
        │   ├── 02_class_diagram.png
        │   ├── 03_object_diagram.png
        │   ├── 04_activity_diagram.png
        │   ├── 05_sequence_diagram.png
        │   └── 06_communication_diagram.png
        ├── mermaid/
        └── plantuml/
```

## 上傳至 GitHub 指令

```bash
git init
git add .
git commit -m "feat: initialize RE:FORM repository with source code and UML diagrams"
git branch -M main
git remote add origin <你的_GITHUB_REPO_URL>
git push -u origin main
```

> **安全提醒**：請勿將真實的試算表 ID、API 金鑰或私人憑證寫死在程式碼中；敏感設定建議改存於 Google Apps Script `PropertiesService`。
