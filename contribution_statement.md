# Contribution Statement — CAP-04 Blue Team

**Name:** Norbert Ojemen (Blue Team · 2)  
**Team:** CAP-04 Red/Blue pair (Red: ODINE EHIZOGIE · Ruben Agema; Blue: Norbert Ojemen · Richard Onyewuchi)  
**Project:** Meridian Capstone — Challenge A (Ticket access / IDOR), Challenge B (Asset search / SQL injection), Challenge C (Role-only operation / broken access control)  
**Instance:** CAP-04 (local, 127.0.0.1:3104)  
**Date:** 2026-12-19

I served as Blue Team lead for CAP-04. We triaged the three Red findings, investigated the vulnerable code in `src/modules/tickets/access-control.js`, `src/modules/search/query.js`, and `src/modules/operations/summary.js`, and applied the one-line delegation fix in each file (changing each exported function to call its already-present patched handler with the actor parameter). We restarted the server with the same instance and port, confirmed "Run Blue checks" passed 6 of 6, saved before/after evidence (baseline_checks.txt, after_checks.txt, and screenshots E-001/E-002), pushed the fix branch `blue-fix-cap04` (commit 12f34fb) to my fork `norbertojeme-coder/capstone`, and completed the triage log and AI usage journal.

My Red team partners (ODINE EHIZOGIE and Ruben Agema) investigated the three challenge cards on the local app, submitted findings linked to Red events, provided screenshots of the vulnerable behaviour, and handed off the results to me. Red will retest the fixes on Red's own fork/branch, confirming both the negative test (unsafe behaviour blocked) and the normal-use check (correct user / ordinary search still works).

Evidence items I produced: E-001 (before Blue checks screenshot, 3 of 6), E-002 (after Blue fixes screenshot, 6 of 6), E-003 (after_checks.txt — pnpm test:remediation output, 3/3 patched-handler tests pass), plus the triage log at `notes/triage_log.md` and AI journal at `evidence/ai_journal.md`.