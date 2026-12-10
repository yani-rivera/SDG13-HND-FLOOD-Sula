# SDG13-HND-FLOOD - Sula Valley

Interactive maps of the Valle de Sula (Cortés, Yoro and Atlántida, Honduras): where the water
came in the storms Eta and Iota (2020) and Sara (2024), how deep it was, and how high to build
so homes stay above it.

**Open the maps:** https://yani-rivera.github.io/sdg13-hnd-flood/sula/

| Page | What it is |
|---|---|
| [Flood profile](index.html) | The valley's height, the height above the nearest river, the flood water seen by satellite in each storm, its estimated depth, and how the storms compare. |
| [Above the water](floor.html) | How high to raise the floor so it stays dry in floods like these. Move the freeboard and see the map change. |

Each page links to the other, and to the list of all valleys. Both pages work on phones and computers, and offline: save the page and open it without
internet.

## How to use them

**Flood profile**
- Choose a map in the menu (height, height above the river, depth in each storm,
  comparison of storms).
- Tap or click any place to read its value.
- Turn the relief on or off, and change how strong the colours are, with the controls under
  the map.

**Above the water**
- **Freeboard**: the "just in case" height added above the deepest water seen. Move the
  slider and watch the areas and the colours change.
- **Low land**: where no water was seen, a minimum raise from the height above the nearest
  river. Switch it off to see only what the storms showed.
- Tap or click a place to read: how high to raise the floor, the deepest water seen, and its
  height above the river. On a keyboard, the arrow keys move the reading point.

## Read with care

- This is **guidance from these storms, not a building code**: a larger storm can come.
- Depths are estimated from satellite flood outlines and a 30 m terrain model; in towns they
  are probably too shallow. Iota was seen a week after its peak, so it shows less water than
  there was.
- A 30 m terrain model cannot see the levees (bordos) and drainage canals: low land is not
  always where the water goes with them in place.

## The data

Every map, grid and table behind these pages, with full provenance, is open on Zenodo:

- **Flood profile**: [10.5281/zenodo.25059134](https://doi.org/10.5281/zenodo.25059134)
- **Above the water** (floor heights, buildings and reported places by municipality):
  [10.5281/zenodo.25060483](https://doi.org/10.5281/zenodo.25060483)

The code that made them: [github.com/yani-rivera/sdg13-hnd-flood](https://github.com/yani-rivera/sdg13-hnd-flood)
(version 0.18.2). Anyone can rebuild the maps from the inputs listed in each record.

## How to cite

Rivera, Yanira A. (2026). *SDG13-HND-FLOOD - Sula Valley Flood Profile* (version 0.18.2)
[Data set]. Zenodo. https://doi.org/10.5281/zenodo.25059134

Rivera, Yanira A. (2026). *SDG13-HND-FLOOD - Sula Valley Above the Water: How High to Build*
(version 0.18.2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25060483

Each page also carries its own "How to cite".

## Privacy and security

The pages are single self-contained files: no cookies, no trackers, no analytics, and no
requests to other sites. A strict content security policy lets only the page's own code run,
and every name and label in the data is shown as plain text. The only links that leave the
page are the ones to the data records and the citation.

## Copyright and licences

© 2026 Yanira A Rivera (ORCID [0000-0003-3309-5256](https://orcid.org/0000-0003-3309-5256)).

- Maps and data: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), as
  FABDEM's terms require for anything made from it.
- Tables of OpenStreetMap places (in the Above the water record): Open Database License (ODbL)
  1.0, © OpenStreetMap contributors.
- Code: MIT License.

**Data credits:** FABDEM V1-2 (Hawker et al. 2022, doi:10.1088/1748-9326/ac4d4f), University of
Bristol and Fathom, made from Copernicus DEM GLO-30 © DLR e.V. 2010-2014 and © Airbus Defence
and Space GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA. Flood
outlines © European Union, Copernicus Emergency Management Service (EMSR481, EMSR482,
EMSR778). Rivers: HydroRIVERS (Lehner & Grill 2013), HydroSHEDS. Buildings and places ©
OpenStreetMap contributors (Geofabrik extract). Boundaries: OCHA COD-AB Honduras.

## Updating the pages

From the repository, after a new run:

```bash
python scripts/deploy_pages.py SULA --name "SDG13-HND-FLOOD - Sula Valley" --out docs/sula \
    --data "Flood profile data (Zenodo)=https://doi.org/10.5281/zenodo.25059134" \
    --data "Above the water data (Zenodo)=https://doi.org/10.5281/zenodo.25060483"
```

Made openly so that families, schools and municipalities can see where the water has been,
and build where it cannot reach.
