# Case 02 — Held Package Notice (Fake Correios)

## Summary
An email impersonating Correios (the Brazilian postal service), claiming a package is held at customs and charging an import fee through a shortened link.

## Indicators found
- **Sender:** `aviso@correios-entregas-rastreio.com` — a hyphenated domain, not the official one (`correios.com.br`)
- **Content:** artificial urgency ("action required within 24h", "it will be returned"), a sense of desperation designed to force a click without thinking
- **Link:** a URL shortener (`bit.ly/...`) right in the email body, hiding the real payment destination
- **Generic greeting:** "Dear customer," with no name — a mass send
- **Unexpected charge:** an import fee charged by email, outside the official tracking channel

## Verdict
**Confirmed phishing** — financial fraud (fake fee payment / card data harvesting).

## Recommended action
Do not click or pay; check packages only through the official Correios website/app, typing the address manually; report it as phishing and block the sender domain.
