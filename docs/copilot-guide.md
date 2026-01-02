# Guide: Using Copilot across the SDLC (step-by-step)

Phase-by-phase usage and example prompts

Phase 0 — Discovery & requirements
- Goal: turn an idea into scoped user stories and acceptance criteria
- Example prompt:
  "You are a product analyst. Given this idea: 'task-runner web app with OAuth login, persistent tasks, and scheduling', write 8 user stories ordered by priority with acceptance criteria."

Phase 1 — Scaffold & templates
- Create issue and PR templates and a CI workflow
- Example prompt to scaffold files:
  "Create a minimal README, CONTRIBUTING, and GitHub workflow for a Node.js project that runs tests with npm test."

Phase 2 — Implementation & tests
- Use Copilot to suggest code, but always review and run tests
- Example prompt to generate tests:
  "Write Jest unit tests for a function formatDate(date) that returns 'YYYY-MM-DD' and returns null for falsy input."

Phase 3 — CI/CD & automation
- Use GitHub Actions to run lint/test on PRs and optionally build artifacts
- Use Dependabot to keep dependencies updated

Phase 4 — PR review & release
- In PR template record prompts used and manual checks performed
- Use Copilot to draft PR descriptions and release notes, then validate them manually

Phase 5 — Governance & production
- Protect main branch, require PR reviews, enable code scanning and secret scanning
- Define policy for accepting Copilot suggestions (we recommend documenting prompts in PRs)

Prompts library location: `docs/prompts/`