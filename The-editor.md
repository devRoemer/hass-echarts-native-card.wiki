The card has a visual editor. It writes the same YAML you would write by hand, and the full YAML of the chart always
stays visible below the fields, so you can switch between both at any time.

The card editor covers what most charts need:

- **Title and span** at the top; refresh, time zone, height, tap and hold actions under **More card options**.
- **One panel per series** with its entities, name, how to draw it (line, area, bars, band, heatmap, pie, gauge, …),
  color and stacking. A pie, gauge or funnel lists its items instead.
- **Its [data reference](Data-reference)**: history or statistics (with period and statistic), grouping, how several
  entities are combined, and under **More** the attribute, a shift in time and unavailable values.
- **The YAML of the whole chart** for everything else, such as a donut's `radius`, a heatmap's `pivot` or `EVAL:`
  code. **Paste from JSON…** takes the options of an ECharts example as they are.

The editor, the card's warnings and the chart toolbox speak English and German.

## Paste from JSON

Most charts start from an [ECharts example](https://echarts.apache.org/examples/en/index.html). Open one, copy its
`option = {…}` and use **Paste from JSON…** in the editor:

- It accepts JSON and the examples as they are written: unquoted keys, single quotes, comments, trailing commas.
- **Merge** adds the pasted options to the chart (objects key by key; lists such as `series` are replaced whole).
  **Replace** keeps only what you pasted. A whole card config brings its other keys (`span`, …) along.
- Functions can't be taken over: they are refused with their line. Write them as [`EVAL:`](EVAL) strings.

Then point the series' `data` at your entities, in the series panels or in YAML ([data reference](Data-reference)).
