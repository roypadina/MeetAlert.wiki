# The Popup

The desktop alert is one instrument, meant to be read from across the room: a large
monospaced-digit countdown, and a colour that carries urgency rather than decoration. It comes in
three styles, and by default it changes style as the meeting goes on.

![MeetAlert alert, Island style, open](https://raw.githubusercontent.com/roypadina/MeetAlert/main/docs/screenshots/popup.png)

## States

| State | When | Colour | Countdown |
|---|---|---|---|
| Starting in | more than 60 s before the start | cyan | minutes — `3` / `min` |
| Starting in | 60 s or less | amber | seconds — `35` / `sec` |
| Started | at or after the start | coral | `now`, then `+2` / `min late` |
| Not acknowledged — phone alerted | escalation has pushed to your phone | keeps the state colour | unchanged; a bell replaces the state icon |

Urgency is never carried by colour alone: the state word, the SF Symbol beside it and the
countdown's unit all change together. The escalating state also replays a sound, so an alert that
has already reached your phone is obvious on the desktop too.

An unanswered popup closes by itself at the scheduled meeting end (Settings → Alerts →
Auto-dismiss: meeting end, a custom number of minutes after the start, or Never). It is never
closed before 5 minutes after the last alert time, and closing it also cancels the meeting's
remaining reminders and snoozes. See [Configuration](Configuration).

## Alert styles

| Style | Look | Default for |
|---|---|---|
| **Island** | an always-dark tab hugging the top edge — icon, state word, countdown — that opens downward into the full alert | before the meeting |
| **Capsule** | a rounded pill — icon, countdown, title, the filled Join and a `…` — that opens into the full row of actions | after it starts |
| **Hairline** | a flat card with a thin edge, always fully open | when unanswered |

Island and Capsule are compact until you need them: they open when you point at them or click
them, in the last minute, once the meeting has started and once escalation has pinged your phone.
Hover is never the only way in. Escalation looks different per style: Island glows, Capsule's bell
pulses, Hairline sweeps a thin signal line across its top edge.

### Choosing styles

**Settings → Alert Style** has one row per moment:

| Row | Moment | Default |
|---|---|---|
| Before the meeting | `upcoming` | Island |
| After it starts | `started` | Capsule |
| When unanswered | `unanswered` (escalation has pinged your phone) | Hairline |

Each row has a style picker and a **Preview** button that shows a sample alert in that moment.
**Restore Defaults** brings back Island → Capsule → Hairline. The choice is saved as
[`alertStyles`](Configuration); an open alert keeps the styles it opened with, and a change applies
to the next alert.

An alert switches style in place when its moment changes, but never while your pointer is on it or
it has keyboard focus: the switch waits until 0.3 s after the pointer leaves (or focus goes), so a
button never jumps out from under a click. Escalation's sound and phone push are not delayed.

## What's on the alert

- **Countdown** — monospaced digits so it doesn't jitter as it ticks, updating every second.
- **Title** — the meeting title.
- **Meta row** — the meeting's time range, its calendar (colour dot + name, see
  [`calendarColors`](Configuration)), and either the detected video provider (`Zoom`,
  `Google Meet`, `Teams`, …) or `In person` for a meeting with a physical address.
- **Actions** — `Join <provider>` is the single filled button; then `Snooze 5m`, `Dismiss`,
  `Ignore` / `Ignore series`, and a `More` menu with `Snooze 1 min` and `Snooze until start`.
  With no meeting link, `Dismiss` becomes the filled button — there is always exactly one. The
  other buttons have a soft fill and no outline.

## Guide

The status menu's **MeetAlert Guide** is a five-page illustrated tour: alerts, alert styles, the
phone, the menu bar, and calendars and ignores. After an update, **What's New in MeetAlert**
shows the new pages; turn the automatic window off in Settings → Menu Bar → Guide. **Welcome
Guide…** still reopens the first-launch Welcome window.

## Keyboard

Shortcuts become live once you **click the alert**. That click makes the panel the key window
*without* activating MeetAlert or stealing focus from whatever you were typing in — before it,
every keystroke still goes to the app you were using, which is the correct behaviour for an
alert that must not hijack input.

| Key | Action |
|---|---|
| `↩` | Join (or Dismiss, when there's no link) |
| `J` | Join |
| `5` | Snooze 5 min |
| `1` | Snooze 1 min |
| `T` | Snooze until start |
| `esc` | Snooze 5 min — "go away, come back", never a silent final dismissal |
| `⌘D` | Dismiss |
| `⌘⇧I` | Ignore / Ignore series |

Dismiss and Ignore deliberately require modifiers: both are final (Dismiss acks the whole
occurrence, Ignore is permanent), and a clicked card is the key window — a bare letter would let
ordinary typing kill an alert.

## Stacking

Multiple due alerts stack downward from the top centre of whichever screen your mouse is on,
newest last, with the survivors sliding up when one is closed. If more alerts arrive than fit on
the screen, extra panels overlap the last slot rather than drawing off-screen. A compact Island
or Capsule takes only its compact height in the stack; opening one overlaps the alert below and
brings it to the front.

Each meeting occurrence has at most one popup. A newer alert for the same meeting (the at-start
one after the 3-minute one, say) replaces the earlier popup and takes over its escalation, and a
snooze that ends while another popup for that meeting is open is dropped. Different meetings
still stack as above.

## Accessibility

- **Increase Contrast** — the translucent material is replaced by an opaque background with a
  2 pt edge, and every button except the filled one gets a 1.5 pt outline so it still reads as a button.
- **Reduce Motion** — the slide-in, slide-out, reflow, the style crossfade and the escalation
  pulse, glow or sweep all drop to plain fades or a static mark; the countdown stops animating its
  digit transitions.
- Every action keeps a text label (no icon-only buttons), and all text/background pairs are at
  least 4.9:1 in both light and dark appearance.
