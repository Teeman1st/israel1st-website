# Israel1st — Personal Website

A responsive, dark editorial website for Israel Toluwanimi Olanrewaju (Israel1st). It uses static HTML, CSS, and vanilla JavaScript: no login, database, paid runtime, external form provider, or build step is needed. The site contains the supplied approved biography, professional profile, two creative ventures, education, running/reflection copy, and supplied social links.

## Preview locally

With Python 3 installed, run this from the project folder:

```bash
python3 -m http.server 3000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:3000`. Stop the server with `Ctrl+C`. Opening `index.html` directly may block JavaScript modules in some browsers; use an HTTP static server. The Manus project Preview is a review environment.

## Update content

- Edit biography, headings, professional descriptions, venture copy, education, and image alternative text in `index.html`. Copy is present in the initial HTML for search engines and visitors without JavaScript.
- Edit public destinations in `content.js` under `siteLinks`; matching anchors in `index.html` use the data-link keys.
- `app.js` updates the displayed copyright year and accessible mobile navigation.
- Replace `israel-olanrewaju-cv.pdf` in the project root to update the Work-section CV download; keep the link and filename in `index.html` in sync.
- `journalPosts` in `content.js` is intentionally empty. Add a journal section only when real, owner-approved posts exist.
- Professional capability copy is in semantic HTML in `index.html`; change wording only when confirmed.

After edits, preview on a narrow phone and desktop, test the menu by keyboard and touch, verify external URLs, and confirm readability with reduced motion enabled.

## Image sources, credits, and replacement

- `assets/images/israel-portrait-professional.png` is based on the photo supplied by Israel and edited at his request for a professional website portrait. The treatment adjusts the background, clothing, and lighting while preserving his recognizable identity. The edited image appears in the hero and in social-preview metadata; the unedited original is not included in this public source package. Replace it only with an owner-approved photo and update both portrait references in `index.html`.
- `assets/images/futa-campus-entrance.jpg` shows the entrance to the Federal University of Technology, Akure. It is sourced from [Africa Tech Schools' FUTA profile](https://www.africatechschools.com/school/federal-university-of-technology-akure/), linked in the Education-section caption. The source page did not state a reuse license; keep the attribution or replace the image with a licensed/owner-provided asset if reuse permission is needed.
- `assets/images/night-running-track.jpg` is an atmospheric running-track photo by [Mikhail K on Unsplash](https://unsplash.com/photos/a-running-track-at-night-with-a-bench-in-the-background-60YIcM2JAxw), identified by Unsplash as free to use under the Unsplash License. It is not a photograph of Israel.

For replacements, update the relevant image `src`, intrinsic `width`/`height`, alt text, visible attribution when applicable, and Open Graph/Twitter image URLs in `index.html`.

## GitHub Pages hosting

The site is live on GitHub Pages at the URL below, published from the public repository's `main` branch root. Both the repository and deployed site are public; do not treat them as private. No custom domain was purchased or required.

- GitHub repository: https://github.com/Teeman1st/israel1st-website
- Live GitHub Pages site: https://teeman1st.github.io/israel1st-website/

This static site is deployed from `main` at the root (`/`) in repository **Settings → Pages**. For future edits, commit and push to `main`; GitHub Pages will redeploy the updated files. See [GitHub's official publishing-source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). No build command, paid service, or purchased domain is needed.

The canonical link, Open Graph URL/image, Twitter image, `robots.txt`, and `sitemap.xml` use the GitHub Pages URL. If the repository or username changes, update all of these URLs together.

## Content integrity and future additions

No unsupported clients, dates, case studies, outcomes, proficiency ratings, race statistics, testimonials, awards, or completed-degree claims are included. PsyLeverage and THE SOULARITY have neutral venture copy because detailed public descriptions were not supplied. The journal remains hidden until real articles are added. Before adding projects, publish only confirmed public details; keep confidential QA reports and client information private.

## File map

```text
index.html        Main content, SEO and social metadata
styles.css        Responsive visual system and layouts
app.js            Mobile navigation and dynamic year
content.js        Editable public links and empty journal data structure
404.html          Branded not-found page for supported hosts
favicon.svg       Israel1st favicon
manus-routes.json One-page managed Preview route manifest
robots.txt        Public crawling access and sitemap location
sitemap.xml       GitHub Pages homepage sitemap
israel-olanrewaju-cv.pdf  Downloadable professional CV
assets/images/    Owner portrait, credited FUTA entrance image, and Unsplash running-track image
architecture.md   Architecture and design system
requirements.md   Product requirements and content constraints
```
