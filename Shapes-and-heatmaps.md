Some series types need more than one value per point. The `group` func makes them, one per bucket:

| Series type | `group.func` | Each point |
|---|---|---|
| `custom` (the card draws a band) | `range` | minimum and maximum |
| `candlestick` | `ohlc` | first, highest, lowest, last |
| `boxplot` | `box` | minimum, quartiles, median, maximum |
| `heatmap` | any value func plus `pivot: day` or `week` | one cell per bucket, a row per day or week |

```yaml
echarts:
  series:
    - type: heatmap
      data:
        ha_entity: sensor.house_power
        group:
          every: 1h
          func: avg
        pivot: day
```

A heatmap is a chart of its own: its rows and columns replace the time axis, so it can't share the chart with other
time series or a second heatmap (the card shows an error). Put it in a card of its own.

Combine a band with a line by putting both series in the chart, e.g. `type: custom` with `func: range` and
`type: line` with `func: avg` (see the [min/max band example](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/min-max-band.yaml)). A `custom` series with its
own `renderItem` is drawn by your function instead.

In the [editor](The-editor), *Draw as* sets these up for you: choosing a band, box plot, candlesticks or heatmap fills in
the matching `group` and `pivot`.
