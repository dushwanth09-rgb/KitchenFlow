# 🍳 KitchenFlow – Smart Restaurant Operating System & Real-Time KDS

<div align="center">

![KitchenFlow Banner](https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&q=80&w=1200)

**Run Your Kitchen Smarter. Serve Faster.**  
A modern, production-grade restaurant operating system, real-time Kitchen Display System (KDS), and drag-and-drop Kanban order manager designed with a warm, premium **Yellow + White + Orange** SaaS aesthetic.

[![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Zustand](https://img.shields.io/badge/Zustand-5.x-orange)](https://github.com/pmndrs/zustand)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

[Explore Features](#-key-features) • [Quick Start](#-quick-start) • [Tech Stack](#-tech-stack) • [Standalone Edition](#-standalone-zero-dependency-edition) • [AI Integration](#-ai-powered-insights)

</div>

---

## 🌟 Overview

**KitchenFlow** is an end-to-end culinary operations platform that bridges front-of-house ordering with back-of-house preparation. Engineered for high-volume commercial kitchens, quick-service eateries, bistros, and cloud kitchens, KitchenFlow eliminates paper ticket chaos, reduces prep delays, and provides live kitchen velocity metrics.

### 🎨 Design System
KitchenFlow features a fresh, modern SaaS UI built around an intentional color palette:
- **Primary Yellow**: `#FFC928` & **Soft Cream**: `#FFFDF5` / `#FFF4CC` (~20% accent & soft backgrounds)
- **Vibrant Orange**: `#FF8C00` & **Deep Orange**: `#F4510B` (~10% call-to-actions, badges & high-priority triggers)
- **Clean White**: `#FFFFFF` (~70% card surfaces, floating navigation, and sidebars)
- **Typography & Dark Text**: `#252525` on Plus Jakarta Sans

---

## 🚀 Key Features

### 1. 🏠 Modern Floating Landing Page
- **Floating Glassmorphic Navbar**: Brand identity, smooth anchor navigation (`Home`, `Features`, `Solutions`, `About`), Sign-In, and instant **Demo Dashboard** access.
- **Two-Column Hero Section**: High-impact copy with dual CTA buttons (`Explore Dashboard` & `Get Started`) and an interactive live dashboard preview card showing simulated tickets and active KPIs.
- **Six Premium Feature Showcases**: Dedicated highlights for Smart Order Management, Real-Time KDS, Drag-and-Drop Kanban, Inventory Control, Sales Analytics, and AI Insights.
- **3-Step "How It Works" Flow**: Clear visual steps from order reception to kitchen preparation and completed delivery.
- **Interactive Dashboard Preview**: 7 live performance metric cards (Total Orders, Pending, Preparing, Completed, Revenue Analytics, Recent Orders, SLA Health).
- **Soft Yellow Call-To-Action (CTA)** & **Modern White Footer**: Complete with contact info, platform links, and social icons.

### 2. 📋 Interactive Drag-and-Drop Kanban Board
- Powered by `@dnd-kit/core` and `@dnd-kit/sortable`.
- Effortlessly drag tickets across lifecycle stages: `New` ➔ `Preparing` ➔ `Ready` ➔ `Completed`.
- Live elapsed timers with dynamic overdue SLA badges (`overdue` triggers when ticket exceeds configured SLA threshold).

### 3. 🍳 Real-Time Kitchen Display System (KDS)
- High-contrast, touch-optimized fullscreen view designed for kitchen line tablets and wall-mounted screens.
- Station-specific filtering (`Grill`, `Fry`, `Salad`, `Bar`, `Dessert`, `Pass`).
- One-tap status advancement and individual item preparation strike-through.

### 4. 🛒 POS & Manual Order Creator
- Visual menu browser with instant category filtering and search.
- Add items with quantities, custom kitchen notes (e.g. "extra spicy", "no peanuts"), and seat/table assignment.
- Coupon code engine (e.g. `WELCOME10`, `FLAT50`), automated tax calculation, and tips.

### 5. 📦 Live Inventory & Instant "86" Control
- Real-time stock decrement when orders are placed.
- Low-stock threshold triggers with automated alert notifications.
- Instant "86 Item" toggle to take items off the menu in real time without refreshing.

### 6. 🤖 AI-Powered Kitchen Insights (Google Gemini)
- Server-side integration with **Google Gemini AI** (`@google/genai`).
- Generates predictive staffing recommendations, peak-hour rush forecasts, and prep-time optimization based on actual order volume.
- Includes automated graceful offline/rule-based fallbacks so the app never fails if an API key is missing.

### 7. 🔔 Live Order Simulator & Audio Chimes
- Background event engine that automatically generates realistic simulated customer orders at configurable intervals (default: 45s).
- Audio chime notifications built with the **Web Audio API** (zero external MP3 dependencies).

### 8. 📄 Receipt & Invoice Generation
- Instant PDF bill download powered by `jspdf` and `jspdf-autotable`.
- Clean 80mm thermal receipt printsheet for kitchen and customer printers.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend Framework** | [React 19](https://react.dev/) + [TypeScript 5.8](https://www.typescriptlang.org/) |
| **Build Tooling** | [Vite 8](https://vitejs.dev/) |
| **Styling & Design** | [Tailwind CSS v4](https://tailwindcss.com/) + CSS Variables |
| **State Management** | [Zustand 5](https://github.com/pmndrs/zustand) with `localStorage` persistence |
| **Drag & Drop** | `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities` |
| **Charts & Metrics** | [Recharts 3](https://recharts.org/) |
| **Icons & Typography** | [Lucide React](https://lucide.dev/), Plus Jakarta Sans |
| **PDF Generation** | `jspdf`, `jspdf-autotable` |
| **AI Integration** | [Google GenAI SDK](https://github.com/google/generative-ai-js) (`@google/genai`) |
| **Server Runtime** | [Express 4](https://expressjs.com/) + [TSX](https://github.com/privatenumber/tsx) |

---

## 📂 Project Structure

```text
kitchenflow/
├── public/                       # Static public assets & PWA manifest
├── src/
│   ├── components/               # Reusable UI primitives
│   │   ├── ui/                   # Buttons, badges, modals, dialogs
│   │   ├── Header.tsx            # Floating and dashboard headers
│   │   ├── Sidebar.tsx           # Dashboard navigation sidebar
│   │   ├── OrderCard.tsx         # Ticket item card with SLA timer
│   │   └── PrintReceipt.tsx      # Thermal receipt layout
│   ├── layouts/
│   │   └── AppLayout.tsx         # Dashboard shell & navigation wrapper
│   ├── pages/
│   │   ├── Landing.tsx           # Redesigned Yellow+White+Orange Landing Page
│   │   ├── Dashboard.tsx         # Operational overview, KPIs & AI suggestions
│   │   ├── OrdersKanban.tsx      # Drag-and-drop order pipeline
│   │   ├── OrdersList.tsx        # Searchable order table with filters
│   │   ├── KDS.tsx               # High-contrast Kitchen Display System
│   │   ├── CreateOrder.tsx       # POS register & manual order creation
│   │   ├── MenuManagement.tsx    # Menu items & instant 86 controls
│   │   ├── Inventory.tsx         # Stock tracking & threshold warnings
│   │   ├── Analytics.tsx         # Revenue trends & kitchen velocity charts
│   │   ├── Customers.tsx         # Customer directory & order histories
│   │   ├── Staff.tsx             # Staff roster, shift & role management
│   │   └── Settings.tsx          # System parameters, simulation & SLA thresholds
│   ├── store/                    # Zustand stores (orders, menu, inventory, auth)
│   ├── types/                    # TypeScript interfaces & domain models
│   ├── index.css                 # Tailwind CSS v4 design tokens & root variables
│   ├── main.tsx                  # React DOM root entry
│   └── vite-env.d.ts             # Vite client type definitions
├── server.ts                     # Express API server with Gemini AI endpoints
├── KitchenFlow_Standalone.html   # Zero-dependency, single-file distribution
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## ⚡ Quick Start

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher (or pnpm / yarn)

### 1. Clone the repository
```bash
git clone https://github.com/your-username/kitchenflow.git
cd kitchenflow
```

### 2. Install dependencies
```bash
npm install --legacy-peer-deps
```

### 3. Configure environment variables (optional)
Create a `.env` file in the project root:
```env
# Optional: Enable live Google Gemini AI predictions
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
```
*(Note: If no Gemini API key is provided, KitchenFlow automatically switches to its built-in heuristic intelligence engine with zero runtime errors).*

### 4. Start development server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 5. Type-check & lint
```bash
npm run lint
```

### 6. Build for production
```bash
npm run build
```
The optimized production bundle will be output to the `dist/` folder.

---

## 📦 Standalone Zero-Dependency Edition

KitchenFlow includes a companion single-file distribution: **`KitchenFlow_Standalone.html`**.

- **Zero dependencies**: Does not require Node.js, npm, or build scripts.
- **Fully portable**: Double-click the file to open in **Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari**.
- **Complete Feature Parity**: Contains the full landing page, POS order creation, interactive Kanban board, KDS terminal, stock manager, receipt generator, and audio chimes powered by native Web APIs and local storage.

```bash
# To test or run directly:
open KitchenFlow_Standalone.html       # macOS
start KitchenFlow_Standalone.html      # Windows
xdg-open KitchenFlow_Standalone.html   # Linux
```

---

## 🧠 AI-Powered Insights

KitchenFlow connects to **Google Gemini** to offer executive kitchen analytics:
1. **Demand Surge Forecasting**: Evaluates table turnover and pending orders to predict upcoming rushes.
2. **Dynamic Station Allocation**: Suggests shifting staff from Salad to Grill stations based on ticket velocity.
3. **Inventory Depletion Warnings**: Detects high-velocity items and alerts expeditors before ingredients run out.

All API routes (`/api/gemini/insights`, `/api/gemini/prep-time`) include safety fallbacks that calculate accurate heuristics from local state when running offline.

---

## 📜 Available NPM Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Express server with live Vite HMR on port 3000 |
| `npm run build` | Compiles TypeScript and creates optimized Vite production bundle |
| `npm run lint` | Runs `tsc --noEmit` to validate all TypeScript types |
| `npm run preview` | Previews the production build locally |
| `npm run clean` | Deletes `dist/` and temporary build artifacts |

---

## 🤝 Contributing

Contributions, issues, and feature suggestions are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">
  <sub>Built with ❤️ for chefs, restaurant owners, and hospitality teams worldwide.</sub>
</div>
