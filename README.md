# 楓星測謊助手 下載

只有**測謊自動作答**和**自動回覆**、不含掛機腳本的獨立小工具。

**v1.6.14 更新內容**｜[下載 ZIP](https://github.com/tiger0904/pikapang-guard-downloads/releases/download/V1.6.14/pikapang_guard_v1.6.14.zip)｜[SHA-256 校驗檔](https://github.com/tiger0904/pikapang-guard-downloads/releases/download/V1.6.14/pikapang_guard_v1.6.14.zip.sha256)｜[完整更新說明](https://github.com/tiger0904/pikapang-guard-downloads/releases/tag/V1.6.14)

與楓星懶人包 `v3.3.10` 同步推出，重點修復 **自動回覆頻繁誤判「玩家訊息已更新」跳過**（加入繁簡字形等價比對與名牌視覺覆核、送出前紅點短暫重疊與背景特效遮擋自動短重試並於日誌顯示具體跳過原因），以及 **測謊火眼答題超時與確認鈕動態定位切偏**（送圖逾時秒數向上取整對齊完整可用預算、單次輪詢加獨立逾時防跨境掉包卡死、純答題超時未扣點免重抓直接複用已組圖快重送，並修補確認鈕中央白字斷裂導致圖塊切小或點擊偏移）。已安裝 `v1.6.8`～`v1.6.13` 可直接使用「立即更新」一鍵升級；更早版本請下載本版 ZIP 至「授權與關於 → 用下載好的 zip 更新／修復…」套用一次。

請點上方「下載 ZIP」或到右邊的 **[Releases](https://github.com/tiger0904/pikapang-guard-downloads/releases/latest)** 下載最新版 zip，解壓後在 `pikapang_guard.exe` 上按右鍵 →「以系統管理員身分執行」。

- **Discord Bot 快速設定**：至 Discord Developer Portal 建立 Bot → 開啟 **MESSAGE CONTENT INTENT** → 複製 Token → 用 OAuth2 邀請進私人伺服器並開啟頻道權限 → 在測謊助手「自動回覆 → **Discord 手機提醒…**」填入 Token 與頻道 ID（建議一併填自己的 User ID 白名單）並按 **測試連線與發訊** 即可啟用。
- 遊戲畫面建議為 1280×720（啟動時自動調整），亦相容常見標準 16:9 解析度與小螢幕筆電自動降階。
- 不能與楓星懶人包同時開啟（懶人包已內建同樣的功能，且共用同一份授權串、金鑰、Discord 設定、角色名單與人設設定）。

作者：皮卡胖｜DC：pikapang.
