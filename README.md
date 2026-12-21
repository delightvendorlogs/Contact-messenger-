# Contact Messenger

A mobile-first personal WhatsApp contact campaign organiser.

## Current implementation scope
- Import contacts from a CSV export (name, phone).
- Search, select, and exclude contacts; excluded numbers are stored locally.
- Configure batch size and prepare a message draft.
- Track queued/completed/skipped contacts and resume locally.
- Open a WhatsApp chat for each selected recipient for the user to review and send.
- No silent/automatic bulk sending: a normal web app cannot send messages through WhatsApp Business without user interaction. Unofficial UI automation is fragile and can trigger account restrictions.

## Data and privacy
The first client build keeps the contact list, exclusions, draft and progress in the browser's local storage. Do not upload address books to a server by default. A later optional account sync can use the dedicated Contact Messenger Supabase project after its schema and authentication are reviewed.

## Project separation
This repository is paired only with the Supabase project named Contact messenger (ref: holmekpvercawjraulco). It must not use the Callyrose storefront project's database or any other project.

## Next steps
1. Finish and test the mobile contact/batch workflow.
2. Inspect and configure the dedicated Supabase project's schema and auth.
3. Add optional encrypted/account-based sync if required.
4. Deploy as a PWA and test on Android.
