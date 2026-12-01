# ShipGreen QA website

The website for **ShipGreen QA**, the QA practice of Fadhl Al-Muhsin: test automation, API testing and
accessibility audits for web, mobile and desktop apps.

Live at **https://falmuhsin0615.github.io**

## How it's built

A single static page (`index.html`) with no build step, hosted on GitHub Pages.

| Part | Detail |
| --- | --- |
| Pricing | USD and PHP; visitors in the Philippines see PHP first, and the choice is remembered |
| Responsive | Tested from 320 px phones to 1440 px laptops, portrait and landscape |
| Accessibility | No axe-core violations (WCAG 2.2 A/AA plus best practice) in light or dark mode; fully keyboard-operable |
| Security | Content-Security-Policy with a hashed inline script, strict referrer policy, no third-party scripts |
| Samples | `samples/`: accessibility audit (PDF and Excel), API defect report (PDF), recorded test run |

## Updating

- Edit `index.html`. If the inline `<script>` changes, update its `sha256-` hash in the Content-Security-Policy
  `<meta>` tag, or the browser will block the script.
- Regenerate samples from the portfolio projects:
  [accessibility-audit](https://github.com/falmuhsin0615/accessibility-audit),
  [booking-api-tests](https://github.com/falmuhsin0615/booking-api-tests),
  [demo-shop-qa](https://github.com/falmuhsin0615/demo-shop-qa).
