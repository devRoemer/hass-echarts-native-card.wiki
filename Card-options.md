Card options stand next to `echarts:` and control what the card shows and how it behaves; everything inside
`echarts:` is ECharts.

| Key | Values | Default |
|---|---|---|
| `span` | a duration (`24h`, `7d`, `13mo`) or aligned: `{start: day}` (today), `{start: day, offset: -1d, duration: 2d}` (yesterday and today); `start`: `minute` `hour` `day` `week` `month` `year` ([common spans](#common-spans)) | `24h` |
| `refresh` | `live` (with every new value), `manual` (once, when the dashboard opens) or a duration of at least `1m`, like `5m` | `live` |
| `time_zone` | `auto` (your HA profile), `local` (the browser), `server` or a zone like `Europe/Berlin` | `auto` |
| `height` | chart height in pixels; without it the card fills its rows in the sections view, or is 280 px high elsewhere | – |
| `defaults` | [data reference](Data-reference) options for every `ha_entity` of the card, e.g. `{group: {every: 10m, func: avg}}` | – |
| `tap_action`, `hold_action` | Home Assistant [actions](https://www.home-assistant.io/dashboards/actions/) | more-info of the clicked series |
| `echarts_url` | where to load ECharts from, only [without the integration](Installation#without-the-integration) | – |
| `echarts` | ECharts options | required |

## Common spans

| You want | `span` |
|---|---|
| the last 24 hours, moving with the clock | `24h` |
| the last 7 days, moving with the clock | `7d` |
| today, midnight to midnight | `{start: day}` |
| yesterday | `{start: day, offset: -1d}` |
| yesterday and today | `{start: day, offset: -1d, duration: 2d}` |
| the last 7 whole days, today included | `{start: day, offset: -6d, duration: 7d}` |
| this week, Monday to Sunday | `{start: week}` |
| last week | `{start: week, offset: -1w}` |
| this month | `{start: month}` |
| last month | `{start: month, offset: -1mo}` |
| the last 13 months, this one included (monthly bars) | `{start: month, offset: -12mo, duration: 13mo}` |
| this year | `{start: year}` |
| the next 48 hours from this hour (forecasts) | `{start: hour, duration: 48h}` |

An aligned span (`start`) always shows the whole period, also the part still to come: `{start: day}` ends at midnight
tonight, so the line stops at the current time and the rest of the day stays empty. `offset` moves the start,
`duration` sets the length (without it: one `start` unit). Weeks start on Monday. The chart moves on by itself when
the period changes, e.g. at midnight.

To compare one period with another in the same chart (today against yesterday), keep the span and shift a series with
the data reference option `offset` ([recipe](Recipes)).

How to write durations is on the page [Durations](Durations).
