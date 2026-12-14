<div align="center">

# GeoVentra

**Face-verified, geofenced attendance for university lecture halls.**

Web · Installable PWA · Android app &nbsp;|&nbsp; Built for large classes &nbsp;|&nbsp; No classroom hardware, no Wi-Fi required

<img src="docs/images/3d-framework.png" alt="GeoVentra 3D framework architecture" width="900">

</div>

---

## What is GeoVentra?

GeoVentra is a mobile-first attendance platform for universities. A lecturer opens an attendance session for a course, and
students mark themselves present from their phones. Instead of trusting a single signal, GeoVentra checks **who** is marking
(face with liveness), **when** (an active time window and a class code announced in the room) and **where** (a geofence around
the classroom, graded by how accurate the phone's location really is).

It was designed around real constraints of large Nigerian-university-style lecture halls: classes of **up to about 2,000 students**,
rooms with **either a projector or only a blackboard**, **no reliable Wi-Fi**, and phones whose GPS is often only accurate to tens of metres indoors.

## Highlights

| | |
|---|---|
| **Face + liveness** | Students register with a live face capture (open mouth, turn head) and are matched against a 128-point face vector when they mark. |
| **Geofencing that admits its limits** | Distance is judged with the real GPS accuracy of both phones. Uncertain cases are **flagged for the lecturer**, not silently rejected. |
| **Works with a blackboard or a screen** | A 6-digit class code the lecturer can say aloud, write on the board or show on a screen. |
| **One app, three ways to use it** | Browser, installable PWA, and an Android app that uses the phone's native GPS for better accuracy. |
| **QR sign-in** | Every student gets a personal QR code and can sign in by uploading its picture. |
| **Lecturer control** | Schedule, edit and delete sessions, see a live code with countdown, search, paginate and export records to Excel or PDF. |
| **Transparent evidence** | Each record stores time, place name, distance, GPS accuracy, and whether the reading came from the app or the browser. |

## How it works

1. **Lecturer** picks a course and time window, captures the classroom location, sets a radius and chooses what happens when a student's location cannot be confirmed (*flag for review* or *block*). GeoVentra issues a 6-digit class code.
2. **Student** picks the active course, types the class code, passes the live face check, and the phone listens to GPS and averages its best readings.
3. **GeoVentra decides:** the record is **Verified**, **Review** (saved and flagged) or refused in strict mode, and stores the evidence behind that decision.

## Architecture at a glance

Five independent layers (details in [Architecture](docs/03-architecture.md)):

| Layer | Purpose |
|---|---|
| **Experience** | Student app, lecturer dashboard, landing and portals |
| **Client intelligence** | Face engine, QR scanner, location engine, report tools (run on the phone) |
| **Services** | PHP JSON API, verification engine, session manager, reverse geocoding |
| **Data** | MySQL, photo storage, face vectors, QR tokens |
| **Platform** | HTTPS server, PWA layer, Android shell, safe defaults |

<img src="docs/images/trust-stack.png" alt="GeoVentra multi-signal verification model" width="900">

## Interface preview

<table>
  <tr>
    <td width="50%"><img src="docs/images/lecturer-interface-3d.png" alt="Lecturer activating an attendance"></td>
    <td width="50%"><img src="docs/images/student-interface-3d.png" alt="Student marking attendance"></td>
  </tr>
  <tr>
    <td align="center"><b>Lecturer:</b> schedule, capture the classroom, activate and announce the class code</td>
    <td align="center"><b>Student:</b> choose the course, enter the code, verify the face</td>
  </tr>
</table>

*Design renders with sample data. See [Interface showcase](docs/07-interface-showcase.md).*

## Documentation

| Document | What it covers |
|---|---|
| [01 Descriptive analysis](docs/01-descriptive-analysis.md) | The problem, the solution, who it serves, design principles, comparison with alternatives |
| [02 Features](docs/02-features.md) | Distinguishing features and the complete feature catalogue |
| [03 Architecture](docs/03-architecture.md) | 3D framework, system context, components, sequences, data model, deployment, security |
| [04 Verification model](docs/04-verification-model.md) | The five verification gates, location grading, threats and mitigations |
| [05 Mobile and deployment](docs/05-mobile-and-deployment.md) | PWA, Android shell, native location bridge, deployment checklist |
| [06 Limitations and roadmap](docs/06-limitations-and-roadmap.md) | Honest limits, privacy and responsible use, what comes next |
| [07 Interface showcase](docs/07-interface-showcase.md) | 3D renders of the lecturer and student interfaces and how they work together |

## Technology

| Area | Technology |
|---|---|
| Front end | HTML, CSS, JavaScript, jQuery, AJAX, Bootstrap 5, SweetAlert2 |
| Face and QR | face-api.js (in the browser), jsQR, qrcodejs |
| Back end | PHP (PDO), MySQL |
| Reports | SheetJS (Excel export), browser print to PDF |
| Mobile | Progressive Web App (manifest, service worker), Capacitor 8 Android shell with native geolocation |
| Place names | OpenStreetMap Nominatim (reverse geocoding) |

## Project status

GeoVentra is working software that has been developed and tested in a development environment. The next step is a **field pilot in real
lecture halls** to measure location accuracy, flag rates and load at scale. Items in the roadmap are plans, not shipped features.
See [Limitations and roadmap](docs/06-limitations-and-roadmap.md).

## Privacy and responsible use

GeoVentra processes **biometric data** (face vectors and photos) and **location data**. Deployments should obtain informed consent, apply
data-minimisation and retention rules, secure storage, and follow the applicable law (for example, the Nigeria Data Protection Act 2023 or GDPR).
See the guidance in the [last document](docs/06-limitations-and-roadmap.md).

## About this repository

This repository contains **documentation only** (this README and the `docs/` folder). The application source code is maintained separately.

## Author and licence

- Author / institution: *add your name and institution here*
- Licence: *add your licence here (for example CC BY 4.0 for the documentation)*
- Contact: *add contact details here*
