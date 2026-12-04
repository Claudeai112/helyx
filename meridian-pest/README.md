# Meridian Pest Management — website

Static one-page site. No build step: `index.html`, `images/`, `robots.txt`, `sitemap.xml`.

## Preview
    python3 -m http.server 8000   # then open http://localhost:8000

## Deploy
Drag this folder into Netlify (or connect the repo with this folder as the base directory).
The booking form uses **Netlify Forms** (`name="estimate"`): submissions appear under
Site → Forms, and Netlify can email each one to info@meridianpestteam.com
(Site configuration → Notifications → Form submission notifications).

## Before going live
- Confirm the county list (form dropdown, Service area section, JSON-LD `areaServed`).
- Add the FDACS pest control license number to the footer if desired.
