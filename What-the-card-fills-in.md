The card sets a few options so that charts look like Home Assistant out of the box. Anything you set yourself wins.

| Option | Filled with |
|---|---|
| `series[].type` | `line` |
| `series[].showSymbol` | `false` for lines: no marker on every point |
| `animation` | `false`: values appear directly, without animation |
| `tooltip.trigger` | `axis` for time series, `item` otherwise |
| `xAxis`, `yAxis` | added when a series needs axes |
| `xAxis.type` | `time` when a time series is present |
| `xAxis.min`, `xAxis.max` | the span, so the axis shows exactly that range (with `dataZoom`: half a window more before it) |
| `xAxis.axisLabel.formatter`, `xAxis.axisPointer.label.formatter` (the tooltip's time) | like HA: times on spans up to two days (12/24 h per your HA profile), the date at midnight and on longer spans; in your time zone and language |
| `xAxis.axisLabel.customValues`, `xAxis.axisTick.customValues` | all series grouped into the same days, weeks or months: a date under the middle of each bar, ticks on the borders |
| `yAxis[].axisLabel.formatter`, `series[].tooltip.valueFormatter` | Home Assistant number format with the entity's precision and unit (per `yAxisIndex`) |
| `yAxis[].scale` | `true` (the axis fits the data), except under bars |
| `series[].name`, names of items | entity names as HA's own cards show them, device and entity name (with the area in front when two would be the same) |
| `legend` | below the chart, scrollable, when there is more than one series or slice; small round markers (theme) |
| `title[].top`, `title[].left` | `0` and `10`: the title sits at the top left, like Apex |
| `tooltip.formatter`, `tooltip.padding` | time series: the time in a header strip, a row per series with the value in bold, like Apex (names and values escaped) |
| `grid` | small margins, room for a title, the legend and the toolbox; labels inside the card |
| `series[].center`, `series[].radius` | pies with a legend: room for it below |
| heatmaps (`pivot`) | the rows and columns as category axes, `visualMap` from the card background to the series color, numbers in the cells up to 12 columns, gaps in the card color |
| `series[].renderItem`, `series[].encode` | a `custom` series with `func: range`: a band from minimum to maximum |
| `dataZoom[].startValue`, `endValue`, `filterMode` and `toolbox` | with a `dataZoom` on the time axis: the window the card keeps, lines drawn through to the window edges (`none`), and zoom, zoom in, zoom out, reset and download buttons |
| theme | text, axes, legend, tooltip and toolbox in the colors and font of your Home Assistant theme, also in dark mode; titles like HA's card headers (16 px, regular, secondary text color) |
| locale | month and day names and the toolbox texts in your HA language |

`var(--some-color)` works in colors and is resolved to the theme value, e.g. `color: var(--primary-color)`.
