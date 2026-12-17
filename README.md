# Monz Assess — Coding & Technical MCQ Examination Platform

A full-stack, production-ready online technical examination and ranking platform covering **HTML5**, **CSS3**, **Bootstrap 5**, and **JavaScript (ES6+)**.

## Features Implemented

- **Student & Admin Portals**: Secure salted `scrypt` password hashing + JWT role-based authentication (`profiles` & `admin_users`), account activation/disabling, and protected API routes.
- **400+ Original Question Bank + 12 Coding Challenges**:
  - 100 original MCQs per subject (`HTML5`, `CSS3`, `Bootstrap 5`, `JavaScript`) with exact **30% Beginner / 40% Intermediate / 30% Advanced** distribution.
  - Randomized 25-MCQ selection per attempt (avoiding repeats across attempts) + independent A/B/C/D option shuffling persisted in `attempt_questions` so refreshing cannot reshuffle an active exam.
- **Dedicated Distraction-Free Fullscreen Exam Interface**:
  - Browser Fullscreen API integration, exit detection overlay with re-enter flow, `visibilitychange` tab-switch tracking (`exam_event_logs`), and navigation warning.
  - Server-authoritative fresh **25-second** timer per MCQ (Green `>10s`, Orange `5–10s`, Red `1–4s`) and **5-minute** timer for the final programming challenge.
  - **CodeMirror 5** editor with syntax highlighting, line numbers, auto-save, isolated `<iframe sandbox="allow-scripts">` preview for HTML/CSS/Bootstrap, and isolated `worker_threads` + `vm` sandbox execution for JavaScript.
- **Automatic Evaluation & PDF Reports**:
  - 25 MCQ marks (`+1` each) + 10 Programming marks (`35` total), configurable passing percentage (`50%` default).
  - Post-submission detailed breakdown (answers & explanations hidden until submission) + client-side PDF download (`jsPDF`).
- **Global & Subject-Wise Leaderboard**:
  - Gold/Silver/Bronze podium + Rank 4+ table across Overall, HTML, CSS, Bootstrap, and JavaScript tabs with Today / This Week / This Month / All Time filters and rank movement indicators.
  - Server-side `RANK()` calculation prioritizing total marks, average percentage, programming score, and fastest completion time—with zero email/password exposure.
- **Full Admin Dashboard**:
  - KPIs, subject analytics, MCQ & Programming Question CRUD, CSV bulk import, student management & individual performance view, exam timer/threshold configuration, results CSV export, and leaderboard period reset/export.

## Quick Start (Local Mode — Works Out of the Box)

```bash
npm install
npm run seed
npm start
```

Open `http://localhost:3000`:
- **Student Registration / Login**: Register a real student account via **Create Account** on `/index.html`.
- **Initial Admin**: Configured via `.env` (`DEFAULT_ADMIN_EMAIL` / `DEFAULT_ADMIN_PASSWORD`, defaults to `admin@codeassess.pro` / `Admin@2026!`) at `/admin.html`.

## Supabase Setup (PostgreSQL + RLS + Edge Functions)

Complete Supabase SQL migrations and Edge Functions are included in `supabase/`:
1. `supabase/migrations/001_schema.sql` — All 15 relational tables & indexes (`profiles`, `subjects`, `questions`, `programming_questions`, `exams`, `exam_attempts`, `attempt_questions`, `student_answers`, `programming_submissions`, `exam_results`, `admin_users`, `exam_event_logs`, `leaderboard_snapshots`, `student_rankings`, `subject_rankings`).
2. `supabase/migrations/002_rls_and_rpc.sql` — Row Level Security policies preventing question-bank leakage and `refresh_leaderboards()` PostgreSQL RPC.
3. `supabase/migrations/003_seed_data.sql` — All 400 MCQs and 12 programming challenges.
4. `supabase/functions/exam-engine/index.ts` — Supabase Edge Function for authoritative exam start and finalization.

## Verification

```bash
npm test
```
