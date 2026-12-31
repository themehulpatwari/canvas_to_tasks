# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

University and college students at any school that uses Canvas, who already plan their week in Google Tasks or Google Calendar (phone and web). Their job: get every Canvas assignment and due date into the to-do list they already check, without copying them in by hand or remembering to re-check Canvas when dates move.

Secondary (not a design target): anyone with a standard ICS/iCal feed, such as another LMS, a university timetable, or an exported Outlook or Apple calendar. The app accepts any ICS link, but Canvas is the headline use.

## Product Purpose

Canvas to Tasks turns a Canvas calendar feed into a Google Tasks list and keeps that list current. A student signs in with Google, pastes their Canvas Calendar Feed link once, and their assignments appear with due dates in a list called `dot_tasklist`. After that, a daily sync adds new assignments and moves tasks whose due dates changed, without creating duplicates.

Success: a student sets it up once, in a minute or two, and stops thinking about it. Assignments simply show up where they already look.

## Positioning

- **Set it once, then it maintains itself.** This isn't a one-off import. A daily sync updates existing tasks in place, matched by Canvas's stable event UIDs, so moved due dates follow through and nothing gets duplicated.
- **Lands in Google Tasks**, so assignments also show up in Google Calendar and on the student's phone with no new app to learn.
- **Free and open source (AGPL-3.0)** from an independent developer, with the source public on GitHub.
- **Privacy-first:** it stores only what the sync needs and lets the user disconnect and delete everything at any time.

## Operating Context

- **Setup flow:** Sign in with Google → in Canvas go to Calendar → Calendar Feed and copy the link → paste it into the app → Sync now → see the success page with counts (new tasks, updated tasks, list name) → open Google Tasks.
- **Return visits are rare:** a student comes back to change their link, sync manually, fix a problem, or disconnect. The daily sync runs without them.
- **Where the work is used:** Google Tasks and Google Calendar on phone and web, alongside Canvas itself.
- **Troubleshooting today:** log out and back in, then clear cookies; feedback goes by email.

## Capabilities and Constraints

- **Stack (existing):** Flask with Jinja templates (`templates/`), one stylesheet (`static/css/styles.css`), and a small theme script (`static/js/theme.js`) for light and dark mode. Live at canvastotasks.win.
- **Surfaces:** the home page (marketing when signed out, sync form when signed in), the import page, the sync-success page, the privacy policy, and the terms of service.
- **Security:** keep the security protections already in the templates and server intact. Design work must never remove, loosen, or work around them.
- **Public repo:** this file and every other design doc are public. Keep them to product and design facts: no secrets, infrastructure details, security internals, or known weaknesses.
- **Google Tasks limit:** tasks show the due date but not the time, because Google Tasks doesn't let apps set one. The UI must not promise times.
- **Due-time encoding:** Canvas sends 11:59 PM deadlines as all-day dates. Assignments with an explicit time get converted to a date.
- **Terminology:** "Canvas calendar feed link" (Canvas calls it the Calendar Feed URL), "Sync now", "dot_tasklist" (the fixed list name), "Disconnect & delete my data".
- **Undecided:** whether the product stays free for good, and whether it stays a no-build Flask app. Neither is a firm commitment yet, so ask before assuming either way.

## Brand Commitments

- **Name:** "Canvas to Tasks". Some page titles still say "Canvas to Google Tasks Converter / Sync".
- **Logo:** being redesigned. The old checkbox-in-a-rounded-square mark is retired because it read as generic.
- **Google Calendar:** say plainly that assignments show up on Google Calendar as well as in Google Tasks. It's the outcome the founder cares about most.
- **Privacy-first framing (firm):** data minimization and one-click "disconnect & delete" are central promises, not footnotes. Future design should keep them prominent and truthful to the privacy policy (`templates/privacy_policy.html`).
- **Current copy style (observed, not yet a firm commitment):** recent work (commit b5e560d) rewrote the home page in plain, literal, short sentences with no hype.
- **Craft references (owner's picks, 2026-12-31):** the second half of flighty.com, notion.com/product/calendar, and (less strongly) daylightcomputer.com. They set the bar: a light page, crisp sans type, soft grey feature panels with one idea each, product UI shown crisp and large (recreated parts of the UI or real screenshots on good phones), and generous space. Never use blurred or raw-dropped screenshots, handwriting fonts or themed costumes.
- **Third-party marks:** the Google sign-in button uses Google's official multicolor "G". Canvas and Google are referenced by name only. Don't imply endorsement by Instructure or Google.

## Evidence on Hand

- **User count (approved for public use):** 400+ students use it. Say "400+ students" exactly; don't round it up or estimate growth.
- **Founder note (approved, signed "Mehul, student and developer"):** "Adding every assignment to my calendar by hand was really annoying, so I built this to do it automatically. Now all my assignments are on my actual calendar, and checking them off when I'm done is very satisfying." Light copy edits are fine; keep the meaning and the first-person voice.
- **Real screenshots (owner's own phone, cropped and redacted):** `static/img/tasks-open.webp` (open `dot_tasklist` tasks with due-date chips), `static/img/tasks-done.webp` (checked-off assignments) and `static/img/calendar.webp` (the same assignments on Google Calendar, other events blurred). Keep any future screenshots redacted the same way: no faces, school links, class times or rooms, or other people's names.
- **No testimonials, reviews, press, or school partnerships** are on hand. Don't fabricate any.
- **Google OAuth verification status:** unconfirmed. Don't claim the app is "Google verified".
- **Contact:** feedback by email from the home page. Source is on GitHub (`themehulpatwari/canvas_to_tasks`).

## Product Principles

1. **One-time setup, zero upkeep.** Every surface should get a student from landing to synced in as few steps as possible, then get out of the way.
2. **Say exactly what happens.** Describe the real mechanism (daily check, updates in place, date without time) and never overstate it.
3. **Privacy is a feature.** Make data handling and deletion easy to find and easy to act on.
4. **Meet students where they already are.** Google Tasks, Calendar, and their phone are the product's real output. The site is just the doorway.
5. **Honest and independent.** It's free and open source and cites only real evidence: no invented social proof, no implied affiliations.
