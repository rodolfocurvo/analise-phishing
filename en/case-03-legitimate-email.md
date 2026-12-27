# Case 03 — Legitimate Statement Email (Digital Bank)

## Summary
A statement-closing notice directing the customer to the official app, with no payment links.

## Signs of legitimacy
- **Sender:** the bank's official domain, with no hyphens or swapped letters
- **Personalization:** addresses the customer correctly by name and states the due date
- **No action link:** tells the customer to handle everything inside the official app
- **Anti-fraud warning:** states it never asks for passwords, codes, or payment by email
- **Official channel:** instructs the customer to call the number on the back of the card if in doubt
- **No artificial urgency:** no threats or deadlines measured in hours

## Verdict
**Legitimate** — no phishing indicators. In a corporate environment, also confirm SPF/DKIM/DMARC in the headers before releasing it.

## Lesson
A SOC analyst doesn't block everything: recognizing the legitimate avoids false positives and keeps operations running.
