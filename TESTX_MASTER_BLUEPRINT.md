# TestX — Master Product Blueprint

> **Document purpose:** This is the consolidated product and technical blueprint for the fresh TestX build. It records the decisions made so far and gives a new engineer enough context to understand what we are building, why we are building it, and how we intend to develop it.
>
> **Project status:** Planning / pre-development  
> **Build approach:** Fresh codebase. The previous TestX codebase has been deleted and will not be reused.  
> **Product inspiration:** MARKS exam-preparation app — inspiration for practice workflows and student experience, not a copy of its code, branding, interface, or proprietary question content.

---

## 1. Product vision

TestX will be an **in-house web application for a single educational institute**. It will combine the convenience of an exam-preparation practice app with the administration, educator controls, scheduled tests, and performance reporting required by an institute.

The platform should help students:

- Practise questions independently whenever they want.
- Learn chapter-wise and topic-wise.
- Take institute-assigned daily practice and scheduled examinations.
- Review correct answers, explanations, and mistakes.
- Track their performance and improve weak areas.

It should help educators and administrators:

- Maintain a centrally managed question bank.
- Create and publish assignments and tests.
- Control question and test approvals.
- Monitor student participation and performance.
- Use AI-assisted question generation and document extraction.

### Product positioning

**Practice. Test. Analyse. Improve.**

TestX is not intended to be a public multi-institute SaaS platform in its first version. It is designed for one institute, with a lean architecture that can grow as usage increases.

## 2. Scale and deployment targets

| Stage | Registered users | Concurrent test takers |
|---|---:|---:|
| Initial target | 2,000 | 500 |
| Future growth target | 5,000 | 1,000 |

These are design targets, not measured capacity guarantees. Load testing and infrastructure sizing will be required before production launch.

## 3. Product inspiration: MARKS

MARKS is the product inspiration for the **student practice experience**. The useful patterns to study and adapt include:

- Chapter-wise and topic-wise question practice.
- Filters for exam, subject, chapter, and question attributes.
- Custom tests and quiz-like practice.
- Clear question-solving and answer-review flows.
- Bookmarks and revision workflows.
- Practice history and performance tracking.

TestX will adapt these patterns to the institute's needs. We will not copy MARKS branding, proprietary UI assets, source code, or question content. Question content, including previous-year questions (PYQs), must be sourced and used with appropriate rights and permissions.

### How TestX will differ

MARKS is primarily a student exam-preparation product. TestX will combine an independent practice experience with institute-managed learning and examination operations:

- Institute-managed users, roles, and access.
- Educator-created assignments and tests.
- Admin-controlled publishing and approvals.
- Scheduled and timed examinations.
- Institute-specific rankings and reporting.
- A central question bank and AI-assisted content workflows.

## 4. Confirmed product decision: two student learning modes

### 4.1 Self-practice mode — confirmed core feature

Students can independently practise questions whenever they want, in addition to assigned tests.

Planned capabilities:

- Choose examination, subject, chapter, and topic.
- Filter by difficulty and question type.
- Practise individual questions or question sets.
- View solutions and explanations after answering, subject to practice settings.
- Bookmark questions for revision.
- Review incorrect and unanswered questions.
- Track practice history, attempts, and accuracy.
- Use custom practice sessions.

### 4.2 Institute-assigned mode — confirmed core feature

Educators and admins can assign or schedule structured learning and examinations.

Planned capabilities:

- Daily practice assignments.
- Weekly tests.
- Scheduled examinations.
- Chapter-wise tests.
- Full-syllabus mock examinations.
- Custom educator-created tests.
- Board examination practice.
- Results, performance reports, and rankings.

## 5. User roles and portals

The application will have three main portals, with permissions enforced on the server.

### 5.1 Student portal

Students can:

- Sign in using their mobile number and OTP.
- Complete and update their student profile.
- Browse the question bank through permitted practice screens.
- Practise questions independently.
- Take assigned and scheduled tests.
- View solutions and results according to test-release settings.
- Bookmark questions.
- Review previous attempts.
- View performance analytics and leaderboards.
- Receive in-app notifications and SMS notifications.

### 5.2 Educator portal

Educators can:

- Create and manage questions, subject to permissions.
- Organise questions by exam, subject, chapter, and topic.
- Submit questions for approval.
- Create tests manually or from question-bank filters.
- Generate tests using random question selection.
- Assign daily practice and schedule tests.
- Review student participation and performance.
- View class/group-level analytics where authorized.

### 5.3 Admin portal

Admins can:

- Manage students, educators, roles, and permissions.
- Manage examinations, subjects, chapters, and topics.
- Review and approve questions and tests.
- Publish and schedule tests.
- View platform-wide operational dashboards.
- Export reports with role-based permissions.
- Review student data-deletion requests.
- Inspect audit logs and recent activity.
- Monitor AI generation jobs and background processing.
- Manage platform configuration.

## 6. Examination and academic coverage

Initial examination categories:

- JEE Main
- JEE Advanced
- NEET
- Foundation
- CBSE Board
- State Board
- MHT CET

The data model should allow additional examinations to be configured later rather than hard-coding the application around only this initial list.

### Test types

- Daily tests
- Weekly tests
- JEE/NEET-pattern mock examinations
- Chapter-wise tests
- Full-syllabus examinations
- Custom educator-created tests
- Board examination practice

Time limits, marks, negative marks, and difficulty distributions should be configurable per test.

## 7. Question bank

The question bank is a central foundation of TestX. Questions should be reusable across practice sessions and tests, while preserving version and publication history where needed.

### Question metadata

Each question should support relevant fields such as:

- Examination tags
- Subject
- Chapter
- Topic
- Difficulty: Easy / Medium / Tough
- Question type
- Source: PYQ / Original / AI-generated
- PYQ year, when applicable
- Concept tags
- Marks
- Negative marks
- Question statement and associated media
- Explanation / solution
- Answer key
- Status: draft / pending approval / approved / rejected / archived
- Creator and approval information

Not every question type uses the same answer structure. The data model must support the different formats without forcing every answer into a single-option MCQ structure.

### Supported question formats

1. Single-correct MCQ
2. Multiple-correct MCQ
3. Numerical answer
4. Integer-type answer
5. True / False
6. Assertion and Reason
7. Match the following
8. Comprehension / passage-based

### Question-bank input methods

Planned input methods:

- Manual question creation through the dashboard.
- Excel / CSV bulk upload.
- PDF question-paper upload.
- Word document upload.
- JPG / PNG image upload.
- AI-assisted extraction from uploaded documents.

Imported or AI-extracted content should enter a review/approval workflow before it becomes available for student use.

## 8. Test creation

Test creation should support three main methods:

### 8.1 Manual selection

An educator/admin selects specific approved questions from the question bank.

### 8.2 Random selection

The system selects questions from a filtered pool according to configured rules. The selection process must be reproducible and auditable for a published test.

### 8.3 AI-assisted test creation

Test generation should support **both**:

- Generating a test using existing question-bank questions.
- Generating new questions directly with AI.

The educator should be able to configure:

- Examination
- Subject and chapters
- Topics
- Number of questions
- Difficulty distribution
- Question-type distribution
- Topic-wise distribution
- Marks and negative marks
- Test duration
- Existing-question vs AI-generated question ratio
- Randomized question order

AI-generated questions must be validated and reviewed before publication. AI output must not automatically become trusted exam content.

## 9. Examination engine

The examination engine is a critical reliability-sensitive module.

Required capabilities:

- Timed test sessions.
- Question palette and navigation.
- Save answer / mark for review / clear response.
- Support for all approved question formats.
- Autosave and recovery from temporary network interruptions.
- Server-authoritative test start and end times.
- Submission at expiry and explicit submission by the student.
- Idempotent submission and answer-save operations.
- Result calculation using the configured marking scheme.
- Protection against exposing answer keys before permitted release.

### Reliability design principles

- The server is authoritative for deadlines and final attempt state.
- The browser may keep a local recovery copy of an in-progress attempt (for example, using IndexedDB).
- Answers should synchronize with the server periodically and on important interactions.
- Retry logic must avoid duplicate or conflicting writes.
- The system must handle refreshes, brief disconnections, and repeated submission requests safely.
- Local browser storage is a recovery aid, not a guarantee against device loss, browser data deletion, or every possible failure.
- Load testing must simulate the target concurrent test-taking load.

## 10. Evaluation, results, and solutions

The system should automatically evaluate supported objective question types using the test's configured marking rules.

Planned result information:

- Total marks and score.
- Correct, incorrect, and unanswered counts.
- Accuracy.
- Time taken.
- Subject-wise performance.
- Chapter-wise and topic-wise performance.
- Difficulty-wise performance.
- Review of answers and explanations, based on release settings.

More advanced evaluation rules can be introduced where a question format requires partial marks or special scoring.

## 11. Analytics and dashboards

### Student analytics

Planned student metrics:

- Overall score.
- Accuracy and percentile, where the comparison population is defined.
- Subject-wise performance.
- Chapter-wise performance.
- Topic-wise performance.
- Time spent per question.
- Strengths and weaknesses.
- Historical performance comparison.
- Difficulty-wise accuracy.
- Attempt and question-solving patterns.
- Practice streak and completed assignments.
- Test history and leaderboard position.
- Recommendations for practice based on weak topics.

Percentiles and rankings must be calculated against a clearly defined eligible cohort and published scoring rules.

### Educator/admin analytics

Planned admin dashboard information:

- Total registered students.
- Active students.
- Total questions in the question bank.
- Pending question approvals.
- Total published tests.
- Upcoming scheduled tests.
- Students who have not attempted assigned tests.
- Test-wise performance statistics.
- AI generation job status.
- Recent student and administrative activity.

## 12. Rankings and leaderboards

Planned ranking types:

- Test-wise rankings.
- Weekly rankings.
- Monthly rankings.
- Overall cumulative rankings.
- Examination-wise rankings.
- Subject-wise rankings.

Leaderboard visibility should be configurable. The earlier requirements discussion included public visibility for one leaderboard setting; final access rules and privacy details should be confirmed during implementation.

## 13. Student profile, login, and access

### Login

- Mobile number as the primary login identifier.
- OTP-based authentication.

The OTP provider, delivery reliability, rate limits, expiry, and account-recovery process must be selected and implemented securely.

### Student profile fields

- Full name
- Mobile number
- Email (optional)
- Class / academic level
- Target examination
- City

Use role-based access control for student, educator, and admin capabilities. Enforce permissions in server-side code, not only by hiding interface elements.

## 14. Notifications, language, and payments

### Notifications

Initial preference: in-app notifications and SMS.

Potential notification events include:

- New daily assignment.
- Upcoming test reminder.
- Test published or rescheduled.
- Result available.
- Important institute announcement.

### Language

Initial interface language: English.

### Payments

Razorpay was identified as the preferred payment integration direction. The earlier policy preference was no refunds and no student downloads. The payment workflow, products/plans, applicable terms, exceptions, and legal compliance still need to be specified before implementation. Payment integration is not a prerequisite for the core learning/examination MVP unless the institute requires it at launch.

## 15. Content governance, exports, privacy, and backups

Previously approved operational defaults:

- Full admin exports with role-based permissions and audit logs.
- Student deletion requests reviewed by admins.
- Automated backups.
- Point-in-time recovery where supported by the chosen database/provider.
- Disaster recovery planning.

Additional implementation requirements:

- Audit important administrative actions.
- Limit access to student data by role.
- Protect uploaded files and private exam content.
- Define retention and deletion policies.
- Never expose correct answers to the browser before the configured release time.
- Restrict exports to authorized roles and record export activity.

## 16. Proposed technology stack

The following is the proposed stack from the architecture planning discussion. Specific versions and hosting providers will be selected at project setup.

| Layer | Proposed technology | Purpose |
|---|---|---|
| Frontend | Next.js App Router | Web application and routing |
| Language | TypeScript | Type safety and maintainability |
| UI styling | Tailwind CSS | Consistent responsive styling |
| UI components | shadcn/ui | Accessible reusable components |
| Backend | Next.js Route Handlers + server-side services | Application APIs and business logic |
| Validation | Zod | Validate requests and data |
| Database | PostgreSQL | Relational application data |
| ORM | Prisma | Database schema and queries |
| Browser recovery | IndexedDB | Local in-progress attempt recovery |
| File storage | S3-compatible object storage | PDFs, images, and attachments |
| Background jobs | Redis + BullMQ, when needed | AI processing, imports, notifications |
| Version control | Git + GitHub | Source control and collaboration |
| Local environment | Node.js, npm, Docker as useful | Development environment |
| API testing | Postman or Bruno | API testing |
| Unit/integration tests | Vitest | Automated code tests |
| Browser E2E tests | Playwright | End-to-end workflows |
| CI | GitHub Actions | Automated checks |
| Error monitoring | Sentry or equivalent | Production error visibility |

### Architecture style

Use a **modular monolith** initially. Keep the code organized by business domain, but deploy one main application rather than starting with microservices.

Do not introduce Kubernetes, a separate analytics database, or complex distributed infrastructure for V1 without evidence that it is necessary.

### Proposed high-level code organization

```text
testx/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (student)/
│   │   ├── (educator)/
│   │   ├── (admin)/
│   │   └── api/
│   ├── components/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── question-bank/
│   │   ├── practice/
│   │   ├── tests/
│   │   ├── attempts/
│   │   ├── evaluation/
│   │   ├── analytics/
│   │   ├── notifications/
│   │   └── ai/
│   ├── lib/
│   ├── server/
│   └── types/
├── tests/
├── .env.example
├── README.md
└── package.json
```

This is a starting structure, not a final immutable directory contract. We will refine it as the schema and modules are designed.

## 17. High-level data model

The first database design will likely include entities such as:

- User
- StudentProfile
- EducatorProfile
- Role / Permission
- Examination
- Subject
- Chapter
- Topic
- Question
- QuestionOption (or a suitable answer structure per question type)
- QuestionTag / ConceptTag
- QuestionMedia
- Test
- TestQuestion
- Assignment
- ExamAttempt
- StudentResponse
- Result
- Bookmark
- Notification
- AuditLog
- AIJob

Relationships, indexes, unique constraints, question versioning, and deletion strategy must be designed before implementation. This list is conceptual and is not yet a finalized Prisma schema.

## 18. Responsive web and mobile experience

The first deliverable is a responsive web application that works on desktop, tablet, and mobile browsers. A separate native Android/iOS application is not part of the confirmed V1 scope.

The mobile web experience should prioritize:

- Simple bottom navigation.
- Touch-friendly question controls.
- Clear question palette and test timer.
- Readable question text, diagrams, and options.
- Easy access to practice, tests, assignments, and results.
- Reliable answer saving on mobile networks.

### Desktop web dashboard — illustrative concept

![TestX desktop web dashboard concept](assets/testx-web-dashboard-concept.png)

### Mobile dashboard — illustrative concept

![TestX mobile dashboard concept](assets/testx-mobile-dashboard-concept.png)

> These are illustrative design mockups created for planning. They are not screenshots of a working TestX application and do not represent a finalized UI. The actual interface will be implemented and refined during frontend development.

## 19. Development roadmap

The earlier planning estimate was approximately **24 weeks**, assuming around 3–4 focused hours per day, 5–6 days per week. This is a preliminary estimate and may change with implementation pace, learning time, integration complexity, and testing results.

| Phase | Approx. schedule | Main deliverables |
|---|---|---|
| 1. Foundation | Weeks 1–2 | Repository, Next.js setup, environment, database connection, base UI |
| 2. Authentication and users | Weeks 3–4 | OTP flow, roles, profiles, access control |
| 3. Question bank | Weeks 5–7 | Taxonomy, question CRUD, question types, approval |
| 4. Test builder | Weeks 8–9 | Manual selection, filters, random selection, scheduling |
| 5. Examination engine | Weeks 10–13 | Attempt lifecycle, timer, answer saving, recovery, submission |
| 6. Evaluation and results | Weeks 14–15 | Scoring, solutions, result views |
| 7. Practice and analytics | Weeks 16–17 | Self-practice, bookmarks, history, dashboards |
| 8. Educator/admin workflows | Weeks 18–19 | Assignments, admin controls, notifications |
| 9. AI features | Weeks 20–21 | AI generation, extraction, review workflow |
| 10. Hardening and launch | Weeks 22–24 | Security review, load tests, backups, deployment |

The order can be adjusted if dependencies or testing reveal a better sequence. The examination engine and question bank are major technical risk areas and should receive careful design and testing.

## 20. V1 scope and later enhancements

### V1 priorities

- Secure authentication and role-based access.
- Student, educator, and admin portals.
- Central question bank with approval workflow.
- Chapter-wise self-practice.
- Core supported question types.
- Manual and random test creation.
- Daily assignments and scheduled tests.
- Reliable timed examination engine.
- Automated evaluation and result review.
- Essential student and admin analytics.
- Basic bookmarks and practice history.
- Responsive desktop and mobile web experience.
- Backup, audit, and operational monitoring foundations.

### Later enhancements

- Advanced AI-generated test configurations.
- AI document extraction at scale.
- Advanced personalized recommendations.
- More sophisticated percentile and ranking analytics.
- Rich revision tools and question notebooks.
- Native mobile apps, if justified.
- More advanced notification automation.
- Additional examinations and question formats.

## 21. Infrastructure and cost approach

The deployment should stay lean for a single institute. The earlier preliminary planning allowance was approximately **₹10,000–₹18,000 per month** for production infrastructure, but this is only a rough planning estimate, not a provider quote or guarantee.

Actual costs will depend on:

- Hosting provider and compute size.
- PostgreSQL hosting and backup retention.
- Object storage and bandwidth.
- Redis/worker requirements.
- SMS/OTP volume.
- AI API usage.
- Monitoring and logging.
- Peak concurrent test traffic.

Begin with a simple deployment and scale components based on measured performance. Test the system at the 500-concurrent target before relying on it for live examinations.

## 22. Engineering workflow and project documentation

For each module, follow this cycle:

1. Understand the requirement.
2. Write down expected behavior and edge cases.
3. Design the data model/API/UI.
4. Implement a small, reviewable part.
5. Run the application and test manually.
6. Add automated tests.
7. Review security and permissions.
8. Commit to Git.
9. Update documentation.

Keep these documents current:

- `README.md` — project overview, setup, commands, and contribution notes.
- `TESTX_MASTER_BLUEPRINT.md` — product vision, decisions, architecture, and roadmap.
- `project.md` — living implementation log: completed work, current status, decisions, and next steps.
- `docs/` — detailed technical designs, database decisions, API notes, and deployment runbooks.

Never commit secrets, production credentials, OTP keys, database passwords, or private student data to GitHub. Use environment variables and a safe `.env.example`.

## 23. First development session checklist

The planned first session is to establish a clean foundation:

- Check Node.js, npm, Git, and VS Code installation.
- Create a fresh GitHub repository named `testx`.
- Initialize a new Next.js App Router project with TypeScript.
- Set up Tailwind CSS and the chosen UI component approach.
- Establish environment-variable conventions.
- Create the initial folder structure.
- Connect a local PostgreSQL database.
- Run the application locally.
- Make the first Git commit.
- Record setup instructions in the README.

No code from the deleted TestX project will be reused.

## 24. Decisions still to finalize

The following are not fully specified yet and should be resolved at the appropriate design stage:

- Exact OTP/SMS provider.
- Hosting provider and deployment topology.
- Exact PostgreSQL hosting and object-storage provider.
- Final permission matrix for educators and admins.
- Detailed leaderboard visibility and privacy rules.
- Test result and solution release rules.
- Detailed payment plans and Razorpay workflow, if payments are in V1.
- Question-content licensing and PYQ sourcing.
- Final database schema and question-answer representation.
- Whether a Progressive Web App (PWA) is desirable after responsive web V1.

Use sensible, cost-conscious defaults where possible rather than blocking progress on low-impact choices.

---

## 25. Current project summary

**TestX is a single-institute, responsive web-based learning and examination platform inspired by the student practice experience of MARKS.** It will support independent chapter-wise practice as well as institute-assigned daily work and scheduled examinations. It will provide a central question bank, educator/admin test management, evaluation, analytics, rankings, and AI-assisted question workflows.

The project starts from a completely fresh codebase. The initial design target is 2,000 registered users and 500 concurrent test takers, with a growth path to 5,000 users and 1,000 concurrent test takers. The proposed implementation is a modular monolith using Next.js, TypeScript, PostgreSQL, and Prisma, with additional infrastructure introduced only when justified.

**Guiding principle:** Build a reliable, useful V1 first. Keep the architecture clean enough to grow, but do not over-engineer the first release.
