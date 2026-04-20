# 🎬 FilmFleet — India's Premier Film Production Platform

React.js + Tailwind CSS frontend for a film production vehicle & talent marketplace.

## 🚀 Quick Start

```bash
cd filmfleet
npm install
npm start
```
Opens at http://localhost:3000

## 🗂️ Project Structure

```
src/
├── components/
│   ├── Navbar.js           → Sticky navbar with location selector + search
│   ├── Hero.js             → Auto-sliding hero carousel
│   ├── Cards.js            → VehicleCard, TollywoodCard, ProfessionalCard
│   ├── ProductionFleet.js  → Merged section with search/filter
│   ├── SectionHeader.js    → Reusable section title + "View All" link
│   ├── Breadcrumb.js       → Home > Page breadcrumb
│   ├── BackToTop.js        → Floating scroll-to-top button
│   └── Footer.js
├── context/
│   └── LocationContext.js  → Global location state + auto-detection
├── data/
│   └── mockData.js         → All mock data (vehicles, stars, professionals)
├── pages/
│   ├── HomePage.js
│   ├── VehiclesPage.js
│   ├── TollywoodPage.js
│   └── ProfessionalsPage.js
├── App.js                  → Router + LocationProvider
└── index.css               → Tailwind + Google Fonts
```

## ✅ All Features

- Equal spacing on all pages
- Auto scroll-to-top on navigation
- Back-to-Top floating button (bottom-right)
- Tollywood Next & Professional Directory — same card design as Featured Vehicles
- "View All" navigates to dedicated pages with breadcrumbs
- Browse by Category + Our Production Fleet merged into one section
- Search/filter on Production Fleet section
- Top search bar scrolls to Production Fleet
- Location shown in Navbar (left of search icon)
- Auto-detect user location via Geolocation API
- Location-based filtering across all sections

## 🎨 Design

- Fonts: Playfair Display + DM Sans + Bebas Neue
- Colors: Cinematic dark theme with warm orange (#ea5a22) accents
- Tech: React 18, React Router v6, Tailwind CSS v3, Lucide React
