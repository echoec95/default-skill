# RedBoot 與 Flash 工具使用筆記

## 1. 執行前環境檢查
- **PowerShell 版本**：需 Windows PowerShell 5.0 以上（`redboot.psm1` 設定 `#Requires -Version 5.0`）。
- **執行原則（ExecutionPolicy）**：若無法執行 `.ps1`，先雙擊 `flash_tools_9000s12\設定允許執行.bat`（將 `CurrentUser` 設為 `Bypass`）。
- **串列埠（COM Port）**：
  - 確認 USB-to-Serial 驅動正常（例如 `COM9`：`USB Serial Port (COM9)`，115200 / 8N1 / None）。
  - **執行腳本前必須關閉 Tera Term 等終端機程式**，否則會出現 `Access to the port 'COM9' is denied.` 錯誤。
  - 設備先**不要上電**，等腳本提示再重新上電。

---

## 2. 常用工具對照（`flash_tools_9000s12`）

| 檔案 | 用途 |
| --- | --- |
| `fix-fis-layout.bat` / `.ps1` | 檢查並修復設備 FIS 佈局、檢查 RedBoot 版本與 Boot script |
| `upgrade-firmware.bat` / `.ps1` | 上傳並燒錄 release 版韌體映像檔（升級韌體） |
| `run-standalone.bat` / `.ps1` | 使用 XMODEM 將 standalone 韌體上傳至記憶體執行 |
| `init-syslog.bat` / `.ps1` | 清除並初始化 `syslog` 分區 |
| `upload-fis.ps1` | 上傳檔案並寫入指定 FIS 分區（`managed` / `RedBoot`） |

---

## 3. 在 PowerShell 執行並保存 Log

直接雙擊 `.bat` 結束後按任意鍵視窗會關閉；若要完整保留畫面與輸出紀錄，建議用 PowerShell 執行並搭配 `Start-Transcript`：

```powershell
cd D:\Gemini\flashtool\flash_tools_9000s12
Start-Transcript -Path .\fix-fis-layout.log
.\fix-fis-layout.ps1 -ComPort COM9
Stop-Transcript
```

---

## 4. 檢查項目與結果判讀（以 `IGS-9084GP-LA` 為例）

- **RedBoot 版本**：確認為 `S12.02`（64MB Flash 佈局）。
- **FIS 分區大小檢查**：
  - `managed`：`0x00C00000`
  - `managed.bk`：`0x00C00000`
  - `syslog`：`0x02000000`
  - 出現 `[成功] FIS 佈局檢查通過。` 即表示分區正常。
- **Firmware 檔頭**：確認以 GZIP 格式封裝（`1F 8B 08`），可從輸出辨識目前燒錄的韌體檔名（如 `IGS-9084GP-LA_S12.168_V1.00.bin`）。
- **Boot script 檢查（`fconfig -l`）**：
  - `fis load -d managed`：開機時從 `managed` 分區解壓並載入主韌體至記憶體。
  - `go`：載入完成後啟動執行韌體。
  - 作用：確保設備每次上電會自動進入系統，不會停在 `RedBoot>` 提示字元。
- **完成後動作**：看到 `[成功] 串列埠已關閉` 並結束腳本後，將設備**斷電再重新上電**即可正常開機；之後才可重新開啟 Tera Term 連線 `COM9`。
