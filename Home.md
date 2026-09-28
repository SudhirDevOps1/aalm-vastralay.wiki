# 👑 आलम वस्त्रालय (Aalm Vastralay) — Official Wiki & Platform Handbook

Welcome to the official developer and architecture wiki for **Aalm Vastralay** (आलम वस्त्रालय), India's premier hyper-local, multi-vendor ethnic fashion marketplace.

---

## 🌟 1. Project Overview & Vision
Aalm Vastralay connects local Indian textile weavers, artisans, and boutique sellers directly with customers across India. Built with modern web standards, it provides sub-50ms catalog browsing, natural language conversational search, and end-to-end zero-cost serverless deployment.

* **Target Audience:** Indian ethnic fashion buyers (Sarees, Lehengas, Kurtis, Sherwanis).
* **Compliance:** 100% compliant with **BIS IS 19000:2022** (verified buyer reviews, consumer protection).
* **Zero Cost Architecture:** 100% perpetual free-tier operational stack (Neon DB, Vercel Hobby, Cloudflare Workers).

---

## 🏗️ 2. Architectural Blueprint & Tech Stack

| Layer | Technology | Purpose & Free-Tier Durability |
| :--- | :--- | :--- |
| **Frontend Framework** | **Next.js 16 (App Router) + React 19** | Server Components, Streaming SSR, SWC Bundling |
| **Styling & Icons** | **Tailwind CSS v4 + Lucide React** | Ultra-responsive 44px mobile touch targets, zero CLS skeletons |
| **Database & ORM** | **Neon PostgreSQL + Drizzle ORM** | Serverless pooled connection, zero-loss automated migrations |
| **Authentication** | **Better Auth + Signed HMAC Cookies** | 1-Click Google & GitHub OAuth, Magic Links, Scrypt cipher |
| **In-Browser OLAP** | **DuckDB-Wasm** | Sub-50ms analytical reports for sellers without burning Neon compute |
| **Media Delivery** | **Cloudflare Workers + Backblaze B2** | Free tier object storage with WebP optimization & edge caching |
| **Free Transactional Mail** | **Google Apps Script (GAS) Webhook** | Zero-cost Gmail API dispatch for OTPs, order updates, and reset links |

---

## 🚀 3. Quick Start (Local Development)

```bash
# 1. Clone repository
git clone https://github.com/SudhirDevOps1/aalm-vastralay.git
cd aalm-vastralay

# 2. Install dependencies
npm ci

# 3. Setup environment variables
cp .env.example .env.local

# 4. Run automated database synchronization
npm run db:auto-migrate

# 5. Start development server
npm run dev
# Open http://localhost:3000