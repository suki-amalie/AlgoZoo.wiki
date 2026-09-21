# Troubleshooting

Start here when something does not work. This page has a quick finder, a set of fixes for problems that are not covered elsewhere (accounts, invite links, submissions, email), and links to the detailed tables on the other pages.

## Quick finder

| What you see | Go to |
| --- | --- |
| The app will not install or start | [Getting Started, common problems](Getting-Started#common-problems) |
| "User not found" or a server error on login | [Login and accounts](#login-and-accounts) |
| CORS errors in the browser console | [Deployment, section 8](Deployment#8-troubleshooting) |
| Login works but the next request returns 401 | [Deployment, section 8](Deployment#8-troubleshooting) |
| Refreshing a page or opening a deep link gives a 404 | [Deployment, section 8](Deployment#8-troubleshooting) |
| Run Code or Visualize fails | [Code Execution and Visualizer, section 10](Code-Execution-and-Visualizer#10-troubleshooting) |
| An invitation link does not work | [Invite links](#invite-links) |
| A submission or upload is rejected | [Submissions and files](#submissions-and-files) |
| A trainer cannot review, assign or delete | [Problems, assignments and reviews](#problems-assignments-and-reviews) |
| Feedback emails do not arrive | [Email](#email) |

## Before you dig in

Three checks solve a large share of problems:

1. **Read the backend terminal.** The server prints the real error. The message the browser shows is often generic.
2. **Open the browser's Network tab.** Find the failing request and look at its status code and response body. A `401` means not logged in, a `403` means logged in with the wrong role, a `409` means a conflict such as a second submission, and a `5xx` means the server failed.
3. **Restart after editing `.env`.** The server reads environment variables only at startup, and the client reads `VITE_` variables only when it is built.

## Login and accounts

| Symptom | Likely cause and fix |
| --- | --- |
| "User not found" | The email must match exactly. Check that `MONGO_URI` points at the database you expect. |
| Server error on login | Check that both JWT secrets are set, that MongoDB is reachable, and read the backend output. |
| Login succeeds but you are logged out on the next request | The auth cookies are not being stored or sent. See [Deployment, section 8](Deployment#8-troubleshooting). |
| You cannot create the first admin from the app | There is no public admin sign-up. The first admin has to be created directly in the database. See [[Getting Started]]. |
| Registration fails with a duplicate-key error on `username` | An old unique `username_1` index from an earlier schema may still be in MongoDB. Remove that index and try again. |
| Registration fails with a transaction error | MongoDB is running without transaction support. Use Atlas or a replica set. |
| A student can no longer log in or use the app | Their class may have been deactivated. Deactivating a class also deactivates its students across their whole account. An admin should check the class status. |

## Invite links

Registration is by invite link only. See [[Roles and Workflows]] for the full flow.

| Symptom | Likely cause and fix |
| --- | --- |
| "Invalid" or "expired" link | Links last 2 days by default. Ask an admin for a new one. |
| The link no longer works after a new one was made | Only one link is active per role per class, so creating a new link replaces the old one. |
| The link is rejected for a class | The class must be active. Reactivate it first. |
| The link opens `localhost` | `APP_BASE_URL` is unset or wrong on the API. Fix it and restart the server. |
| The person already has an account | They should log in through the invite link instead of registering again. The link adds them to the class. |
| The new user has the wrong role | The role comes from the link, not from the form. Generate the link for the correct role. |

## Submissions and files

| Symptom | Likely cause and fix |
| --- | --- |
| "Already submitted" (a `409` response) | A student can submit once per problem. Resubmitting is rejected. |
| A DSA submission is rejected | DSA needs at least one code or text block **and** at least one image or file block as proof. |
| An upload is rejected | Only PNG, JPG, JPEG, GIF and PDF are accepted, up to 10 MB each. |
| An attachment returns a 404 ("File no longer exists on server") | Uploads are stored on the API server's disk. If the disk was reset or the app was moved, the files are gone. See [[Deployment]] for persistent storage. |
| A submission is marked Late | Late submissions are accepted but flagged. The trainer sees this. |

## Problems, assignments and reviews

| Symptom | Likely cause and fix |
| --- | --- |
| A problem cannot be deleted | Problems that already have submissions cannot be deleted. |
| A problem cannot be assigned again | A problem can be assigned to a class only once. Use the existing assignment. |
| An assignment cannot be removed | It can only be removed while it has no submissions. |
| A review will not save | Feedback text is required to mark a submission Reviewed. |
| A student does not see a new problem | Check that the problem was assigned to that student's class and that the class is active. |
| Someone can open a page they should not | Route access is enforced by the API. If a role can call an endpoint it should not, that is a server-side bug. Report it. |

## Email

| Symptom | Likely cause and fix |
| --- | --- |
| Students do not receive feedback emails | Check that `RESEND_API_KEY` and `EMAIL_FROM` are set on the server and that the sender address is allowed by your Resend account. Restart after changing them. |
| Emails arrive in spam | Verify your sending domain in Resend. |
| Notifications appear in the app but not by email | In-app notifications and emails are separate, so a missing email points at the email settings rather than the notification system. |

## Database connection

| Symptom | Likely cause and fix |
| --- | --- |
| The server cannot reach MongoDB | For Atlas, add your IP (or the host's) to the allowlist and check the `MONGO_URI` credentials. |
| The address cannot be resolved (`mongodb+srv`) | The server forces public DNS resolvers (1.1.1.1 and 8.8.8.8). A network that blocks them can break Atlas lookups. |

## Run Code and Visualize

The most common causes are Piston not running, `PISTON_API_URL` unset, or a missing language runtime. The symptom table in [Code Execution and Visualizer, section 10](Code-Execution-and-Visualizer#10-troubleshooting) covers Piston output limits, C++ timeouts and the `502` tracer errors. Remember the visualizer limits: code up to 20,000 characters, stdin up to 5,000 characters, and a capped number of steps (500 for Python and JavaScript, 300 for C++).

To see which runtimes Piston has installed:

```bash
curl http://localhost:2000/api/v2/runtimes
```

## Still stuck?

Open an issue with the steps to reproduce, what you expected, what happened, your role and browser, the failing request's status code from the Network tab, and the relevant backend log lines. Remove secrets and passwords from anything you paste. See [[Contributing]] for how to report and fix problems.
