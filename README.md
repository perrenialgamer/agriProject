# 🌾 AgriConnect — An eFarmer Platform

AgriConnect is a **full-stack (MERN) e-farmer assistance web platform** that gives farmers a single, low-bandwidth dashboard for real-time agricultural data — weather, live crop market prices, and expert-backed farming practices — to support faster, data-driven decisions.

🔗 **Live demo:** [agri-connect-by-nikhil.netlify.app](https://agri-connect-by-nikhil.netlify.app/)
<p align="center">
  <img width="800" alt="AgriConnect landing page" src="https://github.com/user-attachments/assets/b3a1ad3a-4204-41f7-b354-f78dade5f90b" />
</p>


---

## 🚀 Features

- 🌦 **Weather Forecasts** — Location-based weather to help farmers plan irrigation, sowing, and harvesting.
- 📈 **Live Crop Market Prices** — Vendors log in and update the rate at which they will buy a given crop; farmers see updated rates on their dashboard.
- 👨‍🌾 **Expert-Backed Farming Practices** — Curated best practices for improved productivity.
- 📊 **Unified Dashboard** — 10+ key agricultural data points in one interface.
- 🌐 **Low-Bandwidth Friendly** — Designed for usability on rural, low-internet connections.

---

## 🛠️ Tech Stack

| Layer    | Technology          |
| -------- | ------------------- |
| Frontend | ReactJS, Bootstrap  |
| Backend  | Node.js, Express.js |
| Database | MongoDB (Mongoose)  |

---

## 🏗️ Architecture

```
┌──────────────┐      REST (JSON)      ┌──────────────┐      ┌──────────────┐
│   React SPA  │  ───────────────────► │  Express API │ ───► │   MongoDB    │
│  (dashboard) │  ◄─────────────────── │   (Node.js)  │ ◄─── │  (Mongoose)  │
└──────────────┘                       └──────┬───────┘      └──────────────┘
                                              │
                                              ▼
                                     ┌──────────────────┐
                                     │   Weather API    │
                                     │   (3rd party)    │
                                     └──────────────────┘
```

- The React client never calls third-party APIs or the database directly — all traffic goes through the Express backend, which keeps API keys server-side.
- Two user roles: **farmer** (read-only dashboard) and **vendor** (can update crop buy-rates), with role checks enforced server-side.

---

## 🔌 API Endpoints

| Method | Endpoint              | Description                  | Access      |
| ------ | --------------------- | ---------------------------- | ----------- |
| POST   | `/api/auth/register`  | Register a farmer or vendor  | Public      |
| POST   | `/api/auth/login`     | Log in                       | Public      |
| GET    | `/api/weather?loc=`   | Weather for a location       | Farmer      |
| GET    | `/api/prices`         | Current crop market prices   | Farmer      |
| PUT    | `/api/prices/:crop`   | Update a crop's buy-rate     | Vendor only |
| GET    | `/api/practices`      | Curated farming practices    | Farmer      |

> Authorization is enforced **server-side** via middleware that checks the user's role — hiding a control in the UI is not relied on for security.

---

## ⚙️ Performance Notes

- Designed RESTful APIs and Mongoose schemas; indexed frequently queried fields (e.g. crop name, location) to avoid full collection scans.
- Reduced average data-fetch time by ~35% by adding indexes and restructuring queries.
- Validated against a seeded dataset of 1k+ records; pagination and caching are planned for larger scale (see Roadmap).

---

## 📦 Getting Started

### Prerequisites
- Node.js (v18+) and npm
- A MongoDB instance (local or MongoDB Atlas)
- A weather API key

### 1. Clone the repository
```bash
git clone https://github.com/perrenialgamer/AgriConnect.git
cd AgriConnect
```

### 2. Configure environment variables
Create a `.env` file in the backend root and add:
```env
MONGODB_URI=your_mongodb_connection_string
PORT=8000
WEATHER_API_KEY=your_weather_api_key
JWT_SECRET=your_secret
```

### 3. Install dependencies and run

**Backend:**
```bash
cd backend
npm install
npm start
```

**Frontend:**
```bash
cd faar
npm install
npm run dev
```

The app will be available at [http://localhost:8000](http://localhost:8000).

---

## 📁 Project Structure

```
AgriConnect/
├── backend/        # Express API, routes, models, controllers
├── faar/           # React frontend
└── README.md
```

---

## 🗺️ Roadmap

- [ ] Migrate crop-price updates from polling to WebSockets (Socket.IO) for instant push
- [ ] Add a Redis (or in-memory) cache for weather/price data and benchmark the improvement
- [ ] Add automated tests (Jest) for API routes and core logic
- [ ] Add a GitHub Actions CI workflow (lint + test on every push)
- [ ] Add request rate limiting and input validation
- [ ] Paginate list endpoints to scale beyond a demo dataset

---

## 🎯 Project Objectives

- Enable data-driven farming decisions
- Reduce the information gap in rural agriculture
- Improve accessibility to modern agricultural insights
- Support sustainable farming and community growth
