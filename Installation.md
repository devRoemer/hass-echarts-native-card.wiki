## Install

1. **Download the card.** Search for **ECharts Native Card** in the Home Assistant marketplace (or HACS), download it
   and restart Home Assistant.

   The search finds it once [hacs/default#15408](https://github.com/hacs/default/pull/15408) is merged. Until then,
   add this repository first, with this button:

   [![Open this repository in your Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=devRoemer&repository=hass-echarts-native-card&category=integration)

   or by adding `https://github.com/devRoemer/hass-echarts-native-card` as a custom repository of type *Integration*.
2. **Settings → Devices & services → Add integration → ECharts Native Card.** Pick the ECharts version (latest is
   preselected). Home Assistant downloads it and serves it locally.
3. **Reload the browser** (on the phone: close and reopen the app) and add *ECharts Native Card* to a dashboard.
   Continue with [your first chart](Your-first-chart).

## ECharts versions and updates

The integration downloads ECharts from the npm registry and serves it from Home Assistant, so dashboards load it
locally. New ECharts releases show up under **Settings → Updates**, 5 days after they are published. To switch to an
older version, open the integration's options. The card needs ECharts 6 or newer, so older versions are not offered.
After a switch, the file of the previous version stays until Home Assistant restarts, so dashboards that are already
open keep working until they are reloaded.

ECharts is licensed under [Apache 2.0](https://github.com/apache/echarts/blob/master/LICENSE).

## Without the integration

Put an ECharts browser build (`dist/echarts.min.js` of the npm package) somewhere Home Assistant serves (e.g. `/config/www/echarts.min.js`), copy `custom_components/hass_echarts_native_card/frontend/hass-echarts-native-card.js` to `/config/www/`, add it as a dashboard resource (JavaScript module) and set `echarts_url` on the card:

```yaml
echarts_url: /local/echarts.min.js
```

There is one ECharts version per browser page. The first one loaded wins.
