Data that is not in the history, like a forecast, comes from the entity's current state (`source: state`) or from
a service response (`source: service`). `map` turns it into `[time, value]` pairs; times can be ISO strings.

```yaml
span:
  start: hour
  duration: 48h
echarts:
  series:
    - type: line
      name: Forecast
      data:
        ha_entity: weather.home
        source: service
        service: weather.get_forecasts
        service_data:
          type: hourly
        map: "EVAL:(response) => response['weather.home'].forecast.map((f) => [f.datetime, f.temperature])"
```

Forecasts lie in the future, so the span has to reach there: `{start: hour, duration: 48h}` starts at the current
hour. A state source updates with the entity; a service is called every 15 minutes (`refresh` changes that). Series and cards that call the same service with the same
`service_data` and target within 10 seconds share one call, and each `map` gets its own copy of the response: three
series that map parts of one forecast cost one call.

<table>
<tr><td><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/weather-forecast-dark.png"><img alt="Temperature forecast for 48 hours" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/weather-forecast-light.png" width="400"></picture><br><a href="https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/weather-forecast.yaml">Weather forecast</a>: <code>source: service</code></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/electricity-prices-dark.png"><img alt="Hourly electricity prices for today and tomorrow" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/electricity-prices-light.png" width="400"></picture><br><a href="https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/electricity-prices.yaml">Electricity prices</a>: <code>source: state</code></td></tr>
</table>

A service is called as the person viewing the dashboard; read [Security](Security) before using one. Complete cards:
the [weather forecast](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/weather-forecast.yaml)
and [electricity prices from an attribute](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/electricity-prices.yaml) examples.
