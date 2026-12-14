Without `group`, the card draws every value (long series are thinned out to about two points per pixel, keeping the
peaks). `group` combines the values into intervals, e.g. one value per 15 minutes or per day.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/pv-strings-stacked-dark.png"><img alt="Stacked bars of two PV strings, one bar per hour" src="https://raw.githubusercontent.com/devRoemer/hass-echarts-native-card/main/docs/images/examples/pv-strings-stacked-light.png" width="480"></picture>

*Two PV strings grouped into hourly averages (`every: 1h`, `func: avg`), stacked ([YAML](https://github.com/devRoemer/hass-echarts-native-card/blob/main/examples/pv-strings-stacked.yaml))*

Which `func` fits?

| Data | `func` | Why |
|---|---|---|
| temperature, power, humidity | `avg` | the typical value of the interval |
| peak power, highest temperature | `max` / `min` | the extreme of the interval |
| on/off and other states turned into numbers | `max` (or `min` for negative markers) | anything that happened in the interval shows up |
| a value that counts up during the day/month and then resets | `last` | the value at the end of the interval |
| a meter reading | `delta` | how much it rose; for energy, statistics with `stat: change` are easier |
| a meter that resets (daily counter, meter after a power loss) | `increase` | adds up the rises and counts a drop as a reset to zero, where `delta` would go negative |
| noisy sensors | `median` | ignores short spikes, so it also hides short events |

State history is weighted by time: a value that held for 4 of 5 minutes counts four times as much as one that held for
1 minute. Each value sits in the middle of its interval, so bars cover the time they stand for. When all series are
grouped into days, weeks or months, each label stands under its own bar.

The interval (`every`) is a [duration](Durations); all functions are listed in the [data reference](Data-reference).
