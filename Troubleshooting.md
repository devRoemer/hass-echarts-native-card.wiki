| Problem | Cause and fix |
|---|---|
| *Custom element doesn't exist: hass-echarts-native-card* | The browser still has the old page. Reload it (on the phone: close and reopen the app). Without the integration: check the dashboard resource. |
| *ECharts is not installed* | Add the integration (*Settings → Devices & services*) or set `echarts_url`. |
| *entity … not found* | A typo in `ha_entity`, or the entity does not exist (anymore). |
| A red error with a path like `echarts.series[0].data.group` | The card option at that path is wrong; the message says what is allowed. |
| The chart is empty with `source: statistics` | The sensor has no `state_class`, so there are no statistics. Check *Developer tools → Statistics* or use `source: history`. |
| Nothing older than about 10 days | The sensor has no statistics, and history is only kept for 10 days. |
| A text sensor (`on`/`off`, modes) draws nothing | Charts need numbers: [turn the state into a number](Recipes) with `transform`. |
| Short events (a few minutes) are missing | `group` with `avg` or `median` evens them out; use `max` ([grouping](Grouping)). |
| A formatter or `EVAL:` does nothing | Errors while drawing are logged in the browser console (F12) with the option's path. |
| Colors starting with `#` are ignored | Put them in quotes: `"#29b6f6"`. |
| *echarts_url … ignored* | Another card loaded a different ECharts first; there is one version per page. |

Not listed here? Ask in the [Discussions](https://github.com/devRoemer/hass-echarts-native-card/discussions), or
[open an issue](https://github.com/devRoemer/hass-echarts-native-card/issues/new/choose) with the card config and
the browser console output (F12).
