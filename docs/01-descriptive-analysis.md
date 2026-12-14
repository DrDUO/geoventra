# 01 · Descriptive Analysis

## 1. Executive summary

Taking attendance in a large lecture hall is slow, easy to cheat, and hard to verify afterwards. Technology answers often rely on one
signal: a code, a QR, or a GPS point. Each of these can be shared or spoofed, or is unreliable indoors.

**GeoVentra combines several imperfect signals so that no single one has to be perfect.** It confirms identity with a live face check,
confirms the session with a class code and time window, estimates presence with a geofence that accounts for GPS error, and
records the evidence behind every decision. When the location cannot be confirmed, the system **flags the record for the lecturer
instead of silently rejecting an honest student**.

## 2. The problem

| Challenge | Why it matters |
|---|---|
| **Large classes (hundreds to about 2,000 students)** | Roll calls and signature sheets take lecture time and are error-prone. |
| **Proxy attendance** | A friend can sign or mark for someone else, and codes spread instantly through messaging groups. |
| **Indoor location is imprecise** | Phone GPS indoors is often only accurate to tens of metres, and a browser may return a rough Wi-Fi or tower fix first. |
| **Mixed classroom technology** | Some halls have a projector, others only a blackboard, so a screen-based method cannot be the only one. |
| **Limited infrastructure** | Many schools have no classroom Wi-Fi, so network-based checks and beacons cannot be assumed. |
| **Diverse devices** | Students use many Android and iPhone models, some low-end. |

## 3. What GeoVentra is

GeoVentra is a **web-based attendance platform** delivered as a responsive website, an installable Progressive Web App and an
Android application. It has two portals:

- **Student portal:** register once with a live face capture, then mark attendance for an active class using a class code, a face check and the phone's location.
- **Lecturer portal:** schedule and manage attendance sessions, see a live class code, monitor submissions with their location evidence, and export reports.

## 4. Who it serves

| Actor | Needs | What GeoVentra gives |
|---|---|---|
| **Student** | A fast, fair way to be marked present | A guided face and location flow, personal QR sign-in, a history of attendance grouped by course with place names |
| **Lecturer** | Reliable records without losing lecture time | Scheduling, a live class code with countdown, search and pagination, evidence per student, Excel and PDF reports |
| **Department / institution** | Trustworthy data and auditability | Stored evidence (time, place, distance, accuracy, source), one record per student per session, consistent records across courses |

## 5. Design principles

1. **No classroom hardware.** Everything runs on the students' and lecturer's phones.
2. **Works with a blackboard or a projector.** The class code can be spoken, written or displayed.
3. **Layered trust.** Identity, session and presence are checked separately, so one weak signal does not decide the outcome.
4. **Honest about uncertainty.** GPS accuracy is measured and used. Uncertain results are flagged, not hidden.
5. **Graceful degradation.** Native Android location when available, browser location otherwise, and a clear message when neither is possible.
6. **One codebase for every client.** Updates to the website reach the browser, the PWA and the Android app at once.
7. **Evidence over assumption.** Every record keeps the data needed to review it later.

## 6. Comparison with common approaches

*Qualitative comparison based on the author's assessment of the typical strengths and weaknesses of each approach.*

| Approach | Extra hardware | Works without Wi-Fi | Works with a blackboard | Proves identity | Proves presence |
|---|---|---|---|---|---|
| Paper roll call or signature sheet | None | Yes | Yes | Weak (easy to sign for others) | Strong but slow |
| Spoken or written code only | None | Yes | Yes | None | Weak (codes are shared) |
| Rotating QR or code on a screen | A screen | Yes | **No** | None | Medium |
| GPS only | None | Yes | Yes | None | Coarse indoors |
| Bluetooth beacons | Beacons in every hall and a native app | Yes | Yes | None | Strong |
| Biometric terminals | A device per hall, with queues for large classes | Varies | Yes | Strong | Strong at the device |
| **GeoVentra** | **None** | **Yes** | **Yes** | **Face with liveness** | **Class code and graded geofence** |

GeoVentra does not claim to beat every alternative on every point. Its strength is combining several checks without any classroom installation.

## 7. A typical large-lecture scenario

1. Before class, the lecturer schedules attendance and captures the hall's location from the Android app. The dashboard shows a live card with the class code.
2. In the hall, the lecturer says the code aloud, writes it on the board or shows it on a screen.
3. Students open the app, choose the course, enter the code and pass the face check while the phone collects GPS readings.
4. The server verifies the face, code and time window, grades the location, and records the result with its evidence.
5. The lecturer watches the count grow, searches the table, sees which records are flagged and exports the report.

## 8. Intended outcomes and suggested pilot metrics

| Outcome | How to measure it in a pilot |
|---|---|
| Faster attendance | Time from opening the session to 90% of students marked, compared with roll call |
| Fewer proxy marks | Number of mismatched-face attempts, and the number of flagged records confirmed as genuine misuse |
| Fair treatment of honest students | Share of present students whose record is **Review** or **No location** |
| Location quality | Distribution of reported accuracy for app GPS versus browser GPS, by hall |
| Reliability at scale | Server response time and error rate during the first five minutes of a 1,000+ student session |
| Adoption | Share of students who register and mark without assistance |

## 9. Assumptions and constraints

- Students have a smartphone with a front camera, a data connection, and allow camera and location permissions.
- The site is served over HTTPS (required by phone browsers for the camera and location).
- Location accuracy depends on the phone and building, so the radius should be generous (100 to 150 m is the recommended starting point).
- Biometric and location data are personal data and must be handled under the applicable data-protection law.
