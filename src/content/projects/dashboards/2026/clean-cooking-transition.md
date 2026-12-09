---
type: dashboard
number: "2026-099"
title: "Clean Cooking Transition Dashboard"
subtitle: "Fixed-viewport interactive webapp tracking the 2.0-billion clean cooking deficit, the Asia-to-Africa geographic shift, household air pollution mortality, and 2026–2030 financing pathways across 191 economies"
description: "A fixed-position full-viewport webapp mapping clean cooking access, population deficits, eCooking grid headroom, 2000–2030 regional trajectories, and an investment & carbon-finance simulator across 191 economies."
abstract: "Built as a fixed-position, edge-to-edge web application (100vw × 100vh), the Clean Cooking Transition Dashboard synthesizes 2025–2026 global energy-access benchmarks with World Bank WDI country series across 191 economies (2000–2024). Around 2.0 billion people—roughly one-quarter of humanity—still rely on polluting cooking fuels, generating 2.9 million premature household air pollution deaths and 95 million DALYs annually. While India and China delivered 94% of global net deficit reductions since 2010, Sub-Saharan Africa's deficit reached 970 million in 2024 and is projected to represent roughly 70% of the remaining 1.6-billion gap by 2030. Four integrated command-center views—a D3 Natural Earth atlas with eCooking readiness layers, 2000–2030 regional trajectories, an investment and carbon-finance policy simulator, and a searchable 191-economy priority table—allow users to diagnose country-level transition levers without leaving the fixed viewport."
topics: ["energy-transition", "development", "economics", "climate"]
keywords: ["clean cooking", "SDG 7", "household air pollution", "eCooking", "LPG", "Sub-Saharan Africa", "energy access", "carbon finance", "WHO", "World Bank WDI"]
regions: ["Global", "Sub-Saharan Africa", "South Asia", "East Asia & Pacific", "Latin America & Caribbean", "Middle East & North Africa", "Europe & Central Asia", "North America"]
authors:
  - name: "Hunter Hughes"
    role: "Founder, H Heuristics"
date: 2026-12-09
embed: "/dashboards/clean-cooking-transition/app/"
status: published
---

<p>Designed as a <strong>fixed-position, full-viewport command-center webapp</strong> (launch the <strong>Full screen ↗</strong> view for an edge-to-edge <code>100vw × 100vh</code> application experience with zero outer-frame scrolling), this dashboard pairs a D3 Natural Earth cartographic atlas with 2000–2030 regional shift analytics, a 2026–2030 investment and carbon-finance policy simulator, a searchable 191-economy priority table, and a pinned country diagnostic rail.</p>

<h2 id="findings">Key 2025–2026 empirical findings</h2>

<ul>
  <li><strong>Global deficit &amp; deceleration:</strong> Approximately <strong>2.0 billion people</strong> (75.4% global access in 2024) still rely on polluting cooking fuels. Deficit reduction has slowed from a peak of ~80 million/year in the mid-to-late 2010s toward a projected ~30 million/year by 2030, leaving ~1.6 billion without access on current trends (<em>Tracking SDG 7: The Energy Progress Report 2026</em>).</li>
  <li><strong>The Asia-to-Africa shift:</strong> Between 2010 and 2024, India and China delivered 94% of global net progress, shifting the center of gravity from Asia (70% of the deficit in 2010) to Africa (50% in 2024; projected ~70% by 2030). Sub-Saharan Africa's deficit reached 970 million in 2024 as population growth (+14M) outpaced new clean connections (~12M).</li>
  <li><strong>Urban–rural &amp; concentration gaps:</strong> Urban access reached 89% in 2024 versus 56% in rural areas (1.5 billion of the 2.0 billion deficit is rural), while the top 20 deficit nations account for 75% of people without clean cooking and 48.9 million forcibly displaced people lack access.</li>
  <li><strong>Health burden &amp; investment gap:</strong> Household air pollution causes <strong>2.9 million premature deaths/year</strong> (including over 309,000 children under age five) and ~95 million DALYs (WHO, December 2025). Closing the global gap by 2030 requires ~400 million new connections/year and a 3.2× rise in annual investment to <strong>$8 billion/year</strong> globally—including <strong>$4 billion/year</strong> in Sub-Saharan Africa versus $770 million mobilized in 2024 (SEforALL 2026; IEA <em>Clean Cooking in Africa: Progress Report 2026</em>).</li>
</ul>

<h2 id="method">Method and sources</h2>

<p>The interactive application runs entirely locally with zero external CDN dependencies, bundling D3.js v7, Natural Earth 110m vector polygons, and World Bank World Development Indicators (WDI) 2000–2024 series across 191 economies and 13 regional/income aggregates. Headline global, regional, fuel-mix, health, and capital benchmarks are grounded in <em>Tracking SDG 7: The Energy Progress Report 2026</em> (IEA, IRENA, UNSD, World Bank, WHO; June 2026), Sustainable Energy for All (SEforALL) 2026 policy briefs (July &amp; October 2026), the IEA's <em>Clean Cooking in Africa: Progress Report 2026</em> (July 2026), and the WHO <em>Household Air Pollution and Health Fact Sheet</em> (December 2025).</p>
