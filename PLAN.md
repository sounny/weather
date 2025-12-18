# Development Plan - Global Weather Map App

## Overview
A map-centric, vanilla JavaScript weather application that allows users to explore current weather conditions, forecasts, and advisories globally without requiring API keys.

## Phase 1: Foundation & Infrastructure
- [ ] Initialize project structure (Vanilla JS/HTML/CSS).
- [ ] Integrate **Leaflet.js** for the map component.
- [ ] Setup **Open-Meteo API** integration (No-key weather data).
- [ ] Implement browser **Geolocation API** for initial positioning.

## Phase 2: Core Features
- [ ] Map click interaction to fetch weather for any coordinate.
- [ ] Weather Dashboard overlay:
    - Current Temperature
    - Precipitation Probability
    - Wind Speed & Direction
    - Weather Alerts/Advisories (using Open-Meteo's alerts if available or other public sources).
- [ ] Search functionality (using **OpenStreetMap Nominatim**).

## Phase 3: Visual Excellence (Premium UI)
- [ ] Implement a "Glassmorphism" design for weather cards.
- [ ] Add dynamic backgrounds or icons based on weather state (Sunny, Rainy, Snowy).
- [ ] Smooth transitions and micro-animations for data loading.
- [ ] Responsive design for mobile and desktop.

## Phase 4: Polish & "Fun" Factors
- [ ] Interactive map markers that change color based on temperature.
- [ ] Unit conversion (Celsius/Fahrenheit).
- [ ] Local storage to remember the user's last viewed location.
- [ ] Detailed "fun" weather descriptions.

## Technology Stack
- **Mapping**: Leaflet.js
- **Weather Data**: Open-Meteo API (Open Data)
- **Geocoding**: Nominatim (OpenStreetMap)
- **Styling**: Vanilla CSS (Custom Properties, Flex/Grid)
- **Logic**: Vanilla JavaScript (ES6+ Modules)
