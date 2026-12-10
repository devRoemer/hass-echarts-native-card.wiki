Home Assistant stores your data twice:

- **History**: every state change, kept for 10 days by default (the recorder's `purge_keep_days`).
- **Long-term statistics**: one value per hour (mean, min and max, or for meters the reading and its change), kept
  forever. Only sensors with a `state_class` have them; you can check under *Developer tools → Statistics*.
  `period: day`, `week` and `month` are calculated from the hours; `5minute` is only kept as long as the history.

| You want … | Use |
|---|---|
| a sensor over hours or days | nothing; the default `source: auto` takes history and fills older times from statistics |
| energy, water or gas per hour, day, month | `source: statistics`, `stat: change`, and `period: hour`, `day`, `week` or `month` |
| hourly or daily averages, minimums, maximums | `source: statistics`, `stat: mean` / `min` / `max`, `period: …` |
| every single state change, also of old data | `source: history` (only as far back as the recorder keeps it) |
