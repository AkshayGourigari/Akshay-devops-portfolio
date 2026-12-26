# Akshay Kumar Gourigari — DevOps & AWS Cloud Portfolio

## Files
- `index.html` — portfolio website
- `resume.pdf` — separate resume file
- `profile-photo.webp` — profile photo
- `.nojekyll` — GitHub Pages support

Keep all files together in the repository root. To update your resume, replace `resume.pdf` with the new PDF using the same filename. The viewer detects the page count automatically and hides Previous/Next for a one-page PDF.

## Local preview
Open a terminal in this folder and run `python -m http.server 8000`, then visit `http://localhost:8000`. PDF.js loads from a CDN, so an internet connection is required for the inline page preview.

## GitHub Pages
Push these files to the root of your repository, then select Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
