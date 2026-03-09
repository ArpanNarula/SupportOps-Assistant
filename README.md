# SupportOps Assistant

> A production-grade internal support engineering platform for managing, triaging, and resolving technical issues at scale.

Built to demonstrate full-stack engineering skills relevant to **Product Support Engineer** and **Technical Support Engineering** roles at Google, Meta, Stripe, and other top-tier engineering organizations.

---

## What This Is

SupportOps Assistant simulates the internal tooling that support engineering teams use to handle customer incidents, debug recurring failures, analyze ticket trends, and drive systematic resolution improvements.

This is **not** a generic helpdesk clone. It's designed to reflect the real operational workflows of a support engineering team dealing with API failures, auth outages, payment processing bugs, data pipeline delays, and infrastructure misconfiguration — the exact categories that appear in enterprise production environments.

---

## Features

### Ticket Management
- Create, view, update, filter, and search support tickets with full field validation
- Rich ticket model: category, severity (P0–P3), status, source, assigned team, affected users, environment
- Auto-escalation of P0 Critical tickets
- Timeline tracking for all status changes and engineer actions
- Linked tickets and related issue detection

### Ticket Triage
- Auto-assigns severity and detects escalation triggers
- Recurring issue tracking with occurrence counts
- Visual escalation indicators and priority queuing
- Suggested team routing based on issue category

### Analytics Dashboard
- Area charts for daily ticket volume: created vs. resolved vs. escalated
- Severity distribution pie chart
- Top issue categories bar chart
- Team workload and resolution percentage breakdown
- Average response time by severity
- 7/30/90-day period filtering

### Root Cause Insights
- Top recurring issues with frequency metrics
- Escalation rate analysis by category
- Longest time-to-resolve tracking
- 7-day spike detection by category

### AI-Assisted Analysis (Powered by Claude)
- Per-ticket AI summary with technical root cause and suggested resolution steps
- Systemic pattern analysis across recurring tickets
- Runs gracefully with mock data when no API key is configured
- Powered by Anthropic's Claude Sonnet

### Searchable Issue History
- Full-text search across titles, descriptions, services, and tags
- Filter by category and status
- Quick search presets for common failure types
- Related incident linking

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS |
| Charts | Recharts |
| Routing | React Router v6 |
| Backend | Node.js 18+, Express 4 |
| Database | MongoDB with Mongoose |
| AI | Anthropic Claude API (claude-sonnet-4-20250514) |
| HTTP Client | Axios |
| Fonts | IBM Plex Sans, IBM Plex Mono, Space Grotesk |

---

## Architecture

```
supportops-assistant/
├── backend/
│   ├── server.js               # Express app entry
│   ├── config/
│   │   └── db.js               # MongoDB connection
│   ├── models/
│   │   └── Ticket.js           # Mongoose schema with virtuals & indexes
│   ├── controllers/
│   │   ├── ticketController.js # CRUD + search + filtering
│   │   ├── analyticsController.js  # Aggregation pipelines
│   │   └── aiController.js     # Claude API integration
│   ├── routes/
│   │   ├── tickets.js
│   │   ├── analytics.js
│   │   └── ai.js
│   ├── middleware/
│   │   └── errorHandler.js     # Centralized error handling
│   └── seed/
│       └── seedData.js         # 80 realistic tickets
│
└── frontend/
    ├── src/
    │   ├── App.jsx             # Router + layout
    │   ├── pages/
    │   │   ├── Dashboard.jsx   # KPIs + charts + open queue
    │   │   ├── Tickets.jsx     # Filtered ticket list
    │   │   ├── TicketDetail.jsx # Full detail + AI + timeline + edit
    │   │   ├── Analytics.jsx   # Deep analytics with recharts
    │   │   ├── Insights.jsx    # Root cause + patterns
    │   │   └── Search.jsx      # Full-text search
    │   ├── components/
    │   │   ├── Sidebar.jsx     # Nav + live stats
    │   │   ├── TicketCard.jsx  # Card with metadata
    │   │   ├── CreateTicketModal.jsx
    │   │   └── ui/
    │   │       ├── Badge.jsx   # SeverityBadge + StatusBadge
    │   │       ├── LoadingSpinner.jsx
    │   │       └── EmptyState.jsx
    │   ├── services/api.js     # Axios client + typed API calls
    │   └── utils/
    │       ├── constants.js    # Severity/status configs + colors
    │       └── helpers.js      # Date formatting, time calculations
    └── public/
```

---

## REST API Reference

### Tickets

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tickets` | List with filters, sort, pagination |
| GET | `/api/tickets/:id` | Get by ticketId or MongoDB _id |
| POST | `/api/tickets` | Create new ticket |
| PATCH | `/api/tickets/:id` | Update status, team, escalation |
| DELETE | `/api/tickets/:id` | Delete ticket |
| GET | `/api/tickets/search?q=` | Full-text search |

**Query Params (GET /api/tickets):**
```
status, severity, category, assignedTeam, source, isEscalated
search, sortBy, sortOrder, page, limit, dateFrom, dateTo
```

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/dashboard?days=30` | KPIs + charts data |
| GET | `/api/analytics/insights` | Recurring patterns + escalation analysis |

### AI

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/ai/summary/:id` | Generate AI summary for a ticket |
| GET | `/api/ai/patterns` | AI-powered systemic pattern analysis |

---

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local install or MongoDB Atlas)
- (Optional) Anthropic API key for live AI features

### 1. Clone and Install

```bash
git clone https://github.com/ArpanNarula/supportops-assistant.git
cd supportops-assistant

# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 2. Configure Environment

```bash
# backend/.env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/supportops
ANTHROPIC_API_KEY=your_key_here   # Optional — app works without it
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

### 3. Seed the Database

```bash
cd backend
npm run seed
# ✓ Seeded 80 tickets with realistic distribution
```

### 4. Start the Application

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm run dev
```

Open **http://localhost:3000**

---

## Sample Ticket Categories (Seed Data)

The 80 seeded tickets cover realistic production scenarios:

| Category | Example Issue |
|---|---|
| **API Failure** | GraphQL partial data for nested queries, missing DataLoader |
| **Authentication / Login** | OAuth2 token refresh 500s, LDAP connection pool exhausted |
| **Payment Processing** | Stripe webhooks not processed, 4,200 events in queue |
| **Data Sync Delay** | ETL pipeline timing out for enterprise accounts |
| **Dashboard / UI Bug** | Timezone off-by-one on date range filters |
| **Data Mismatch** | CSV export differs from API — replica read lag |
| **Performance Degradation** | Reports API p95 2800ms, missing DB index |
| **Security Alert** | API abuse from Tor exit nodes, key rotation triggered |
| **Configuration Error** | nginx client_max_body_size drift, feature flag in prod |
| **Database Timeout** | Postgres connection pool exhausted at peak traffic |
| **Rate Limiting** | Enterprise clients throttled at free-tier rates (cache bug) |
| **Integration Error** | Salesforce sync deduplication race condition |
| **Billing Discrepancy** | Duplicate invoice line items after plan upgrade |
| **Notification Failure** | Email digest dropped from Redis queue — eviction event |
| **Onboarding Issue** | Signup confirmation emails not reaching Gmail/Outlook |

---

## Deployment

### Railway / Render / Fly.io (Backend)

```bash
# Environment variables needed in production:
MONGODB_URI=mongodb+srv://...
ANTHROPIC_API_KEY=sk-ant-...
NODE_ENV=production
FRONTEND_URL=https://your-frontend.vercel.app
PORT=5000
```

### Vercel (Frontend)

```bash
# frontend/.env.production
VITE_API_BASE_URL=https://your-backend.railway.app
```

Update `frontend/src/services/api.js` baseURL to use `import.meta.env.VITE_API_BASE_URL`.

### MongoDB Atlas

1. Create a free M0 cluster at cloud.mongodb.com
2. Whitelist `0.0.0.0/0` for cloud deployments
3. Use the connection string as `MONGODB_URI`
4. Run `npm run seed` once pointing to the Atlas cluster

---

## Resume Bullet Points

Use these when describing this project on your resume or in interviews:

- **Built a full-stack support operations platform** in React + Node.js/Express + MongoDB simulating real incident management workflows used by enterprise engineering teams
- **Designed MongoDB aggregation pipelines** for real-time analytics including daily ticket volume, escalation rates, category breakdowns, and team performance metrics with period filtering (7/30/90 days)
- **Integrated Anthropic's Claude API** for AI-assisted root cause analysis, generating per-ticket summaries, probable causes, and actionable resolution steps to accelerate engineer response time
- **Implemented RESTful API** with 12+ endpoints, comprehensive query filtering, full-text search via MongoDB text indexes, pagination, and centralized error handling with request validation
- **Engineered a recurring issue detection system** and pattern analysis engine to surface systemic failure clusters and escalation rate trends across 15+ support ticket categories
- **Seeded with 80+ production-realistic tickets** spanning API failures, OAuth2 outages, Stripe webhook processing, PostgreSQL connection pool exhaustion, and multi-region replication lag

---

## Author

**Arpan Narula** — [GitHub](https://github.com/ArpanNarula) | [LinkedIn](https://linkedin.com/in/arpan-narula-4a4793253)

B.Tech CSE (IoT) · NSUT Delhi · Class of 2026
