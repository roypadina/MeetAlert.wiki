# MeetAlert Wiki

MeetAlert is a macOS menu-bar app that makes meeting reminders hard to miss: a desktop popup
that stays until you act or the meeting ends, a phone push via [ntfy](https://ntfy.sh), and an urgent re-push if
nobody acknowledges in time. Start with the [README](https://github.com/roypadina/MeetAlert#readme)
for the pitch and quick install; this wiki goes deeper on setup and day-to-day config.

## Pages

- **[The Popup](The-Popup)** — the alert itself: urgency states and colours, the three alert
  styles (Island, Capsule, Hairline) and the per-state style settings, what every button does,
  the keyboard shortcuts, stacking, and the accessibility behaviour.
- **[Installation](Installation)** — Homebrew and build-from-source, Gatekeeper/quarantine,
  calendar permission, the login item.
- **[ntfy Setup](ntfy-Setup)** — picking a topic, subscribing on your phone, and the Android/iOS
  specifics for getting urgent-priority pushes to actually bypass Do Not Disturb / Focus mode.
- **[Configuration](Configuration)** — every `config.json` field with examples, plus
  `state.json`'s `ignoredKeys`/`alertedKeys` semantics and how to un-ignore something by hand.
- **[Troubleshooting](Troubleshooting)** — no alerts firing, sync lag, missing menu-bar icon,
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.
  re-prompted calendar permission after a rebuild, escalation not bypassing DND, "app is
  damaged" on launch.

## Quick facts

- Seven Swift files, one Swift Package executable, no Xcode project. `./build.sh` builds and
  ad-hoc-signs `build/MeetAlert.app`.
- All state lives under `~/.config/meetalert/` — `config.json` (yours to edit) and `state.json`
  (app-owned, tracks what's already alerted, ignored, and the last morning-agenda date).
- `MEETALERT_TEST=1` runs a fully headless self-test — no calendar access requested, no TCC
  prompt, always "present" (never away), single-urgent escalation, no agenda push —
  useful for verifying the ntfy/escalation pipeline without waiting for a real meeting.
- Multiple alerts per meeting, away-aware and repeating escalation, one-tap Join, and an
  optional morning agenda push are all covered on the
  [Configuration](Configuration) page.

## Support

If MeetAlert saves you from walking into a meeting 10 minutes late, you can support its development — it's optional and always appreciated.

Once in a while, MeetAlert asks too. A small receipt card shows up two minutes after a meeting ends. It only appears after the app has caught more than 32 meetings for you, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. It waits until you're settled: not typing, no menu open, not on a call, no alert or snooze still pending, and not right after the Mac wakes; if that takes more than 30 minutes, it skips this meeting. Left unanswered for 5 minutes (2 if you walk away), or when a call, the next meeting alert or sleep comes first, it closes and counts as a snooze. It never shows during a meeting and never takes keyboard focus.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)

A ⭐ on the repo helps just as much.
