The Dashboard provides a visual overview of support operations.

---

## Interactive 3D Charts (ApexCharts)

Modules:

- Daily ticket volume (area chart)
- Status distribution (bar)
- Priority (bar)
- Top tags (horizontal bar)

Features:

- hover interaction  
- zoom  
- tooltips  
- smooth animations  

---

## SSR Chart Export (Vega-Lite)

`/api/dashboard/charts/daily`

- Generates SVG server-side  
- Ideal for:
  - Email reports  
  - Slack notifications  
  - Embedding in documents  

---

## Adding New Charts

1. Create a new RPC for the metric  
2. Build Vega-Lite spec for SSR  
3. Add ApexCharts version on the UI  

---