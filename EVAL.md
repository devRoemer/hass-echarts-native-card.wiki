Where the ECharts docs use a JavaScript function, write it as a string starting with `EVAL:`:

```yaml
echarts:
  yAxis:
    axisLabel:
      formatter: "EVAL:(value) => value.toFixed(0) + ' W'"
```

Use double quotes around the whole string and single quotes inside it. Inside, you can use:

- `hass`: the Home Assistant object, e.g. `hass.states['sensor.power'].state` or `hass.formatEntityState(...)`
- `entities`: the current states of all entities the card uses, by entity ID
- `chart`: the ECharts instance

`EVAL:` also works in the card's own options `transform`, `map` and `service_data` ([data reference](Data-reference)).
Errors while drawing are logged in the browser console (F12) with the option's path.

`EVAL:` code runs in the browser of everyone who opens the dashboard; see [Security](Security).
