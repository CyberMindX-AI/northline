# Northline

**Make the work work better.**

Northline is the working brand direction for a global business systems, automation and technology partner. The website positions the business around practical operational improvement rather than a single AI advertising product.

## Website experience
- Editorial, responsive design with a restrained visual system
- Animated light/dark theme transition with saved preference
- Mobile navigation and scroll-triggered section reveals
- Interactive capability selector and business workflow scenarios
- Engagement models: discovery and assessment, project delivery, ongoing partnership
- FAQ and project enquiry modal
- "Northline in 70 seconds" video section below the hero: a 16:9 video (`assets/northline-demo.mp4`, 1280×720, about 3 MB, with a poster image) that autoplays muted and loops, pauses when scrolled out of view, has a "Tap for sound" toggle, and respects reduced-motion settings. The workflows shown are illustrative.
- IP-based regional currency preference with manual override and dynamically populated currency choices from the open FX feed
- Three transparent starting-price packages ($200, $500 and $1,200+) with automatic regional conversion and quote details included in project enquiry

## Currency behaviour
The site uses ipwho.is for an initial IP geolocation lookup. A VPN exit IP is generally the address visible to the geolocation provider, but IP-based detection is not guaranteed. Users can override the detected currency manually; that preference is stored in browser storage and is not overwritten by later automatic detection. USD is the fallback when geolocation fails or returns an unsupported currency.

The selector sets the preferred quote currency and shows an indicative USD-to-selected-currency reference rate from the open-source fawazahmed0/exchange-api project. It requires no API key, covers 200+ currencies and publishes daily rates. The page uses jsDelivr as the primary CDN and the project's Cloudflare Pages endpoint as a fallback, then caches the returned snapshot in browser storage for 24 hours. Reference rates are informational only; payment providers, banks and card issuers may apply different rates, spreads or fees. The pricing section publishes three indicative starting points: Automation Starter ($200), Operations Build ($500) and Custom Systems ($1,200+). Each is converted into the selected currency using the daily reference feed. These are starting estimates, not binding offers; scope, complexity, integrations, delivery requirements and support determine the final proposal. The selected package, indicative converted price, preferred currency and rate date are included in the prepared enquiry email.

## Important launch checks
- **Northline is a proposed working name, not a cleared legal/trademark name.** Complete company-name, trademark and domain checks in the target markets before adopting it permanently.
- The contact form prepares an email to chideraemmanuelokpala@gmail.com, and the WhatsApp chat button opens a chat with +234 704 287 9150. Move both to a verified Northline business inbox and number before a wider launch.
- Review the final service list, commercial terms, delivery claims and supported markets with the team before publishing.
- No customer logos, testimonials, case-study metrics or client outcome claims are fabricated on this site. Workflow examples are explicitly illustrative.

## Current product status
This repository contains the marketing website. It does not yet implement customer accounts, a backend, production AI agents, live client integrations, or automated execution of client workflows. Those capabilities require separate implementation, authorized client access, secure credentials, testing and operational controls.

## Deploy
The website is a static page. Deploy the repository root to Vercel; index.html is the entry point and no build command is required.
