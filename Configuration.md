# Configuration

MeetAlert stores everything under `~/.config/meetalert/`:

- **`config.json`** — yours to edit. Written with defaults on first launch, and **re-read every
  30 seconds**, so a hand edit or a change in the Settings window applies live, no restart.
- **`state.json`** — app-owned bookkeeping (what's already alerted, what's permanently
  ignored). **Only read once, at launch** — see [below](#stat-json) if you need to hand-edit it.

## config.json fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `alertMinutesBefore` | [Int] | `[3, 0]` | One alert per entry. Positive = minutes before start, `0` = at start, negative = that many minutes *after* start (a late alert). Deduplicated and sorted descending on load — e.g. `[10, 3, -5]`. If several offsets of the same meeting are due in one scan (event synced in late), they collapse into a single alert (the latest due one) instead of stacking popups. |
| `autoDismiss` | String | `"meetingEnd"` | When an unanswered alert closes by itself. `"meetingEnd"` = at the scheduled meeting end, `"afterStart"` = `autoDismissMinutes` after the start, `"never"` = stays until you act (the behaviour before 1.11.0). Expiry also cancels that occurrence's remaining reminders and snoozes; phone notifications already delivered stay on the phone. An alert never closes before 5 minutes after the last alert time, so zero-length events and late alerts still show. |
| `autoDismissMinutes` | Int | `15` | For `"afterStart"`: minutes after the meeting starts (1–1440). Snoozing and later offsets do not restart it. |
| `lateAlertMinutes` | Int | `10` | Still fire a missed alert up to this many minutes *after* its scheduled time — covers the lag between an event landing in Google/Exchange and macOS's local calendar cache picking it up. |
| `escalationSeconds` | Int | `120` | Seconds between each escalation re-push. Never continues past 15 minutes after the meeting's start regardless of `escalationSeconds`. If an alert itself first fires later than that 15-minute mark, there's no escalation window left at all — just the one initial push, no re-pushes. |
| `escalationRepeats` | Int | `3` | How many urgent re-pushes before MeetAlert gives up on one alert. Raise it, with a shorter `escalationSeconds`, to replace ntfy's insistent ring with repetition MeetAlert controls — an ACK stops these, ntfy's insistent ring [cannot be stopped](ntfy-Setup#leave-keep-alerting-for-highest-priority-off). Test mode always caps at one resend. |
| `awayIdleSeconds` | Int | `120` | Seconds of idle time (mouse/keyboard) — or an immediately-detected screen lock — before MeetAlert treats you as away from the Mac. Away changes only the *first* push: it goes out at urgent priority right away instead of high priority with a grace window. |
| `urgentAtDesk` | Bool | `false` | `true` = a regular alert's first push goes out at urgent priority even when you're at the Mac, not only when away. Answering an earlier alert (Mac or phone) still cancels the later ones, so only regular alerts you left unanswered ring. Settings → Alerts → *Urgent even at the Mac*. |
| `urgentMinutesBefore` | Int or `null` | `null` | Alerts at this many minutes before the start or later (`0` = the at-start alert) go out urgent even when you're at the Mac, until you answer; earlier alerts stay high. `null` = off. Settings → Alerts → Timing → *Urgent near the start*. |
| `travelLeadMinutes` | Int | `30` | An extra alert offset added automatically for meetings whose `location` field is a physical address rather than a video-call link (i.e. non-empty, containing no `://`, and not just the `Google Meet` / `Google Meet (instructions in description)` label). This heads-up never rings the phone: it sends one high-priority push, never goes urgent (not even when away) and never escalates; an ACK on it still finishes the meeting. Escalation starts with your next regular alert. If no regular alert comes after it, it behaves like a regular alert. |
| `headsUpMinutes` | Int or `null` | `null` | An extra early alert for every meeting, this many minutes before the start (5, 10, 15, 20 or 30). Like the travel lead: one high-priority (non-urgent) phone push that never rings while a later alert follows. Dismissing it skips the other early alerts and keeps the at-start alert on the Mac and phone, which then never rings. On the same minute as one of your alert times it is that regular alert; with no at-start alert configured, answering it ends the meeting's alerts. `null` = off. Settings → Alerts → Timing → *Heads-up alert*. |
| `agendaTime` | Int? | `null` | Minutes since midnight (local time, `Calendar.current`) to push a one-time daily agenda summary via ntfy — e.g. `619` = 10:19; the Settings **Phone** tab has a proper time picker. `null` disables it. A legacy `agendaHour` value is migrated (×60) automatically. |
| `ignoreAllDay` | Bool | `true` | Skip all-day events. |
| `ignoreKeywords` | [String] | `[]` | Case-insensitive substring match against the event title; any match skips the event. |
| `ntfyServer` | String | `"https://ntfy.sh"` | Base URL of your ntfy server. |
| `ntfyTopic` | String | `""` (empty) | Your private ntfy topic. **Empty means phone push is off entirely** — desktop popups still fire, nothing goes to your phone or gets escalated. See [ntfy Setup](ntfy-Setup). |
| *(Keychain)* | String | empty | **Access token** and **fallback topic URL**: set in Settings → Phone, stored in the macOS Keychain (not in `config.json`). See [ntfy Setup](ntfy-Setup#4b-password-protected-server-access-token-fallback). |
| `calendarColors` | [String: String] | `{}` | Per-calendar colour for the alert popup's calendar dot, keyed by EventKit calendar identifier with a `"#RRGGBB"` value — e.g. `{"ABC-123": "#7C5CFF"}`. A calendar with no entry (or an unparseable value) uses the colour macOS already shows for it in Calendar.app, so the default `{}` looks like your calendar app. Set it from the Settings **Calendars** tab, which writes the identifier for you. |
| `alertStyles` | [String: String] | `{}` | Alert style per moment: keys `upcoming` (before the meeting), `started`, `unanswered`; values `island`, `capsule`, `hairline` — e.g. `{"upcoming": "hairline"}`. A missing or unknown entry uses the default ladder Island → Capsule → Hairline. Set it from the Settings **Alert Style** tab. |
| `groupAlwaysExpanded` | Bool | `false` | Two or more alerts at once show as one group. `false` = a row opens when you click it, `true` = every row is open. Started and unanswered meetings are always open. Set it from Settings → Alert Style → Alerts in a group. |
| `menuBarModeBuiltIn` | String | `"full"` | Menu bar text while only the built-in display is active. `"full"` = time and title (`in 12m · Standup`, `20m left · Standup`), `"timeOnly"` = the same without the title (`in 12m`), `"minimal"` = the icon plus a countdown (`12m`; whole hours from 60 minutes, so `1h` for 60–119). Set it from the Settings **Menu Bar** tab. Warnings ("no calendar access") always show their text. Added in 1.12.0. |
| `menuBarModeExternal` | String | `"full"` | Same choices, used whenever any external display is connected (including mirroring, clamshell and Sidecar; a Mac without a built-in display always uses this one). macOS draws one menu bar item on every display, so this also applies to the built-in screen while a monitor is plugged in. MeetAlert switches the moment a display is connected or disconnected. |
| `calendarIds` | [String]? | `null` | `null` watches every calendar. A non-empty list of EventKit calendar identifiers restricts MeetAlert to just those — set this from the Settings **Calendars** checklist rather than typing identifiers by hand. `[]` (every calendar unticked) means **watch nothing, deliberately** — menu bar shows "no calendars selected", no fallback, no warning. A non-empty list that resolves to zero *live* calendars is different: that's treated as **stale** (e.g. an account was re-added and identifiers rotated), so MeetAlert falls back to every calendar and raises the ⚠︎ warning instead of going silently dead. A partial match (some ids resolve, some don't) just uses whatever matched, no warning. |

Declined invites (events where you're a participant marked `.declined`) are always filtered out
— there's no config field for it.

The Settings window (menu bar icon → **Settings…**, a window of its own with toolbar tabs **Alerts / Alert Style / Ignore / Calendars / Phone / Menu Bar**; it comes to the front, remembers the last tab, and reopening MeetAlert from Finder, Raycast or the Dock opens it)
covers every field above except raw file editing convenience — it's bound directly to the same
config object, so GUI edits and file edits are equivalent and interchangeable. The **Ignore** tab
additionally manages `state.json`'s ignore lists: pre-ignore any meeting in the next 7 days
(recurring ones: "This time only" / "Whole series") and un-ignore anything with one click.

In **Settings → Alerts**, the *Timing* numbers are steppers with fixed ranges: `lateAlertMinutes`
2–30, `escalationSeconds` 30–600 (steps of 30), `escalationRepeats` 1–20, `awayIdleSeconds`
60–600 (steps of 30), `travelLeadMinutes` 10–120 (steps of 5), and under *Auto-dismiss*
`autoDismissMinutes` 1–1440 (steps of 5). A hand-edited `config.json` can
hold other values; the steppers just clamp what you pick in the GUI.

**Menu bar:** every upcoming meeting with a video-call link is a clickable *Join* row. It opens
the link and ends that meeting's alerts, even before the first one fired (the next occurrence of a recurring meeting still alerts). While an alert is up, a **Current Alert** section offers
Join, Snooze 5 Minutes and Dismiss. The menu also has **Check for Updates…** (it reads **Install Update X.Y.Z…** once one is found), **Settings…** (⌘,), **About MeetAlert**,
**Welcome Guide…** (reopens the Welcome window), **MeetAlert Guide** (a short illustrated tour; hold ⌥ for every What's New page), **What's New in MeetAlert** (once there is news; it reads "· New" until you open it), **Support on Ko-fi**, **Edit Config File…** and **Quit MeetAlert** (⌘Q). If calendar access is off, a row
opens the right page in System Settings.

**URL scheme** (Shortcuts, Raycast, `open`): `meetalert://settings`, `meetalert://snooze` (the current alert,
5 minutes) and `meetalert://dismiss` (the current alert).

### Example: quieter defaults, self-hosted ntfy

```json
{
  "alertMinutesBefore": [5],
  "lateAlertMinutes": 15,
  "escalationSeconds": 180,
  "awayIdleSeconds": 180,
  "travelLeadMinutes": 30,
  "agendaTime": 420,
  "ignoreAllDay": true,
  "ignoreKeywords": ["focus time", "lunch", "OOO"],
  "ntfyServer": "https://ntfy.example.com",
  "ntfyTopic": "meetalert-9f3a1c7b2e",
  "calendarIds": null
}
```

## state.json

```json
{
  "ignoredKeys": [],
  "alertedKeys": [],
  "snoozedUntil": {},
  "lastAgendaDay": ""
}
```

`ignoredKeys` entries are shaped `"<identifier>|<epoch>"`, where `<identifier>` is the calendar
event's EventKit identifier (falling back to its title if that's ever missing) and `<epoch>` is
the meeting's start time as Unix seconds — so each entry pins *one occurrence*. Recurring
meetings ignored whole live in `ignoredSeriesIds` instead (just the event identifier, no epoch),
and `ignoredTitles` maps either kind of id to the human label shown in Settings → Ignore.

`alertedKeys` entries are shaped `"<identifier>|<epoch>@<offset>"` — one key per
(meeting occurrence, `alertMinutesBefore`/`travelLeadMinutes`/`headsUpMinutes` entry) pair, since each offset
alerts independently. Dismissing/ACKing an alert, or joining from the Mac, additionally writes a literal `@dismissed`
suffix (`"<identifier>|<epoch>@dismissed"`) instead of a numeric offset — that key suppresses
*every* remaining offset of that occurrence, so a dismissed meeting never alerts again. Dismissing or ACKing the heads-up alert instead marks the other before-start
offsets alerted and writes `"<identifier>|<epoch>@quiet"`: the at-start alert still comes, but never rings the phone. Join on the Mac writes `@dismissed` from the heads-up alert too.

- **`alertedKeys`** — every (meeting, offset) pair that's already alerted — plus every occurrence
  that's been dismissed outright (`@dismissed`) — so none of it re-fires. Pruned automatically:
  any key whose embedded epoch is more than 24 hours old is dropped the next time state is saved.
  You generally never need to touch this.
- **`ignoredKeys`** — single occurrences you've ignored (popup/menu button on a one-off, or
  "This time only" in Settings → Ignore) — this ignores *all* of that occurrence's offsets.
  Pruned the same way as `alertedKeys` (entries whose embedded epoch is more than 24 hours old
  are dropped) — a specific occurrence's epoch never recurs, so keeping the key past that point
  protects nothing.
- **`ignoredSeriesIds`** — recurring series ignored whole ("Ignore series" on the popup, the menu
  button on a recurring meeting, or "Whole series" in Settings → Ignore). Never pruned — remove
  via Settings → Ignore.
- **`ignoredTitles`** — id → display label for the Settings ignored list; cleaned up automatically
  when its entry goes away.
- **`snoozedUntil`** — alertKey → the date/time to re-show that alert's popup. Persisted so a
  snooze survives a restart or a crash instead of silently turning into a missed meeting. Pruned
  the same way as `alertedKeys` (entries more than 24 hours old are dropped).
- **`lastAgendaDay`** — `"yyyy-MM-dd"` of the last date the morning-agenda push was sent, so it
  fires at most once per day. Empty string means it's never sent one. Only relevant when
  `agendaTime` is set.

### Un-ignoring something

Because `state.json` is only loaded at app launch, editing it by hand requires a restart to
take effect (unlike `config.json`, which live-reloads):

1. Quit MeetAlert.
2. Open `~/.config/meetalert/state.json` and remove the key from `ignoredKeys` (you'll need the
   event's identifier and start epoch — if you don't have them handy, it's usually faster to
   just clear the whole array and accept you'll get re-alerted for everything still ahead of
   you).
3. Relaunch MeetAlert.
