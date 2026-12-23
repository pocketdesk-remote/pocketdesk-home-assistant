<p align="center"><img src="images/banner-en.png" width="100%" alt="A phone showing a home dashboard, connected to a house over an encrypted line"></p>

<h1 align="center">PocketDesk Remote for Home Assistant</h1>

<p align="center"><a href="#install">Install</a> &nbsp;·&nbsp; <a href="#cost">Cost</a> &nbsp;·&nbsp; <a href="#help">Help</a> &nbsp;·&nbsp; <a href="https://pocketdesk.cc/en/">Website</a> &nbsp;·&nbsp; <a href="https://pocketdesk.cc/en/download/">Download</a></p>
<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.zh-TW.md">繁體中文</a></p>

Open your own Home Assistant from your phone or tablet when you’re away from home. This is the app you install in Home Assistant itself (formerly called an add-on; “PocketDesk in Home Assistant” on this page).

## Install

**[Add to my Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fpocketdesk-remote%2Fpocketdesk-home-assistant)**, or copy this address:

```text
https://github.com/pocketdesk-remote/pocketdesk-home-assistant
```

1. **Add the repository.** Use the link above. Or go to **Settings > Apps > Install app**, choose **Repositories** from the top-right menu, paste the address and select **Add**.
2. **Install and start.** Find **PocketDesk Remote**, select **Install** and **Start**, then turn on **Show in sidebar**.
3. **Pair your phone.** Open **PocketDesk** in the sidebar. On a new install, select **Enter Name…** and name this Home Assistant (up to 32 characters). Then, in PocketDesk Remote on your phone, add a **Connect** connection and enter the pairing code (or scan the QR code).
4. **Allow it.** Back in Home Assistant, choose how long and select **Allow** within 2 minutes. Then sign in with your own Home Assistant account.

You need Home Assistant OS (with Supervisor 2026.10.4 or later) on a 64-bit Intel/AMD (amd64) or 64-bit ARM (aarch64) machine, an administrator account in Home Assistant, and an iPhone, iPad or Android device with PocketDesk Remote 1.3.0 or later.

<p align="center">
  <a href="https://apps.apple.com/app/pocketdesk-remote/id6836139313"><img src="images/badges/app-store.svg" height="48" alt="Download on the App Store"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=io.github.lwho.pocketdesk"><img src="images/badges/google-play.png" height="48" alt="Get it on Google Play"></a>
</p>

<details>
<summary><b>Allowing a phone</b></summary>

- **Just this once**: ends when this session ends.
- **Today**: until the end of today, then you’re asked again.
- **Always allow this device**: you aren’t asked again. Choose this for your own phone, so it also works when nobody is at home.
- Each phone or tablet pairs once. From then on, open PocketDesk Remote and tap this connection.
- Only allow phones you trust. To Home Assistant, a phone connected through PocketDesk counts as being on your home network. Webhooks that only accept the local network also work from that phone, without a sign-in.

</details>

<details>
<summary><b>The PocketDesk page in Home Assistant</b></summary>

- **Name**: you name this Home Assistant yourself (up to 32 characters). A new install needs a name before anyone can connect. If you updated from an earlier version, it’s **Home Assistant** until you change it. Phones show this name. Changing it doesn’t disconnect anyone; phones that are already paired keep the old name.
- **Language and appearance**: under **General**, choose **Language** (**System**, or one of 9 languages) and **Appearance** (**System**, **Light** or **Dark**). The change applies at once.
- **Current connections**: see whether each one is **LAN**, **Direct** or **Relay**, that it’s **Encrypted**, and how long it has been connected.
- **Your plan**: under **Connect plan**, see the last four characters of your unlock code, the computers activated and this month’s relay usage. Details are in [the documentation](pocketdesk/DOCS.md#the-pocketdesk-page).

</details>

<details>
<summary><b>If you get stuck</b></summary>

- **PocketDesk Remote isn’t in the app store.** Check that the address in step 1 is in the list, then reload the page. It only appears on 64-bit systems.
- **It doesn’t start.** Update Home Assistant, then start it again. If it still doesn’t start, open its **Log** and email us what it says, without pairing codes or passwords.
- **The phone says it can’t find the pairing code or the other side isn’t online.** Check that PocketDesk is running, that **Allow connections** is on, and that your home is online. Then enter the code again.
- **No request appears in Home Assistant.** Keep the PocketDesk page open and pair again from your phone. A request ends after 2 minutes.

</details>

> [!NOTE]
> **Free to use, with no account to create.** At home, or whenever your phone can connect directly, there’s no time limit. Only connections relayed through our servers have time, speed and daily limits. For free, **one phone or tablet can be connected at a time**. You can pair as many as you like: when one disconnects, the next can connect. A Connect plan lets several connect at the same time.

## How it looks

<p align="center"><img src="images/screens-en.png" width="100%" alt="Three steps: enter the pairing code, allow your phone, open your dashboard"></p>
<p align="center"><sub>Sample data. The dashboard on the right is an illustration.</sub></p>

## Highlights

| **No router setup** | **End-to-end encrypted** | **You decide who gets in** |
|:---|:---|:---|
| No port forwarding, no fixed IP address, no domain name. | We can’t read what you see or do, even when it’s relayed. | Each phone pairs once, and you allow it in Home Assistant. |
| **Your own sign-in** | **iPhone, iPad and Android** | **Your computers, too** |
| Everyone uses their own Home Assistant account, with two-factor authentication. | One app for phones and tablets. | The same app connects to Mac, Windows and Linux computers. |

## Cost

PocketDesk Remote is free to download, and PocketDesk in Home Assistant is free to install.

| | Without a Connect plan | With a Connect plan |
|---|---|---|
| Same home network, or a direct connection | Free, no time limit | No time limit |
| Relayed through PocketDesk’s servers, when a direct connection isn’t possible | Time, speed and daily limits | These limits don’t apply; your plan’s data allowance does |
| Devices connected at the same time | One at a time | Several at the same time |
| Unattended password | No | Yes |

One Home Assistant counts as one computer on a Connect plan. For current limits and plans: [Learn about Connect](https://pocketdesk.cc/en/connect/). On iPhone, iPad and Android, an ad may appear after you disconnect, never on top of Home Assistant.

## More details

<details>
<summary><b>Signing in</b></summary>

- Everyone sees Home Assistant’s own sign-in page and uses their own Home Assistant account, including two-factor authentication. PocketDesk never fills in or stores Home Assistant user names or passwords.
- Accounts set to **Local access only** can also sign in through PocketDesk. They still need their password, and the phone must have been paired and approved.
- If Home Assistant uses the trusted networks sign-in and its range covers all loopback addresses, PocketDesk doesn’t open it, because anyone connecting could get in without a password.

</details>

<details>
<summary><b>Privacy</b></summary>

- What you see and do in Home Assistant is end-to-end encrypted between your phone and your Home Assistant, even when it’s relayed. We can’t read it.
- Our servers help the two sides find each other. For that they process device identifiers, the name you give this Home Assistant, the processor type of its machine, the PocketDesk version, connection records (such as times and how much data was relayed) and IP addresses. Details are in the [privacy policy](https://pocketdesk.cc/en/privacy/).
- PocketDesk in Home Assistant doesn’t ask for access to your Home Assistant configuration folder, and doesn’t ask for permission to manage other apps in Home Assistant.

</details>

<details>
<summary><b>Limits</b></summary>

- Removing PocketDesk in Home Assistant and installing it again makes it a **new** computer. You have to pair every phone again, and it takes up another place on your unlock code.
- Home Assistant’s first-time setup must be finished before you can connect.
- In PocketDesk Remote on your phone you can’t upload or download files, or use the microphone (including voice assistants).
- Home Assistant doesn’t open in the Mac, Windows, Linux or web versions of PocketDesk.
- Home Assistant Container isn’t supported, because it can’t install apps. Neither are 32-bit systems.
- The ARM version has been tested on ARM computers, but not yet on a Raspberry Pi or Home Assistant Green. If you run into a problem, write to support@pocketdesk.cc.

</details>

<details>
<summary><b>What else the app can do</b></summary>

The same app also connects to your computers:

| Connect to | How |
|---|---|
| Mac, Windows and Linux | **Connect**: install PocketDesk Remote from the [download page](https://pocketdesk.cc/en/download/) on the computer and pair with a code. No router setup. The Mac App Store and Microsoft Store versions can’t be connected to. |
| Windows and other computers with Remote Desktop | **RDP** |
| Mac, Linux and other computers with a VNC server | **VNC** |

More about it on [pocketdesk.cc](https://pocketdesk.cc/en/).

</details>

<details>
<summary><b>Is it open source?</b></summary>

No. This repository holds the public parts: settings, documentation and images. PocketDesk in Home Assistant is delivered as a ready-made container image, and its core isn’t open source. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

</details>

## Help

- Documentation: [setup and troubleshooting](pocketdesk/DOCS.md)
- Website: [pocketdesk.cc](https://pocketdesk.cc/en/)
- Email [support@pocketdesk.cc](mailto:support@pocketdesk.cc), in English or Chinese.
- Or [open an issue](https://github.com/pocketdesk-remote/pocketdesk-home-assistant/issues). Issues are public: **never post pairing codes, unlock codes, passwords or complete logs.**
- Found a security problem? Please email us instead of opening an issue.

---

> PocketDesk Remote is an independent product. It isn’t made, endorsed or supported by Home Assistant or the Open Home Foundation.

<sub>Home Assistant is a trademark of its owner and is used here only to say what this app is for. Apple, the Apple logo, App Store, iPhone, iPad and Mac are trademarks of Apple Inc., registered in the U.S. and other countries and regions. Google Play and the Google Play logo are trademarks of Google LLC. Other names belong to their owners.</sub>
