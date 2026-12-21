# DuoControl Clear (native)

A native SwiftUI + WidgetKit + AppIntents port of the DuoControl Clear Scriptable project.

## Before you push — one edit

Open `project.yml` and change:

    DUO_APP_GROUP: group.com.YOURUSERNAME.duocontrol.clear

Replace `YOURUSERNAME` with your Apple ID username (the part before `@`).

## Build with GitHub Actions

1. Push this repository to GitHub.
2. Actions -> "iOS Unsigned IPA" -> Run workflow.
3. Download the artifact `DuoControlClear-unsigned-ipa`.
4. Extract `DuoControlClear-unsigned.ipa`.

## Install with Sideloadly (free Apple ID)

1. Install Sideloadly on Windows or macOS.
2. Connect iPhone, unlock, tap "Trust This Computer".
3. Drag the IPA into Sideloadly, select your device, enter your Apple ID.
4. Complete 2FA.
5. On iPhone: Settings -> General -> VPN & Device Management -> Trust your Apple ID.
6. If Developer Mode is offered: Settings -> Privacy & Security -> Developer Mode -> On -> restart.
