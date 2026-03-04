# Claude-Code-Best-Practices Project

## Stack
- Backend: FastAPI (Python)
- Frontend: Plain HTML + vanilla JS (single file)
- Storage: JSON file (no database, keep it simple)

## Branch Rules
- dev → working branch, push features here
- main → never touch from terminal, merge via GitHub UI only

## Structure
- /backend     → FastAPI app
- /frontend    → index.html
- /notes       → per-feature context, updated after every PR

## Conventions
- Keep it simple — this is a practice project, not production
- Each feature is one worktree, one branch, one PR

## Known Pitfalls
- (grows over time)