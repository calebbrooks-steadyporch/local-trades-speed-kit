# Local Trades Speed Kit

Free, zero-bloat tools for fast, phone-friendly websites for plumbing, HVAC, electrical, and other home-service businesses.

Built and maintained by **Caleb Brooks** · [Steadyporch](https://steadyporch.pages.dev/) · [Wholesale for agencies](https://steadyporch.pages.dev/wholesale/)

## What's inside

| File | What it does |
| --- | --- |
| [`templates/trades-landing-template.html`](templates/trades-landing-template.html) | Mobile-first plumbing/HVAC landing page template. One HTML file, inline CSS, system fonts, no frameworks, no trackers, no external requests. Sticky tap-to-call button on phones, click-to-call links, services, service area, request form, and `Plumber` JSON-LD. |
| [`tools/localbusiness-schema-generator.html`](tools/localbusiness-schema-generator.html) | Interactive single-file generator for `LocalBusiness` JSON-LD (Plumber, HVACBusiness, Electrician, RoofingContractor, and more). Runs in the browser and outputs a ready-to-paste `<script type="application/ld+json">` block. |
| [`tools/gbp-review-qr-kit.html`](tools/gbp-review-qr-kit.html) | Single-file Google Business Profile checklist plus a printable QR card for your review link. The QR code is generated locally in the browser. |

## Why speed matters for trades sites

Most people looking for a plumber, HVAC tech, or electrician are on a phone, often in a hurry. A page that loads fast and puts a tap-to-call button under the thumb makes it easy to call. This kit keeps pages small: no web fonts, no JavaScript bundles, and no third-party widgets on the landing template.

The template is built to score very high on mobile Lighthouse performance when served over HTTPS with compression. Actual scores depend on hosting, images you add, and anything else you embed, so test your own deployed page with [PageSpeed Insights](https://pagespeed.web.dev/).

## Quick start

1. Open `templates/trades-landing-template.html` in a browser.
2. Replace the placeholder business name, phone number, towns, and `example.com` URLs.
3. Point the request form at your own form handler. With `action="#"` it will not deliver anything.
4. Generate matching structured data with `tools/localbusiness-schema-generator.html` and paste it into the `<head>`.
5. Use `tools/gbp-review-qr-kit.html` to check the Google Business Profile and print a review QR card.

## About Steadyporch

[Steadyporch](https://steadyporch.pages.dev/) builds websites for plumbing, HVAC, and electrical businesses and puts the preview online before the owner pays anything. $0 setup, month-to-month.

Marketing agencies that serve trades can see the white-label option here: [steadyporch.pages.dev/wholesale](https://steadyporch.pages.dev/wholesale/).

## License

[MIT](LICENSE). The QR code library bundled in the review kit is by Kazuhiko Arase, also MIT licensed.
