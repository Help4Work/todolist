# Multi-User Todo List Challenge

## Overview

This challenge extends a basic Todo List application into a multi-user system with role-based access control. The core idea is to transform a simple task management app into a collaborative platform where an **admin** manages the global todo list, and **users** (applicants) can apply to individual items, track their own progress, and report on their assignments. Users can only interact with items they've applied to, preventing duplicates and ensuring accountability.

The system emphasizes security, email-based verification, and scalability. By the end, you'll have a full-stack app deployable via Docker Compose.

### Learning Objectives
- Implement authentication and authorization (admin vs. user roles).
- Handle multi-user data isolation (users see only their own applications).
- Integrate email services (using Resend) for user verification and notifications.
- Design a flexible database schema for todos, users, and applications.
- Containerize the app for easy deployment.

## Features

### Core Functionality
- **Admin Role**:
  - Create, read, update, and delete (CRUD) todo items.
  - View all todo items and all user applications (including states and reports).
  - Manage user accounts (e.g., approve registrations or view reports).

- **User (Applicant) Role**:
  - Register/login via email (using Resend for verification emails).
  - View the global todo list (read-only).
  - Apply to **only one instance** of a todo item per user (no duplicates; multiple users can apply to the same item).
  - View and manage **only their own applications** (e.g., update status, add reports).
  - Report on their assigned item from a personal dashboard (e.g., notes, progress updates).
  - Receive email notifications for application confirmations or status changes.

### Data Model
- **Todos**: Global list managed by admin (title, description, status: open/assigned/completed).
- **Users**: Email-based accounts with roles (admin or user).
- **Applications**: Junction table linking users to todos (user_id, todo_id, status: applied/in-progress/completed, reports: array of notes).
  - Constraints: Unique (user_id, todo_id) to prevent duplicates.
  - Users can have multiple applications (to different todos), but only one per todo.

### Security & Constraints
- Users cannot manage global todos—only apply and self-report.
- Email uniqueness for registration (verified via Resend).
- Admin-only access to aggregated views (e.g., dashboard showing all applications).

## Tech Stack
Choose your preferred stack, but ensure it's containerizable. Suggestions:
- **Backend**: Node.js (Express), Python (FastAPI/Flask), or Go.
- **Frontend**: React, Vue, or vanilla JS (with a simple UI for lists, forms, and dashboards).
- **Database**: Any of the following (pick one and justify in your README):
  - Simple: Supabase (Postgres-based, with auth) or Firebase (NoSQL, real-time).
  - Advanced: PostgreSQL (relational, for ACID compliance) or MongoDB (NoSQL, flexible schemas).
- **Auth**: JWT or session-based; integrate with database or Supabase/Firebase Auth.
- **Email**: Resend (API for transactional emails—sign up for a free API key).
- **Deployment**: Docker Compose (for local dev/prod simulation).

## Tasks

### Phase 1: Setup & Basic Auth (1-2 days)
1. Initialize a full-stack project with backend, frontend, and database.
2. Implement user registration/login with email verification (send OTP or magic link via Resend).
3. Add role-based auth: Seed an admin user; new users default to "applicant".
4. Basic API endpoints: `/auth/register`, `/auth/login`, `/todos` (GET for users, full CRUD for admin).

### Phase 2: Todo Management & Applications (2-3 days)
1. Admin CRUD for todos (protected routes).
2. User application endpoint: `POST /apply/:todoId` (check for duplicates via email/user_id).
3. Update application status: `PATCH /applications/:id` (user-only for own apps).
4. Personal dashboard: GET `/my-applications` (filter by user_id).

### Phase 3: Reporting & Admin Views (1-2 days)
1. Add reporting: `POST /reports/:applicationId` (append notes; user-only).
2. Admin dashboard: GET `/admin/applications` (all data, paginated).
3. Email notifications: On apply, status change, or report submission.

### Phase 4: Polish & Deploy (1 day)
1. Frontend UI: Lists for todos/applications, forms for apply/report, role-conditional views.
2. Error handling, validation (e.g., no duplicate applies).
3. Dockerize: `docker-compose up` starts backend, frontend, DB.
4. Tests: Unit/integration for auth and APIs (bonus).

## Acceptance Criteria
- [ ] App runs locally via `docker-compose up`.
- [ ] Admin can fully manage todos; users cannot.
- [ ] Users apply to todos via email-auth; duplicates blocked.
- [ ] Multiple users can apply to one todo.
- [ ] Users see/edit only their applications/reports.
- [ ] Admin sees everything.
- [ ] Emails sent via Resend (e.g., "Application confirmed!").
- [ ] Clean, responsive UI.
- [ ] README with setup, API docs, and schema diagram.

## Setup Instructions

### Prerequisites
- Docker & Docker Compose installed.
- Resend API key (get from [resend.com](https://resend.com)).
- Node/Python/etc. for local dev (optional).

### Quick Start
1. Clone/fork this repo.
2. Copy `.env.example` to `.env` and fill in values for database URL, Resend API key, and JWT secret.
3. Build & run with Docker Compose.
4. Access frontend and backend API at localhost ports.
5. Seed admin user via migration or endpoint (use provided email and password).

### Database Schema
Refer to a relational schema with tables for users, todos, and applications, including unique constraints on user-todo pairs.

## Bonus Challenges
- Real-time updates (WebSockets via Supabase/Firebase).
- File uploads for reports (e.g., images/PDFs).
- Analytics: Admin dashboard with charts (e.g., completion rates).
- CI/CD: GitHub Actions for Docker builds.

## Submission
- Push to GitHub.
- Include a demo video/GIF.
- Document any design decisions (e.g., why PostgreSQL over Mongo?).
