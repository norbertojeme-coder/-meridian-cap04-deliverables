# Meridian CAP-04 — Blue Team Remediation Deliverables

**Cohort 3: Operation Secure Core** | **Instance:** CAP-04 (`127.0.0.1:3104`)  
**Team:** Blue — Norbert Ojemen · Richard Onyewuchi | Red — ODINE EHIZOGIE · Ruben Agema  
**Code Remediation Branch:** https://github.com (commit `12f34fb`)

## Project Summary
This repository contains the Blue Team technical report, presentation slides, contribution statement, and verification evidence for the Meridian Operations Desk (CAP-04) capstone project. All three server-side access control and injection vulnerabilities were patched and verified (**6/6 Blue checks passing**, **3/3 `pnpm test:remediation` unit checks passing**).

| Finding | Challenge Area | CWE / MITRE | Patched File | Server-Side Fix |
| :--- | :--- | :--- | :--- | :--- |
| **F-001** | Ticket Access (IDOR) | CWE-639 / T1078 | `src/modules/tickets/access-control.js` | Enforced `owner_id = actor.id` via `patchedTicketRead` |
| **F-002** | Asset Search (SQLi) | CWE-89 / T1190 | `src/modules/search/query.js` | Bound `LIKE ?` search parameter via `patchedSearch` |
| **F-003** | Role-Only Operation | CWE-284 / T1078 | `src/modules/operations/summary.js` | Enforced Instructor-only check via `patchedOperationsSummary` |

## Repository Contents
* **`meridian_cap04_report.pdf`** — Full 7-page Blue Team technical report (includes contribution statement, scope, methodology, embedded before/after screenshots, analysis, and recommendations).
* **`meridian_cap04_slides.pdf` / `.pptx`** — 10-slide team presentation deck with native tables and side-by-side verification screenshots (`E-001` & `E-002`).
* **`contribution_statement.md`** — Team and individual contribution summary.
* **`CAP04_Blue_Evidence_and_Logs.zip`** — Before/after UI screenshots, `pnpm test:remediation` logs (`E-000`, `E-003`), triage log, and AI usage journal.
