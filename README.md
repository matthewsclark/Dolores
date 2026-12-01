# Dolores River & McPhee

An unofficial, live dashboard for the Dolores River basin in southwest Colorado: snowpack, headwater gauges, McPhee Reservoir storage and spill odds, irrigation diversions, and the lower river from Slick Rock to Cisco.

Live at **https://matthewsclark.github.io/Dolores/**

## How it works

- `index.html` is the whole app. When someone opens it, their browser pulls current readings straight from public government feeds (USGS, NOAA's National Water Prediction Service, Colorado DWR, NRCS SNOTEL). There's no server and no API key.
- `snapshot.json` is a saved copy of the same data, rebuilt every 3 hours by `.github/workflows/refresh-snapshot.yml` running `tools/build_snapshot.py`. The page uses it when the live feeds can't be reached, and for the water-year peak at Dolores, which needs more history than the page fetches.
- `og.png` is the preview image for shared links.

## Data sources

| What | Source |
|---|---|
| River flows, water levels, peak record | USGS: 09165000 Rico, 09166500 Dolores, 09166950 Lost Canyon, 09168730 Slick Rock, 09171100 Bedrock, 09179450 Gateway, 09180000 Cisco |
| Flood categories, 7-day forecasts, Lost Canyon rating | NOAA NWPS |
| McPhee storage and elevation, dam release, canals | Colorado DWR: MCPRESCO, DOLBMCCO, DOLTUNCO, DOVCANCO, MVIDIVCO, UCANALCO, TOWCANCO |
| Snow | NRCS: Black Mesa, Sharkstooth, El Diente Peak, Lizard Head Pass, Lone Cone, Scotch Creek SNOTEL; Groundhog snow course |
| History: normal storage, spill record | Reclamation RISE, McPhee daily storage, inflow and release, 1984–present |
| Capacity, pools, average inflow | DWCD FAQ |

## The numbers baked into the page

Some reference data is fixed in `index.html` because it changes at most once a year:

- **Storage terms.** Total capacity 381,000 af at 6,924 ft; inactive pool 152,000 af; usable (active) capacity 229,000 af (DWCD).
- **Normal storage.** Median total storage for each day of the year, 1991–2020, from Reclamation's daily record.
- **Peak record.** The ten largest annual peaks at Dolores, from the USGS annual peak file (1896–2025).
- **Spill history and model.** For every spring from 1988 to 2026: April 1 storage, April–July inflow, the volume released above 150 cfs, and days with releases of 800 cfs or more. A hinge fit to those 39 springs gives:

  > spill ≈ 0.92 × max(0, April 1 storage + April–July inflow − 486,000 af)

  Its typical miss is about 11,000 af. The April–July average used for the slider is the 1991–2020 mean, 255,000 af.
- **How well the spill model tests.** Leaving each spring out, refitting on the other 38 and predicting it: typical miss 12,000 af (in-sample 11,000), and spill-or-no-spill called right in 38 of 39 (1991 spilled 16,000 af from just under the line). The spill line is stable across eras: 477,000 af for 1988–1999, 481,000 for 2000–2026, 486,000 for 2010–2026. Fewer spills since 2000 come from drier springs (mean April–July inflow 211,000 af against 236,000 for the whole record), not from a higher line.
- **Spill odds.** The page adds each of the 39 historical April–July inflows to this year's estimated April 1 storage and counts how many pass the spill line. Springs within the model's error of the line are shown as toss-ups. This is a climatological draw, not a forecast.
- **The official forecast.** The refresh job reads the Colorado Basin River Forecast Center's April–July forecast for McPhee (station MPHC2) into `snapshot.json`, because that site doesn't let browsers read it directly. Daily model runs start in mid-December; official forecasts are issued monthly from January. The page turns the forecast's five levels into a chance of spilling.
- **Track record by lead time.** The model fed each official median forecast, 2009–2026 (17 springs), with the storage known that day: spill volume off by 78,000 af on Jan 1, 68,000 on Feb 1, 57,000 on Mar 1, 22,000 on Apr 1, 11,000 on May 1; spill-or-not right in 12, 14, 16, 16 and 16 of 17. The official median ran high in those years, by about 40,000 af in January–February and 30,000 on April 1. The forecast center's observed inflow matches Reclamation's to within 2,000 af in the years checked.
- **Scoring log.** `log/model_log.csv` gets one row per day: storage, the April 1 estimate, the inflow needed to spill, odds from history, and the forecast and its odds once issued. After July, compare the rows against the actual spill, add the year to `HIST`, and refit.
- **Shape of the release.** Days above 800 cfs come from shaping the spill volume to the ramping criteria in the Lower Dolores River Implementation, Monitoring and Evaluation Plan (2014, section III.1): up at most 400 cfs/day to 1,200 and 1,200 cfs/day above; down at most 800 cfs/day to 1,200 and 400 cfs/day to 800; then two days each at 600, 400 and 200. The boating flow to hold (default 1,500 cfs) and an optional flushing peak (default 4,000 cfs for 3 days) are editable on the page. This replaced the earlier flat 3,500 af per boatable day.
- **Winter, Nov 10 to Apr 1.** April 1 storage = projected storage after the current forecast + winter inflow − dam release − canal diversions − evaporation. Winter inflow comes from the 1988–2026 record: 12,200 af in a dry winter (10th percentile), 27,300 typical, 59,700 wet (90th). Release (default 15 cfs) and diversions (default 9,500 af, the median of the last 14 winters) are editable on the page. They aren't taken from history because big winter releases, 40–65 cfs, only happen after full years. Last winter, DWR recorded 4,700 af released and 19,300 af diverted, almost all of it through MVIC's Lone Pine Canal in February and March.

## Caveats

River and reservoir readings are provisional and can be revised. The Lost Canyon flow is an estimate from water level, using NOAA's rating, because USGS isn't publishing flow for that gauge. The spill estimate is a rough model from history, not a forecast from DWCD or Reclamation. For flood safety, follow the National Weather Service in Grand Junction; for release schedules, follow DWCD.

To refresh the history (once a year, after July): download Reclamation RISE items 569 (storage), 570 (inflow) and 4342 (release) for McPhee and recompute `HIST` and `NORM`.
