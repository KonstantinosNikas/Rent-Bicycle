# Rent Bicycle

A **React** single‑page app scaffold (Create React App) for a bike‑rental website. Use it as a base to showcase bikes, pricing plans, branches, and a booking/contact flow.

---

## ✨ Features (starter goals)

* Landing page with hero/CTA for booking
* Bikes catalog (filters by type, size, price)
* Pricing table (hourly/daily/weekly)
* Simple booking/contact form (client‑side validation)
* Responsive layout (mobile‑first)

*(If your current code is still a skeleton, treat these as roadmap items.)*

---

## 🗂️ Project structure

```
Rent-Bicycle/
├─ public/                 # Static assets, index.html
├─ src/                    # React source code
│  ├─ components/          # Reusable UI pieces
│  ├─ pages/               # Top-level pages/views
│  ├─ hooks/               # Custom hooks (optional)
│  ├─ assets/              # Images, icons, fonts
│  └─ styles/              # Global/utility CSS
├─ package.json            # Scripts & dependencies
└─ README.md               # You are here
```

---

## 🚀 Getting started

### Prerequisites

* **Node.js 18+** (recommended) and **npm**
* Optional: **nvm** for managing Node versions

### Install & run

```bash
# clone
git clone https://github.com/KonstantinosNikas/Rent-Bicycle.git
cd Rent-Bicycle

# install dependencies
npm install

# start dev server
npm start
# → http://localhost:3000
```

### Build for production

```bash
npm run build
# outputs optimized static files to ./build
```

### Test (if tests are added later)

```bash
npm test
```

---

## 🔧 Environment variables (optional)

Create a `.env` file for client‑side config. Only variables prefixed with `REACT_APP_` are exposed.

```
REACT_APP_API_BASE=https://api.example.com
REACT_APP_MAPS_KEY=xxxxxxxx
```

Restart the dev server after changing `.env`.

---

## 🧭 Suggested pages/components

* **Home** (hero, features, CTA)
* **Bikes** (grid/list with filters)
* **Pricing** (cards/table, promos)
* **Booking** (dates, pickup location, bike selection)
* **Contact/About** (store info, map)

Consider **React Router** for page navigation and a simple **context** or **zustand** store for cart/booking state.

---

## 🧪 Manual QA checklist

* [ ] Mobile layouts (≤ 375px) look good
* [ ] Forms validate and show errors clearly
* [ ] No console warnings/errors
* [ ] Lighthouse Performance/Accessibility ≥ 90
* [ ] Images optimized with proper dimensions

---

## 🌐 Deploy

### GitHub Pages

1. Add homepage in `package.json` (replace `<user>`):

   ```json
   { "homepage": "https://<user>.github.io/Rent-Bicycle" }
   ```
2. Install and configure gh‑pages:

   ```bash
   npm i -D gh-pages
   ```

   Add scripts to `package.json`:

   ```json
   {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d build"
   }
   ```
3. Deploy:

   ```bash
   npm run deploy
   ```

### Netlify / Vercel

* **Build command:** `npm run build`
* **Publish directory:** `build`

---

## 🛣️ Roadmap ideas

* Real booking flow with availability logic
* Map with branches (Leaflet/Mapbox)
* Multi‑language (EN/EL)
* Theme switch (light/dark)
* Basic e2e tests (Playwright/Cypress)

---

## 🤝 Contributing

1. `git checkout -b feature/your-feature`
2. `npm run lint && npm test` (if configured)
3. PR with a concise description and screenshots

---

## 📜 License

No license file yet. If you plan open‑source usage, add **MIT** (`LICENSE`).

---

## 📸 Screenshots

Add screenshots under `docs/images/` and embed them here once available.
