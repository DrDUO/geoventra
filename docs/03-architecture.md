# 03 · Architecture

## 1. The 3D framework

<img src="images/3d-framework.png" alt="GeoVentra 3D framework architecture" width="100%">

GeoVentra is organised into five layers. Each layer depends only on the one beneath it, so any layer can change without rewriting the others.

| Layer | Responsibility | Main elements |
|---|---|---|
| **01 Experience** | What users see and touch | Student app, lecturer dashboard, landing and portals (responsive, light and dark) |
| **02 Client intelligence** | Work done on the phone | Face engine (liveness and 128-point vector), QR scanner, location engine (native or browser, averaged), report tools |
| **03 Services** | Rules and decisions | PHP JSON API, verification engine, session manager, reverse geocoding |
| **04 Data** | What is stored | MySQL (students, lecturers, sessions, attendance), photo files, face vectors, QR tokens, hashed passwords |
| **05 Platform** | How it is delivered | HTTPS web server, PWA layer, Android shell, safe defaults |

**Key design decision:** the heavy, privacy-sensitive computation of the face vector happens **on the phone** (layer 02). The server receives the vector
and photo, and decides. This keeps server load low during the burst when a large class marks at once.

## 2. System context

```mermaid
flowchart LR
  S["Student<br/>browser, PWA or Android app"]
  L["Lecturer<br/>browser, PWA or Android app"]
  subgraph GV["GeoVentra platform"]
    UI["Responsive web client<br/>HTML, CSS, JavaScript, Bootstrap"]
    API["PHP JSON API"]
    DB[("MySQL")]
    FS[("Photo storage")]
  end
  OSM["OpenStreetMap Nominatim<br/>place names"]
  S --> UI
  L --> UI
  UI -->|"AJAX / JSON over HTTPS"| API
  API --> DB
  API --> FS
  API -->|"reverse geocoding"| OSM
```

## 3. Component view

```mermaid
flowchart TB
  subgraph Client["Client: phone or computer"]
    UI["Responsive UI<br/>Bootstrap + jQuery"]
    FACE["Face engine<br/>face-api.js"]
    QR["QR scanner<br/>jsQR"]
    LOC["Location engine<br/>native or browser GPS"]
    SHELL["App shell and service worker"]
  end
  subgraph Server["Web server: PHP"]
    API["JSON API"]
    AUTH["Session authentication"]
    VER["Verification engine"]
    GEO["Reverse geocoder"]
  end
  subgraph Store["Storage"]
    DB[("MySQL")]
    FILES[("Photo files")]
  end
  OSM["OpenStreetMap Nominatim"]
  UI --> FACE
  UI --> QR
  UI --> LOC
  SHELL -.-> UI
  UI -->|"AJAX over HTTPS"| API
  API --> AUTH
  API --> VER
  API --> GEO
  VER --> DB
  API --> FILES
  GEO --> OSM
```

## 4. Key interactions

### 4.1 Lecturer opens an attendance

```mermaid
sequenceDiagram
  actor L as Lecturer
  participant App as Dashboard
  participant API as PHP API
  participant DB as MySQL
  participant OSM as OpenStreetMap
  L->>App: Capture classroom location
  App->>App: Listen to GPS and average the best readings
  L->>App: Course, time window, radius, location policy
  App->>API: create session (location, accuracy, source)
  API->>API: Reject if the same course overlaps in time
  API->>OSM: Reverse-geocode the classroom point
  API->>DB: Save session, attendance ID and class code
  API-->>App: Attendance ID and 6-digit class code
  App-->>L: Live card with code and countdown
```

### 4.2 Student marks attendance

```mermaid
sequenceDiagram
  actor S as Student
  participant App as Student app
  participant API as PHP API
  participant DB as MySQL
  S->>App: Choose course and enter class code
  App->>App: Liveness check and face vector capture
  App->>App: Listen to GPS (up to 25 seconds)
  App->>API: mark (code, face vector, photo, position, accuracy, source)
  API->>DB: Load the session and the student
  API->>API: Check time window and duplicate mark
  API->>API: Compare face vector (distance 0.5 or less)
  API->>API: Check the class code
  API->>API: Grade the location
  alt Strict mode and location not verified
    API-->>App: Refused with the reason
  else Otherwise
    API->>DB: Save record and evidence
    API-->>App: Verified, or recorded for review
  end
```


## 5. Deployment view

```mermaid
flowchart LR
  subgraph Devices["User devices"]
    A["Android app<br/>Capacitor shell"]
    B["Browser or PWA<br/>Android, iPhone, laptop"]
  end
  subgraph Host["Web host"]
    W["Apache and PHP"]
    M[("MySQL")]
    U[("uploads folder")]
  end
  A -->|HTTPS| W
  B -->|HTTPS| W
  W --> M
  W --> U
  W -->|"reverse geocoding"| O["OpenStreetMap Nominatim"]
```

The Android app is a thin native shell that opens the live site, so there is **one server-side codebase** for every client.

## 6. Security and privacy controls

| Area | Control |
|---|---|
| Transport | HTTPS is required (also needed for camera and location in browsers) |
| Authentication | Session-based access to lecturer and student actions; lecturer passwords stored as hashes |
| Database access | Prepared statements for queries |
| Tokens and codes | Student QR tokens are random 128-bit values; class codes are generated with a cryptographically secure random function |
| Integrity | One mark per student per session enforced by the database; the server decides time windows |
| Evidence | Each record stores time, place, distance, accuracy and source for later review |
| Data ownership | A lecturer can only see, edit and delete their own sessions and records |

See [Limitations and roadmap](06-limitations-and-roadmap.md) for items that should be reviewed before wide rollout.

## 7. Scalability notes (design considerations)

These are design considerations for large classes, to be confirmed by load testing in the pilot.

- **Burst load:** about 2,000 students may submit within minutes. The server does one session lookup, one face comparison and one insert per mark.
- **Client-side AI:** face-vector computation runs on the phone, not the server.
- **Payload size:** attendance snapshots should be downsized before upload to reduce bandwidth and storage.
- **Model delivery:** face models should be hosted locally and cached by the app, instead of downloaded from a public network at each use.
- **Place names:** reverse geocoding is done once per session and stored, so student marking does not depend on an external service.
- **Tables:** lecturer tables page and filter in the browser; server-side paging is the next step for very large datasets.
