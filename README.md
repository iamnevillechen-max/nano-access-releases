# DJI++（非官方）

原名 LensFlow、Nano Access。這是個人自用的第三方軟件，和 DJI 沒有關係。DJI、Osmo 和 Neo 是各自擁有者的商標。

[下載最新版](https://github.com/iamnevillechen-max/nano-access-releases/releases/latest/download/NanoAccess.apk) · [更新內容與校驗值](https://github.com/iamnevillechen-max/nano-access-releases/releases/latest)

Android 12 或以上。已安裝舊版可按「檢查更新」，毋須卸載。安裝包沿用 NanoAccess.apk。

NanoAccess-Hand.apk 是同一個軟件，多了一個無障礙服務，只在 DJI Fly 和 DJI Mimo 裡，把用戶示範過的按鈕再按一次。不需要這個功能就不用下載。有些手機會擋住要求這種權限的安裝包，所以分開放。

這個軟件讓使用讀屏的人也能操作 DJI Osmo Nano 相機和 DJI Neo 2 無人機。打開就是一個大按鈕「開始」，相機、無人機、手機鏡頭、麥克風和另外的安卓手機自己分工一起錄，按「結束」就收好。每個按鈕都有文字，狀態由手機讀出。

拍好的片可以自動傳到自己的 Mac，電腦用手機的熱點或者 USB 共享網絡也可以。看別的軟件或者鎖屏都會繼續，斷了就從斷的地方接着傳。電腦的收片程序是 [DJI-Desktop-Mac.zip](https://github.com/iamnevillechen-max/nano-access-releases/releases/latest/download/DJI-Desktop-Mac.zip)，裡面有說明。

刪除設備裡的原片不能復原。大部分功能只在模擬環境測試過。在真的設備上試過的有：連接 Osmo Nano、看畫面，和自動傳片到 Mac。無人機還沒有試過。第一次飛行請在空曠的地方，並請看得見的人在旁邊。

[歷史版本](https://github.com/iamnevillechen-max/nano-access-releases/releases) · [公開回報問題](https://github.com/iamnevillechen-max/nano-access-releases/issues/new?template=feedback.md)

公開回報請勿填寫配對碼、密碼、序號、位置或私人影像。

通訊參考以下 MIT 授權的項目：[Osmosis](https://github.com/KonradIT/osmosis)（[授權](Osmosis-LICENSE.txt)）、[Osmo Client](https://github.com/luisreysan/osmo-client)（[授權](Osmo-Client-LICENSE.txt)）、[dji-neo2-lan-client](https://github.com/smichea/dji-neo2-lan-client)（[授權](Neo2-Client-LICENSE.txt)）、[neo-control](https://github.com/lslv1243/neo-control)（[授權](Neo-Control-LICENSE.txt)）、[action-multicam-remote](https://github.com/dstrat28/action-multicam-remote)（[授權](Multicam-Remote-LICENSE.txt)）。

找人臉用 [YuNet](https://github.com/ShiqiYu/libfacedetection) 的網絡（[授權](YuNet-LICENSE.txt)）。「附近」的資料來自 © [OpenStreetMap](https://www.openstreetmap.org/copyright) 貢獻者（ODbL）。天氣來自 [Open-Meteo](https://open-meteo.com/)（CC BY 4.0）。
