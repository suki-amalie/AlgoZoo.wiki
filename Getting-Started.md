# Getting Started

This page walks you through running AlgoZoo locally: the API, the web app, and (optionally) the code execution sandbox.

## Prerequisites

- **Node.js 18+** and **npm**
- **MongoDB** - Atlas or a local instance. Registration uses a MongoDB transaction, so it must support transactions (a replica set, Atlas, or `mongos`).
- **Docker** - only needed if you want *Run Code* and *Visualize* to work locally (see [[Code Execution and Visualizer]])

## 1. Clone the repository

```bash
git clone https://github.com/suki-amalie/AlgoZoo.git
cd AlgoZoo
```

The project has two apps that run separately:

```text
client/   React + Vite frontend
server/   Express API (also holds server/piston/ and server/scripts/)
```

## 2. Configure the server

Create a `.env` file inside `server/`. **Never commit it.**

```env
APP_NAME="ALGOZOO"
APP_PORT=3000
APP_BASE_URL="http://localhost:5173"
APP_SERVICE_URL="http://localhost:3000"

# Database
MONGO_URI='mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>?retryWrites=true&w=majority'

# JWT
JWT_SECRET_KEY='your-access-secret-key'
JWT_REFRESH_TOKEN_SECRET_KEY='your-refresh-secret-key'
JWT_ACCESS_TOKEN_EXPIRES='1d'
JWT_REFRESH_TOKEN_EXPIRES='5d'
JWT_TOKEN_COOKIE_EXPIRES=1000

# Code execution (Run Code / Visualize) - required for those features.
# Use your own Piston instance (see step 5). If this is unset, the server falls back
# to the public Piston API, which now requires a whitelist and will reject requests.
PISTON_API_URL="http://localhost:2000/api/v2"

# Feedback emails (optional locally)
RESEND_API_KEY='your-resend-api-key'
EMAIL_FROM='AlgoZoo <no-reply@your-domain.com>'
```

| Variable | Purpose |
| --- | --- |
| `APP_PORT` | Port the API listens on (`PORT`, if set by a host, takes priority) |
| `APP_BASE_URL` | Frontend URL. Used for CORS and for invitation links, which open the frontend registration page |
| `MONGO_URI` | Connection string. Must point at the database that holds your users |
| `JWT_SECRET_KEY`, `JWT_REFRESH_TOKEN_SECRET_KEY` | Signing secrets. Must not be empty |
| `JWT_ACCESS_TOKEN_EXPIRES`, `JWT_REFRESH_TOKEN_EXPIRES` | Token lifetimes |
| `PISTON_API_URL` | **Required for Run Code and Visualize.** Base URL of your Piston API, e.g. `http://localhost:2000/api/v2` for the local Docker setup. If unset, the server falls back to the public Piston API, which requires a whitelist, so code execution will fail |
| `RESEND_API_KEY`, `EMAIL_FROM` | Needed to email students when a trainer leaves feedback. Without them, the email step fails but the review still saves |

## 3. Start the backend

```bash
cd server
npm install
npm run dev
```

The API runs at http://localhost:3000 (all routes are under `/api`). `npm run dev` restarts on file changes; `npm start` runs it once.

## 4. Configure and start the frontend

The client reads the API address from `VITE_API_URL` (or `VITE_API_BASE_URL`). If it isn't set, it uses the default configured in `client/src/services/api.ts`. To point it explicitly, create `client/.env`:

```env
VITE_API_URL="http://localhost:3000"
```

Then, in a second terminal:

```bash
cd client
npm install
npm run dev
```

The app runs at http://localhost:5173.

## 5. Start the code execution sandbox (needed for Run Code and Visualize)

*Run Code* and *Visualize* run student code in a self-hosted [Piston](https://github.com/engineer-man/piston) container:

```bash
docker compose -f server/piston/docker-compose.yml up -d --build
```

Then install the language runtimes you want to support. For example:

```bash
curl -X POST http://localhost:2000/api/v2/packages \
  -H "Content-Type: application/json" \
  -d '{"language":"python","version":"3.12.0"}'
```

List what is available with `curl http://localhost:2000/api/v2/packages`. Repeat the install for each language you need (Python, JavaScript, C++, and so on). Details and limits are on [[Code Execution and Visualizer]].

## 6. Create your first admin and log in

Registration is **invite-only** - opening `/register` without a token shows an "invitation required" message. There is no public sign-up.

1. Create an admin user directly in the `users` collection in MongoDB (the password must be a bcrypt hash).
2. Log in at http://localhost:5173/login.
3. Create a class from the admin dashboard, open it, and generate a student or trainer invitation link.
4. Open the link in a browser to register: `http://localhost:5173/register?token=INVITE_TOKEN&role=student`.

See [[Roles and Workflows]] for the rest of the flow.

## Verify your setup

- Frontend build: `cd client && npm run build`
- Tracer check (needs Piston running): `cd server && node scripts/validate-tracer.js`
- The backend has no automated test suite yet (`npm test` is a placeholder), so test the API manually or with Postman.

## Common problems

- **"User not found" on login**: check the email exists exactly, and that `MONGO_URI` points at the right database.
- **Server error on login**: check that both JWT secrets are set, MongoDB is reachable, and read the backend terminal output.
- **Run Code or Visualize fails ("Unsupported language" or a connection error)**: make sure `PISTON_API_URL` is set in `server/.env`, the Piston container is running, and the runtime for that language is installed (`curl http://localhost:2000/api/v2/runtimes` lists what is installed). Restart the server after changing `.env`.
- **CORS errors**: make sure `APP_BASE_URL` matches the frontend origin exactly, then restart the server after editing `.env`.
- **Registration fails on a duplicate username**: an old unique `username_1` index from a previous schema may still exist in MongoDB. Remove it and retry.

More fixes live on [[Troubleshooting]].
