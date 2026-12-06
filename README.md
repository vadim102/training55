# Training55 v2.1

Browser-local diary; no analytics or result uploads. Existing `training55v1` key and `session-exercise-set` identifiers retained. Additional per-set fields: `rir`, `pain` (`yes`/`no`), `at` (ISO timestamp). Existing fields and unknown properties preserved. Before first v2.1 load, raw original JSON is copied once to `training55-backup-before-v21`; before import, current diary goes to `training55-backup-before-import`. Backups remain on the device. Export JSON before clearing browser storage.

Start workout to follow unfinished sets. Confirmation validates input, saves the set, then starts rest. Pain stops guided mode. Recommendations never change weight; missing pain/RIR prevents progression suggestions. Numerical RIR thresholds are conservative application heuristics, not individualized medical advice. General sources: https://www.nhs.uk/live-well/exercise/strength-exercises/ and https://www.nia.nih.gov/health/four-types-exercise-can-improve-your-health-and-physical-ability .

Audio is unlocked by Start/Confirm/Test sound gestures. Keep the app foregrounded with screen on; iOS may suspend audio/timers in background. Countdown uses an absolute deadline and catches up when JavaScript resumes. Closing/reloading resets the rest timer; saved sets remain.

Service worker precaches app and every illustration; failed installation retains old worker. Updates wait for user activation (or all old tabs to close). The v2.0 worker has no update prompt: close all old app/browser tabs and reopen once online to activate v2.1. No reinstall or storage clearing required.

Validation: JavaScript syntax and isolated Node tests for v2.0 data preservation, backup, date, previous results, progression branches, timer deadline and invalid imports. Browser access to local preview was denied. Real mobile layout, audio output, Safari on physical iPhone, offline launch and actual SW lifecycle have NOT been tested. Generated exercise images visually reviewed, not clinically certified.

## v2.1.1 — reschedule

Open a workout from Today or Calendar and select «Перенести тренировку». Pick a later date; preview shows shift and final date. The selected session and subsequent sessions shift equally. Completed sessions cannot be moved. Partial set records remain attached to their original session IDs. An optional 24-element `scheduleOffsets` array stores cumulative calendar-day offsets relative to the original schedule. JSON export/import retains it; older backups remain valid. Before each move the entire previous state is saved locally under `training55-backup-before-reschedule`. Failed writes roll back in-memory changes. Calendar ICS export reflects the new workout dates; previously imported phone-calendar events require manual replacement.

Regression tests cover repeated transfers, year boundaries, unchanged logs/metrics/completion, equal subsequent gaps, rejected invalid/backward/completed transfers, backup, write failure rollback and ICS output. Run `node tests/regression.cjs`. Physical iPhone and browser UI not tested for this update.

## v2.1.2 — set entry defaults

Repetitions, weight and RIR inherit the nearest earlier set value for the same exercise in the same session. Existing values (including zero and explicitly cleared fields) take precedence. Weight defaults to 12 kg when neither this nor earlier sets contain a weight. New pain selections default to no; recorded pain is never overwritten or carried to another set. Guided field edits persist as drafts, without marking sets complete. Table defaults are captured on completion. No changes are made to existing diary entries. Regression tests cover inheritance, overrides, zeros/blanks, isolation, pain and weight defaults and draft persistence. Browser/iPhone UI was not tested.

## v2.1.3 — default RIR

RIR defaults to 2 when no current or earlier set value exists. Existing values, including zero and explicitly cleared fields, remain unchanged; corrections carry to subsequent sets of the same exercise. Covered by regression tests. Physical iPhone not tested.

## v2.1.4 — repetitions from the plan

When no saved or preceding set value exists, repetitions default to the lower bound of the exercise target for the session week. Plank uses its seconds target. This affects both the table and guided mode. Existing entries and manual corrections retain priority. Regression tests cover introductory and later weeks, plank, previous-set overrides and explicitly cleared fields. Physical iPhone not tested.

## v2.1.5 — empty draft fallback fix

Supersedes v2.1.2–2.1.4 empty-field behavior: empty strings, whitespace and null in unfinished sets no longer suppress default values. They fall back to a nonempty preceding value or the plan/RIR 2/weight 12 defaults. Completed records are displayed unchanged, including missing fields and zero. Rendering does not rewrite stored data. Table completion captures displayed defaults. Regression tests inspect generated guided/table HTML with old empty drafts, plus completed history preservation and persistence on confirmation. Device-specific Safari UI remains untested.

## v2.1.6 — guided exercise target

The active exercise now displays its planned sets and repetition range directly under the title, using the same week-specific target as the exercise cards. Plank displays seconds. The title also shows current set out of total sets. Diary behavior is unchanged. Generated-markup regression checks cover early/later-week targets and plank. Physical iPhone UI not tested.

## v2.1.7 — prevent stale script updates

The HTML references a versioned upgrade.js URL, which is also included in the offline precache. Installation uses Request cache=reload to refresh previously cached HTTP responses; service worker registration uses updateViaCache=none. This prevents a fresh version label from loading a prior cached exercise UI. LocalStorage is untouched. Tests check install request cache policy and HTML/precache URL consistency. This was identified as a possible cause of stale iPhone UI; not reproduced on a physical iPhone.

## v2.1.8 — guided mode controls

Start and Reschedule controls (including an open reschedule form) are hidden while the selected workout is in guided mode. They reappear on closing the mode, completing the workout or stopping after reported pain. Completion clears guided state before re-rendering. Regression checks cover these transitions and re-rendering during an active workout. Diary schema unchanged; physical iPhone not tested.

## v2.1.9 — guided workout layout

Guided mode shows the current exercise with its rest countdown and duration/start/skip controls above the illustration. Below it, read-only cards list remaining exercises once each in plan order. Completed exercises and the duplicate editable overview are hidden only during guided mode; closing restores the diary overview and standalone timer. Countdown keeps the same absolute deadline. Tests cover ordering, current-exercise exclusion, advancement and layout state restoration. Actual browser/iPhone layout remains unverified.
