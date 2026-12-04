# BLEmote

**Control your Flipper Zero from your Android phone over Bluetooth.** Type on a computer through the Flipper, write and run DuckyScript, and use the Flipper's infrared remotes from your phone. One app, no cable.

BLEmote talks to the Flipper's own Bluetooth serial service using the official Flipper RPC protocol. It needs no companion app on the Flipper for keyboard, scripts or IR.

---

## Features

### ⌨️ Keyboard
- Type text on the computer the Flipper is plugged into, using Bad USB.
- Send single keys and key combinations, with an optional repeat count.
- **Raw DuckyScript** mode sends your text as a script instead of typing it.
- Load a `.txt` file from the phone. It is checked to be real plain text before use.
- Support for the **US-International** keyboard layout (dead keys `' " ` ~ ^`).

### 📜 Scripts
- **DuckyScript creator** with buttons for every command the Flipper supports: strings, delays, keys, modifiers, `HOLD`/`RELEASE`, media keys, mouse, `ALTCHAR`/`ALTSTRING`, `SYSRQ`, `GLOBE`, `ID` and more.
- **Live checking (lint)** against the Bad USB dialect of the official firmware and Momentum. It catches unknown commands, wrong case, out-of-range values and keys that are held but never released.
- Open and save scripts on the phone or on the Flipper (`/ext/badusb`), or share them.
- Works **without a connection**. Connect only to test or run.
- **Run a script stored on the Flipper**: you always see the full script and the check result first, and nothing runs until you confirm. The previewed content is exactly what runs.

### 📡 Remote (infrared)
- Use your saved remotes (`/ext/infrared`) and the Flipper's **universal remotes** (`/ext/infrared/assets`).
- Each button has **▶** to send it (hold to repeat, for volume and channel) and **⌂** to put it on your home screen.
- **Universal remotes**: one tap tries every code for a button. Stop as soon as your device reacts, step back with ◀ ▶ to find the code that worked, and **save it** to your own remote. The saved remote also shows up in the Flipper's own Infrared app.
- Recent remotes list that you control: remove single entries or clear all.

### 🚀 Shortcuts
- **Long-press the app icon**: "Connect Flipper" plus one entry per known Flipper.
- **Home-screen shortcuts** for: connecting to a Flipper, a script (opens the confirmation), or an IR button (sends it directly).
- Shortcuts reuse an existing connection instead of reconnecting.
- Also available from the launcher's shortcut picker.

### ✨ Comfort
- Connects automatically to the last Flipper when the app opens (optional).
- The device list shows only Flippers. A device counts as a Flipper after one successful connection.
- The status display shows what is happening right now, with progress for long operations.
- Pull down to refresh. Bluetooth is switched on when needed.

---

## Requirements

| | |
|---|---|
| Phone | Android 6.0 (API 23) or newer. Launcher shortcuts need Android 7.1+, pinned shortcuts Android 8.0+. |
| Flipper Zero | Official firmware or Momentum, with Bluetooth on. Recent firmware is needed for `HOLD`/`RELEASE`, `MEDIA`, `GLOBE` and mouse commands. |
| Pairing | The Flipper must be **paired with the phone** in Android's Bluetooth settings first. |
| SD card | Required on the Flipper: scripts and remotes live on it. |

---

## Installation

1. Download `BLEmote.apk` from the releases.
2. Allow installing apps from this source when Android asks.
3. Pair your Flipper with the phone (Android Settings → Bluetooth), if you haven't already.
4. Open BLEmote, allow the Bluetooth permission, pick your Flipper and tap **Connect**.

Close any Bluetooth Remote or BLE HID app on the Flipper before connecting: they take over the Bluetooth link.

---

## How it works

BLEmote connects to the Flipper's BLE serial service and speaks the [Flipper RPC protocol](https://github.com/flipperdevices/flipperzero-protobuf) (length-prefixed protobuf messages):

- **Keyboard and scripts**: the script is written to `/ext/badusb` and the Flipper's **Bad USB** app is started with it. Then the app presses OK to start typing. The app's own temporary files are named `_remote_kbd_*.txt`.
- **IR**: the Flipper's **Infrared** app is started in RPC mode, a remote is loaded and buttons are pressed by signal index. Universal library files can't be loaded in RPC mode, so the codes of the chosen button are first written to a normal remote file in `/ext/apps_data/blemote/`.

---

## Permissions

| Permission | Why |
|---|---|
| `BLUETOOTH`, `BLUETOOTH_ADMIN` | Bluetooth on Android 11 and older |
| `BLUETOOTH_CONNECT` | Connect to the paired Flipper on Android 12+ |
| `INSTALL_SHORTCUT` | Home-screen shortcuts on Android 6–7 |

No internet permission. BLEmote never sends data anywhere except to your Flipper.

---

## Security

- **No network access** at all.
- **Scripts never run unseen.** Scripts from the Flipper and script shortcuts always show the full content first. The previewed bytes are exactly what runs, even if the file changes afterwards.
- **IR shortcuts are signed.** Each one carries an HMAC made with a secret created on your phone. Only BLEmote's own shortcuts send IR directly. Requests from other apps need your confirmation.
- **Strict path checks.** Only `.txt` files below `/ext/badusb` and `.ir` files below `/ext/infrared` (or BLEmote's own folder) are accepted. Paths with `..` and similar tricks are refused.
- **Robust protocol handling.** Message lengths from the Flipper are checked before memory is allocated, and file reads stop at their size limit. The decoder was fuzz-tested with 200,000 random and hostile inputs.
- **Text files are verified** before use: `.txt` name, text MIME type, size limit, valid UTF-8, no binary or control characters.

Found a security issue? Please report it privately instead of opening a public issue.

---

## Building from source

BLEmote is plain Java with no Gradle and no external libraries. It builds with the standard Android command-line tools.

### Tools

On Debian or Ubuntu:

```bash
sudo apt install aapt dalvik-exchange zipalign apksigner android-sdk-platform-23 openjdk-17-jdk-headless python3 zip unzip
```

### Build

```bash
./build.sh
```

`build.sh` compiles, packages, aligns and signs `BLEmote.apk`. It reads these environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `KEYSTORE` | `../keystore.jks` | Signing keystore, **kept outside the source tree** |
| `KEYSTORE_PASS` | *(prompted)* | Keystore and key password |
| `KEY_ALIAS` | `flipkbd` | Key alias |
| `ANDROID_JAR` | Debian SDK path | `android.jar` for API 23 |

If the keystore doesn't exist, a new one is created. An APK signed with a different key can't be installed as an update over an existing one.

> **Why a patch step?** The app is compiled against API 23, which doesn't know the launcher shortcut attributes from API 25. `res/xml/shortcuts.xml` therefore uses placeholder attributes, and `tools/patch_shortcuts.py` rewrites their names and resource IDs in the compiled XML.

### Never commit signing material

`.gitignore` excludes keystores (`*.jks`, `*.keystore`, `*.p12`), `build/` and APKs. Keep your keystore and its password in a password manager.

---

## Project structure

```
AndroidManifest.xml
build.sh                     Build and sign script
tools/patch_shortcuts.py     Rewrites shortcut attributes in the compiled XML
res/                         Icons, strings, static shortcut
src/nl/zarco/flipkbd/
├── MainActivity.java        UI, connection, keyboard tab, settings
├── FlipperLink.java         BLE serial link and Flipper RPC
├── Pb.java                  Minimal protobuf encoder/decoder
├── Ducky.java               Text → DuckyScript
├── DuckyLint.java           DuckyScript checker (official + Momentum dialect)
├── ScriptEditor.java        Scripts tab: DuckyScript creator
├── FlipperScripts.java      Run scripts stored on the Flipper
├── IrRemote.java            Remote tab: IR remotes, code finder
├── Shortcuts.java           Launcher and home-screen shortcuts, signing
├── ShortcutRouter.java      Forwards shortcuts to the running app
├── ShortcutPicker.java      Launcher shortcut picker
└── PullScrollView.java      Pull-to-refresh
```

---

## Responsible use

Bad USB types on whatever computer the Flipper is plugged into. Only use it on computers you own or have explicit permission to test.

---

## Acknowledgements

- [Flipper Devices](https://github.com/flipperdevices) for the Flipper Zero, its firmware and the RPC protocol.
- [Momentum Firmware](https://github.com/Next-Flip/Momentum-Firmware).

BLEmote is an independent project and not affiliated with Flipper Devices.
