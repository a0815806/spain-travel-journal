# Spain Travel Journal — 零付費離線旅行網站

## 檔案
- `index.html`：旅行管理介面
- `manifest.json`：加入手機主畫面設定
- `service-worker.js`：快取網站程式，首次成功載入後支援離線開啟

## 功能
每日行程、票券／PDF／圖片附件、住宿地址與入住資料、地點與 Google Maps 分享連結、支出、待辦清單、緊急聯絡資料、封面照片、本機儲存、AES-GCM 加密手動備份／匯入。

## 費用與隱私
不使用付費 API、付費資料庫、追蹤服務或第三方登入；不要求信用卡、不設定自動扣款。旅行資料存在各自裝置的瀏覽器 IndexedDB，不會自動同步。網站網址不是私人登入頁面；GitHub Pages 提供網站程式，其他人打開網址不會看到你本機瀏覽器的資料。本機資料並非靜態加密，請使用手機鎖定，避免共用裝置輸入住宿密碼。瀏覽器資料可能被清除，請定期匯出加密備份。忘記備份密碼無法解密。

## GitHub Pages 免費部署
1. 使用免費 GitHub 帳戶建立 repository。
2. 將 ZIP 解壓，把三個檔案上傳至 repository 根目錄。
3. Settings → Pages → Build and deployment → Deploy from a branch；Branch 選 `main`，資料夾選 `/(root)`，按 Save。
4. 等 GitHub 顯示網址後，用手機開啟一次，然後選「加入主畫面」。
5. 在有網路時先載入一次，稍候 Service Worker 安裝完成，再測試飛航模式。
6. 新增資料後，到「備份設定」下載加密檔。將備份檔存到手機檔案或你自己的雲端硬碟；雲端硬碟僅作手動存放，不是自動同步。

注意：GitHub Pages 的 repository／Pages 可用方案可能依帳戶和當下 GitHub 政策而異。最直覺的免費 Pages 部署通常使用 public repository；公開的是網站程式，不是裝置內資料。此版本不包含使用者登入系統。
