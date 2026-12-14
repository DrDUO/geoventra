# 04 · Verification Model

<img src="images/trust-stack.png" alt="GeoVentra multi-signal verification model" width="100%">

GeoVentra does not trust any single signal. An attendance passes **five gates**, and the outcome plus the evidence behind it is recorded.

## Gate 1 · Identity: who is marking?

| Check | Detail |
|---|---|
| Liveness | The student opens the mouth, turns the head, then faces the camera with the mouth closed. |
| Capture quality | The scene must be neither too dark nor too bright, and the face must be centred in a guide circle and neither too near nor too far. |
| Face match | A 128-value face vector is taken at capture and compared with the vector stored at registration. The match must be within a distance of **0.5**. |

## Gate 2 · Session: is class in session?

| Check | Detail |
|---|---|
| Time window | The server's clock must be between the lecturer's start and end time. |
| Class code | The student enters the 6-digit code the lecturer announces in class. |
| Session | The attendance ID and course must exist. |

## Gate 3 · Presence: is the student there?

1. The phone **listens to GPS for up to 25 seconds** and keeps the readings. In the Android app the readings come from Android's native location; in a browser they come from the browser.
2. It **averages the best readings** (weighted by their accuracy) to get a steadier position.
3. The server measures the **distance** between that position and the classroom point set by the lecturer.
4. The **tolerance** combines both phones' errors:

```
tolerance = min( 150 m ,  sqrt( studentAccuracy² + lecturerAccuracy² ) )
allowed   = radius + tolerance
```

A student is considered inside when `distance <= allowed`.

## Gate 4 · Integrity: can it be trusted?

- **One mark per student per session,** enforced by a database unique key.
- **Source recorded:** whether the position came from the Android app or the browser.
- **Evidence stored:** snapshot, time, place name, distance and accuracy.

## Gate 5 · Outcome: what is recorded?

```mermaid
flowchart TD
  A["GPS reading received?"] -->|No| N["Status: no_location"]
  A -->|Yes| B["Distance to classroom point"]
  B --> C["Tolerance = min(150 m, combined accuracy)"]
  C --> D{"Distance <= radius + tolerance?"}
  D -->|Yes| V["Status: verified"]
  D -->|No| R["Status: review"]
  V --> S["Record saved"]
  N --> M{"Lecturer policy"}
  R --> M
  M -->|"Save and flag for review"| S2["Record saved and flagged"]
  M -->|"Block (strict)"| X["Refused with the reason"]
```

| Status | Meaning | Flag-for-review policy | Strict policy |
|---|---|---|---|
| **Verified** | Inside the allowed area | Saved | Saved |
| **Review** | Outside the allowed area, or too inaccurate to be sure | Saved and flagged | Refused |
| **No location** | No GPS reading was available | Saved and flagged | Refused |

### Worked example

A hall has a **100 m** radius. The lecturer captured the point at **±20 m**. A student reports **±40 m** and is **130 m** from the point.

`tolerance = min(150, sqrt(40² + 20²)) = 44.7 m`, so `allowed = 100 + 44.7 = 144.7 m`. The student at 130 m is **verified**. A student 190 m away would be **review**.

## Threats and mitigations

| Threat | Mitigation | Residual risk |
|---|---|---|
| A friend marks for someone else | Live face match with liveness | A very good recording or mask may defeat client-side liveness. See roadmap. |
| Class code forwarded to someone outside | Face check, geofence and the time window | A present student and an outside friend can still cooperate. Spot checks help. |
| Student outside the hall | Geofence with accuracy tolerance | A student just outside, or in the next hall, may pass. |
| Poor GPS rejects an honest student | Flag-for-review policy and accuracy-aware tolerance | Some honest students are flagged and need the lecturer's judgement. |
| Fake GPS app | Face and class code still required | Browsers cannot detect fake location. A native build could add detection. |
| Double marking | Database unique key | None for the same account. |
| Stolen QR picture | The QR only signs in. Marking still needs face, code and location. | The holder can view that student's history. |
| Wrong classroom point | Accuracy shown and warned at capture, with a "check on map" link | The lecturer must verify the point. |

## Why not rely on GPS alone?

Phone location indoors is estimated from a mix of satellites, Wi-Fi and cell towers. Browsers decide which source to use, so the first reading is often a rough
network estimate. Platform vendors themselves recommend generous minimum geofence radii for this reason. GeoVentra therefore **uses location as graded evidence**
alongside identity and session checks, instead of as the only judge.
