# Find Us a Second Earth: Exoplanet Shortlist in Power BI

My Round 2 entry for the **Power BI DataViz World Championships 2026**. The brief: from every confirmed exoplanet, decide where a telescope should look first, and explain why.

![Cover](images/cover.png)

## The story in one line

Of 6,470 known worlds, only 21 are rocky-sized and in the habitable zone, and the 9 closest of those all have estimated sizes. The planets easiest to observe are the ones we know least about.

## Report pages

| Page | Audience | Question it answers |
|---|---|---|
| **The Census** | Curious public | What is out there, and how did we find it? |
| **The Shortlist** | The Board | Where should the telescope look first, and why? |
| **Planet Dossier** (drillthrough) | Anyone | Everything we know, and do not know, about one candidate |

![The Census](images/census.png)
![The Shortlist](images/shortlist.png)
![Planet Dossier](images/dossier.png)

## Key findings

- **Detection bias shapes the catalogue.** 74% of planets were found by the transit method, which favours short, close orbits, so 81% get too much starlight for liquid water.
- **Kepler and K2 found 52% of all known planets**; 2016 alone added 1,504.
- **The most common planet size does not exist in our solar system.** Super-Earths and mini-Neptunes make up 39% of known exoplanets.
- **The funnel:** 6,470 planets, 5,833 with enough data, 188 in the habitable zone, 21 also rocky-sized, 3 with high confidence.
- **The tension:** at the default weights Kepler-1649 c ranks first, but its Earth similarity could be anywhere from 0.72 to 0.91 once measurement error is included.

## Method

**Earth-like** means two tests: in the habitable zone, and rocky-sized (0.5 to 1.6 Earth radii in this data). The limits are computed from the data, not typed in.

**Shortlist score** is a weighted average of three parts, with weights set by the user through what-if parameter sliders (default 50 / 30 / 20):

- **Earth similarity:** `ES = 1 - sqrt(0.5 * [((R-1)/(R+1))^2 + ((S-1)/(S+1))^2])`, where R is radius and S is starlight, both relative to Earth.
- **Certainty:** catalogue confidence (High 1.0, Medium 0.6, Low 0.3), minus 0.2 if the planet is flagged as controversial.
- **Proximity:** `1 - log10(distance in light-years) / log10(1500)`, clamped to 0 to 1.

**Uncertainty:** worst-case and best-case Earth similarity are calculated from the catalogue error bars for radius and starlight.

**Missing data** is counted and shown, never dropped: 637 planets cannot be judged for the habitable zone, and 9 of 21 candidates have an estimated radius, so their ranges understate the true uncertainty. The report says this wherever those planets appear.

## Technical highlights

- Star-schema model (FactPlanet, DimStar, DimDiscovery, DimYear) with a disconnected solar-system reference table
- 40+ DAX measures, including dynamic titles, `RANKX` ranking, the `TOPN` / `ADDCOLUMNS` virtual-table pattern, and a `DATATABLE` + `SWITCH` funnel
- What-if parameters drive the ranking and every headline on the Shortlist page
- Built-in visuals only, no external data
- **Accessibility:** alt text that states each visual's insight, logical tab order, colour-blind-safe Okabe-Ito palette, high-contrast dark theme

All measures are in [`dax/Earth2_Measures.dax`](dax/Earth2_Measures.dax).

## Repository contents

```
report/   Earth2_SecondEarth.pbix
dax/      Earth2_Measures.dax
images/   cover and page screenshots
```

## How to open

Download `report/Earth2_SecondEarth.pbix` and open it in Power BI Desktop (Windows). The data is already loaded, so no refresh is needed.

## Data

Exoplanet data supplied by the challenge organisers (a snapshot taken on 15 November 2026), derived from the NASA Exoplanet Archive. No other data was used.

## Author

**Aakanksha**: data engineer and MSc Computer Science (Data Analytics) graduate, University of Galway.

Also see my Round 1 entry: [Pillow & Key investment strategy](https://github.com/aakanksha1500/pillow-key-powerbi-investment-strategy).
