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
hour. A state source updates with the entity; a service is called every 15 minutes (`refresh` changes that).

A service is called as the person viewing the dashboard; read [Security](Security) before using one. Complete cards:
the [weather forecast](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/weather-forecast.yaml)
and [electricity prices from an attribute](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/electricity-prices.yaml) examples.
