# 今晚吃什麼 · 餐廳輪盤（Dinner Roulette）

選擇困難救星 —— 轉一次輪盤，從附近的餐廳隨機抽一間。

本 repo 是 GitHub Pages 使用者站 `tsangtp.github.io`，同時是「今晚吃什麼 · 餐廳輪盤」的
官方入口頁，並託管 App 的支援與法律文件。

## 兩個版本

| | 網頁版 | App 版 |
|---|---|---|
| 網址 | <https://nearby-restaurant.pages.dev/> | <https://apps.apple.com/hk/app/id6819780356> |
| 安裝 | 免安裝、免註冊，瀏覽器開啟即用 | App Store 免費下載（香港區） |
| 語言 | 繁中／简中／英文／日文／韓文／西班牙文／法文，另有「跟隨系統」 | 繁體中文／簡體中文／英文 |
| 技術 | Flutter Web（CanvasKit），hash routing | Flutter iOS |

### 網頁版（Web App）

- **網址**：<https://nearby-restaurant.pages.dev/>
- 免安裝、免註冊，瀏覽器直接抽籤
- 8 種語言介面，右上角的語言與位置可直接切換
- 可選地圖上的地點作為抽籤圓心，或以裝置定位為準
- 結果頁可產生分享卡（含 QR code），扫码即可開啟網頁版
- 需要 network access 才能連到餐廳資料 proxy

### App 版（iOS App）

- **名稱**：今晚吃什麼 · 餐廳輪盤
- **App Store**：<https://apps.apple.com/hk/app/id6819780356>
- **Bundle ID**：`com.tsangtp.tableroulette`
- **App Store Connect App ID**：`6819780356`
- **價格**：免費。設定頁有三個**自願打賞**項目（HK$8／HK$28／HK$88），純屬支持，
  不解鎖任何功能，不打賞也可使用全部功能
- **上架地區**：香港
- **年齡分級**：4+
- **隱私**：不建立帳號；收藏、歷史與抽籤紀錄只存在裝置本機，不上傳伺服器

## 主要功能（兩版通用）

- 一鍵從附近 500 公尺～5 公里內隨機抽出一間餐廳
- 依距離、菜系、價位與營業狀態篩選後再抽籤
- 自訂輪盤：把口袋名單加進去自己抽
- 收藏愛店、翻看抽籤紀錄
- 關鍵字搜尋餐廳
- 一鍵在 Google 地圖開啟導航

## 本 repo 的內容

| 路徑 | 說明 |
|---|---|
| `index.html` | 官方入口頁：App Store 下載、網頁版入口、法律文件連結 |
| `nearby-restaurant-legal/` | 支援、私隱政策、服務條款（繁中／英文） |
| `app-ads.txt` | AdMob 驗證檔（必須放在根網域） |
| `robots.txt` | 搜尋引擎抓取規則 |

## 支援與法律文件

- 支援：<https://tsangtp.github.io/nearby-restaurant-legal/support.html>
- 私隱政策：<https://tsangtp.github.io/nearby-restaurant-legal/privacy.html>
- 服務條款：<https://tsangtp.github.io/nearby-restaurant-legal/terms.html>
- Marketing URL：<https://tsangtp.github.io/nearby-restaurant-legal/>

## 資料來源

餐廳名稱、地址、電話、評分與營業狀態由 Google 提供，依
[Google Maps Platform 條款](https://cloud.google.com/maps-platform/terms)使用。
實際營業時間與價格請以店家現場公告為準。
