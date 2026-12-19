# OSINTgrid Telegram

OSINTgrid Telegram is a custom build of **Telegram Desktop 7.3.4** for Windows. It keeps everything the normal Telegram Desktop app can do and adds extra tools for investigating and organising groups and users, a way to use your own Telegram API key, and a built-in updater.

This repository only holds the **release files**. Download the newest version from the [Releases](../../releases) page.

> **Unofficial.** This is not an official Telegram app and is not affiliated with or endorsed by Telegram. See [License](#license-and-disclaimer).

---

## Contents

- [Features](#features)
- [Installation](#installation)
- [Your own API key](#your-own-api-key)
- [The "Disable OSINTgrid settings" switch](#the-disable-osintgrid-settings-switch)
- [Updating](#updating)
- [Where your data is stored](#where-your-data-is-stored)
- [Troubleshooting](#troubleshooting)
- [License and disclaimer](#license-and-disclaimer)

---

## Features

All extra features can be turned on and off at once with a single switch (see [below](#the-disable-osintgrid-settings-switch)).

### Local nicknames and notes

- Give any user a **local nickname** and a **note** (description). Open the user's profile and use **Local nickname & note**.
- Nicknames are shown in **grey, on the right of the sender's name** in message bubbles. The real name is never replaced.
- Nicknames and notes are stored **only on your computer**. They are never sent to Telegram or to anyone else.

### More information in profiles

- **Data center** (DC1 to DC5) of a user.
- **Joined**: when a user joined the group you have open.
- **Created**: when a group or channel was created.
- **Admins**: number of admins of a group or channel.
- **Linked channel / Discussion group** of a group or channel.
- **Nickname (local)** and **Note (local)** of a user.
- The member list of a group shows when each member joined.

### Message info

Right-click a message and choose **Message info** to see:

- message ID and chat ID,
- the sender, their ID and their data center,
- when the message was sent and edited,
- views and forwards,
- where a forwarded message came from and its original date,
- whether it is part of an album and whether it was sent silently.

### Image info

In the media viewer, the menu has **Image info**: file name, MIME type, size, dimensions, photo or document ID, sender, message ID and date.

### Participants export

When you export a chat (**Export chat history**), a **Participants** option writes a CSV file with one row per participant:

| Column | Meaning |
| --- | --- |
| Name, Username, ID, Phone | Basic details (a phone number only appears when Telegram shows it to you) |
| Last seen | Online status |
| Data center | DC of the user |
| Role | Creator, Admin, Member, Restricted, Left or Banned |
| Joined | Date and time the user joined |
| Messages | Number of messages the user has sent in that group |

Notes on the message counts:

- Counting takes one request per participant, so exporting a large group takes longer.
- In groups with more than 10,000 participants the **Messages** column is left empty.
- If a count fails (for example because of a temporary Telegram limit), that cell stays empty and the rest of the export continues.

### Search URLs in all groups

Open the main menu (the hamburger button, top left) and choose **Search URLs in all groups**.

- The app searches every group you are in, including archived ones, for messages that contain links.
- Every **unique URL** is shown once, **newest first**. `http`/`https`, `www.` and trailing slashes count as the same URL.
- For each URL you see when it was last posted, how many times it was posted and in which groups.
- Click a URL to jump to its latest message. Click **open link** to open the link itself.
- Type text in the search field to only look at messages containing that text. Leave it empty to list all links.
- One search scans about 1,000 messages. Press **Load more** to continue.
- **Copy all URLs** copies the full list to the clipboard. The window shows at most 300 rows.

### Up to 10 accounts

You can be logged in to up to **10 accounts** at the same time.

### Your own API key

Every user enters their own Telegram `api_id` and `api_hash`. No key is built into the program. See [Your own API key](#your-own-api-key).

### Built-in updater

When a newer version is released, an **Update now** bar appears at the bottom of the chat list. See [Updating](#updating).

---

## Installation

**Requirements:** Windows 10 or 11 (64-bit).

1. Go to the [Releases](../../releases) page and download **`Telegram-new-install.zip`** from the newest release.
2. Extract the zip to a folder **you are allowed to write to**, for example `C:\Telegram` or a folder in your user profile. Do not use `C:\Program Files`, because the app must be able to replace its own file when it updates.
3. Start **`Telegram.exe`**.
4. Enter your API key when asked (see below), then log in with your phone number or QR code as usual.

The app is **portable**: everything it stores lives in the `tdata` folder next to `Telegram.exe`. To move it to another computer, copy the whole folder.

---

## Your own API key

Telegram requires every app to identify itself with an `api_id` and an `api_hash`. So that nobody has to share a key, this build asks for **your own**:

1. Open <https://my.telegram.org/apps> and log in with your phone number.
2. Choose **API development tools** and create an application (any name and short name will do).
3. Copy the **App api_id** (a number) and the **App api_hash** (32 characters).
4. Paste them into the window that appears the first time you start the app.

The key is saved only on your computer, in `tdata/api_credentials.json`.

To change it later, go to **Settings → Advanced → API credentials**, save, and let the app restart.

Keep your `api_hash` private. Do not share it or post it publicly.

---

## The "Disable OSINTgrid settings" switch

Open the main menu (hamburger button, top left). The first item is **Disable OSINTgrid settings**.

- **Off** (default): all extra features described above are active.
- **On**: the app behaves like normal Telegram Desktop. The nicknames, notes, data center, joined and created dates, message info, image info, participants export and URL search are hidden. The switch takes effect immediately, even in a profile that is already open.

Your saved nicknames and notes are kept and come back when you switch it off again. The choice is remembered after a restart.

---

## Updating

The app checks this repository for a new release 20 seconds after it starts and then every 3 hours.

1. When a newer version exists, a bar **Update now (version)** appears at the bottom of the chat list.
2. Click it. The app downloads the update (about 80 MB), verifies it, replaces `Telegram.exe` and restarts by itself.
3. You stay logged in. Your `tdata` folder is not touched.

**Security:** every update is signed with the maintainer's private key. The app contains the matching public key and refuses any update whose signature does not match, so a file that was changed or swapped on the way is rejected and discarded.

If an update fails, the bar shows **Update failed, tap to retry**. The most common reason is a folder you cannot write to. Move the app to a folder in your user profile and try again.

You can also always install a new version by hand: download `Telegram-new-install.zip`, extract it over the old folder (keep your `tdata` folder) and start `Telegram.exe`.

---

## Where your data is stored

Everything is inside the folder that holds `Telegram.exe`:

| Path | Content |
| --- | --- |
| `tdata/` | Your Telegram session and settings |
| `tdata/api_credentials.json` | Your own API key |
| `tdata/local_notes.json` | Local nicknames and notes |
| `tdata/custom_features.json` | State of the "Disable OSINTgrid settings" switch |
| `tdata/update_repo.txt` | Optional: `owner/repo` to take updates from instead of this repository |
| `tdata/update_auto.txt` | Optional: if this file exists, updates install automatically without clicking |

Treat the `tdata` folder like a password: anyone who gets a copy can use your Telegram session. Do not share it.

---

## Troubleshooting

- **Windows SmartScreen says the app is unrecognised.** The program is not code-signed with a paid certificate. Choose **More info → Run anyway** if you downloaded it from this repository.
- **Antivirus warns about the file.** Unsigned programs sometimes trigger false alarms. Download only from this repository's Releases page.
- **I do not see "Update now".** You may already have the newest version, or the next check has not run yet (it runs every 3 hours). Restarting the app triggers a check after 20 seconds.
- **"Update failed".** Make sure the folder is writable and there is enough free disk space (about 500 MB), then click the bar again.
- **I entered a wrong API key.** Go to **Settings → Advanced → API credentials** and enter the correct one.
- **The Messages column in the export is empty.** The group has more than 10,000 participants, or Telegram limited the requests. Try again later.

---

## License and disclaimer

- This build is based on [Telegram Desktop](https://github.com/telegramdesktop/tdesktop), which is released under the **GNU GPL v3** (with a special exception for OpenSSL). The modifications in this build are derived work under the same licence. The corresponding source code is available on request: please open an issue in this repository.
- *Telegram* is a trademark of its owners. This project is independent and unofficial.
- You are responsible for how you use this software. Use it only in line with [Telegram's Terms of Service](https://telegram.org/tos), your local laws and the privacy of the people whose data you look at.
- The software is provided **as is**, without any warranty.
