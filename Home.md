**ECharts Native Card** puts the whole of [Apache ECharts](https://echarts.apache.org/) on your Home Assistant
dashboard. You write the chart in ECharts' own option format and mark where your data goes (`ha_entity`); every
chart type and option works. To see it first, open the
[live demo](https://devroemer.github.io/hass-echarts-native-card/).

From this card you only learn three things; everything about the look comes from the ECharts docs:

1. **`ha_entity`**: where your data goes ([data reference](Data-reference))
2. a handful of **card options** like `span`, how much time the chart shows ([card options](Card-options))
3. **`EVAL:`** for the places where the ECharts docs use JavaScript functions ([EVAL](EVAL))

## Getting started

| Page | What's in it |
|---|---|
| [Installation](Installation) | install, choose and update the ECharts version, use the card without the integration |
| [Your first chart](Your-first-chart) | from one sensor to a styled chart in five steps |
| [The editor](The-editor) | what the visual editor covers; Paste from JSON for ECharts examples |
| [Using the ECharts docs](Using-the-ECharts-docs) | turning the docs' JavaScript into YAML; where to find common options |

## Charts

| Page | What's in it |
|---|---|
| [Recipes](Recipes) | today vs. yesterday, on/off states, a setpoint line, monthly bars, a donut |
| [Example gallery](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/README.md) | complete cards for every chart type, with pictures |
| [Zoom](Zoom) | zoom and pan through time |
| [Shapes and heatmaps](Shapes-and-heatmaps) | bands, candlesticks, box plots and heatmaps |
| [One sensor against another](One-sensor-against-another) | scatter charts of two sensors |

## Data

| Page | What's in it |
|---|---|
| [History and statistics](History-and-statistics) | which data Home Assistant keeps and which to use |
| [Grouping](Grouping) | one value per 15 minutes, hour or day, and which function fits |
| [Durations](Durations) | how to write `24h`, `-1d` or `13mo` |
| [Forecasts and other sources](Forecasts-and-other-sources) | data from a state or a service response, such as a weather forecast |

## Reference

| Page | What's in it |
|---|---|
| [Data reference](Data-reference) | everything an `ha_entity` object can have |
| [Card options](Card-options) | `span`, `refresh`, `time_zone`, `height`, actions, … |
| [EVAL](EVAL) | JavaScript functions in YAML |
| [What the card fills in](What-the-card-fills-in) | the defaults that make charts look like Home Assistant |
| [Security](Security) | what `EVAL:`, `echarts_url` and service sources can do |
| [Troubleshooting](Troubleshooting) | common errors and their fixes |

Coming from apexcharts-card? The
[migration guide](https://github.com/devRoemer/hass-echarts-native-card/discussions/13) maps its options to this card.
