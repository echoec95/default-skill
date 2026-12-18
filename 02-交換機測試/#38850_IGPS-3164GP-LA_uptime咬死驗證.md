# #38850 IGPS-3164GP-LA 系統 Uptime 咬死驗證紀錄

- **測試日期**：2026-12-16 ～ 2026-12-17
- **測試機種**：`IGPS-3164GP-LA`（晶片：`RTL8382M` / `RTL838x` 系列）
- **測試韌體**：`IGPS-3164GP-LA_v3.119_20261202.bin`（`Firmware v1.00` / `Kernel v3.119`）
- **對應單號**：`#38850`、`#38849`、關聯單 `#38858`
- **總驗證結論**：**ALL PASS**

---

## 1. 問題根因
* 舊版（如 `v3.114` / `v3.116`）在 Realtek 平台底層 32-bit 毫秒計時器（`get_timer()`）跑滿 `0xFFFFFFFF ms` 時，`cticks` 在 `429,496,729`（`0x19999999`，約 **49 天 17 小時 2 分 46 秒**）提早回繞，造成系統 Timer 停止計數，導致 Uptime 咬死、無法 Software Reboot 及即時協定封包異常。
* `v3.119` 已修正此時間點，並內建兩組快速驗證 Debug 指令：`test ms [sec]`（49.7 天）與 `test tick [sec]`（497 天）。

---

## 2. 測試方法與結果

### A. 臨界點 49.7 天回繞（`test ms 10`）— PASS
* **測試方法**：於 Debug CLI（Level 2）執行 `test ms 10` 將 `ms counter` 快轉至 `0xFFFFFFFF ms`（`cticks 0x19999999` ≒ 49.71 天）前 10 秒，觀察跨過回繞點前後 `uptime` 與系統時間是否咬死，並同步以每秒 1 次 Ping 驗證資料面是否中斷。
* **測試結果**：
  * `test ms 10`：`now ms=00023866 / cticks=000038d7` → `after ms=ffffd8ef / cticks=199995b1`
  * 等待 14 秒跨越 `0x19999999` 後：`now ms=0000131e / cticks=19999b83`，`uptime=4294971` 秒
  * `switch> uptime`：`49 day(s), 17:3:1` → `49 day(s), 17:3:6`（持續遞增，未咬死）
  * `show systemclock`：`Feb 19 17:03:08`（系統時間同步跟進）
  * **Ping**：`32 / 32 OK`（0% 掉包，延遲 1～3 ms）
  * **Web UI**：兩次重新整理顯示 `49d 17h 5m 21s` → `49d 17h 7m 3s`

### B. 臨界點 497 天回繞（`test tick 10`）— PASS
* **測試方法**：於 Debug CLI（Level 2）連續執行 `test tick 10`（共 3 次至顯示 `ready`）將 `cticks` 快轉至 `0xFFFFFFFF`（≒ 497.10 天）前 10 秒，觀察回繞瞬間系統 Timer、`uptime` 與 `systime`，同步每秒 Ping 驗證。
* **測試結果**：
  * `test tick 10` 推進：`cticks=3335fc12` → `a335fc12` → `fffffc18 (ready)`
  * 等待 14 秒跨越 `0xFFFFFFFF` 後：`cticks=000001eb` → `00000438`，`uptime=42949676` → `42949682` 秒
  * `switch> uptime`：`497 day(s), 2:28:6` → `497 day(s), 2:28:11`
  * `show systemclock`：`2028-01-18T08:40:40`
  * **Ping**：`36 / 36 OK`（0% 掉包，延遲 1～3 ms）
  * **Web UI**：`497d 2h 34m 23s` → `497d 2h 35m 35s`

### C. 回繞後隔夜長燒穩定度（約 18 小時）— PASS
* **觀察區間**：2026-12-16 16:51 ～ 2026-12-17 10:47（跨過 497 天後不重開機連續運作約 18 小時）
* **測試結果**：
  * `uptime`：`497d 2:28:11` → `497d 20:20:04`（CLI）／`497 Day(s) 20 Hour(s) 20 Min(s) 8 Sec(s)`（Web UI）
  * `systime`：`2028-01-18 08:40:40` → `2028-01-19 02:37:29`（CLI）／`2028/1/19 上午2:38:03`（Web UI）
  * 無延遲性當機、無異常重開、雙邊計時完全同步。

### D. 附加驗證項目 — PASS
* **Software Reboot**：跨過回繞點後執行 `reload` 正常印出 `System Rebooting...` 並重啟歸零恢復運作。
* **關聯單 `#38858`（網頁操作防呆）**：更改 Switch IP 後於 `Factory Default` 取消兩個勾選按 `Reset`，正常跳轉手動 `System Reboot` 頁面，未發生當機自動重開。

---

## 3. 避坑與平台補充筆記
* **舊版沒有加速指令**：`v3.114` 等舊版無 `test ms` / `test tick` 指令；`test` 指令需在 `v3.119`（含以上）的 Debug Level 2 執行。
* **Web UI 確認技巧**：驗證 Uptime 必須重新整理主網頁至少兩次，避免前端 JS 自動加秒造成誤判。
* **晶片平台判斷**：可透過 `DEBUG> chipinfo` 或開機 Log（`Board: RTL838x` / `Chip 8382`）確認晶片家族。與 RD 確認：**IGS 與 IES 使用的晶片不同**，同晶片平台挑 1 台代表機驗證即可，IES 機種需另外抽測 1 台。
