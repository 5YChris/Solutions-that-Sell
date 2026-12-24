# Solutions that Sell

Weekly partner picks, supplier rotations and specials for [5ymarketing.com](https://www.5ymarketing.com).

| File | What it holds | How it changes |
|---|---|---|
| `feed.json` | Partner picks from Innovation Line, Twintech and Rupt, plus the partner list | Refreshed every Tuesday by the scheduled update |
| `capamerica.json` | Cap America styles from the Midyear New Styles and Holiday catalogs, plus 2027 new styles (group `new`, with an optional `deco` decoration idea) | Rotates 4 per week on its own; two 2027 new styles lead each week Jan 1–Feb 28 (tagged "New for 2027", Value Plus styles first) and then join the regular rotation, knits keep 2 slots through Mar 31, holiday styles through Dec 31 |
| `uma.json` | uma Plastic and Metal pens from the uma News 2026 catalog | Rotates 2 + 2 per week on its own |
| `pei.json` | PEI styles (Callaway, Original Penguin, PGA TOUR) from the 2027 catalog; new 2027 styles are tagged "New for 2027" | Rotates on its own; fills the main grid |
| `videos.json` | Supplier videos for the Watch & Sell page: Innovation Line and uma (YouTube), Cap America (Vimeo). Each video has a category for the Browse All Videos library; `skip` keeps a video out of the weekly picks; `seasons` sets which categories are featured by month | Rotates 6 per week on its own; Tuesday update fills in missing Innovation Line names |
| `specials.json` | Supplier specials and closeouts | Added from flyers; offers with an end date disappear after it |
| `embed.js` | Draws the home page (Partner of the Week, rotating Tuesdays through the partner list in `feed.json`, plus one pick from each other partner), the Solutions that Sell page, the Specials page and the Watch & Sell videos page | — |

All rotations change on Tuesdays (Central time). Preview: https://5ychris.github.io/Solutions-that-Sell/
