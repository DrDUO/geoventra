# 07 · Interface Showcase

GeoVentra has two portals with deliberately different interfaces: a **lecturer dashboard** built for scheduling, monitoring and reporting, and a **student app**
built for a fast, guided check-in on a phone. Both use the same blue, black and white identity, 3D-styled cards, and light and dark themes.

> The images below are **design renders** of the real interface using sample data (names, course and code are examples). They are not captured from a live deployment.

---

## 1. Lecturer: activating attendance

<img src="images/lecturer-interface-3d.png" alt="3D design render of the GeoVentra lecturer dashboard activating an attendance" width="100%">

| Element on screen | What it does |
|---|---|
| **Sidebar** | Lecturer profile (initials, name, staff ID) and section links (Live now, Set attendance, Scheduled, Submissions) that follow the scroll, with a logout button. |
| **Live card** | Shows the running attendance: course, the 6-digit class code in large digits, a countdown to the end, the radius, how many students are present, the place name and how the classroom point was captured (app GPS or browser). |
| **1 · Course** | The course code for this attendance. A course cannot have two overlapping attendances. |
| **2 · Schedule** | Start and end date and time. The server's clock decides whether the window is open. |
| **3 · Location and radius** | Captures the classroom point by averaging GPS readings, shows the achieved accuracy, and lets the lecturer set the allowed radius (quick presets, 100 to 150 m recommended). |
| **Location policy** | Chooses what happens when a student's location cannot be confirmed: *save and flag for review* or *block (strict)*. |
| **Activate Attendance** | Creates the session and shows a confirmation with the **class code** to announce in the room. |

## 2. Student: marking attendance

<img src="images/student-interface-3d.png" alt="3D design render of the GeoVentra student app marking attendance" width="100%">

| Element on screen | What it does |
|---|---|
| **Top bar** | App name, the student's photo or initials and name, and a logout button. |
| **1 · Select course** | Lists only the courses that are running now. |
| **2 · Enter class code** | Six digit boxes with auto-advance, backspace and paste support. |
| **3 · Verify your face** | A live camera with a guide circle. The student passes the liveness steps (open mouth, turn head, face the camera) while lighting and framing are checked. |
| **Capture and Mark** | Takes the photo and face vector, and the phone submits them together with its averaged GPS position, accuracy and source. |
| **Result** | A clear message: *verified*, *recorded for review*, or *refused* with the reason. |

## 3. How the two screens work together

```mermaid
sequenceDiagram
  actor L as Lecturer
  actor S as Student
  L->>L: Activates attendance (course, time, location, radius)
  L-->>S: Announces the 6-digit class code in the room
  S->>S: Opens the app and selects the running course
  S->>S: Enters the code and passes the face check
  S->>L: Record appears on the live card and in the table
  Note over L,S: Verified, or flagged for review with its evidence
```

1. The lecturer **activates** the attendance and the dashboard shows a live card with the class code.
2. The lecturer **announces** the code. It can be spoken, written on a blackboard or shown on a screen.
3. Each student **selects the running course, enters the code and verifies their face** while the phone reads GPS.
4. The server **decides** (identity, session, presence, integrity) and the record appears in the lecturer's table with its **Check** badge, distance, accuracy and source.

## 4. Design notes

| Aspect | Approach |
|---|---|
| Identity | Blue, black and white, with a cyan accent for live and active states |
| Depth | 3D-styled cards and buttons, isometric diagrams in the documentation |
| Themes | Light and dark mode, remembered per device |
| Responsiveness | The student interface is mobile-first; the lecturer dashboard adapts from desktop to tablet and phone |
| Different interfaces | Students and lecturers have distinct layouts, matching their different tasks |
| Feedback | Processing indicators on every action, and clear pop-up messages for success, errors and redirects |
| Reusable components | Digit boxes, status pills, evidence badges, live cards and tables share one design language |

## 5. Replacing the renders with real screenshots

When you have a deployment, you can swap in real captures:

1. Capture the lecturer dashboard on a desktop (about 1440 × 900) and the student screen on a phone (about 390 × 844), using sample data and no real student information.
2. Save them in `docs/images/` as `lecturer-interface.png` and `student-interface.png`.
3. Update the two image links in this file and in the README.
