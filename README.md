# kickit

**kickit** is a simple, free web app I built (Yoed Anis) to connect my **Wahoo KICKR CORE 2**, **Zwift Cog + Click** and my **heart-rate monitors** directly in the browser, and to show the information I need during structured workouts. You don't need Zwift or a subscription, and there's nothing to install.

It runs in **Chrome on desktop (Windows/Mac/Linux) or Android**. Open the page, connect your devices over Bluetooth and ride. iPhone/Safari isn't supported, because it has no Web Bluetooth.

**Open it:** https://yoepus.github.io/kickit/

It's freely available: anyone can use it, fork it, and change or extend it however they like (MIT licence, see [LICENSE](LICENSE)). It's built around my own setup, so expect to change `workouts.json` and the settings for yours.

![Example ride image kickit generates after a session (sample data)](docs/ride-image.png)

*The ride summary image kickit generates after a session, shown here with sample data. Save or share it, then add it to your Strava activity.*

## What it does

- **ERG control** of the Kickr over Bluetooth (FTMS). The trainer holds each interval's target watts.
- **Planned workouts load automatically** from `workouts.json` in this repo. On open, today's session (or the next one) is preselected.
- **Zwift Click shifting.** In a workout, + / − move work-interval targets by ±5 W. In free ride they change between 24 virtual gears, where the app sets trainer resistance from gear, cadence, rider mass, CdA and grade.
- **ERG only where it matters.** Work intervals run in ERG; warm-ups, recoveries and cool-downs default to your own gears, cadence and grade, with the planned watts shown as "Aim". **ERG on/off** flips the current step.
- **Low-cadence steps ride on your gears by default.** In ERG the trainer holds watts, so as cadence sags the torque climbs and the pedals spiral towards a stall. Work steps with a `cad` target below 75 rpm therefore start with ERG off and the target shown as "Aim". Settings → *ERG on low-cadence steps* switches this to **Soft** (ERG, but it holds torque rather than watts once cadence falls below the band) or **On**.
- **Smoother ERG.** Each ERG step ramps in over 10 s from what you're riding. If cadence falls below the step's band (5 rpm below it in normal ERG), the target eases off in proportion and comes back at up to 6 W/s as you spin back up — no more hard halving at 35 rpm.
- **Free ride at any time.** "Free ride now" pauses the workout clock mid-interval, and "Back to workout" resumes it. After the last interval the app stays in free ride until you press Finish.
- **Concept2 SkiErg (PM5).** Workouts with `"sport": "skierg"` read watts, pace /500 m, strokes per minute, metres and HR from the PM5 (**Connect SkiErg**). There's no ERG on an air erg, so targets show as "Aim" with the matching pace; + / − move them ±5 W. Steps can be written as `"pace": "2:32"` (converted with Concept2's watts = 2.80 / (s per m)³), and `cad` is the stroke-rate band. Uploads to Strava as a Nordic ski. Wake the PM5 and leave it on its main screen to connect.
- **Heart rate** from any Bluetooth strap (Polar Verity Sense, Polar H10), or from the Kickr if it relays one.
- **Remembers devices.** After the first pairing it reconnects the Kickr, Clicks and HR on load where Chrome allows it, and otherwise offers **Connect all**. The buttons turn green when paired. It can be installed as an app (PWA).
- **Last 5 sessions** listed on the page, stored in the browser.
- **Big-number screen** built for riding: power vs target (green = within 4 %, amber = high, blue = low), interval countdown with beeps, cadence vs target range, HR as % of max, and the workout profile.

## Power: outdoor-equivalent watts

All targets in `workouts.json` are **outdoor watts as read by the 4iiii crank meter**, the numbers the training plan uses. The Kickr reads lower: a side-by-side ride on 29 Nov 2026 measured **5.4 %**. The app sends `target × (1 − offset)` to the Kickr and shows the Kickr reading lifted back to outdoor-equivalent watts. You can change the offset under Settings or in `workouts.json → config.offset`.

## Recording and Strava

**kickit uploads to Strava itself.** Connect once under Settings: Client ID + Secret from strava.com/settings/api, Callback Domain `yoepus.github.io`. Chrome's password manager can save them. After that, **Finish & save** builds a .fit file (power, cadence, HR, speed, one lap per interval) and uploads it as a Virtual Ride. The title is the workout name, and the description lists each rep. Power in the file is outdoor-equivalent: the Kickr reading + offset. The Strava credentials live only in the browser, never in this repo.

**Ride image:** after End ride, **Share ride image** makes a 1080×1080 summary (stats, power + HR over the planned blocks, each rep vs target). On Android it opens the share sheet, so you can pick Strava. Elsewhere it saves the PNG. Strava's public API doesn't allow photo uploads from non-partner apps, so the image has to be added this way.

**Garmin Edge 830 (optional fallback):** pair it to the 4iiii (power) and HR over ANT+, and **not** to the Kickr as a smart trainer. If you record on both, delete one copy on Strava.

## `workouts.json` format

```json
{
  "config": { "offset": 5.4, "ftp": 233, "mass": 94 },
  "workouts": [
    { "id": "lc-3x12-195", "dates": ["2026-12-07", "2026-12-14"], "name": "Low-cadence 3×12 @ 195 W",
      "steps": [
        { "d": 600, "w": [110, 140], "label": "Warm-up" },
        { "d": 720, "w": 195, "cad": "60–65", "work": 1, "label": "Rep 1 of 3" },
        { "d": 240, "w": 120, "label": "Recover" },
        { "d": 300, "free": 1, "label": "Free ride" }
      ] }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Stable name for the workout. Keep it when the workout is reused |
| `dates` | Days to ride it (`["2026-12-02", "2026-12-09"]`). Reuse a workout by adding a date instead of copying it. On open, the app picks today's workout, or else the next one. A single `date` still works |
| `d` | Step length in seconds |
| `w` | Target in outdoor watts. A number for steady, `[from, to]` for a ramp |
| `work` | `1` marks a work interval: + / − bias applies, and the step is summarised after the ride |
| `cad` | Cadence target shown on screen (`"60–65"`, `"90"`) |
| `sport` | On a workout: `"skierg"` for a Concept2 SkiErg session (default: bike) |
| `pace` | SkiErg steps: target pace per 500 m (`"2:32"`, or `["2:50", "2:35"]` for a ramp), used instead of `w` |
| `free` | `1` makes it a free-ride step with gears and no ERG target |
| `lowCadErg` | On a workout: `"off"`, `"soft"` or `"on"` for its steps below 75 rpm, overriding the Settings choice. Also accepted in `config` |
| `erg` | Override ERG for the step. Default: work steps ERG, others use your gears with the target shown as "Aim". The **ERG on/off** button flips it for the current step |
| `label` | Text shown during the step |

My workouts are written for my own training plan and pushed here. Replace them with yours in a fork. The app picks up changes the next time it's opened.

## Troubleshooting

- **A button won't go green:** close Zwift and the Wahoo app, because the Kickr allows only a few Bluetooth connections. Press a Click button to wake it.
- **Devices don't reconnect on reload:** Chrome sometimes drops a site's Bluetooth permissions between sessions (the old `web-bluetooth-new-permissions-backend` flag no longer exists). kickit now says so in the Connection log and shows a **Connect all** banner: each tap opens the device list for the next device that isn't connected. Things that make Chrome forget: "Delete site data when all windows close" being on, clearing browsing data, or pressing **Forget all devices**. You can see what Chrome still allows at `chrome://settings/content/bluetoothDevices`. Installing kickit as an app (**Install kickit** button, or Chrome menu → Install) may keep permissions better.
- **A device drops mid-ride:** kickit keeps retrying (every 10 s at most) with a "Reconnecting…" banner, and if it's the Kickr, the workout clock and recording hold until it's back, then resume the same step.
- **ERG feels far harder than the watts at low cadence:** ride the big chainring (with a cassette, a middle cog ~17 t) so the flywheel spins faster and the trainer reacts less, or leave low-cadence steps on your gears (the default).
- **Click presses do nothing:** Settings → Teach Click buttons, then press + and −. If that fails, copy the Connection log.
- **Closed the tab or the phone killed the page mid-ride?** The ride is saved in the browser every 5 seconds. Reopen kickit and an **Unfinished ride** banner offers **Resume**, **End & upload** or **Discard** (kept for 12 hours).
- **"Release trainer"** in Settings ends ERG control, for example before switching to another app.

## Using it for your own setup

1. **Fork** this repo and turn on GitHub Pages (Settings → Pages → Deploy from branch `main`, `/ (root)`).
2. Edit `workouts.json`: set your FTP, weight and trainer offset in `config`, and add your workouts.
3. Open your Pages link in Chrome, connect the trainer, Click and HR, then run **Settings → Teach Click buttons** once.
4. Optional: create your own Strava API app (Callback Domain = your `github.io` domain) for automatic uploads.

Everything is one file, `index.html`, plain HTML/CSS/JS with no build step. Pull requests and forks are welcome.
