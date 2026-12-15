# DisasterHelpHub

A hyper-local disaster support and community aid web platform designed to coordinate immediate assistance during local crises (floods, severe storms, grid failures, and community emergencies). It connects people who need urgent help with nearby volunteers, relief organizations, and administrators.

## Repository Structure

- **`Frontend/`** — Product specification and frontend web application.
  - `flowAndRequirement.md` — Product Requirements Document (PRD) outlining user roles, core flows, and matching logic.
  - React, TypeScript, Vite, Material UI, and Leaflet web client covering:
    - **I Need Help:** Multi-step request creation wizard and SOS modal.
    - **I Can Help:** Volunteer dashboard and help-offer management with distance-based matching.
    - **Tracking & Crisis Map:** Request lifecycle tracker and interactive Leaflet crisis map.
    - **Organization & Admin Hubs:** Resource coordination, incident reports, and audit logs.
- **`Backend/`** — Backend API directory reserved for server-side persistence, authentication, and proximity matching.

## Getting Started (Frontend)

```bash
cd Frontend
npm install
npm run dev
```

