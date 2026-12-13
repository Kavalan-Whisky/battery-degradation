# 鋰電池老化模型 (battery-degradation)

Single-file zh-Hant educational simulation of Li-ion battery aging:
calendar aging (k·Arrhenius(T)·(SOC/50)^p·√t) + cycle aging
(k per 1000 EFC · Arrhenius · (DoD/0.8)^q · C-rate^r), NMC/LFP presets,
capacity fade over years, and 80% SOH end-of-life projection (bisection).

Parameters are illustrative literature-magnitude values, not measured cell
data; linear superposition, no knee-point model. Not for design, purchase,
warranty, or safety decisions. No external dependencies; open `index.html`.
Test hook: `window.__app`.
