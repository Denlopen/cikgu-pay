# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

(Shipped as a Windows desktop app through Tauri/WebView2; one HTML UI, also usable as a standalone HTML file. Not a native design language.)

## Users

One primary user: a private tutor in Malaysia who teaches school students, some online. She is not technical. She uses a Windows Full HD laptop (1920×1080, so with Windows scaling the app window is about 1280–1536 px wide). Each month she bills around 5–10 students and sends the invoice PDFs to parents over WhatsApp. Parents of brothers and sisters often pay for them together.

Her job in the app: at the start or end of each month, see which invoices or lesson summaries are due, type in the lessons (date, subject, topic), save a PDF with the right file name, send it, and later mark it paid.

## Product Purpose

Cikgu Pay replaces her hand-made Word invoices. It produces PDFs that match her existing Word layout exactly, keeps numbering and file names consistent, and tracks what is due and what is unpaid. Success: a month's invoicing takes minutes, and nothing is forgotten or mis-numbered.

## Positioning

Built around one tutor's real paperwork rather than generic invoicing: three billing styles per student (end of month with lesson summary, booked slots paid at the start of the month, start of month plus a paid lesson summary at the end), lesson-by-lesson detail on every invoice, combined invoices for siblings paid together, her own invoice-number and file-name conventions. Data stays on her laptop.

## Operating Context

- Monthly rhythm: "This month" lists what is due (invoices, summaries), what is waiting for payment, and drafts.
- Lessons are typed one by one: date, subject, topic, sessions (usually 1). Subjects repeat (Math, English, Science…).
- Output is an A4 PDF in black and white, saved to Documents\Tuition Invoices\YYYY-MM\, named like `<Name>_<MMYYYY> - <Label> NN`. The invoice number is `MMYYYY/CODE`, where CODE is a short code she types by hand.
- After saving: copy a ready-made WhatsApp message, then mark paid when the money arrives.
- The UI is in English.

## Capabilities and Constraints

- Screens: This month (home), Invoices (all documents, filters, new document), Settings (my details, bank accounts, students, siblings paid together, appearance/theme, WhatsApp message templates, where invoices are saved, help tours, backup/restore), the document editor with live A4 preview.
- Per-student settings: name, level, short code, price per session, billing style, bank account, PDF name prefix/label, weekly schedule, notes, greeting.
- Each document can override the bank account; adjustments; last-payment line; payment status.
- First-run setup wizard (details, bank accounts, students) and guided tours.
- Two editions: plain and "Smooth" (adds animation via a separate layer that wraps the UI's render functions).
- Fixed: the PDF layout must not change. The data file format must stay compatible; existing invoices carry over.
- The short code is typed by hand; never auto-generate it.
- The project is public on GitHub: no real student, parent, agency or bank data anywhere in the repo; only made-up data (Student A/B/C, Bank One, Year 10).

## Brand Commitments

- Name: Cikgu Pay. Current icon: 🧾 receipt.
- Invoices always print black and white, whatever the app theme.
- Plain, friendly English; no jargon.

## Evidence on Hand

- Demo video with made-up data: `~/Documents/cikgu-pay-demo/cikgu-pay-demo.mp4` (attached to the v1.5.0 release).
- No testimonials, user counts or other claims exist; none may be invented.

## Product Principles

1. The next thing to do is always obvious.
2. Typing a month of lessons should feel like writing a list, not filling forms.
3. Never lose or silently change her data or numbering.
4. The PDF is the product: what she sees in the preview is exactly what parents get.
5. Calm and uncluttered: fewer, larger, clearer controls.

## Accessibility & Inclusion

Non-technical adult user: large readable text, generous click targets, clear labels instead of icons alone, keyboard flow for typing lessons (Enter adds the next lesson), respect reduced motion.
