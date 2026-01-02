[] Add CONTRIBUTING.md
# Contributing

Welcome — thank you for contributing!

How we use Copilot in this repo
- Use Copilot for suggestions, code generation, tests, and docs drafts.
- When accepting Copilot suggestions, record the prompt in PRs: this helps trace the origin and review changes.
- Keep human reviewers in the loop for all security-related code.

Developer setup
1. Install your editor (VS Code, JetBrains) and the GitHub Copilot extension.
2. Enable Copilot Chat for interactive assistance (if available in your plan).
3. Use the provided `devcontainer` for reproducible environments.

Prompt hygiene
- Keep prompts concise and reproducible.
- Save prompt templates in `docs/prompts/` and record prompt variations in PRs.

Contribution steps
- Create an issue or pick up an existing one.
- Open a branch named `feat/<short-desc>` or `fix/<short-desc>`.
- Create a PR referencing the issue.
- In PR body, document which Copilot prompts were used.


[] Configure public repo
controlled setup for a public repository that will be used to demonstrate Copilot end-to-end.

First-public-repo checklist (before making the repo public):
- [ ] Confirm content has no secrets (run a quick grep for API keys)
- [ ] Choose an appropriate license (MIT provided)
- [ ] Set repository description and topics
- [ ] Create CODE_OF_CONDUCT.md and CONTRIBUTING.md (contributing file present)
- [ ] Add an initial release note and set main branch protections after the first commit