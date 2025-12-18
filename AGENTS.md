# Agent Instructions & Project Log

## Application Overview
**Project Name**: Global Weather Explorer
**Objective**: Provide a premium, map-driven weather experience using only client-side technologies and open APIs. The app must be visually stunning, interactive, and "fun" to use.

## Core Mandates for Agents
1.  **Vanilla Only**: No React, Vue, Tailwind, or Build tools. Use standard ES Modules if needed.
2.  **No API Keys**: Rely on Open-Meteo, Nominatim, and Geolocation. Do NOT hardcode or require user keys.
3.  **Visual Excellence**: High-end CSS is a requirement. Use glassmorphism, gradients, and animations.
4.  **Logging**: Maintain the "Development Log" section below for every major change or strategic decision.

## Strategies & Ideas
- **Map Interaction**: Focus on "Click-to-Weather". The map is the primary input.
- **Data Freshness**: Cache weather data in session storage to avoid unnecessary API hits while the user explores.
- **Visual Feedback**: Use color-coded markers (Heatmap style) to show temperature ranges globally at a glance.
- **Accessibility**: Ensure the map and weather overlays are screen-reader friendly despite the heavy visual focus.

## Development Log

### 2025-12-18
- **Initial Setup**: Created `PLAN.md` and `AGENTS.md`.
- **Strategy**: Decided on Leaflet.js and Open-Meteo as the foundation.
- **Design Note**: Planning a sleek dark mode by default with neo-glassmorphism elements.
