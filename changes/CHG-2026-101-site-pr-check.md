# CHG-2026-101 — Check site pull requests from a fresh checkout

**Environment:** DEV.  
**Pre-change SHA (rollback base):** `5b34937465910a496df64e3e75249c381806453a` (origin/main, 29 Dec 2026).  
**Date:** 29 Dec 2026 (SAST).  
**Branch:** `rfc/CHG-2026-101-site-pr-check`.

| Field | Value |
|---|---|
| Requested by / date (SAST) | Owner decision, 29 Dec 2026 14:55 SAST |
| Type | Normal-high (CI workflow) |
| CIs affected | Continuous integration for GrokForum/publicfunds-site |

## What and why

Adds `.github/workflows/pr-check.yml`, which runs on pull requests to `main` and when started manually, and this change record. The job `pr-check / build-and-test` checks out the repository and fails if local-only or private files are tracked. The site is served as committed static files, so the check verifies those files directly: the data manifest and file checksums, allowed and required files, the domain in `CNAME`, indexing restrictions, the draft banner, HTML document structure, internal links, inline JavaScript syntax and the sitemap.

The workflow has read-only contents permission, a 30-minute timeout and cancellation of superseded runs for the same pull request. It uses no secrets, uploads no artifacts and deploys nothing. Pages and data stay unchanged.

## Conditions before merge

The daily publisher in GrokForum/publicfunds-data (`thusa/site_repo.py`) writes only its existing allowlist of files to this repository. A later publication would remove this workflow and this record. Gate 8 also blocks publication when this repository has a new merge commit that differs from the recorded tip.

Before merging this change, a separate approved change to the publisher must preserve these exact files, and the site merge must be followed by an owner-approved update of the recorded site tip. Gate 8 stays unchanged.

## Repository settings after merge

No repository setting changes in this commit. After merge and a successful run:

1. Keep the existing rule that blocks force pushes and deletion of `main`.
2. Add a rule requiring the GitHub Actions status check `pr-check / build-and-test` on `main`.
3. Require approval for all workflow runs from fork pull requests and outside contributors.
4. Add `.github/CODEOWNERS` assigning `.github/` to the repository owner; allow administrators to bypass ownership restrictions and do not require approving reviews.
5. Preserve daily publication.
6. Verify the settings through the GitHub API and record the result.

## Testing

- `actionlint` passed for the workflow.
- The local-only file check, manifest check and static site checks passed locally: 18 data files verified, 5 HTML pages and 1 inline script checked.
- Eleven deliberate negative cases failed as expected: seven types of local-only files, altered data, invalid JavaScript, changed indexing restrictions and a broken internal link.

## Risk

- If this change is merged before the publisher preserves these files, daily publication stops or removes the files, as described above.
- This record and the workflow are in the public repository. Neither contains personal information.

## How to revert

If `pr-check / build-and-test` is a required status check, remove that requirement first. Then revert this change with a new forward commit (`git revert`). Updating the recorded site tip after that revert requires owner approval.

## Result

SUCCEEDED in DEV. Merge depends on the conditions above. Awaiting CAB approval.
