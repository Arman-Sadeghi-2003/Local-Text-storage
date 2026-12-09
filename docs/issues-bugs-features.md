# Issues, bugs, and features

Reviewed on December 9, 2026. This review covers the repository source and the available Node.js tests.

## Bugs

| ID | Priority | Status | Finding | Evidence and follow-up |
| --- | --- | --- | --- | --- |
| BUG-001 | High | Fix implemented · PHP verification pending | Concurrent server saves could overwrite each other. | The API now holds a shared storage lock across the version check, snapshot, and write. A stale save returns a conflict. Creation and renaming also use the lock to check titles and offer the first available numbered name. [Update route](../api.php#L313), [Storage lock](../lib/store.php#L19) |
| BUG-002 | High | Fix implemented · PHP verification pending | Concurrent metadata edits could lose a title or tag change. | The shared storage lock now covers index reconciliation and the API writes that change file metadata. Verify with simultaneous edits to different files. [Metadata index](../lib/metadata.php#L66) |
| BUG-003 | Medium | Open | Draft recovery skips title-only and tag-only edits. | Draft autosave stores title and tags, but the recovery check returns early when the draft text matches the saved text. Compare all three saved fields before skipping the draft. [Draft recovery](../assets/js/drafts.js#L66) |
| BUG-004 | Medium | Open | Recent edits can be lost when a tab closes before draft autosave. | Draft writes run 600 ms after the last input, with no lifecycle handler to flush a pending write. Flush pending drafts when the page is hidden and verify by closing and reopening the tab immediately after typing. [Draft autosave](../assets/js/drafts.js#L23) |
| BUG-005 | Medium | Open | The Markdown test fails on CRLF checkouts. | The test looks for a source marker containing an LF line break. The checked-out source has CRLF, so the suite stops before running any cases. Normalizing the source in memory allowed all 78 cases to pass. Normalize line endings before locating the marker. [Markdown test](../tests/markdown.test.js#L17) |

Browser-storage regression checks passed for duplicate titles, stale edits, and revision history. The PHP concurrency and draft findings still need runtime verification.

## Known issues and verification gaps

| ID | Status | Issue | Details |
| --- | --- | --- | --- |
| ISS-001 | Open | API coverage and CI | The repository has no tracked CI workflow or API integration tests. PHP was unavailable in the review environment, so PHP lint and API runtime checks remain outstanding. The Node.js structure test passed. |
| ISS-002 | Open | Delete conflicts | Delete can move a file to Trash after another session has updated it, without warning the user about the newer version. [Project overview](project-overview.md#notes-and-known-gaps) |
| ISS-003 | Open | Backup and offline limits | Export includes current content, titles, and tags. Revision history and Trash stay in the original store. Offline use provides the app shell and browser-stored files. [Project overview](project-overview.md#notes-and-known-gaps) |

## Feature backlog

| ID | Status | Feature | Details |
| --- | --- | --- | --- |
| FEAT-007 | Requested | Markdown file support | Support native Markdown (`.md`) files alongside plain text (`.txt`) files. |
| FEAT-008 | Under consideration | Dedicated editors by file type | Consider a plain-text editor for `.txt` files and a Markdown editor for `.md` files. |

## Implemented features

- **FEAT-001** · PHP server storage with password authentication and a browser-storage mode backed by localStorage.
- **FEAT-002** · Text editing and viewing, a taller desktop workspace, Markdown preview, word and reading-time counts, and print styles.
- **FEAT-003** · Soft delete, Trash restore, revision history, draft autosave, and edit conflict handling.
- **FEAT-004** · Full-text search, display titles, tags, and sorting by name, size, or recency.
- **FEAT-005** · Multi-file import, JSON export, browser-to-server migration, and bulk actions.
- **FEAT-006** · An installable app shell with offline access to browser-stored files.
