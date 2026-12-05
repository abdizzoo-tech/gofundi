# 🛠️ GOFUNDI: THE MASTER CODEX (v3.0)
**The Complete Technical, Strategic, & Operational Blueprint for the GoFundi Ecosystem**

> **Tagline:** "Piga Go, Pata Fundi. Pay Only When It's Perfect."
> **Target Market:** Nairobi, Kenya (Initial Launch: Kilimani, Kileleshwa, Lavington).
> **Owner:** Abdizzo-Tech
> **Core Value Proposition:** Fast, verified, and secure on-demand home and auto services backed by a strict Escrow payment system.

---

## 📖 Table of Contents
1. [Business Strategy & The MVP Plan](#1-business-strategy--the-mvp-plan)
2. [Repository Structure](#2-repository-structure)
3. [Database Architecture (PostgreSQL)](#3-database-architecture-postgresql)
4. [Backend API Code (Node.js/TypeScript)](#4-backend-api-code-nodejstypescript)
5. [Frontend Architecture (React Native)](#5-frontend-architecture-react-native)
6. [Docker & Deployment](#6-docker--deployment)
7. [Go-To-Market & Operational Playbook](#7-go-to-market--operational-playbook)
8. [Legal, Licensing & Compliance](#8-legal-licensing--compliance)
9. [Phase 3: The Enterprise Upgrade](#9-phase-3-the-enterprise-upgrade)
10. [How to Initialize this Repository](#10-how-to-initialize-this-repository)

---

## 1. Business Strategy & The MVP Plan

**The Problem:** Nairobi residents struggle to find reliable, verified artisans (Fundis). The *Jua Kali* (informal) sector lacks trust, price standardization, and payment security. 
**The Solution:** An on-demand platform connecting Clients with KYC-verified Fundis, secured by an Escrow payment system. Clients only release funds when the work is completed to their satisfaction.

### The MVP Strategy (Phase 1)
To launch within 30 days on a budget of **KES 300,000**, we use a "Concierge" model to validate the market before building heavy enterprise infrastructure.
*   **KYC:** Manual verification by the Founder via WhatsApp.
*   **Payments:** Standard M-Pesa Paybill. The Founder manually triggers B2C payouts via the Admin Dashboard.
*   **Tech Stack:** Node.js (TypeScript), PostgreSQL, React Native (Expo), EJS (Admin Dashboard), Africa's Talking (USSD).
*   **Architecture:** The backend uses the **Adapter Pattern** so the "Manual Paybill" can be swapped for a licensed "Bank Escrow API" in Phase 3 with zero frontend code changes.

### The Budget Breakdown (KES 300,000)
*   **Tech Infrastructure:** KES 40,000 (Domain, VPS, SMS credits).
*   **Legal & Admin:** KES 25,000 (Company registration, TOS, KECOBO).
*   **Development:** KES 100,000 (Freelance developer).
*   **GTM (Acquisition):** KES 85,000 (Subsidies for first 40 Fundis, flyers, IG ads).
*   **Operations/Dispute Fund:** KES 50,000 (Founder runway, refund goodwill fund).

---

## 2. Repository Structure

```text
gofundi/
├── backend/                  # Node.js + Express + TypeScript API
│   ├── src/
│   │   ├── adapters/         # Payment Adapters (Manual vs Bank)
│   │   ├── controllers/      # Route logic (jobs, ussd)
│   │   ├── interfaces/       # TypeScript Interfaces
│   │   ├── routes/           # Express API endpoints (Admin)
│   │   ├── server.ts         # Main application entry point
│   │   └── db.ts             # PostgreSQL connection pool
│   ├── views/                # EJS templates for Admin Dashboard
│   ├── package.json
│   ├── tsconfig.json
│   ├── Dockerfile
│   └── .env.example
├── mobile-client/            # React Native (Expo) - Client App
│   ├── src/
│   │   ├── screens/          # Home, Escrow, Tracking
│   │   ├── store/            # Zustand State Management
│   │   └── api/              # Axios configuration
│   └── App.tsx
├── mobile-fundi/             # React Native (Expo) - Fundi App
│   ├── src/
│   │   ├── screens/          # Dashboard, Active Job
│   │   └── store/            # Zustand State Management
│   └── App.tsx
├── database/
│   └── schema.sql            # PostgreSQL Schema, Triggers, Indexes
├── docker-compose.yml        # Local development environment
└── README.md                 # This Master Document
