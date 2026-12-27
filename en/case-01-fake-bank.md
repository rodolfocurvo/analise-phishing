# Case 01 — "Bank" Email Asking for a Registration Update

## Summary
An email impersonating a bank, threatening to block the account, with a button to "update your registration."

## Indicators found
- **Sender:** a domain similar to the official one, with a swapped letter (typosquatting)
- **Authentication:** SPF failed; DMARC not aligned
- **Button link:** points to a different domain than the displayed text
- **Content:** urgency ("blocked within 24h"), request for sensitive data
- **Attachment:** none

## Verdict
**Confirmed phishing** — credential harvesting.

## Recommended action
Do not click; report it as phishing, block the sender/domain at the email gateway, and alert users about the campaign.
