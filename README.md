# HexForge — Strategic Hexagonal Map Playground
HexForge is a lightweight, self-contained, single-file HTML5 web application for creating, editing, and testing strategic hexagonal maps directly in your browser. Built with procedural Canvas2D rendering and zero external dependencies, you can open it locally or host it straight on GitHub Pages

## Features

- **20 Procedurally Illustrated Biomes** with live mini-hex palette previews and search filtering, including:
  - *Grasslands & Wetlands:* Temperate Steppe, Meadow, Savanna, Wetland
  - *Forests & Jungles:* Tropical Forest, Bamboo Forest, Wet/Moist Forest, Evergreen Alpine Forest, Temperate Woodland
  - *Water & Coast:* Deep Ocean, Shallow Sea, Coral Reef, Freshwater Lake
  - *Arid, Highland & Alpine:* Desert/Dunes, Scrubland, Highland Hills, Tundra/Permafrost, Glacial, Alpine Peaks, Volcanic Wastes
- **Features, Labels & Strategic Markers** — Place settlements, keeps, resources, and custom labels via the *Features & Paths* tab.
- **Road & River Networks** — Paint connected roads and center-hex rivers directly across tiles.
- **Hex Border Rivers** — Draw and toggle rivers cleanly along hex edges with automatic hover snapping, rounded joins, eraser cleanup, and crossing movement penalties.
- **A\* Pathfinding** — Compute optimal movement paths between hexes using selectable unit profiles, terrain movement costs, and river-crossing penalties.
- **Seeded Procedural Map Generator** — Quickly spin up new worlds using a configurable seed via the **Generate** button.
- **Undo / Redo History** — Safely iterate on terrain, roads, rivers, and features.
- **View Overlays & Controls** — Toggle grid lines, coordinates (`q,r`), relief shading, icons, Line of Sight (LoS), and flat rendering modes.
<img width="1583" height="897" alt="hexforge-map" src="https://github.com/user-attachments/assets/adb6db5d-a27a-4c4f-9095-833c6d3a2dc8" />

## Getting Started

No build step, package manager, or server is required.

1. Download or clone this repository.
2. Open `strategic_hex_map_playground.html` in any modern web browser.
3. Start painting biomes, drawing roads and border rivers, or click **Generate** to create a procedural map.

*(Optional)* Enable **GitHub Pages** in your repository settings to run HexForge directly in the browser from your repo URL.

## Controls & Shortcuts

### Mouse Controls
| Action | Control |
| :--- | :--- |
| **Pan Map** | Hold **Right Mouse Button (RMB)** and drag, or hold **Space** + drag |
| **Paint / Draw / Toggle** | **Left Mouse Button (LMB)** click or drag with the active tool |
| **Draw Border River** | With the Border River tool active, hover near any hex edge to snap, then click or drag to draw/toggle |
| **Zoom** | Mouse wheel or the `-` / `+` zoom controls in the bottom-right corner |

### Keyboard Shortcuts
| Key | Action |
| :--- | :--- |
| `B` | Paint biome tool |
| `R` | Road painting tool |
| `W` | Center river painting tool |
| `T` | Hex border river tool |
| `P` | Pathfinding tool |
| `Space` | Hold to pan canvas |
| `Alt` | Eyedropper / pick biome from map |
| `Esc` | Close active modal |

## Save & Load Functionality

Click the **Save** button in the top-right toolbar to open the centered Save & Load modal (press `Esc` or click outside the modal to close it).

- **Export JSON** — Downloads your entire map state (tiles, biomes, roads, center rivers, border rivers, features, labels, and map metadata) as a `.json` file.
- **Load JSON (File Picker)** — Select a previously saved `.json` file from disk to restore your map.
- **Load JSON (Drag & Drop)** — Drag and drop a `.json` map file directly into the modal drop zone.
- **Copy / Paste JSON** — Copy the raw map JSON to your clipboard for quick sharing, or paste JSON straight into the text area to load it.
- **Export PNG** — Save a snapshot image of your current map canvas.

## Project Structure

```text
.
├── strategic_hex_map_playground.html   # Complete self-contained application (HTML, CSS, JS)
└── README.md                           # Documentation
```
