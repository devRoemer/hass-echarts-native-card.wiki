Wherever ECharts expects data or a value, write an object with `ha_entity`. What it becomes depends on where it is:

| Where | Becomes | Example |
|---|---|---|
| `echarts.series[].data` | the history as a time series, updated live | `data: {ha_entity: sensor.power}` |
| an item of `echarts.series[].data`, or its `value` | the current value, or with `reduce` one value from the span, named after the entity (pie slices, gauges, bars of a category axis) | `data: [{ha_entity: sensor.pv_today}]` |
| anywhere else under a `text` or `subtext` key | the current state formatted like Home Assistant shows it | `title: {text: {ha_entity: sensor.power}}` → "1,250 W" |
| anywhere else | the current state as a number | `markLine.data[].yAxis`, `yAxis.max`, radar values |

Options of a data reference:

| Key | Values | Default |
|---|---|---|
| `ha_entity` | entity ID, or a list of them to combine | required |
| `combine` | for a list: `sum` `avg` `min` `max`, or `diff` (first minus second) | `sum` |
| `attribute` | use this attribute instead of the state | – |
| `source` | `auto` (history, older part from statistics), `history`, `statistics`, `state` or `service` (with `map`, see [other sources](Forecasts-and-other-sources)) | `auto` |
| `period` | statistics period: `5minute` `hour` `day` `week` `month` | `hour` |
| `stat` | statistics type: `mean` `min` `max` `sum` `state` `change` | `mean` for measurements, `state` for meters |
| `group` | `{every: 15m, func: avg}`; `func`: `raw` `avg` `min` `max` `first` `last` `sum` `median` `delta` `increase` `diff` ([which one?](Grouping)), or the shapes `range` `ohlc` `box` ([shapes](Shapes-and-heatmaps)) | thinned out to the chart width |
| `pivot` | `day` or `week`: a heatmap with a row per day/week, the `group` buckets as columns | – |
| `reduce` | items (pie slices, gauges): `last` (current state), or `sum` `avg` `min` `max` over the span | `last` |
| `x` | a data reference for the x values: the series becomes points of x and y (scatter), each value paired with the x value at its time ([one sensor against another](One-sensor-against-another)) | – |
| `service`, `service_data` | for `source: service`, e.g. `weather.get_forecasts` with `{type: hourly}`; a value can be `"EVAL:(hass) => …"`, computed on every call | – |
| `map` | for `source: state` / `service`: `"EVAL:(x) => [[time, value], …]"`, gets the state object or the service response | – |
| `refresh` | only for `source: service`: how often to call it, e.g. `1h`; `manual` calls it once | `15m` |
| `transform` | `"EVAL:(x) => x / 1000"`, gets the value (number or text) and the time it is shown at (after `offset`) | – |
| `offset` | shift in time, e.g. `-1d` to compare with yesterday ([durations](Durations)) | – |
| `fill` | for unavailable/unknown: `null` (gap), `last` (keep the last value), `zero` | `last` for history (`source: history`/`auto`, attributes); `null` for `statistics`, `state` and `service` (a `map` may return null on purpose). Since 1.8.0; set `fill: null` for gaps |

`group: {func: raw}` draws every value without thinning out. Options that every entity of a card shares can go into
the card option `defaults` ([card options](Card-options)).
