# AlgoZoo

AlgoZoo is a learning platform for data structures and algorithms. Trainers create classes and assign problems, and students write, run and visualize their solutions, then submit them for review and feedback.

## What you can do

- **Trainers** create classes, assign problems with deadlines, review submissions and leave feedback (students are notified in-app and by email).
- **Students** join a class, open a problem workspace, write code in a Monaco editor, run it in a sandbox, step through it with the visualizer, add notes with rich text, attach files, and submit.
- **Admins** invite users and manage classes, trainers and problems.

## Key features

- **Sandboxed Run Code**: code runs in an isolated [Piston](https://github.com/engineer-man/piston) runtime, never on the app server.
- **Step-by-step visualizer**: see call frames and heap objects (lists, dicts, sets, objects) change line by line. Supports Python, JavaScript and C++.
- **Rich submissions**: code blocks, formatted text (bold, lists, colour, tables), images and PDFs with inline preview.
- **Feedback loop**: grades, trainer feedback, in-app notifications and email.
- **Themes**: Light, Dark and Pride.

## Tech stack

| Layer | Technology |
| --- | --- |
| Client | React, TypeScript, Vite, Tailwind CSS, Monaco Editor |
| Server | Node.js, Express |
| Database | MongoDB (Mongoose) |
| Code execution | Piston (Docker) with custom tracers for Python, JavaScript and C++ |
| Email | Resend |

## Wiki contents

- [[Getting Started]]: clone, install, configure environment variables and run locally
- [[Architecture]]: how the client, server, database and Piston fit together
- [[Code Execution and Visualizer]]: Piston setup, the tracers, the trace format and known limits
- [[Deployment]]: hosting client and server on separate domains, and the production checklist
- [[Roles and Workflows]]: what admins, trainers and students do
- [[Contributing]]: branches, pull requests and commit conventions
- [[Troubleshooting]]: common problems and fixes

## Repository

- `client/`: React app
- `server/`: Express API, Piston config (`server/piston/`) and tracer validation scripts (`server/scripts/`)