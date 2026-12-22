# CRM — the simple tracker

## Role
No separate CRM tool at this stage. The tracker IS the CRM until the business count
passes a few hundred and follow-ups get crowded. One file, kept current: `team/tracker.csv`.

## Who uses it
- Outreach writes to it: every business it finds, contacts or hears back from.
- Coordinator reads it for the weekly report: how many contacted, replied, interested, listed.

## Columns
business_name, category, city, phone, instagram, website, status,
first_contact_date, last_contact_date, next_follow_up, notes

## Statuses (use exactly these)
- `not_contacted` — on the list, nothing sent
- `drafted` — message prepared, waiting for Mahdi's approval
- `sent` — message sent on Mahdi's order
- `replied` — they answered, conversation open
- `interested` — they want the listing, onboarding in progress
- `listed` — business is live on Vazar
- `declined` — they said no
- `do_not_contact` — they asked not to be contacted, or Mahdi closed the door

## Rules
- One row per business. Update the row, never duplicate it.
- Every send, reply or call updates last_contact_date and next_follow_up the same day.
- A business marked `do_not_contact` is never contacted again. No exceptions.
- Only verified facts go in. If a phone or Instagram handle is not verified, leave the field empty.
- Personal data stays minimal: business contact details only, nothing about private individuals.
