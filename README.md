# 🌱 Packora AI — Smart Packaging Optimizer

AI-powered packaging optimization. Less waste, lower cost, lighter footprint.

## Project Structure

```
PACK-AI/
├── backend/
│   ├── data/
│   │   └── datasets.js        # ISTA, TAPPI, LCA, Supplier, FBA, GHG datasets
│   ├── engine/
│   │   └── optimizer.js       # Core optimization engine (McKee BCT, LCA, FBA)
│   ├── routes/
│   │   ├── optimize.js        # POST /api/optimize
│   │   └── datasets.js        # GET  /api/datasets
│   ├── server.js              # Express server entry point
│   └── package.json
│
├── frontend/
│   ├── css/
│   │   ├── main.css           # Layout, typography, hero, home
│   │   └── components.css     # Cards, buttons, tables, forms
│   ├── js/
│   │   ├── api.js             # Backend API client
│   │   ├── app.js             # Main controller (nav, optimize, render)
│   │   ├── dieline.js         # 2D dieline canvas renderer
│   │   ├── viewer3d.js        # 3D box visualization
│   │   └── report.js          # Eco report + Chart.js carbon chart
│   └── index.html             # Main HTML (all pages, tabs)
│
└── packora.html               # Original single-file version (reference)
```

## Getting Started

### 1. Install dependencies

```bash
cd backend
npm install
```

### 2. Start the server

```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

### 3. Open the app

Go to **http://localhost:3000** in your browser.

---

## API Endpoints

### `POST /api/optimize`
Run packaging optimization.

**Body:**
```json
{
  "L": 120, "W": 80, "H": 60,
  "wt": 250, "frag": 5,
  "qty": 100, "stack": 5,
  "sus": "balanced",
  "cat": "electronics",
  "ista": "2A",
  "dist": "Regional (100–1000km)"
}
```

**Response:** Full optimization result including dimensions, material, strength, cost, and eco analysis.

### `GET /api/datasets`
Returns all embedded datasets (ISTA, TAPPI, LCA, prices, FBA, GHG).

### `GET /api/health`
Server health check.

---

## Data Sources

| Dataset | Source |
|---|---|
| Drop test standards | ISTA Procedure 1A / 2A / 3A |
| BCT test records | TAPPI T801 |
| Life Cycle Assessment | Ecoinvent v3.9 + FEFCO |
| Emission factors | GHG Protocol v5 + IPCC AR6 |
| Dimension benchmarks | Amazon FBA dataset |
| Supplier pricing | India packaging market 2024 |
