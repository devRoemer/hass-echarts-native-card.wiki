Some series types need more than one value per point. The `group` func makes them, one per bucket:

| Series type | `group.func` | Each point |
|---|---|---|
| `custom` (the card draws a band) | `range` | minimum and maximum |
| `candlestick` | `ohlc` | first, highest, lowest, last |
| `boxplot` | `box` | minimum, quartiles, median, maximum |
| `heatmap` | any value func plus `pivot: day` or `week` | one cell per bucket, a row per day or week |

<table>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/min-max-band-dark.png"><img alt="Min-max band with the average line" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/min-max-band-light.png" width="400"></picture><br><a href="https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/min-max-band.yaml">Band</a>: <code>custom</code> + <code>range</code></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/temperature-candlesticks-dark.png"><img alt="Candlesticks of the daily temperature" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/temperature-candlesticks-light.png" width="400"></picture><br><a href="https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/temperature-candlesticks.yaml">Candlesticks</a>: <code>ohlc</code></td></tr>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/temperature-per-day-boxplot-dark.png"><img alt="Box plot per day" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/temperature-per-day-boxplot-light.png" width="400"></picture><br><a href="https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/temperature-per-day-boxplot.yaml">Box plot</a>: <code>box</code></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/power-heatmap-dark.png"><img alt="Heatmap of power per hour and day" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/power-heatmap-light.png" width="400"></picture><br><a href="https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/power-heatmap.yaml">Heatmap</a>: <code>pivot: day</code></td></tr>
</table>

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
