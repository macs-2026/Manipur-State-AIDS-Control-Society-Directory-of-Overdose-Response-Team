# MACS Overdose Response Team Directory (GitHub Pages)

This repository contains a static, searchable directory created from the supplied Excel workbook.

## Files
- `index.html` — website interface, search, district filter and TI NGO filter.
- `contacts.js` — directory records extracted from the Excel workbook.

## Features
- Search across district, area/location, contact person, designation, TI NGO and phone numbers.
- District filter.
- TI NGO filter that updates to show only NGOs associated with the selected district.
- Two phone numbers per contact, each displayed as a clickable `tel:` link when available.
- Responsive layout for desktop and mobile.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `od-crt-contact-directory`).
2. Upload `index.html` and `contacts.js` directly into the repository's top-level/root folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. After deployment, open the URL shown in the Pages settings. It will usually look like:
   `https://YOUR-USERNAME.github.io/od-crt-contact-directory/`

## Updating the directory
Update the records in `contacts.js` (or regenerate it from the latest Excel sheet), then commit the changes to GitHub. Keep `index.html` and `contacts.js` in the same folder.

## Important privacy note
A public GitHub Pages website is accessible to anyone on the internet. Publish personal names and phone numbers only if you have the necessary authorisation and consent. If the directory should be restricted, do not publish it as a public GitHub Pages site.
