<p align="center"><img src="images/banner-zh.png" width="100%" alt="手機上的家庭儀表板，經過加密連線連到家裡"></p>

<h1 align="center">PocketDesk Remote for Home Assistant</h1>

<p align="center"><a href="#安裝步驟">安裝</a> &nbsp;·&nbsp; <a href="#費用">費用</a> &nbsp;·&nbsp; <a href="#需要協助">需要協助</a> &nbsp;·&nbsp; <a href="https://pocketdesk.cc/">官網</a> &nbsp;·&nbsp; <a href="https://pocketdesk.cc/download/">下載</a></p>
<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>繁體中文</b></p>

<p align="center">
  <a href="https://apps.apple.com/app/pocketdesk-remote/id6836139313"><img src="images/badges/app-store.svg" height="48" alt="在 App Store 下載"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=io.github.lwho.pocketdesk"><img src="images/badges/google-play.png" height="48" alt="在 Google Play 取得"></a>
</p>

> [!NOTE]
> **可以免費使用，不用註冊帳號。** 在家裡，或手機能直接連線時，不限時間；只有經過我們的伺服器轉送時，才有時間、速度與每日次數的限制。免費使用時，**同時只能連一支手機或平板**；可以配對很多支，前一支中斷後，下一支就能連。家人要同時使用，需要 Connect 方案。

> [!IMPORTANT]
> 需要 PocketDesk Remote 1.3.0 以上；iPhone 與 Android 的 1.3.0 正在準備上架。

人在外面時，用手機或平板打開家裡的 Home Assistant。這裡放的是裝在 Home Assistant 裡的應用程式（以前叫附加元件；下面寫成「Home Assistant 裡的 PocketDesk」），裝好之後就能從手機的 PocketDesk Remote 連回家。

## 特色

| **不用設定路由器** | **端對端加密** | **誰能連，由你決定** |
|:---|:---|:---|
| 不用開連接埠、不用固定 IP，也不用網域。 | 你看到的內容與操作，經過轉送時我們也看不到。 | 每支手機配對一次，還要你在 Home Assistant 允許。 |
| **用自己的帳號登入** | **iPhone、iPad 與 Android** | **也能連到電腦** |
| 每個人用自己的 Home Assistant 帳號，兩步驟驗證照常。 | 手機與平板都是同一個 App。 | 同一個 App 也能連到 Mac、Windows 與 Linux 電腦。 |

## 用起來的樣子

<p align="center"><img src="images/screens-zh.png" width="100%" alt="三個步驟：輸入配對碼、允許你的手機、打開儀表板"></p>
<p align="center"><sub>畫面是示範資料，右邊的儀表板是示意圖。</sub></p>

## 安裝步驟

一次做一步，照順序做。每一步都寫了做完會看到什麼，看到了再做下一步。

**開始之前**，需要：64 位元 Intel／AMD（amd64）或 64 位元 ARM（aarch64）機器上的 Home Assistant OS（Supervisor 2026.10.4 以上）、Home Assistant 的管理員帳號，以及裝了 PocketDesk Remote 1.3.0 以上的 iPhone、iPad 或 Android 裝置。

ARM 版已在 ARM 電腦上測試過，但還沒有在 Raspberry Pi 或 Home Assistant Green 上實際試過；遇到問題請寫信到 support@pocketdesk.cc 告訴我們。

1. **更新 Home Assistant。** 打開**設定 > 系統 > 更新**，有 Home Assistant 的更新就先裝好。

   會看到：沒有等待中的 Home Assistant 更新。
2. **在手機安裝 App。** 從這一頁的商店連結安裝 PocketDesk Remote。

   會看到：手機上有 PocketDesk Remote。
3. **加入這個來源。** 在 Home Assistant 打開**設定 > 應用程式 > 安裝應用程式**，從右上角的選單選**管理存放庫**，貼上下面的網址，按**新增**。

   ```text
   https://github.com/pocketdesk-remote/pocketdesk-home-assistant
   ```

   也可以[直接打開新增的畫面](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fpocketdesk-remote%2Fpocketdesk-home-assistant)。

   會看到：清單裡出現這個網址。
4. **安裝。** 在應用程式商店找到 **PocketDesk Remote**，點進去按**安裝**。

   會看到：裝好後出現**啟動**按鈕。
5. **啟動。** 按**啟動**，再打開**於側邊欄顯示**。

   會看到：側邊欄出現 **PocketDesk**。
6. **從側邊欄打開 PocketDesk。** 接下來的步驟，這一頁都要保持打開。

   會看到：**這台 Home Assistant**，和 12 位數字的配對碼。數字被遮住時，按眼睛圖示。
7. **在手機新增連線。** 打開 PocketDesk Remote，新增連線，選 **Connect**，輸入配對碼（或掃描 QR code），點**配對**。

   會看到：手機請你到另一邊按允許。
8. **在 Home Assistant 允許你的手機。** PocketDesk 那一頁會出現手機的名稱，請在 2 分鐘內完成。選好期限，再按**允許**：
   - **只有這一次**：這次連線結束就失效。
   - **今天**：到今天結束，之後會再問你。
   - **一直允許這台裝置**：之後不再問。自己的手機請選這個，家裡沒有人時也能連。

   會看到：手機開始打開 Home Assistant。
9. **登入。** 用你自己的 Home Assistant 帳號登入。

   會看到：你的儀表板。

**之後要用時**，打開 PocketDesk Remote，點這個連線就可以。每支手機或平板只要配對一次。

<details>
<summary><b>卡住的時候</b></summary>

- **應用程式商店裡找不到 PocketDesk Remote。** 確認步驟 3 的網址在清單裡，再重新整理頁面。只有 64 位元系統會出現。
- **啟動不了。** 先更新 Home Assistant，再啟動一次。還是不行的話，打開它的**日誌**，把內容寄給我們，請先拿掉配對碼與密碼。
- **手機說找不到配對碼，或對方不在線上。** 確認 PocketDesk 正在執行、**允許連線**是打開的，而且家裡能上網，再輸入一次配對碼。
- **Home Assistant 沒有出現請求。** 保持 PocketDesk 那一頁打開，從手機再配對一次。每個請求 2 分鐘後會結束。

</details>

## 費用

PocketDesk Remote 免費下載，Home Assistant 裡的 PocketDesk 也免費安裝。

| | 沒有 Connect 方案 | 有 Connect 方案 |
|---|---|---|
| 在家裡同一個網路，或能直接連線 | 免費，不限時 | 不限時 |
| 不能直接連線，由 PocketDesk 的伺服器中繼 | 有時間、速度與每日次數的限制 | 沒有這些限制，流量依方案的額度 |
| 同時連線的裝置 | 一次一支 | 可以同時連多支 |
| 無人值守密碼 | 沒有 | 有 |

一台 Home Assistant 算 Connect 方案的一台電腦。目前的限制與方案：[了解 Connect](https://pocketdesk.cc/connect/)。在 iPhone、iPad 與 Android 上，中斷連線後可能會出現廣告，不會蓋在 Home Assistant 上面。

## 其他說明

<details>
<summary><b>登入</b></summary>

- 每個人看到的都是 Home Assistant 自己的登入畫面，用自己的 Home Assistant 帳號登入，兩步驟驗證也照常。PocketDesk 不代填、也不保存 Home Assistant 的帳號密碼。
- 設成**僅限本地存取**（只能在本機網路登入）的帳號，經 PocketDesk 也能登入；仍然要輸入密碼，而且手機要先配對並得到允許。
- Home Assistant 用了「信任的網路」登入，而且範圍涵蓋整段本機位址時，PocketDesk 不會打開它，因為這樣連進來的人不用密碼就能登入。

</details>

<details>
<summary><b>隱私</b></summary>

- 你在 Home Assistant 看到的內容與操作，從手機到你的 Home Assistant 全程端對端加密，經過中繼時也一樣，我們看不到。
- 我們的伺服器幫兩邊找到對方，會處理裝置識別碼、Home Assistant 那台機器的名稱與處理器類型、PocketDesk 的版本、連線紀錄（例如時間與中繼用量）與 IP 位址，詳情見[隱私權政策](https://pocketdesk.cc/privacy/)。
- Home Assistant 裡的 PocketDesk 不要求讀取 Home Assistant 的設定資料夾，也不要求管理 Home Assistant 其他應用程式的權限。

</details>

<details>
<summary><b>限制</b></summary>

- 移除 Home Assistant 裡的 PocketDesk 再重新安裝，會變成**新的**一台電腦：每支手機都要重新配對，解鎖碼也會多占一個名額。
- 要先完成 Home Assistant 的初次設定，才能連線。
- 在手機的 PocketDesk Remote 裡不能上傳或下載檔案，也不能使用麥克風（包括語音助理）。
- PocketDesk 的 Mac、Windows、Linux 版與網頁版不能打開 Home Assistant。
- 不支援 Home Assistant Container（它不能安裝應用程式），也不支援 32 位元系統。

</details>

<details>
<summary><b>這個 App 還能做什麼</b></summary>

同一個 App 也能連到你的電腦：

| 連到 | 方式 |
|---|---|
| Mac、Windows、Linux | **Connect**：在電腦上安裝[下載頁](https://pocketdesk.cc/download/)的 PocketDesk Remote，用配對碼配對，不用設定路由器。Mac App Store 版與 Microsoft Store 版不能被連線 |
| Windows，以及其他支援遠端桌面的電腦 | **RDP** |
| Mac、Linux，以及其他有 VNC 伺服器的電腦 | **VNC** |

詳細介紹見 [pocketdesk.cc](https://pocketdesk.cc/)。

</details>

<details>
<summary><b>是開源的嗎？</b></summary>

不是。這裡放的是公開的部分：設定、說明與圖片。Home Assistant 裡的 PocketDesk 是做好的容器映像，核心不是開源。請看 [LICENSE](LICENSE) 與 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

</details>

## 需要協助

- [設定與疑難排解](pocketdesk/DOCS.md#繁體中文)
- 官網：[pocketdesk.cc](https://pocketdesk.cc/)
- 寫信到 [support@pocketdesk.cc](mailto:support@pocketdesk.cc)，中文或英文都可以。
- 或[回報問題](https://github.com/pocketdesk-remote/pocketdesk-home-assistant/issues)。這裡的內容所有人都看得到，**請不要貼上配對碼、解鎖碼、密碼或完整的記錄**。
- 發現安全問題時，請寫信給我們，不要公開回報。

---

> PocketDesk Remote 是獨立的產品，不是 Home Assistant 或 Open Home Foundation 的官方產品，也沒有得到它們的認可或支援。

<sub>Home Assistant is a trademark of its owner and is used here only to say what this app is for. Apple, the Apple logo, App Store, iPhone, iPad and Mac are trademarks of Apple Inc., registered in the U.S. and other countries and regions. Google Play and the Google Play logo are trademarks of Google LLC. Other names belong to their owners.</sub>
