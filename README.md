# <img src="docs/res/ntfydispatch_icon_1024.png" width=150>

# ntfyDispatch

Send a preset [ntfy](https://ntfy.sh)[^1] notification straight from your Android home screen with one tap on a customizable widget (or two or three quick taps if you want protection against accidental sends).

Each widget has its own topic, message, priority and look, so you can keep a row of dedicated buttons ("Home", "Need help", "Door open", ...) that notify another device in seconds.

## Features

- Any number of home-screen widgets, each configured separately
- Per widget: topic, title, message, tags, priority (1 to 5), icon, icon color, optional label, and the number of taps needed (1, 2 or 3)
- 14 built-in icons[^2] in six colors, so widgets are easy to tell apart
- Works with the public server (`ntfy.sh`) or your own self-hosted ntfy server
- Authentication for self-hosted servers: access token or username and password
- Safety against accidents: multi-tap widgets, and a limit of 3 successful sends per widget per minute
- Clear feedback on the widget itself: vibration, plus a green check mark or a red X
- A topic generator that creates a random, hard-to-guess topic and shows it as a QR code[^2]; scanning it with the receiving device opens the ntfy app and subscribes to the topic
- Works over Wi-Fi, mobile data and VPN
- No accounts, no analytics, no ads: the app only talks to the ntfy server you choose

<details>
<summary>Preview…</summary><br/>

![preview](docs/res/ntfyDispatch.gif)

</details><br/>

## Requirements

- Android 12 (API 31) or later
- The [ntfy app](https://docs.ntfy.sh/subscribe/phone/) on the device that should receive the notifications (or any other ntfy client)

**Latest release:** [ntfyDispatch_v1.0.1.apk](https://github.com/erykjj/ntfyDispatch/releases/download/v1.0.1/ntfyDispatch_v1.0.1.apk)

## Set up

### 1. Choose the server (once)

Open **ntfyDispatch** from the launcher. The server settings are shared by all widgets.

- **Public server:** nothing to do. The default is `ntfy.sh`.
- **Your own server:** type only the host name, for example `ntfy.example.com`. Then pick the authentication your server needs (none, access token, or username and password).

Tap **Close** to save and leave the screen. Leaving with the Back button discards your changes.

### 2. Add a widget

1. Long-press an empty spot on your home screen and open **Widgets**.
2. Find **ntfyDispatch** and drag it onto the home screen. It is a 1x1 widget that you can resize.
3. In the configuration screen, fill in at least the **topic**, choose an icon and color, set the number of taps, and press **Save**.

To change a widget later, long-press it and choose its settings.

### 3. Receive the notifications

On the device that should be alerted, install the *ntfy* app and subscribe to the same topic on the same server. The easiest way:

1. On the sending device, open the widget's configuration, press **Generate** to create a random topic (or type your own), then press **Show QR**.
2. On the receiving device, scan the QR code with any QR reader. The link opens the *ntfy* app and subscribes to the topic. If your reader does not open the link, copy the topic text shown below the code and subscribe to it in the *ntfy* app.

If your server requires a login, first add a user for it in the *ntfy* app (Settings > Manage users). Press **Save** in the widget configuration when you are done, then tap the widget to try it.

## Widget options

| Option | What it does |
| --- | --- |
| Topic (required) | Letters, digits, `-` and `_`, up to 64 characters. **Generate** fills in a random UUID. |
| Title | Optional notification title. |
| Message | Optional message text. |
| Tags | Comma-separated. Lowercase names of emojis, such as `rotating_light`, `sos`, `fire`, `ambulance`, `warning` or `exclamation`, turn into emojis; any other tag, including capitalized names, is shown as plain text. See the [ntfy emoji list](https://docs.ntfy.sh/emojis/). |
| Priority | 1 (min) to 5 (max); the default is 3. |
| Icon and color | One of 14 built-in icons, in white, red, yellow, orange, blue or green. |
| Label | Optional short text (up to 24 characters) under the icon. |
| Taps to send | 1, 2 or 3 taps in quick succession. The message is sent the moment the last tap lands. Taps must follow each other within about 0.6 seconds, otherwise the count starts over. |

## What the widget tells you

- Every tap gives a very short vibration, so you know it registered.
- **Success:** a slightly longer vibration and a green check mark for a moment.
- **Failure:** a double vibration and a red X (no network, wrong server or login, or the rate limit below).
- Nothing is queued. If there is no network, the send fails right away and the message is not sent later. This is deliberate: a late alert is often worse than none.
- Each widget sends at most 3 successful messages per minute. A tap that would exceed that shows the failure feedback and sends nothing. Failed sends do not count.

## Self-hosted servers

- Only `https://` is supported. The certificate must be trusted by Android, so a certificate from a public authority such as *Let's Encrypt* works out of the box. A self-signed certificate is rejected unless you install it on the device first.
- *ntfyDispatch* only publishes. It can authenticate with an access token or with a username and password.
- The *ntfy* Android app, which receives the notifications, can be given a username and password for your server (Settings > Manage users).

## Privacy and security notes

- On the public `ntfy.sh` server topics are not private: anyone who knows a topic name can read it and publish to it. Treat the name like a password, and use **Generate** for a random one. For anything sensitive, use your own server with authentication.
- The server address, token and password are stored in the app's private storage. They are not encrypted beyond Android's app sandbox, and Android backups of the app are disabled so they do not end up in a backup.
- The public server has usage limits; see the [ntfy documentation](https://docs.ntfy.sh/publish/).
- The app requests only the `INTERNET` and `VIBRATE` permissions.

____
[![Static Badge](https://img.shields.io/badge/releases-orange?style=plastic&logo=rss&logoColor=orange&color=black)](https://github.com/erykjj/ntfyDispatch/releases.atom) [![Static Badge](https://img.shields.io/badge/GitHub.io-ntfyDispatch-white?style=plastic&logo=GitHub&color=black)](https://erykjj.github.io/ntfyDispatch)  [![F-Droid](https://img.shields.io/badge/F--Droid-Infiniti%20Repo-orange?style=plastic&logo=f-droid&logoColor=white&color=black)](https://erykjj.github.io/fdroid-repo/repo)


Feel free to get in touch and post any [issues and/or suggestions](https://github.com/erykjj/ntfyDispatch/issues).

____
#### Footnotes:
[^1]: *ntfyDispatch* is an independent app and is not affiliated with the ntfy project. [ntfy](https://ntfy.sh) is the open-source notification service it sends to.

[^2]: Third-party components: [QR Code generator library](https://www.nayuki.io/page/qr-code-generator-library) by Project Nayuki (MIT license), used to draw the QR code; Icons from Google's [Material Icons](https://fonts.google.com/icons) (Apache License 2.0)