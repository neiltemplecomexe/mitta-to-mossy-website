# Mitta to Mossy Lawn and Home Services — website

The website for **Mitta to Mossy Lawn and Home Services**, Southern Highlands, NSW: <https://mittatomossy.com.au>

A plain HTML and CSS site with no build step. Netlify publishes this repository as it is, and every push to `main` goes live automatically.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | The homepage: services, photos, service areas, About Nigel and the enquiry form |
| `thanks.html` | The page people see after sending the enquiry form |
| `404.html` | The "page not found" page |
| `css/styles.css` | All styles. Colours and sizes at the top follow the Mitta to Mossy design system |
| `js/menu.js` | Opens and closes the menu on phones |
| `images/` | Photos (WebP with JPEG fallback, two sizes each) and the social sharing image |
| `images/logo/` | Logo files used on the site |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `site.webmanifest` | Browser and phone icons |
| `netlify.toml` | Netlify settings: publish folder, www redirect, security and caching headers |
| `robots.txt`, `sitemap.xml` | For search engines |

## Common edits

- **Change wording:** edit `index.html` and push. Text sits in plain HTML, so search for the words you want to change.
- **Add or swap a photo:** add a WebP and a JPEG to `images/` at 480px and 800px wide, then update the `<picture>` block in the gallery. Always write a short `alt` description of the photo.
- **Add a service:** copy a `<li class="service-card">` in the Services list, and add a matching checkbox to the enquiry form.
- **Add a town:** add an `<li>` to the service-area list (they're in alphabetical order).

## The enquiry form

The form uses **Netlify Forms** (`data-netlify="true"`), so no extra service is needed. Spam is filtered by a hidden honeypot field plus Netlify's own spam filtering.

To have enquiries emailed to Nigel, in Netlify go to **Project configuration → Notifications → Emails and webhooks → Form submission notifications → Add notification → Email notification**, choose the `enquiry` form and enter `nigel@mittatomossy.com.au`.

## Preview locally

From this folder run `python3 -m http.server 8000`, then open <http://localhost:8000>. The form only works once the site is on Netlify.

## Brand

Colours, fonts, logo rules and photo guidance live in the Mitta to Mossy design system. Fonts load from Google Fonts: Bricolage Grotesque (headings) and Inter (body).
