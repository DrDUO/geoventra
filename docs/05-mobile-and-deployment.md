# 05 · Mobile and Deployment

## Delivery channels

| Channel | How users get it | Location source | Notes |
|---|---|---|---|
| **Browser** | Open the site on any device | Browser location | Works everywhere, subject to the browser's location accuracy |
| **Installable PWA** | "Install app" in Chrome or Edge, or "Add to Home Screen" in Safari | Browser location | Branded header, bottom navigation, offline page, home-screen icon |
| **Android app** | APK or Google Play | **Native Android location** | Same site in a native shell, with native GPS and camera and location permissions |
| **iPhone** | PWA from Safari | Browser location | A native iOS build is a possible later step |

## The app shell

The shell (used by the PWA and the Android app) wraps the website with:

- a **header** with the app name in bold and a reload button;
- a **five-tab bottom navigation:** Home, Student, Lecturer, Guide, Features;
- a **logo loader** at startup and between pages;
- a **first-run permission sheet** for camera and location (photos are chosen through the file picker when needed);
- an **install button** (Android Chrome) or an install hint (iPhone Safari);
- a **service worker** that always fetches fresh scripts and styles when online, and shows an offline page when not.

## Native location bridge (Android)

```mermaid
flowchart LR
  P["Site page<br/>(in the app shell)"] --> D{"Inside the Android app?"}
  D -->|Yes| N["Ask Android for a high-accuracy fix<br/>(precise permission required)"]
  D -->|No| B["Ask the browser for location"]
  N -->|"No answer in 10 s"| B
  N --> G["Average the best readings"]
  B --> G
  G --> R["Send position, accuracy and source to the server"]
```

- The page detects the app by the bridge the app injects and picks the source **automatically**.
- If the app does not answer in time, the page **falls back to the browser** so the user is never stuck.
- The server stores the **source** (app GPS or browser) for each student record and for each classroom point, and the lecturer's tables display it.
- The app asks for **precise** location. If the user allows only approximate location, the app explains how to enable precise location.

## What updates instantly and what needs a rebuild

| Change | Where it lives | Update path |
|---|---|---|
| Pages, styles, scripts, images, database | Live website | Upload to the server, available immediately in every channel |
| App name, icon, permissions, start address, offline error page | Inside the Android app | Rebuild and redistribute the app |

## Deployment checklist

1. **Hosting:** PHP and MySQL on a server with **HTTPS**; PHP cURL enabled for place-name lookups.
2. **Database:** import the schema; give the application's database user permission to create the tables and, ideally, add columns for future updates.
3. **Storage:** a writable `uploads` folder for registration and attendance photos, protected from public listing.
4. **Configuration:** set the live site address in the client and server configuration.
5. **Accounts:** create lecturer accounts (staff ID and a hashed password).
6. **PWA files:** manifest, icons and service worker served from the site root, with the app shell reachable at its address.
7. **Android app:** set the live address, build, test on real phones, sign the release with a key kept safely, and distribute.
8. **Framing:** the app shows the site inside a frame, so the server must not forbid framing for the application's folder.
9. **Pilot:** test in real lecture halls with both Android and iPhone students before a full rollout.

## Android build requirements

- Node.js 22 or newer.
- Android Studio (current version) with the Android SDK.
- An Android phone (Android 7 or newer) for testing.
- A signing key for the release build, backed up securely.
