# 06 · Limitations, Responsible Use and Roadmap

## 1. Known limitations

| Area | Limitation |
|---|---|
| **Location precision** | GPS cannot prove that a student is inside a specific room. Typical indoor accuracy is tens of metres, so the system proves "near the venue", not "in the room". Students just outside, or in the next hall, may pass. |
| **Browser location** | A browser chooses its own location source, so readings can be rough. The Android app improves this but cannot remove physical limits indoors. |
| **iPhone** | iPhone users use browser location. The system grades their location fairly instead of blocking them, but their accuracy is usually lower. |
| **Liveness** | Liveness checks run on the phone, so a determined attacker may bypass them. Server-side or hardware-backed liveness is a possible future step. |
| **Fake GPS** | Browsers cannot detect fake-location apps. The face and class-code checks still apply. |
| **Class code sharing** | A code announced in class can be forwarded. The face check, time window and location reduce this but cannot eliminate collusion. |
| **Scale** | The design considers classes of about 2,000 students, but load behaviour has still to be measured in a pilot. |
| **Security review** | Before wide rollout, an independent review is recommended (input and output encoding, upload validation, rate limiting, access control on stored photos). |
| **Student sign-in** | Matric number and last name are low-entropy credentials. Marking still needs the face, code and location. |
| **Dependencies** | Place names depend on a public geocoding service. When unavailable, coordinates are shown instead. |

## 2. Privacy and responsible use

GeoVentra processes **biometric data** (face vectors and photos) and **location data**. Deployments should:

- obtain **informed consent** at registration, explaining what is collected and why;
- collect only what is needed (**data minimisation**) and set a **retention period**, deleting data when it is no longer needed;
- restrict access to the database and the photo folder, use HTTPS, and keep **backups secure**;
- offer a **non-biometric alternative** for students who cannot or will not use face verification;
- provide a route for students to **view, correct and delete** their data;
- have the deployment reviewed against the applicable law (for example the Nigeria Data Protection Act 2023, or GDPR for international deployments).

## 3. Roadmap

*These are plans and options under evaluation, not shipped features.*

### Next: field pilot
- Measure location accuracy by hall for app GPS and browser GPS.
- Measure flag rates, face-match failures and server response time under real class load.
- Tune the default radius, the tolerance cap and the face-match threshold from real data.

### Under evaluation
- **Hall registry:** named lecture halls placed accurately once (for example on a satellite map), shared by all lecturers, with an optional bounded refinement from many students' readings.
- **Crowd consistency check:** judge each student against the typical position of the class, as an extra automatic signal.
- **One phone per student:** bind an account to the first device to limit one phone marking for many people.
- **Large-class optimisations:** smaller attendance snapshots, locally hosted and cached face models, server-side paging.
- **Native iPhone shell** with native location.
- **Fake-GPS detection** in a native build.
- **Reports:** analytics by course, hall and period, and an administrator role per school.

### Excluded by design constraints
- Features that require **classroom Wi-Fi** or other installed hardware, because many schools do not have them.
- Features that require the lecturer to perform extra actions during class, such as releasing codes in timed windows or reviewing a queue of flagged records.

## 4. Success criteria for the pilot

| Criterion | Target to agree with stakeholders |
|---|---|
| Time to mark 90% of a class | Clearly faster than roll call |
| Honest students flagged | Low enough that lecturers do not need to check most flags |
| Proxy attempts detected | Reported and confirmed in spot checks |
| Reliability in a 1,000+ student session | No failed or delayed submissions during the first minutes |
| Student adoption | Most students register and mark without help |
