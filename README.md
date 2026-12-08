# 我的 Obsidian 筆記庫

這個儲存庫是一個 **Obsidian Vault（筆記庫）**，也是 ChatGPT、Claude 和我的 Windows 共用的中間站。

```
ChatGPT 雲端 ──┐
               ├──⇅── GitHub: echoec95/default-skill
Claude 雲端 ───┤
               │
Windows（Obsidian App + Obsidian Git 外掛）
```

## 資料夾說明

| 資料夾 | 用途 |
|---|---|
| `00-收件匣/` | 新筆記、每日筆記先放這裡，之後再分類 |
| `01-筆記/` | 整理好的一般筆記 |
| `02-交換機測試/` | 交換機測試計畫、測試報告、排錯紀錄 |
| `03-AI提示詞/` | 常用的 AI 提示詞 |
| `Templates/` | 筆記範本（測試報告、每日筆記） |
| `Attachments/` | 圖片、截圖等附件 |

## 在 Windows 上開啟這個筆記庫

1. 安裝 Git 與 Obsidian（PowerShell）：
   ```powershell
   winget install --id Git.Git -e
   winget install --id Obsidian.Obsidian -e
   ```
2. 下載這個儲存庫（建議放在 Windows 路徑，不要放在 WSL 裡）：
   ```powershell
   cd $HOME
   git clone https://github.com/echoec95/default-skill.git
   ```
3. 打開 Obsidian → **Open folder as vault** → 選擇 `C:\Users\你的帳號\default-skill`
4. 設定 → 社群外掛 → 瀏覽 → 安裝並啟用 **Obsidian Git**，之後就能自動 pull／commit／push

## 驗收

- [ ] Obsidian 左側看得到上面六個資料夾
- [ ] 按 `Ctrl+P` → 「插入範本」，看得到「交換機測試報告」
- [ ] 新增一個筆記、push 之後，GitHub 網頁上看得到
- [ ] 請 Claude／ChatGPT 讀取這個筆記，內容一致

## 常見問題排查

| 現象 | 先查什麼 |
|---|---|
| Obsidian 看不到新檔案 | 有沒有先 `git pull` |
| GitHub 上看不到修改 | 有沒有 commit **而且** push |
| push 被拒絕（rejected） | 遠端有新版本：先 pull，再 push |
| 出現 conflict 衝突 | 兩邊同時改了同一個檔案：打開檔案，保留正確內容後再 commit |
| 中文檔名顯示成亂碼 | 執行 `git config --global core.quotepath false` |
