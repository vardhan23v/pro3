<div align="center">

# 🛡️ PaySecure Disaster Recovery Platform

**Multi-region disaster recovery platform for payment processing systems.**  
Designed for **RPO < 1 minute** and **RTO < 5 minutes** with active-passive topology across India-centric regions (Mumbai, Hyderabad, Pune).

[![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-4.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![React Router](https://img.shields.io/badge/React_Router-6.x-CA4245?style=for-the-badge&logo=react-router&logoColor=white)](https://reactrouter.com/)
[![Deployment](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)

</div>

<hr />

## 🚀 Live Demos

| Application | Description | URL |
| :--- | :--- | :--- |
| **PaySecure Portal** | Primary Payment Portal | [paysecure-portal.vercel.app](https://paysecure-portal.vercel.app) |
| **PaySecure DR Portal** | Disaster Recovery Dashboard & Runbooks | [paysecure-dr-portal.vercel.app](https://paysecure-dr-portal.vercel.app) |

## ✨ Key Features

- **Multi-region DR dashboard** with real-time active-passive failover monitoring.
- **Runbook viewer** with searchable, markdown-rendered operational procedures.
- **FMEA (Failure Mode & Effects Analysis)** matrix for risk assessment.
- **Compliance tracking** directly mapped to control evidence and standards.
- **System health indicators** detailing precise region-level statuses.
- **Chaos engineering protocols** designed explicitly for payment processing resilience.

## 🗂️ Project Structure

The repository is logically divided into primary application, disaster recovery tooling, and extensive documentation:

```text
paysecure-dr/
├── paysecure-portal/       # Primary React + Vite + Tailwind portal
├── paysecure-dr-portal/    # DR portal with runbook viewer
├── paysecure-dr/           # DR infrastructure & automation
├── docs/                   # Architecture, runbooks, ADRs, compliance
│   ├── architecture/       # Kafka MSK replication, multi-region topology
│   ├── runbooks/           # Operational runbooks (secrets rotation, failover, etc.)
│   ├── adr/                # Architecture Decision Records
│   ├── compliance/         # Compliance & FMEA documentation
│   └── rpo-rto/            # RPO/RTO analysis
└── .oxcode-memory/         # OxCode project memory
```

## 🛠️ Technology Stack

This project leverages modern frontend tooling to deliver a fast, resilient administrative experience:

* **Core:** React 18, Vite
* **Styling & UI:** Tailwind CSS, Lucide React (Icons), Framer Motion (Animations)
* **Routing:** React Router v6
* **Data Visualization:** Recharts
* **Content Parsing:** React Markdown (for rendering Runbooks)

## 🚦 Getting Started

To run the portals locally, ensure you have Node.js installed, then follow these steps:

### 1. Primary Portal

```bash
# Navigate to the primary portal directory
cd paysecure-portal

# Install dependencies
npm install

# Start the development server
npm run dev
```

### 2. Disaster Recovery Portal

```bash
# Navigate to the DR portal directory
cd paysecure-dr-portal

# Install dependencies
npm install

# Start the development server
npm run dev
```

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/vardhan23v">Sree Vardhan V</a></sub>
</div>