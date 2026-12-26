# Param Institute static website

This is a deployable, dependency-free static site. `index.html` is the homepage at the project root; there is no redirecting framework wrapper, server runtime, package installation, or build step.

## Preview locally

Serve this folder over HTTP (rather than opening `index.html` as a `file:` URL) so external SVG icons and browser APIs behave consistently:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

- **Vercel:** deploy this folder as a static project with no build command and `.` as the output directory. `vercel.json` sets security response headers.
- **Netlify:** publish this folder. `_headers` sets the same response headers.
- **Other static hosts:** publish the folder contents and configure the headers from `vercel.json` or `_headers` in the host dashboard.

The domain in the canonical link, Open Graph metadata, `robots.txt`, and `sitemap.xml` is currently `https://param-v3.vercel.app/`, matching the Vercel deployment URL supplied for the original site. Change all four references together before publishing on another domain or path.

## Enquiries and privacy

There is no backend or lead database in this project. The form validates and prepares a message in the current page session; the visitor must choose WhatsApp or email and send it from that service. The site does not claim that a demo has been booked. The visible phone number and `paramedusolutions@gmail.com` address were retained from the existing source. Confirm both with the institute before launch.

The package contains no analytics, cookies, local storage, API credentials, or student-achiever photo directory. The four historical testimonials are anonymized in the UI. Confirm permission for every retained institute, faculty, and campus photograph and testimonial before public deployment.

## Contents

- `index.html`, `styles.css`, `main.js`: page, presentation, and interaction source.
- `privacy.html`: standalone, indexable explanation of the enquiry form’s data flow.
- `assets/`: only files referenced by the site, including the two correctly declared local variable fonts.
- `THIRD-PARTY-LICENSES.txt`: notices for Lucide icons and the Manrope and DM Sans fonts.
- `vercel.json`, `_headers`: static-host security headers.
- `robots.txt`, `sitemap.xml`: crawl configuration for the current canonical URL.

There are no runtime or build dependencies. The optional Three.js hero renderer was removed; the optimized static illustration preserves the visual design with a substantially smaller payload and no WebGL failure path.
