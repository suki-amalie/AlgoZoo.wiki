# Deployment

AlgoZoo is deployed as **three separate pieces** that talk to each other over HTTPS: a static web client, a Node.js API, and a Piston code-execution sandbox, plus a MongoDB database. This page explains how to host each one and how to wire them together.

```mermaid
flowchart LR
    User["Browser"] -->|"loads static files"| Client["Client host<br/>static SPA"]
    User -->|"HTTPS API calls<br/>with cookies"| API["API host<br/>Node.js + Express"]
    API --> DB[("MongoDB Atlas")]
    API -->|"private network"| Piston["Piston host<br/>Docker VM"]
    API --> Store[("Persistent disk<br/>uploads")]
    API -->|Resend| Mail["Email"]
```

| Piece | What it is | Hosting requirement |
| --- | --- | --- |
| **Client** | React SPA built to static files | Any static host. `client/vercel.json` is already set up for Vercel |
| **API** | Express server, `npm start` | Any Node.js host that gives you a port, HTTPS and environment variables, **and a persistent disk** for uploads |
| **MongoDB** | Users, classes, submissions and so on | MongoDB Atlas (or any deployment with transaction support) |
| **Piston** | Sandbox that runs student code | A machine where you can run **privileged Docker containers** (typically a VM) |

There is no automated deployment pipeline in the repository. The only GitHub Actions workflow is the manual tracer check, so deploys are done through your hosting provider.

## Deployment checklist

1. Create the MongoDB database and get its connection string.
2. Start Piston on its own host and install the language runtimes.
3. Deploy the API with production environment variables.
4. Deploy the client with `VITE_API_URL` pointing at the API.
5. Set `APP_BASE_URL` on the API to the client's public URL, then redeploy the API.
6. Create the first admin user and run the smoke tests at the bottom of this page.

Steps 3 to 5 depend on each other's URLs. Deploy the API first with a placeholder `APP_BASE_URL`, note both URLs, then set the real value.

## 1. MongoDB

- Use **MongoDB Atlas** or another deployment that supports **transactions** (a replica set). Registration uses a transaction and fails on a standalone server.
- Allow the API host's IP address in Atlas network access.
- Put the connection string in `MONGO_URI` (see below). Make sure it names the database that will hold your users.
- `server/src/config/connect_db.js` forces the DNS servers to `1.1.1.1` and `8.8.8.8` so `mongodb+srv://` lookups work on networks with unreliable DNS. If your host blocks outbound DNS to those servers, remove that line.

## 2. Piston (code execution)

Run Piston on a separate machine from the API and install the runtimes as described on [[Code Execution and Visualizer]]:

```bash
docker compose -f server/piston/docker-compose.yml up -d --build
```

- Piston needs `privileged: true`. Most managed platforms (PaaS or serverless containers) do not allow privileged containers, so use a VM or a host that does.
- Give it enough CPU and memory. The C++ visualizer runs gdb and the compiler inside the sandbox, and Piston's limits are set to 15 seconds and 128 processes per job.
- **Do not expose port 2000 publicly.** Piston executes arbitrary code and has no authentication here. Only the API server should reach it (a private network, a firewall rule, or an SSH tunnel). Set `PISTON_API_URL` on the API to `http://<piston-host>:2000/api/v2`.
- Installed runtimes live in `server/piston/piston_data/`. Keep that on a persistent volume so you do not reinstall them after every restart.

## 3. The API

**Build and start**

```bash
cd server
npm ci
npm start        # runs: node src/server.js
```

The server listens on `process.env.PORT` when the host provides one (Render, Railway, Heroku and similar do) and falls back to `APP_PORT` otherwise.

**Production environment variables**

| Variable | Production value |
| --- | --- |
| `NODE_ENV` | `production`. **Required.** It switches auth cookies to `SameSite=None; Secure` (see below) |
| `APP_BASE_URL` | The client's public origin, for example `https://app.example.com` (no trailing slash). Used for **CORS** and for **invitation links** |
| `MONGO_URI` | Your Atlas connection string |
| `JWT_SECRET_KEY`, `JWT_REFRESH_TOKEN_SECRET_KEY` | Long random, different values. Never reuse the local dev ones |
| `JWT_ACCESS_TOKEN_EXPIRES`, `JWT_REFRESH_TOKEN_EXPIRES` | For example `1d` and `5d` |
| `PISTON_API_URL` | Your Piston instance, for example `http://10.0.0.5:2000/api/v2` |
| `RESEND_API_KEY`, `EMAIL_FROM` | For feedback emails. `EMAIL_FROM` must use a domain you have verified in Resend |
| `PORT` | Usually set by the host, do not set it yourself |

`APP_SERVICE_URL` appears in the README's sample `.env` but is not read by the server code, so you do not need it in production.

### HTTPS and cookies

The API authenticates with two **HttpOnly cookies**. `server/src/utils/cookieOptions.js` decides their attributes:

| Environment | `SameSite` | `Secure` |
| --- | --- | --- |
| `NODE_ENV=production` | `None` | `true` |
| anything else (local) | `Lax` | `false` |

`SameSite=None` lets a client on one domain send cookies to an API on another, but browsers **reject it unless the connection is HTTPS**. So in production both the client and the API must be served over HTTPS.

**Prefer subdomains of the same parent domain**, for example `app.example.com` and `api.example.com`. Browsers increasingly block cookies between unrelated domains (for example `myapp.vercel.app` calling `myapi.onrender.com`) as third-party cookies, which shows up as login succeeding but the next request being unauthenticated. Same-parent subdomains avoid this.

### CORS

`server/src/app/index.js` allows these origins, with credentials: `http://localhost:5173`, `http://localhost:5174` and the value of `APP_BASE_URL`. The origin must match exactly, including `https` and with no trailing slash. To serve the client from more than one URL, add each one to `allowedOrigins` in that file.

### File uploads need persistent storage

Uploaded images and PDFs are written to `server/uploads/` on the API's local disk, and the **absolute path is stored in MongoDB** (`File.path`). Two consequences:

- On a host with an **ephemeral filesystem** (redeploys wipe the disk), uploads disappear. Mount a persistent volume at `server/uploads/`.
- If the app moves to a different directory or machine, existing files will return "File no longer exists on server" because the stored path no longer resolves. Keep the mount path stable, or migrate the paths when you move.

Also back the volume up with the database. If a file is lost, its attachment request returns a 404 (`File no longer exists on server`).

## 4. The client

The client reads the API address **at build time**:

```env
VITE_API_URL=https://api.example.com
```

The code adds `/api` itself, so give the API's base URL. If you do not set it, the build falls back to `http://localhost:3000`, which is the most common cause of a deployed client that cannot log in.

| Setting | Value |
| --- | --- |
| Root directory | `client` |
| Build command | `npm run build` (runs `tsc -b && vite build`) |
| Output directory | `dist` |
| Node | 18 or newer |

The app uses client-side routing (`/student/...`, `/admin/...`), so the host must serve `index.html` for every path. `client/vercel.json` does this for Vercel. On another host, add an equivalent rewrite (a `_redirects` file on Netlify, a `try_files` rule on nginx). Without it, refreshing or opening a deep link returns 404.

Because `VITE_API_URL` is baked into the build, changing it means **rebuilding** the client, not just restarting it.

## 5. First-time setup after deploy

There is no public sign-up, so you have to bootstrap an admin:

1. Insert an admin user into the `users` collection in MongoDB (`role: "admin"`, a bcrypt-hashed `password`, `isActive: true`).
2. Log in at your client URL, create a class, and generate an invitation link. The link is built from `APP_BASE_URL`, so it should open your real client. If it shows `localhost`, `APP_BASE_URL` is wrong.
3. Register a trainer and a student through their links.

## 6. Smoke test

After a deploy, check these in order:

- [ ] The client loads and refreshing a deep link works (no 404)
- [ ] Login succeeds **and** the dashboard loads afterwards (this proves the cookies are accepted)
- [ ] An invitation link opens the register page on the correct domain
- [ ] A student can open a problem, press **Run** and **Visualize** for Python, JavaScript and C++
- [ ] Uploading a PNG or PDF to a submission works, and it still shows after you redeploy the API
- [ ] A trainer reviewing a submission creates a notification and sends the email

## 7. Security checklist

- Strong, unique JWT secrets, and `.env` files never committed
- `NODE_ENV=production` and HTTPS on both client and API
- Piston reachable only from the API server
- MongoDB limited to the API host's IP and using its own database user
- `EMAIL_FROM` on a verified domain

## 8. Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Browser console shows a CORS error | `APP_BASE_URL` does not match the client's origin exactly (http versus https, trailing slash, wrong domain). Fix it and restart the API |
| Login succeeds but the next request returns 401 | The cookies were not stored or sent. Check `NODE_ENV=production`, that both sites use HTTPS, that the client points at the right API, and whether the browser is blocking third-party cookies (move to same-parent subdomains) |
| Deployed client calls `localhost:3000` | `VITE_API_URL` was not set when the client was built. Set it and rebuild |
| Page refresh or deep link gives 404 | Missing single-page-app rewrite to `index.html` |
| Invitation links point at `localhost` | `APP_BASE_URL` is unset or wrong on the API |
| Registration fails with a transaction error | MongoDB does not support transactions. Use Atlas or a replica set |
| API cannot reach MongoDB | Atlas IP allowlist, wrong `MONGO_URI`, or the DNS override in `connect_db.js` is blocked |
| Uploaded files disappear after a redeploy, or return "File no longer exists on server" | Ephemeral disk or a changed path. Use a persistent volume mounted at `server/uploads/` |
| Run Code or Visualize fails only in production | `PISTON_API_URL` not set, Piston not reachable from the API host, or runtimes not installed. See [[Code Execution and Visualizer]] |
| Feedback emails are not sent | Missing `RESEND_API_KEY` or `EMAIL_FROM`, or the sending domain is not verified. The review still saves, only the email fails |
