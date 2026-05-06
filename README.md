# POC Scope (Minimal but Real)

## 3 Core Pieces

- **Strapi Backend + Admin** — define collections, manage content
- **Next.js User Web** — display events publicly
- **REST API** — verify native app compatibility (just test via Postman, no actual app)

## Collections to Build (Keep it Simple)

### 1. Events
- Title, Description (rich text), Start Date, End Date, Location, Status (draft/published), Cover Image

### 2. Users (Strapi built-in, just configure)
- Email, Password, Role (admin / member)

### 3. Subscriptions (lightweight)
- User (relation → Users), Event (relation → Events), Subscribed At

## Frontend Pages (User Web)

- `/events` — list all published events
- `/events/[slug]` — single event detail page
- `/login` — basic auth (Strapi handles this)

## Admin Panel Features to Validate

- Create / edit / delete Events
- Publish / draft toggle
- Manage subscriptions (view who subscribed to what)
- User management

## Tech Stack for POC

```
project/
├── frontend/             ← Next.js frontend pages
├── backend/              ← Strapi backend
│   ├── api/
│   │   ├── content-types/
│   │   │   ├── event/
│   │   │   ├── user/
│   │   │   └── subscription/
│   │   └── routes/
│   ├── config/
│   └── .env              ← DB connection string
└── docker-compose.yml
```

- **Framework**: Next.js 15 + Strapi 5.x
- **Database**: PostgreSQL (via Supabase — free tier)
- **Deployment**: Vercel (one click)
- **Styling**: Tailwind CSS


## What This POC Proves

| Question | Answered By |
|----------|-------------|
| Can Strapi replace wp-admin? | Admin panel managing Events |
| Can it serve the Native App? | REST API tested via Postman |
| Can frontend live in same project? | Next.js pages in same repo |