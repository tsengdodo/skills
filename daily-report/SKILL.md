---
name: daily-report
description: Generate a daily git activity summary for a repository - commits, files changed, and a plain-language recap of the work done today (or a given date). Use when the user asks for a daily report, standup summary, or "what did I do today" recap.
---

# Daily Report（每日報告）

產生某一天的 Git 活動摘要，範圍為目前所在的 repository（或使用者指定的其他 repo）。

## 步驟

1. **確認日期。** 預設為今天。若使用者指定日期或說「昨天」／某個星期幾，須先換算成絕對日期。
2. **確認 repo。** 預設為目前工作目錄所在的 repo；若使用者指定其他 repo／路徑，則一併納入。
3. **確認作者篩選條件。** 預設為目前的 git 使用者（`git config user.email` / `user.name`）。若使用者要求「所有人」或指定其他作者，則依需求調整。
4. **收集 commit**，例如：
   ```bash
   git log --since="<date> 00:00" --until="<date> 23:59:59" --author="<email>" \
     --pretty=format:'%h|%ad|%s' --date=format:'%H:%M'
   ```
5. **收集變更檔案／統計**（單一 commit 或整體彙整），例如：
   ```bash
   git log --since=... --until=... --author=... --stat
   ```
   或使用 `git diff --stat <first>^ <last>`（`<first>` 為當天第一個 commit，需從其父 commit 起算才會包含它本身的變更），以取得行數層級的摘要。
6. **詢問待辦事項。** 在整理最終摘要之前，主動詢問使用者「今天還有沒有尚未完成、要留到之後處理的待辦事項？」若使用者列出項目，將其原樣記錄下來（可條列多項），並整理進報告中獨立的「待辦事項」段落。若使用者明確表示沒有，則此段落可省略，不要自行編造待辦事項。
7. **以易讀的方式整理摘要**，依邏輯主題分組（新功能、修 bug、重構、文件等），而非單純列出原始 commit 訊息。並註明有變動的分支，以及是否有尚未 push 的內容（`git log --branches --not --remotes` 可查看尚未 push 的工作）。
8. 若該日期沒有任何 commit，請直接說明「當天沒有活動」，不可捏造內容；但仍要執行步驟 6 詢問待辦事項，因為待辦事項不依賴 commit 記錄。

## 輸出格式

- 簡短標題，包含日期與 repo 名稱。
- 依主題分組的條列式摘要。
- 「待辦事項」段落（若使用者有提供）——列出使用者回報、尚未完成的項目。
- 可選的「原始 commit 清單」（hash + 訊息）供參考，可摺疊呈現。
- 若使用者要求多個 repo，每個 repo 各自獨立一個區塊。

## 存檔機制

每次產生每日總結後，須將內容另存為 Markdown 檔案，流程如下：

1. **建立資料夾。** 在該 repo 的根目錄下建立 `dailyReport/` 資料夾（若已存在則略過）。
   ```bash
   mkdir -p "<repo-root>/dailyReport"
   ```
2. **寫入檔案。** 檔名以該次摘要的日期命名，格式為 `<repo-root>/dailyReport/<YYYY-MM-DD>.md`。內容與輸出給使用者的摘要一致（含標題、分組摘要、待辦事項、原始 commit 清單等）。同一天若重複產生，直接覆蓋既有檔案即可。
3. **確保不被版控追蹤。** 檢查該 repo 根目錄的 `.gitignore` 是否已包含 `dailyReport/`：
   - 若沒有 `.gitignore`，建立一個並加入 `dailyReport/`。
   - 若 `.gitignore` 存在但缺少這行，附加 `dailyReport/` 進去。
   - 若已包含則不動作。
   - 完成後**明確告知使用者**：`dailyReport/` 資料夾內容不會被追蹤、不會被 commit 或 push 到遠端。
4. 回覆使用者時，除了摘要內容本身，也附上這次寫入的檔案路徑，方便使用者知道存檔位置。

## 注意事項

- 絕對不可捏造 `git log` 輸出中不存在的 commit 或細節，待辦事項同樣只能記錄使用者實際回報的內容，不可自行想像或推測。
- 若 repo 中有與「今天工作」相關但尚未 commit 的變更，可另外列為「進行中、尚未 commit」——但不可算作已完成的工作。
- `dailyReport/` 資料夾僅為本機存檔用途，不應出現在 git 追蹤紀錄或推送到遠端 repository。
- 產生報告只做「記錄」，不做「處理」：看到待處理的事情（待辦、未驗證項目、發現的 bug、需要補的測試或文件等），一律只寫進報告，不要自行開始修改程式碼或檔案。除非使用者明確要求處理，才動手。
