# CLAUDE.md

Strong Start, a first training tracker for a young beginner. It is a cut-down copy of Rule Coach (the IronCoach folder), made on 24/12/2026 from Rule Coach build 53, and edited directly since. Vanilla JS: app.js, index.html, style.css, sw.js. Deploy is a push to main (GitHub Pages, repo BennRule/StrongStart, live at https://bennrule.github.io/StrongStart/).

This repo is public and the person using the app is a child. Nothing that identifies her goes in it: no name, no age, no health or body detail, not in code, comments, commit messages or this file. Coaching context is in Claude's memory.

- Storage. Same Firestore project as Rule Coach (rulecoach-c2fba, collection `rulecoach`, no auth), but every doc and every localStorage key starts `strongstart_` (`_strongstart_` for local-only keys). This matters twice over: the cloud docs must not collide with Rule Coach's, and localStorage is shared by every app on bennrule.github.io, so a shared key would let one app overwrite another's data on the same phone. Docs: strongstart_programme, strongstart_settings, strongstart_active_session, and the history as strongstart_sessions_<year> plus strongstart_sessions_index (same scheme and same rules as Rule Coach: a manual edit to a year doc writes the same updatedAt into the doc and the index).
- The user's name lives only on the phone (`_strongstart_name`, set in Settings). It is never synced.
- No bodyweight, waist, calorie or estimated one-rep-max anywhere in this app, and no tonnage in the summaries. Do not add them back.
- A localhost tab stays off the cloud unless the address carries `?sync`, as in Rule Coach.
- Programme: two full-body sessions done in turn (rotation, not weekdays). Exercise flags on top of Rule Coach's: `bw` (no weight to log), `repUnit` (what the count is when it is not reps: `sec`, `m`), `free` (her own pick, never progressed, always starts blank), `step` (the smallest weight step, used until two different weights have been logged for that exercise, after which the real gap is used).
- Learning phase: the first `introSessions` sessions (6, or the number in the settings doc; 0 switches it off) run two sets of everything and change no weights, except that whatever was lifted becomes the plan for next time. Saved sessions from this phase carry `intro: true` and do not count towards a weight increase.
- Progression is deliberately slow: one step up only after every set reached the top of its rep range, at the same weight, in two full sessions running, and never when the effort was marked Too hard. Two or more reps short of the bottom of the range (on average), or short at all with Too hard, steps down. Effort is stored in the old `rpe` field as 5, 7 or 9.
- The end-of-session message (`App.today.cheer`) is built on the phone from the history. Every statement in it must be a fact from the log. It does not call any outside service.
- Off in this copy: background rest alerts (the push worker serves one person), the Apple Watch link, Apple Health, import and clear-all, the programme reset button, and open-ended video search. The swap list leaves out barbell and advanced lifts.
- Bump `CACHE_NAME` in sw.js and `APP_BUILD` in app.js on every deploy.
- UI follows the apple-design skill, as Rule Coach does. Anything read during a session is 16px or larger.
