# Zeyad Eshra · Personal Portfolio

A static, single-page site with no build step. It works on Vercel or GitHub Pages as-is.

## Structure
```
index.html                     ← the whole site
favicon.png, apple-touch-icon.png  ← from the ZE brand mark
assets/Zeyad-Eshra-Resume.pdf  ← the Resume buttons open this file
assets/logos/                  ← ze-mark.webp (silver, dark mode), ze-mark-light.webp (graphite, light mode), ze-icon.png, project logos (.webp), ze-lockup.jpg (social preview)
assets/fonts/                  ← Montserrat (300–800), used for the bold ZEYAD ESHRA name, headings and numbers
```

## Updating content
Open `index.html` and edit the `SITE` block marked **SITE CONTENT**: headline numbers, clients and markets, each product's numbers (`stats`), case studies (`cs`), services, lifecycle, operating model, experience and education.

## Design system
Black `#000000` · Silver `#C0C0C0` · Graphite `#2E2E2E`, set in Calibri (Carlito loads as the web fallback). The name, section headings and numbers use Montserrat (ExtraBold for the name, Light for the tagline) to match the lockup. Dark is the default; the sun/moon switch in the header toggles a graphite-on-white light mode, with its own logo variant. Colors and fonts are the CSS variables at the top of `index.html`.

## Updating the resume
Replace `assets/Zeyad-Eshra-Resume.pdf` with a new file that has the same name.

## Deploying (GitHub → Vercel)
1. Push this folder to a GitHub repo.
2. In Vercel, go to Add New → Project, import the repo, set Framework to "Other", leave the build command empty, then click Deploy.
3. Every push to `main` redeploys the site automatically.

## Credits
Country flags in assets/flags are from the MIT-licensed flag-icons project (https://github.com/lipis/flag-icons).
