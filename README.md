<div align="center">

<img src="screenshots/logo.png" alt="ClayHabbit logo" width="96" />

# ClayHabbit

**Your habits, tasks, notes, calendar, focus and money, in one calm place.**
On your Android phone and on the web, encrypted, and kept in your own Google Drive.

[![Download for Android](https://img.shields.io/github/v/release/Cheekurthi-Vamsi/ClayHabit?label=Android&logo=android&color=CFF400&labelColor=001D39&style=for-the-badge)](https://github.com/Cheekurthi-Vamsi/ClayHabit/releases/latest/download/ClayHabbit.apk)
[![Open the web app](https://img.shields.io/badge/Web-clay--habbit.vercel.app-0A4174?style=for-the-badge&logo=vercel&logoColor=white)](https://clay-habbit.vercel.app)

[**Website**](https://clay-habbit.vercel.app) ·
[**Web app**](https://clay-habbit.vercel.app/sign-in) ·
[**Android download**](https://clay-habbit.vercel.app/download) ·
[Releases](https://github.com/Cheekurthi-Vamsi/ClayHabit/releases) ·
[Privacy](https://clay-habbit.vercel.app/privacy) ·
[Terms](https://clay-habbit.vercel.app/terms)

<img src="screenshots/web/landing-hero.png" alt="ClayHabbit landing page: Build the life you want, calmly." width="100%" />

</div>

---

> This repository is the public home of ClayHabbit: screenshots, releases and links.
> The source code is private.

## New in 1.0.4

- **21 home screen widgets:** four each for tasks, notes, fitness, storage and money, and one with everything. Tick a task or add water without opening the app.
- **Fitness with Google Fit's figures:** steps, distance and calories as Google Fit shows them, or from your watch or the phone itself. Plus workouts, routines with a rest timer, water, weight, sleep and goals.
- **Storage:** what fills your phone, mobile data by day and app, and files encrypted before they go to your own Drive.
- **Focus profiles** that hold distracting apps during a session, and an estimated count of the Reels and Shorts you watch, with daily limits.
- **An assistant** that works with your own OpenAI, Claude or Gemini key, and asks before it changes anything.
- **Reading:** a library with covers, progress, reading time and bookmarks.
- **Updates inside the app:** tap Download, watch the progress, and confirm on Android's own install screen. Every file is checked first.
- **A new look** for Home, Insights, Profile and the note editor, and a full security review.

> **Coming from 1.0.1 or 1.0.2?** This version installs as a separate app next to the old one and starts empty. It can't open the old app's data or its Cloud copy. Keep the old app until you have copied over what you need.

| Widgets, light | Widgets, dark |
| :---: | :---: |
| <img src="screenshots/android/widgets-light.jpg" alt="The 21 ClayHabbit widgets with sample data, light theme" /> | <img src="screenshots/android/widgets-dark.jpg" alt="The 21 ClayHabbit widgets with sample data, dark theme" /> |

## Try it

| | |
| --- | --- |
| **Web app** | Open https://clay-habbit.vercel.app in any modern browser and sign in with Google. |
| **Android** | Download the latest [**ClayHabbit.apk**](https://github.com/Cheekurthi-Vamsi/ClayHabit/releases/latest/download/ClayHabbit.apk), open it on your phone (Android 7.0+) and allow your browser to install apps. Step-by-step guide: https://clay-habbit.vercel.app/download |
| **Updating** | From 1.0.4 on, the app downloads new versions itself (Settings → About → Check for updates) and your data stays. From 1.0.1 or 1.0.2, see the note above. |
| **Google Fit** | In Fitness, tap **Connect** next to Google Fit. Then in Google Fit, open Profile → Settings and turn on **Sync Fit with Health Connect**. |
| **Verify** | Each [release](https://github.com/Cheekurthi-Vamsi/ClayHabit/releases) lists the APK's SHA-256. From 1.0.4 on, the signing certificate's SHA-1 is `07:B3:63:E0:F5:07:A6:15:7A:EE:25:76:A2:11:D0:B9:56:73:B5:46`. Versions 1.0.1 and 1.0.2 had `FA:22:5F:0F:D4:4D:47:90:BF:92:9E:09:23:A7:C7:C5:38:0B:F1:E1`. |

## Screenshots

### Android app

| Sign in | Today | Notes | Money | Stats |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/android/sign-in.jpg" alt="Sign in with Google" width="170" /> | <img src="screenshots/android/dashboard.jpg" alt="Today dashboard: streak, focus, today's target" width="170" /> | <img src="screenshots/android/notes.jpg" alt="Notes" width="170" /> | <img src="screenshots/android/finance.jpg" alt="Financial overview" width="170" /> | <img src="screenshots/android/stats.jpg" alt="Stats: weekly rhythm, peak hours, priority mix" width="170" /> |

### Web

| Welcome | Sign in |
| :---: | :---: |
| <img src="screenshots/web/welcome.png" alt="Welcome page" /> | <img src="screenshots/web/sign-in.png" alt="Sign in with Google" /> |

| Landing, light theme | Landing on a phone |
| :---: | :---: |
| <img src="screenshots/web/landing-hero-light.png" alt="Landing page, light theme" /> | <img src="screenshots/web/landing-mobile.png" alt="Landing page at phone width" width="300" /> |

**Features**: the habit heatmap, tasks, notes, calendar, focus and money.

<img src="screenshots/web/landing-features.png" alt="Features: habits heatmap, tasks, notes, calendar and goals, focus, money" width="100%" />

**Ecosystem:** phone ↔ your Google Drive ↔ web, sealed end to end.

<img src="screenshots/web/landing-ecosystem.png" alt="Ecosystem: phone, Google Drive and web in sync" width="100%" />

**Security:** what protects your data, and what ClayHabbit never does.

<img src="screenshots/web/landing-security.png" alt="Security: AES-256-GCM, PBKDF2 passcode, SQLCipher, Drive app folder only" width="100%" />

| Android download page | Call to action |
| :---: | :---: |
| <img src="screenshots/web/download.png" alt="Download page with install steps" /> | <img src="screenshots/web/landing-cta.png" alt="Start with one small step" /> |

## What's inside 1.0.4

| | |
| --- | --- |
| **Today** | A daily score, streak, focus, today's tasks and habits, what's coming up, the week, a quick note and money |
| **Tasks** | Due dates and times, repeats, priorities, projects, goals, subtasks and reminders |
| **Habits** | Daily or weekly habits with icons, streaks, completion rates and heatmaps |
| **Notes** | Cover art, a / menu, checklists, text colours, 8 fonts, tables and drawings, folders, papers, pins, locked notes and trash |
| **Calendar and goals** | A month view with events and due tasks; goals with progress from their linked tasks |
| **Focus** | Focus profiles that hold distracting apps, with timer, task or combined completion |
| **Wellbeing** | An estimated count of the Reels and Shorts you watch, with daily limits that nudge rather than block |
| **Fitness** | Steps from Google Fit, your watch or the phone, workouts, routines, water, weight, sleep and goals |
| **Storage** | What fills the phone, mobile data by day and app, and encrypted files in your own Drive |
| **Assistant** | Plans, summaries and focus sessions with your own AI key. It confirms before it changes anything and has no way to delete |
| **Reading** | A library with covers, progress, reading time and bookmarks |
| **Money** | Income and expenses, categories, budgets, savings plans and multi-year stats |
| **Widgets** | 21 for the Android home screen |
| **Stats** | Streaks, a yearly heatmap, weekly rhythm, time of day and priorities |
| **Sync** | Phone ↔ Google Drive ↔ web. Saves about a second after each change; the other side picks it up within seconds |

## Privacy and security

- **No ClayHabbit server.** Your data lives on your devices and, if you turn on Cloud, in your own Google Drive.
- **Encrypted before it leaves the device:** AES-256-GCM with a fresh nonce per save.
- **Your passcode is the key.** The data key is locked with your passcode (PBKDF2-SHA256, 600,000 rounds). The passcode is never stored or sent, so nobody else can open your data, the developer included.
- **Encrypted on the phone:** the database is SQLCipher, and its key is protected by the Android Keystore. App Lock adds a PIN or biometrics.
- **Health data is read only.** It is never changed, shared or used for ads, and reaches an AI provider only if you ask the assistant about it.
- **Only its own files in Drive.** ClayHabbit can't see any of your other files.
- **The web keeps nothing.** In the browser, your data lives in the tab's memory only and is gone when you close it.
- **No ads, analytics or tracking.**

## Built with

React Native and Expo (Android), React and Vite (web), SQLite with SQLCipher, and Google Drive for sync. Sign-in by Clerk with Google.

---

<div align="center">

© 2026 [Cheekurthi-Vamsi](https://github.com/Cheekurthi-Vamsi). All rights reserved. The source code is private.
Found a problem? [Open an issue](https://github.com/Cheekurthi-Vamsi/ClayHabit/issues).

</div>
