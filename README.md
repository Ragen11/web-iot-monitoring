# Clactify — Frontend Dashboard (IoT/AI Classroom Activity Monitoring)

**Frontend web application** for **Clactify**, an IoT and AI-powered classroom activity monitoring and lecture evaluation system (Capstone Project, Bachelor of Computer Engineering, Telkom University). This repository contains the **UI/UX implementation and React + TypeScript frontend**, integrated with a separate FastAPI backend and Supabase.

**Live Demo:** [web-iot-monitoring.vercel.app](https://web-iot-monitoring.vercel.app)

![Clactify Dashboard UI Preview](./docs/clactify-dashboard.png)

---

## Problem Statement

Higher education learning evaluation often relies on subjective self-reporting, manual observation, or end-of-semester questionnaires. **Clactify** provides lecturers and study program administrators with objective, traceable classroom activity analytics generated via speech-to-text and AI classification—paired with session video and raw logs so every AI output can be validated.

## Frontend Integration Flow

```mermaid
flowchart LR
    A["Separate Backend (FastAPI: Speech-to-Text & AI)"] --> B["Supabase Database & Realtime"]
    B --> C["Clactify Frontend (React + TypeScript)"]
    C --> D["Dashboard Analytics, Video Validation & PDF Reports"]
```

## Key Frontend Features

- **9 Core Dashboard Pages:** Implemented from custom Figma designs—Dashboard (KPI cards & 3 chart types), Monitoring Results, Monitoring Detail, Evaluation Reports, Schedule Input, RPS Input, and Settings.
- **AI Validation & Traceability UI:** Session detail view displaying recorded session video alongside raw speech-to-text data and timestamps so AI classification results can be verified.
- **Realtime Updates:** Powered by **Supabase Realtime** subscriptions to push live monitoring updates without excessive polling.
- **Security & Role-Based Access Control (RBAC):** Custom frontend route guards (`AdminRoute` / `ProtectedRoute`) governing stakeholder access, login rate limiting, and idle auto-logout (`react-idle-timer`).
- **Evaluation Reports:** Structured lecturer and course evaluation summaries exportable to PDF/CSV.

## Engineering Highlights

- **Replacing Polling with Supabase Realtime:** Switched dashboard data synchronization from periodic HTTP polling to Supabase Realtime channels, reducing redundant network requests while keeping monitoring results responsive.
- **Designing for AI Trust:** Because automated classroom classification can have edge-case inaccuracies, the frontend pairs summary charts with a traceable detail view (video playback + raw transcript logs) so stakeholders can audit predictions before acting on them.
- **Session & Access Hardening:** Implemented role-based route protection (`AdminRoute`/`ProtectedRoute`), client-side idle timeout auto-logout, and login rate limiting for multi-role academic environments.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, React Router
- **Data & Visualization:** Recharts, PapaParse, React Calendar, Framer Motion, Lucide React
- **Backend & Auth Integration:** Supabase (`@supabase/supabase-js`), Axios, FastAPI API integration

## Environment Variables

Create a `.env` file in the project root before running locally:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_BASE_URL=your_fastapi_backend_url
```

## Getting Started

```bash
npm install
npm run dev
```

Build and preview for production:

```bash
npm run build
npm run preview
```

## Outcome

- **User Acceptance Testing (UAT):** Passed UAT conducted by the Secretary of the Computer Engineering Study Program, Telkom University (June 17, 2026) across all tested modules.

---

## Author

**Fadhil Ahmad Izzati** *(UI/UX & Frontend Developer)*  
- LinkedIn: [linkedin.com/in/fadhilahmad](https://www.linkedin.com/in/fadhilahmad)  
- Email: `fadhilizzati11@gmail.com`  
- GitHub: [github.com/Ragen11](https://github.com/Ragen11)
