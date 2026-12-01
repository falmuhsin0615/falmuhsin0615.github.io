# Portfolio website

A single-page site (`index.html`) with no build step and no external dependencies. Host it free on GitHub Pages.

## 1. Fill in your details

Every placeholder is highlighted in yellow on the page (class `todo`). Replace the text, then delete the
`todo` class from that element.

Name, experience, About text, email and LinkedIn are filled in from the CV. Still to do:

| Placeholder | Where |
| --- | --- |
| Photo | Save a square photo as `assets/photo.jpg`; it replaces the "FA" initials automatically |
| `[username]` | 4 GitHub links (3 case studies, contact) |
| `[your-link]` | Calendly booking link (free plan is enough) |
| `[your-profile]` | Upwork link, or delete it |

Also check the prices, delivery times and terms (payment split, 14-day support, revisions) match what you
want to offer.

## 2. Publish on GitHub Pages

1. Create a public repo named `<username>.github.io` on your personal GitHub account.
2. Upload everything in this folder (`index.html`, `assets/`, `samples/`, `.nojekyll`).
3. Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
4. The site goes live at `https://<username>.github.io` within a few minutes.

## 3. Keep it fresh

- Regenerate samples after improving a project:
  - Audit: `python audit.py --preset w3c-demo && python report.py && python export_pdf.py && python export_xlsx.py`
  - API defects: `python export_bug_report.py` in `booking-api-tests`
- Replace a portfolio project with an anonymised client case study (with permission) once you have one.
- Add testimonials under the case studies as they come in.

## Checks run on this page

Audited with the project's own accessibility tool: no axe-core violations (WCAG 2.2 A/AA plus best practice)
in light or dark mode, all 35 interactive elements reachable by keyboard with visible focus, and no sideways
scrolling at 375 px.
