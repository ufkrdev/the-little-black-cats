<p align="center">
  <img src="images/logo.png" alt="The Little Black Cats logo: a child holding a black cat" width="200">
</p>

<h1 align="center">the little black cats.</h1>

<p align="center">
  <strong>Every terminal you run, in one window, sorted by client.</strong><br>
  A desktop app for Mac, for running Claude Code and Codex across all your client work.
</p>

<p align="center">
  <a href="https://github.com/ufkrdev/the-little-black-cats/releases/latest/download/The-Little-Black-Cats-Mac.dmg"><strong>Download for Mac</strong></a> ·
  <a href="https://thelittleblackcats.dev">Website</a> ·
  <a href="#opening-it-the-first-time">How to open it</a>
</p>

<p align="center"><sub>Free to use · Apple chip (M1 or newer) · macOS 12 or later · 140 MB</sub></p>

<p align="center">
  <img src="images/overview.webp" alt="The app's overview: clients listed down the left with their terminals under them, and each client's terminals as small tiles" width="100%">
</p>

<p align="center"><sub>The app as it runs, with demo clients.</sub></p>

## What it is

If you work for several clients, you end up with a dozen loose terminal windows and no idea which one is waiting on you. The Little Black Cats puts them all in one place.

### One window, sorted by client

Add a client and point it at its folder. Every terminal you open for that client starts there, and they all sit in one sidebar.

<img src="images/client.webp" alt="One client open, with its terminals side by side in one window" width="100%">

### You see which one needs you

| Color | What it means |
| --- | --- |
| Yellow | Waiting on an answer from you |
| Violet | Finished |
| Red | Failed |

<img src="images/needs-you.webp" alt="A terminal waiting on a yes or no is outlined in yellow, and its row in the sidebar says needs input" width="100%">

### Claude Code and Codex inside

Type what you want done, pick Claude Code or Codex, and it starts in that client's folder. The app runs the ones already on your computer, under your own sign-in.

## What you are downloading

| | |
| --- | --- |
| **File** | `The-Little-Black-Cats-Mac.dmg`, 140 MB |
| **Works on** | Macs with an Apple chip (M1 or newer), macOS 12 or later. Not Intel Macs. |
| **Windows** | Not available yet. It is next. |
| **You need** | A GitHub account to sign in. To use Claude Code or Codex, have them installed already: they are not included. |
| **Cost** | Free for 1 client and 2 terminals, with no time limit. [Paid plans](#plans) are optional. |
| **Apple's check** | Not done yet, so your Mac shows a warning the first time. The steps below get you past it. |
| **Updates** | The app updates itself, from version 0.1.1 on: click “Update ready” when it appears. If you have 0.1.0, download the newer one here once and replace it. |

## Opening it the first time

1. Open the download and drag **The Little Black Cats** onto **Applications**.
2. Open it from Applications. Your Mac says it could not verify the app. Click **Done**.
3. Open **System Settings**, then **Privacy & Security**. Scroll down and click **Open Anyway**.
4. Confirm with your password or Touch ID. After that it opens like any other app.

On macOS 14 or older, right-click the app, choose **Open**, then **Open** again.

The first start can take a minute, because your Mac scans the app. Then sign in with GitHub, add a client, choose its folder and open a terminal.

<details>
<summary>Check that your download is the real one</summary>

<br>

Only download the app from this page or from [thelittleblackcats.dev](https://thelittleblackcats.dev). To check the file, run this in Terminal:

```sh
shasum -a 256 ~/Downloads/The-Little-Black-Cats-Mac.dmg
```

The code it prints should match the SHA-256 listed with that version on the [releases page](https://github.com/ufkrdev/the-little-black-cats/releases/latest).

</details>

## Your work stays on your computer

- Your terminals, your files and what your agents say stay on your computer. The app does not send them to us, and it has no usage tracking.
- Signing in with GitHub asks for nothing beyond your public profile. The app cannot see your email address or your repositories.
- The app contacts our server to look up your plan. Claude Code and Codex talk to their own makers, under your own account.

More in the [privacy policy](https://thelittleblackcats.dev/privacy).

## Plans

| | Free | Pro | Studio |
| --- | --- | --- | --- |
| **Paid monthly** | $0 | $19 a month | $49 a month |
| **Paid yearly** | $0 | $209 for the year | $539 for the year |
| **What a year works out at** | | $17.42 a month: save $19 | $44.92 a month: save $49 |
| **Clients** | 1 | 4 | Unlimited |
| **Terminals** | 2 | 3 in each client | Unlimited |
| **Claude Code and Codex** | Yes | Yes | Yes |
| **See which terminal needs you** | Yes | Yes | Yes |
| **Managers that hand work to other terminals** | | Yes | Yes |
| **Conversation reset with a handoff note** | | Yes | Yes |
| **Your phone and your other computers** | | Yes | Yes |
| **Folders inside a client** | | | Yes |
| **Requests inbox, with Slack** | | | Yes |

Prices are before tax. Everyone starts on Free. To change plan, open **Settings**, then **Plan** in the app.

## Good to know

- **Is it open source?** No. This page holds the downloads; the code is private.
- **Found a problem or have a question?** Write to [hello@thelittleblackcats.dev](mailto:hello@thelittleblackcats.dev).

---

<p align="center"><sub>© 2026 The Little Black Cats, built by UFKR. All rights reserved. <a href="https://thelittleblackcats.dev/privacy">Privacy</a> · <a href="https://thelittleblackcats.dev/terms">Terms</a></sub></p>
