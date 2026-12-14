`x` gives a series x values of its own: instead of a line over time, each value becomes a point over another sensor,
e.g. the daily efficiency of a heat pump over the daily outdoor temperature. Each value is paired with the x value at
its time, so group both the same way (`group.every`). `x` is a [data reference](Data-reference) with the same options.

```yaml
span:
  start: day
  offset: -59d
  duration: 60d
echarts:
  series:
    - type: scatter
      data:
        ha_entity: sensor.heat_pump_cop
        group:
          every: 1d
          func: avg
        x:
          ha_entity: sensor.outdoor_temperature
          group:
            every: 1d
            func: avg
```

The x-axis becomes a value axis with the unit of the x sensor, and the tooltip shows both values and the day. Series
types `scatter`, `effectScatter` and `line` take x values; a chart with x values cannot also show time series.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/cop-over-outdoor-temperature-dark.png"><img alt="Scatter of daily COP over daily outdoor temperature" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/cop-over-outdoor-temperature-light.png" width="480"></picture>

*Daily heat pump COP over the daily outdoor temperature, 60 days ([YAML](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/cop-over-outdoor-temperature.yaml))*

A complete card with this is the [COP over outdoor temperature example](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/cop-over-outdoor-temperature.yaml).
