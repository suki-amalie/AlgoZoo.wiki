# Roles and Workflows

AlgoZoo has three roles: **admin**, **trainer** and **student**. Each role sees its own set of pages (`/admin/...`, `/trainer/...`, `/student/...`), and the API enforces the same limits on the server. This page describes what each role does, how the pieces connect, and the rules the app enforces.

## The big picture

```mermaid
sequenceDiagram
    actor Admin
    actor Trainer
    actor Student
    participant App as AlgoZoo
    Admin->>App: Create a class, generate invite links
    Admin-->>Trainer: Trainer invite link
    Admin-->>Student: Student invite link
    Trainer->>App: Assign a problem (optional deadline)
    App-->>Student: Notification: new assignment
    Student->>App: Write, run, visualize, submit
    App-->>Trainer: Notification: new submission
    Trainer->>App: Review with feedback
    App-->>Student: Notification and email: graded
```

Everything revolves around **classes**. A class has trainers and students (both are class members), a set of assigned problems, and the submissions students make for them.

## Who can do what

| Action | Admin | Trainer | Student |
| --- | :---: | :---: | :---: |
| Create and edit classes, activate or deactivate them | Yes | | |
| Generate student and trainer invite links | Yes | | |
| See all users, activate or deactivate accounts | Yes | | |
| Remove a trainer or student from a class | Yes | | |
| Admin dashboard (progress across classes) | Yes | | |
| See classes | All classes | Own classes | Enrolled classes |
| Browse the problem bank | Yes | Yes | |
| Create, edit and delete problems | | Yes | |
| Assign a problem to a class or remove it | | Yes (own class) | |
| See submissions and review them | | Yes (own classes) | |
| Open assigned problems and submit solutions | | | Yes (enrolled) |
| Run code and Visualize | Yes | Yes | Yes |
| Notifications and Settings (theme) | Yes | Yes | Yes |

"Own class" means the trainer is a member of that class. A trainer cannot assign problems to, or review submissions from, a class they do not belong to.

## Getting into the system

There is no public sign-up. Every account is created through an **invitation link** that an admin generates for one class.

1. The admin opens a class and generates a **student** or **trainer** link. It looks like `https://<client>/register?token=...&role=student`.
2. The link is valid for 2 days by default, and the class must be active.
3. The invitee opens it and either **registers** (full name, email, password of at least 6 characters) or, if they already have an account, **logs in** with the invite token to be added to this class as well.
4. Their role comes from the token, not from anything they type. A student link makes a student and a trainer link makes a trainer. An existing account can only join through a link that matches its role.
5. Every admin gets a "New member joined" notification.

Things to know about invite links:

- A class has **one active link per role**. Generating a new student link replaces the previous one, so the old link stops working.
- The first admin cannot be created this way. See [[Getting Started]] for how to add one directly in the database.

## Admin

Admins manage the organization. They do not assign problems or review work.

- **Classes.** Create a class (name and description), edit it, and switch it active or inactive. An inactive class has an `archivedAt` date.
- **Members.** Open a class to see its trainers and students, generate invite links, and remove members. Removing someone only removes their membership; their past submissions are kept.
- **Users.** List students, trainers and admins and activate or deactivate individual accounts. A deactivated user cannot log in and is rejected on every request.
- **Dashboard.** Metrics for all classes, or scoped to one:
  - Number of classes and students, active versus inactive.
  - **Class progress** = submissions / (assigned problems x students in the class).
  - **Student progress** = a student's submissions / problems assigned to their class.
  - **Subject overview** = progress per problem type (`DSA`, `OS`, `DB`, `OTHER`).

> **Deactivating a class also deactivates every student in it.** It works at the account level, so a student who belongs to several classes loses access to all of them. Reactivating the class sets its students active again, including any who had been deactivated on their own.

## Trainer

Trainers build the curriculum and give feedback. Their pages only show classes they belong to.

**1. Build the problem bank.** Create problems with a title (unique), description, type and optional difficulty and URL.

| Field | Values |
| --- | --- |
| Type | `DSA`, `OS`, `DB`, `OTHER` |
| Difficulty | `Easy`, `Medium`, `Hard` or empty |
| URL | Optional link to an external problem (unique) |

A problem **cannot be deleted** once any student has submitted work for it.

**2. Assign problems to a class.** Pick a problem from the bank and an optional **deadline**. A problem can be assigned to a given class only once. All students in the class get a "New assignment" notification. An assignment can be **removed** only while nobody has submitted.

**3. Review submissions.** The trainer dashboard shows how many classes and problems the trainer has and how many submissions await review. Open the submissions queue (filter by student, problem, status or type), then open one to see everything the student submitted: text, code, images and PDFs (previewed inline). Writing **feedback** (required) marks the submission **Reviewed**, records who reviewed it and when, and:

- creates an in-app **notification** for the student, and
- sends the student an **email** with the feedback.

The API does not stop a trainer from reviewing the same submission again. A second review overwrites the feedback and notifies the student again.

## Student

Students work through assigned problems and see feedback.

**1. Find work.** The dashboard for a class shows counts (assigned, submitted, reviewed, pending) and the next five deadlines for unsubmitted problems, soonest first, with days left or "Overdue". The problem list shows each problem with its type, difficulty, deadline and status.

**2. Solve in the workspace.** Opening a problem shows the description and a submission builder made of **blocks**:

- **Code:** DSA problems only: a Monaco editor with a language picker, with **Run** and **Visualize** (see [[Code Execution and Visualizer]]).
- **Text:** a rich-text editor (bold, italic, underline, lists, size, colour, tables).
- **Image or file:** PNG, JPG, JPEG, GIF or PDF, up to 10 MB each.

**3. Submit.** A student submits **once per problem**. There are no resubmissions, and a second attempt is rejected. The rules that decide whether a submission is accepted:

| Problem type | Required |
| --- | --- |
| `DSA` | At least one **code or text** block **and** at least one **image or file** block (proof, such as a screenshot of the accepted solution) |
| `OS`, `DB`, `OTHER` | At least one block of any kind |

**4. Deadlines.** A submission after the deadline is still **accepted** but flagged **Late**. Trainers get a "Late submission" notification instead of "New submission".

**5. See feedback.** The submissions list (filterable by class and status) and the submission page show the status, the trainer's feedback, who reviewed it, and when.

## Submission lifecycle

```mermaid
stateDiagram-v2
    [*] --> NotSubmitted: problem assigned
    NotSubmitted --> Pending: submitted on time
    NotSubmitted --> Late: submitted after deadline
    Pending --> Reviewed: trainer gives feedback
    Late --> Reviewed: trainer gives feedback
    Reviewed --> [*]
```

| Status shown | Meaning |
| --- | --- |
| *(none)* | The student has not submitted yet |
| **Pending** | Submitted on time, waiting for a trainer |
| **Late** | Submitted after the deadline, waiting for a trainer |
| **Reviewed** | A trainer has given feedback. This takes priority, so a late submission that has been reviewed shows as Reviewed (it stays flagged as late in the data) |

## Notifications

In-app notifications appear in the bell menu and on the Notifications page. Each one links to the relevant page.

| Event | Who is notified | Also emailed |
| --- | --- | --- |
| A trainer assigns a problem | Every student in that class | No |
| A student submits (title is "Late submission" if late) | Every trainer in that class | No |
| A trainer reviews a submission | The student | **Yes** |
| Someone joins through an invite link | Every admin | No |

Notifications are best-effort: if creating one fails, the action that triggered it still succeeds.

## Other things worth knowing

- **Themes.** Every user can pick Light, Dark or Pride in Settings.
- **File access.** Any logged-in user who has a file's id can fetch that file. Access is not restricted to the class it belongs to, so treat file links as private.
- **Admins and problems.** Admins can browse the problem bank through the API but cannot create or change problems, and the admin Problems page in the client is currently just a placeholder.
- **Rules are enforced twice.** The client hides what a role cannot do, but the API is the real check. Every route requires login and the matching role, and trainer and student routes also verify class membership.
