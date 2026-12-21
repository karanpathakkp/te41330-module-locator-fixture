# TE-41330 fixture: module locator recorded on a half-loaded header

`index.html` starts in a **signing-in** header and rebuilds it into the **signed-in** header after `delay` seconds (default 15).
The same absolute xpath points to a different element in each state:

| absolute xpath | signing-in (0–15 s) | signed-in (after 15 s) |
|---|---|---|
| `/html/body/div[1]/header[1]/div[1]/div[1]/div[2]/div[1]/div[2]` | **Locations** → Select a Store | **120 Points** → Rewards |
| `/html/body/div[1]/header[1]/div[1]/div[1]/div[1]/a[1]/div[2]` | (does not exist) | **Locations** → Select a Store |

## Query params
- `delay=N`: seconds until the header settles (default 15)
- `state=loggedin`: start already signed in
- `debug=1`: show the live xpath of Locations and what the "bad" slot holds

## Repro
1. **Break:** author a module with `Open index.html`, `Wait 10 sec`, `Click Locations`, `Click Order Pickup on Downtown`, and `Assert "Menu List"`. Locations is recorded at the bad slot.
2. Reuse the module in a test where the page has settled: `Wait 16 sec`, or open `index.html?state=loggedin`. The click lands on **120 Points** and you get **Rewards** instead of Menu List.
3. **Good:** author the same module with `Wait 16 sec`. Locations is recorded at `.../div[1]/a[1]/div[2]` and every replay reaches Menu List.
