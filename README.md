<div align="center">

# GalaxyGeeks — Mars Waste Recycling Simulator

### NASA Space Apps Challenge 2024

An interactive web simulation for planning the reuse and recycling of waste materials aboard a Mars habitat — featuring a drag-and-place grid planner, an AI-style material suggestion engine, real-time waste metrics, and a 3D galaxy landing experience.

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Three.js](https://img.shields.io/badge/Three.js-r180-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org)
[![GSAP](https://img.shields.io/badge/GSAP-3.13-88CE02?style=flat-square&logo=greensock&logoColor=white)](https://gsap.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

</div>

---

## The Challenge

On a Mars mission, every kilogram of material launched from Earth costs thousands of dollars to transport. Once on Mars, waste cannot be discarded — there is no waste management infrastructure. The challenge was to design a system that helps astronauts:

- Develop a sustainable process to manage, reuse, and recycle mission waste
- Maximise resource recovery while minimising water and energy consumption
- Avoid harmful byproducts (toxic emissions, microplastics)
- Support long-term human presence through in-situ resource utilisation

---

## What We Built

GalaxyGeeks is a browser-based simulation that lets astronauts (or mission planners) log waste materials from their habitat, receive contextual reuse suggestions for each material type, and spatially plan where repurposed items will be placed inside the habitat — all tracked against live waste reduction metrics.

---

## Features

### 🪐 Mars Landing Experience
Animated space landing page with GSAP-powered twinkling stars, a looping comet sweep, scroll-driven planet blur and fade, and a 3D galaxy scene rendered with Three.js / OGL. Introduces three mission scenarios: Residence Renovations, Cosmic Celebrations, and Daring Discoveries.

### 📦 Material Inventory
Log waste materials by category with mass (kg) and quantity. Supported categories:

`Structural` · `Foam` · `Film` · `Textile` · `Fastener` · `Electrical` · `Chemical` · `Composite` · `Polymer` · `Other`

Pre-seeded with realistic mission materials including aluminium cube struts, Zotek F30 foam, Kevlar fabric rolls, carbon fibre panels, polycarbonate sheets, copper wiring spools, lithium battery packs, silicone sealant, and more.

### 💡 Reuse Suggestion Engine
Select any material from the inventory and receive category-matched reuse suggestions with rationale, effort level (low / med / high), and benefit type (thermal / structural / storage / safety / acoustic / electrical). Examples:

| Material | Suggestion | Benefit |
|---|---|---|
| Aluminium struts | Load-Bearing Shelf | Structural |
| Zotek F30 foam | Wall Insulation | Thermal |
| Polycarbonate film | Moisture Barrier | Safety |
| Kevlar fabric | Thermal Blanket | Thermal |
| Lithium pack | Battery Backup | Safety |
| Waste polymer | Regolith Reinforcement | Structural |
| Loose material | 3D Print Feedstock | Structural |

### 🗺️ Grid-Based Habitat Planner
Drag accepted suggestions onto a spatial grid representing the Mars habitat floor plan. Each item has a configurable footprint (w × h grid cells) and can be rotated in 90° increments. Full collision detection prevents overlapping placements.

### 📊 Live Waste Metrics
Real-time dashboard tracking:
- **Total waste mass** (kg) across all active materials
- **Reused mass** (kg) of items placed in the habitat planner
- **Reuse percentage** — (reused / total) × 100
- **Mass breakdown by category** — showing where the heaviest waste streams are

### 🔍 Search & Filter
Search materials by name, filter by category, and toggle between grid and list views in the inventory panel.

### 💾 Export
Download the current habitat layout plan as a data file for reporting or mission documentation.

---

## Tech Stack

| Category | Technology |
|---|---|
| **Framework** | Next.js 15 (App Router, Turbopack) |
| **Language** | TypeScript 5 |
| **UI Library** | React 19 |
| **3D / WebGL** | Three.js r180, OGL 1.0.11 |
| **Animations** | GSAP 3.13 + ScrollTrigger, Framer Motion 12 |
| **Styling** | Tailwind CSS v4 |
| **State** | Zustand 5 |
| **Icons** | Lucide React |
| **Font** | Outfit (locally hosted, full weight range) |

---

## Project Structure

```
GalaxyGeeks/
├── app/
│   ├── page.tsx                  # Entry point → MagicUILanding
│   ├── layout.tsx                # Root layout (Outfit font, metadata)
│   ├── globals.css
│   ├── components/
│   │   ├── landing.tsx           # Animated Mars hero (stars, comet, planet)
│   │   ├── Content.tsx           # Full landing (scenarios, waste types, goals)
│   │   ├── Galaxy.tsx            # 3D galaxy scene (Three.js / OGL)
│   │   ├── Tiltedcard.tsx        # Tilt-on-hover scenario cards
│   │   └── Filpcard.tsx          # Flip card component
│   └── Dashboard/
│       └── page.tsx              # Core simulation (inventory · suggestions · planner)
├── lib/
│   └── utils.ts                  # cn() utility (clsx + tailwind-merge)
├── public/
│   └── assets/                   # Images (Revolution.png, Celebration.png, Innovation.png)
├── next.config.ts
├── tailwind.config.ts
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+

### Installation

```bash
git clone https://github.com/Adhi1755/GalaxyGeeks.git
cd GalaxyGeeks

npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

### Scripts

```bash
npm run dev      # Start development server (Turbopack)
npm run build    # Production build
npm run start    # Serve production build
```

---

## Team

**GalaxyGeeks** — NASA Space Apps Challenge 2024

**Adithya**  
B.Tech CSE (Data Science) — Dayananda Sagar University, Bangalore  
[GitHub](https://github.com/Adhi1755) · [LinkedIn](https://linkedin.com/in/adithyanagamuneendran)
