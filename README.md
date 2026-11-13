<p align="center">
  <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/app.djzrevamp.wa/main/assets/icon.png" alt="WaRevamp" width="120">
</p>

<h1 align="center">WaRevamp</h1>

<p align="center">
  An LSPosed module for WhatsApp and WhatsApp Business: hide ticks and typing, keep deleted and view once messages, save statuses, send media at your own quality, and more.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.5%20alpha-1C8AB6?style=flat" alt="Version 0.5 alpha">
  <img src="https://img.shields.io/badge/Xposed%20API-102-1C8AB6?style=flat" alt="Xposed API 102">
  <img src="https://img.shields.io/badge/Android-9%2B-3DDC84?style=flat" alt="Android 9 or newer">
  <img src="https://img.shields.io/badge/WhatsApp-2.26.45.13-25D366?style=flat" alt="WhatsApp 2.26.45.13">
  <img src="https://img.shields.io/badge/Business-2.26.44.74-25D366?style=flat" alt="WhatsApp Business 2.26.44.74">
</p>

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/app.djzrevamp.wa/releases"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="https://t.me/warevampmodule"><b>Channel</b></a>
  &nbsp;·&nbsp;
  <a href="https://t.me/warevampgroup"><b>Group</b></a>
</p>

## Requirements

- Android 9 or newer, rooted
- LSPosed with the modern Xposed API (API 102)
- WhatsApp 2.26.38.10 to 2.26.45.13
- WhatsApp Business 2.26.43.72 to 2.26.44.74

> A newer WhatsApp can break a feature until the next update. The app's Home shows what is missing, and **Report issue** sends us what we need to fix it.

## Install

1. Install the APK from [Releases](https://github.com/Xposed-Modules-Repo/app.djzrevamp.wa/releases), or from the **Repository** tab of LSPosed Manager
2. In LSPosed, enable **WaRevamp** and tick WhatsApp, WhatsApp Business or both
3. Open WaRevamp and turn on what you want. Most options apply at once; the rest ask to restart WhatsApp

## Features

The same categories as in the app. Tap one to open it.

<details>
<summary><img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/app.djzrevamp.wa/main/assets/icons/privacy.png" width="20" height="20" align="absmiddle">&nbsp; <b>Privacy</b></summary>

| Feature | What it does |
|---|---|
| **Hide delivered tick** | Others don't see that their messages reached you |
| **Hide blue ticks** | Others don't see that you opened their messages |
| **Blue ticks on reply** | Replying sends the blue ticks held for that chat |
| **Mark as read button** | Sends the blue ticks held for that chat, from the chat's menu or the message bar |
| **Mark as received button** | Marks a chat's messages as received: two grey ticks, no blue |
| **Hide played voice notes** | Others don't see that you listened to their voice notes |
| **Hide typing** · **Hide recording** | Nobody sees you writing or recording |
| **Refuse calls** | Calls don't ring; the caller sees what you pick, with or without a notification for you |
| **Anti-delete** | Keeps messages others delete; tap the button beside one to see the original |
| **Show as deleted** | Kept messages look deleted until you tap the button |
| **Show deleted time** | When a kept message was deleted |
| **Anti-delete status** | Keeps statuses their author deletes |
| **Delete for everyone time** | Delete for everyone up to 30 days, 60 days or with no limit |
| **Hide status views** | Watch statuses without showing up as a viewer; send your view later with **Mark as seen** |
| **Anti view-once** | View once photos, videos, voice and text open as often as you want, your own too, with a Save button; unopened ones no longer expire after 14 days |
| **Hide forwarded** | Messages you forward go as new ones |

Ticks, voice notes, typing, recording and calls can be set apart for private chats and for groups.

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/app.djzrevamp.wa/main/assets/icons/customization.png" width="20" height="20" align="absmiddle">&nbsp; <b>Customization</b></summary>

| Feature | What it does |
|---|---|
| **Name on the home screen** | Your name, or your own text, where "WhatsApp" is, in WhatsApp's own title style |
| **Increase pin limit** | Pin up to 20 chats |
| **WaRevamp utilities** | A button beside photos, videos, stickers, documents, audio, voice and deleted messages, and an entry in every message's menu |
| **Admin icon** | A shield after an admin's name and a crown after the group owner's |
| **Read state dot** | Shows whether the sender can see that you read a message |
| **Open at last message** | Chats open at the last message, not where you left them |
| **First message button** | Jump to a chat's first message |
| **Remove show more** | Long messages open whole |
| **Save video notes** | Save rounded video messages |
| **Save status** | Photos, videos, voice, text and Facebook or Instagram video links, into Downloads |
| **Disable auto skip** | A status stays until you tap or swipe |
| **Show seconds** | Seconds, milliseconds or a format of your own, also for "2h"-style times and older dates |
| **Disable status in profile photo** | Tapping a photo opens the profile, with no status ring |

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/app.djzrevamp.wa/main/assets/icons/media.png" width="20" height="20" align="absmiddle">&nbsp; <b>Media</b></summary>

| Feature | What it does |
|---|---|
| **Increase photo limits** | Your own size and quality for the photos you send |
| **Increase video limits** | Your own resolution, bitrate and frame rate for the videos you send |
| **Avoid transcoding** | Videos go in their original resolution and format when possible |
| **Re-encode limits** | A video that must be re-encoded goes at your limits |
| **Open unsupported videos** | Send videos WhatsApp refuses to open |
| **Status video length** | Status videos up to 180 seconds, or with no limit |
| **Send audio as voice** | Each audio file goes as a voice message or as an audio file, your pick |
| **No audio size limit** | Send audio files over WhatsApp's size limit |
| **Music on status** | Post a song as a voice status |
| **Use my info** · **Remove outline** | Stickers you make carry your own title and creator, with or without the white outline |
| **Edit before sending** | Change a sticker's title, creator and description before it goes, for that sticker only |
| **Media info** | A photo's or video's details, before and after sending |
| **Preview media** | See a photo or video, video notes too, without downloading it |
| **Download boost** | Big files download over several connections at once |

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/app.djzrevamp.wa/main/assets/icons/utilities.png" width="20" height="20" align="absmiddle">&nbsp; <b>Utilities</b></summary>

| Feature | What it does |
|---|---|
| **Anti-lag** | Very long texts stop slowing WhatsApp |
| **Full compile** · **Compile after updates** | Compiles WhatsApp ahead of time, again after each update; it can make it a little faster (the gain may be small) and takes some more storage (root) |
| **Schedule any time** | Schedule a message for any time, without WhatsApp's 10-minute minimum |

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/app.djzrevamp.wa/main/assets/icons/props.png" width="20" height="20" align="absmiddle">&nbsp; <b>Props</b></summary>

WhatsApp's own features that aren't out for everyone yet.

| Feature | What it does |
|---|---|
| **View once text** | Hold Send to send a typed message as view once |
| **Schedule message** | Hold Send to schedule a message |
| **Rounded bubble tails** | WhatsApp's newer bubble look |
| **Usernames** | WhatsApp's @username |
| **Sticker sound** | Stickers with sound; the other phone needs it too |

</details>

## The app

- Global defaults, plus settings of their own for WhatsApp and for WhatsApp Business
- Home shows what each WhatsApp build supports, and **Report issue** shares your versions, your setup and a log
- English and Português

## Credits

WaRevamp was started by **Kaio Reis** ([its.madruga.warevamp](https://github.com/Xposed-Modules-Repo/its.madruga.warevamp)) as the continuation of MdgWa. This version is the continuation of the [old WaRevamp](https://modules.lsposed.org/module/its.madruga.warevamp), now deprecated, and is now made by its new owner, me (**[@DarkerZap](https://t.me/DarkerZap)**).
