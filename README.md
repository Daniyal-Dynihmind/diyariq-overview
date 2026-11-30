# DiyarIQ — Intelligent UAE & Global PropTech Platform 🏙️✨

**Own, Rent & Command UAE Real Estate.**

DiyarIQ is a full-stack, security-first, AI-powered property marketplace and operations platform designed for real-estate agencies, property owners, landlords, and tenants across **Dubai, Abu Dhabi, Sharjah, Ajman**, and global markets.

- 🌐 **Live Public Demo:** https://diyariq-web.vercel.app/
- 🐍 **Live Python API:** https://diyariq-api.vercel.app/
- 📖 **Interactive Swagger API Docs:** https://diyariq-api.vercel.app/docs
- 🔒 **Source Code:** Private Commercial Repositories (`diyariq-web` & `diyariq-api`)
- 👤 **Built By:** Daniyal Rasheed · [Portfolio](https://daniyal-portfolio-five.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/daniyal-rasheed-2a99a7a2)

---

## 1. Executive Summary

Real-estate agencies and landlords in the UAE often juggle disconnected tools: listings live on external portals, inquiries arrive across WhatsApp and phone calls, tenant leases and Ejari/Tawtheeq files sit in local folders, post-dated cheques (PDCs) are tracked in spreadsheets, and maintenance requests get lost in chats.

**DiyarIQ** unifies the entire real-estate lifecycle into one liquid-glass platform:
1. A **multi-emirate public rental & sales marketplace** (`Rent`, `Buy`, `Holiday Homes`, `Off-Plan`) with live maps and dual UAE financial calculators.
2. A **role-based operations command center** backed by **Supabase PostgreSQL & Row Level Security (RLS)** for properties, leases, PDC cheques, AI-triaged maintenance, and encrypted private documents.
3. **Diyar Voice & AI Concierge** powered by a secure **Python FastAPI** backend proxy to Google Gemini—allowing hands-free search, comparison, navigation, and bilingual listing copywriting.

---

## 2. Languages & Technology Stack

### Programming & Query Languages
- **JavaScript (ES6+ / JSX):** React 19 + Vite frontend, responsive UI, state architecture, Web Speech API
- **Python 3:** FastAPI REST backend, Pydantic validation, UAE market valuation engine, rate limiting & security headers
- **GLSL (OpenGL Shading Language) & WebGL (Three.js):** Custom real-time single-pass GPU fragment shaders powering three living crystal-glass ambient themes
- **SQL (PostgreSQL / PL/pgSQL):** Relational schema, custom database triggers, auto-incrementing Unique ID sequences, and strict Row Level Security (RLS) policies
- **HTML5 & CSS3 (Tailwind CSS):** Custom liquid-glass design system, responsive grids, hardware-accelerated transitions, and RTL layout architecture

### Human UI Languages Supported (6 Global & Regional Locales)
- 🇬🇧 **English (UK)** (`en-GB` — LTR)
- 🇦🇪 **Arabic (UAE)** (`ar-AE` — Full RTL with Cairo typography & localized `د.إ` currency)
- 🇷🇺 **Russian** (`ru-RU` — LTR)
- 🇨🇳 **Simplified Chinese** (`zh-CN` — LTR)
- 🇰🇷 **Korean** (`ko-KR` — LTR)
- 🇵🇰 **Urdu** (`ur-PK` — Full RTL with localized `درہم` currency)

### Core Libraries & Cloud Infrastructure
- **Frontend:** React, Vite, Tailwind CSS, Framer Motion, Three.js, Leaflet (OpenStreetMap + Esri Satellite), Recharts, Lucide Icons
- **Backend:** FastAPI, Uvicorn, HTTPX, Pydantic, Python-Dotenv
- **Database, Auth & Storage:** Supabase (PostgreSQL, Auth, Public Image Storage, Private Encrypted Document Bucket with 60s Signed URLs)
- **AI Engine:** Google Gemini API (invoked strictly server-side via FastAPI)
- **Deployment:** Vercel (React Frontend + Vercel Python Serverless API)

---

## 3. Page-by-Page Functional & Business Guide

### 1) Executive Landing Hero & Living 3D Themes
- **What it does:** Presents a 2-column executive hero with mode tabs (`All`, `Rent`, `Buy`, `Holiday`, `Off-Plan`), an instant AI/Voice search bar, live UAE market metrics, and an interactive Featured Spotlight card over three switchable WebGL crystal-glass themes (**Golden Sunset**, **Lunar Midnight** with real moon phases, and **Emerald Lounge**).
- **Business Value:** Creates immediate luxury trust aligned with high-end UAE real-estate brands while keeping search accessible in one click.

### 2) UAE Communities & Multi-Emirate Marketplace
- **What it does:** Covers **Dubai, Abu Dhabi, Sharjah, and Ajman** (plus dynamic support for any custom city/community published by owners). Features inline card photo carousels, wishlist favorites, custom frosted-glass dropdown filters (`Area`, `Type`, `Beds`, `Chiller-Free`, `Furnished`, `Sort`), `AED / USD` currency toggle, and direct WhatsApp inquiry buttons.
- **Business Value:** Helps tenants and investors shortlist verified listings rapidly without calling agents for basic details.

### 3) Interactive UAE Map View (Dark, Satellite & Street)
- **What it does:** Switches the marketplace from Grid view to an interactive UAE map with glowing price pins, smooth auto-zoom per Emirate, floating property preview cards, and free `Dark | Satellite | Street` layers.
- **Business Value:** Gives international buyers and relocating tenants instant geographical context around waterfronts, metro stations, and islands.

### 4) Property Detail Modal & Smart Dual UAE Calculators
- **What it does:** Displays multi-photo galleries, **Video Tour Player** (YouTube/Vimeo/MP4), Trakheesi/ADM permit badges, nearby landmarks, comparable market rent benchmarks, viewing scheduler, and **context-aware UAE financial calculators**:
  - **Rentals:** Automatically switches registration fees by Emirate — **Dubai Ejari (AED 220)**, **Abu Dhabi Tawtheeq (AED 100)**, or **Sharjah/Ajman Municipality (4%)** — alongside 1/2/4/6/12 cheque splits, 5%/10% refundable deposits, and 5% + VAT commission.
  - **Buy / Off-Plan:** Automatically switches to a **UAE Mortgage & Investor ROI Calculator** (down payment slider, tenure, DLD/ADM fee, monthly instalment, gross & net rental yield %).
- **Business Value:** Eliminates upfront cost surprises for tenants and gives investors transparent yield calculations on the spot.

### 5) Side-by-Side Market Comparison Engine
- **What it does:** Compares up to 3 selected properties across annual rent, area median benchmark, price per sq.ft, cheque terms, chiller-free status, and highlights the strongest market value.
- **Business Value:** Accelerates decision-making and builds pricing transparency.

### 6) Diyar Voice & AI Command System
- **What it does:** Combines an instant 0ms local command parser (for search, login, logout, map/grid switching, themes, currency, languages, scrolling, and opening properties) with a secure server-side Gemini AI brain for natural questions.
- **Business Value:** Delivers modern hands-free accessibility and instant navigation across desktop and mobile.

### 7) Role-Based Operations Command Center (Dashboard)
- **Category Signup & Auto Unique IDs:** Public users register as **Tenant** (`DQ-TNT-000101`), **Property Owner** (`DQ-OWN-000101`), or **Real Estate Agency** (`DQ-AGN-000101`). Database triggers strictly block public escalation to Admin roles.
- **Analytics Overview:** Live Recharts Area Chart (Cleared vs Upcoming PDC cashflow) and Portfolio Mix Pie Chart.
- **Listing Studio (CRUD + Multi-Media + AI Copywriter):** Publish and edit properties across any UAE or global city, upload up to 6 gallery photos + MP4/YouTube video tours, and generate **bilingual English + Arabic descriptions** in one click via the Python backend.
- **Leases & Auto-PDC Cheque Scheduler:** Register tenant leases with Ejari/Tawtheeq numbers and automatically generate evenly spaced post-dated cheques across 12 months.
- **AI Maintenance Triage:** Automatically categorizes maintenance issues (`HVAC`, `Plumbing`, `Electrical`), assigns priority, and flags safety emergencies (gas leak/fire/flood) with UAE Civil Defence (`997`) guidance.
- **Encrypted Private Document Vault:** Stores sensitive PDFs (Ejari, leases, cheque scans) in a strictly private Supabase bucket accessible only via **60-second expiring signed URLs**.

---

## 4. Security-First Architecture

- **Private Codebases & Zero Frontend Secrets:** All AI keys (`GEMINI_API_KEY`) live strictly inside the private Python FastAPI backend (`diyariq-api`) — never bundled into browser JavaScript.
- **Database-Level Row Level Security (RLS):** Every table (`profiles`, `properties`, `leases`, `cheques`, `maintenance_tickets`, `documents`) enforces `auth.uid()` ownership rules at the PostgreSQL layer to prevent IDOR attacks.
- **Controlled AI Guardrails:** Destructive or administrative voice/text commands are rejected server-side before reaching the AI model.
- **API Hardening:** Strict CORS origin allowlist, Pydantic input validation, IP rate limiting (35 req/min), and HTTP security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`).
- **Private Storage Isolation:** Sensitive documents use per-user folder policies and temporary 60-second signed URLs.

---

## 5. Key Engineering Challenges Solved

1. **PostgreSQL Auth Trigger & Sequence Permissions:** Resolved `Database error saving new user` and `permission denied for sequence` errors by enforcing `SECURITY DEFINER` with explicit `SET search_path = public` and scoped sequence grants for automatic `DQ-OWN` / `DQ-TNT` / `DQ-PRP` ID generation.
2. **Mobile 60 FPS WebGL Optimization:** Heavy multi-pass fragment shaders and `backdrop-filter: blur(28px)` caused frame drops on mobile GPUs, while lowering to `mediump` caused coordinate overflow (`NaN` black screens). Solved by writing a single-pass `highp` sin-free GPU hash shader, adaptive mobile DPR/frame pacing, and responsive mobile blur budgets.
3. **Cross-Device Voice Reliability & Echo Prevention:** Fixed Android Chrome instant mic deactivation and speech echo loops by implementing single-shot mobile recognition with interim transcript capture, audio chime cues, a 2.5s duplicate command filter, and an instant 0ms local parser for direct commands.
4. **Zero-Cost Interactive Map & Full 6-Language Localization:** Replaced API-restricted tiles with zero-key OpenStreetMap Dark CSS styling + Esri Satellite imagery, and built a unified `formatMoney` & `getLocalizedCard` engine translating cards, calculators, and currency symbols across 6 locales (including Arabic & Urdu RTL).

---

## 6. Client Service Packages & Offer

DiyarIQ is a customizable PropTech foundation ready to be tailored to your agency's brand, Emirates coverage, currency, and operational workflows:

### Package 1 — Starter UAE Property Portal
*Ideal for boutique agencies & holiday-home operators.*
- Branded public rental/sales marketplace with smart filters & galleries
- Interactive UAE Map (`Dark / Satellite / Street`) & WhatsApp lead capture
- Move-In Cost (Ejari/Tawtheeq) & Investor ROI Calculators
- English + Arabic (Full RTL) setup & cloud deployment

### Package 2 — Professional Operations Suite
*Ideal for property managers & multi-unit landlords.*
- Everything in Starter
- Full Role-Based Dashboard (`Owner`, `Agency`, `Tenant`) with Unique IDs & RLS security
- Multi-photo & video tour Listing Studio, Lease & Auto-PDC Cheque Scheduler
- Private Document Vault (Signed URLs) & Recharts Financial Analytics

### Package 3 — DiyarIQ Complete AI PropTech Platform
*Ideal for ambitious real-estate brands & PropTech startups.*
- Everything in Professional
- Secure Python FastAPI Backend with hidden AI proxy & market valuation API
- Multilingual Hands-Free Voice & AI Search ("Diyar"), AI Bilingual Copywriter & AI Maintenance Triage
- Custom domain setup (`.com` / `.ae`), staff walkthrough training & post-launch support

> *Note: Demo listings and area rent benchmarks in the public preview are illustrative showcase data. Production hosting, custom domains, and AI API usage are quoted transparently based on actual agency scale.*

---

## 7. Contact & Inquiries

Ready to launch a modern PropTech platform or customize **DiyarIQ** for your real-estate business?

- 🌐 **Portfolio:** https://daniyal-portfolio-five.vercel.app/
- 📧 **Email:** Daniyalrasheed5@gmail.com
- 💬 **WhatsApp:** +92 323 2621608
- 💼 **LinkedIn:** https://www.linkedin.com/in/daniyal-rasheed-2a99a7a2
- 🐙 **GitHub:** https://github.com/Daniyal-Dynihmind
