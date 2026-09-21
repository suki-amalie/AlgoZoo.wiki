# Contributing

This page describes how changes get into [AlgoZoo](https://github.com/suki-amalie/AlgoZoo): how to set up your copy, how to name branches and commits, what to check before opening a pull request, and how reviews and merges work. Set up the app itself first with [[Getting Started]].

## Workflow at a glance

```mermaid
flowchart LR
    I[Issue] --> B[Branch<br/>42-short-name]
    B --> C[Commits<br/>feat / fix / chore]
    C --> K[Local checks]
    K --> P[Pull request]
    P --> R[Review]
    R --> M[Merge]
```

The team works from numbered issues. Each piece of work gets a branch named after its issue, and a pull request (PR) brings that branch into the shared code.

## 1. Set up your copy

Contributors work either directly on branches in `suki-amalie/AlgoZoo` or from their own fork. Recent history contains both. If you use a fork:

```bash
# after forking suki-amalie/AlgoZoo on GitHub
git clone https://github.com/<your-username>/AlgoZoo.git
cd AlgoZoo
git remote add upstream https://github.com/suki-amalie/AlgoZoo.git
git fetch upstream
```

Keep your fork current before you start new work:

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

## 2. Branch naming

Branches are named **`<issue-number>-<short-kebab-case-description>`**. Existing examples:

| Branch | Purpose |
| --- | --- |
| `31-student` | Student pages |
| `34-admin` | Admin features |
| `54-send-email-notification` | Feedback emails |
| `60-login-via-link-enroll-user-to-class` | Enrolling through an invite link |
| `64-fix-sandbox` | Sandboxed execution and the step visualizer |

Create one branch per issue and keep it focused. If there is no issue yet, open one first so the number can be used.

```bash
git checkout -b 70-fix-login-redirect upstream/main
```

## 3. Commit messages

Commits follow the **Conventional Commits** style, with an optional scope naming the area of the app:

```
<type>(<scope>): <short summary in lower case>
```

| Type | Use for |
| --- | --- |
| `feat` | A new feature or behaviour |
| `fix` | A bug fix |
| `chore` | Maintenance such as dependencies, config or clean-up |
| `style` | Formatting or visual changes with no logic change |
| `ci` | GitHub Actions and other automation |
| `test` | Tests and validation scripts |

Examples from the project history:

- `feat(student): rich-text formatting toolbar for non-DSA solution text blocks`
- `fix(student): monaco code editor, full-width solution box, and inline attachment previews`
- `fix(notification): GRADE_RELEASED linkTo pointed to the wrong page`
- `feat(notification): send email to student when trainer reviews`

Common scopes are `student`, `trainer`, `admin`, `notification` and `frontend`. Write one logical change per commit, and avoid messages such as "WIP" or "update" on anything that will be merged.

## 4. Before you open a pull request

Run the checks for the part of the app you changed.

| Area | Command | Notes |
| --- | --- | --- |
| Client | `cd client && npm run lint` | Runs oxlint |
| Client | `cd client && npm run build` | Runs `tsc -b` then `vite build`, so it catches type errors |
| Server | `cd server && npm run dev` | There is no automated test suite (`npm test` is a placeholder), so exercise your endpoints by hand |
| Code tracers | `cd server && node scripts/validate-tracer.js` | Needs Piston running and `PISTON_API_URL` set. See [[Code Execution and Visualizer]] |

Also check the following:

- **Roles are enforced on the server.** Hiding a button in the client is not access control. New routes need the same auth and role checks as the existing ones (see [[Roles and Workflows]]).
- **The trace format is a contract.** If you change the JSON produced by a tracer, update `client/src/types/execution.ts` and the visualizer together.
- **New environment variables are documented.** Add them to the `.env` sample in [[Getting Started]] and mention them in the PR.
- **No secrets or uploads are committed.** Keep `.env` files, API keys and anything under `server/uploads/` out of your commits.

### Tracer validation in CI

The **Validate Python Tracer** workflow (`.github/workflows/validate-tracer.yml`) starts a self-hosted Piston, installs Python 3.12 and runs `validate-tracer.js`. It only runs on demand: open the **Actions** tab, choose the workflow and click **Run workflow**. It installs only the Python runtime, so the JavaScript and C++ cases are best checked on your own machine.

## 5. Opening a pull request

Push your branch and open the PR on GitHub.

- **Title:** short and in the same style as a commit, for example `feat(student): monaco editor and rich-text solution box`.
- **Base branch:** open the PR against the branch your work belongs to. Feature work has been merged into `main` (for example #67, which merged `64-fix-sandbox`), and follow-up fixes from forks have been sent to the feature branch first (for example #68 to #72 into `64-fix-sandbox`). If you are unsure, ask in the issue.
- **Description:** say what changed and why, link the issue (`Refs #64` or `Closes #64`), and list anything that must happen before or after merging, such as new environment variables, a service to restart or data to migrate.
- **Screenshots:** include before and after images for any visible UI change.
- **Size:** keep it reviewable. Split unrelated changes into separate PRs.

## 6. Review and merge

1. A teammate reviews the PR and may request changes. Push more commits to the same branch and they appear in the PR automatically.
2. Once it is approved, a maintainer merges it. Merges use a **merge commit**, so history shows entries such as `Merge pull request #67 from suki-amalie/64-fix-sandbox`.
3. Optionally delete your branch after it is merged (the upstream repository still keeps many old branches), and sync your fork again before starting the next issue.

The `main` branch is not protected by GitHub rules, so nothing stops a direct push. Please still go through a PR so that every change is reviewed.

## Where to make changes

| If you are changing | Look in | Read first |
| --- | --- | --- |
| A page or component | `client/src/pages/student`, `trainer` or `admin` | [[Architecture]] |
| An API endpoint | `server/src/routes` and `server/src/controllers` | [[Architecture]], [[Roles and Workflows]] |
| A database model | `server/src/models` | [[Architecture]] |
| Run or Visualize behaviour | `server/src/utils` tracers and `client/src/types/execution.ts` | [[Code Execution and Visualizer]] |
| Hosting or environment settings | `server/piston`, `client/vercel.json` | [[Deployment]] |

## Reporting problems

Open a GitHub issue with the steps to reproduce, what you expected, what happened, and your role and browser. For anything that looks like a setup problem, check [[Troubleshooting]] first.

## Keeping this wiki up to date

If your change alters setup, configuration, roles or the deployment steps, update the matching wiki page in the same PR as the code. Stale instructions cost the next contributor more time than the missing feature would have.
