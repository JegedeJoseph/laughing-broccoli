# EduResults — School Result Management Prototype

A lightweight, browser-based demonstration of a multi-school-ready result management product. It supports Elementary and Secondary sections in one interface.

## Run it
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, Firefox, or another modern browser.
3. No installation, server, database, or build step is required.

## Included demo workflows
- Dashboard with school-wide result progress and quick actions.
- Student directory with search and filters.
- Add student interaction (stored in page memory during the session).
- Academic setup overview for sessions, terms, sections, classes, subjects and assessment weighting.
- Score entry with CA (40) + examination (60), total and grade calculation.
- Student report card preview and browser Print / Save as PDF.

## Important prototype limitations
- All records are illustrative sample data. Do not enter real student information.
- Data is held in browser memory only and resets when the page is refreshed.
- No authentication, server, database, role permissions, audit trail, backups, parent portal or multi-tenant isolation is implemented.
- The 40/60 assessment split and grade bands are demonstration defaults, not universal policy. A real deployment must configure each school's grading and promotion rules.
- The UI uses Google Fonts from the internet; it falls back to system fonts if offline.

## Suggested next production steps
1. Confirm report-card formats and grading rules with pilot schools.
2. Add secure authentication and school-level tenant isolation.
3. Add a database and server-side validation for scores and result approval.
4. Add teacher/admin roles, audit logs, backups and controlled result publication.
5. Add configurable elementary behavioural/psychomotor assessments and secondary subject-specific reporting.
