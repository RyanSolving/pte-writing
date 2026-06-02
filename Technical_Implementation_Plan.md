# Technical Implementation Plan

## 1. Implementation Goal

Build the PTE Writing app as a shared learning platform with:

- a responsive web app for desktop and mobile browsers
- a native Android app for high-frequency mobile practice
- a shared backend API
- a shared learning engine for Smart Error Loop, spaced review, mistake tracking, and vocabulary practice
- an architecture that can support iOS later without redesigning core systems

The first release should prove the core habit loop:

```text
Quick diagnostic
-> Today plan
-> Quick Fix
-> Required rewrite
-> Mistake saved
-> Smart Review
-> Sentence/paragraph practice
-> SWT or essay task
-> Progress update
```

## 2. Recommended Architecture

Use a shared backend with separate web and Android clients.

```text
Web App        Android App
   |               |
   | HTTPS API     | HTTPS API
   v               v
Backend API + Learning Engine
   |
Database + Background Jobs + AI Feedback Service
```

Why this architecture:

- one source of truth for user progress
- same learning logic across web and Android
- easier to add iOS later
- easier to improve feedback models without app-store releases
- allows offline-friendly mobile flows later

## 3. Technology Stack

### 3.1 Web App

Recommended:

- Next.js with React and TypeScript
- Tailwind CSS or shadcn/ui for fast, consistent UI
- TanStack Query for API state
- Zod for schema validation
- lightweight PWA support for installable mobile web use

Why:

- fast MVP development
- good mobile responsiveness
- easy route-based product structure
- good integration with auth, analytics, and backend APIs

### 3.2 Android App

Recommended:

- Kotlin
- Jetpack Compose
- MVVM architecture
- Retrofit or Ktor client for API calls
- Room for local cache
- WorkManager for review reminders and background sync
- DataStore for preferences

Why:

- native Android UX for commute practice
- good offline and notification support
- future-friendly architecture
- less friction for daily 5-minute sessions

### 3.3 Backend

Recommended:

- Node.js with NestJS and TypeScript
- PostgreSQL for relational learning data
- Redis for queues, rate limits, and short-lived state
- BullMQ or similar queue system for background jobs
- Prisma or Drizzle ORM

Alternative:

- FastAPI with Python if the team prefers Python for AI and NLP-heavy development

Recommendation:

Use NestJS if the team wants one TypeScript stack across web and backend. Use FastAPI if the language-analysis pipeline becomes more complex early.

### 3.4 AI and Language Feedback

Use a hybrid approach:

- deterministic rules for common grammar patterns
- AI-assisted feedback for open writing
- teacher-reviewed rule examples for high-frequency errors

Do not make all correction logic AI-only in v1.

Reasons:

- rule-based checks are faster and cheaper
- common PTE errors are predictable
- AI feedback can be inconsistent if not constrained
- students need stable tags such as ART, S/P, SVA, VF, VOC, and COL

## 4. System Modules

### 4.1 User And Auth Module

Responsibilities:

- account creation
- login
- user profile
- target score
- exam date, optional
- daily time preference: 5, 10, or 20 minutes
- learning level

MVP auth options:

- email/password
- Google sign-in

Auth flow:

```text
User signs up or logs in
-> backend verifies credentials or OAuth identity
-> backend creates/updates user record
-> backend creates auth session or token pair
-> client stores auth state securely
-> client calls /me
-> backend returns user profile and onboarding status
-> app routes user to onboarding, Today screen, or diagnostic
```

Routing after login:

| User State | Destination |
| --- | --- |
| New user with no profile | onboarding |
| Profile complete but no diagnostic | quick diagnostic |
| Diagnostic complete | Today dashboard |
| Returning user with overdue reviews | Today dashboard with Smart Review priority |

### 4.2 Diagnostic Module

Responsibilities:

- serve quick diagnostic tasks
- score diagnostic responses
- generate initial weakness profile
- create first daily plan

MVP diagnostic:

- 5 grammar corrections
- 1 sentence writing task
- 1 short paragraph task
- 1 SWT task
- 1 mini essay planning task

Output:

```text
Top weaknesses
Initial review queue
Recommended first Quick Fix
Starting readiness scores
```

### 4.3 Practice Content Module

Responsibilities:

- store practice items
- organize by task type, error type, topic, and difficulty
- serve the next best item to each user

Content types:

- grammar correction
- vocabulary upgrade
- sentence builder
- paragraph builder
- SWT
- essay builder
- WFD-style sentence reconstruction

### 4.4 Feedback Engine

Responsibilities:

- classify errors
- generate short feedback
- require rewrite
- compare original, corrected answer, and rewrite
- decide whether an error is stable or still weak

Supported error tags:

```text
ART, S/P, SVA, VF, T, PREP, WF, VOC, COL, WW, SP, PUNC, FRAG, RO, COH, TASK
```

Feedback format:

```json
{
  "errorTag": "S/P",
  "original": "Many student use technology.",
  "correction": "Many students use technology.",
  "rule": "many + plural noun",
  "requiredRewrite": true,
  "nextReviewAt": "2026-06-04T09:00:00Z"
}
```

### 4.5 Smart Review Scheduler

Responsibilities:

- schedule mistake review
- increase or decrease difficulty
- move stable patterns into sentence, paragraph, and PTE task practice

Simple MVP schedule:

```text
First mistake: next day
Second mistake: 2 days later
Still wrong: return to micro-drill
Correct 3 times: move into paragraph practice
Correct in paragraph: move into SWT or essay practice
```

### 4.6 Vocabulary Module

Responsibilities:

- built-in PTE-safe vocabulary
- word families
- collocations
- topic vocabulary
- weak-to-strong replacements
- vocabulary reuse tracking

MVP:

- built-in vocabulary lists only
- no custom import yet

Later:

- user-added vocabulary
- teacher vocabulary lists
- CSV/spreadsheet import
- suitability check for academic PTE use

### 4.7 Progress Module

Responsibilities:

- show improvement by error type
- show rewrite completion
- show vocabulary growth
- show task readiness
- show streaks and weekly practice time

Core metrics:

- article accuracy
- plural accuracy
- subject-verb accuracy
- spelling accuracy
- vocabulary range
- collocation accuracy
- sentence completeness
- paragraph readiness
- SWT readiness
- essay readiness

### 4.8 Notification Module

Responsibilities:

- review reminders
- streak reminders
- night practice reminders
- Android push notifications
- optional web push later

MVP:

- Android local notifications
- email reminders optional

## 5. Data Model

Core tables:

```text
users
auth_accounts
auth_sessions
password_reset_tokens
user_profiles
practice_items
practice_attempts
feedback_events
mistakes
review_queue
vocabulary_items
user_vocabulary_progress
daily_plans
progress_snapshots
```

### 5.1 users

```text
id
email
email_verified
created_at
updated_at
```

### 5.2 auth_accounts

Stores login providers for each user.

```text
id
user_id
provider
provider_user_id
password_hash
created_at
updated_at
```

Provider examples:

```text
email
google
```

Rules:

- for email login, store password_hash
- for Google login, store provider_user_id
- never store raw passwords
- one user can have multiple auth accounts later

### 5.3 auth_sessions

Stores refresh sessions or server-managed sessions.

```text
id
user_id
refresh_token_hash
device_id
device_type
expires_at
revoked_at
created_at
last_used_at
```

Device type examples:

```text
web
android
ios
```

### 5.4 password_reset_tokens

```text
id
user_id
token_hash
expires_at
used_at
created_at
```

### 5.5 user_profiles

```text
user_id
target_score
exam_date
daily_time_goal
current_level
timezone
onboarding_completed_at
diagnostic_completed_at
```

### 5.6 practice_items

```text
id
type
task_type
topic
difficulty
target_error_tags
prompt
expected_answer
metadata
is_active
```

### 5.7 practice_attempts

```text
id
user_id
practice_item_id
answer_text
rewrite_text
duration_seconds
completed_at
```

### 5.8 feedback_events

```text
id
attempt_id
error_tag
original_text
corrected_text
rule_text
severity
requires_rewrite
```

### 5.9 mistakes

```text
id
user_id
error_tag
pattern_key
original_text
corrected_text
rule_text
status
created_at
last_seen_at
```

### 5.10 review_queue

```text
id
user_id
mistake_id
review_type
due_at
interval_days
success_count
failure_count
status
```

### 5.11 vocabulary_items

```text
id
text
type
topic
meaning
example_sentence
word_family
collocation_notes
source
is_builtin
```

### 5.12 user_vocabulary_progress

```text
id
user_id
vocabulary_item_id
status
correct_sentence_count
paragraph_usage_count
last_reviewed_at
next_review_at
```

### 5.13 daily_plans

```text
id
user_id
plan_date
quick_fix_items
smart_review_items
night_practice_items
completed_sessions
```

## 6. API Design

Use REST for MVP. GraphQL is not necessary unless the app becomes highly complex.

Use an OpenAPI contract from the backend so web and Android consume the same typed API shape.

Contract workflow:

```text
Backend defines OpenAPI schema
-> Web generates or validates TypeScript API types
-> Android generates or validates Kotlin API models
-> Contract tests catch breaking changes before release
```

Core endpoints:

```text
POST /auth/signup
POST /auth/login
POST /auth/google
POST /auth/refresh
POST /auth/logout
POST /auth/password/forgot
POST /auth/password/reset
GET  /me
PATCH /me/profile

POST /diagnostic/start
POST /diagnostic/submit
GET  /diagnostic/result

GET  /daily-plan/today
POST /daily-plan/session/start
POST /daily-plan/session/complete

GET  /practice/next?mode=quick-fix
GET  /practice/next?mode=smart-review
GET  /practice/next?mode=night-practice
POST /practice/:id/attempt
POST /practice/:id/rewrite

GET  /mistakes
GET  /mistakes/:id
POST /mistakes/:id/review

GET  /vocabulary
POST /vocabulary/:id/use
GET  /progress/summary
GET  /progress/error-types
```

Later endpoints:

```text
POST /vocabulary/custom
POST /vocabulary/import
GET  /mock-tests
POST /mock-tests/:id/submit
```

Auth response shape:

```json
{
  "accessToken": "short-lived-jwt",
  "refreshToken": "long-lived-refresh-token",
  "user": {
    "id": "user-id",
    "email": "student@example.com",
    "profile": {
      "targetScore": 85,
      "dailyTimeGoal": 10,
      "onboardingCompleted": true,
      "diagnosticCompleted": false
    }
  }
}
```

Token recommendation:

- access token: short-lived JWT, for API requests
- refresh token: long-lived opaque token, stored hashed in `auth_sessions`
- rotate refresh token on use
- revoke refresh token on logout

Client storage:

| Client | Access Token | Refresh Token |
| --- | --- | --- |
| Web | memory or secure httpOnly cookie | httpOnly secure cookie preferred |
| Android | memory | EncryptedSharedPreferences or Android Keystore-backed storage |

For web, httpOnly cookies are preferred if the backend and frontend deployment can support same-site cookie auth cleanly. If bearer tokens are used, keep refresh tokens out of localStorage.

## 7. Repository Structure

Recommended monorepo:

```text
pte-writing-app/
  apps/
    web/
    android/
  services/
    api/
    worker/
  packages/
    shared-types/
    content-seed/
    scoring-rules/
  docs/
    product-blueprint.md
    technical-plan.md
```

Notes:

- keep backend learning rules in `services/api` or `packages/scoring-rules`
- keep static seed content in `packages/content-seed`
- keep generated API contracts in `packages/shared-types`
- Android can remain a Gradle project inside `apps/android`
- iOS can be added later as `apps/ios`

If the team prefers separate repositories, keep the API contract and content seed package versioned carefully.

## 8. Web App Implementation

### 8.1 Web Routes

```text
/login
/signup
/forgot-password
/onboarding
/today
/practice
/practice/quick-fix
/practice/smart-review
/practice/night
/mistakes
/progress
/settings
```

Web login flow:

```text
Open app
-> call /me if session exists
-> if authenticated and profile complete, route to /today
-> if authenticated but onboarding incomplete, route to /onboarding
-> if authenticated but diagnostic incomplete, route to quick diagnostic
-> if not authenticated, route to /login
```

### 8.2 Web UI Priorities

The web app should be useful for:

- onboarding
- longer night practice
- essay and paragraph writing
- reviewing progress
- managing vocabulary later

Mobile web should still support Quick Fix, but the native Android app should be the best commute experience.

### 8.3 Web Components

Key components:

```text
TodayPlanCard
SessionModePicker
PracticePrompt
AnswerEditor
FeedbackPanel
RewriteBox
ErrorTagBadge
MistakeCard
VocabularyCard
ProgressTrend
ReadinessMeter
```

### 8.4 Web State Management

Use TanStack Query for:

- fetching today plan
- submitting attempts
- refreshing review queue
- loading progress

Use local component state for:

- draft answer text
- rewrite input
- timer state

## 9. Android App Implementation

### 9.1 Android Screens

```text
LoginScreen
SignupScreen
ForgotPasswordScreen
OnboardingScreen
TodayScreen
QuickFixScreen
SmartReviewScreen
NightPracticeScreen
MistakesScreen
ProgressScreen
SettingsScreen
```

Android login flow:

```text
Open app
-> check secure refresh token
-> call /auth/refresh if refresh token exists
-> call /me
-> route to Onboarding, Diagnostic, Today, or Login
```

Android logout flow:

```text
User taps logout
-> call /auth/logout
-> clear local tokens
-> clear cached user-specific practice data
-> return to LoginScreen
```

### 9.2 Android UX Priority

The Android app should be optimized for:

- one-tap start
- short commute practice
- offline draft saving
- review reminders
- fast rewrite interactions
- low cognitive load

### 9.3 Android Architecture

Use MVVM:

```text
Screen
ViewModel
Repository
RemoteDataSource
LocalDataSource
```

Local cache:

- Room for today plan, practice items, saved attempts, and pending sync
- DataStore for preferences

Background work:

- WorkManager for syncing pending attempts
- WorkManager or AlarmManager for review reminders

### 9.4 Offline Behavior

MVP offline support:

- cache today plan
- cache review queue
- allow answers and rewrites offline
- sync attempts when online

Do not attempt full offline AI feedback in v1. If offline, show saved rule-based items and sync open-writing feedback later.

## 10. Shared Product Logic

Keep these rules on the backend, not duplicated in clients:

- item selection
- spaced review schedule
- error pattern status
- readiness calculation
- promotion from sentence to paragraph practice
- vocabulary stability logic

Keep these rules duplicated lightly in clients for UX:

- word count display
- timer
- required rewrite field visibility
- basic empty-answer validation

## 11. AI Feedback Strategy

### 11.1 MVP Feedback Levels

Level 1: deterministic correction items

- grammar micro-drills
- vocabulary upgrades
- sentence correction

Level 2: constrained AI feedback

- original sentences
- paragraphs
- SWT
- essay sections

Level 3: full open-writing review

- later, for full essays and mock tests

### 11.2 Prompting Requirements

AI feedback must return structured JSON:

```json
{
  "overallFeedback": "Short student-friendly feedback.",
  "errors": [
    {
      "tag": "ART",
      "original": "Education is important part of society.",
      "correction": "Education is an important part of society.",
      "rule": "Use 'an' before a singular countable noun phrase starting with a vowel sound.",
      "severity": "medium"
    }
  ],
  "requiredRewrite": "Education is an important part of society."
}
```

Validation:

- reject unstructured feedback
- limit feedback length
- require stable error tags
- avoid giving too many corrections at once
- prioritize high-impact repeated mistakes

## 12. Release Phases

### Phase 0: Prototype

Goal:

- validate the Smart Error Loop

Build:

- static practice content
- Quick Fix
- feedback card
- required rewrite
- basic mistake notebook

### Phase 1: Web MVP

Goal:

- validate onboarding, daily plan, and writing feedback

Build:

- auth
- quick diagnostic
- Today dashboard
- Quick Fix
- Smart Review
- grammar drills
- vocabulary builder
- sentence builder
- paragraph builder
- SWT trainer
- essay builder
- progress by error type

### Phase 2: Android MVP

Goal:

- validate commute and reminder-driven use

Build:

- Android auth
- Today screen
- Quick Fix
- Smart Review
- Night Practice
- local cache
- reminder notifications
- sync with backend

### Phase 3: Learning Engine Upgrade

Goal:

- improve personalization

Build:

- better item recommendation
- stronger spaced review
- topic-based vocabulary plans
- readiness scoring
- stronger paragraph and essay feedback

### Phase 4: Full PTE Coverage

Goal:

- cover all Writing-related tasks

Build:

- WFD audio
- SST audio
- Reading & Writing Fill in the Blanks
- Listening Fill in the Blanks
- timed task mode
- mini mock mode

### Phase 5: iOS App

Goal:

- reuse backend, API, learning engine, and content model

Build:

- SwiftUI iOS client
- same Today, Practice, Mistakes, Progress structure
- shared API contract
- push notifications
- offline cache

## 13. Testing Plan

### Backend

- unit tests for review scheduling
- unit tests for readiness scoring
- unit tests for error tag validation
- unit tests for password hashing and token rotation
- integration tests for practice attempt flow
- integration tests for signup, login, refresh, logout, and password reset
- API contract tests for web and Android clients

### Web

- component tests for practice and feedback UI
- form validation tests
- end-to-end tests for diagnostic -> daily plan -> rewrite flow
- responsive checks for mobile and desktop

### Android

- ViewModel tests
- repository tests with mocked API
- Room database tests
- offline sync tests
- Compose UI tests for Quick Fix and Smart Review

### AI Feedback

- golden test set for common PTE errors
- check JSON validity
- check tag consistency
- check correction quality
- check that feedback remains short and actionable

## 14. Analytics Events

Track:

```text
diagnostic_started
diagnostic_completed
daily_plan_viewed
quick_fix_started
quick_fix_completed
smart_review_started
smart_review_completed
night_practice_started
night_practice_completed
attempt_submitted
rewrite_submitted
mistake_saved
mistake_mastered
vocabulary_used
session_abandoned
```

Important funnels:

- onboarding completion
- first Quick Fix completion
- rewrite completion
- 7-day retention
- mistake mastered rate
- vocabulary reuse rate

## 15. Security And Privacy

Requirements:

- encrypt traffic with HTTPS
- hash passwords using a strong password hashing algorithm
- hash refresh tokens before storing them
- rotate refresh tokens
- store only necessary writing data
- allow users to delete account and writing history
- avoid exposing raw AI prompts in clients
- rate-limit feedback endpoints
- protect against prompt injection in open writing

## 16. Key Technical Risks

| Risk | Mitigation |
| --- | --- |
| AI feedback is inconsistent | Use structured JSON, validation, and stable tags |
| Auth sessions leak or persist too long | Use hashed refresh tokens, rotation, expiry, and logout revocation |
| App becomes too large | Keep v1 focused on Today, Practice, Mistakes, Progress |
| Students ignore rewrites | Make rewrite required before completion |
| Android offline sync becomes complex | Cache only today plan and pending attempts in MVP |
| Vocabulary becomes memorization-only | Require sentence, paragraph, and essay reuse |
| Backend rules duplicated in clients | Keep scheduling and readiness logic server-side |

## 17. First Engineering Milestone

Build a thin vertical slice:

```text
User signs in
-> completes quick diagnostic
-> receives Today plan
-> completes Quick Fix
-> sees tagged feedback
-> rewrites sentence
-> mistake enters review queue
-> progress updates
```

This milestone should be built first on web, then reused for Android through the same API.
