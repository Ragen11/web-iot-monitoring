# Clactify — IoT/AI Classroom Activity Monitoring Dashboard

Web dashboard for **Clactify**, an IoT and AI-powered classroom activity monitoring and lecture evaluation system (Capstone Project, Bachelor of Computer Engineering, Telkom University).

**Live Demo:** [web-iot-monitoring.vercel.app](https://web-iot-monitoring.vercel.app)

![Clactify Dashboard UI Preview](./docs/preview.svg)

## Overview

Higher education learning evaluation often relies on subjective self-reporting or manual observation. Clactify provides lecturers and study program administrators with objective, traceable classroom activity analytics generated via speech-to-text and AI classification, paired with raw data and session video for validation.

## Architecture Flow

```mermaid
flowchart LR
    A["Classroom IoT / Audio"] --> B["Speech-to-Text & AI Classification (FastAPI)"]
    B --> C["Supabase Database & Realtime"]
    C --> D["Clactify React + TypeScript Dashboard"]
    D --> E["PDF Evaluation Reports & Video Validation"]
```

## Key Features

- **9 Core Dashboard Pages:** Implemented from custom Figma designs, covering Dashboard (KPI cards & 3 chart types), Monitoring Results, Monitoring Detail, Evaluation Reports, Schedule Input, and Settings.
- **AI Validation & Traceability:** Session detail view displaying recorded session video alongside raw data so AI classification results can be verified.
- **Realtime Data Updates:** Uses **Supabase Realtime** instead of polling to reduce unnecessary HTTP requests.
- **Security & Role-Based Access Control (RBAC):** Custom route guards (`AdminRoute` / `ProtectedRoute`) governing stakeholder access, login rate limiting, and idle auto-logout (`react-idle-timer`).
- **Evaluation Reports:** Informative summary views exportable to PDF/CSV.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, React Router
- **Data & Visualization:** Recharts, PapaParse, React Calendar, Framer Motion, Lucide React
- **Backend & Auth Integration:** Supabase (`@supabase/supabase-js`), Axios, FastAPI backend

## Getting Started

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

## Outcome

- **User Acceptance Testing (UAT):** Passed UAT by the Secretary of the Computer Engineering Study Program, Telkom University (June 17, 2026) across all tested modules.
