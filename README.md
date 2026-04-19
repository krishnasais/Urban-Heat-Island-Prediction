# Urban Heat Island (UHI) Predictor

A full-stack web application for predicting and visualizing Urban Heat Island intensity using meteorological data and optional satellite imagery (`.tif` / `.png`).

---

## Prerequisites

Make sure you have the following installed:

- **Node.js** v18 or higher — [Download](https://nodejs.org/)
- **npm** v9 or higher (comes with Node.js)

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <project-folder>
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

The app will be available at **http://localhost:5000**

> The frontend (React + Vite) and backend (Express) both run on the same port.

---

## How to Use

1. Open **http://localhost:5000** in your browser
2. Fill in the meteorological parameters:
   - Target Location
   - Analysis Date
   - Temperature (°C)
   - Humidity (%)
   - Wind Speed (km/h)
3. Optionally upload a satellite image:
   - Supported formats: `.tif`, `.tiff`, `.png`, `.jpg`
   - You can use `.tif` files from the [Indian Cities LST Dataset on Kaggle](https://www.kaggle.com/datasets/animeshchoudhury/lst-indian-cities)
4. Click **Run Inference** to get UHI intensity predictions

---

## Project Structure

```
├── client/          # React frontend (Vite)
│   └── src/
│       ├── pages/   # Dashboard, Analytics, History
│       ├── hooks/   # React Query hooks
│       └── components/
├── server/          # Express backend
│   ├── index.ts     # Server entry point
│   ├── routes.ts    # API routes + file upload
│   └── storage.ts   # In-memory data storage
├── shared/          # Shared types and schemas
│   ├── schema.ts    # Data models (Drizzle/Zod)
│   └── routes.ts    # API route definitions
└── uploads/         # Uploaded satellite images (auto-created)
```

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm start` | Run production build |
| `npm run check` | TypeScript type checking |

---

## Notes

- Data is stored **in-memory** — predictions are cleared when the server restarts. No database setup required.
- Uploaded files are saved to the `uploads/` folder in the project root.
- The model uses a simulated CNN+LSTM inference function. When a satellite image is provided, model confidence increases to 92–100%.
