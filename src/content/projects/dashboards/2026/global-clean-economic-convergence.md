---
type: dashboard
number: "2026-095"
title: "Global Clean Economic Convergence Dashboard"
subtitle: "Tracking 191 economies tunneling beneath the Environmental Kuznets Curve (2000–2025) & Clean Development Finance WACC Simulator"
description: "Interactive tracker of Clean Economic Convergence across 191 economies (2000–2025), pairing World Bank WDI catch-up and carbon-intensity trajectories with Ember 2026 and IEA 2026 clean-energy benchmarks and a WACC-compression tunneling simulator."
abstract: "Clean Economic Convergence measures whether developing and emerging economies can close the per-capita income gap with high-income countries while tunneling beneath the 20th-century fossil Environmental Kuznets Curve. Combining matched World Bank World Development Indicators across 191 economies and 13 regional aggregates (2000–2025) with full-year 2025 electricity inflection data from Ember and 2026 capital-allocation benchmarks from the IEA, this dashboard classifies countries across eight convergence regimes and scores them on an equal-weighted four-pillar index. Between 2000 and 2025, low- and middle-income GDP per capita (PPP) rose 2.56×—narrowing the high-income ratio from 7.49× to 4.19×—while global carbon intensity fell 30.1%. An interactive Clean Development Finance simulator lets users test how compressing emerging-market clean power WACC from a 14.2% baseline toward 7.2% lowers levelized electricity costs and bends projected emissions trajectories through 2060."
topics: ["economics", "development", "energy-transition", "climate"]
keywords: ["clean economic convergence", "environmental kuznets curve", "carbon intensity", "decoupling", "clean development finance", "WACC", "energy transition", "PPP convergence", "World Bank WDI", "Ember 2026", "IEA 2026"]
regions: ["Global", "East Asia & Pacific", "South Asia", "Sub-Saharan Africa", "Latin America & Caribbean", "Middle East & North Africa", "Europe & Central Asia", "North America"]
authors:
  - name: "Hunter Hughes"
    role: "Founder, H Heuristics"
date: 2026-12-09
embed: "/dashboards/global-clean-economic-convergence/app/"
status: published
---

<p>This interactive dashboard operationalizes H Heuristics' <strong>Clean Economic Convergence</strong> framework across <strong>191 economies</strong> and <strong>13 regional and income aggregates</strong> from 2000 to 2025. Across four linked analytical views—an interactive Environmental Kuznets Curve (EKC) Tunneling Explorer, a sortable 191-economy Index Leaderboard and Country Dossier, 25-year Regional Catch-Up Curves paired with 2025–2026 global clean-energy benchmarks, and a Clean Development Finance WACC Simulator—users can inspect which emerging economies are achieving rapid real catch-up while decoupling carbon intensity, and where energy access or financing costs remain binding constraints.</p>

<h2 id="findings">Key empirical patterns (2000–2025)</h2>

<ul>
  <li><strong>Real convergence with falling carbon intensity:</strong> Low- and middle-income (LMY) GDP per capita (constant 2021 PPP) expanded <strong>2.56×</strong> from $5,517 in 2000 to $14,102 in 2025, narrowing the high-income-to-LMY ratio from <strong>7.49× to 4.19×</strong> while LMY carbon intensity fell <strong>22.8%</strong> (346.2 to 267.4 kg CO₂ per $1,000 PPP GDP) and global carbon intensity fell <strong>30.1%</strong> (313.7 to 219.2 kg/$1k).</li>
  <li><strong>Regime divergence across 191 economies:</strong> Twenty emerging economies qualify as <em>Tunneling Leaders</em> (growing faster than the 1.50% high-income 10-year CAGR while cutting carbon intensity by at least 10% and operating at or below 240 kg CO₂/$1k, including India, Bangladesh, Albania, Georgia, Cabo Verde, and Kenya), 12 are <em>Clean Decouplers</em> (including China at 5.4% 10-year CAGR and −31.2% carbon intensity), 18 remain in <em>Carbon-Intensive Catch-Up</em>, and 35 are <em>Access-Constrained</em> (&lt;70% electricity access, concentrated in Sub-Saharan Africa).</li>
  <li><strong>2025–2026 clean-power inflection vs. financing gap:</strong> Full-year 2025 data from Ember show renewables reaching <strong>33.8%</strong> of global electricity generation—overtaking coal for the first time—while solar and wind growth (+841 TWh) met <strong>99%</strong> of global power demand growth. Yet IEA 2026 capital-allocation benchmarks ($3.4T total energy investment) show Africa ($110B) and Southeast Asia ($105B) capturing only a small fraction of global energy capital, underscoring the leverage of compressing EMDE project WACC from ~14.2% toward ~7.2%.</li>
</ul>

<h2 id="method">Method and sources</h2>

<p>Country and regional series (2000–2025) are derived from the <strong>World Bank World Development Indicators (WDI)</strong> API (updated November 2026), using GDP per capita PPP (constant 2021 international $), territorial CO₂ emissions per capita, electricity access, clean cooking access, renewable energy share, PM2.5 exposure, and population. Carbon intensity is computed on matched GDP–CO₂ years as kilograms of CO₂ per $1,000 of PPP GDP; 10-year growth rates and intensity decoupling deltas compare the latest available observation against the observation 10 years prior.</p>

<p>Global 2025 electricity benchmarks are sourced from <a href="https://ember-energy.org/latest-insights/global-electricity-review-2026/" target="_blank" rel="noopener">Ember's Global Electricity Review 2026</a>, and 2026 regional energy investment totals are sourced from the <a href="https://www.iea.org/reports/world-energy-investment-2026/executive-summary" target="_blank" rel="noopener">IEA World Energy Investment 2026</a> executive summary. The <strong>Clean Economic Convergence Index (0–100)</strong> is an illustrative equal-weighted H Heuristics composite across four normalized empirical pillars (catch-up momentum, carbon-intensity efficiency, 10-year decoupling, and clean access/renewables). The <strong>WACC &amp; Clean Development Finance Simulator</strong> is a stylized mechanical CapEx-amortization and carbon-intensity scenario tool intended for policy exploration rather than econometric forecasting.</p>
