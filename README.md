# Oslo Tech Pty Ltd — Official Corporate Website

Official corporate website and compliance portal for **Oslo Tech Pty Ltd** (`ACN 641 506 087` | `ABN 18 641 506 087`), served via Cloudflare Pages at [https://oslo-tech.com](https://oslo-tech.com).

## Architecture & Verification

- Pure static HTML5 and CSS3 with self-hosted WOFF2 typography, strict CSP headers (`_headers`), zero build steps, and zero third-party tracking scripts.
- Run `./verify` locally to execute static leak checks, link/anchor/metadata validation, and ephemeral HTTP end-to-end probes across all five routes (`/`, `/trust/`, `/privacy/`, `/data-deletion/`, `/terms/`).

## Public Disclosure Guardrail

This repository is public. Only publish officially registered corporate identifiers:

- Legal Entity: `Oslo Tech Pty Ltd` (`OSLO TECH PTY LTD`)
- ACN / ABN: `ACN 641 506 087` | `ABN 18 641 506 087`
- Registered Office: `Unit 1, 174 Hampden Road, Nedlands, WA 6009, Australia`
- Postal Address: `PO Box 3452, Broadway Nedlands, WA 6009, Australia`
- Official Contacts: `jason@oslo-tech.com` (Business & Infrastructure), `admin@oslo-tech.com` (Governance & Privacy)

Never commit residential addresses, local machine paths, private IPs, tax/identity numbers, credentials, or internal client records.
