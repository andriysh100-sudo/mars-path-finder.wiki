Mars Navigatorz — Project Wiki

## Overview

Mars Navigatorz is a Python desktop application developed for the NASA Space Apps Challenge 2026.

The project aims to help future Mars explorers analyze Martian terrain using an interactive, multi-layered map based on NASA mission data.

## Tech Stack

* Python — Core application logic

* PySide6 (Qt) — Desktop GUI

* NumPy — Terrain data processing

* NASA Mars Trek / MRO HiRISE — Martian elevation data

## Main Features

* Interactive Map Interface — View Martian terrain in a fullscreen application.

* Map Layers — Switch between optical, elevation, slope, and thermal views.

* Terrain Data — Use NASA elevation data from Gale Crater.

* Modular GUI — Separate components for map controls and navigation.

## Project Structure

```text 
mars-path-finder/
├── app/
│   ├── main.py
│   ├── gui/
│   │   ├── interactiveMap.py
│   │   ├── mapWindow.py
│   │   └── widgets/
│   │       ├── exitButton.py
│   │       ├── getPathButton.py
│   │       ├── mapLabel.py
│   │       └── mapToggleButton.py
│   └── data/map/
│       ├── elevation_map.png
│       ├── mars_map.png
│       ├── optical_map.png
│       └── slope_map.png
├── data/
├── docs/
├── scripts/
│   ├── a_star.py
│   └── fetch_data.py
├── README.md
└── requirements.txt
``` 

## Data Source

The project uses elevation data from Gale Crater, Mars, obtained through NASA Mars Trek.

Mission: Mars Reconnaissance Orbiter (MRO)

Instrument: HiRISE

Dataset: Gale Crater Digital Elevation Model (DEM)

Resolution: Approximately 2.5 m per pixel

Data size: 2000 × 2000 cells

## Project Goal

Develop a simple and accessible Mars exploration tool that combines scientific terrain data with an intuitive desktop interface to support future Marswalk planning.

Developed as part of NASA Space Apps Challenge 2026.