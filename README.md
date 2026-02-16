# Count of Sales by City and Region

A Power BI dashboard that visualizes sales volume across geographic locations. The project provides an interactive map-based view of sales counts, broken down by city, state, and region, enabling quick identification of high-performing areas and regional trends.

## Tech Stack

| Category | Technology |
|---|---|
| **BI Platform** | Microsoft Power BI Desktop |
| **File Format** | `.pbix` (ZIP archive with JSON metadata and XPress9-compressed data model) |
| **Visualization** | Interactive map with aerial view, drill-through filtering, zoom, and lasso selection |
| **Data Model** | Tabular model with `Orders` table (Sales, City, State, Region) |
| **Aggregation** | `CountNonNull` on the `Sales` column |
| **Theme** | CY22SU03 — Contoso-style palette (blue/purple tones) |

## Project Structure

```
Count-of-Sales-by-city-and-Region/
├── README.md
└── Count of Sales by City and Region.pbix
    ├── Version                         # Power BI format version (1.25)
    ├── [Content_Types].xml             # MIME type definitions
    ├── Settings                        # Query and analysis settings
    ├── Metadata                        # Project metadata (version, creation info)
    ├── DiagramLayout                   # Data-model diagram layout
    ├── SecurityBindings                # Security configuration
    ├── DataModel                       # Compressed tabular data model (Orders table)
    └── Report/
        ├── Layout                      # Page and visual configuration
        └── StaticResources/
            └── SharedResources/
                └── BaseThemes/
                    └── CY22SU03.json   # Color and styling theme
```

> **Note:** The `.pbix` file is a binary ZIP archive. The tree above shows its internal structure for reference.
