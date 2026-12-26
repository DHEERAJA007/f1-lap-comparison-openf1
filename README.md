# F1 Lap Comparison (OpenF1)

Compare any two Formula 1 drivers, lap by lap, in one notebook. Pick the year,
race, session, drivers and laps from dropdowns, then hover over interactive
charts to read the numbers and build your own analysis.

Built on the free [OpenF1 API](https://openf1.org).

**No API key is needed.** Past sessions from 2023 onwards are free, with no
account.

## Setup

You need Python 3.10 or newer. On Windows:

```bash
python -m venv .venv
```

```bash
.venv\Scripts\activate
```

```bash
pip install -r requirements.txt
```

On macOS or Linux, activate with `source .venv/bin/activate` instead.

## Run it

```bash
jupyter notebook f1_telemetry_analyzer_openf1.ipynb
```

In VS Code, open the file and choose `.venv` as the kernel.

Then choose **Run All**. The panel at the top fills in and starts on the wet
2024 Belgian Grand Prix qualifying session, Verstappen vs Leclerc.

The panel only works while the notebook is running, so choose **Run All** each
time you open it. You need an internet connection.

## Use the panel

1. Pick **Year**, **Race** and **Session**, then press **1. Load session**.
2. Pick **Driver 1**, **Driver 2** and a **lap** for each, then press
   **2. Compare**.
3. Click the buttons to open each view, and hover over the charts.

| Lap choice | Meaning |
|---|---|
| Official | The lap that set the driver's grid place. Use it for pole battles |
| Fastest | The best lap of the session, skipping deleted laps |
| Lap 14: 1:12.353 soft | One exact lap. Each driver can use a different lap |

Fastest can mislead in qualifying if the weather changed. The Note warns you
when it picks a different lap from the one that set the grid.

## The views

| View | What it shows | Source |
|---|---|---|
| Telemetry | Speed, throttle, brake, gear and gap, with corner numbers | Real data |
| Car replay | Both cars running the lap together, with live readouts | Real data |
| Racing line | Both drivers' lines on the track | Real data |
| Track map | Track coloured by speed difference, speed, throttle, gear or DRS, with marshal posts | Real data |
| Track dominance | Who was faster in each of 25 mini-sectors | Real data |
| Sectors | Official sector times and gaps | Real data |
| Corners | Entry, apex, exit and braking for every corner | Real data |
| Lap times | Every lap by both drivers, with tyres and speed trap | Real data |
| Tyres | Degradation in each stint | Real lap times, assumed fuel effect |
| Fuel | How hard each lap worked the engine, and lift and coast | **Estimate** |
| Aero | Speed trap against lap speed for the whole field | **Estimate** |
| Conditions | Weather, rain, pit stops, flags and race control messages | Real data |
| Note | A written note to a race engineer, also in `summary.txt` | Calculated |

### Controls

- Scroll to zoom the track charts, drag to move, and double-click to reset.
- In **Racing line**, pick a turn from the menu to zoom straight to it. The
  first driver is solid and the second is dashed.
- Charts are labelled by turn. The spacing still matches the real track, so
  long straights look long.
- Click a name in a legend to hide or show it.
- The camera icon on each chart saves a sharp PNG of exactly what you see.
- In **Car replay**, tick **Follow cars** to zoom in on the gap between them.
  Use the speed list for slow motion, and drag the slider to any moment.

### Reading the corner numbers

| Measure | Meaning |
|---|---|
| Entry | Speed where braking starts. With no braking, 80 m before the apex |
| Apex | Lowest speed in the corner. With no dip, speed at the marker |
| Exit | Speed 80 m after the apex, at the same spot for both drivers |
| Brakes | Metres before the corner marker. Smaller means braking later |

## What is an estimate

F1 does not publish everything, so some views work from driving data.

- **Tyres** use real lap times, but the fuel correction assumes 110 kg at the
  start and 0.03 s per kg. A negative figure does not mean the tyre improved:
  the track got faster than the tyre wore. This view needs a race or long run.
- **Fuel** is not real fuel data. The index adds up throttle × RPM, so use it to
  compare two laps, not as kilograms.
- **Aero** is not real downforce data. It reads the setup from speed patterns. A
  tow adds top speed, and it is most reliable in qualifying.

## What gets saved

Results go to `outputs/<year>_<event>_<session>_<drv1>_vs_<drv2>/`:

| File | What it is |
|---|---|
| `summary.txt` | The written note |
| `telemetry.csv`, `corners.csv` | The readings, ready for Excel |
| `.html` files | Each view you opened, as a page that works in any browser |

## The API, limits and login

- **Seasons:** 2023 onwards. For 2021 and 2022, use `f1-lap-comparison-fastf1`.
- **Free limit:** 30 requests a minute. The notebook waits between requests and
  saves every answer in `./cache`, so a repeat is instant and uses no limit. It
  retries by itself if OpenF1 is busy.
- **Corner numbers and marshal posts** come from MultiViewer's public track
  data, because OpenF1 does not have them. If that service is down, corners are
  detected from speed instead, and the numbers may not match the track map.

**Login (optional).** OpenF1 uses a username and password, not an API key. You
only need one for live data, which is a paid plan, or a higher download limit.
If you have an account, create `openf1_login.txt` next to the notebook with
these two lines filled in:

```
username=
password=
```

The file is listed in `.gitignore`, so git will not upload it. This sign-in has not been tested with a
real account.

## How it works

The sections below the panel explain each step next to its code. The key ones:

- **Lining up the laps.** Distance comes from adding up speed over time, so the
  same corner lands at slightly different distances for each driver. At 70 km/h
  a 9 m error creates a false 0.45 s gap. The second car's X/Y position is
  matched to the first car's line to correct this.
- **Fixing OpenF1's lap start times.** Lap times are exact, but the start stamps
  wobble by up to 0.1 s. The notebook finds when the second car really reached
  the first car's start point, and shifts its clock to match.
- **Anchoring to sector times.** Official sector times are exact, so the two
  laps are pinned together at each sector line.
- **Checking the result.** The notebook also lines the laps up without sector
  times and compares that with official timing. The panel warns you if it is
  off by more than 0.08 s.
- **Finding the cause.** Each corner's change in gap is split into braking, apex
  and exit. The three add up exactly, so the cause is measured time, not a guess.

## Limits of the data

- **Sampling**: telemetry arrives about four times a second. Treat differences
  under about 20 m or 2 km/h as hints, not proof.
- **Between sector lines**: the gap is accurate to about 0.05 s, so do not quote
  very small gains within a sector.
- **Short gap spikes**: in very slow corners, a few metres of position noise is
  worth tenths of a second. Trust a change in the gap that stays, and ignore a
  spike that reverses straight away. The note gives the net figure when a
  neighbouring corner undoes a swing, and that is the number to quote.
- **Racing lines**: differences of a few metres may be noise.
- **Causes**: the data shows what the car did, not why. A tow, a tyre or a setup
  choice can look just like driver technique.

## Related projects

- `f1-lap-comparison-fastf1`: the same comparison for the 2021 and 2022 seasons.
- `f1-tyre-strategy`: tyre degradation and race strategy planning.

## Disclaimer

This is an unofficial, personal project. It is not associated with Formula 1,
the FIA or any team. F1 and related marks belong to their owners.

## Licence

MIT. See [LICENSE](LICENSE).
