# Training55 v2.1

Browser-local diary; no analytics or result uploads. Existing `training55v1` key and `session-exercise-set` identifiers retained. Additional per-set fields: `rir`, `pain` (`yes`/`no`), `at` (ISO timestamp). Existing fields and unknown properties preserved. Before first v2.1 load, raw original JSON is copied once to `training55-backup-before-v21`; before import, current diary goes to `training55-backup-before-import`. Backups remain on the device. Export JSON before clearing browser storage.

Start workout to follow unfinished sets. Confirmation validates input, saves the set, then starts rest. Pain stops guided mode. Recommendations never change weight; missing pain/RIR prevents progression suggestions. Numerical RIR thresholds are conservative application heuristics, not individualized medical advice. General sources: https://www.nhs.uk/live-well/exercise/strength-exercises/ and https://www.nia.nih.gov/health/four-types-exercise-can-improve-your-health-and-physical-ability .

Audio is unlocked by Start/Confirm/Test sound gestures. Keep the app foregrounded with screen on; iOS may suspend audio/timers in background. Countdown uses an absolute deadline and catches up when JavaScript resumes. Closing/reloading resets the rest timer; saved sets remain.

Service worker precaches app and every illustration; failed installation retains old worker. Updates wait for user activation (or all old tabs to close). The v2.0 worker has no update prompt: close all old app/browser tabs and reopen once online to activate v2.1. No reinstall or storage clearing required.

Validation: JavaScript syntax and isolated Node tests for v2.0 data preservation, backup, date, previous results, progression branches, timer deadline and invalid imports. Browser access to local preview was denied. Real mobile layout, audio output, Safari on physical iPhone, offline launch and actual SW lifecycle have NOT been tested. Generated exercise images visually reviewed, not clinically certified.
