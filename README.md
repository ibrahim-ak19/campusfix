# CampusFix: campus maintenance reporting for NUST

**Live app:** https://ibrahim-ak19.github.io/campusfix/
**Repository:** https://github.com/ibrahim-ak19/campusfix

<img src="campusfix-qr.png" alt="QR code linking to the live CampusFix app" width="180">

## Project members

| Name | Registration no. | Role |
|------|------------------|------|
| Syed Ibrahim Ali Akbar | 594250 | Group Lead |
| Muhammad Yousha Khalid | 620504 | Member |

## Overview

CampusFix is a web app for reporting broken things on the NUST H-12 campus. Instead of emailing an office and trying to explain where the problem is, you open the app, pick your school, tap the exact room on its floor plan, add a photo and a short description, and send it.

Every report lands in an admin office inbox with the building, floor and room already filled in. If several people report the same problem in the same room, their reports are merged into one ticket, so the admin can see which problems affect the most people. Students can comment on issues, back them up with "me too", and confirm when something has actually been fixed. An analytics page shows which buildings and which kinds of problems come up most, and how long fixes take.

The app is live and shared: a report sent from one phone shows up on every other open screen within a second or two.

## Technologies used

| Part | Technology |
|------|------------|
| Frontend | HTML5, CSS3, vanilla JavaScript (no framework, no build step) |
| Graphics | Hand-drawn SVG for the campus, buildings, floor plans and 3D view; HTML Canvas for compressing photos |
| Database | Google Firebase, Cloud Firestore (real-time sync between devices) |
| Offline storage | Browser localStorage, used as a backup when the database can't be reached |
| Hosting | GitHub Pages |
| Version control | Git and GitHub |
| Fonts | Sora and DM Sans (Google Fonts) |

## Introduction and motivation

Leaking taps, dead lights and broken chairs often stay broken for weeks. Reporting them means finding the right office, writing an email and explaining where the problem is. Many people notice the same fault and nobody reports it, or ten people report it separately. CampusFix makes the location automatic (you tap it on the plan), lets people attach photos, groups duplicate reports, and gives the administration data to plan repairs.

## Features

- **Illustrated campus:** a skyline with one hand-drawn building per school (SEECS, SMME, SCME, NBS, S3H, SADA, SNS, NICE, and the NLS law tower), plus school cards with live issue counts.
- **Interactive floor plans:** every school has drawn plans for each floor with classrooms, labs, washrooms, hallways, stairs, lifts, offices, cafés and prayer rooms. Every room is clickable.
- **3D building view:** the floors of a school stack up in 3D; tap any room on any floor to report there.
- **Heatmap:** colours every room by how many reports and "me too"s it has, so problem areas stand out.
- **Health grades:** each school gets a grade from A to E based on open issues, how many people reported them, urgency and average days to fix.
- **Photo reports:** choose a category (plumbing, electrical, furniture, AC and fans, Wi-Fi and IT, cleanliness, other) and urgency, write a description, and attach up to 4 photos. Photos are compressed in the browser.
- **Duplicate grouping:** if a problem of the same category is already open in that room, the new report and its photos are added to the existing ticket, and the form tells the user before they send it.
- **"Me too" button:** people can back up an existing report without writing a new one.
- **Live pins on the plan:** rooms with open issues show a pin with the report count; urgent issues pulse.
- **Community discussions:** every issue has its own page with a comment thread. Students can post anonymously, and the admin office posts official replies marked with a badge.
- **Campus feed:** all issues across NUST sorted by latest activity or most backed, filterable by school.
- **Fix confirmation:** when an issue is marked fixed, people can confirm it works, or press "Still broken" to reopen it and send it back to the admin office.
- **Moderation:** a word filter blocks offensive comments, anyone can report a comment, and the admin office can remove or keep it. The upload form reminds people to photograph the problem, not people.
- **Admin login:** the admin office signs in with an email and password. Only that account can change a ticket's progress, post official replies, remove comments or reset the data. Students don't need an account.
- **Admin office inbox:** all tickets ranked by number of reports, urgency and age, with every photo and comment, filters, search and status control (Reported → In progress → Fixed).
- **Analytics dashboard:** see the next section.
- **Fix-it Rush minigame:** a 45-second game on the SEECS ground floor plan. Faults such as leaking taps, flickering lights and broken chairs pop up; tap them before their timer ring runs out. Fast fixes build a combo, three misses end the shift, and the best score is saved.
- **Light and dark themes:** a toggle in the header; the choice is remembered.
- **Works on phones:** the layout adapts to small screens and every room is a large tap target.
- **Reset demo data:** a button in the admin inbox puts the sample reports back for everyone, handy before a presentation.
- **Live for everyone:** reports, comments and status changes sync across all devices in real time through Firebase.

## Architecture

```
 Every phone / laptop                                        Google Firebase
┌──────────────────────┐   ┌───────────────────────────┐   ┌──────────────────────┐
│ Interface            │ → │ App logic (JavaScript)    │ ⇄ │ Cloud Firestore      │
│ HTML, CSS, SVG       │   │ hash routing, floor-plan  │   │ "issues" collection, │
│ buildings and plans  │   │ generation, duplicate     │   │ one document per     │
│                      │   │ grouping, image resizing, │   │ ticket, live updates │
│                      │   │ analytics, live sync      │   │ pushed to everyone   │
└──────────────────────┘   └─────────────┬─────────────┘   └──────────────────────┘
                                         ↓
                           browser localStorage (offline copy and fallback)
 Hosting: GitHub Pages (static files, free)
```

- A single-page app in one `index.html` file with no build step and no framework.
- **Live shared database:** reports, photos, comments and status changes are stored in Google Cloud Firestore. Every open copy of the app subscribes to the `issues` collection, so a report sent from one phone appears on every other screen within a second or two, with a "New report just came in" alert. The header shows **Live** when connected.
- **Admin sign-in:** Firebase Authentication with email and password.
- **Offline fallback:** if the database can't be reached, the app keeps working and saves to the browser's localStorage. The header then shows **This device**.
- **Security rules** in Firestore ([`firestore.rules`](firestore.rules)) check every change on the server. Anyone can send a report or add to a ticket, but nobody except the signed-in admin can change its progress, post as the admin office, or delete it. Tickets must also have the required fields and stay within size limits.
- Floor plans are data: each school has a template (`spine`, `courtyard`, `L`, or the custom `seecs` and `law` layouts drawn from student descriptions) and a list of labs. Plans are generated from this data, so adding a building or swapping in a real layout means editing data, not drawing code.
- Data model: an **issue** (school, floor, room, category, status, timestamps) holds a list of **reports** (name, text, urgency, photos, time).
- Future work: NUST login (LMS/Qalam) so only students and staff can post, photo storage in Firebase Storage, and email or SMS notifications to maintenance staff.

## Users and stakeholders

| Stakeholder | What they do in CampusFix |
|---|---|
| Students and faculty | Report problems, attach photos, add "me too" |
| Admin office | Receives the inbox, prioritises, updates status |
| Maintenance staff | See the exact room and photos before going |
| University management | Use the analytics to plan budgets and contracts |

## Data analytics

Each report records school, floor, room, category, urgency, time reported and time fixed. The Analytics page shows:

- open issues, total reports, issues fixed in the last 30 days, and average time to fix
- issues by school, split by status
- open issues by category, with the most common one stated in the headline
- reports per day over the last 30 days
- the rooms that need the most attention, ranked by reports and "me too"s
- average days to fix, per school
- community activity: student comments, share posted anonymously, official replies, "me too"s, fixes confirmed, and issues reopened as still broken

## Setup and run instructions

**Easiest way:** open the live app at https://ibrahim-ak19.github.io/campusfix/ on any phone or laptop, or scan the QR code above. Nothing needs to be installed.

**To run it on your own computer:**

1. Download the code: click the green **Code** button on this page, then **Download ZIP**, and unzip it. Or clone it with Git:
   ```
   git clone https://github.com/ibrahim-ak19/campusfix.git
   ```
2. Open the `campusfix` folder and double-click `index.html`. It opens in your browser and works straight away.
3. Optional: serve it from a local web server instead (needs Node.js installed):
   ```
   npx serve .
   ```
   Then open the address it prints, usually http://localhost:3000.

**Using the app:**

- Pick a school on the home page, choose a floor, tap a room, then press **Report a problem here**.
- Admin office: press **Admin login** in the header and sign in. You can then reply officially and change ticket status.
- **Admin inbox → Reset demo data** (tap twice) puts the sample reports back for everyone.

**Database:** the app is already connected to our Firebase project, so no setup is needed. If you want to use your own Firebase project instead, create one at console.firebase.google.com, add a Firestore database and a web app, and replace the `FB` config object in the script in `index.html` with your own. Then turn on Email/Password under Authentication, add an admin user, put that user's UID in `firestore.rules`, and publish those rules in the Firestore console. When the app can't reach the database, the header shows **This device** and reports are saved in your browser only.

## Deployment

The app is a static site, so it can be deployed for free:

- **GitHub Pages:** push the repo, then go to Settings → Pages → Deploy from branch → `main` / root.
- **Netlify or Vercel:** import the GitHub repo; there is no build command, and the publish directory is `/`.

CampusFix is deployed on GitHub Pages from the `main` branch. Every push to `main` updates the site within about a minute. The database is a free (Spark plan) Google Firebase project using Cloud Firestore in the asia-south1 (Mumbai) region.

Live link: https://ibrahim-ak19.github.io/campusfix/

## References

- NUST schools and institutes: https://nust.edu.pk
- MDN Web Docs (SVG, Canvas, localStorage): https://developer.mozilla.org
- Google Fonts (Sora, DM Sans): https://fonts.google.com
- GitHub Pages documentation: https://docs.github.com/pages

> Floor plans are illustrative and not official NUST building plans.
