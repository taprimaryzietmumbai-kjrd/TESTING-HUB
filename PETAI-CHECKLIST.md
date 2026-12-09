# PETAI Release Checklist

Use this checklist for every new app or feature.

## P — Preserve
- [ ] Identify the production repository and live URL.
- [ ] Record current production commit and deployment/version details.
- [ ] Capture a complete source backup and confirm it can be retrieved.
- [ ] Record integrations and data sources without exposing credentials.
- [ ] Confirm production data and services will not be changed by testing.

## E — Experiment
- [ ] Create a dedicated app folder under `apps/<app-name>/`.
- [ ] Use a separate test Apps Script project / backend.
- [ ] Use synthetic or safely anonymised test data.
- [ ] Keep test configuration and credentials separate from production.

## T — Test
- [ ] Test all user flows and error states.
- [ ] Test desktop and mobile layouts.
- [ ] Test integration responses and permissions.
- [ ] Confirm no writes reach production data sources.
- [ ] Record reproducible test steps and evidence.
- [ ] Check console/runtime errors and regression behaviour.

## A — Approve
- [ ] Demonstrate the tested build to the project owner.
- [ ] Record explicit approval and the approved commit SHA.
- [ ] Record any known limitations.

## I — Implement
- [ ] Create a fresh production backup / rollback point.
- [ ] Transfer only the approved changes.
- [ ] Validate the production build and live integration.
- [ ] Confirm rollback procedure and retain the previous version.
- [ ] Record production commit, deployment version, and verification evidence.

**Gate:** Do not proceed to the next phase until the current phase is complete.
