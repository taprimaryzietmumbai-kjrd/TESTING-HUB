# ZIET Mumbai — PETAI Testing Hub

A dedicated, separate environment for development and quality assurance of ZIET Mumbai digital applications.

## PETAI protocol

**Preserve → Experiment → Test → Approve → Implement**

1. **Preserve** — record and safeguard the current production repository, source files, data boundaries, and deployment details before any change.
2. **Experiment** — build new work only in this repository or its isolated app folders.
3. **Test** — verify functionality, data integrity, security, mobile/desktop behaviour, and integrations using test data and test services.
4. **Approve** — demonstrate the tested build and obtain explicit approval from the project owner.
5. **Implement** — transfer only the approved change into production with a rollback point.

## Non-negotiable safeguards

- Never experiment directly in a production repository or production Apps Script project.
- Never use live participant personal data in test fixtures. Use synthetic or safely anonymised records.
- Never write to the official Nameplates Google Sheet from a test app.
- Keep test Apps Script projects, deployment URLs, and credentials separate from production.
- Do not store passwords, API keys, OAuth tokens, OTP secrets, or other credentials in this repository.
- Do not claim a feature is tested unless its actual test evidence is recorded.
- Production changes require explicit owner approval and a documented rollback commit.

## Structure

```text
/
├── README.md
├── PETAI-CHECKLIST.md
├── CHANGELOG.md
├── apps/
│   └── <app-name>/
│       ├── README.md
│       ├── src/
│       ├── tests/
│       └── evidence/
├── shared/
│   ├── components/
│   └── utilities/
└── test-data/
    └── README.md
```

## Current status

This repository is the testing workspace. No production app is copied or modified here yet.
