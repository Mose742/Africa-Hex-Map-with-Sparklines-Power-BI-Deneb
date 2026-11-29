# Africa Hex Map with Sparklines — Power BI + Deneb

A honeycomb "tile map" of all **54 African countries**, built in **Power BI** with the **[Deneb](https://deneb-viz.github.io/)** custom visual (Vega-Lite). Each hexagon is one country and holds a tiny trend line (sparkline) for 2002–2017, its latest value, and how much it changed.

![Africa hex map preview](images/preview_v2.png)

> ⚠️ **All data in this repository is dummy data**, generated for demonstration purposes. It does not describe any real indicator. Swap in your own data using the same columns.

---

## The story behind it

This project started as a remake of a well-known Deneb visual: *"The Percentage of U.S. Workers At or Below the Federal Minimum Wage by State, 2002–2017"*, a US state hex map with sparklines.

- Original Power BI / Deneb recreation by **Pha Nguyen** ([@phanguyenx](https://twitter.com/phanguyenx))
- Inspired by the work of **Klaus Schulte**
- Original source data: U.S. Bureau of Labor Statistics

I wanted the same idea for Africa. Tile maps are a great fit for the continent: on a normal map, small countries such as Rwanda, Burundi, The Gambia or the island states almost disappear next to Algeria or DR Congo. Giving every country the **same-sized hexagon** puts all 54 on equal footing while keeping a recognisable shape of the continent.

Along the way the visual evolved in three steps:

| Version | What changed |
|---|---|
| **v1 – teal** | Straight port of the US design to an African grid |
| **v1 – African theme** | Earthy palette (savanna gold → ochre → terracotta → deep brown), hexagons shaded by their latest value |
| **v2 – storytelling** | Data-driven title, biggest-mover callout, change arrows, region outlines, legends, richer tooltips, cross-filtering |

<p>
  <img src="images/preview_v1_teal.png" width="49%" alt="v1 teal">
  <img src="images/preview_v1_african_theme.png" width="49%" alt="v1 African theme">
</p>

---

## Features (v2)

- **Data-driven headline**: the title is computed from the data, e.g. *"Share rose in 30 of 54 African countries between 2002 and 2017"*.
- **Biggest-mover callout**: the country with the largest change is named in the subtitle and circled on the map.
- **Change since the first year**: ▲ green / ▼ terracotta, in percentage points.
- **Sparklines** with a light area fill, an end dot, and a faint dot at the **peak year**.
- **Fill colour** = latest value (legend included); **outline colour** = region (North, West, Central, East, Southern – UN geoscheme).
- **Rich tooltips**: country, region, first and last values, peak year and value, change.
- **Cross-filtering**: click a hexagon to filter the other visuals on the report page.
- Text automatically switches between dark and light for readability on each hexagon.

---

## Repository layout

```
africa-hex-map/
├── README.md
├── data/
│   ├── Africa_hex_map_sparkline_data.csv        # v1: 5 columns
│   └── Africa_hex_map_sparkline_data_v2.csv     # v2: adds Country + Region
├── templates/
│   ├── Africa_hex_map_deneb_template.json               # v1 teal
│   ├── Africa_hex_map_deneb_template_african_theme.json # v1 African palette
│   └── Africa_hex_map_deneb_template_v2.json            # v2 full version
└── images/
    ├── preview_v1_teal.png
    ├── preview_v1_african_theme.png
    └── preview_v2.png
```

---

## Data dictionary

One row per **country × year** (54 countries × 16 years = 864 rows).

| Column | Type | Description |
|---|---|---|
| `Column` | number | Horizontal grid position of the hexagon. Even rows use half-steps (0.5, 1.5 …) so the rows interlock like a honeycomb. |
| `Row` | number | Vertical grid position (0 = top / north). |
| `Year` | whole number | 2002 – 2017. |
| `Total` | decimal | The value being plotted, stored as a share (0.031 = 3.1 %). **Dummy data.** |
| `Abbreviation` | text | ISO 3166-1 alpha-2 country code (e.g. `NG`, `KE`, `ZA`). |
| `Country` | text | Full country name *(v2 only)*. |
| `Region` | text | North, West, Central, East or Southern Africa (UN geoscheme) *(v2 only)*. |

Island nations (Cabo Verde, São Tomé and Príncipe, Seychelles, Comoros, Madagascar, Mauritius) are placed at the edges, separated from the mainland.

**Using your own data:** keep `Column`, `Row` and `Abbreviation` as they are, and replace `Total` (and the years, if needed) with your own indicator. The spec detects the first and last year automatically.

---

## How to use it in Power BI

**Requirements:** Power BI Desktop and the **Deneb** visual (get it from *AppSource*: Visualizations pane → `…` → *Get more visuals* → search "Deneb").

1. **Load the data**: *Home → Get data → Text/CSV* → choose `data/Africa_hex_map_sparkline_data_v2.csv` → *Load*.
2. **Add a Deneb visual** to the page and make it large (about 1200 × 850 px works well).
3. **Add the fields in this exact order** to the Deneb *Values* well:
   **Column, Row, Year, Total, Abbreviation, Country, Region**
   *(for the v1 templates use only the first five: Column, Row, Year, Total, Abbreviation)*
4. For **each** field, click the small arrow next to it and choose **Don't summarize**.
5. Click the Deneb visual → *Edit* → **Create using: Existing template** → import `templates/Africa_hex_map_deneb_template_v2.json` → map the fields if asked → **Create**.
6. *(Optional)* For click-to-filter: Format pane → Deneb → *Interactivity* → turn on **Cross-filtering**.

**Tips**
- If the map is cut off, make the visual larger or lower `width` / `height` at the top of the spec.
- Colours are defined near the top of each layer: change the `range` lists to restyle.

---

## Built with

- [Power BI](https://powerbi.microsoft.com/)
- [Deneb](https://deneb-viz.github.io/) — declarative visualization in Power BI
- [Vega-Lite](https://vega.github.io/vega-lite/)

## Credits

- Original US hex map recreation: **Pha Nguyen**
- Inspiration: **Klaus Schulte**
- Africa adaptation: **Moses**

Feel free to fork, reuse and adapt. Please keep the credits above.
