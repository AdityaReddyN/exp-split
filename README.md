# ExpFlow: Expense Splitting for Groups

A full-stack web app for splitting shared expenses with friends, roommates and travel groups. It tracks who owes whom, reduces the number of payments needed to settle up, and lets members pay each other in-app via Stripe (test mode).

Built in 24 hours at a hackathon, then cleaned up afterwards.

<!-- TODO: Add a screenshot or short GIF here. Example: ![Dashboard](docs/dashboard.png) -->
<!-- TODO: Add a live demo link if you deploy it (Render / Vercel / Railway). -->

**Stack:** React · Vite · Node.js · Express · PostgreSQL · JWT · Stripe

---

## Features

- **Authentication:** register and log in with JWT sessions and bcrypt-hashed passwords.
- **Groups:** create public or private groups; members join with a 6-character code.
- **Flexible splits:** split an expense equally, by custom amounts, or by percentage.
- **Live balances:** see what each member owes or is owed, updated as expenses are added.
- **Settlement optimisation:** a greedy algorithm reduces the number of transactions needed to clear all debts.
- **Payments:** settle up in-app with Stripe (test mode).
- **Receipts:** upload receipt images with file validation.
- **History:** view expenses and past settlements per group.

## How settlement optimisation works

Without optimisation, a group of friends can end up with a tangle of small payments (A pays B, B pays C, C pays A...). ExpFlow avoids this:

1. Compute each member's **net balance** (total paid minus total share).
2. Repeatedly match the member who is owed the most with the member who owes the most.
3. Transfer the smaller of the two amounts, then update both balances.
4. Stop when everyone is at zero.

For example, if A owes B $10 and B owes C $10, the app suggests A pays C $10 directly: one payment instead of two.

Code: [`backend/utils/settlementAlgorithm.js`](backend/utils/settlementAlgorithm.js)

<!-- TODO: Check this description against your actual algorithm and edit anything that differs. -->

## Architecture

```
React (Vite)  ──HTTP/JSON──▶  Express REST API  ──▶  PostgreSQL
     │                              │
     └──── Stripe.js ───────────────┴──── Stripe API
```

- The **frontend** is a single-page React app (React Router, Axios) that stores the JWT and sends it with each request.
- The **backend** is a REST API organised by resource (`auth`, `groups`, `expenses`, `settlements`, `payments`, `upload`) with a JWT middleware protecting private routes.
- **PostgreSQL** holds users, groups, group members, expenses, expense splits and settlements.

### Project structure

```
exp-split/
├── backend/
│   ├── routes/          # auth, groups, expenses, settlements, payments, upload
│   ├── middleware/      # JWT authentication
│   ├── utils/           # DB pool, settlement algorithm
│   ├── database.sql     # schema
│   └── server.js
└── frontend/
    └── src/
        ├── pages/       # Login, Register, Dashboard, GroupDetail
        ├── components/  # modals, protected route, toasts
        └── utils/       # API client, auth helpers
```

## Getting started

### Prerequisites

- Node.js 18+
- PostgreSQL 12+
- A free [Stripe account](https://dashboard.stripe.com/register) (test keys only)

### 1. Clone

```bash
git clone https://github.com/AdityaReddyN/exp-split.git
cd exp-split
```

### 2. Set up the database

```bash
psql -U postgres -c "CREATE DATABASE expense_split_db;"
psql -U postgres -d expense_split_db -f backend/database.sql
```

### 3. Configure the backend

```bash
cd backend
cp .env.example .env
npm install
```

Edit `backend/.env`:

```env
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/expense_split_db
PORT=3000
JWT_SECRET=<random 32+ character string>
STRIPE_SECRET_KEY=sk_test_...
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=5242880
CORS_ORIGIN=http://localhost:5173
```

Generate a secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 4. Configure the frontend

```bash
cd ../frontend
cp .env.example .env
npm install
```

Edit `frontend/.env`:

```env
VITE_API_URL=http://localhost:3000/api
VITE_STRIPE_PUBLIC_KEY=pk_test_...
```

### 5. Run it

In two terminals:

```bash
# Terminal 1
cd backend && npm run dev

# Terminal 2
cd frontend && npm run dev
```

Open <http://localhost:5173>. The API health check is at <http://localhost:3000/api/health>.

### Testing payments

Stripe runs in test mode. Use card `4242 4242 4242 4242` with any future expiry date and any CVC. Use `4000 0000 0000 0002` to simulate a declined card.

## API overview

| Area | Endpoints |
|------|-----------|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` |
| Groups | `POST /api/groups`, `GET /api/groups/my-groups`, `GET /api/groups/public`, `POST /api/groups/join`, `GET /api/groups/:id`, `GET /api/groups/:id/members` |
| Expenses | `POST /api/expenses`, `GET /api/expenses/group/:id`, `GET /api/expenses/balances/:id`, `DELETE /api/expenses/:id` |
| Settlements | `GET /api/settlements/:id`, `POST /api/settlements/mark-paid`, `GET /api/settlements/history/:id` |
| Payments | `POST /api/payments/create-intent`, `POST /api/payments/confirm` |
| Uploads | `POST /api/upload/receipt`, `GET /api/upload/:filename` |

All routes except register and login require a `Authorization: Bearer <token>` header.

## Security notes

- Passwords hashed with bcrypt (10 rounds)
- JWT authentication with expiry
- Parameterised SQL queries to prevent SQL injection
- CORS restricted to the configured frontend origin
- Secrets kept in environment variables, never committed
- Receipt uploads validated for file type and size
- Card details are handled by Stripe and never touch this server

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ECONNREFUSED 127.0.0.1:5432` | PostgreSQL isn't running. Start it and check `DATABASE_URL`. |
| `EADDRINUSE :3000` | Another process is using the port. Change `PORT` in `backend/.env`. |
| `401 Unauthorized` | Token expired or missing. Log in again. |
| CORS error | `CORS_ORIGIN` must match the frontend URL exactly. |
| Stripe form doesn't load | Check `VITE_STRIPE_PUBLIC_KEY` and the backend secret key. |

## Design decisions and trade-offs

<!-- TODO: Fill these in with your own words. Engineers love this section. Examples to consider: -->

- **Greedy vs. optimal settlement:** The greedy approach is simple and fast but does not always give the absolute minimum number of payments. Finding the true minimum is NP-hard, so greedy is a reasonable trade-off for group sizes like these.
- **PostgreSQL over a document store:** Expenses, splits and balances are relational, and money needs transactional integrity.
- **<!-- Add one more: why JWT, why Vite, what you'd do differently -->**

