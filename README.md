# Foxhayes Garage — site notes

Static one-pager, Vercel-ready (push to GitHub → import, no config).

## Setup
1. **Forms**: create two free Formspree forms — replace `YOUR_FORM_ID` (MOT bookings) and `YOUR_REMINDER_FORM_ID` (MOT reminders) in `index.html`.
2. **Real details**: search-replace `01392 000 000` / `+441392000000`, postcode `EX4 2AT`, exact street number, and hours (also in the JSON-LD).
3. **Reviews**: swap the three placeholder reviews for real Google review text, or embed a widget (Elfsight / SociableKit free tiers).
4. **Prices**: placeholders (`from £45` etc.) — set real ones.

## MOT reminder engine
Reminder sign-ups land in the Formspree inbox/email. Workflow: keep a simple spreadsheet of reg + due month, send a text/email at the start of each month for the following month. (Later upgrade: pipe Formspree → Google Sheets via Zapier and use a free SMS credit service.)

## SEO
AutoRepair JSON-LD with hours + geo; targets "MOT Exeter", "garage Exwick", "car service St Thomas Exeter"; sticky click-to-call on every viewport.
