# Project memory

## Product intent & audience

- Static HTML site with multiple pages; specific purpose not yet stated.
- User is likely non-technical or beginner-level, needs step-by-step guidance for basic tasks (e.g., how to preview).

## Brand personality & voice

- Not yet inferred.

## Visual design & UX direction

- Existing visual design should be preserved; no design changes were intended when adding tooling.

## Decisions, constraints & rationale

- Project uses npm with a pre-existing `build` script that passes.
- No `dev` script or local preview server existed initially — caused blank Bolt preview.
- Added **Vite** as a lightweight dev server so Bolt's Preview panel can load the static HTML pages.
- Development happens entirely inside the Bolt environment (terminal, preview); user is not expected to run things locally.

## Open questions & assumptions

- Site purpose, content domain, and target audience still unknown.
- Full tech stack beyond npm/Vite not yet established.
- Whether any framework (or plain HTML/CSS/JS) is in use beyond Vite serving static files.