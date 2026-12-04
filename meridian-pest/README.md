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

## Security headers
`_headers` sets HSTS, CSP, clickjacking and MIME-sniffing protection on Netlify.
The CSP allows the page's one inline script by hash. After editing that script, regenerate:

    python3 -c "import re,hashlib,base64;s=open('index.html').read();print(*(\"'sha256-\"+base64.b64encode(hashlib.sha256(b.encode()).digest()).decode()+\"'\" for b in re.findall(r'<script>(.*?)</script>',s,re.S)))"

and paste the output into `script-src` in `_headers`.
