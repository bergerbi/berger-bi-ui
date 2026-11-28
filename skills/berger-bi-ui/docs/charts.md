# bbi-charts.js: API

Draw into `<div class="chart" id="x"></div>`, placed inside a `.card`. The chart fills the card, redraws on resize, and uses `--fs-s` for text, so CEO mode scales it too.

**Card text (Datawrapper, ONS, FT):**
- `h3` states the finding, for example "ספטמבר נמוך ב-22% מהיעד", not "הכנסות לפי חודש".
- `.sub` gives the measure, unit and period, for example "₪ · ינו–אוק 2026".
- `.one` is optional, with the why or the next step in one line.
- `.note` is a muted line at the bottom for how it was counted (open month, small base, holidays, what is excluded).
- `.tools` (top corner) holds a `.seg` to switch granularity or series. Redraw the chart from its click handler.
- The unit is repeated in the tooltip.

Every call can take these options:
| Option | What it does |
|---|---|
| `title` | Accessible name for the chart. Always pass it. |
| `yTitle` | Axis title, shown above the y axis. |
| `unit` | `'₪'`, `'%'`, `'pp'` (נק׳), or none. With `BBI.he = true` (the starter sets it) labels and tooltips show `₪14.2 מיליון` / `₪62 אלף`, and the y axis shows plain numbers with the unit once above it ("מיליוני ₪"). Otherwise `₪14.2M`. |
| `onClick(i, datum)` | Click handler, for example to filter the screen (`BBIShell.set(...)`). |

At most 5 gridlines. Every chart shows a tooltip with a comparison, dims the other marks on hover, and runs a label-collision pass. Empty data shows "אין נתונים".

| Chart | Call | Notes |
|---|---|---|
| Columns vs target | `BBI.columns(el,{labels,values,target,threshold:.9,emphasis:'last',partialLast})` | `target` is a number or an array. The target is drawn as a dark tick. A value below target × threshold is red. `emphasis`: `'last'` (default; the rest are light), `'all'`, or `highlight:[i]`. When the insight talks about a specific month, pass `highlight:[i]` for that month. `partialLast` hatches a month that isn't closed yet. |
| Trend + forecast | `BBI.line(el,{labels,values,forecast:{labels,values,lo,hi}})` | The forecast is dashed, with a band and a "today" line. The crosshair tooltip shows the change from the previous point. |
| This year vs last | `BBI.compare(el,{labels,cur,prev,curName,prevName,threshold:.95,partialLast})` | Last year is grey. A drop below `threshold` is red. Draws a small key with the 2 series. `partialLast` marks an open quarter as hatched and "חלקי", never red. |
| Ranking | `BBI.ranking(el,{items:[{name,v,exception}],top:2})` | Names on the right. The top N are dark (keep 2 even for a "top 5" list, so only the leaders stand out). Extra rows fold into "אחרים (n)". |
| Bridge | `BBI.waterfall(el,{steps:[{name,v,total}],good:'up'})` | Totals are dark, increases green, decreases red. With `good:'down'` (for costs) the colors swap. |
| Change by group | `BBI.diverging(el,{items:[{name,v}],good:'up'})` | Plus or minus around 0. Bad is red, good is green. |
| Gantt | `BBI.gantt(el,{from,to,today,tasks:[{name,start,end,state,label}]})` | Dates are `'YYYY-MM-DD'`. `state` is one of done, active, late (red), todo, or milestone. Months switch to quarters when the range is long. Rows that don't fit show "+n שורות". |

To format numbers the same way elsewhere, use `BBI.fmt(v, unit)`. It never uses `Intl` he-IL, which puts ₪ after the number. With `BBI.he` the number comes wrapped in LRI…PDI and the word follows, so set it with `textContent` in an RTL element, **not** inside `.n`. A plus sign goes inside the marks: `f.replace('⁦', '⁦+')`. SVG text ignores LRI, so the kit converts it (`vis()`).

To add a chart type, add it to `bbi-charts.js` **in the shared repo**, not in a project's copy. Use the same helpers: `mount`, `nice`, `yAxis`, `xLabels`, `bind`, `tw`.
