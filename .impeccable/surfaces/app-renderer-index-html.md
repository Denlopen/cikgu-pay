---
version: 1
slug: "app-renderer-index-html"
primary_target: "app/renderer/index.html"
related_targets: []
---

Scope: the whole app UI (This month, invoice editor, Invoices list, Settings, setup wizard) in app/renderer/index.html. Mode: Operate.
Audience and job: one non-technical tutor on a Full HD Windows laptop (window about 1280–1536 px wide), billing 5–10 students a month; type lessons, save the PDF, send, mark paid. Main pain: too many buttons and boxes when typing lessons.
Constraints: the PDF layout, data format and all features stay; the Smooth edition's motion layer must keep working; made-up data only in mocks.

## Direction contract
THESIS: A tutor's month reads like a school timetable: every lesson is a pale subject block on a ruled day grid, so status and content show at a glance; it refuses the card-stack dashboard with a badge and a blue button on every row.
OWN-WORLD: Cool white ground (#f6f8fb), navy ink (#1f2a3d), slate muted text; pastel subject blocks (blue Math, peach English, mint Science, butter BM) with bold uppercase subject codes; hairline rules instead of boxes; one blue action colour; a single status dot ramp (ring = to do, amber = sent, green = paid); red only for late. Segoe UI / system stack.
STORY: She opens the app, sees which students are due and what is unpaid, opens one, types lessons as lines that fill the timetable, saves the PDF from the one big button beside the preview, and marks paid later.
FIRST VIEWPORT: Left rail (brand, three screens, this month's students with status dots and mini subject blocks); centre: student name large, the month as a 5-week timetable strip, then the lesson list one line per lesson with borderless fields; right: total in large figures, one Save PDF button, the A4 preview.
FORM: Jadual Waktu (school timetable), candidate 3 of 7 on the grounded list, seed:9e69738f41c09ef6. Raises: hierarchy by size not boxes; one status ramp; rows change in place and stay lit; students as whole cells in Settings.
FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
