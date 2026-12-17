Zoom is off by default, so dashboards stay calm and scrolling on a phone does not zoom by accident. Turn it on with
an ECharts [`dataZoom`](https://echarts.apache.org/en/option.html#dataZoom):

```yaml
echarts:
  dataZoom:
    - type: inside   # mouse wheel, drag and pinch on the chart
    - type: slider   # a slider below the chart, if you like
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/temperature-humidity-zoom-dark.png"><img alt="Temperature and humidity on two axes with a zoom slider" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/temperature-humidity-zoom-light.png" width="480"></picture>

*Temperature and humidity on two axes, with zoom ([YAML](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/temperature-humidity-zoom.yaml))*

A toolbox appears in the top right: zoom into a selection, undo, zoom in, zoom out, reset, and download. Zoom in and
out keep the middle of the window; zooming out stops at the end of the span and grows into the past.

- **Zooming in** shows more detail: the card thins out the data for the visible window, not the whole span.
- **Panning** (drag the chart or the slider) moves the window through time, also into the time before the span.
- **Zooming out or panning before the span** loads the older data. `source: auto` uses history for windows up to
  7 days and hourly statistics for longer ones (daily beyond 120 days); `history` and `statistics` stay what they are.
- The chart never reaches past the end of the span, so zooming out grows into the past, not into the future.
- Live data keeps coming while zoomed. **Reset** goes back to the span, which rolls on again.
- `group` stays as configured; bars of one hour stay one hour wide at every zoom level.
- With several grids over time (e.g. a temperature above and window states below), a `dataZoom` without
  `xAxisIndex` moves all of them together.
