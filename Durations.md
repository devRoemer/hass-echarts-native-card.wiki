`span`, `offset`, `refresh` and `group.every` take durations: a number with a unit, e.g. `30s`, `10m`, `24h`, `7d`,
`2w`, or combined like `1h30m`. A leading `-` goes back in time (`offset: -1d`). A plain number is milliseconds.

`mo` (month) and `y` (year) are calendar units, so a month bar covers its real length. They work in `span` and
`group.every` only, as whole numbers (`1mo`, `3mo`, `13mo`, `1y`).

`span` can also start at a calendar boundary, such as today from midnight (`{start: day}`); see the
[card options](Card-options).
