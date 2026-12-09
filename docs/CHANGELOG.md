# Changelog

## Unreleased

### Added

- Creating or renaming a file with a title already in use offers the first available numbered title. Confirming the suggestion checks the title again before saving.

### Fixed

- Concurrent server updates now check the version, snapshot the outgoing content, and write under one lock. A stale save returns a conflict.

- The Edit and View panel uses the available height on desktop. Long text scrolls within the active tab, keeping Save and Cancel visible while editing.
- Updated the service worker cache version so installed and offline copies can pick up the layout fix.
