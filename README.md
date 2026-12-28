# Rollcall

Personal, local-only attendance tracker for iPhone.

## Install on an iPhone
1. Create a GitHub repository and upload the contents of this folder to its root (not the folder itself).
2. In the repository, select Settings → Pages. Choose Deploy from a branch → main → / (root) → Save.
3. Open the GitHub Pages HTTPS address in Safari on the iPhone, then select Share → Add to Home Screen (open as web app if offered).
4. Start the app, go to Manage and edit Term 3's actual start/end dates. Add all courses, then add recurring sessions for each weekday and generate the timetable. Review the counts and calendar before recording attendance.
5. Add individual classes or reschedule from the calendar whenever needed.

No server, login, analytics or external libraries. Attendance data is kept on the device's web-app storage, and the service worker caches the app for offline use after the first successful load. Use Export backup periodically; deleting the web app or clearing website data may remove records. Different browser installations may have separate storage.

## Behaviour
- 1, 0.75 and 0.5 credits correspond to 20, 15 and 10 expected sessions.
- Attendance = attended / (attended + absent). Medical leave is excluded. Permitted absences = floor((expected sessions - approved medical leaves) / 5). Negative leaves indicate an exceeded limit.
- Past unmarked classes become absent when the app next runs or resumes after midnight (there is no always-running background process). Any past session can be corrected using Calendar or the course history.
- Cancelled sessions do not count towards attendance; reschedule the same session to keep one attendance record.
- Recurring schedule generation caps each course at its expected session total. Add custom classes or use rescheduling when needed. Regeneration preserves marked sessions, manual additions and reschedules.
- Swipe right for attended, left for absent. Buttons provide the same actions.
- To get a 6:30 PM notification while the web app is closed, use iOS Reminders with a daily repeat. The app gives setup instructions and displays an evening warning when opened with unmarked classes. A server-free web app cannot promise scheduled background push.
- Archived terms remain accessible from the term switcher.

## Pre- and post-midterm timetable (v2)
- In Manage -> Edit term, enter the last pre-midterm teaching date and first post-midterm teaching date. The gap is excluded from recurring classes.
- Assign each course to Both halves, Pre-midterm, or Post-midterm. Set optional course start/end dates if needed. Course generation stops at the credit-based session limit.
- Manage -> Weekly timetable has two timetable views. Select Pre-midterm or Post-midterm; add weekly classes accordingly. When a class has exactly the same recurring slot in both periods, select Both halves when adding the weekly class.
- Select Generate timetable when both periods are set. Check the counts and calendar. Old timetables and locally stored attendance remain compatible; marked sessions are retained, so review previously recorded dates when changing a timetable.
- If updating an existing GitHub Pages installation, upload the new files to the same repository and replace the old files. Keep the same app URL. Export a backup before updating; do not delete the existing app.
