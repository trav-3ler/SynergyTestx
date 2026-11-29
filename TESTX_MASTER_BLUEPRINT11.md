# TestX: Institute Proposal and Final Blueprint

TestX is a web app where one institute’s students practise questions and take timed tests, educators manage the question bank and tests, and admins run everything. It runs on one small server for about ₹3,500–8,000 a month. A pilot with real students is possible about 19 weeks after work starts, and the full build takes about 32 weeks part-time.

**Document parts**

- Part A: Overview (product, users, screens list, rules, milestones, risks)
- Part B: Screens (wireframes)
- Part C: Timeline and Budget
- Part D: Engineering blueprint

> **Status:** Planning / pre-development. Fresh codebase. Figures marked "estimate" are rough planning numbers; check current provider prices. This document is not legal advice.

---

# PART A: OVERVIEW

## A1. What TestX is

**Practice. Test. Analyse. Improve.** TestX combines the independent practice of an exam-prep app with the control an institute needs: assigned tests, scheduled exams, approvals and reports. It takes inspiration from the MARKS practice experience, but uses its own design, code and content.

- Built for **one institute**, not as a public multi-institute service.
- A **responsive web app**: one site that works on phones, tablets and desktops. No native app in the first versions.
- English at launch.
- Two student modes: **self-practice** (any time, any chapter) and **institute-assigned** (daily practice, weekly tests, mock exams).
- Design targets: 2,000 registered students and 500 taking a test at the same moment, with a growth path to 5,000 and 1,000.

## A2. Who uses it

| Role | What they do | What they get |
| --- | --- | --- |
| Student | Signs in, practises by chapter, takes assigned tests, reviews mistakes | Instant feedback, solutions, progress and weak-topic tracking, optional leaderboard |
| Educator | Writes questions, builds tests, assigns daily practice | A question bank, quick test creation, group results |
| Admin | Invites users, approves content, publishes tests | Dashboards, reports, audit log, control over every release |

## A3. What the app is like

- One site with three portals. The portal a person sees depends on their role after sign-in.
- On phones: a bottom bar with Home, Practice, Tests and Profile. On desktop: a left sidebar.
- Big touch targets, readable question text, and diagrams that can be zoomed.
- The exam screen shows the timer, question and question palette, and nothing else that distracts.
- Answers save automatically. A refresh or a short network drop does not lose work.
- Light theme at launch. Dark mode is a later nice-to-have.
- Sign-in is invite-only: Google and mobile number with password. No SMS.

## A4. A typical day

**Student**

1. Signs in and lands on Home: today’s practice and the next test.
2. Practises a chapter: picks exam, subject, chapter, topic and difficulty, answers, reads the solution, bookmarks hard questions.
3. Takes a scheduled test: reads the instructions, starts, answers with the timer running, submits (or the test submits itself at time-up).
4. Opens the result once released: score, accuracy, subject and topic breakdown, review of every question.
5. Follows the practice suggestions for weak topics.

**Educator and admin**

1. The educator adds questions by hand or from an Excel/CSV file.
2. The admin approves them. Only approved questions can go into a test.
3. The educator builds a test by picking questions or by filters with random selection, then sets the schedule and audience.
4. The admin publishes it. Students are notified in the app and by email.
5. Both watch participation, then review results and rankings.

## A5. Screens at a glance

| Portal | Screen | What it does | Milestone |
| --- | --- | --- | --- |
| Student | Sign-in | Google or mobile + password | M1 |
| Student | Home | Today’s practice, next test, progress | M1 basic, M2 full |
| Student | Test list and instructions | Upcoming, live and past tests; rules before start | M1 |
| Student | Exam | Timer, question, palette, autosave, submit | M1 |
| Student | Result and review | Score, breakdown, answers and solutions | M1 |
| Student | Practice setup | Filters by exam, subject, chapter, topic, difficulty, type | M2 |
| Student | Practice question | Answer, see the solution, bookmark | M2 |
| Student | Bookmarks and history | Saved questions, past practice, wrong and skipped | M2 |
| Student | Analytics | Subject, chapter, topic, difficulty and time analysis | M2 |
| Student | Leaderboard | Test-wise first, then weekly and overall | M2 |
| Student | Notifications and profile | Alerts, name, class, target exam, city | M1 profile, M2 alerts |
| Educator | Question list and editor | Create and edit questions by type | M1 |
| Educator | Bulk import | Excel/CSV upload with a row-by-row error report | M1 |
| Educator | Test builder | Setup, pick questions, review, submit for approval | M1 |
| Educator | Assignments and group results | Daily practice, who has not attempted | M2 |
| Admin | Dashboard | Students, questions, approvals, upcoming tests | M1 basic |
| Admin | Users and taxonomy | Invite users, set roles, manage exams, subjects, chapters, topics | M1 |
| Admin | Approvals | Review questions and tests | M1 |
| Admin | Test scheduling and extend-time tool | Publish, reschedule, add time after an outage | M1 |
| Admin | Reports and exports | Role-based exports, logged | M2 |
| Admin | Audit log and settings | Who did what, platform configuration | M1 |
| Admin | AI jobs | Generation and extraction jobs, spend cap | M3 |

## A6. The smallest details (default rules)

These are the defaults the build will use. The institute can change any of them before the pilot.

| Topic | Default rule |
| --- | --- |
| Test clock | The server decides start and end. The on-screen timer follows the server. |
| Autosave | Changed answers are sent every 20–30 seconds and when the student moves to another question. |
| Refresh or network drop | The test reopens with saved answers. Time keeps running. |
| Two devices | Opening a test on a second device takes over and warns the first. |
| Submit | A confirmation dialog, then submit. The test submits itself when time ends. |
| Late saves | Rejected after a short grace period past the deadline. |
| Marking | Marks and negative marks are set per test and shown on the instructions screen. |
| Multiple-correct questions | All-or-nothing by default. Partial marking can be switched on per test. |
| Attempts | One attempt per test by default. An educator can allow more. |
| Question order | Shuffled per student with a saved seed, so a refresh keeps the same order. |
| Answer keys | Never sent to the browser before release. Release: immediately, after the window closes, or at a set time. |
| Practice mode | The correct answer and solution show after the student answers. |
| Leaderboard | Students appear only if they opt in, under a display name. Admins can switch it off. |
| Percentile | Shown only when the comparison group has a minimum size (for example 20). |
| Notifications | In the app and by email. No SMS. |
| Password rules | At least 8 characters, a lockout after repeated failures, resets by emailed link or by an admin. |
| Sessions | About 30 days on a trusted device. |
| Approvals | Imported and AI questions wait for admin approval. Educators cannot publish tests alone. |
| Deleted students | An admin reviews each request. The profile is anonymised, and score statistics stay. |
| Exports | Admins only (educators limited), and every export is logged. |

## A7. What each milestone delivers

| Milestone | Week | Done when |
| --- | --- | --- |
| M1 Pilot | 19 | 30–50 students take real timed tests. A load test with 500 virtual test takers passes. A backup restore has been tested. |
| M2 Full practice | 28 | Self-practice, bookmarks, assignments, analytics, rankings, and all eight question types. |
| M3 AI and polish | 32 | AI generation and extraction with human approval, installable web app (PWA), payments only if the institute needs them. |

## A8. Risks and how they are handled

| Risk | Why it matters | Plan |
| --- | --- | --- |
| Exam-day load | 500 students start and submit within seconds | Cached answer-free test file, batched saves, load test before the pilot |
| Question rights | Copied previous-year questions can block launch | Start with original questions, check licences before importing anything |
| Student privacy | Many students may be minors | Lawyer review of the privacy notice and consent, minimal data, role-based access |
| Students without a usable email | Google sign-in and email resets need one | Mobile + password fallback and admin password reset |
| Schedule slip | The exam engine and question bank are the hardest parts | A thin working slice by week 5, then a pilot gate at week 19 |
| AI quality | AI questions can be wrong | Human approval is always required, and AI comes last |

## A9. What we need from the institute

1. Confirm that most students have Gmail, and whether many are under 13.
2. Who writes the first questions, and where PYQ content comes from, with licences.
3. Default attempts per test and when solutions are released.
4. How many educators and admins there will be at launch.
5. A pilot batch of 30–50 students and a date window.
6. A lawyer to review the privacy notice and consent wording.
7. Whether online payments are needed at launch. The plan assumes no.
8. Whether to launch with Google sign-in plus password (recommended), or password only and add Google in M2.

## A10. Not in this version

Native Android/iOS apps, multi-institute support, live proctoring or video, SMS login, and online payments (unless requested).

---

# PART B: SCREENS (WIREFRAMES)

These are layout sketches, not screenshots. The app is not built yet, so a real screenshot cannot exist. Each sketch fixes where things sit, so the institute and the developer review the same picture before building. Logo, colours and final styling come later, and any bars or placeholders carry no real data.

## B1. Student on a phone: sign-in, home, practice

A student is two taps from home to practising. Sign-in is invite-only.

```text
 1  SIGN IN                 2  HOME                     3  PRACTICE QUESTION
+----------------------+   +----------------------+    +----------------------+
|        TestX         |   | Hello, Student Alerts|    | Chapter practice     |
| Practise. Test.      |   | +------------------+ |    | Question 1 [Easy][Single]
|  Analyse. Improve.   |   | | Daily practice   | |    | +------------------+ |
|                      |   | |           [Start]| |    | | ======== ======= | |
| [Continue w/ Google] |   | | Assigned by your | |    | | ========= ====== | |
|          or          |   | | educator         | |    | | Question text and| |
| [ Mobile number    ] |   | +------------------+ |    | | diagram          | |
| [ Password         ] |   | +------------------+ |    | +------------------+ |
| [     Sign in      ] |   | | Next test        | |    | [ A  Option text   ] |
|   Forgot password?   |   | | Opens at its     | |    | [*B  Option text   ] |
|                      |   | | start time       | |    | [ C  Option text   ] |
| Invite-only access.  |   | +------------------+ |    | [ D  Option text   ] |
| Your institute       |   | [ Practice streak  ] |    | [Bookmark]  [ Check ]|
|  creates accounts.   |   | Your progress        |    | Solution shows after |
|                      |   |  Subject 1 =====     |    | you answer           |
|                      |   |  Subject 2 ===       |    |                      |
|                      |   |  Subject 3 ======    |    |                      |
|                      |   |----------------------|    |                      |
|                      |   |Home Practice Tests Profile|                      |
+----------------------+   +----------------------+    +----------------------+
```

## B2. Exam screen (desktop)

The timer, question and palette stay in view for the whole test, and answers save automatically. On a phone the palette opens as a drawer from the question number, and the timer stays pinned at the top.

```text
+--------------------------------------------------------------------------+
| Test title            [ Section tabs ]             Time left [ hh:mm:ss ] |
|--------------------------------------------------------------------------|
| Question 1 of N                 Marks and negative marks  | Question palette
| +-----------------------------------------------------+   | [a][a][r][c][ ]
| | ====================================                |   | [ ][a][ ][r][ ]
| | =====================================               |   | [ ][ ][ ][ ][ ]
| | ==============                                      |   | [ ][ ][ ][ ][ ]
| | Question text, formula and diagram                  |   |
| +-----------------------------------------------------+   | [a] Answered
| [ A  Option text                                     ]    | [r] Marked for review
| [*B  Option text                                     ]    | [ ] Not visited
| [ C  Option text                                     ]    | [c] Current question
| [ D  Option text                                     ]    |
|                                                           | [  Submit test  ]
| [Mark for review] [Clear response]         [Save and next]|
+--------------------------------------------------------------------------+
   Answers save automatically every few seconds and survive a refresh
```

## B3. Results and review (desktop)

The result shows where marks were lost, by subject and difficulty, and lets the student review every question once solutions are released. Bars are samples only.

```text
+----------------+ +----------------+ +----------------+ +----------------+
| Score          | | Accuracy       | | Time taken     | | Rank           |
| Marks of total | | Correct of     | | Against the    | | Within the     |
|                | | attempted      | | time limit     | | cohort         |
+----------------+ +----------------+ +----------------+ +----------------+
+-------------------------------------+ +----------------------------------+
| Subject-wise performance            | | Difficulty-wise accuracy         |
|  Subject 1 [==========     ]        | |  Easy   [===============   ]     |
|  Subject 2 [=======        ]        | |  Medium [==========        ]     |
|  Subject 3 [========       ]        | |  Tough  [======            ]     |
+-------------------------------------+ +----------------------------------+
+--------------------------------------------------------------------------+
| Question review                                                          |
| Question          Your answer   Correct answer   Result      Time        |
| ----------------------------------------------------------------------   |
| ==========        ====          ====             ===         ==          |
| ========          ====          ====             ===         ==          |
| Answers and solutions appear only after the release time set for the test|
+--------------------------------------------------------------------------+
```

## B4. Educator test builder (desktop)

Educators can only submit a test. Publishing and scheduling stay with the admin, unless an educator is later given that right.

```text
+-------------------+ +----------------------+ +------------------------+
| 1 Test setup      | | 2 Pick questions     | | 3 Review and publish   |
| [ Title          ]| | [Manual][Random][AI*]| | Selected questions     |
| [ Examination    ]| | [ Subject, chapter ] | |  =========             |
| [ Duration       ]| | [ Topic            ] | |  ===========           |
| [ Marks and neg. ]| | [ Difficulty mix   ] | |  ========              |
| [ Opens, closes  ]| | [ Types and count  ] | |  ==========            |
| [ Solution release]| | Random picks use a   | | Total marks, duration  |
|                   | | saved seed so the    | | [ Preview as student ] |
| Saved as draft    | | test can be audited. | | [Save draft] [Submit]  |
| at every step     | | Only approved        | | Admin approves, then   |
|                   | | questions are listed | | publishes              |
+-------------------+ +----------------------+ +------------------------+
 (* AI tab arrives in milestone 3)

 Test status:  [Draft] -> [Pending approval] -> [Approved] -> [Published] -> [Closed]
 A rejected test goes back to draft with the admin comment.
```

## B5. Admin dashboard (desktop)

Bars and circles stand for numbers the real dashboard will fill in. AI jobs appear only from milestone 3.

```text
+-----------+ +-------------+ +-------------+ +-------------+ +-------------+
| Dashboard | | Registered  | | Active      | | Questions   | | To approve  |
| Students  | | ====        | | ====        | | ====        | | ====        |
| Educators | +-------------+ +-------------+ +-------------+ +-------------+
| Questions | +---------------------------+ +-----------------------------+
| Tests     | | Upcoming tests            | | Needs attention             |
| Reports   | |  ==============           | |  Questions awaiting   (  )  |
| AI jobs   | |  ============             | |  Students w/o attempts(  )  |
| Audit log | |  =============            | |  Deletion requests    (  )  |
| Settings  | | Also shown: students who  | |  AI jobs running      (  )  |
|           | | have not attempted a test | +-----------------------------+
|           | +---------------------------+
|           | +---------------------------------------------------------+
|           | | Recent activity                                         |
|           | |  ==================================      ====           |
|           | |  ===============================         ====           |
|           | | Logins, approvals, exports and role changes: audit log  |
+-----------+ +---------------------------------------------------------+
```

## B6. Other screens in the same style

- **Student:** bookmarks, practice history, analytics, leaderboard, notifications, profile.
- **Educator:** question list and editor, bulk import, assignments, group results.
- **Admin:** users, taxonomy, approvals, reports and exports, audit log, AI jobs, settings.

## B7. Shared building blocks

| Block | Used for |
| --- | --- |
| Cards | Home tiles, stats, test summaries |
| Filter bar | Practice setup, question bank, reports |
| Question palette | Exam navigation and status of each question |
| Status chips | Draft, pending approval, approved, rejected, archived, published, closed |
| Data table with search and export | Users, questions, results |
| Confirm dialog | Submit test, publish, delete request |
| Toast and empty states | Saved, error and no-data messages |

## B8. Design rules

- Touch targets are at least 44 px on phones.
- Question text is at least 16 px, and images and formulas can be zoomed.
- Colour is never the only signal: states also use text or icons.
- The exam screen has no menus except the palette and submit.
- Desktop exam shortcuts: next, previous, mark for review.
- Works from 360 px wide phones upwards.
- Question images are compressed and cached so tests load quickly on mobile data.

---

# PART C: TIMELINE AND BUDGET

The pilot is ready at about week 19 and the full build finishes at week 32, working part-time (about 3–4 hours a day, 5–6 days a week). Running the app costs about ₹3,500–8,000 a month.

## C1. Timeline

Weeks count from the first day of work.

| # | Phase | Weeks | Main deliverables |
| --- | --- | --- | --- |
| 0 | Foundations and admin | 1–2 | Repo, CI, Docker, Postgres, `.env` conventions. Choose an email provider, set up domain email (SPF/DKIM), settle content rights. |
| 1 | Walking skeleton | 3–5 | Password login, one admin, a few hand-entered single-MCQ questions, one timed test, save, submit, result, all deployed on the real server. |
| 2 | Auth and roles | 6–7 | Password hashing, invites and email reset, sessions, profiles, permission checks and tests. |
| 3 | Question bank | 8–11 | Taxonomy, CRUD, versions, four launch types, CSV import, approval workflow. |
| 4 | Test builder | 12–13 | Manual and seeded random selection, scheduling, marking schemes, publish snapshot. |
| 5 | Exam engine hardening | 14–17 | IndexedDB recovery, sweeper, extend-time tool, results, solution release rules. |
| 6 | Load test and pilot | 18–19 | k6 test at 500, fixes, backup restore drill, pilot batch. |
| **M1** | **Pilot-ready** | **19** | Real students can take real tests. |
| 7 | Practice and assignments | 20–23 | Self-practice, bookmarks, assignments, notifications. |
| 8 | Analytics and rankings | 24–26 | Student and admin dashboards, test-wise rankings, privacy settings. |
| 9 | Remaining question types | 27–28 | True/False, Assertion-Reason, Match, Comprehension. |
| **M2** | **Full practice** | **28** | Self-practice and assignments complete. |
| 10 | AI and polish | 29–32 | Generation, extraction, review flow, PWA, optional payments. |
| **M3** | **Complete** | **32** | All planned features. |

| Milestone | Week | If work starts 7 Dec 2026 | What it means |
| --- | --- | --- | --- |
| M1 Pilot-ready | 19 | about mid-April 2027 | 30–50 real students take real tests. The 500-user load test passes. A backup restore is tested. |
| M2 Full practice | 28 | about mid-June 2027 | Self-practice, assignments, analytics, rankings, all question types. |
| M3 AI and polish | 32 | about mid-July 2027 | AI generation and extraction, installable web app, payments if needed. |

The dates are estimates and move with the actual pace. Exam seasons such as JEE Main and NEET affect when students are free for the pilot, so agree the pilot window early. The pilot gate at week 19 is the main checkpoint: the exam engine, backups and the 500-user load test must pass before real students join.

## C2. Monthly running cost

These are rough planning figures. Check current provider prices before committing.

| Item | Per month | Notes |
| --- | --- | --- |
| Server (4 vCPU, 8 GB, Indian region) | ₹2,500–5,000 | One server runs the app, the database and the job worker |
| Object storage and backups | ₹200–800 | Uploads, nightly backups, recovery logs |
| Domain and Cloudflare (free plan) | ₹100–150 | DNS, caching, basic attack protection |
| Email, error monitoring, uptime checks | ₹0 | Free tiers |
| AI API, from M3 | ₹0–2,000 | Monthly spend cap in settings |
| **Total, with a small buffer** | **about ₹3,500–8,000** | Includes occasional exam-day upsizing (about ₹100–500 each) |

First-year running cost is about ₹42,000–96,000. It will be at the low end while few students are active.

## C3. One-time costs

| Item | Cost |
| --- | --- |
| Legal review of the privacy notice and consent wording | Needs a lawyer’s quote |
| Load-test session on a same-size test server | About ₹100–500 of extra server time |
| Question content rights | Depends on the source. Original questions by your educators cost nothing extra. |
| Logo and brand assets | Optional |

## C4. Development effort

The plan is about 600 hours of work (32 weeks × about 5.5 days × about 3.5 hours). The money value depends on who builds it, so the table shows illustrative rates only.

| Hourly rate | Value of 600 hours |
| --- | --- |
| ₹300 | about ₹1.8 lakh |
| ₹500 | about ₹3.0 lakh |
| ₹800 | about ₹4.8 lakh |

## C5. How the budget stays low

- One server and no Redis, Kubernetes or separate analytics database at the start.
- No SMS cost and no DLT registration, because login uses Google and passwords.
- Free tiers for email, error monitoring and uptime checks.
- Upsize the server only on exam days, after the load test shows it is needed.
- Spend caps on every metered service, with AI paid per use and capped.
- A monthly cost review in the first three months.

## C6. When costs go up

| Trigger | Action | Extra cost (rough) |
| --- | --- | --- |
| Database load or backups become a burden | Move PostgreSQL to a managed service | ₹2,000–6,000 per month |
| Concurrent test takers approach 800–1,000 | Two app servers behind a load balancer | Depends on provider |
| Job backlog grows | Add Redis and BullMQ | Small |
| Dashboards get slow | Summary tables, then a read replica | Small to moderate |

---

# PART D: ENGINEERING BLUEPRINT

## D1. What changed from the first blueprint

| Area | v1 | v2 decision |
|---|---|---|
| Infrastructure | Postgres + Redis + BullMQ + S3, ₹10–18k/month | One VM with Postgres, Cloudflare in front, R2 object storage, **no Redis** (Postgres job queue). Roughly ₹3.5–8k/month (estimate), with no SMS cost. |
| Question data model | Open | Immutable question versions with typed JSON content, validated by Zod per type |
| Exam engine | Principles only | Concrete attempt state machine, save protocol, auto-submit sweeper, outage tools |
| Roadmap | 24 weeks, all features | Vertical slice first, three milestones, realistic 28–32 weeks part-time |
| Payments | Vague | Out of V1 |
| AI | Weeks 20–21 | After the pilot, behind a monthly spend cap |
| Leaderboards | Public visibility | Privacy-safe defaults, configurable by admin |
| Compliance | Mentioned | DPDP and content-rights tasks scheduled as early work items |
| Login | Mobile number + OTP by SMS | Mobile number + password and Google sign-in, accounts created by the institute, email reset, no SMS and no DLT registration |

## D2. Guiding principles

1. **Reliability over features.** A broken exam costs more trust than a missing feature. The exam engine gets the most care.
2. **Boring technology, one deployable.** A modular monolith on one server. Add parts only when a measured limit is hit.
3. **Pay only for what is used.** Pay-as-you-go services and free tiers first, with a spend cap on every metered service (email, AI).
4. **Measure, then scale.** Load test before the first live exam and set scale-up triggers in advance.
5. **Server is the source of truth.** The browser is a cache and a recovery aid.

## D3. Scope by milestone

### M1: Pilot MVP (target: a real batch of 30–50 students)

- Mobile number + password login (accounts created by the institute), email password reset, three roles, student profiles
- Taxonomy: examination, subject, chapter, topic (configurable)
- Question bank with four formats: single-correct MCQ, multiple-correct MCQ, numerical, integer
- Manual creation and Excel/CSV bulk import, with approval workflow
- Test builder: manual and random selection, scheduling, per-test marking scheme
- Exam engine, auto-evaluation, result and solution review
- Basic admin dashboard and audit log
- Backups with a tested restore

### M2: Full practice and assignment experience

- Self-practice (chapter/topic filters, bookmarks, history)
- Daily assignments, notifications (in-app and email)
- Student analytics (subject, chapter, difficulty, time per question)
- Test-wise rankings with privacy controls
- True/False, Assertion-Reason, Match-the-following, Comprehension
- Google sign-in, if not already enabled at launch

### M3: Intelligence and polish

- AI question generation and document extraction (PDF, Word, image) with mandatory review
- Weekly, monthly and cumulative rankings, percentile, recommendations
- PWA install support
- Payments, only if the institute needs them

Native apps, multi-institute support, live proctoring and video are out of scope.

## D4. Architecture

**Modular monolith.** One Next.js application (App Router, TypeScript) with domain modules (auth, users, question-bank, tests, attempts, evaluation, practice, analytics, notifications, ai). Route handlers stay thin: parse with Zod, check permissions, call a module service.

```text
Student / Educator / Admin browsers
        |
   Cloudflare (DNS, CDN, DDoS, caching, free tier)
        |
   One VM (Mumbai region)
     Caddy or Nginx -> Next.js app (Docker, 2 processes)
                    -> Worker process (same codebase, pg-boss jobs)
                    -> PgBouncer -> PostgreSQL
        |
   Object storage (Cloudflare R2 or Backblaze B2): uploads, nightly backups, WAL archive
   External: Email provider (free tier), AI API (later), Sentry free tier
```

### Key stack decisions

| Concern | Decision | Reason |
|---|---|---|
| Frontend | Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui | One codebase, accessible components |
| Validation | Zod | Same schemas for requests and question types |
| Background jobs | **pg-boss** (queue inside Postgres) | Removes Redis and one server to run. Enough for imports, email and AI jobs at this scale. Swap to Redis/BullMQ later if needed. |
| ORM | Prisma for normal CRUD, **raw SQL** for hot exam paths | Upserts and batched writes are simpler and faster in SQL |
| Connection pooling | PgBouncer in transaction mode (or a small Prisma pool) | Avoids exhausting Postgres connections |
| Sessions | Server-side sessions table, httpOnly secure cookie | Revocable, simple, no JWT pitfalls |
| Object storage | Cloudflare R2 (no egress fees) or Backblaze B2 | Cheapest for images and backups |
| Hosting region | Mumbai or another Indian region | Lower latency for students |
| Monitoring | Sentry free tier, uptime ping, Postgres and VM metrics | Enough for V1 |
| Tests | Vitest, Playwright, k6 | Unit/integration, browser E2E, load |
| CI | GitHub Actions: typecheck, lint, Vitest, Playwright smoke | Free for small repos |

Hosting provider is left open. Candidates with Indian regions include AWS Lightsail/EC2, DigitalOcean (Bangalore), and Indian VPS providers. Compare current prices before choosing.

### Suggested code layout

```text
testx/
├── prisma/            (schema.prisma, migrations/)
├── public/
├── src/
│   ├── app/           ((auth), (student), (educator), (admin), api/)
│   ├── components/
│   ├── modules/       (auth, users, question-bank, practice, tests,
│   │                   attempts, evaluation, analytics, notifications, ai)
│   ├── lib/  server/  types/
├── tests/
├── docs/
├── .env.example  README.md  project.md  package.json
```

## D5. Capacity plan for 500 concurrent test takers

The numbers below are planning arithmetic. Confirm them with a load test.

| Event | Estimate | Handling |
|---|---|---|
| Steady autosave | 500 students saving about every 20–30 s, roughly 20 writes/s | Trivial for Postgres. Batch changed answers into one request. |
| **Test start spike** | Up to 500 test payload loads within seconds | Serve each test as an immutable, answer-free JSON snapshot. Cache it in memory and at the CDN edge. Stagger entry with a short start window. |
| **Expiry spike** | Up to 500 submits in the same second | Submit is a small transaction. Evaluation runs inline for objective types or via the queue. Auto-submit sweeper batches expired attempts. |
| Question images | Many repeated loads | Cloudflare cache with long TTL on versioned URLs |

Starting server: **4 vCPU, 8 GB RAM**, SSD, with Postgres tuned for it. For exam days, temporarily resize to 8 vCPU or add a second app process if load tests justify it.

## D6. Data model

### D6.1 Core tables

- **users**: id, mobile (unique, E.164), email (unique when present), password_hash, failed-login counter, role, status, created_at
- **auth_identities**: user_id, provider (password / google), provider_user_id, email. This lets Google sign-in be added later without touching student data.
- **student_profiles**: user_id, full_name, class_level, target_exam_id, city, display_name, leaderboard_opt_in, guardian_consent_at (nullable)
- **educator_profiles**, **sessions**, **password_resets** (hashed token, expiry, used_at)
- **exams, subjects, chapters, topics**: hierarchy with sort order and active flag. Exams are rows, not enums.
- **questions**: id, type, status, source (PYQ / original / AI), subject_id, chapter_id, topic_id, difficulty, current_version_id, created_by, approved_by
- **question_versions** (**immutable**): id, question_id, version_no, content JSONB, answer_key JSONB, solution JSONB, marks_default, negative_default, content_hash, created_at
- **question_exam_tags**, **concept_tags**, **question_media**
- **tests**: id, title, type, status, exam_id, duration_minutes, marking_scheme JSONB, window_start, window_end, release_policy JSONB, selection_rule JSONB, selection_seed, published_at
- **test_sections** (optional) and **test_questions**: test_id, section, position, **question_version_id**, marks, negative_marks
- **assignments**: test_id or practice set, audience (class/group/all), due date
- **attempts**: id, test_id, user_id, status, started_at, deadline_at, submitted_at, submitted_by (student / auto / admin), extra_time_seconds, score fields
- **responses**: attempt_id, test_question_id, answer JSONB, state (answered / marked / cleared), time_spent_ms, client_seq, updated_at, **unique (attempt_id, test_question_id)**
- **results**: attempt_id (unique), score, correct, incorrect, unanswered, breakdown JSONB
- **practice_sessions, practice_responses, bookmarks**
- **notifications, audit_logs, ai_jobs, data_deletion_requests, settings**

### D6.2 Why immutable question versions

Editing a question creates a new version. Published tests point to a **version**, so a student’s review always shows exactly what they saw, and results stay valid after later corrections. When a question is corrected after an exam, an admin tool can optionally re-evaluate the affected attempts using the new key. That action is audit-logged.

### D6.3 Typed answer structures

Every question has a `type` discriminator. A Zod schema per type validates `content` and `answer_key` on write. Evaluators are pure functions with unit tests.

| Type | content | answer_key | Scoring |
|---|---|---|---|
| single_mcq | stem, options[{id, text, media}] | {correct: id} | full / negative / zero |
| multi_mcq | same | {correct: [ids]} | configurable: all-or-nothing or JEE-Advanced-style partial |
| numerical | stem, unit, decimals | {value, tolerance} | within tolerance |
| integer | stem, range | {value} | exact |
| true_false | statement | {value: bool} | full / negative |
| assertion_reason | assertion, reason, standard option set | {correct: id} | as single_mcq |
| match | left[], right[] | {pairs: [[l, r]]} | all-or-nothing or per-pair partial |
| comprehension | **parent** passage question with child questions (parent_id) | children carry their own keys | each child scored independently |

The marking scheme lives in `tests.marking_scheme` and is copied into `test_questions` at publish time, so later rule changes never alter old results.

### D6.4 Indexes and constraints that matter

- `responses (attempt_id, test_question_id)` unique, for idempotent upserts
- `attempts (test_id, user_id)` unique when only one attempt is allowed, otherwise a partial unique index on active attempts
- `attempts (status, deadline_at)` for the sweeper
- `questions (subject_id, chapter_id, topic_id, difficulty, status)` for filters and random selection
- `results (test_id, score desc)` for rankings
- `audit_logs (entity, entity_id, created_at)`

### D6.5 Deletion

Questions and tests are **archived**, never hard-deleted, once used. Student deletion requests are reviewed by an admin and anonymise the profile (name, mobile, email) while keeping aggregate statistics.

## D7. Exam engine design

### D7.1 Attempt state machine

`NOT_STARTED → IN_PROGRESS → SUBMITTED → EVALUATED`, plus `IN_PROGRESS → EXPIRED → SUBMITTED (auto)`. Transitions happen only on the server. Invalid transitions return a stable result and never an error, so retries are safe.

### D7.2 Start

1. Student calls start. The server checks eligibility (assigned, window open, attempts remaining).
2. In one transaction it creates or returns the **existing** attempt (idempotent) and sets `deadline_at = min(started_at + duration, window_end) + extra_time`.
3. It returns the test snapshot **without answer keys or solutions**, plus server time, deadline, and any answers already saved.

### D7.3 Save protocol

- The client keeps answers in memory and IndexedDB, and sends **batches of changed answers** every 20–30 s and on question change.
- Each response carries a monotonically increasing `client_seq`. The server upserts and ignores anything older than the stored sequence, so retries and reordering are safe.
- Saves after `deadline_at` plus a short grace window (for example 5 s) are rejected.
- The response includes server time. The client corrects its timer from it and never trusts its own clock for deadlines.
- On reconnect or refresh, the client reloads server state and merges IndexedDB entries with a higher sequence.

### D7.4 Submit and auto-submit

- Submit is idempotent: a second call returns the already-computed result.
- Auto-submit has two safeguards: a **sweeper job** every 30–60 s finalizes expired attempts, and **lazy finalization** on any read or write of an expired attempt. A missed sweeper run therefore cannot leave an attempt open.
- Evaluation of objective questions runs in the same transaction or immediately after, using server-held answer keys.

### D7.5 Operational safeguards

- **Admin extend-time tool**: add minutes to one attempt, or to a whole test, with an audit entry. This is the main recovery tool for a power or network outage on exam day.
- One active session per attempt: opening it elsewhere takes over and warns the old tab.
- Log suspicious events (tab hidden, fullscreen exit) for educators to see. Do not auto-penalise in V1.
- Per-user and per-IP rate limits on save and submit.
- Randomised question and option order uses a stored per-attempt seed, so it is stable on refresh.

### D7.6 Answer-key protection

Answer keys and solutions live in separate columns or tables and are never part of the exam payload. Solutions are returned only when the test’s `release_policy` allows (immediately, after window close, or at a set time) and only for the student’s own submitted attempt. Practice mode returns the key per question only after the student has answered.

## D8. Authentication and access

- **Login:** the mobile number is the username, with a password. The institute creates each account (one by one or by CSV). The student sets a password through a one-time invite link, or signs in with a temporary password that must be changed at first login. Sessions last about 30 days on a trusted device.
- **Google sign-in:** the recommended addition. A verified Google email is matched to a pre-created student record, and anyone not on the list is rejected. The `auth_identities` table means it can be enabled at launch or added in M2 with about one to two days of work and no running cost.
- **Password rules:** minimum 8 characters, checked against a common-password list, hashed with Argon2id (or bcrypt), lockout with back-off after repeated failures, and rate limits per account and per IP. Reset links are emailed, single-use, and expire in 30 minutes.
- **Admin and educator login:** email plus password, with TOTP (authenticator app) required for admins. Admins can reset any student’s password by hand, which also covers students without email.
- **Email provider:** pick a transactional email service with a free tier (for example Amazon SES, Brevo or Resend), and set up SPF, DKIM and DMARC on your domain so reset emails reach inboxes. No SMS means no DLT registration and no per-message cost. A student whose email is missing or unreliable asks an admin for a reset.
- **Authorization:** every route handler and service checks role and ownership on the server. Add automated tests that a student cannot call educator or admin endpoints and cannot read another student’s attempt.

### Permission matrix (default)

| Capability | Student | Educator | Admin |
|---|:-:|:-:|:-:|
| Practise questions, take assigned tests | ✓ | | |
| Create and edit own questions | | ✓ | ✓ |
| Approve and reject questions | | | ✓ |
| Create tests (draft) | | ✓ | ✓ |
| Publish and schedule tests | | request | ✓ |
| View results of own groups | | ✓ | ✓ |
| View all results and platform dashboards | | | ✓ |
| Manage users, roles, taxonomy, settings | | | ✓ |
| Export data (logged) | | limited | ✓ |
| Extend attempt time | | | ✓ |
| View audit logs | | | ✓ |

Admins can later grant an educator the right to approve questions in their own subject.

## D9. Content pipeline and AI

### Imports (M1)

A downloadable Excel/CSV template covers the four launch question types, with a validation report (row-by-row errors) before anything is saved. Imported questions land as `pending_approval`. Images are attached by file name in a ZIP or uploaded separately.

### AI (M3, after the pilot)

- **Generation** and **document extraction** (PDF, Word, image) run as queue jobs and write results to `pending_approval` with `source = AI`.
- Every AI question goes through a validation step (schema check, answer-key consistency check, duplicate check) and then **human approval**. AI output never auto-publishes.
- Budget controls: a monthly spend cap in settings, a per-job size limit, and a job log with token and cost estimates so overspend is visible.
- Use extraction only on content the institute has the right to use.

### Content rights

PYQs and third-party material need a rights check before import. Record the source and licence per question batch. Original questions by your own educators are the safe first content.

## D10. Practice, analytics and rankings

- **Practice:** filter by exam, subject, chapter, topic, difficulty and type. Show per-question feedback after answering, bookmarks, and a review queue of wrong and skipped questions.
- **Analytics:** compute from `responses` and `practice_responses` using SQL aggregates. Start with live queries and indexes. Add a nightly summary table only when a dashboard becomes slow.
- **Percentiles:** defined within a stated cohort (same test, same exam target), shown only when the cohort has at least a minimum size (for example 20).
- **Rankings:** test-wise first. Weekly, monthly and cumulative rankings are computed by scheduled jobs.

### Leaderboard privacy defaults

- Students always see their own rank and score.
- The public board shows only students who **opted in**, using a display name or initials.
- Admins can switch the board to off, institute-only or top-N.
- Do not show full names or mobile numbers. Treat the data of minors with extra care.

## D11. Notifications

In-app notifications first. No SMS. Email (free tier) covers high-value events such as a test reminder, a rescheduled test, or a result being ready. Sent through the job queue with retries and a daily cap. Web push through the installed PWA can be added later at no per-message cost.

## D12. Security, privacy and operations

### Security checklist

- HTTPS only, secure and httpOnly cookies, CSRF protection, strict input validation with Zod
- Sanitise rich text and uploaded content, validate file type and size, store uploads in private buckets and serve through signed URLs
- Rate limits and lockout on login, password reset, save and submit
- Secrets in environment variables, never in Git. Keep `.env.example`.
- Least-privilege database user. The app never connects as superuser.
- Dependency updates and `npm audit` in CI
- Audit log for logins to admin, approvals, publishing, exports, role changes, extend-time and re-evaluation

### Privacy

This project handles personal data of students, many of whom may be minors, so India’s Digital Personal Data Protection Act is likely relevant (consent, parental consent for children, purpose limits, deletion, breach handling). **Have a lawyer review the privacy notice and consent flow before launch.** This blueprint is not legal advice.

### Backups and recovery

- Nightly logical dump plus continuous WAL archiving to object storage, using a tool such as pgBackRest or WAL-G, for point-in-time recovery
- Targets: data loss under 15 minutes, restore time under 2 hours
- **Restore drill before launch and then quarterly.** An untested backup is not a backup.
- Keep backups in a different provider or account from the server where practical

### Exam-day runbook

1. Freeze deployments 24 hours before.
2. Run a health check and a restore-readiness check the day before.
3. Resize the server if the load test showed it is needed, and confirm database connections and disk space.
4. Keep a status message ready for students, and admins ready with the extend-time tool.
5. Watch error rate, p95 latency, CPU and DB connections live.
6. Afterwards, review results and logs, then scale back down.

## D13. Scale-up path and triggers

| Trigger | Action |
|---|---|
| CPU above 70% sustained in a live exam, or p95 save latency above about 500 ms | Resize VM or add a second app process |
| Database CPU or connections near limit, or backups become a burden | Move Postgres to a managed service |
| Job backlog grows or you need scheduled fan-out | Introduce Redis and BullMQ |
| Concurrent takers pass about 800–1,000 | Two app servers behind a load balancer, managed Postgres, read replica for analytics |
| Dashboards slow | Summary tables, then a read replica |

This path is why the code is organised by modules with clear service boundaries now.

## D14. Testing strategy

- **Unit tests (Vitest):** every evaluator, marking scheme, the attempt state machine, deadline calculation, permission checks, password and lockout rules
- **Integration tests:** save/submit idempotency, duplicate and out-of-order saves, expiry, the sweeper, unique constraints
- **E2E (Playwright):** login, take a test, refresh mid-test, go offline and back, submit, view result
- **Load test (k6):** ramp to 500 virtual students with realistic behaviour: simultaneous start, saves every 20–30 s, mass submit at expiry. Pass criteria, for example: error rate under 1%, p95 save latency under 500 ms, zero lost answers, zero duplicate results. Run it against a staging server of the same size.
- **Security tests:** role-escalation and cross-student access tests, rate-limit tests
- **Pilot:** a real batch of 30–50 students before wider rollout

## D15. Decisions made

| Decision | Choice |
|---|---|
| Architecture | Modular monolith, one VM to start |
| Queue | Postgres-based (pg-boss), no Redis in V1 |
| Question storage | Immutable versions, typed JSONB validated by Zod |
| Comprehension | Parent question with child questions |
| Test content | Snapshot of question versions at publish |
| Auth | Mobile number + password, institute-created accounts, email reset, server sessions, TOTP for admins, Google sign-in via `auth_identities` (at launch or M2) |
| Leaderboard | Opt-in display names, admin-configurable |
| Payments | Out of V1 |
| AI | M3, human approval mandatory, spend cap |
| Deletion | Archive content, anonymise students on approved request |
| Languages | English first. Keep text out of code paths so Hindi/Marathi can follow. |

## D16. Open items

1. Email provider for resets and reminders, and whether every student has a usable email address
2. Whether to launch with Google sign-in or add it in M2
3. Hosting provider and region (after comparing current prices)
4. Source and licence of launch questions and PYQs
5. How many attempts per test, and default solution-release rule
6. Whether the institute needs online payments at launch or can enrol students manually
7. Number of educators and admins at launch, to finalise the permission matrix
8. Privacy notice and parental-consent wording (legal review)

## D17. Engineering workflow and documentation

For each module: understand the requirement, write expected behaviour and edge cases, design the data model/API/UI, implement a small reviewable part, run and test manually, add automated tests, review security and permissions, commit to Git, update documentation.

Keep these documents current: `README.md` (setup and commands), this blueprint, `project.md` (living implementation log), and `docs/` (detailed technical designs and runbooks). Never commit secrets, production credentials, or private student data to GitHub.

## D18. First week checklist

- Install and verify Node.js LTS, Git, Docker, and VS Code
- Create the `testx` repository, then initialise Next.js with TypeScript, Tailwind and shadcn/ui
- Add Prisma, Postgres in Docker Compose, Vitest, ESLint, and a GitHub Actions workflow
- Create `.env.example`, `README.md`, `project.md`, and this blueprint under `docs/`
- Shortlist an email provider and set up email for your domain
- Rent the small server, add Cloudflare, and deploy a hello-world page with HTTPS
- Commit, push, and tag `v0.0.1`

---

**Guiding principle:** build a reliable, useful V1 first. Keep the architecture clean enough to grow, but do not over-engineer the first release.
