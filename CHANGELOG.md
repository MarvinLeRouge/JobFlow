# Changelog

All notable changes to this project are documented in this file, generated
from [Conventional Commits](https://www.conventionalcommits.org) history by
[git-cliff](https://git-cliff.org).

This project does not use tagged releases; commits are grouped
chronologically under "Unreleased". Automatically regenerated in CI on push
to `main` (see `.github/workflows/changelog.yml`). To regenerate locally,
run `git-cliff -o CHANGELOG.md`.

## [Unreleased]

### Features
- Initial commit
- Add providers module for sender domain routing
- Add ledger module for email_ledger.json read/write
- Add one-shot migration from eml_index.csv to email_ledger.json
- Add one-shot migration adding Message_ID to offres.csv
- Switch rename_eml.py to the unified email ledger
- Switch extract_eml.py to the unified email ledger, add Message_ID
- Add Gmail OAuth2 credential management
- Add fetch_gmail.py for automated .eml retrieval
- Add run_pipeline.py orchestrator
- Generalize auth.get_credentials for multiple scopes and tokens
- Add sheets_sync.py ID comparison and dedup core
- Add sheet formatting inspection spike script
- Add sheets_sync config section
- Add sheets_sync.py persistent error-state gate
- Write new rows and replicate column B/R formatting from References
- Extend conditional formatting ranges on sync
- Integrate sheets_sync as run_pipeline.py's final step
- Add sheets_sync.py standalone CLI entry point
- Add login-triggered daily pipeline prompt
- Add gmail_labeling module for post-processing Gmail state
- Wire gmail_labeling as the pipeline's 5th step
- Add manual Gmail cleanup script for already-labeled emails
- *(sheets)* Add manual sync recovery script for gap detection and backfill
- *(extract)* Simplify blacklist reason to a category in Raison_exclusion
- *(extract)* Flag stage/alternance titles directly into Raison_exclusion
- *(extract)* Flag C++/C#/.Net/Java offers directly into Raison_exclusion
- *(sheets)* Auto-consolidate redundant B+R conditional format rules after sync
- *(extract)* Add JobLeads provider for job offer and digest emails
- *(extract)* Blacklist Jobijoba fake salary-listing offers
- *(sheets)* Mark duplicate rows as processed via the Traite formula


### Bug Fixes
- Remove em dashes from migrate_eml_index_to_ledger.py
- Harden migrations and ledger writes, document migration steps, fix run_pipeline bootstrap
- Gitignore token_sheets.json
- Extend sheet grid before writing new rows
- Apply column R dropdown only to rows without a pre-filled reason
- Explicitly clear inherited column R validation on rows without a reason
- Prevent live Sheets API calls from unmocked run_pipeline tests
- Restore docs/ai/ gitignore rule mangled by prior append
- Always write headers on daily import_YYYYMMDD.csv files
- Stop committing the real spreadsheet ID, force-text Source/Dept
- Fall back to interactive re-auth when a refresh token is dead
- *(ci)* Use npx git-cliff instead of the Docker-based action
- *(extract)* Use row id instead of generic placeholder in Cle_dedup fallback
- *(sheets-sync)* Apply column R dropdown to exact-match values, not just empty
- *(ci)* Trigger workflow on all pull requests, not just non-doc changes
- *(extract)* Bound JobLeads card URL search by neighboring title, not a fixed window
- *(login-check)* Stamp the daily marker only after the user answers


### Refactor
- Remove Statut column from offres pipeline
- Extract domain routing into providers module
- *(extract)* Split extract_eml.py into an extract/ package, add missing test coverage
- *(extract)* Write literal Hors profil instead of blacklist category text


### Documentation
- Update README for the Gmail fetch pipeline, add French translation
- Correct fetched_at description for migrated ledger entries
- Document sheets_sync.py and the updated pipeline
- Document Références tab fragility and two deferred minor findings
- Add ARCHITECTURE, MIT license, update READMEs for the extract/ package split
- Homogenize README style with other projects (bilingual header, badges, About)
- Document login_pipeline_check.py and its autostart setup
- Document gmail_labeling.py and the 5-step pipeline
- Document gmail_cleanup.py, close the Roadmap item
- Document the OAuth testing-mode 7-day token expiry and recovery
- Add ADRs distilled from the superpowers design specs, gitignore superpowers artifacts
- Fix diverging test count badges in README headers
- Remove stale one-time migration section from README
- Extract roadmap section from README into dedicated files
- Add CONTRIBUTING and CODE_OF_CONDUCT
- Add SECURITY policy
- Add operations runbook, extract OAuth2/autostart from README
- Add bilingual cross-link banner and French version of Gmail OAuth2 setup
- Remove stale docs/workflow.md
- Add GitHub PR and issue templates
- Add changelog automation via git-cliff
- Relocate architecture doc under docs/
- Document codecov coverage thresholds
- *(readme)* Correct test count, add codecov badge and fix license link
- *(root)* Move French community-health docs into docs/i18n/fr
- Align readme tagline with repository description
- Align README test count and coverage paragraph
- *(readme)* Fix pipeline step count from four to five
- *(readme)* Add gmail_labeling step to overview diagram
- Write the product context (DOCS-001)
- *(readme)* Align introduction with the portfolio
- *(readme)* Align sections with the portfolio


### Testing
- *(backfill)* Cover run and main entry points of one-shot migration scripts
- *(extract,inspect)* Cover detect_provider domain matching and inspect_sheet_formatting
- *(scripts)* Cover run and main of remaining one-shot maintenance scripts
- *(extract)* Cover geo dept resolution and io file-writing helpers
- *(core)* Cover fetch_gmail, rename_eml, and extract_eml orchestration
- *(coverage)* Exclude cli entry blocks from coverage


### Miscellaneous Tasks
- Add pytest/ruff/pre-commit tooling
- Apply Message_ID migration to config.json
- Gitignore local docs/ai working directory
- Untrack stray __pycache__/*.pyc files
- *(docs)* Update test count badge to 185
- *(changelog)* Homogenize changelog workflow
- Standardize AI working notes folder to docs/work-in-progress
- Add GitHub Actions workflow for lint and tests
- *(sheets)* Remove redundant B+R conditional format rules
- *(sheets)* Backfill missing Raison_exclusion for existing rows
- *(sheets)* Fix legacy Cle_dedup placeholders and clear obsolete Doublon_ID
- Skip CI on doc-only changes
- Add Codecov coverage upload
- *(ci)* Bump codecov-action to v7
- *(ci)* Add Codecov thresholds (informational)
- *(ci)* Add ci-status aggregator job
- Homogenize CI job naming and add security job
- Ignore coverage artifact and pin local python version
- Add local post-commit hook for changelog generation
- Update ETL filtering blacklist
- Blacklist update
- Update filtering blacklist
- *(extract)* Add a read-only report for JobLeads offers with a missing URL
- *(gitignore)* Ignore codegraph folder
- *(changelog)* Auto-merge the catch-up CHANGELOG.md PR
- *(python)* Bump to python 3.14
- *(dependabot)* Add weekly uv and github-actions updates
- Run CI on the changelog bot PR so its auto-merge can complete
- *(actions)* Pin actions to current majors by sha (CI-002)
- *(security)* Leave the project out of the pip-audit export (CI-003)
- *(coverage)* Raise the coverage floor to 85% (CI-004)
- *(security)* Scan staged changes for secrets with gitleaks (CI-005)
- *(types)* Type-check the code with mypy in pre-commit (CHORE-002)
- *(github)* Adopt the standard pull request template (CHORE-003)


### Chore
- Talent.com footer update


### Build
- *(deps)* Migrate from pip to uv with latest dependencies
- *(deps)* Bump actions/checkout from 4 to 7
- *(deps)* Bump actions/setup-node from 4 to 7
- *(deps)* Bump astral-sh/setup-uv
- *(deps-dev)* Bump ruff
- *(deps-dev)* Bump ruff
- *(deps)* Bump filelock from 4.2.10 to 4.3.0
- *(deps)* Bump the minor-and-patch group across 1 directory with 2 updates
- *(deps)* Bump the actions group across 1 directory with 2 updates


