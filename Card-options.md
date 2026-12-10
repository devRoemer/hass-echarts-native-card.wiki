Card options stand next to `echarts:` and control what the card shows and how it behaves; everything inside
`echarts:` is ECharts.

| Key | Values | Default |
|---|---|---|
| `span` | a duration (`24h`, `7d`, `13mo`) or aligned: `{start: day}` (today), `{start: day, offset: -1d, duration: 2d}` (yesterday and today); `start`: `minute` `hour` `day` `week` `month` `year` | `24h` |
| `refresh` | `live` (with every new value), `manual` (once, when the dashboard opens) or a duration of at least `1m`, like `5m` | `live` |
| `time_zone` | `auto` (your HA profile), `local` (the browser), `server` or a zone like `Europe/Berlin` | `auto` |
| `height` | chart height in pixels; without it the card fills its rows in the sections view, or is 280 px high elsewhere | – |
| `defaults` | [data reference](Data-reference) options for every `ha_entity` of the card, e.g. `{group: {every: 10m, func: avg}}` | – |
| `tap_action`, `hold_action` | Home Assistant [actions](https://www.home-assistant.io/dashboards/actions/) | more-info of the clicked series |
| `echarts_url` | where to load ECharts from, only [without the integration](Installation#without-the-integration) | – |
| `echarts` | ECharts options | required |

How to write durations is on the page [Durations](Durations).
