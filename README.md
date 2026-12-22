# CampusFix: campus maintenance reporting for NUST

CampusFix is a web app where students and staff report broken things on the NUST H-12 campus by tapping the exact room on a floor plan, adding photos and a comment. Reports go to an admin office inbox, duplicate reports are merged into one ticket, and an analytics page shows where problems keep coming back.

**Live app:** https://ibrahim-ak19.github.io/campusfix/
**Repository:** https://github.com/ibrahim-ak19/campusfix

<img src="campusfix-qr.png" alt="QR code linking to the live CampusFix app" width="180">

## Project members

| Name | Registration no. | Role |
|------|------------------|------|
|Syed Ibrahim Ali Akbar 594250      |    Griup Lead              |      |
| Muhammad Yousha Khalid     |     620504             |      |
|      |                  |      |

## Introduction and motivation

Leaking taps, dead lights and broken chairs often stay broken for weeks. Reporting them means finding the right office, writing an email and explaining where the problem is. Many people notice the same fault and nobody reports it, or ten people report it separately. CampusFix makes the location automatic (you tap it on the plan), lets people attach photos, groups duplicate reports, and gives the administration data to plan repairs.

## Features

- **Illustrated campus:** a skyline with one hand-drawn building per school (SEECS, SMME, SCME, NBS, S3H, SADA, SNS, NICE), plus school cards with live issue counts.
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
- **Student / admin switch:** a button in the header switches between the student view and the admin office view, for demos.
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
- **Offline fallback:** if the database can't be reached, the app keeps working and saves to the browser's localStorage. The header then shows **This device**.
- **Security rules** in Firestore only accept properly shaped tickets: required fields, a valid status, and size limits on reports and comments.
- Floor plans are data: each school has a template (`spine`, `courtyard`, `L`, or a custom `seecs` layout drawn from a student's description) and a list of labs. Plans are generated from this data, so adding a building or swapping in a real layout means editing data, not drawing code.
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

## Running it locally

No installation is needed. Open `index.html` in any modern browser, or serve the folder:

```powershell
npx serve .
```

The app comes with sample reports so it can be explored. When it can reach Firebase, reports are shared live with everyone; otherwise they are saved in your browser.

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
