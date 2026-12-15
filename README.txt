# Dr. Tanisha Jha — Dentist Portfolio

This is a static HTML/CSS/JavaScript website. It can be hosted directly with GitHub Pages.

## Repository structure

Keep all HTML, CSS and JS files in the repository root. Keep all photographs inside `images/`.

- `index.html` — Home
- `experience.html` — Clinical experience and certificates
- `community.html` — Volunteer work and camp details
- `style.css` — Main design
- `responsive.css` — Responsive layout
- `script.js` — Navigation and footer year
- `images/` — Doctor, clinical and volunteer photographs

## Image filenames used by the code

| Image | Filename | Pages |
|---|---|---|
| Doctor portrait | `images/doctor-portrait.jpeg` | Home |
| Clinical photo 1 | `images/c1.jpeg` | Home and Experience |
| Clinical photo 2 | `images/c2.jpeg` | Experience |
| Clinical photo 3 | `images/c3.jpeg` | Experience |
| Clinical photo 4 | `images/c4.jpeg` | Experience |
| Volunteer photo 1 | `images/v1.jpeg` | Home and Community |
| Volunteer photo 2 | `images/v2.jpeg` | Community |
| Volunteer photo 3 | `images/v3.jpeg` | Community |
| Volunteer photo 4 | `images/v4.jpeg` | Community |

### Important: missing clinical photo 4

The ZIP supplied for this update contains `c1.jpeg`, `c2.jpeg`, and `c3.jpeg`, but it does not contain `c4.jpeg`.
The Experience page is already configured to load `images/c4.jpeg` for the fourth clinical gallery slot. Add the fourth clinical image to the `images` folder with the exact name `c4.jpeg` before publishing. Until then, the built-in placeholder will appear in that slot.

The supplied archive does include `doctor-portrait.jpeg` and `v1.jpeg` through `v4.jpeg`.

## GitHub Pages deployment

1. Upload the contents of the `dr-tanisha-jha-portfolio` folder to the root of your GitHub repository. Do not upload the outer ZIP or nest the project folder inside another folder.
2. Confirm `index.html` is at the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose `Deploy from a branch`.
5. Select branch `main` and folder `/ (root)`, then Save.

## Editing camp details

Open `community.html` and replace the editable `[EDIT: ...]` camp fields with verified information (camp name, date, venue, organiser, role and activities). Update the image captions too.

## Editing contact details

Open `index.html` and replace `YOUR-EMAIL@example.com` with the verified professional email address.

## Local preview

Open `index.html` in a browser, or run `python -m http.server 8000` from the project folder and visit `http://localhost:8000`.

## Before publishing

Verify the professional details, internship dates, education and certificates. Use genuine clinical/camp photos and obtain permission before publishing identifiable patients, particularly minors.
