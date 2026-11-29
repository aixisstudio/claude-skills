---
name: dependency-audit
description: Audits project dependencies for vulnerabilities, abandonment and unnecessary weight. Use when asked to review dependencies, before a release, or when adding a new package.
---

# Dependency audit

## Procedure
1. Locate manifests and lockfiles (package.json, requirements.txt, pyproject.toml, Cargo.toml, go.mod).
2. Run the ecosystem's audit tool when available (`npm audit`, `pip-audit`, `cargo audit`, `govulncheck`) and report results verbatim.
3. For each direct dependency check: last release date, maintainers, open security advisories, license compatibility.
4. Flag unused dependencies by searching for imports.

## Rules
- Distinguish direct from transitive; fix direct ones first.
- Prefer upgrading over pinning an old vulnerable version; explain breaking changes.
- Treat packages with a single abandoned maintainer, or typo-squat-like names, as supply-chain risks.
- Check licenses against the project's (for example AGPL in a proprietary product).
- Never add a dependency to avoid writing ten lines of code.

## Output
Table: package, current version, issue, severity, recommended action. Then a short list of safe upgrades to apply now.
