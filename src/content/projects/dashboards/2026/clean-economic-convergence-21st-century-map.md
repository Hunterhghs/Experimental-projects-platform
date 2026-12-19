---
type: dashboard
number: "2026-105"
title: "Clean Economic Convergence — 21st Century World Map"
subtitle: "Full-screen fixed-viewport interactive world map tracking the Clean Economic Convergence & Polycrisis Resilience Index (CEC-PRI) across all 195 UN-recognized sovereign nations (2026)"
description: "A full-screen, fixed-position interactive world map webapp mapping 21st-century Clean Economic Convergence & Polycrisis Resilience (CEC-PRI) across all 195 UN-recognized sovereign nations—with 8 choropleth layers, live α shock sensitivity, Red Zone highlighting, and country dossiers."
abstract: "Built as an edge-to-edge, fixed-viewport (100vw × 100vh) interactive cartographic web application, this atlas maps the 2026 World Clean Economic Convergence & Polycrisis Resilience Index (CEC-PRI) across all 195 UN-recognized sovereign states (167 Natural Earth vector polygons plus 28 interactive microstate and island-nation markers) using World Bank FY2027 income classifications. Eight switchable choropleth layers cover composite CEC-PRI Progress (global average 48.4%), Raw Convergence Score (54.2%), Polycrisis Exposure Pᵢ (0.515), Polycrisis Penalty (−5.8 percentage points), and all four weighted core pillars (Economic Convergence 30%, Clean Energy & Infrastructure 30%, Transition Readiness & Capital 20%, Human Resilience 20%). An interactive polycrisis dampening slider (α = 0%–50%, with 15% Low, 25% Baseline, and 35% Severe presets) dynamically recalculates all 195 national scores, rankings, and map colors in real time, paired with an 87-nation Climate Finance Red Zone overlay, instant search, regional camera fly-to presets, a 195-nation filterable leaderboard, and collapsible country dossiers."
topics: ["energy-transition", "climate", "economics", "development", "systemic-risk"]
keywords: ["clean economic convergence", "21st century", "world map", "CEC-PRI", "polycrisis resilience", "195 nations", "Climate Finance Red Zone", "World Bank FY2027", "ND-GAIN", "WEF ETI 2026", "WorldRiskIndex 2026"]
regions: ["Global", "Europe & Central Asia", "Sub-Saharan Africa", "Latin America & Caribbean", "East Asia & Pacific", "Middle East & North Africa", "South Asia", "North America"]
authors:
  - name: "Hunter Hughes"
    role: "Founder, H Heuristics"
date: 2026-12-19
embed: "/dashboards/clean-economic-convergence-21st-century-map/app/"
status: published
---

<p>Designed as a <strong>whole-page, fixed-position interactive world map webapp</strong> (click <strong>Open full screen ↗</strong> for the full edge-to-edge <code>100vw × 100vh</code> cartographic canvas), this dashboard maps all <strong>195 UN-recognized sovereign states</strong> across eight switchable choropleth layers with smooth pan-and-zoom, regional camera fly-to presets, instant 195-nation search, and a live <strong>Polycrisis Shock Sensitivity (α)</strong> slider that recalculates every nation's score and global rank on the fly.</p>

<h2 id="formula">Index architecture &amp; 2026 global benchmarks</h2>

<p>Each nation's composite score follows the workbook formula <code>CEC-PRI = (0.30·C + 0.30·E + 0.20·R + 0.20·H) × (1 − α·Pᵢ)</code>, where <strong>Pᵢ</strong> combines three weighted risk layers: Physical &amp; Climate Hazard (40%), Environmental &amp; Health Vulnerability (30%), and Macro-Fiscal &amp; Debt Trap exposure (30%). Under the 2026 baseline (<code>α = 25%</code>), the 195-nation global average Raw Convergence Score is <strong>54.2%</strong>, declining by an average polycrisis penalty of <strong>−5.8 percentage points</strong> to a global average CEC-PRI of <strong>48.4%</strong>—with <strong>29 Frontier Leaders</strong> (≥75%), <strong>36 Advancing</strong>, <strong>66 Bifurcated / Emerging</strong>, <strong>64 High-Vulnerability</strong> (&lt;35%), and <strong>87 nations</strong> flagged in the <strong>Climate Finance Red Zone</strong>.</p>

<h2 id="sources">Empirical calibration &amp; cartography</h2>

<p>Vector country borders render locally via vendored D3.js and Natural Earth 110m GeoJSON (zero external map tile servers or API keys), augmented by 28 interactive microstate and island-nation markers so every UN-recognized sovereign state is mapped and inspectable. Country classifications use official World Bank FY2027 income groups; 38 major economies are tagged <em>Empirical Anchor</em> (calibrated directly against WEF Energy Transition Index 2026, WorldRiskIndex 2026, ND-GAIN, Columbia Climate School's Climate Finance Vulnerability Index, and WHO/IEA benchmarks), while 157 economies carry transparent <em>Modeled 2026 Est.</em> baselines.</p>
