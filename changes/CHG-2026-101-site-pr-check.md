# CHG-2026-101 — Check site pull requests from a fresh checkout

**Date:** 29 Dec 2026 (SAST).  
**Previous version (rollback base):** `5b34937465910a496df64e3e75249c381806453a`.

## What and why

Adds `.github/workflows/pr-check.yml`, which runs on pull requests to `main` and when started manually, `.github/CODEOWNERS`, and this change record. The job `pr-check / build-and-test` checks out the repository and fails if files that should not be published are tracked. The site is served as committed static files, so the check verifies those files directly: the data manifest and file checksums, allowed and required files, the domain in `CNAME`, indexing restrictions, the draft banner, HTML document structure, internal links, inline JavaScript syntax and the sitemap.

`.github/CODEOWNERS` assigns `/.github/` to @GrokForum.

The workflow has read-only contents permission, a 30-minute timeout and cancellation of earlier runs for the same pull request. It uses no secrets, uploads no artifacts and deploys nothing. Pages and data stay unchanged.

## Prerequisites

The daily publisher in GrokForum/publicfunds-data (`thusa/site_repo.py`) previously wrote only its existing list of files to this repository. That version would remove this workflow, the ownership file and this record at the next publication. The publisher also stops when this repository has a new commit that differs from its recorded version.

Before these files are added to `main`, the publisher must preserve them. After these files are added, the publisher's recorded version of this repository must be updated. A move of the recorded site tip requires a CAB-approved change. The publisher's check on unexpected commits stays unchanged.

## Repository settings

This change does not alter repository settings. The settings for this check are:

1. Keep the existing rule that blocks force pushes and deletion of `main`.
2. Require the GitHub Actions status check `pr-check / build-and-test` on `main`.
3. Require approval for all workflow runs from fork pull requests and outside contributors.
4. Assign `/.github/` to @GrokForum in `.github/CODEOWNERS`; administrators can bypass ownership restrictions, and no approving review is required.
5. Preserve daily publication.
6. Verify the settings through the GitHub API.

## Testing

- The check for files that should not be published matches paths regardless of letter case. Seven cases with different capitalisation failed as expected, and ordinary files passed.

- `actionlint` passed for the workflow. The final checks also accepted the ownership file.
- The file check, manifest check and static site checks passed: 18 data files verified, 5 HTML pages and 1 inline script checked.
- Eleven deliberate negative cases failed as expected: seven types of files that should not be published, altered data, invalid JavaScript, changed indexing restrictions and a broken internal link.

## Risk

- If these files are added to `main` before the publisher preserves them, daily publication stops or removes the files, as described above.
- This record, the ownership file and the workflow are in the public repository. They contain no personal information.

## How to revert

If `pr-check / build-and-test` is a required status check, remove that requirement first. Then revert the changes with new forward commits (`git revert`) and update the publisher's recorded version of this repository. A move of the recorded site tip requires a CAB-approved change.

## Result

The workflow and its checks passed when run from a checkout.
