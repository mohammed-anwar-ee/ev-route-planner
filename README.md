# EV Route Planner

Interactive electric-vehicle trip planner built in Python for **Jupyter / Google Colab**. It plans a driving route, estimates whether the battery can make it, and marks where to charge.

## Features

- Real road routing with the **OSRM** routing service
- Reverse geocoding of start and end points (**Nominatim / geopy**)
- Interactive **Folium** map with the route split into sections and suggested charging stops
- **ipywidgets** controls for battery capacity and vehicle efficiency; results update live
- Range estimate (capacity × efficiency) and trip energy-cost estimate

## Run

```bash
pip install requests folium geopy ipywidgets
```

Open `ev_route_planner.py` in Jupyter or Google Colab and run it; the controls and map appear in the notebook output.

## Tools

Python, Folium, OSRM API, geopy, ipywidgets
