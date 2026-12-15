# The Kelly Kane Challenge / Le Défi Kelly Kane

**Private interactive prototype — not a production service.** No payments, shipments, actual contest entries, public certificates or private file transfers are enabled. Use fictional records only. The design is an original abstract digital visual, not a replica or fabrication model. Do not upload or distribute technical files through this site.

## Run locally
1. Extract the ZIP to a folder.
2. Open `index.html` in a modern browser. If local-file restrictions prevent operation, open a terminal in the extracted directory and run `python -m http.server 8000 --bind 127.0.0.1` (Python 3 required). Visit `http://127.0.0.1:8000`.
3. Click FR/EN to switch language. Select a gallery colour and press play to preview the supplied audio and visualizer. Audio requires permission before any public distribution.
4. In Challenge, enter fictional text and submit. In Demo admin, approve and mark the entry shared; in Verify, search the resulting code, open the bilingual certificate and use Print / Save PDF. The QR contains the identifier, not an authenticated public verification link. Log a broad-region rediscovery. The sample code is KK-DEMO-001.
5. The calculator uses user-entered current and historical reference values, not a market feed. The formulas are base × (1 + growth)^years and nominal ÷ (1 + inflation)^years. Currency selection changes the denomination, not the exchange rate.
6. Contribution preview does not send money. The ledger lists zero actual transactions. Export demo JSON/CSV or reset local records.

## Contents
- index.html: responsive page and section markup
- style.css: cyberpunk pink/purple styling, responsive layout and print rules
- app.js: bilingual copy, local demo interactions and calculations
- qr.js: local QR code dependency; see THIRD-PARTY.txt
- assets/401k.mp3: supplied audio, private preview only
- deploy/nginx.conf: static serving configuration for private staging; does not include TLS or authentication
- LEGAL-REVIEW.md: pre-launch checklist and official references

## Staging and production
This static prototype does not have an actual database, secure admin login/MFA, transactional email, payment provider, live prices, authenticated public certificate registry, user uploads, or production audit logs. Browser localStorage is not secure or suitable for personal information. No real-world shipping, CAD/fabrication or physical product ordering is offered. The administrator screen is deliberately open for fictional local data.

For private staging, use a host's access-controlled static site service; publish only the web files and assets after rights and consent review, not this README or any personal/technical source files. The provided Nginx example binds to loopback and is for private development only. Do not expose a public endpoint without a separate security and legal review. Remove the audio unless public use rights have been confirmed. A real service would need independent backend design, server authorization, privacy controls, data retention, testing, verified financial arrangements and approved content. No hosting account or domain has been configured.

## Verification
JavaScript syntax and local QR generation checked. Automated visual/browser testing was blocked by the environment's browser policy; interactive behavior and mobile layouts still require manual testing. No production security or legal certification is claimed.
