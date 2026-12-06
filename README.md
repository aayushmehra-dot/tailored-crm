# Tailored CRM

A single-file CRM that asks what a business does, then reshapes itself around the answer: stage names, follow-up rules, price list, extra fields, delivery checklist and message templates.

Open `index.html` in a browser. There is no build step and no server.

## What it does

- **Asks first.** A short setup picks the business type (catering, photography, interiors, coaching, home services, or anything else) and an optional one-line description. With Claude available it tailors the whole workflow to the description; without it, the closest template is used.
- **Workflow editor.** Every word, stage, follow-up rule, checklist step, price, extra field and message template can be edited afterwards under Workflow.
- **Paste-to-create.** Paste a WhatsApp or email enquiry and the new-enquiry form fills itself. Duplicate clients are caught by phone number.
- **Data health.** Flags deals with no follow-up, gone quiet, wrong stage, missing phone or missing quote, with one-click fixes.
- **Messages.** Templates filled with the client's details, opened as a WhatsApp click-to-send link (`wa.me`), with a "log as sent" action.
- **Handoff.** Booking creates the delivery checklist automatically; a work order can be copied for the team and an invoice generated with a running number.
- **Team.** Owners per deal and an owner filter, with no per-seat limit in the app.
- Pipeline board, follow-ups, calendar with clash detection, clients, payments, cancellation refund policy.

## Limits

This is a front-end prototype. It does not read email or call logs, does not use the WhatsApp Business API (messages are sent by you from WhatsApp), and has no login, billing or multi-user permissions. Data lives in the browser (`localStorage`) unless the page runs somewhere that provides a database.

## Host it free on GitHub Pages

1. Create a repository and upload `index.html` and `.nojekyll`.
2. Settings, Pages, deploy from the `main` branch root.
3. The site appears at `https://<your-username>.github.io/<repo>/`.

Keep real client data out of public copies. The sample data is fictional.
