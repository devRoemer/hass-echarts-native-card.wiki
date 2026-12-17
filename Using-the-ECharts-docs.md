The ECharts docs and examples show JavaScript. In YAML it looks like this:

<table>
<tr><th>ECharts docs (JS)</th><th>This card (YAML)</th></tr>
<tr><td>

```js
{
  color: ['#5470c6', '#91cc75'],
  yAxis: {
    axisLabel: {
      formatter: function (v) { return v + ' W' }
    }
  },
  series: [{ type: 'bar', stack: 'total' }]
}
```

</td><td>

```yaml
echarts:
  color:
    - "#5470c6"
    - "#91cc75"
  yAxis:
    axisLabel:
      formatter: "EVAL:(v) => v + ' W'"
  series:
    - type: bar
      stack: total
```

</td></tr>
</table>

Objects become indented keys, arrays become `-` lists, functions become [`EVAL:`](EVAL) strings. Put colors starting with `#`
in quotes, otherwise YAML reads them as a comment.

Where to look for common wishes:

| I want … | ECharts option |
|---|---|
| bars, an area, points, a pie, … | [`series[].type`](https://echarts.apache.org/en/option.html#series) (`line`, `bar`, `scatter`, `pie`, …); an area is a line with [`areaStyle`](https://echarts.apache.org/en/option.html#series-line.areaStyle) |
| thicker, thinner, smooth or stepped lines | [`lineStyle.width`](https://echarts.apache.org/en/option.html#series-line.lineStyle), [`smooth`](https://echarts.apache.org/en/option.html#series-line.smooth), [`step`](https://echarts.apache.org/en/option.html#series-line.step) (`start`, `middle`, `end`) |
| other colors | [`color`](https://echarts.apache.org/en/option.html#color) for all series, `itemStyle.color` per series |
| a title | [`title.text`](https://echarts.apache.org/en/option.html#title.text) |
| a fixed y range or no y-axis | [`yAxis.min`, `yAxis.max`, `yAxis.show`](https://echarts.apache.org/en/option.html#yAxis) |
| a second y-axis | `yAxis` as a list, and `yAxisIndex: 1` on the series that use the second one |
| no legend, or the legend somewhere else | [`legend.show`, `legend.top`, `legend.left`](https://echarts.apache.org/en/option.html#legend) |
| the values written on the chart | [`label.show`](https://echarts.apache.org/en/option.html#series-bar.label) on the series; the card formats them like Home Assistant (no formatter needed) |
| narrower bars, rounded corners | [`barWidth`](https://echarts.apache.org/en/option.html#series-bar.barWidth), [`itemStyle.borderRadius`](https://echarts.apache.org/en/option.html#series-bar.itemStyle.borderRadius) |
| bars on top of each other | the same [`stack`](https://echarts.apache.org/en/option.html#series-bar.stack) name on each series |
| a horizontal line (setpoint, limit) | [`markLine`](https://echarts.apache.org/en/option.html#series-line.markLine) on a series |
| a gradient or transparent fill | [`areaStyle`](https://echarts.apache.org/en/option.html#series-line.areaStyle) with `opacity` or a gradient `color` |
| no grid lines | [`splitLine.show`](https://echarts.apache.org/en/option.html#yAxis.splitLine) on the axis |
| zoom and pan | [`dataZoom`](https://echarts.apache.org/en/option.html#dataZoom) (the card has none by default; see [Zoom](Zoom)) |
| a fixed chart height | the card option [`height`](Card-options) |

The [ECharts examples](https://echarts.apache.org/examples/en/index.html) are a good place to find a chart you like.
You don't have to translate one by hand: copy its `option = {…}` and use
[Paste from JSON…](The-editor#paste-from-json) in the card editor, then point the series' `data` at your entities.
