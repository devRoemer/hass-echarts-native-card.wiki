- **`EVAL:` is JavaScript.** `EVAL:` strings (also in `map`, `transform` and `service_data`) run in the browser of
  everyone who opens the dashboard, logged in as that person. Through `hass` the code can do whatever that person may
  do in Home Assistant, such as calling services. Home Assistant lets only administrators edit dashboards, so only
  they can add such code. Don't paste `EVAL:` code you don't understand from untrusted sources.
- **`echarts_url` loads a script.** Only point it at a file on your own Home Assistant (e.g. `/local/…`).
- **`source: service` calls the service as the viewer,** on every refresh (at least 1 minute apart) and in every
  open dashboard. Home Assistant only allows services that return a response here, such as `weather.get_forecasts`;
  a script that returns a response also runs its actions on every call, so use read-only services.
- **Entity names, units and text states are shown as text** in tooltips and legends, even if they contain HTML:
  the card's tooltip and ECharts escape them. Your own tooltip `formatter` is different: ECharts writes what it returns as HTML, so escape
  entity text you put into it.
- **The integration downloads ECharts only from the npm registry,** checks it against the registry's SHA-512
  checksum and serves it from Home Assistant. Browsers never load code from the internet for this card. The checksum
  comes from the registry too, so it guards against a broken download, not against a bad release: a release is
  offered only 5 days after it was published, so a broken or compromised one is usually withdrawn before you see it.
