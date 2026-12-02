# 🏸 羽球雙打配對

羽毛球雙打自動配對網頁 App。用貪婪加權演算法,平衡每個人的上場次數、休息、搭檔與對手多樣性。

## 兩種模式

**單面網模式** — 一次預先排好整場賽程表,適合只有一面網、大家輪流上場。

- 一次產生多輪賽程表
- 公平輪數建議(🎯 按鈕循環 1~4 倍)
- 「每個人都當過隊友」所需輪數估算
- 可切換是否顯示每輪休息名單

**多面網模式** — 即時派場,解決各面網不會同時打完的問題。

- 每面網獨立操作:打完按一下就自動排下一場
- 只從「當下沒在場上的人」挑人,絕不會排到還在別網比賽的人
- 等待名單顯示每個人等了幾場、共打幾場
- 可「只結束」暫停某面網,或「🎲 重抽」重新配對(不計入場數)
- 場地數調小時,進行中的比賽會保留到打完才移除

## 共通功能

- **多機即時同步**（透過 Firebase Realtime Database，免費 Spark 方案即可）
  - 房號／分享連結加入，兩台以上手機即時雙向同步場地進度
  - 支援 **觀看模式（唯讀）** 連結，方便丟到 LINE 群組讓大家查看即時場次
  - 內建版本號交易鎖，防止兩台手機同時按「打完了」互相覆蓋
- 玩家名單管理(可暫停/恢復;貼上多行名字可批次加入)
- 一鍵複製文字貼到 LINE
- 資料自動存於瀏覽器(localStorage)
- PWA:可加到手機主畫面、離線使用

## 設定多機即時同步（3 分鐘免費完成）

單機使用不需要任何設定；若要啟用多機即時同步，只需建立一個免費的 Firebase Realtime Database（不需要綁定信用卡）：

1. 前往 [Firebase Console](https://console.firebase.google.com/)，登入 Google 帳號後點「建立專案」。
2. 左側選單進入 **Build → Realtime Database**，點「Create Database」。
3. 位置選 **Singapore (`asia-southeast1`)**（延遲最低），安全規則先選「Test mode」建立。
4. 複製資料庫頂端顯示的網址（例如 `https://你的專案-default-rtdb.asia-southeast1.firebasedatabase.app`）。
5. 切到 Realtime Database 的 **Rules（規則）** 分頁，貼上以下規則並按「Publish」發布（避免 30 天後過期，同時限制只允許讀寫 `rooms` 與單筆大小）：
   ```json
   {
     "rules": {
       "rooms": {
         "$roomId": {
           ".read": true,
           ".write": "newData.hasChildren(['rev', 'payload']) && newData.child('rev').isNumber() && newData.child('payload').isString() && newData.child('payload').val().length < 200000"
         }
       }
     }
   }
   ```
6. **填入網址**（二選一）：
   - **推薦（所有人開網頁就能直接用）**：打開 `index.html`，找到 `FIREBASE_CONFIG`，把網址填入 `databaseURL: "https://..."` 後推上 GitHub。
   - **本機測試用**：直接點網頁上「🔄 多機即時同步 → ⚙️ Firebase 同步設定」貼上網址並按儲存。

## 使用

單一 `index.html`,無相依套件。直接用瀏覽器開,或部署到任何靜態網站託管(如 GitHub Pages)。
