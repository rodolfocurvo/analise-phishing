[Português](README.md) · **English** · [🇪🇸 Español](README.es.md)

# Phishing Analysis Lab

A cybersecurity portfolio project: structured analysis of suspicious emails, identifying phishing indicators and documenting the investigation the way a SOC L1 analyst would.

## Goal
To develop and demonstrate suspicious-email triage skills: sender, domain, links, attachments, headers, and social-engineering techniques.

## Analysis methodology
1. **Sender:** does the domain match the company it claims to be? Are letters swapped (e.g., `banc0-seguro.com`)?
2. **Authentication:** did SPF, DKIM, and DMARC pass or fail in the headers?
3. **Links:** is the real address (on hover) the same as the displayed text? Does it use a shortener or a newly created domain?
4. **Content:** urgency, threats, requests for passwords/codes, spelling mistakes?
5. **Attachments:** dangerous extensions (.exe, .scr, .zip containing an executable, Office macros)?
6. **Verdict and action:** legitimate, suspicious, or confirmed phishing — and what to do (block the sender, report it, alert users).

## Cases analyzed
| Case | Type | Verdict | Main indicators |
|------|------|---------|-----------------|
| [01](en/case-01-fake-bank.md) | "Bank" email asking for a registration update | Phishing | Look-alike domain, urgency, mismatched link |
| [02](en/case-02-held-package.md) | Package delivery notice | Phishing | URL shortener, request to pay a fee |
| [03](en/case-03-legitimate-email.md) | Legitimate newsletter | Legitimate | SPF/DKIM/DMARC passed, official domain |

> The cases use synthetic/anonymized examples, with no real personal data.

## Supporting tools
VirusTotal · urlscan.io · MXToolbox (SPF/DKIM/DMARC) · WHOIS

## Author
Rodolfo Curvo — transitioning into Cybersecurity / SOC L1 · Cybersecurity undergraduate (Unicesumar, in progress)
