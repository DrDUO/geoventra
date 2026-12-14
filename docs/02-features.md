# 02 · Features

*See the interface in [07 · Interface showcase](07-interface-showcase.md).*

## What makes GeoVentra different

| # | Distinguishing feature | Why it matters |
|---|---|---|
| 1 | **Layered verification** (face, class code, time window, geofence, one mark per session) | No single shared or spoofed signal decides attendance. |
| 2 | **Accuracy-aware geofencing** | The distance check uses the real GPS accuracy of both the student's and the lecturer's readings, capped at a maximum tolerance, instead of treating a rough fix as exact. |
| 3 | **Flag, don't silently reject** | A student whose location cannot be confirmed is saved and flagged for the lecturer (or blocked, if the lecturer chooses strict mode). |
| 4 | **Native GPS in the Android app** | The app asks Android directly for a high-accuracy fix and falls back to the browser automatically if it cannot. |
| 5 | **Reading quality is engineered** | The phone listens for up to 25 to 30 seconds and averages its best readings, instead of trusting the first (often rough) one. |
| 6 | **Works without classroom hardware or Wi-Fi** | The class code can be spoken, written on a board or shown on a screen. |
| 7 | **Evidence trail on every record** | Time, place name, distance, accuracy and source (app or browser) are stored. |
| 8 | **Personal QR sign-in** | Each student has a QR code that signs them in from a picture, with an animated scan on the login page. |
| 9 | **One codebase, three delivery channels** | Browser, installable PWA and Android app all run the same live site, so updates are instant. |

## Student features

- **Guided registration wizard** in three slides (personal details, faculty and contact, face verification) with required fields and validation.
- **Live face capture with liveness:** open your mouth, turn your head, then face the camera. The face must be centred in a circle, well lit, and neither too near nor too far.
- **Face vector** (128 values) captured at registration and compared at every attendance.
- **Two ways to sign in:** matric number and last name, or an uploaded personal QR code picture.
- **Personal QR code** shown on the dashboard and downloadable as an image.
- **Mark attendance in three steps:** choose an active course, enter the 6-digit class code (digit boxes with auto-advance and paste support), verify the face.
- **Clear feedback:** the result is shown as verified, recorded for review, or refused with the reason.
- **Attendance history grouped by course,** newest first, with summary tiles and a readable place name for each record (for example the building and campus), linked to a map.
- **Light and dark mode,** responsive 3D-styled interface, installable as an app.

## Lecturer features

- **Schedule attendance:** course code, start and end date and time, classroom location, allowed radius and a location policy.
- **Classroom location capture:** the phone listens to GPS and averages the best readings, shows the achieved accuracy, offers a "check on map" link and warns when the reading is rough.
- **Adjustable radius** with quick presets, and a recommendation of 100 to 150 m.
- **Location policy:** *save and flag for review* or *block (strict)* when a student's location cannot be confirmed.
- **Live attendance cards:** the class code in large digits, a countdown to the end, radius, number present, place name, and how the classroom point was captured.
- **Safe scheduling rules:** two attendances for the same course cannot overlap in time.
- **Manage sessions:** edit the schedule, radius and policy of a session that has not ended, or delete a session together with its records.
- **My Scheduled Attendance:** a table with status (not active yet, ongoing, ended), class code, dates, radius and submission count, with search and pagination.
- **Submitted Attendance:** matric number, names, faculty, department, course, date, time, place, a location-check badge (verified, review, no location) with distance and accuracy, the GPS source (app or browser), and the student's photo (click to enlarge).
- **Search, pagination and serial numbers** on both tables.
- **Reports:** export every matching record to Excel, or print to PDF.
- **Guided navigation:** a sidebar with the lecturer's profile and section links that follow the scroll.

## Platform and mobile features

- **Responsive** layout for phones, tablets and desktops, with a 3D visual style and light and dark themes.
- **Installable PWA:** manifest, icons, service worker with offline page, and an app shell with a branded header and a five-tab bottom navigation (Home, Student, Lecturer, Guide, Features).
- **Branded loader:** the logo and name on startup and between pages.
- **First-run permission sheet** for camera and location.
- **Android app (Capacitor):** the same site in a native shell with native location, camera and location permissions, a branded icon and an automatic retry page if the first load fails.
- **Instant updates:** changes to the live site reach every client without rebuilding the app.

## Reliability and operations

- **One attendance per student per session,** enforced by a database unique key.
- **Self-checking database schema:** missing columns introduced by updates are added automatically when possible.
- **Clear error messages** for database problems instead of a blank failure.
- **Place-name caching:** each session's place name is looked up once and stored.
- **Time zone and server-side time checks** so the attendance window is judged by the server, not the phone.
