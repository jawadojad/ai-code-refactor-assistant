# AI Code Refactor Assistant 🧑‍💻 (In Progress)

CLI tool to scan codebases, detect complexity hotspots, and produce refactor reports (Markdown/JSON). Future versions will integrate Google Vertex AI for AI-driven suggestions.

## Status
🟡 In Progress – CLI analyzer and report generation committed. CI posts refactor reports as PR comments.

## Tech Stack
- Python 3.11
- AST static analysis (functions, branches, LOC)
- GitHub Actions (CI/CD & PR comments)
- (Planned) Vertex AI integration for intelligent refactoring

## Roadmap
- [ ] Generate Markdown/JSON reports with hotspots
- [ ] CI workflow posts PR review comments
- [ ] Add support for Go/JS/TS analysis
- [ ] Integrate Vertex AI for LLM-based hints (safe quota usage)

## License
MIT