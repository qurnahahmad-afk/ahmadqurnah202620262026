# valu Portal — Code Guide

> **Read this file before changing anything.** It explains what every page does, which files own which
> feature, and the rules that silently break the app when ignored. It is written for a developer **or an
> AI coding tool** that must find one feature and change only that feature.
>
> Companion file: [`docs/DATA-MODEL.md`](docs/DATA-MODEL.md) — every entity, its fields and who may read/write it.

---

## 0. How to use this guide (for an AI tool)

1. Find the page in **§3 Routing table** (route → file → feature key) or the feature in **§5 Module guides**.
2. Open only the page file plus the components/libraries listed for it — every module below lists them.
3. Read **§2 Rules** before writing code. Most bugs in this app come from breaking one of those rules.
4. Match the existing style: small components, `@/` imports, `base44.entities.*`, Tailwind token classes.
5. Change the smallest surface that solves the request. Never rewrite a page wholesale.

---

## 1. What this app is

A multi-project knowledge, quality and workforce platform for a customer-support operation:

| Area | What it does |
| --- | --- |
| Knowledge Base (KB) | Bilingual (EN/AR) procedure articles, search, favorites, usage analytics, monthly content review, update SLA log |
| Quality Management (QM) | Scorecards, evaluations, analysis, calibration, side-by-side sessions, team performance, coaching |
| Sampling | Sample-size math (COPC), transaction upload, randomization, distribution, monitoring |
| Attendance | Schedules, check-in/out, breaks, overtime, leave, KPIs, reports |
| RF Process | Agent-removal workflow: evaluation → coaching → assessment → decision |
| Exams | Question bank, exam generator (AI), assignments, results |
| Outbound | Campaigns, agent dialer, work sessions, statistics |
| Governance | Website vs KB comparison |
| Admin | Users, roles & permissions, branding, AI key, upload quotas, project code |

Everything is **project-scoped**: a user opens a project, and every record belongs to that project.

**Stack:** React 18 + Vite, Tailwind + shadcn/ui (`src/components/ui`), React Router, `@base44/sdk`
(entities, auth, integrations), Base44 backend functions (`base44/functions/*/entry.ts`).

**Folders**

```
src/pages/          one file per route (64 pages)
src/components/     feature folders (kb, quality, coaching, attendance, rf, sampling, exams, …) + ui/
src/lib/            all business logic, data loading, exports, calculations (106 modules)
src/hooks/          useLiveRefresh, useRfReminders, use-mobile, use-size
src/api/base44Client.js   the ONLY client to import (project scoping + caching + rate limiting)
base44/entities/    72 JSON schemas (data model + row-level security)
base44/functions/   backend functions (AI, email, notifications, screenshots)
base44/shared/      code shared by several backend functions
src/index.css       design tokens (colors, fonts)   tailwind.config.js maps them
```

---

## 2. Rules that break the app when ignored

### 2.1 Project scoping (most important)

`src/api/base44Client.js` wraps the SDK. While a project is open:

- every read of a **scoped entity** gets `project_id: <open project>` added to the query,
- every record created gets `project_id` stamped on it,
- records returned by `list`/`get` are filtered again in the browser.

**Never request a field projection on `list`/`get` without `project_id`** — the browser filter drops any
record that comes back without it, so the list silently returns **empty** and the screen looks broken
(this is exactly what made the Coaching to-do badge show 16 finished sessions as pending):

```js
// WRONG — every record is dropped by the project filter
Coaching.list('-conducted_at', 500, 0, ['id', 'scorecard_id', 'agent_name'])
// RIGHT
Coaching.list('-conducted_at', 500, 0, ['id', 'project_id', 'scorecard_id', 'agent_name'])
```

`filter(query, sort, limit, skip, fields)` is safe: the project filter is inside the query, server-side.

The scoped entity list lives in `SCOPED_ENTITIES` in `base44Client.js`. **Adding a new entity that carries
`project_id` means adding its name there**, otherwise every project sees the other projects' rows.

Screens that must read across all projects (project list, management dashboard) import `unscopedClient`.

### 2.2 Read shapes

```js
// positional arguments → plain array
const rows = await base44.entities.Coaching.list('-conducted_at', 500, 0);
// options object → a PAGE, read .items
const page = await base44.entities.Scorecard.filter({ pass_fail: 'Fail' }, { sort: '-created_date', limit: 50 });
page.items.forEach(...)
```
`count()` returns a number, `aggregate()` returns `{rows}`, `list({distinct:'x'})` returns `{items: values}`.

### 2.3 Rate limits (70 reads/minute per caller)

The app reads a lot; a burst of parallel calls shows up as *“Rate limit exceeded … retry after Ns”* and
pages that never finish loading. Rules:

- read every list you need with `fetchAllPages` (`src/lib/fetchAllPages.js`) instead of a big fixed limit,
- load independent datasets **sequentially** when a page opens several heavy lists (`for`/`await`, not `Promise.all`),
- reuse `listRetry.js` (`withRateLimitRetry`) and the client cache instead of adding retry loops,
- prefer `count()`/`aggregate()` over downloading rows to count them.

### 2.4 Roles, permissions and RLS

- Data access: `rls` block in each `base44/entities/*.jsonc`. Roles: `admin`, `operation`, `quality`,
  `manager`, `user` (agent), `client`. See `docs/DATA-MODEL.md`.
- Feature access: `src/lib/permissions.js` — one key per page/action (`coaching`, `attendance`,
  `coaching_edit`, `attendance_manual`, …). Routes are gated with `<PermissionRoute feature="…">`;
  buttons with `can(user.role, 'key')`. A project also chooses which pages/cards it shows
  (`Project.pages`, `Project.cards`).
- **Do not invent a new role**; add a permission key or a `User` field instead.

### 2.5 UI conventions

- Tailwind classes must be **literal strings** (no `bg-${color}-500`); dynamic values need a const map.
- Colors/fonts come from tokens in `src/index.css` (`bg-card`, `text-muted-foreground`, `font-heading`).
  Project branding (`Branding` entity) is applied by `src/lib/themeApply.js` / `ThemeApplier.jsx`.
- Icons only from `lucide-react`; alias an icon when its name clashes with a component
  (`import { Home as HomeIcon }`).
- Arabic/English mixed text always gets `dir="auto"`; UI strings for the KB go through
  `src/lib/i18n.js` / `LanguageContext`.
- Every delete goes through `askDelete()` (`src/lib/confirmDelete.js`).
- New page = new file in `src/pages` + one `<Route>` in `src/App.jsx` + a feature key in
  `permissions.js` (and `NAV` in `src/components/kb/AgentLayout.jsx` if it belongs in the sidebar).

---

## 3. Routing table (`src/App.jsx`)

All app routes are nested under `<ProtectedRoute>` and `<AgentLayout>` (sidebar + header + to-do list).

| Route | Page file | Feature key |
| --- | --- | --- |
| `/select-project` | `SelectProject.jsx` | (outside project) |
| `/management-dashboard` | `ManagementDashboard.jsx` | admin/owner only |
| `/` | `HomeRoute` → role home (`AgentHome.jsx` or `KnowledgeBase.jsx`) | — |
| `/knowledge-base` | `KnowledgeBase.jsx` | — |
| `/search` | `SearchResults.jsx` | — |
| `/article/:id` | `ArticleView.jsx` | — |
| `/browse` | `Browse.jsx` | `browse` |
| `/favorites` | `Favorites.jsx` | `favorites` |
| `/faq` | `FAQ.jsx` | `faq` |
| `/admin` | `AdminPanel.jsx` | `admin` |
| `/update-log` | `OnTimeUpdateLog.jsx` | `update_log` |
| `/content-review` | `ContentReview.jsx` | `content_review` |
| `/governance` | `WebsiteComparison.jsx` | `governance` |
| `/analytics` | `Analytics.jsx` | `analytics` |
| `/equality` | `equality/EqualityHome.jsx` | `quality` |
| `/equality/scorecards/new`, `/equality/scorecards/:id/edit` | `ScorecardForm.jsx` | `quality` |
| `/equality/evaluation/:id` | `ScorecardView.jsx` | `quality` |
| `/equality/analysis` | `equality/QualityAnalysis.jsx` | `quality` |
| `/equality/team-performance` | `equality/TeamPerformancePage.jsx` | `quality` |
| `/equality/calibration` | `equality/CalibrationPage.jsx` | `calibration` |
| `/equality/side-by-side` | `equality/SideBySidePage.jsx` | `quality` |
| `/equality/:slug` | `EqualityModule.jsx` → dashboard / reports / sample-size / sample-data / agents / scorecards / evaluation view | `quality` |
| `/my-evaluations` | `MyEvaluations.jsx` | `my_evaluations` |
| `/coaching` | `Coaching.jsx` | `coaching` |
| `/coaching/statistics` | `CoachingStatistics.jsx` | `coaching` |
| `/coaching/:id` | `CoachingView.jsx` | `my_evaluations` |
| `/my-coaching` | `MyCoaching.jsx` | `my_coaching` |
| `/exams` | `Exams.jsx` | `exams` |
| `/my-exams` | `MyExams.jsx` | `my_exams` |
| `/question-bank` | `QuestionBank.jsx` | `question_bank` |
| `/exam-generator` | `ExamGenerator.jsx` | `exam_generator` |
| `/attendance` | `AttendanceManagement.jsx` | `attendance` |
| `/my-attendance` | `MyAttendance.jsx` | `my_attendance` |
| `/attendance-guide` | `AttendanceGuide.jsx` | — |
| `/rf` | `RFProcess.jsx` | `rf_process` |
| `/rf/config` | `RFConfiguration.jsx` | `rf_config` |
| `/campaigns` | `OutboundCampaigns.jsx` | `outbound` |
| `/campaigns/:id` | `CampaignDetail.jsx` | `outbound` |
| `/campaigns/:id/work` | `CampaignWork.jsx` | `outbound` |
| `/campaigns/:id/stats` | `CampaignStats.jsx` | `outbound` |
| `/announcements` | `Announcements.jsx` | `announcements` |
| `/notifications` | `Notifications.jsx` | — |
| `/users` | `Users.jsx` | `users` |
| `/roles` | `Roles.jsx` | `roles` |
| `/projects` | `Projects.jsx` | `projects` |
| `/settings` | `Settings.jsx` (project branding/theme) | `admin` |
| `/branding` | `Branding.jsx` (system identity) | admin |
| `/user-guide` | `UserGuide.jsx` | — |
| `/project-code` | `ProjectCode.jsx` | `project_code` |
| `/scorecard-bundle` | `ScorecardBundle.jsx` | `project_code` |
| Auth | `Login`, `Register`, `ForgotPassword`, `ResetPassword`, `Mfa`, `OAuthConsent` | public |

Auth pages are platform boilerplate: email/password + MFA (`loginWithMfa`), Google
(`signInWithProvider`), register → OTP → `verifyOtp`. **Do not re-implement them.**

---

## 4. Cross-cutting systems

### 4.1 Sign-in, project and identity
`src/lib/AuthContext.jsx` (session + user), `ProjectContext.jsx` (chosen project survives reload,
cleared on sign-out), `useSystemBranding.js` (system name/logo shown outside a project),
`useBranding.js` (per-project name, logo, theme). `ProjectSwitcher.jsx` in the header switches project.
`projectMembership.js` decides who may open a project (`Project.members`).

### 4.2 Notifications and to-do list
- `notify.js` creates `Notification` records; `notificationsStore.js` keeps one shared unread copy;
  `NotificationBell.jsx` shows them; `notificationSource.js` maps each to its page.
- **To-do list** (`src/components/kb/TodoList.jsx`) shows *pending work only*, per page, from
  `src/lib/pendingCounts.js`: sample cases to evaluate, calibration tasks, exams, unacknowledged
  coaching, evaluations that still need coaching (`pendingCoaching.js`), RF stages on your role,
  today's attendance approvals. Counts are cached ~1 min; a number that is not real is a bug —
  check the read shape/projection before touching the UI.

### 4.3 Live data
`useLiveRefresh(['Scorecard','Coaching'], cb)` subscribes to entity changes and re-runs a page's loader.
Use it instead of polling timers.

### 4.4 Exports
All Excel exports use `exceljs` through `src/lib/styledExcelExport.js` (branded header, colors,
borders, frozen rows). CSV through `csvExport.js`. One module per module:
`coachingExport`, `qualityAnalysisExport`, `calibrationExport`, `teamPerformanceExport`,
`rfExport`, `updateLogExport`, `contentReviewExport`, `reportExport`, `examExport`,
`campaignStats` (CSV), `attendanceExcel`, `coachingStatsExport`, `scorecardExport`.

### 4.5 Guides
`src/pages/UserGuide.jsx` + `src/lib/guide/*` (content split per module: `contentPlatform`,
`contentKnowledge`, `contentQuality`, `roles`, `index`) render the in-app manual; screenshots come from
the `captureGuideScreenshots` backend function into `GuideScreenshot`. `AttendanceGuide.jsx` is the
standalone attendance manual.

---

## 5. Module guides

Each module lists: **pages**, **components**, **logic**, **data**, and *where to change what*.

### 5.1 Knowledge Base — agent side
**Pages:** `AgentHome.jsx` (role home: announcements, categories, usage), `KnowledgeBase.jsx` (card grid
with pending badges), `Browse.jsx` (category + search browsing), `SearchResults.jsx`, `ArticleView.jsx`,
`Favorites.jsx`, `FAQ.jsx` (most-searched queries).
**Components:** `kb/CategoryIcon`, `kb/ArticleCard`, `kb/SearchBar`, `kb/WeeklyUpdates`,
`kb/ArticleParagraphs`, `kb/KBUsageSection`, `kb/ArticleViewersDialog`, `kb/BackToKnowledgeBase`.
**Logic:** `kbSearch.js` (client-side relevance scoring, Arabic punctuation normalization),
`articleFields.js` (field projection for lists — the only place a projection should live),
`kbCategories.js` (session cache), `kbUsage.js` (view logs → `KBViewLog`), `articleDiff.js`,
`announcements.js`.
**Data:** `Article`, `Category`, `TaskType`, `Favorite`, `Feedback`, `IncorrectReport`, `SearchLog`,
`KBViewLog`, `Announcement`.
*Change search ranking* → `kbSearch.js`. *Change list columns/projection* → `articleFields.js`.
*Change the article page layout* → `ArticleView.jsx` + `kb/ArticleParagraphs.jsx`.

### 5.2 Knowledge Base — administration
**Pages:** `AdminPanel.jsx` (article CRUD, audit trail, feedback/incorrect reports, general update,
upload quotas), `ContentReview.jsx` (monthly review), `OnTimeUpdateLog.jsx` (update SLA),
`WebsiteComparison.jsx` (governance).
**Components:** `admin/GeneralUpdateTab`, `admin/UploadQuotasCard`, `kb/UpdateSourceDialog`,
`kb/ArticleAuditHistory`, `kb/ArticleLegacyContent`, `kb/UpdateLogTable`, `kb/UpdateSlaConfigCard`,
`review/*`.
**Logic:** `kbUpdate.js` (request → publish → SLA hours/on-time), `articleAudit.js` (what changed and
by whom), `contentReview.js` (5 checks, score, result), `contentReviewExport.js`, `updateLogExport.js`,
`governance.js`, `uploadQuota.js`, `fetchAllPages.js`.
**Data:** `Article`, `ArticleVersion`, `ArticleAuditLog`, `ContentReview`, `ContentReviewConfig`,
`SourceWebsite`, `WebsiteScan`, `ContentComparison`, `GovernanceAuditLog`, `UploadQuota`, `UploadLog`.
*Change SLA hours* → `KBUpdateConfig` record + `kbUpdate.js`. *Add a content check* → `contentReview.js`
(`CHECKS`) + `review/ContentReviewForm.jsx` + the export.

### 5.3 Quality Management — scorecards & evaluations
**Pages:** `equality/EqualityHome.jsx` (QM landing cards with pending badges), `equality/EqualityScorecards.jsx`,
`ScorecardForm.jsx` (create/edit a scorecard: sections, questions, non-scorable info, custom fields),
`ScorecardView.jsx` (fill an evaluation), `equality/EvaluationView.jsx`, `MyEvaluations.jsx` (agent's own),
`equality/EqualityAgents.jsx`.
**Components:** `scorecard/ScorecardEditor`, `SectionEditor`, `SectionBlock`, `ScorecardQuestion`,
`NonScorableSection`, `ScoreActionBar`, `EvaluationTimer`, `EvalInfoFieldEditor`, `DropListEditor`,
`CascadeMapEditor`, `ScorecardProfileEditor`, `ScorecardsTab`, `ScorecardConfigDialog`,
`evaluations/EvaluationCard`, `AgentCombobox`.
**Logic:** `scorecardConfig.js` / `scorecardConfigLoader.js` (monitoring types, defaults),
`evalTransaction.js`, `dashboardStats.js` (per-evaluation accuracy), `evaluationTime.js` (time to complete),
`metrics/score.js` (scoring math), `assignments.js`, `cascadeData.js`, `droplistData.json`,
`fetchAllScorecards.js` (**the** scorecard reader: paginates 2000 at a time and excludes calibration,
RF additional call and side-by-side monitoring types).
**Data:** `Scorecard`, `ScorecardSection`, `ScorecardProfile`, `EvalInfoField`, `DropList`, `CascadeMap`,
`QAScorecard`, `Agent`, `SampleTransaction`.
*Add a question type* → `scorecard/ScorecardQuestion.jsx` + `metrics/score.js` + `scorecardExport.js`.
*Add an evaluation field* → `EvalInfoField` (configurable, no code) or a `Scorecard` field + form + exports.
*Change the score formula* → `src/lib/metrics/score.js` only.

### 5.4 Quality Management — analysis & team performance
**Pages:** `equality/QualityAnalysis.jsx` (mistakes, non-scorable, custom analysis, export),
`equality/TeamPerformancePage.jsx` (per-team evaluations, coaching, mistakes, charts).
**Components:** `quality/analysis/*` (`AnalysisCard`, `MistakeAreaCard`, `AttributeMistakesCard`,
`ResponsibilityCard`, `CoreIssueCard`, `CommentThemesCard`, `ValidHoldCard`, `EvaluationTimeCard`,
`CustomAnalysisCard`, `AddCustomAnalysisDialog`, `TreeView`, `AnalysisFilters`, `AnalysisBar`,
`ExportButton`), `quality/TeamPerformance*` (`Card`, `Kpis`, `Table`, `TableCard`, and 4 charts).
**Logic:** `qualityAnalysis.js`, `qualityAnalysisExport.js`, `teamPerformance.js`,
`teamPerformanceExport.js`, `responsibilityMap.js`, `dashboardStats.js`, `evaluationTime.js`.
**Data:** `Scorecard` (read-only aggregations), `Coaching`, `Agent`, `AttendanceSchedule` (working time).
*Add an analysis card* → build the aggregation in the lib, then a component in `quality/analysis/`,
then add it to the page and to the export.

### 5.5 Calibration
**Pages:** `equality/CalibrationPage.jsx`.
**Components:** `calibration/*` (`NewCalibrationDialog`, `CalibrationList`, `CalibrationDetail`,
`AssignEvaluatorsCard`, `SubmissionsCard`, `CalibrationComparison`, `ManagerApprovalCard`,
`ExpertCasesCard`, `MyCalibrationTasks`, `CalibrationConfigDialog`, `EditCalibrationDialog`).
**Logic:** `calibration.js` (monitoring type constant, helpers), `calibrationConfig.js` (thresholds that
trigger a calibration), `calibrationExport.js` + `calibrationExportSheets.js`.
**Data:** `Calibration`, `CalibrationCase`, `CalibrationAssignment`, `CalibrationConfig`.
Calibration evaluations use their own monitoring type and are excluded from every other screen.

### 5.6 Side by Side
**Pages:** `equality/SideBySidePage.jsx`; agent view `sidebyside/MySideBySide.jsx`.
**Components:** `sidebyside/*` (`SideBySideDialog`, `SideBySideEvaluationView`, `SideBySideDetail`,
`SideBySideDashboard`, `AnalysisCard`, `SideBySideExportDialog`).
**Logic:** `sideBySide.js` (options, reasons, export), `sideBySideAnalysis.js` (dashboard aggregations).
**Data:** `SideBySide`, plus the linked `Scorecard` evaluation. The session is conducted **inside the
modal** (no new tab) and pre-fills scores, status, service mapping, RCA, strengths/weaknesses and feedback.

### 5.7 Coaching
**Pages:** `Coaching.jsx` (queue: every evaluation below 100% and whether it was coached),
`CoachingStatistics.jsx` (per agent, per month, SLA + duration), `CoachingView.jsx` (one session),
`MyCoaching.jsx` (agent acknowledges + writes feedback).
**Components:** `coaching/ConductCoachingDialog` (pre-filled from the evaluation), `ManualCoachingDialog`,
`MultiTransactionCoachingDialog`, `CoachingTypeChooser`, `CoachingFieldConfigDialog`,
`CoachingStatsPanel`, `CoachingSessionHistory`, `CoachingCategoryBadge`, `TransactionCard`.
**Logic:** `coachingData.js` (auto-fill map scorecard → coaching; **field ids for valid hold/AHT are
intentionally swapped in the config**), `coachingTxFields.js`, `coachingSla.js` (deadline = first working
day after the evaluation, skipping Fridays and OFF/ANNUAL days), `coachingStats.js`,
`coachingSessionStats.js`, `coachingExport.js`, `coachingStatsExport.js`, `pendingCoaching.js`
(the to-do number: evaluations with no coaching session, matched by `scorecard_id` then agent+transaction).
**Data:** `Coaching`, `CoachingFieldConfig`, `Scorecard`.
*A session is “done”* when the agent acknowledged it (`agent_acknowledged`). *RF coaching* carries
`coaching_category = 'RF Coaching Session'` and `rf_process_id` (see `rfCoaching.js`).

### 5.8 Sampling
**Pages:** `equality/SampleSizePage.jsx`, `equality/SampleDataPage.jsx` (tabs: upload, randomization,
distribution, monitoring, history).
**Components:** `sampling/*` (`CalculatorTab`, `RandomizationTab`, `MonitoringTab`, `HistoryTab`,
`AgentSamplePanel`, `AgentMonitoring`, `RejectSampleDialog`).
**Logic:** `sampleSize.js` (COPC math), `samplingCycle.js` (week/day cycles), `samplingData.js`
(evaluator roles), `agentSampling.js` (weekly allocation per agent), `fetchAllPages`.
**Data:** `SampleSizeCalc`, `SampleTransaction`, `SampleDistribution`, `SamplingProject`,
`SamplingAuditLog`, `Agent`.
*Change the sample-size formula* → `sampleSize.js` only. *Change who can be an evaluator* →
`samplingData.js`.

### 5.9 Attendance
**Pages:** `AttendanceManagement.jsx` (tabs: dashboard, schedule upload, schedule, live monitoring,
breaks, overtime, leave, reports, settings — role filtered), `MyAttendance.jsx` (agent: log in/out,
breaks, overtime, requests), `AttendanceGuide.jsx`.
**Components:** `attendance/*` (25 files: `AttendanceDashboard`, `ScheduleUpload`, `ScheduleViewer`,
`LiveMonitoring`, `BreakManagement`, `BreakBookingOverview`, `BreakSlotPicker`, `ShortBreakRequestor`,
`ShortBreakApprovals`, `OvertimeManagement`, `LeaveApprovals`, `LeaveRequestDialog`,
`AttendanceReports`, `AttendanceSettings`, `ManualAttendanceDialog`, `ManualBreakDialog`,
`UndoLogoutDialog`, `AbsenceReasonDialog`, `RecordNoteDialog`, `AgentStatusSelector`,
`AttendancePopup`, `EventPopup`, `LiveDuration`), `users/AssignmentSelect`, `users/DeactivateUserDialog`.
**Logic:** `attendanceCalculations.js` (KPIs: apply minimum, adherence, conformance, worked time),
`attendanceKpis.js` (single source for dashboard cards), `attendanceData.js` (loaders),
`attendanceExcel.js` (template, parsing, validation, export), `attendanceCorrection.js` (undo logout),
`manualEntry.js`, `absenceReasons.js`, `shiftRange.js`, `schedulePublish.js` (publish = upsert),
`deviceInfo.js`, `notificationsStore.js`.
**Data:** `AttendanceSchedule`, `AttendanceRecord`, `AttendanceActivity`, `BreakReservation`,
`ShortBreakRequest`, `LeaveRequest`, `OvertimeAssignment`, `AttendanceSetting`, `AttendanceAuditLog`.
Rules: attendance can only be logged **today**; an approved leave request is required to log out early;
undoing a logout needs the `attendance_manual` permission.

### 5.10 RF Process
**Pages:** `RFProcess.jsx` (case list, map, timeline, stage actions), `RFConfiguration.jsx` (steps,
actions, routing, evaluation rules).
**Components:** `rf/*` (23 files: `RFCaseList`, `RFCaseDetail`, `RFProcessMap`, `RFTimeline`, `RFStageRow`,
`RFStagePanel`, `RFStageDialog`, `RFStageDetailsDialog`, `RFStepCard`, `RFScenariosCard`,
`RFScenarioRow`, `RFFilters`, `RFModal`, `RFFeedbackDialog`, `RFCoachingDialog`, `RFShadowDialog`,
`RFTrainingDialog`, `RFAssessmentBuilder`, `RFAssessmentTake`, `RFAssessmentConfirm`,
`RFViewEvaluation`, `RFViewAssessment`, `RFViewCoaching`, `RFNotificationPopup`).
**Logic:** `rfProcess.js` (stage machine), `rfConfig.js` (process + evaluation config),
`rfAssessment.js` (assessment = real exam, assigned and taken like one), `rfCoaching.js`,
`rfAutoTrigger.js` (opens a case when evaluations meet the rule), `rfReminders.js` + `hooks/useRfReminders.js`,
`rfExport.js` + `rfExportData.js` + `rfExportSteps.js` + `rfExportDashboard.js`.
**Data:** `RFProcess`, `RFEvent`, `RFConfig`, `Coaching`, `Scorecard`, `ExamAssignment`, `Notification`.

### 5.11 Exams
**Pages:** `Exams.jsx` (manage, assign, results, month breakdown), `MyExams.jsx` (agent),
`QuestionBank.jsx`, `ExamGenerator.jsx` (AI wizard).
**Components:** `exams/*` (`ExamForm`, `AssignExam`, `ExamResults`, `ExamMonthBreakdown`,
`GenerateExamWizard`, `GeneratedQuestionsEditor`, `QuestionBankPicker`, `TakeExam`,
`ExamDetailModal`, `ReassessmentDialog`), `ai/GroqKeyCard`.
**Logic:** `examQuestions.js` (question types), `examGeneration.js` (browser-side generation),
`fileQuestions.js` + `browserDocText.js` (read an uploaded file in the browser, no credits),
`groqClient.js` (Groq calls with the key from `AIConfig`), `examExport.js`.
**Backend:** `generateExam`, `generateQuestionBank`, `generateQuestionsFromFile`, `testGroqKey`.
**Data:** `Exam`, `ExamAssignment`, `QuestionBank`, `Article`, `AIConfig`.

### 5.12 Outbound campaigns
**Pages:** `OutboundCampaigns.jsx`, `CampaignDetail.jsx` (agents, import data, custom fields),
`CampaignWork.jsx` (agent dialer: next record → form → submit → New/Break/Meeting),
`CampaignStats.jsx`.
**Components:** `campaign/*` (`CampaignForm`, `ImportData`, `AssignAgentsPanel`, `CustomFieldsBuilder`,
`CustomFieldForm`, `WelcomeParagraphsEditor`, `CampaignGlobalStats`).
**Logic:** `campaignStats.js` (CSV parse, session/record aggregation, export).
**Data:** `OutboundCampaign`, `CampaignRecord`, `CampaignSession`.

### 5.13 Announcements
**Page:** `Announcements.jsx`. **Components:** `announcements/*` (`AnnouncementCard`, `AnnouncementDialog`,
`AnnouncementPopup` (full-screen popup), `AnnouncementViewDialog`, `RecipientsPicker`).
**Logic:** `announcements.js` (recipients, visibility), `notify.js`; backend `getAnnouncementRecipients`.
**Data:** `Announcement`, `AnnouncementView`, `Notification`.

### 5.14 Analytics & reports
**Pages:** `Analytics.jsx` (KB usage report), `equality/Dashboard.jsx` (QA dashboard),
`equality/Reports.jsx` (QA reports), `AgentPerformance.jsx`, `equality/EvaluationView.jsx`.
**Logic:** `dashboardStats.js`, `reportExport.js`, `templateReport.js`, `csvExport.js`,
`styledExcelExport.js`, `fetchAllScorecards.js`.
All of these read scorecards through `fetchAllScorecards` so calibration / RF-feedback / side-by-side
evaluations never leak into the numbers.

### 5.15 Management dashboard (cross-project)
**Page:** `ManagementDashboard.jsx`. **Components:** `dashboard/KpiTile`, `ProjectKpis`, `ProjectCharts`,
`ComparisonTable`, `ComparisonCharts`, `MetricBarChart`.
**Logic:** `managementMetrics.js` — reads every project's data with `unscopedClient`, aggregates once per
project (evaluations, sampling, coaching, attendance, RF, team, updates), caches 5 minutes.
*Add a KPI* → aggregate in `managementMetrics.js`, show it in `ProjectKpis.jsx` / `ComparisonTable.jsx`
and in the project charts if it needs a chart.

### 5.16 Admin & settings
**Pages:** `Users.jsx` (invite, roles, deactivate, assignments), `Roles.jsx` (per-role feature toggles),
`Projects.jsx` (create/edit/delete projects, members, features), `SelectProject.jsx` (project chooser),
`Settings.jsx` (project branding + theme + presets), `Branding.jsx` (system name/logo),
`ProjectCode.jsx` (generated code/documentation browser), `ScorecardBundle.jsx` (export bundle).
**Components:** `projects/*`, `projectcode/*` (`FileTree`, `CodeViewer`), `ThemeSettings`,
`FeaturePicker`, `ProjectMembersDialog`, `users/*`.
**Logic:** `permissions.js`, `projectSettings.js`, `projectMembership.js`, `themePresets.js`,
`themeApply.js`, `useBranding.js`, `useSystemBranding.js`, `fetchAllPages`.
**Data:** `Project` (members live in its `members` array — there is no separate member entity),
`RolePermission`, `Branding`, `SystemBranding`, `DirectoryUser`, `Invitation`, `User`.
Only admins may create/edit/delete projects. Access is invitation-only.

### 5.17 Auth pages
`Login`, `Register`, `ForgotPassword`, `ResetPassword`, `Mfa`, `OAuthConsent` + `components/AuthLayout`,
`MfaFlow`, `MfaManage`, `MfaParts`, `GoogleIcon`, `lib/authMfa.js`, `lib/authMfaFlow.js`,
`lib/authReturnTo.js`. Platform boilerplate — restyle only on request, never shortcut the OTP or MFA steps.

---

## 6. Shared library index (`src/lib`)

| File | Purpose |
| --- | --- |
| `AuthContext.jsx` | session, user, loading, logout, redirect to login |
| `ProjectContext.jsx` | chosen project (persisted), scoping hand-off to the client |
| `LanguageContext.jsx` / `i18n.js` | EN/AR UI language for the KB |
| `permissions.js` | feature keys per role (`can`, `DEFAULT_PERMISSIONS`) |
| `projectSettings.js` / `projectMembership.js` | per-project settings, who may open a project |
| `listRetry.js` / `fetchAllPages.js` / `fetchAllScorecards.js` | rate-limit-safe reading |
| `query-client.js` | React Query defaults (no retry storms) |
| `pendingCounts.js` / `pendingCoaching.js` | to-do list numbers |
| `notify.js` / `notificationsStore.js` / `notificationSource.js` | notifications |
| `kbSearch.js` / `kbCategories.js` / `kbUsage.js` / `articleFields.js` / `articleDiff.js` | KB search, cache, views, list projection, diffs |
| `kbUpdate.js` / `articleAudit.js` / `uploadQuota.js` | update SLA, audit trail, upload limits |
| `contentReview.js` / `contentReviewExport.js` / `updateLogExport.js` / `governance.js` | KB quality & governance |
| `scorecardConfig.js` / `scorecardConfigLoader.js` / `metrics/score.js` / `dashboardStats.js` / `evaluationTime.js` / `evalTransaction.js` | evaluation config, scoring, accuracy, timing |
| `qualityAnalysis.js` / `qualityAnalysisExport.js` / `responsibilityMap.js` | QM analysis |
| `teamPerformance.js` / `teamPerformanceExport.js` | QM team view |
| `calibration.js` / `calibrationConfig.js` / `calibrationExport.js` / `calibrationExportSheets.js` | calibration |
| `sideBySide.js` / `sideBySideAnalysis.js` | side-by-side |
| `coachingData.js` / `coachingTxFields.js` / `coachingSla.js` / `coachingStats.js` / `coachingSessionStats.js` / `coachingExport.js` / `coachingStatsExport.js` | coaching |
| `sampleSize.js` / `samplingCycle.js` / `samplingData.js` / `agentSampling.js` | sampling |
| `attendanceCalculations.js` / `attendanceKpis.js` / `attendanceData.js` / `attendanceExcel.js` / `attendanceCorrection.js` / `manualEntry.js` / `absenceReasons.js` / `shiftRange.js` / `schedulePublish.js` / `deviceInfo.js` | attendance |
| `rfProcess.js` / `rfConfig.js` / `rfAssessment.js` / `rfCoaching.js` / `rfAutoTrigger.js` / `rfReminders.js` / `rfExport*.js` | RF process |
| `examQuestions.js` / `examGeneration.js` / `fileQuestions.js` / `browserDocText.js` / `groqClient.js` / `examExport.js` | exams & AI |
| `campaignStats.js` | outbound campaigns |
| `announcements.js` | announcements |
| `assignments.js` / `agentUsers.js` / `agentSampling.js` | agent roster & ownership |
| `export helpers`: `styledExcelExport.js`, `csvExport.js`, `reportExport.js`, `templateReport.js`, `scorecardExport.js` | exports |
| `themeApply.js` / `themePresets.js` / `useBranding.js` / `useSystemBranding.js` | branding & theme |
| `confirmDelete.js` | typed-code delete confirmation |
| `guide/*` | in-app user guide content |

---

## 7. Component folders

`ui/` shadcn primitives · `kb/` knowledge base & layout · `admin/` KB admin · `review/` content review ·
`scorecard/` scorecard editor & evaluation form · `quality/` analysis & team performance ·
`calibration/` · `sidebyside/` · `coaching/` · `sampling/` · `attendance/` · `rf/` · `exams/` ·
`campaign/` · `announcements/` · `dashboard/` (management dashboard) · `projects/` · `users/` ·
`projectcode/` · `guide/` · `ai/` · `common/DataState` (loading/empty/error wrapper) ·
root: `AgentLayout`, `ProtectedRoute`, `RoleRoutes`, `ThemeApplier`, `ThemeSettings`, `TodoList`,
`NotificationBell`, `PendingBadge`, `ProjectSwitcher`, `ConfirmProvider`, `AuthLayout`, `Mfa*`.

---

## 8. Backend functions (`base44/functions`)

| Function | Purpose |
| --- | --- |
| `generateExam`, `generateQuestionBank`, `generateQuestionsFromFile` | AI question generation |
| `testGroqKey` | validate the saved Groq key |
| `extractArticle`, `splitArticle`, `splitExistingArticle` | parse and split uploaded documents into articles |
| `translateArticleFields` | EN ↔ AR translation of article fields |
| `compareWithKB`, `scanWebsite` | governance: website vs KB comparison |
| `notifyUsersOnArticleUpdate` | notifications when an article changes |
| `getAnnouncementRecipients`, `getAssignableAgents`, `getSamplingEvaluators`, `getUserStats` | role-aware lists/stats that must not be trusted to the client |
| `captureGuideScreenshots` | screenshots for the user guide |
| `verifyInvitation` | invitation-only sign-up check |

Secrets used: `VKB` (Groq key fallback), `GUIDE_SHOT_EMAIL` / `GUIDE_SHOT_PASSWORD`.
Shared code lives in `base44/shared/` (`groq.ts`, `documentText.ts`, `openaiQuestions.ts`).

---

## 9. Recipes

**Add a field to evaluations** — prefer configuration: `EvalInfoField` (label, type, options, required)
needs no code; the form, the coaching auto-fill (`coachingData.js`) and the exports pick it up. Only add a
`Scorecard` schema field when the value is structural, then update: `ScorecardForm`/`ScorecardView`,
`scorecardExport.js`, `coachingData.js`, `qualityAnalysis.js` if it is analysed.

**Add a page** — new `src/pages/X.jsx` → import + `<Route>` in `src/App.jsx` (inside `AgentLayout`,
wrapped in `PermissionRoute` if it is not for everyone) → feature key in `permissions.js` → nav entry in
`AgentLayout.jsx` (`NAV`) → card in `KnowledgeBase.jsx`/`EqualityHome.jsx` if it belongs there.

**Add a permission** — `permissions.js` (key + default per role + path), then `can()` in the UI and
`<PermissionRoute feature>` on the route. Never hardcode `role === 'admin'` in a new feature.

**Add a KPI/card** — aggregate in the module's lib (never in JSX), render with `dashboard/KpiTile` or a
local card, add it to the matching Excel export.

**Change a deadline/SLA** — coaching → `coachingSla.js`; KB update → `kbUpdate.js` + `KBUpdateConfig`;
RF → `rfReminders.js`.

**Add an export column** — the module's export lib only (`coachingExport.js`, `rfExportData.js`, …);
the styled workbook builder is `styledExcelExport.js`.

---

## 10. Debugging playbook

| Symptom | Look at |
| --- | --- |
| A list is empty although data exists | field projection missing `project_id` on `list`/`get`; entity not in `SCOPED_ENTITIES`; RLS role; wrong `project_id` on records |
| A badge/to-do shows work that is done | the count lib (`pendingCounts.js`, `pendingCoaching.js`) — check the read shape, the projection and the cache TTL; verify with real records before touching the UI |
| Page never stops loading / “Rate limit exceeded” | parallel heavy reads; use `fetchAllPages`, sequential loading, `withRateLimitRetry`; check the module's loader |
| Numbers differ between two screens | each screen must use the shared lib (`fetchAllScorecards`, `attendanceKpis`, `metrics/score`, `dashboardStats`) — never a local re-implementation |
| `page.items is undefined` | a `filter/list` call with an options object returns a page |
| Styling vanished | dynamic Tailwind class (`bg-${x}-500`) or a class not in `tailwind.config.js` |
| Blank page after adding a route | component not exported default, or a missing import name |
| Agent can't log attendance | role/permission key, today-only rule, approved leave requirement |
| Coaching/attendance times wrong | timezone is Asia/Amman; dates are stored as `YYYY-MM-DD` strings, times as `HH:mm` |
| A published change is not visible | the app must be re-published (Publish button in the editor) |

**Verification habit:** after a change, read the file back and trace the user action end to end
(route → page → lib → entity → render) before reporting it as fixed.
