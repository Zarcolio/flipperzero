# BLEmote

Android app that controls a Flipper Zero over Bluetooth: type on a computer via Bad USB, write and run DuckyScript, and use the Flipper's IR remotes.

## Setup

1. Pair the Flipper in Android's Bluetooth settings.
2. Open BLEmote, select the Flipper, tap **Connect**.
3. Optional (⚙): auto-connect on start, Bad USB app name, typing delays, US-International layout.

If connecting fails: close any Bluetooth Remote / BLE HID app on the Flipper.

## Keyboard

| Control | Action |
|---|---|
| **Send ▶** | Types the text on the computer the Flipper is plugged into |
| **Raw DuckyScript** | Sends the text as a script instead of typing it |
| **Load .txt** | Loads a text file from the phone |
| Key buttons | Send a key or combination; set **Repeat** for multiple presses |
| **Stop typing ■** | Appears while Bad USB runs; stops it |

## Scripts

- Build scripts with the command buttons; errors and warnings show live under the editor.
- **Open… / Save…**: phone, Flipper (`/ext/badusb`) or share.
- **Test ▶** runs the script; **OK ●** presses OK for `WAIT_FOR_BUTTON_PRESS`; **Stop script ■** stops it.
- **Run a script from the Flipper…**: shows the full script and check result; runs only after **Run ▶**.
- Editing works offline; test, run and save to Flipper need a connection.

## Remote

- **Recent**: tap to open, **✕** to remove, **Clear all** to empty.
- **Browse**: *My remotes* (`/ext/infrared`) or *Universal remotes* (`/ext/infrared/assets`).
- Per button: **▶** sends (hold to repeat), **⌂** adds it to the home screen.
- **Universal buttons** (e.g. *Power, 324 codes*): ▶ tries all codes → tap **Stop codes ■** when the device reacts → use **◀ ▶** to find the exact code → **It works: save code…** stores it in a remote in `/ext/infrared` (also usable in the Flipper's Infrared app).
- **Close IR ✕** closes the remote in the app and on the Flipper.

## Shortcuts

| Where | What |
|---|---|
| Long-press app icon | Connect to last Flipper, or to a specific one |
| ⌂ on an IR button | Sends that button directly |
| *Add to home screen* in a script preview | Opens that script's confirmation |
| ⚙ → *Add to home screen…* | Connect shortcut for a chosen Flipper |

A shortcut reuses an open connection. IR shortcuts made before 3.8 ask for confirmation; recreate them with ⌂.

## Status and log

The top display shows the current action, progress and errors. Tap **Log ▸** for the full log.

## Build

```bash
KEYSTORE=/path/to/keystore.jks ./build.sh   # password is prompted, or set KEYSTORE_PASS
```

Needs `aapt`, `dalvik-exchange`, `zipalign`, `apksigner`, `android-sdk-platform-23`, a JDK and `python3`. Optional: `KEY_ALIAS` (default `flipkbd`), `ANDROID_JAR`. A missing keystore is generated; updates must be signed with the same key. Keystores are git-ignored.
