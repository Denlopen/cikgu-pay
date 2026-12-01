# Cikgu Pay 🧾

**Get paid for teaching, without the paperwork.**

Cikgu Pay is a small Windows app for private tutors. It makes monthly invoices and lesson summaries as PDFs, and keeps track of who has paid. (*Cikgu* is Malay for "teacher".)

## Features
- **This month** screen: one line per student showing what's due, late ones first, with a small calendar of that month's lessons and one status dot (to do, draft, waiting for payment, paid). This month's students are always listed on the left.
- **Waiting for payment** and **Paid this month** lists with totals and a one-click **Mark paid**.
- The invoice editor shows the month as a **timetable**: every lesson is a coloured subject block on its day. Click an empty day to add a lesson on that date. Each lesson is one quiet line (date, subject, topic); the rarely used actions sit behind a ⋯ button.
- Three billing styles per student:
  - end-of-month invoice with a lesson summary
  - start-of-month invoice for booked slots (filled in from a weekly schedule; slots can be rescheduled)
  - start-of-month invoice, plus a separate lesson summary at the end of the month
- A live A4 preview that matches the PDF exactly. Automatic week numbers, totals, invoice numbers and "last payment received" lines.
- Checks before saving (RM 0 price, empty account number, lessons without a date or topic), Undo for deletions, and a ready-to-paste WhatsApp message.
- A short guided tour the first time the app opens, and another the first time an invoice is opened. You can replay them in Settings › Help.
- Emoji picker (smiley button) in the closing message, note, greeting and WhatsApp message fields. Search it, or browse 6 categories and your recently used emoji. Works offline.
- Choose where everything is kept (e.g. a Google Drive or OneDrive folder for automatic online backup). The app moves the files for you, checks each one, and tells you if the folder can't be found, for example when a USB drive is unplugged.
- Brothers and sisters whose parents pay together can share one invoice (Settings › Siblings paid together): a section for each child with their own price, then "Sum to pay" with the combined total. The PDF name joins the children's names, e.g. `Name1_Name2_062026 - Invoice 06`.
- Everything saves automatically, with a daily backup of the last 30 days. Colour themes include Classic and Catppuccin Latte / Frappé / Macchiato / Mocha.

The app starts empty: a short setup asks for your details, bank account and students. No student data is included.



https://github.com/user-attachments/assets/bbf378df-51de-417e-afb3-e1dac4ad828a



## Downloads
Get the Windows installer from the [Releases](../../releases) page:
- `Cikgu-Pay-Setup-x.y.z.exe`: small (about 1 MB), uses Windows' built-in WebView2. Recommended.
- `Cikgu-Pay-Smooth-Setup-x.y.z.exe`: the same app with animations.

Upgrading from the older "Tuition Invoice Maker": just run the Cikgu Pay installer. It removes the old app and keeps all your invoices.

The installers aren't code-signed. The first time you run one, Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**.

Your data is stored in `Documents\Tuition Invoices\` by default (the folder name stays the same, so data from older versions carries over). You can move it anywhere, for example into Google Drive or OneDrive so it's backed up online, with **Settings › Where your invoices are saved › Change folder…**. The folder contains:
- `invoice-data.json`: your data
- `backups\`: the daily backups
- `YYYY-MM\*.pdf`: the PDFs, one folder per month

There's also a no-install version: open `cikgu-pay.html` in Chrome or Edge. It stores data in the browser, so use **Settings › Save a backup** now and then.

## Project layout
| Folder | What |
|---|---|
| `app/` | Electron app. `app/renderer/index.html` is the whole UI, shared by every build. See [app/README.md](app/README.md) |
| `tauri/` | Tauri 2 (Rust) app using the same UI. See [tauri/README.md](tauri/README.md) |
| `cikgu-pay.html`, `cikgu-pay-smooth.html` | Standalone single-file builds (`node app/scripts/build-html.mjs`) |

## Build and test
```bash
cd app   && npm install && npm start            # Electron, run locally
cd app   && npm run selftest                    # drives the UI, exports PDFs, checks totals
cd tauri && npm install && npm start            # Tauri, run locally (needs Rust)
cd tauri && npm run build:win                   # Windows installer, cross-built on Linux
```

## Licence
MIT. See [LICENSE](LICENSE).
