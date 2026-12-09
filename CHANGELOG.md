# Changelog

All notable changes to this project are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

## [Unreleased]

## [0.2.0] — 2026-12-09

### Added
- CI runs the test suite on every push and pull request
- Security policy
- MIT LICENSE file (the README already stated MIT; the link was broken)
- Code of conduct, issue forms, pull-request template and weekly grouped Dependabot updates (minor and patch only)
- CI badge and a contributing-and-security section in the README
- Architecture diagram as Mermaid

### Fixed
- `asyncpg` added to requirements.txt (the audit logger imports it)
- Audit logger test used an incorrectly shaped database-pool mock, so the write was silently skipped; it now checks the real call

### Changed
- Dependency updates (python-dotenv, tiktoken, langchain, crewai-tools) merged after passing CI

## [0.1.0] — 2026-03-20

- Initial pre-release: CrewAI + RAG prior-authorization research agent with an append-only audit trail. See the [v0.1.0 release](https://github.com/jsfaulkner86/prior-auth-research-agent/releases/tag/v0.1.0).
