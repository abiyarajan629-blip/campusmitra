# CampusMitra — Real-World Launch Roadmap

Prepared for Abiya Rajan — 20 December 2026

## The honest starting point

CampusMitra currently exists as a clickable prototype with a demo campus. It is useful for learning, showing the idea, and collecting feedback. It is not yet a real multi-user product: real accounts, real messaging between people, real calls, real UPI/GPay payments, production moderation, and production privacy/security controls still need to be built and tested.

Do not try to launch every feature at once. The winning path is:

**Prototype → user interviews → small MVP → one pilot class/club/college group → improve → wider launch**

## Recommended first version (MVP)

Start with one college/class/club, not all schools and colleges.

### MVP features
- Institution/class invite codes
- Student, teacher, and admin roles
- Class channels and announcements
- Assignments with due dates
- Simple group chat for a class/club
- Campus feed/notices
- Profile and basic safety controls: report, block, admin removal
- Push notifications for announcements and assignment deadlines

### Leave for later
- Public reels/social discovery
- Pinterest-style boards
- Newsletter/headlines automation
- Live video classes/calls
- Real payments/UPI
- Parent accounts, unless the pilot is a school that requires them
- Open sign-up for strangers

Reason: messaging, video, payments, and minors’ safety each add major cost, risk, and compliance work. Prove the core campus communication problem first.

## Skills and tools to learn

You do not need to learn everything before starting. Learn one stack, in this order.

### 1. Product thinking — first
Skills:
- Interview users and find repeated problems
- Write user stories: “As a teacher, I want…”
- Prioritise features: must-have vs later
- Test a prototype and record feedback

Tools:
- Notebook/Google Docs/Notion for notes
- Google Forms/Typeform for feedback
- Muse/AI as tutor, reviewer, and interview-practice partner

### 2. UI/UX design
Skills:
- Screen flow, spacing, typography, colour, accessibility
- Designing for low-end Android phones and slow networks
- Simple design system: buttons, cards, forms, empty/error states

Tools:
- Figma
- FigJam or paper sketches for flows

### 3. App development — choose one path

Recommended beginner path for CampusMitra:

**Flutter + Dart** for Android/iOS from one codebase, with **Firebase** for backend services.

Why:
- One codebase for Android and iOS
- Good for forms, feeds, chat-like screens, and dashboards
- Firebase provides authentication, database, storage, and notifications without first building a full custom server

Alternative:
- **React Native + JavaScript/TypeScript + Supabase** if you prefer JavaScript and SQL/Postgres.
- Do not learn Flutter and React Native at the same time.

### 4. Backend and data
Skills:
- Authentication and role-based permissions
- Database design: users, institutions, classes, memberships, posts, assignments, messages
- APIs: how the app talks to a server
- File/image storage
- Push notifications
- Backups, logs, and error monitoring

Tools:
- Firebase Auth, Firestore, Cloud Storage, Cloud Messaging — or Supabase Auth/Postgres/Storage
- SQL basics, which also helps your data-analyst career path
- Postman for testing APIs when you add custom APIs

### 5. Version control and delivery
Skills:
- Save code history, branches, commits, pull requests
- Test on real Android devices
- Release builds, crash reports, staged rollout

Tools:
- Git and GitHub
- VS Code or Android Studio
- Firebase Crashlytics / Sentry
- Google Play Console; Apple Developer account later if iOS is needed

### 6. Later specialist features
- Video/reels: managed video hosting/streaming; do not store large videos casually in the app database
- Live classes/calls: use a proven real-time video provider/SDK; building this from scratch is not a beginner task
- Payments: use a licensed payment aggregator/UPI flow through a provider; never collect/store card details or UPI PINs yourself
- Analytics: product analytics plus your SQL/Excel/BI skills to measure activation, retention, assignment completion, and announcement reach

### 7. Safety, privacy, and legal readiness
Before real students use it, plan for:
- Closed institution spaces; no open stranger contact, especially for minors
- Teacher/admin moderation, reporting, blocking, audit logs
- Parental/institution consent where required
- Privacy policy, terms, data retention/deletion, grievance/contact process
- India’s DPDP requirements and app-store policies
- Security testing: permission leaks are a critical risk in school apps
- Professional legal advice before public launch or payments

## Phase-by-phase roadmap

Timelines are learning estimates for a solo beginner building part-time, not promises. Move to the next phase only when the exit check is met.

### Phase 0 — Validate the problem (1–2 weeks)
Tasks:
- Interview 10–15 people: students, teachers, club leaders, parents if relevant
- Ask what apps they use now, what annoys them, and what they miss
- Show the CampusMitra prototype only after hearing their problems
- Record exact words and repeated pain points
- Check name/trademark/domain/app-store availability for CampusMitra

Exit check:
- At least 5 people describe the same painful problem without being led
- One pilot group is willing to test a small version

### Phase 1 — Define the MVP (1 week)
Tasks:
- Choose one audience: e.g., one college department or club
- Write the 5–7 core user flows
- Design screens in Figma
- Decide roles and permissions on paper
- Write what is explicitly out of scope

Exit check:
- A teacher/admin can explain the MVP back to you in one minute

### Phase 2 — Learn the stack by building small pieces (3–6 weeks)
Build in this order:
1. Login screen + Firebase/Supabase authentication
2. Create/join class with invite code
3. Announcement post and feed
4. Assignment create/list/detail
5. Class group chat
6. Notifications
7. Report/block/admin controls

Learning rule: after AI helps with code, you must be able to explain what it does, change one thing yourself, and test it. No copy-paste without understanding.

Exit check:
- Two test accounts on two phones can join the same class and complete the core flows

### Phase 3 — Private pilot (2–4 weeks)
Tasks:
- Pilot with one class/club and one responsible teacher/admin
- Use synthetic or low-risk content first; no sensitive personal data
- Collect feedback weekly
- Fix crashes, permission issues, and confusing screens
- Measure: sign-ups, weekly active users, announcements read, assignments viewed/submitted, support issues

Exit check:
- Users return without you reminding them every time
- No unresolved safety/permission issues

### Phase 4 — Harden before wider launch (4–8 weeks)
Tasks:
- Security review and permission tests
- Privacy policy, terms, consent, deletion/export process
- Backups, monitoring, incident plan
- Accessibility and low-end Android testing
- Admin dashboard and moderation queue
- Play Store listing, screenshots, support email, staged rollout

Exit check:
- A new institution can onboard without you manually fixing its data

### Phase 5 — Add differentiators one by one
Order by user demand, not excitement:
1. Timetable/calendar and reminders
2. Notes/resources and boards
3. Newsletter/headlines
4. Lesson videos
5. Fees/canteen/event payments through a licensed provider
6. Live classes through a proven video provider
7. Reels/social discovery only with strong moderation

## First 30 days

### Week 1
- Finalise name checks and one-sentence promise
- Interview 5 students and 2 teachers
- List current apps they use and top 3 frustrations

### Week 2
- Interview 5 more users
- Choose pilot audience and MVP features
- Sketch flows on paper, then in Figma

### Week 3
- Set up GitHub, VS Code/Android Studio, Flutter, Firebase
- Build login + profile screens
- Learn Dart basics through the screens you build

### Week 4
- Build create/join class
- Build announcements feed
- Test with two accounts and write down every bug/confusion

## Money/cost categories to plan for
No prices are quoted here because provider pricing changes; verify current pricing before committing.
- Domain and email
- Cloud database/storage/notifications/video bandwidth
- Google Play / Apple developer accounts
- Payment-provider fees when payments launch
- Legal/privacy review
- Testing devices and support time

## Biggest risks
- Building too many features before proving demand
- Open social features creating safety/moderation problems
- Permission leaks between classes/institutions
- Real payments before legal/provider readiness
- Copying another app’s branding/design instead of building an original product
- Depending on AI code you cannot explain, debug, or maintain

## Your immediate next step
Start with validation, not more features:

1. Pick the first pilot audience: college class, college club, or school class.
2. Interview users with the prototype as a discussion aid.
3. Then learn Flutter + Firebase by building the MVP one screen at a time, with AI as tutor/reviewer.

CampusMitra’s promise to test: **“One safe app for campus classes, announcements, assignments, and community — without juggling five different apps.”**
