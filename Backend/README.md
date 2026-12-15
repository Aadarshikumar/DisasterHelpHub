# DisasterHelpHub — Backend

This directory is reserved for the backend API and server-side services of **DisasterHelpHub** (Hyper-Local Disaster Support & Community Aid Hub).

## Planned Responsibilities

- **Authentication & Role Management:** Support for requesters, volunteers/helpers, relief organizations, and administrators.
- **Help Requests & Offers API:** Persistent storage and lifecycle tracking (`OPEN`, `MATCHED`, `IN_PROGRESS`, `FULFILLED`, `CANCELLED`, `EXPIRED`) to replace the frontend `localStorage` mock layer.
- **Geospatial Proximity Matching:** Server-side matching between nearby help requests and volunteer/organization offers.
- **Real-Time Notifications & SOS Alerts:** Instant updates for urgent requests, assignments, and incident reports.
- **Moderation & Audit Logging:** Organization verification, incident reporting, and administrative audit trails.

> See [../Frontend/flowAndRequirement.md](../Frontend/flowAndRequirement.md) for the full Product Requirements Document (PRD) and system specifications.
