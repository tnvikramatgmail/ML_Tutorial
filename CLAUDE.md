# ML Tutorial - KNN Interactive Webapp

## Project Overview
An interactive single-page webapp that teaches the K-Nearest Neighbors (KNN) algorithm using **real property data** from Bellingham Square, San Ramon, CA 94582.

## Tech Stack
- Single `index.html` file (HTML + CSS + JS)
- Leaflet.js (CDN) for satellite map
- Esri World Imagery satellite tiles
- Canvas-based scatter plot for feature-space visualization

## Real-World Data
- **36 real properties** on Bellingham Square loop street
- Data sourced from Zillow Zestimates, Redfin estimates, and recent sales
- Homes built 2002–2004 in the Windemere/Dougherty Valley subdivision
- Price range: ~$1.65M – $2.7M
- Classification threshold: **$2,150,000** (Moderate vs Expensive)

## Two KNN Modes
1. **Geographic KNN**: Click the satellite map to classify a location using Haversine distance to the K nearest properties
2. **Feature-Space KNN**: Click the scatter plot (Living Area vs Lot Size) to classify a hypothetical property using normalized Euclidean distance

## Key Features
- Esri satellite imagery overlay of the real neighborhood
- Clickable property markers with popups (address, beds/baths, sqft, price)
- Dashed connection lines to K nearest neighbors
- Adjustable K slider (1–15)
- Decision boundary visualization on scatter plot
- Expandable data table showing all 36 properties
- Responsive dark-theme design
