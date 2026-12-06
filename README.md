# ECMWF ENS point data

Updated after each run (00z and 12z). Newest run: 2026120600.

```
ECMWF IFS-ENS run 2026-12-06T00:00:00Z, 51 members (m00 = control), 60 steps (6-360 h).
  t2m: 2 m temperature at the step (°C)
  tmax6: 2 m maximum over the 6 hours before the step (°C)
  tmin6: 2 m minimum over the 6 hours before the step (°C)
One CSV per place: one row per step and variable, one column per member.
Source: ECMWF open data, CC BY 4.0. Best effort, no guarantee.

Boden: grid cell nearest to 65.8252, 21.6886 is 65.9, 21.6 (0.2° grid), model ground height 60 m
Skelleftea: grid cell nearest to 64.7507, 20.9528 is 64.7, 21.0 (0.2° grid), model ground height 48 m
```

Files in `data/`: `<place>_t2m_ifs-ens_<YYYYMMDDHH>.csv` (last 72 h of runs) and `<place>_latest.csv` (always the newest run).
Columns: valid_utc, lead_h, variable, m00..m50 (m00 = control), °C, UTC.
tmax6/tmin6 = max/min over the 6 hours before valid_utc.

Source: ECMWF open data, CC BY 4.0. Best effort, no guarantee.
