# Jebacyril Arockiaraj — academic website

A responsive, static website with a separate page for each section, inspired by the structure and navy/blue academic style of https://sasinduwijeratne.github.io/.

## Preview

Open `index.html` in a browser. All navigation uses relative file paths, so the website works directly from disk and on GitHub Pages. No installation or build is needed.

## Pages

- `index.html`: introduction, advisor and CV links, and education with CGPAs and award tags
- `news/index.html`: news and milestones, linked to the relevant publications
- `publications/index.html`: concise bulleted citations grouped by year, including FedRAN at WACV 2027
- `experience/index.html`: professional experience with projects and responsibilities from the resume
- `teaching/index.html`: teaching responsibilities, course topics, and mentoring
- `service/index.html`: professional service, volunteering, honors, and awards

## Editing

Edit each HTML file to update its content. Shared styles are in `site.css`; `site.js` controls the accessible mobile navigation. The portrait is `assets/profile.png`. The header and footer are included in each HTML page; update all six when changing navigation or footer information. Profile links are grouped beside the CV link on the home page.

The home-page CV link points to `assets/cv.pdf`, compiled from the author's Overleaf project. To update the CV, compile `main.tex`, replace `assets/cv.pdf` with the resulting PDF, and commit it to `main`.

Content was carried over from the existing public website on December 17, 2026. The publications page includes 10 papers from the author's Google Scholar profile, excluding the NysX poster at the author's request. Author and venue details were checked against arXiv, publisher metadata, and the author's CV where available. The author confirmed FedRAN's WACV 2027 acceptance and the under-review status of HyperWeave, StreamHD, and DuoCL. The gold-medal ranking, Ph.D. CGPA, and undergraduate CGPA were confirmed against the CV; award selection counts, mentoring details, and the master's CGPA of 4.0/4.0 were provided by the author. Teaching instructor names were confirmed against the author's Overleaf CV.

## GitHub Pages

This folder is a local checkout of `jebacyrilarockiaraj/jebacyrilarockiaraj.github.io`. The root contains the complete deployable website. `.nojekyll` keeps it a plain static site. Publishing these files to the existing GitHub Pages source will serve the new layout; no hosting migration is needed.

Updates pushed to the repository's configured GitHub Pages source are published through GitHub Pages.
