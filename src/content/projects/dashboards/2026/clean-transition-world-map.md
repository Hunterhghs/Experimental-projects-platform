---
type: dashboard
number: "2026-097"
title: "Global Clean Transition World Map"
subtitle: "Full-screen fixed-viewport interactive cartographic atlas of clean convergence, renewables, carbon decoupling, and energy access across 191 economies"
description: "A full-screen, fixed-position interactive world map webapp tracking the global clean transition across 191 economies—with six choropleth layers, smooth pan-and-zoom cartography, country dossiers, and 2025–2026 global benchmarks."
abstract: "Built as a fixed-viewport, edge-to-edge cartographic web application, the Global Clean Transition World Map lets users explore the geography of decarbonization and clean development across 191 economies (2000–2025) without leaving the map canvas. Six switchable choropleth layers—Clean Convergence Index, Renewable Energy Share, 10-Year Carbon Decoupling, Carbon Intensity, Electricity Access, and Clean Cooking Access—pair Natural Earth vector geometry with World Bank WDI series, Ember 2026 electricity inflection milestones, and IEA 2026 investment benchmarks. Floating glassmorphism controls provide instant country search, regional camera fly-to presets, light/dark cartography, and a collapsible country inspector featuring 2000–2024 per-capita CO₂ trails."
topics: ["energy-transition", "climate", "economics", "development"]
keywords: ["clean transition", "world map", "interactive atlas", "choropleth", "renewables", "carbon decoupling", "carbon intensity", "electricity access", "clean cooking", "World Bank WDI"]
regions: ["Global", "East Asia & Pacific", "South Asia", "Sub-Saharan Africa", "Latin America & Caribbean", "Middle East & North Africa", "Europe & Central Asia", "North America"]
authors:
  - name: "Hunter Hughes"
    role: "Founder, H Heuristics"
date: 2026-12-09
embed: "/dashboards/clean-transition-world-map/app/"
status: published
---

<p>Designed as a <strong>full-screen, fixed-position cartographic webapp</strong> (launch the <strong>Full screen ↗</strong> view for an edge-to-edge <code>100vw × 100vh</code> map experience), this atlas maps six empirical dimensions of the global clean transition directly onto Natural Earth vector country polygons with smooth mouse-wheel zoom, drag-to-pan, instant country search, and regional camera presets.</p>

<h2 id="method">Method and sources</h2>

<p>Vector country borders use Natural Earth 110m GeoJSON rendered locally via D3.js (zero external map tile servers or API keys). Country-level indicators (2000–2025) are sourced from the World Bank World Development Indicators API (updated November 2026) across 191 matched economies, paired with global 2025 clean-power milestones from Ember's <em>Global Electricity Review 2026</em> and 2026 capital-allocation totals from the IEA's <em>World Energy Investment 2026</em>.</p>
