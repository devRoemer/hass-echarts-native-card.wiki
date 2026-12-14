Five small steps from one line to a chart of your own. Switch the card editor to the code editor (or use the
YAML field under the series) to paste them, and replace the entity IDs with your own. Everything you can do here is
also in the visual [editor](The-editor).

**1. One sensor.** This is a complete card: the last 24 hours, live.

<!-- shot: step-1 -->
```yaml
type: custom:hass-echarts-native-card
echarts:
  series:
    - type: line
      data:
        ha_entity: sensor.living_room_temperature
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-1-dark.png"><img alt="Line chart of one temperature over 24 hours" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-1-light.png" width="480"></picture>

Everything under `echarts:` is an [ECharts option object](https://echarts.apache.org/en/option.html) (new to ECharts?
its [getting started guide](https://echarts.apache.org/handbook/en/get-started/) explains the basics). A chart has a list
of `series` (lines, bars, …); each series has a `type` and `data`. Where the ECharts docs put a list of values into
`data`, you write `ha_entity:` and the card puts the sensor's history there. Name, unit, number format, time axis and
theme colors come from Home Assistant.

**2. A second sensor, with your own name and color.** `name` and `itemStyle.color` are ECharts
[series options](https://echarts.apache.org/en/option.html#series-line).

<!-- shot: step-2 -->
```yaml
type: custom:hass-echarts-native-card
echarts:
  series:
    - type: line
      name: Living room
      data:
        ha_entity: sensor.living_room_temperature
    - type: line
      name: Outdoor
      itemStyle:
        color: "#29b6f6"
      data:
        ha_entity: sensor.outdoor_temperature
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-2-dark.png"><img alt="Two temperature lines with a legend" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-2-light.png" width="480"></picture>

**3. A week instead of a day.** `span` is a card option, so it stays outside `echarts:`. Home Assistant keeps detailed
history for 10 days by default; for longer spans the card fills in the older part from the hourly
[long-term statistics](History-and-statistics).

<!-- shot: step-3 -->
```yaml
type: custom:hass-echarts-native-card
span: 7d
echarts:
  series:
    - type: line
      name: Living room
      data:
        ha_entity: sensor.living_room_temperature
    - type: line
      name: Outdoor
      itemStyle:
        color: "#29b6f6"
      data:
        ha_entity: sensor.outdoor_temperature
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-3-dark.png"><img alt="Two temperature lines over seven days" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-3-light.png" width="480"></picture>

**4. Change the look with ECharts options.** A title ([`title`](https://echarts.apache.org/en/option.html#title)),
smooth and thinner lines ([`smooth`, `lineStyle`](https://echarts.apache.org/en/option.html#series-line.smooth)) and
the legend on top ([`legend`](https://echarts.apache.org/en/option.html#legend)). None of this is specific to this
card; it is all in the ECharts docs.

<!-- shot: step-4 -->
```yaml
type: custom:hass-echarts-native-card
span: 7d
echarts:
  title:
    text: Temperatures
  legend:
    top: 0
    right: 0
  series:
    - type: line
      name: Living room
      smooth: true
      lineStyle:
        width: 1.5
      data:
        ha_entity: sensor.living_room_temperature
    - type: line
      name: Outdoor
      smooth: true
      lineStyle:
        width: 1.5
      itemStyle:
        color: "#29b6f6"
      data:
        ha_entity: sensor.outdoor_temperature
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-4-dark.png"><img alt="Two smooth thin lines with a title and the legend on top" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-4-light.png" width="480"></picture>

**5. Bars per hour.** For an energy meter you usually want *how much per hour*, not the meter reading. The
statistics have exactly that (`stat: change`); `span: {start: day}` shows today from midnight.

<!-- shot: step-5 -->
```yaml
type: custom:hass-echarts-native-card
span:
  start: day
echarts:
  series:
    - type: bar
      name: Grid energy
      data:
        ha_entity: sensor.grid_energy
        source: statistics
        stat: change
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-5-dark.png"><img alt="Bars with the energy of each hour of today" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/step-5-light.png" width="480"></picture>

Next: [Using the ECharts docs](Using-the-ECharts-docs) shows how to find any other option, and the
[recipes](Recipes) have more complete charts.
