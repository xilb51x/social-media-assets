# Knowledge Transfer: social-media-assets

_Last updated: 2026-12-04 12:40 ET by CTO Assistant 1_

_Public repo: this document intentionally lists no private identifiers, box paths or secret inventory._

## Purpose and architecture
Public repo of images and files that scheduled social posts link to (repo description: public images for scheduled social posts). Currently one file: `lead-magnets/Free-10-Point-Listing-Audit-Checklist.pdf` (added Oct 25 2026). Public so a posting tool can fetch files by raw GitHub URL.

## Where it runs
| Component | Host | Schedule | Function / job id |
|---|---|---|---|
| GitHub (static file hosting via raw URLs) | Files are served by GitHub; the posting tool that consumes them: unknown | none | none |

## Data stores
| Store | Table / path | What it holds | Backup location |
|---|---|---|---|
| GitHub | `lead-magnets/` | public marketing PDFs/images | this repo |

## Secrets (names and paths only, never values)
None. This repo holds no secrets and needs none. Never commit any.

## How to run and test
No code. After adding a file, open its raw GitHub URL and confirm it loads.

## Rollback
Docs-only changes: `git revert` the commit. Content files are plain text, so any older version is recoverable from git history. Removing a file breaks any post that already links to its raw URL.

## Current status and known gotchas
Live as a static file host. Everything here is public by design: never add private or personal files.

## Owners and users
Owner: James. Consumers: marketing/social posting bots (exact list: unknown).

## AI bridge (handoff for Claude, ChatGPT, or another AI)
Add files under a descriptive folder, keep names stable (posts link to them), never add anything private.
