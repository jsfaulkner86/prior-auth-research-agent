# Changelog

All notable changes to this project are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

## [Unreleased]

### Added
- CI runs the test suite on every push and pull request
- Security policy
- MIT LICENSE file (the README already stated MIT; the link was broken)
- Code of conduct, issue forms, pull-request template and monthly Dependabot updates
- CI badge and a contributing-and-security section in the README
- Architecture diagram as Mermaid

### Fixed
- `asyncpg` added to requirements.txt (the audit logger imports it)
- Audit logger test used an incorrectly shaped database-pool mock, so the write was silently skipped; it now checks the real call
