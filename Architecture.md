# Architecture

AlgoZoo is a two-part web application: a React single-page app talks to an Express JSON API, which stores data in MongoDB and hands untrusted student code to a separate Piston sandbox.

## System overview

```mermaid
flowchart LR
    Browser["Browser<br/>React + Vite SPA"] -->|"HTTPS + cookies<br/>/api/*"| API["Express API<br/>Node.js"]
    API -->|Mongoose| DB[("MongoDB")]
    API -->|"HTTP<br/>/execute"| Piston["Piston sandbox<br/>Docker + gdb"]
    API -->|Resend| Email["Email<br/>feedback notices"]
    API --> Disk[("server/uploads<br/>images and PDFs")]
```

| Part | Where | Responsibility |
| --- | --- | --- |
| Client | `client/` | UI, routing by role, code editor, trace visualizer |
| API | `server/src/` | Auth, role checks, business rules, persistence, orchestration of code execution |
| MongoDB | external | Users, classes, problems, submissions, notifications, file metadata |
| Piston | `server/piston/` | Runs student code in an isolated sandbox. The API server never executes student code itself |
| Email | Resend | Emails a student when a trainer reviews their submission |

## Client (`client/`)

React 19, TypeScript, Vite, Tailwind CSS, React Router and Monaco Editor.

```text
client/src/
├── pages/        Route-level screens: auth/, student/, trainer/, admin/
├── components/   layout/ (sidebar, header), ui/ (shared widgets), problem/ (TraceVisualizer)
├── services/     One module per backend area; all HTTP goes through api.ts
├── hooks/        Reusable loading/error state (useAuth, useAdminClasses, ...)
├── context/      AuthContext, NotificationContext, ThemeContext
├── types/        TypeScript models of API payloads
└── utils/        sanitizeHtml (DOMPurify allow-list for rich text)
```

**Data flow rule:** pages call hooks or services, services call `api.ts`, and `api.ts` is the only place that uses `fetch`. Backend field names (`_id`, `fullname`, `class_id`) are normalised in the service layer, not in pages. `api.ts` reads `VITE_API_URL` (default `http://localhost:3000`), appends `/api`, and always sends cookies (`credentials: 'include'`).

**Routing:** public routes are `/login` and `/register`. Everything else sits behind `RequireAuth`, which redirects to `/login` when there is no user. Routes are namespaced by role (`/student/...`, `/trainer/...`, `/admin/...`), with `/notifications` and `/settings` shared by all roles.

**Providers** wrap the app in this order: Theme, Auth, Notification, Router.

## Server (`server/`)

Node.js and Express 5 with Mongoose. `server/src/server.js` starts the app defined in `server/src/app/index.js`.

```text
server/src/
├── app/           Express app: CORS, cookie/body parsing, route mounting
├── routes/        URL to controller mapping, with auth middleware attached
├── middlewares/   authMiddleware (JWT + role checks), fileMiddlewares (multer), validateObjectId
├── controllers/   Request handling and business logic, one file per area
├── models/        Mongoose schemas
├── utils/         Piston client, tracers, email, notifications, cookies, dates
├── config/        env.js and the MongoDB connection
└── validators/    Input validation helpers
```

Every route is mounted under `/api`: auth, admin, trainer, problem bank, classes, `/student`, `/execution`, notifications, and file upload (`/api/files`).

### Authentication and roles

- Login sets two **HttpOnly cookies**: a short-lived `accessToken` and a longer-lived `refreshToken` (JWTs).
- `isAuthenticatedUser` verifies the access token. If it is missing or expired, it transparently issues a new one from a valid refresh token. If the refresh token is also invalid, the user must log in again. Deactivated users (`isActive: false`) are rejected.
- Role guards run after authentication: `verifyAdmin`, `verifyTrainer`, `verifyTrainerOrAdmin`, `verifyStudent`.
- Cookie options depend on `NODE_ENV`: in production they are `SameSite=None; Secure` so a client and server on different domains can share the session. Locally they are `Lax` and non-secure.
- Registration is invite-only. An admin generates a role-specific token on a class; the invite link opens `/register?token=...`.

## Data model

```mermaid
erDiagram
    USER ||--o{ CLASSMEMBER : "joins"
    CLASSROOM ||--o{ CLASSMEMBER : "has"
    CLASSROOM ||--o{ CLASSPROBLEM : "is assigned"
    PROBLEM ||--o{ CLASSPROBLEM : "assigned as"
    CLASSPROBLEM ||--o{ SUBMISSION : "receives"
    USER ||--o{ SUBMISSION : "submits"
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ FILE : "uploads"
    SUBMISSION }o--o{ FILE : "attaches"
```

In the diagram, CLASSROOM is the **Class** model (`Class` is a reserved word in Mermaid).

| Model | Key fields |
| --- | --- |
| **User** | `fullname`, unique `email`, hashed `password` (bcrypt, `select: false`), `role` (`student`, `trainer`, `admin`), `isActive` |
| **Class** | `name`, `description`, `isActive`, `archivedAt`, and separate student and trainer invite tokens with expiry dates |
| **ClassMember** | `classId` and `userId`, unique together. This is how both students and trainers belong to a class |
| **Problem** | Problem bank entry: unique `title`, `problemType` (`OS`, `DB`, `DSA`, `OTHER`), optional `difficulty`, optional unique `problemUrl`, `createdBy` |
| **ClassProblem** | A problem assigned to a class, with `assigned_by` and an optional `deadline`. A problem can be assigned to a class only once |
| **Submission** | `class_problem_id`, `student_id`, an ordered list of `content_blocks`, `is_late`, `status`, `feedback`, `reviewed_by`, `reviewed_at` |
| **Notification** | `recipient_id`, `type`, `title`, `message`, `linkTo`, `isRead` |
| **File** | Upload metadata: original and stored name, MIME type, size, path, `uploaded_by` |

**Submissions use content blocks.** Each block has a `type` (`text`, `code`, `image` or `file`) plus `content`, `language`, or a `file_id` and `filename`. This lets one submission mix an explanation, code, and attachments. DSA problems require a code or text block **and** an image or file block as proof.

## Code execution and the visualizer

Student code is never run on the API server. The flow for **Run Code** and **Visualize** is:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Express API
    participant P as Piston sandbox
    C->>A: POST /api/execution/run or /trace (code, language)
    A->>A: Authenticate, check size limits
    Note over A: For /trace, wrap the code in a language-specific tracer harness
    A->>P: POST /execute (language, version, files, stdin)
    P-->>A: stdout, stderr, exit code
    A-->>C: Result, or parsed trace JSON
    Note over C: TraceVisualizer replays the steps as frames and heap boxes
```

- `utils/piston.js` resolves a friendly language name (for example `C++`) to an installed Piston runtime and version, caches the runtime list for an hour, and calls `/execute`.
- **Run Code** sends the student's code as-is. **Visualize** wraps it in a harness (`pythonTracer.js`, `jsTracer.js`, `cppTracer.js`) that records one step per executed line, then prints the whole trace as JSON, which the API parses and returns.
- C++ has no runtime introspection, so its harness drives **gdb** inside the Piston container. That is why the Piston image is custom-built (`server/piston/Dockerfile`).
- Limits (code length, stdin length, output size, CPU and wall time) exist at both the API and Piston level. See [[Code Execution and Visualizer]].

## Files and attachments

`POST /api/files` accepts an authenticated multipart upload (PNG, JPG, JPEG, GIF, PDF; max 10 MB). Multer checks the extension and MIME type, stores the file on the server's disk under `server/uploads/` with a random name, and saves metadata in the **File** collection. The response contains a `file_id` that a submission block references. Because files live on local disk, a host with an ephemeral filesystem will lose them unless you mount persistent storage.

## Notifications and email

Two independent channels fire when a trainer reviews a submission:

- **In-app:** `utils/notify.js` writes a **Notification** document (types: `ASSIGNMENT_ASSIGNED`, `GRADE_RELEASED`, `SUBMISSION_CREATED`, `USER_REGISTERED`). It is deliberately fire-and-forget, so a failure to notify never fails the main request. The client reads them through `/api/notifications`.
- **Email:** `utils/sendEmail.js` sends an HTML email through Resend. It runs in the background (the request does not wait for it) and only logs on failure.

## Deployment shape

The client is a static SPA (`client/vercel.json` rewrites all paths to `index.html`). The API is a separate Node service, CORS-allowed for `APP_BASE_URL`, binding to `process.env.PORT` when a host provides one. Piston runs as its own privileged Docker container. See [[Deployment]].

## Design decisions worth knowing

- **Separate client and API**, connected only by HTTP and cookies, so each can be hosted and scaled independently.
- **Sandbox outside the app process.** Running student code in Piston keeps arbitrary code away from the API server and the database credentials.
- **Cookies, not localStorage, for tokens.** HttpOnly cookies keep tokens out of reach of page JavaScript.
- **Backend is the source of truth.** The frontend shapes data at the service boundary rather than inventing its own models or using mock data.
- **Side effects must not break requests.** Notifications and emails are best-effort.
