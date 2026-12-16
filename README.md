# social-media-assets

README v1.0 — updated Dec 16 2026

**What it is:** a public GitHub repo used as a static file host for images and files that James's scheduled social posts link to. It is public on purpose so a posting tool (or a post itself) can fetch each file by its raw GitHub URL.

**Status (Dec 16 2026):** live as a static file host. One asset so far: the lead-magnet PDF below (added Oct 25 2026). No code, no schedule, no deploys. Which posting tool or bot consumes the files is not recorded in this repo. No open PRs.

## Folders and files
| Path | What it holds |
|---|---|
| `lead-magnets/` | Free downloadable files offered in posts to collect leads |
| `lead-magnets/Free-10-Point-Listing-Audit-Checklist.pdf` | 1-page "10-Point Listing Audit Checklist" (check before you cut your nightly rate; from the "Empty Calendar Fix" kit) for short-term-rental hosts: cover photo, title, and eight more Yes/Partial/No checks |
| `CHANGELOG.md` | Change history |
| `docs/KNOWLEDGE_TRANSFER.md` | Full handoff doc |
| `CLAUDE.md` | Rules for AI coding partners |

## How assets are used
1. Add the file under a descriptive folder (for example `lead-magnets/` for free downloads). Use a stable, readable file name: posts link to it, so renaming or deleting a file breaks every post that already uses it.
2. Commit to `main`.
3. Link to it in a post or posting tool by its raw URL: `https://raw.githubusercontent.com/xilb51x/social-media-assets/main/<path>`.
4. Test: open that raw URL in a browser and confirm the file loads.

## Where data lives
Only in this repo (`main` branch); GitHub is the host and the backup. No secrets are needed or stored. Everything here is public: never add private or personal files.

## Docs
- [docs/KNOWLEDGE_TRANSFER.md](docs/KNOWLEDGE_TRANSFER.md) — full handoff
- [CHANGELOG.md](CHANGELOG.md)
- [CLAUDE.md](CLAUDE.md) — AI partner rules
