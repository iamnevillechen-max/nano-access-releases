# LensFlow

LensFlow 的目標是讓你自由選擇鏡頭、拍攝、分享和了解畫面。首款測試相機為 DJI Osmo Nano。本軟件由第三方獨立開發，原名 Nano Access。

[下載最新 Android 安裝包](https://github.com/iamnevillechen-max/nano-access-releases/releases/latest/download/NanoAccess.apk) · [歷史版本及校驗值](https://github.com/iamnevillechen-max/nano-access-releases/releases) · [公開回報問題](https://github.com/iamnevillechen-max/nano-access-releases/issues/new?template=feedback.md)

## 0.2.0 藍牙配對測試版

Android 12 或以上。舊版可以直接更新，安裝後圖示名稱為「LensFlow」。下載檔名保留 NanoAccess.apk 以便舊版檢查更新。

1. 新機先用 DJI Mimo 啟用，再關閉 Mimo。只開啟你想測試的相機。
2. 選「搜尋 Nano」，允許附近裝置權限。廣播只能辨認候選裝置。
3. 核對相機名稱尾碼，選「配對相機」及「開始配對」。如需批准，請核對手機和相機顯示的配對碼。不能確定時請停止。
4. 配對測試結束會斷開藍牙。已批准的相機可能記住手機。尚未提供 Wi-Fi 連接、拍攝、預覽、外接鏡頭分享或語音問答。真機及 TalkBack 完整驗收尚未完成。

## 更新與私隱

開啟時向 GitHub 查詢更新，發現新版會提示下載。觸控探索期間可在「版本更新」找到下載入口。由本人確認安裝。

搜尋結果只在本機記憶體內使用。開始配對後，手機會保存所選相機的本機代號、隨機識別碼及配對碼，配對時向該相機傳送識別碼與配對碼。可在 App 清除本機配對資料，相機端的記錄需另行管理。本版不取用相機 Wi-Fi 密碼或影像。GitHub 可收到更新及外部連結的正常網絡請求。回報頁公開，請勿填寫配對碼、序號、位置或私人影像。

通訊參考 [Osmosis](https://github.com/KonradIT/osmosis)（[MIT](Osmosis-LICENSE.txt)）及 [Osmo Client](https://github.com/luisreysan/osmo-client)（[MIT](Osmo-Client-LICENSE.txt)）。
