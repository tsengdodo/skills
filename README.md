# My Claude Skills

這個資料夾收錄我自己設計、生成的 Claude Skills。每個 skill 都是一個獨立資料夾，內含 `SKILL.md`（以及必要的參考檔案），用來讓 Claude 在特定任務中依照固定流程與標準工作。

## 目的

- **集中管理**：把個人常用的工作流程整理成可重複使用的 skill，統一放在同一處維護與版本控制。
- **穩定產出**：將專業知識、步驟與品質標準寫進 skill，讓 Claude 每次都能以一致的方式完成任務。
- **方便分享**：可以直接複製資料夾或透過 Git 分享給其他人使用。

## 使用方式

### 1. 安裝 skill

將 skill 資料夾放到 Claude Code 會讀取的 skills 目錄：

- **個人全域使用**（所有專案皆可用）：`~/.claude/skills/<skill-name>/`
- **單一專案使用**：`<專案根目錄>/.claude/skills/<skill-name>/`

例如：

```bash
cp -r ats-resume-generator ~/.claude/skills/
```

若要在 Claude.ai 使用，可將 skill 資料夾壓縮成 zip，於 **Settings → Capabilities → Skills** 上傳。

### 2. 觸發 skill

- **自動觸發**：Claude 會依 `SKILL.md` 中 `description` 的描述判斷何時使用，只要以自然語言提出相關需求即可（例如：「幫我依這份 JD 改寫履歷」）。
- **手動指定**：在 Claude Code 中輸入 `/<skill-name>`（例如 `/ats-resume-generator`）直接呼叫。

### 3. 新增 skill

1. 在此資料夾建立新的子資料夾，名稱使用英文小寫與連字號（kebab-case）。
2. 在子資料夾中建立 `SKILL.md`，開頭需包含 frontmatter：

   ```markdown
   ---
   name: "my-skill-name"
   description: "說明這個 skill 做什麼、何時該使用。"
   ---
   ```

3. 撰寫 skill 的流程與規則，並將新 skill 補進下方的 Skill 清單表格。

## Skill 清單

| Skill 名稱 | 用途簡述 | 路徑 |
| --- | --- | --- |
| ats-resume-generator | 依目標職缺描述（JD）與真實經歷，逐步引導產出 ATS 友善、單欄純文字、不造假的客製化履歷 | [`ats-resume-generator/`](./ats-resume-generator/SKILL.md) |
| daily-report | 彙整指定日期（預設今天）的 Git 活動：commit、變更檔案，依主題整理成易讀的每日報告並詢問待辦事項，另存至 repo 的 `dailyReport/`（不納入版控） | [`daily-report/`](./daily-report/SKILL.md) |

## 資料夾結構

```
.
├── CLAUDE.md
├── README.md
├── ats-resume-generator/
│   └── SKILL.md
└── daily-report/
    └── SKILL.md
```
