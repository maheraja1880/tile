# Prisma — Server-Driven UI demo

Native Android (Jetpack Compose) and iOS (SwiftUI) catalogue apps that render UI live from a JSON document broadcast over WebSocket. Edit the JSON on a Mac, both apps re-render in real time.

---

## Try the Android APK

A pre-built debug APK is at [`releases/prisma-catalogue-debug.apk`](releases/prisma-catalogue-debug.apk).

```bash
adb install releases/prisma-catalogue-debug.apk
```

Or drag the file onto a running emulator window. After install, start the dev server below, then open the **Server-driven** section in the app's sidebar.

---

## 1. Start the dev server

First time only — install Node deps:

```bash
cd sdui-server
npm install
cd ..
```

Then start it from the repo root:

```bash
./startserver
```

You should see:

```
[sdui] http://localhost:7331  ws://localhost:7331/ws
```

Open `http://localhost:7331` in a browser to confirm. Leave this terminal running.

---

## 2. Switch layouts with `./sdui`

In a second terminal at the repo root:

```bash
./sdui                  # list all 10 layouts (5 screens × A/B variants)
./sdui set 1a           # paywall variant A
./sdui set 1b           # paywall variant B  ← swap mid-demo, both apps update
./sdui set 1            # shorthand for 1a
./sdui set 3b           # feed variant B
./sdui set 5a           # promo variant A
./sdui next             # cycle 1a → 1b → 2a → 2b → … → 5b → 1a
./sdui demo             # interactive: pick layout, edit individual text fields
```

| ID | Layout | What it looks like |
|---|---|---|
| 1a / 1b | paywall    | Subscription paywall — A standard / B free-trial |
| 2a / 2b | onboarding | Welcome step — A welcome / B platform picker |
| 3a / 3b | feed       | Article feed — A image cards + tabs / B numbered list |
| 4a / 4b | profile    | Settings — A centred avatar / B row header + quick actions |
| 5a / 5b | promo      | Limited-time promo — A 30% Pro / B 50% Premium |

You can also edit `sdui-server/layout.json` directly — the server watches it and broadcasts on every save.

---

## 3. WebSocket URLs

Hardcoded constants — change these for real-device testing.

| Platform | URL | Where to edit |
|---|---|---|
| Android emulator | `ws://10.0.2.2:7331/ws` | `android-catalogue/catalogue/src/main/java/.../sdui/SduiScreen.kt` |
| iOS Simulator / Mac | `ws://localhost:7331/ws` | `ios-catalogue/App/SDUI/SDUIScreen.swift` |
| Real device | `ws://<your-mac-LAN-IP>:7331/ws` | edit the same file |

---

## Build from source

### Android

```bash
cd android-catalogue
./gradlew :catalogue:installDebug
```

### iOS

```bash
brew install xcodegen           # one-time
cd ios-catalogue
xcodegen generate
open Prisma.xcodeproj
# ⌘R in Xcode picks a simulator
```

---

## Debugging

The waiting screen in-app shows the connection state and a 4-step diagnostic if the server can't be reached. Device logs:

```bash
adb logcat -s SDUI:*    # Android — connection lifecycle + frame heads
# iOS — filter the Xcode console for [SDUI]
```

If the app sticks on "Connecting…":

1. Confirm `./startserver` is running and `http://localhost:7331` opens in a browser.
2. Real device? Edit the WS URL constant to use your Mac's LAN IP instead of `10.0.2.2` / `localhost`.
3. Reinstall the APK — the cleartext / ATS exception is in the binary.
