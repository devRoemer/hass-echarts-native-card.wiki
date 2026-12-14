Energy per hour today, compared with yesterday (`offset` shifts a series in time):

<!-- shot: energy-today-yesterday -->
```yaml
type: custom:hass-echarts-native-card
span:
  start: day
echarts:
  series:
    - type: bar
      name: Today
      data:
        ha_entity: sensor.grid_energy
        source: statistics
        stat: change
    - type: bar
      name: Yesterday
      data:
        ha_entity: sensor.grid_energy
        source: statistics
        stat: change
        offset: -1d
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/energy-today-yesterday-dark.png"><img alt="Hourly energy bars for today and yesterday" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/energy-today-yesterday-light.png" width="480"></picture>

On/off states as bars. Charts draw numbers, so `transform` turns the state into 1 or 0; `max` makes every 15 minutes
in which the window was open at all show up:

<!-- shot: on-off -->
```yaml
type: custom:hass-echarts-native-card
echarts:
  series:
    - type: bar
      name: Window open
      barWidth: 100%
      data:
        ha_entity: binary_sensor.window
        transform: "EVAL:(x) => x === 'on' ? 1 : 0"
        group:
          every: 15m
          func: max
  yAxis:
    show: false
    max: 1
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/on-off-dark.png"><img alt="Bars where the window was open" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/on-off-light.png" width="480"></picture>

The same works for any text state, e.g. `x === 'defrost' ? 1 : 0`. The state names are the ones in
*Developer tools → States*, not the translated ones.

Temperature with a setpoint line and the current value as the title (an `ha_entity` under a `text` key becomes the
formatted state):

<!-- shot: setpoint -->
```yaml
type: custom:hass-echarts-native-card
echarts:
  title:
    text:
      ha_entity: sensor.living_room_temperature
  series:
    - type: line
      data:
        ha_entity: sensor.living_room_temperature
      markLine:
        symbol: none
        label:
          formatter: Setpoint
        data:
          - yAxis:
              ha_entity: input_number.setpoint
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/setpoint-dark.png"><img alt="Temperature line with a setpoint line and the current temperature as title" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/setpoint-light.png" width="480"></picture>

One bar per calendar month over the last 13 months, from the last value of each month:

<!-- shot: monthly -->
```yaml
type: custom:hass-echarts-native-card
span:
  start: month
  offset: -12mo
  duration: 13mo
echarts:
  series:
    - type: bar
      name: Monthly COP
      data:
        ha_entity: sensor.cop_this_month
        source: statistics
        stat: mean
        group:
          every: 1mo
          func: last
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/monthly-dark.png"><img alt="Thirteen monthly bars" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/monthly-light.png" width="480"></picture>

Current values as a donut. An item of `data` that is a single `ha_entity` is the current value, named after the
entity:

<!-- shot: donut -->
```yaml
type: custom:hass-echarts-native-card
echarts:
  series:
    - type: pie
      radius:
        - 40%
        - 65%
      data:
        - name: Solar
          value:
            ha_entity: sensor.pv_energy_today
        - name: Grid
          value:
            ha_entity: sensor.grid_energy_today
```

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/donut-dark.png"><img alt="Donut of solar and grid energy today" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/readme/donut-light.png" width="480"></picture>

More complete charts are in the [example gallery](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/README.md): a min/max band, a box plot per day, a heatmap per hour and day,
two PV strings added up, electricity prices from an attribute and a weather forecast.
