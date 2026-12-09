# Participants Hub — Preservation Baseline

**Purpose:** PETAI Stage P (Preserve) record before any isolated test-build work.

## Production repository — read-only reference
- Repository: `taprimaryzietmumbai-kjrd/Workshop-Participants-Hub-`
- Branch: `main`
- Baseline commit: `c346888af0f6ae69127bfd86d6c55a388af8a433`
- Baseline commit URL: https://github.com/taprimaryzietmumbai-kjrd/Workshop-Participants-Hub-/commit/c346888af0f6ae69127bfd86d6c55a388af8a433

## Key source-file fingerprints at inspection
| File | Blob SHA |
|---|---|
| `index.html` | `11d71feaeb41ae2e2dc7b78013a1827498f8cd1c` |
| `sheet-directory.html` | `bbd989fa0c9583da2c49e51314b56d39d1831032` |
| `Profile.html` | `286f2193f1f81c1b51c6036ad07b87a4c433ff09` |
| `Code.gs` | `24f3d8670a903544029f6c4d4eafe11b1d5d925a` |
| `config.js` | `168853813804f7096ca9d27690a29df1d00595e9` |

## Preservation boundary
- No files in the production repository were modified.
- No production Apps Script deployment was changed.
- No live Google Sheet was read or written as part of this inspection.
- The Apps Script source in GitHub is a source reference only; the deployed V79 runtime has not been independently compared with it.
- The production repository contains participant-related code/data. Test builds must use synthetic records and must not copy live participant data.

## Initial inspection findings
- The dashboard currently exposes three region tabs in its source: Ahmedabad Region, PRTM Mumbai, and PRTM JAIRAI 14-18.
- The dashboard links to an OTP-protected personal profile portal.
- A separate `sheet-directory.html` page contains a JSONP-style request to the Apps Script endpoint for worksheet participant data.
- The checked-in `Code.gs` includes profile OTP handlers and spreadsheet-writing correction functions. Therefore, it must not be connected to the test build.
- The checked-in Apps Script source references spreadsheet ID `1pksDgeV53waKMP1pmj0CWbpP3qyAT8nrN8RhU9Y-mKE` and worksheet `PRTM ADI`; this is a source-code observation, not confirmation of the deployed V79 configuration.

## Next safe step
Build an independent static prototype in this TESTING-HUB repository with fictional participant records and mock-only correction/OTP flows. Do not use production endpoints, credentials, participant records, or spreadsheet IDs in the prototype.
