# Freelance florist profile

A one-page site. No build step, no accounts needed.

## 1. Fill in the placeholders
Open `index.html` and search for `[` . Every piece of text in square brackets is a placeholder:
name, years, area, services, experience, contact details. Replace each one, or delete the section.

- Contact email: search for `name@example.com`.
- WhatsApp: search for `wa.me`. Use the country code and no leading zero, for example `447123456789`.
- Only keep the "What past employers say" section if you have a quote and the person has agreed to it.
  Otherwise delete the whole `<section id="references">` block, and the link to it if you add one.

## 2. Add the photos
1. Put your photos in the `images/` folder. Rename them simply, for example `bouquet-autumn.jpg`.
   Resize big phone photos to about 1600 pixels wide first so the page loads quickly.
2. In `index.html`, change each `images/work-N.svg` to your file name.
3. Write a real description in each `alt="..."`. It is what screen readers read and what Google shows.

## 3. Add the CV
Save a PDF as `assets/cv.pdf`. Until you do, the "Download CV" button gives an error. Delete the button if you don't want it.

## 4. See it on your computer
Double-click `index.html`, or run `python3 -m http.server` in this folder and open http://localhost:8000.

## 5. Publish it free (GitHub Pages)
1. Create a free GitHub account and a new public repository, for example `florist-site`.
2. Upload all the files in this folder.
3. In the repository: Settings, then Pages, then deploy from the `main` branch, root folder.
4. After a minute the site is at `https://YOUR-USERNAME.github.io/florist-site/`.

## 6. Use your own domain later
1. Buy a domain (about £10-15 a year).
2. In the repository: Settings, Pages, Custom domain, type the domain, and save.
3. At the registrar, add the DNS records that GitHub's page shows. GitHub's docs, "Managing a custom domain for your GitHub Pages site", list the current values.
4. Tick "Enforce HTTPS" once it becomes available (it can take up to a day).
The old `github.io` address then redirects to the new one.

## Before you publish
- Don't put a home address or home phone number on a public page.
- Get permission before using photos of other people or their events.
