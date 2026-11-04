# Installation

## Requirements

macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary)

## Homebrew (recommended)

```bash
brew install --cask roypadina/tap/meetalert
```

## Updating

MeetAlert 1.9.0 and later ask once whether to check for updates automatically; with your yes they check once a day and ask before installing a new version. Check by hand with **Check for Updates…** in the About window. An update installed this way needs no `xattr` step. Homebrew works too: `brew upgrade --cask meetalert`.

## Build from source

```bash
git clone https://github.com/roypadina/MeetAlert.git
cd MeetAlert
./build.sh
open build/MeetAlert.app
```

`build.sh` runs `swift build -c release`, assembles `build/MeetAlert.app` (copies in
`Info.plist` and the built binary), and ad-hoc-signs it with `codesign --sign -`. There's no
Xcode project to open — it's a plain SwiftPM executable target.

If you want it in `/Applications` instead of running from the build folder:

```bash
cp -R build/MeetAlert.app /Applications/
open /Applications/MeetAlert.app
```

## Gatekeeper / "app is damaged" or "can't verify the developer"

MeetAlert releases are **self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway)** — there's no paid Apple Developer ID behind it.
macOS will complain the first time you open it. Either:

- Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to MeetAlert (right-click → Open no longer works on macOS 15+), or
- Clear the quarantine flag once from Terminal:
  ```bash
  xattr -dr com.apple.quarantine /Applications/MeetAlert.app
  ```

This only affects the *first* launch of a given build. Because the ad-hoc signature is
recomputed on every `./build.sh` run, rebuilding from source can trigger this (and the calendar
permission prompt below) again — that's expected, not a bug.

## Calendar permission

On first launch, macOS prompts for **Calendar** access (`NSCalendarsFullAccessUsageDescription`
in `Info.plist`). MeetAlert can't see any events without it. If you accidentally deny it, the
menu bar will show `⚠︎ no calendar access` — re-grant it under **System Settings → Privacy &
Security → Calendars → MeetAlert**, then relaunch.

## Login item

MeetAlert does **not** add itself to Login Items silently. On first launch the **Welcome** window
offers an **Open at Login** switch (reopen the window any time from **Welcome Guide…** in the status menu); you can change it any time in **Settings → Alerts → Open at
Login**, or in **System Settings → General → Login Items & Extensions**. (The app has to be in
`/Applications` for the switch to work.) If macOS shows it as "needs approval", the switch has an
**Allow in Login Items…** button that opens the right System Settings page.
