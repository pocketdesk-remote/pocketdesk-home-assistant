# PocketDesk Remote

[繁體中文](#繁體中文)

This is PocketDesk for Home Assistant: an app you install in Home Assistant itself (formerly called an add-on). With it, you can open this Home Assistant from PocketDesk Remote on your iPhone, iPad or Android device. On this page, “PocketDesk in Home Assistant” means the app you install in Home Assistant. PocketDesk Remote is an independent product, not an official Home Assistant product.

**Free to use, with no account to create.** At home, or whenever your phone can connect directly, there’s no time limit. Only connections relayed through our servers have time, speed and daily limits. For free, **one phone or tablet can be connected at a time**. You can pair as many as you like: when one disconnects, the next can connect. A Connect plan lets several connect at the same time.

Website: [pocketdesk.cc](https://pocketdesk.cc/en/) · [Download](https://pocketdesk.cc/en/download/) · [Connect](https://pocketdesk.cc/en/connect/) · [Privacy](https://pocketdesk.cc/en/privacy/)

## Install, step by step

Do one step at a time, in this order. Each step tells you what you should see before you go on.

**Before you start**, you need Home Assistant OS (with Supervisor 2026.10.4 or later) on a 64-bit Intel/AMD (amd64) or 64-bit ARM (aarch64) machine, an administrator account in Home Assistant, and an iPhone, iPad or Android device with PocketDesk Remote 1.3.0 or later.

The ARM version has been tested on ARM computers, but not yet on a Raspberry Pi or Home Assistant Green. If you run into a problem, write to support@pocketdesk.cc.

1. **Update Home Assistant.** Go to **Settings > System > Updates** and install any update for Home Assistant.

   You should see: no Home Assistant updates waiting.
2. **Get the app on your phone.** Install PocketDesk Remote from the [download page](https://pocketdesk.cc/en/download/).

   You should see: PocketDesk Remote on your phone.
3. **Add this source.** In Home Assistant, go to **Settings > Apps > Install app**. Open the menu at the top right, choose **Repositories**, paste the address below and select **Add**.

   ```text
   https://github.com/pocketdesk-remote/pocketdesk-home-assistant
   ```

   You can also [open the “Add app repository” window directly](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fpocketdesk-remote%2Fpocketdesk-home-assistant).

   You should see: the address in the list.
4. **Install it.** Find **PocketDesk Remote** in the app store, open it and select **Install**.

   You should see: a **Start** button when it’s installed.
5. **Start it.** Select **Start**, then turn on **Show in sidebar**.

   You should see: **PocketDesk** in the sidebar.
6. **Open PocketDesk in the sidebar.** Keep this page open for the next steps.

   You should see: **This Home Assistant**. On a new install, it also says **Enter a name before anyone can connect.**
7. **Name this Home Assistant.** Select **Enter Name…**, type a name of up to 32 characters and save it. Phones show this name.

   You should see: a 12-digit pairing code. If the digits are hidden, select the eye icon.
8. **Add the connection on your phone.** In PocketDesk Remote, add a connection, choose **Connect**, enter the pairing code (or scan the QR code) and tap **Pair**.

   You should see: a message on your phone asking you to allow it on the other side.
9. **Allow your phone in Home Assistant.** Your phone’s name appears on the PocketDesk page. Do this within 2 minutes. Choose how long, then select **Allow**:
   - **Just this once**: ends when this session ends.
   - **Today**: until the end of today, then you’re asked again.
   - **Always allow this device**: you aren’t asked again. Choose this for your own phone, so it also works when nobody is at home.

   You should see: Home Assistant opening on your phone.
10. **Sign in** with your own Home Assistant account.

   You should see: your dashboard.

**From then on**, open PocketDesk Remote and tap this connection. Each phone or tablet pairs once.

### If you get stuck

- **PocketDesk Remote isn’t in the app store.** Check that the address in step 3 is in the list, then reload the page. It only appears on 64-bit systems.
- **It doesn’t start.** Update Home Assistant, then start it again. If it still doesn’t start, open its **Log** and email us what it says, without pairing codes or passwords.
- **The phone says it can’t find the pairing code or the other side isn’t online.** Check that PocketDesk is running, that **Allow connections** is on, and that your home is online. Then enter the code again.
- **No request appears in Home Assistant.** Keep the PocketDesk page open and pair again from your phone. A request ends after 2 minutes.

## The PocketDesk page

**Language and appearance.** Under **General**, choose **Language**: **System**, or one of 9 languages (English, 繁體中文, 简体中文, 日本語, 한국어, Español, Français, Italiano, Português (Brasil)). Choose **Appearance**: **System**, **Light** or **Dark**. The change applies at once and is remembered by that browser.

**Name.** You name this Home Assistant yourself, with up to 32 characters. A new install needs a name before anyone can connect. To change it later, select **Name** under **General**. The name is what phones show. Changing it doesn’t disconnect anyone, but phones that are already paired keep the old name.

**Pairing a phone.** A pairing request reminds you to only allow yourself or someone you trust. If someone calls and asks you to read out a pairing code, it’s usually a scam.

**Current connections.** Each one shows whether it’s **LAN**, **Direct** or **Relay**, that it’s **Encrypted**, and how long it has been connected. **Disconnect** ends it. If you opened the page from the phone app, you’re asked to confirm first, because you may be disconnecting the phone you’re using.

**Your plan.** With a Connect plan, **Connect plan** can show **Unlock code** (only the last four characters), **Systems activated** (how many of the allowed computers are in use) and **Relay used this month**. A value that isn’t known isn’t shown. The last four characters only appear for a code entered on version 1.0.2 or later: if you entered yours before, select **Enter a New Unlock Code…** and enter the same code again. The plan section isn’t shown when you open the page from the phone app.

## Signing in

**Only allow phones you trust.** To Home Assistant, a phone connected through PocketDesk counts as being on your home network. Accounts set to **Local access only**, and webhooks that only accept the local network, also work from that phone. Those webhooks don’t need a sign-in.

**Do I need my Home Assistant password?** Yes. Pairing and approval only decide which devices may reach this Home Assistant. Everyone still signs in with their own account, and two-factor authentication works as usual. PocketDesk never fills in or stores Home Assistant user names or passwords.

**Can accounts limited to the local network sign in?** Yes. To Home Assistant, someone using PocketDesk counts as being on the local network, so accounts set to **Local access only** can sign in too. They still need their password, on a phone you have approved. If someone shouldn’t have access from outside, don’t approve their phone.

**What can people open?** Whatever their Home Assistant account allows. An administrator can open settings and the other apps in Home Assistant, as at home.

## When something doesn’t work

**The PocketDesk page doesn’t open.** This page opens through Home Assistant, so first check that Home Assistant itself opens. If it’s restarting, wait until it’s ready, then open the page again. If Home Assistant opens but this page still doesn’t, update Home Assistant to the latest version.

**The app says Home Assistant lets people in without a password.** Your Home Assistant uses the trusted networks sign-in, and its range covers all loopback addresses. For safety, PocketDesk doesn’t open it, and there is no setting to skip this. Make the range in `trusted_networks` smaller so it doesn’t cover all loopback addresses, then restart Home Assistant.

**Home Assistant blocked my phone.** Home Assistant doesn’t do this by default. It only happens after too many wrong passwords if an administrator turned on **Enable IP banning** in **Settings > System > Network**. Only that phone is blocked, and the ban doesn’t end by itself: remove its entry from `ip_bans.yaml`, then restart Home Assistant.

**The app says Home Assistant isn’t responding.** It may still be starting. Wait a moment and try again. If you’ve just installed Home Assistant, finish its first-time setup in a browser at home first.

**Another device is already connected.** Without a Connect plan, one phone or tablet can be connected at a time. Disconnect it, then try again. With a Connect plan, several can connect at the same time.

## Free use and Connect plans

- On your home network, and whenever your phone can reach your home directly, it’s free with no time limit.
- When a direct connection isn’t possible, PocketDesk’s servers relay the encrypted data. Without a Connect plan, this has time, speed and daily limits.
- With a Connect plan these limits don’t apply; your plan’s data allowance does. You can also set an unattended password. Enter your unlock code on the PocketDesk page in Home Assistant.
- One Home Assistant counts as one computer on your plan.

Current limits and plans: [Learn about Connect](https://pocketdesk.cc/en/connect/).

## Updating and removing

- **Updating** keeps your pairings and your plan. If you update from a version before 1.0.3, everything keeps working with the name **Home Assistant**, and you can change it.
- **Removing and reinstalling** makes this a new computer. You have to pair every phone again, and it takes up another place on your unlock code. If something isn’t working, restart PocketDesk in Home Assistant first.

## Backup and restore

- After you restore a Home Assistant backup, the connections on your phones are still there. Approve each phone once more on the PocketDesk page, and set the unattended password again if you use one.
- The backup contains this computer’s PocketDesk identity. Keep your backups encrypted, and don’t share them.
- Don’t restore the same backup to two machines and use both. They would share one identity, and a phone could reach the wrong one. When PocketDesk detects this, its page says that two Home Assistants are using the same identity and shows a **Reset Identity…** button, which you won’t see otherwise. Select it on one of them. Every phone that connects to that one has to be paired again, this can’t be undone, and it uses one more computer on a Connect plan.
- If you think someone else has a copy of your backup, select **Reset pairing code** on the PocketDesk page. The old identity stops working, every phone has to be paired again, and this can’t be undone. If you have a Connect plan, enter the same unlock code again afterward so a leaked backup can’t use your plan.
- If the page says two Home Assistants are using the same identity but you only have one, someone may have a copy of your backup. Select **Reset pairing code**, not **Reset Identity…**.

## Why it needs these permissions

- **Host network**: lets phones on the same network, or phones that can reach your home directly, connect without a relay.
- **Supervisor information**: used to read the port Home Assistant listens on and whether it uses HTTPS, the port of the PocketDesk page, the Home Assistant and Supervisor versions, and the time zone. It also turns on its own **Watchdog** once after installation, so that it restarts if it stops unexpectedly. You can turn that off at any time on its page in Home Assistant.
- **Administrator check**: when someone uses the PocketDesk page, Home Assistant tells it who is signed in and whether they are an administrator. Only administrators can use the page.

PocketDesk in Home Assistant doesn’t ask for your Home Assistant configuration folder, for the Home Assistant API, or for permission to manage other apps in Home Assistant.

## Limits

- Supervisor 2026.10.4 or later is required. Tested with Home Assistant OS 18.4 and Home Assistant Core 2026.12.3.
- Inside the app you can’t upload or download files, or use the microphone (including voice assistants).
- A Home Assistant that requires client certificates can’t be opened.
- Home Assistant doesn’t open in the Mac, Windows, Linux or web versions of PocketDesk.
- Only 64-bit systems (amd64 and aarch64) are supported.

## Help and license

Website: [pocketdesk.cc](https://pocketdesk.cc/en/). Email [support@pocketdesk.cc](mailto:support@pocketdesk.cc). In public places such as GitHub or forums, never post pairing codes, unlock codes, passwords or complete logs.

The core of PocketDesk in Home Assistant isn’t open source. See the LICENSE and THIRD_PARTY_NOTICES.md files in the repository.

---

# 繁體中文

這是裝在 Home Assistant 裡的應用程式（以前叫附加元件），讓你用 iPhone、iPad 或 Android 上的 PocketDesk Remote 打開這台 Home Assistant。下面寫的「Home Assistant 裡的 PocketDesk」，指的就是裝在 Home Assistant 裡的這一個。PocketDesk Remote 是獨立的產品，不是 Home Assistant 的官方產品。

**可以免費使用，不用註冊帳號。** 在家裡，或手機能直接連線時，不限時間；只有經過我們的伺服器轉送時，才有時間、速度與每日次數的限制。免費使用時，**同時只能連一支手機或平板**；可以配對很多支，前一支中斷後，下一支就能連。家人要同時使用，需要 Connect 方案。

官網：[pocketdesk.cc](https://pocketdesk.cc/) · [下載](https://pocketdesk.cc/download/) · [Connect](https://pocketdesk.cc/connect/) · [隱私權政策](https://pocketdesk.cc/privacy/)

## 安裝步驟

一次做一步，照順序做。每一步都寫了做完會看到什麼，看到了再做下一步。

**開始之前**，需要：64 位元 Intel／AMD（amd64）或 64 位元 ARM（aarch64）機器上的 Home Assistant OS（Supervisor 2026.10.4 以上）、Home Assistant 的管理員帳號，以及裝了 PocketDesk Remote 1.3.0 以上的 iPhone、iPad 或 Android 裝置。

ARM 版已在 ARM 電腦上測試過，但還沒有在 Raspberry Pi 或 Home Assistant Green 上實際試過；遇到問題請寫信到 support@pocketdesk.cc 告訴我們。

1. **更新 Home Assistant。** 打開**設定 > 系統 > 更新**，有 Home Assistant 的更新就先裝好。

   會看到：沒有等待中的 Home Assistant 更新。
2. **在手機安裝 App。** 從[下載頁](https://pocketdesk.cc/download/)安裝 PocketDesk Remote。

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

   會看到：**這台 Home Assistant**。新安裝時還會寫著**請先輸入名稱，才能讓別人連線。**
7. **幫這台 Home Assistant 取名稱。** 按**輸入名稱…**，輸入最多 32 個字的名稱後儲存。手機上顯示的就是這個名稱。

   會看到：12 位數字的配對碼。數字被遮住時，按眼睛圖示。
8. **在手機新增連線。** 打開 PocketDesk Remote，新增連線，選 **Connect**，輸入配對碼（或掃描 QR code），點**配對**。

   會看到：手機請你到另一邊按允許。
9. **在 Home Assistant 允許你的手機。** PocketDesk 那一頁會出現手機的名稱，請在 2 分鐘內完成。選好期限，再按**允許**：
   - **只有這一次**：這次連線結束就失效。
   - **今天**：到今天結束，之後會再問你。
   - **一直允許這台裝置**：之後不再問。自己的手機請選這個，家裡沒有人時也能連。

   會看到：手機開始打開 Home Assistant。
10. **登入。** 用你自己的 Home Assistant 帳號登入。

   會看到：你的儀表板。

**之後要用時**，打開 PocketDesk Remote，點這個連線就可以。每支手機或平板只要配對一次。

### 卡住的時候

- **應用程式商店裡找不到 PocketDesk Remote。** 確認步驟 3 的網址在清單裡，再重新整理頁面。只有 64 位元系統會出現。
- **啟動不了。** 先更新 Home Assistant，再啟動一次。還是不行的話，打開它的**日誌**，把內容寄給我們，請先拿掉配對碼與密碼。
- **手機說找不到配對碼，或對方不在線上。** 確認 PocketDesk 正在執行、**允許連線**是打開的，而且家裡能上網，再輸入一次配對碼。
- **Home Assistant 沒有出現請求。** 保持 PocketDesk 那一頁打開，從手機再配對一次。每個請求 2 分鐘後會結束。

## PocketDesk 頁

**語言與外觀。** 在**一般**選**語言**：**跟隨系統**，或 9 種語言之一（English、繁體中文、简体中文、日本語、한국어、Español、Français、Italiano、Português (Brasil)）。再選**外觀**：**跟隨系統**、**淺色**或**深色**。選了立刻套用，由這個瀏覽器記住。

**名稱。** 這台 Home Assistant 的名稱由你自己輸入，最多 32 個字。新安裝要先輸入名稱，才能讓別人連線。之後要改，到**一般**按**名稱**。手機上顯示的就是這個名稱。改名稱不會中斷連線，但已經配對的手機保留原本的名稱。

**配對手機。** 配對請求會提醒你只允許自己或你信任的人。有人打電話要你唸出配對碼，通常是詐騙。

**目前的連線。** 每個連線會寫出是**區網**、**直連**或**中繼**、**已加密**，以及連了多久。按**中斷連線**就會結束。從手機 App 打開這一頁時會先請你確認，因為你中斷的可能是正在用的這支手機。

**你的方案。** 有 Connect 方案時，**Connect 方案**可能列出**解鎖碼**（只有末四碼）、**已開通台數**（可開通的台數用掉幾台）與**本月中繼用量**。不知道的數值就不顯示。末四碼只有在 1.0.2 以上輸入的解鎖碼才會出現：之前就輸入過的，按**輸入新的解鎖碼…**，再輸入同一組。從手機 App 打開這一頁時沒有方案這一區。

## 登入

**只允許你信任的手機。** 經 PocketDesk 連線的手機，對 Home Assistant 來說等同在家裡的網路。設成**僅限本地存取**的帳號，以及只允許區域網路的 webhook，這支手機也能使用；這種 webhook 不需要登入。

**還要輸入 Home Assistant 的密碼嗎？** 要。配對與允許只決定哪些裝置可以連到這台 Home Assistant，每個人仍然用自己的帳號登入，兩步驟驗證也照常。PocketDesk 不代填、也不保存 Home Assistant 的帳號密碼。

**只能在本機網路登入的帳號可以用嗎？** 可以。對 Home Assistant 來說，經 PocketDesk 連進來的人算是在本機網路，所以設成**僅限本地存取**的帳號也能登入。他們仍然要輸入密碼，而且要用你允許過的手機。不想讓某個人從外面連進來，就不要允許他的手機。

**連進來的人看得到什麼？** 他的 Home Assistant 帳號看得到的都可以。管理員可以打開設定與 Home Assistant 的其他應用程式，和在家裡一樣。

## 遇到問題

**打不開 PocketDesk 那一頁。** 這一頁是經過 Home Assistant 打開的，請先確認 Home Assistant 本身能不能打開。Home Assistant 正在重新啟動的話，等它好了再打開。Home Assistant 打得開、這一頁還是打不開時，請把 Home Assistant 更新到最新版。

**App 說這台 Home Assistant 不用密碼就能登入。** 你的 Home Assistant 用了「信任的網路」登入，而且範圍涵蓋整段本機位址。為了安全，PocketDesk 不會打開它，也沒有可以略過的設定。請把 `trusted_networks` 的範圍改小，不要涵蓋整段本機位址，再重新啟動 Home Assistant。

**Home Assistant 封鎖了我的手機。** Home Assistant 預設不會封鎖。只有管理員在**設定 > 系統 > 網路**打開**啟用 IP 封鎖**後，輸錯密碼太多次才會這樣，而且只有那支手機被封鎖。封鎖不會自動解除：請從 `ip_bans.yaml` 刪掉那一筆，再重新啟動 Home Assistant。

**App 說 Home Assistant 沒有回應。** 它可能還在啟動，請稍等再試一次。如果剛裝好 Home Assistant，請先在家裡用瀏覽器完成初次設定。

**已經有另一支手機連著。** 沒有 Connect 方案時，同時只能連一支手機或平板。請先中斷那一支，再試一次。有 Connect 方案就能同時連多支。

## 免費使用與 Connect 方案

- 在家裡的網路，以及手機能直接連到家裡時，免費，不限時。
- 不能直接連線時，由 PocketDesk 的伺服器中繼加密的資料。沒有 Connect 方案時，有時間、速度與每日次數的限制。
- 有 Connect 方案就沒有這些限制，流量依方案的額度；還能設定無人值守密碼。解鎖碼在 Home Assistant 的 PocketDesk 頁輸入。
- 一台 Home Assistant 算方案的一台電腦。

目前的限制與方案：[了解 Connect](https://pocketdesk.cc/connect/)。

## 更新與移除

- **更新**：配對與方案都會保留。從 1.0.3 之前的版本更新時，一切照常運作，名稱是 **Home Assistant**，可以自己改。
- **移除再重新安裝**：會變成新的一台電腦，每支手機都要重新配對，解鎖碼也會多占一個名額。不正常時，請先到**設定 > 應用程式 > PocketDesk Remote**，按**重啟**。

## 備份與還原

- 還原 Home Assistant 的備份後，手機裡的連線都還在，但每支手機要在 PocketDesk 那一頁再允許一次；有用無人值守密碼的話，也要重新設定。
- 備份裡有這台電腦的 PocketDesk 身分，請加密保管，不要給別人。
- 不要把同一份備份還原到兩台機器同時使用。兩台會用同一個身分，手機可能連到另一台。PocketDesk 偵測到時，它的頁面會說明有兩台 Home Assistant 用同一個身分，並出現**重設身分…**按鈕（平常看不到）。請在其中一台按下去：連到那一台的手機都要重新配對，無法復原；有 Connect 方案的會多用一台。
- 懷疑備份外流時，在 PocketDesk 頁按**重設配對碼**。舊的身分會停用，每支手機都要重新配對，無法復原。有 Connect 方案的話，重設後請再輸入一次同一組解鎖碼，外流的備份就不能再用你的方案。
- 頁面說有兩台用同一個身分，但你只有一台 Home Assistant 時，可能是備份外流了。請按**重設配對碼**，不要按**重設身分…**。

## 為什麼需要這些權限

- **主機網路**：同一個網路的手機，或能直接連到家裡的手機，才能不經過中繼連線。
- **Supervisor 資訊**：用來讀取 Home Assistant 使用的連接埠與是否使用 HTTPS、PocketDesk 頁面的連接埠、Home Assistant 與 Supervisor 的版本，以及時區。安裝後第一次啟動時，還會打開自己的 **Watchdog**（意外停止時自動重新啟動）；你可以隨時在 Home Assistant 裡它的頁面關掉。
- **管理員確認**：使用 PocketDesk 頁面時，Home Assistant 會告訴它登入的是誰、是不是管理員。只有管理員能使用這一頁。

Home Assistant 裡的 PocketDesk 不要求 Home Assistant 的設定資料夾、Home Assistant API，也不要求管理 Home Assistant 其他應用程式的權限。

## 限制

- 需要 Supervisor 2026.10.4 以上；已在 Home Assistant OS 18.4、Core 2026.12.3 測試過。
- 在 App 裡不能上傳或下載檔案，也不能使用麥克風（包括語音助理）。
- 不能打開要求用戶端憑證的 Home Assistant。
- PocketDesk 的 Mac、Windows、Linux 版與網頁版不能打開 Home Assistant。
- 只支援 64 位元系統（amd64 與 aarch64）。

## 協助與授權

官網：[pocketdesk.cc](https://pocketdesk.cc/)。請寫信到 [support@pocketdesk.cc](mailto:support@pocketdesk.cc)。在 GitHub 或論壇等公開的地方，請不要貼上配對碼、解鎖碼、密碼或完整的記錄。

Home Assistant 裡的 PocketDesk 的核心不是開源，請看來源裡的 LICENSE 與 THIRD_PARTY_NOTICES.md。
