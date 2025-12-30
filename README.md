# ireNet

Full-stack food donation matching platform with dual-database architecture (MySQL primary + Supabase fallback) for redundancy, connecting donors with charitable organizations.

## Architecture

```
Frontend (React/TypeScript)
        |
        v
Backend (Node.js/Express) ──> MySQL (Primary, 3NF)
        |                           |
        v                           v (auto-sync)
   Supabase Auth              Supabase PostgreSQL (Redundancy)
```

- **3-Tier Architecture**: React → Express API → MySQL Database
- **Dual Storage**: MySQL (primary) + Supabase (backup/sync)
- **Transaction Safety**: ACID compliance for critical operations
- **3NF Database Design**: Properly normalized schema

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend | Node.js, Express.js |
| Primary Database | MySQL (3NF normalized) |
| Secondary Database | Supabase PostgreSQL (auto-synced fallback) |
| Authentication | Supabase Auth (JWT) |

### Database Schema

```
users ──1:N──> donations
  |
  └──1:1──> organizations ──1:N──> requests

matches (junction table: donation_id, request_id, org_id, donor_id, status)
```

- **Donations**: `available` → `matched` → `delivered`
- **Requests**: `open` → `matched` → `fulfilled`
- **Matches**: `pending` → `completed`

## Prerequisites

- Node.js v16+
- MySQL server
- Supabase project (for auth and redundancy)

## Setup

### 1. Clone Repository

```bash
git clone <repository-url>
cd irenet
```

### 2. Database Setup

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS irenet_db;"
mysql -u root -p irenet_db < backend/config/database-setup.sql
```

### 3. Backend Setup

```bash
cd backend
npm install
```

Create `.env` file:

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=irenet_db
PORT=5001
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

Start the server:

```bash
node server.js
# API available at http://localhost:5001
```

### 4. Frontend Setup

```bash
cd ui
npm install
```

Configure Supabase credentials in `src/utils/supabase/info.tsx`, then:

```bash
npm run dev
# Available at http://localhost:5173
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| GET/POST | `/api/users` | User CRUD |
| GET/POST/PATCH/DELETE | `/api/donations` | Donation CRUD |
| GET/POST/PATCH/DELETE | `/api/requests` | Request CRUD |
| GET/POST/PATCH | `/api/matches` | Match CRUD |
| POST | `/api/matches/accept-request` | Donor accepts request |
| GET | `/api/organizations` | Organization lookup |

## Dual Database Strategy

**Write Path**: All writes go to MySQL. Backend auto-syncs to Supabase.

**Read Path**: Attempts MySQL first. Falls back to Supabase on failure.

```typescript
// smartApi.ts
async getDonations(filters) {
  try {
    return await backendApi.getDonations(filters);
  } catch {
    return await supabase.from('recent_donations').select('*');
  }
}
```

## Verification

```bash
# Backend health check
curl http://localhost:5001/api/health

# Database tables
mysql -u root -p irenet_db -e "SHOW TABLES;"

# Frontend
curl http://localhost:5173
```
