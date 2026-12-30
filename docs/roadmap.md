[🇫🇷 Version française](roadmap.fr.md) | 🇬🇧 English version

---

# Roadmap

**Automating the Sheets import** was implemented in `sheets_sync.py` (see the main [README](../README.md)). Offers now land directly in the master tracking sheet via the Google Sheets API, gated behind a persistent error state that blocks further syncs after a failed run until acknowledged, closing the gap this section used to describe as deliberately deferred.

**Cleaning up already-processed Gmail emails** was implemented in `gmail_cleanup.py` (see the main [README](../README.md)): a manually-triggered script that moves already-labeled emails to Trash, cross-checked against the local ledger rather than trusting the Gmail label alone.

## Section 1 - Maintenance

- [x] CHORE-001 - Migrate to uv and Python 3.14, add Dependabot
- [x] CI-001 - Run CI on the changelog bot PR so its auto-merge can complete
- [x] TEST-001 - Close per-file coverage gaps
- [x] CI-002 - Pin every GitHub Action to its current major by commit SHA, changelog workflow on Node 26, align the Dependabot config (single actions group)
- [x] CI-003 - Leave the project itself out of the pip-audit export (--no-emit-project)
- [x] CI-004 - Raise the coverage floor from 80% to 85% (gates and docs)
- [x] CI-005 - Scan staged changes for secrets with gitleaks in the pre-commit hook
- [x] CHORE-002 - Type-check the code with mypy in the pre-commit hook (12 typing errors fixed)
- [x] DOCS-001 - Write the product context (job alert pipeline and application tracker)
- [x] CHORE-003 - Standard pull request template and PR title rule in CONTRIBUTING
- [x] CHORE-004 - Dependabot waits 7 days before proposing a newly published version (`cooldown` on every ecosystem), against malicious or unstable releases pulled in on day one; security updates are not delayed
- [x] DOCS-002 - Align the README introduction with the other portfolio projects (language menu, title, tagline, stack and quality badges, Concept)
- [x] DOCS-003 - Align the README sections with the other portfolio projects (names, order, one pictogram per section), add Getting started and Contributing, list JobLeads among the supported providers
