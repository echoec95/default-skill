# Realtek 機種 Debug CLI 進入方式與 Timer 測試手法（SOP）

> 適用機種：`IES / IGS NEW 2000/3000` 系列（需 `Kernel v3.119` 含以上版本才有 `test ms` / `test tick` 指令）

---

## 一、如何進入 Debug CLI（Level 2）

1. 透過 Serial Console（Baud `115200`）連線，先用 **`admin`** 帳號登入（進入 `switch>`）。
2. 按下組合鍵 **`Ctrl + D`**。
3. 輸入 **Debug CLI 密碼**，按 Enter。
4. 提示字元變為 **`DEBUG>`** 即進入成功（可輸入 `?` 或 `help` 確認清單最下方有 `test` 指令）。

*(補充：若用 `forget` / `bypass` 登入只會進到 Level 1，僅有 `chipinfo`、`version`、`reboot` 等基本指令，沒有 `test` 指令。)*

---

## 二、快速判斷晶片平台

* **Debug CLI**：在 `DEBUG>` 輸入 `chipinfo` 或 `hwpinfo`。
* **開機 Log**：重開機時看 `Board:`（如 `RTL838x`）與 `MAC probe`（如 `Chip 8382`）。
* **原則**：IGS 與 IES 使用的晶片不同，同晶片平台抽測 1 台代表機即可（IES 需另抽測 1 台）。

---

## 三、Timer 回繞標準測試手法

> 建議測試時電腦端同步執行 `ping <設備IP> -t` 監控資料面是否中斷。

### 1. 臨界點 1：49.7 天 `ms timer` 回繞（`test ms 10`）
1. 在 `DEBUG>` 輸入：
   ```text
   test ms 10
   ```
   （將 `ms counter` 快轉至 `0xFFFFFFFF ms` ≒ `cticks 0x19999999` ≒ 49.71 天前 10 秒）
2. **等待 14～15 秒** 跨過回繞點。
3. 間隔 5 秒輸入兩次 **`test`**，確認 `ms` 已回繞至 `0000xxxx` 且 `cticks`、`uptime` 持續遞增。
4. 輸入 `quit` 登出，用 `admin` 登入：
   * 執行兩次 `uptime`（隔 5 秒），確認顯示 `49 day(s), 17:03:xx` 並持續往上加。
   * 執行 `enable` → `show systemclock`，確認系統時間正常推進。
   * **Web UI 驗證**：重新整理（F5）主網頁 **兩次**，確認 `System Uptime` 超過 `49d 17h 3m` 且真實遞增。

### 2. 臨界點 2：497 天 `cticks` 回繞（`test tick 10`）
1. 在 `DEBUG>` 連續輸入 **`test tick 10`**（每次最多推進 `0x70000000`，約需 **3 次**），直到畫面顯示：
   ```text
   ready, cticks wraps in 10 sec
   ```
2. **等待 14～15 秒** 跨過 `0xFFFFFFFF`（≒ 497.10 天）回繞點。
3. 間隔 5 秒輸入兩次 **`test`**，確認 `cticks` 自 `fffffc18` 順利回繞至 `0000xxxx` 並持續遞增。
4. 切回 `admin` 檢查兩次 `uptime`（`497 day(s), ...`）、`show systemclock` 與 Web UI 兩次重整，確認皆正常。

### 3. 軟重啟與收尾驗證
* 跨過回繞點後執行 `configure` → `reload`（或 Web `System Reboot`），確認能正常軟體重開機且 Uptime 歸零重計（不會像舊版無法軟重啟）。
* 建議可於 497 天回繞後**隔夜長燒（約 18 小時）**，再次核對 Web UI 與 CLI 的 `uptime` / `systemclock` 是否同步、無延遲性當機。
