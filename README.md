# Cyber Volunteer Network (CVN)

> An official civic cyber-intelligence and reporting platform by **Rajasthan Cyber Cell**. Citizens volunteer to report harmful online activity; police officers investigate and manage reports; admins oversee the platform with analytics and audit logs.

---

## Features

- **Citizen Portal** — Register, submit structured cyber-crime reports (fraud, phishing, blackmail, fake profiles, extremist content, and more), track report status, earn contribution scores and badges
- **Police / Moderator Dashboard** — Filterable report table, classify severity, update status, assign officers, add internal/public investigation notes
- **Admin Panel** — Full user management with role promotion, platform-wide analytics (charts, time-series, breakdowns), paginated audit logs
- **Data Export** — Export reports, users, and analytics to **Excel (.xlsx)**, **PDF**, or **JSON** in one click
- **Print Reports** — Print any individual report as a formatted official document (internal notes auto-hidden)
- **Awareness Articles** — Public cyber safety article library
- **OTP Verification** — Phone verification flow for citizens
- **Trust & Contribution Scoring** — Gamified volunteer engagement with badges

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Routing | wouter |
| Data Fetching | TanStack Query v5 |
| UI Components | shadcn/ui (Radix UI + Tailwind CSS) |
| Charts | Recharts |
| Animations | Framer Motion |
| Forms | react-hook-form + Zod |
| Export | SheetJS (xlsx), jsPDF + jspdf-autotable |
| Backend | Python 3.11, Flask 3, Flask-SQLAlchemy |
| Database | SQLite (file-based, zero config) |
| Auth | Flask sessions → Bearer token pattern |
| API Contract | OpenAPI 3.1 + Orval codegen |

---

## Project Structure

```
├── artifacts/
│   └── cvn-web/               # React + Vite SPA
│       └── src/
│           ├── App.tsx         # Router (15 routes)
│           ├── lib/
│           │   ├── auth.tsx    # AuthContext
│           │   └── export-utils.ts  # Excel/PDF/JSON helpers
│           ├── components/
│           │   ├── layout/     # DashboardLayout, PublicLayout
│           │   └── ui/         # shadcn/ui + StatusBadge, SeverityBadge
│           └── pages/          # 15 page components
├── lib/
│   ├── api-spec/
│   │   └── openapi.yaml        # Source-of-truth API contract
│   └── api-client-react/
│       └── src/generated/      # Auto-generated hooks + Zod schemas
└── server/                     # Flask API
    ├── app.py                  # App factory
    ├── models.py               # SQLAlchemy models
    ├── seed.py                 # Demo data seeder
    └── routes/                 # auth, reports, police, admin, user, awareness
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- pnpm 9+
- Python 3.11+

### 1. Clone the repository

```bash
git clone https://github.com/your-org/cyber-volunteer-network.git
cd cyber-volunteer-network
```

### 2. Install dependencies

```bash
# JavaScript dependencies
pnpm install

# Python dependencies
pip install -r server/requirements.txt
```

### 3. Run the API server

```bash
cd server && python app.py
```

The database is created and seeded with demo data automatically on first run. API available at `http://localhost:8080/api`.

### 4. Run the frontend

```bash
pnpm --filter @workspace/cvn-web run dev
```

Frontend available at `http://localhost:5173` (or proxied through port 80 in the Replit environment).

---

## Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@rajcybercell.gov.in` | `Admin@12345` |
| Police Officer | `officer@rajcybercell.gov.in` | `Officer@12345` |
| Moderator | `moderator@rajcybercell.gov.in` | `Moderator@12345` |
| Citizen | `amit.verma@example.com` | `Citizen@12345` |

---

## Pages

| Route | Role | Description |
|---|---|---|
| `/` | Public | Landing page |
| `/awareness` | Public | Cyber safety articles |
| `/login` | Public | Login |
| `/register` | Public | Register |
| `/dashboard` | Citizen | Stats, badges, recent reports |
| `/report/new` | Citizen | Submit a report |
| `/reports` | Citizen | My reports list |
| `/reports/:id` | Citizen | Report detail |
| `/profile` | Any | Edit profile |
| `/police/dashboard` | Police+ | Overview charts and stats |
| `/police/reports` | Police+ | All reports with filters + export |
| `/police/reports/:id` | Police+ | Classify, assign, update, print, add notes |
| `/admin/users` | Admin | User management + export |
| `/admin/analytics` | Admin | Analytics charts + export |
| `/admin/audit-logs` | Admin | Paginated audit log |

---

## API Reference

Base path: `/api`

### Auth
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/register` | Register citizen account |
| `POST` | `/auth/login` | Login, receive token |
| `POST` | `/auth/logout` | Invalidate session |
| `GET` | `/auth/me` | Get current user |
| `POST` | `/auth/otp/send` | Send OTP to phone |
| `POST` | `/auth/otp/verify` | Verify OTP |

### Reports
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/reports` | Citizen | List own reports |
| `POST` | `/reports` | Citizen | Submit report |
| `GET` | `/reports/:id` | Any | Get report detail |
| `DELETE` | `/reports/:id` | Citizen | Delete own pending report |

### Police
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/police/dashboard` | Police+ | Stats and charts |
| `GET` | `/police/reports` | Police+ | All reports (filterable) |
| `PUT` | `/police/reports/:id/status` | Police+ | Update status |
| `PUT` | `/police/reports/:id/classify` | Police+ | Set severity |
| `PUT` | `/police/reports/:id/assign` | Police+ | Assign officer |
| `GET` | `/police/reports/:id/notes` | Police+ | List notes |
| `POST` | `/police/reports/:id/notes` | Police+ | Add note |

### Admin
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/admin/users` | Admin | List users |
| `PUT` | `/admin/users/:id/role` | Admin | Change user role |
| `GET` | `/admin/analytics` | Admin | Full analytics |
| `GET` | `/admin/audit-logs` | Admin | Audit log |

### Awareness
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/awareness` | Public | List articles |
| `GET` | `/awareness/:id` | Public | Article detail |

---

## Authentication Flow

1. `POST /api/auth/login` returns `{ token: "session_<id>_<email>", user: {...} }`
2. Token is stored in `localStorage` under key `cvn_token`
3. Every API request includes `Authorization: Bearer <token>`
4. The generated `custom-fetch.ts` injects the token automatically

---

## Data Export

Export buttons are available on three pages (Police+ and Admin roles):

| Page | Formats | Contents |
|---|---|---|
| All Reports | Excel, PDF, JSON | ID, category, platform, status, severity, reporter, date |
| User Management | Excel, PDF, JSON | Name, email, role, scores, verification, join date |
| Analytics | Excel, PDF, JSON | Overview stats, category/platform breakdowns, top contributors |

---

## Print Reports

On any individual report detail page (`/police/reports/:id`), click **Print Report** to open the browser print dialog. The printed document includes:

- Official Rajasthan Cyber Cell header with timestamp
- Full incident details
- Public investigation notes (internal notes are excluded)
- Official footer with report ID, status, and severity

---

## OpenAPI & Codegen

The API contract is defined in `lib/api-spec/openapi.yaml`. After any changes to the spec, regenerate the TypeScript client:

```bash
pnpm --filter @workspace/api-spec run codegen
```

This generates:
- `lib/api-client-react/src/generated/api.ts` — React Query hooks and queryKey helpers
- `lib/api-client-react/src/generated/api.schemas.ts` — TypeScript types and Zod schemas

> Never edit generated files by hand.

---

## Environment Variables

Create `server/.env`:

```env
SECRET_KEY=your-strong-secret-key-here
FLASK_ENV=development
```

| Variable | Default | Description |
|---|---|---|
| `SECRET_KEY` | *(insecure default)* | Flask session signing key — **change in production** |
| `FLASK_ENV` | `development` | Set to `production` to disable debug mode |

---

## Deployment Notes

1. Replace `SECRET_KEY` with a cryptographically strong random value
2. Set `FLASK_ENV=production`
3. Swap the Flask dev server for a production WSGI server:

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:8080 "app:create_app()"
```

4. For high-traffic deployments, replace SQLite with PostgreSQL by updating `SQLALCHEMY_DATABASE_URI` in `server/app.py`

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make changes and run the typecheck: `pnpm --filter @workspace/cvn-web run typecheck`
4. Commit your changes: `git commit -m 'Add your feature'`
5. Push to the branch: `git push origin feature/your-feature`
6. Open a Pull Request

---

## License

This project is developed for and operated by **Rajasthan Cyber Cell**, Government of Rajasthan. All rights reserved.

---

*Built to help protect India's digital citizens.*
