# 🏥 Medicine Tracker Hub (Medicoz)

A full-stack, hyper-localized medical logistics platform designed to intelligently bridge the gap between people with surplus medicine, patients in urgent need, and verified NGOs. 

## ✨ Key Features

1. **Interactive Real-Time Map Navigation**
   - Built on `Leaflet`, the platform features a massive real-time map displaying geolocated pins.
   - **Green Pins** = Available Donations across the city.
   - **Red Pins** = Urgent Patient Requests.
   - Intelligent distance calculation filters map results automatically within a 10km radius of the user's location.

2. **Unified Direct Fulfillment & Chat Architecture**
   - *No convoluted dual-communication systems.* When a donor views a user's Request Pin, clicking **"Commit to Fulfill"** automatically generates a tracked `Donation` locked behind the scenes.
   - It seamlessly teleports both parties into a secure, private Chat Room to orchestrate the medicine handover securely.

3. **Mandatory Government ID Verification**
   - The platform intercepts unauthorized trading. Users and NGOs *must* visibly upload a Government ID / Registration Document in their dashboard to unlock "Donate" or "Request" features safely.
   - The internal Master Admin checks these Base64 physical copies to actively promote trusted exchanges.

4. **Master Admin Moderation Portal**
   - Built with a **Just-In-Time Backend Seeder**. Navigating via invisible override credentials (`admin@gmail.com`) securely skips traditional registration queues, booting the Admin into a powerful master grid.
   - Enables reviewing uploaded Govt IDs, toggling verification statuses on external users, and banning invalid profiles.

5. **Internationalization (i18n)**
   - Fully globally localized. Native toggle enables seamless contextual pivoting between **English** and **Hindi** to maximize regional accessibility for everyday citizens.

---

## 🛠️ Technological Stack

This project is structured as a modern monorepo workspaces architecture leveraging pnpm.

*   **Frontend (/artifacts/Medicoz):** React (Vite), Tailwind CSS (w/ ShadCN components), Wouter (Routing), React Query (Data Fetching), Leaflet (Maps), i18next (Localization).
*   **Backend (/artifacts/api-server):** Node.js, Express, strict Zod Validation middleware, robust JWT Authentication.
*   **Database (/lib/db):** PostgreSQL managed natively via Drizzle ORM.
*   **API Codegen (/lib/api-spec):** Orval configuration generating perfectly mapped React React-Query Hooks based exclusively on our `openapi.yaml`.

---

## 🚀 Getting Started

Make sure you have Node (v22+) and `pnpm` installed.

### Setup

1. **Install workspace dependencies:**
```bash
pnpm install
```

2. **Database Initialization:**
Start your local PostgreSQL instance and configure `.env` (or whatever DB URL you're using locally). Push the Drizzle schema directly:
```bash
pnpm --filter @workspace/db run push
```
*(Optional: Run `pnpm --filter @workspace/scripts run seed` to aggressively populate demo data)*

3. **API Synchronization:**
If you make changes to the YAML spec, auto-generate your TS models and React hooks!
```bash
pnpm --filter @workspace/api-spec codegen
```

### Running the Environment

Start both development servers concurrently:
```bash
# Terminal 1: Spin up the API Backend
cd artifacts/api-server
pnpm run dev

# Terminal 2: Initialize the Frontend Engine
cd artifacts/Medicoz
pnpm run dev
```

---

## 🛡️ Administrative Access
Attempting to log in with `admin@gmail.com` using the password `admin123` will systematically trigger the local JIT-seeder to manufacture a high-privilege account and authorize you into the hidden **Admin Panel** overlay for local evaluation.
