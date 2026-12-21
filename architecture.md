# Israel1st Website — Architecture and Design

## Architecture

This is a static, mobile-first personal website built with semantic HTML, custom CSS, and a small vanilla JavaScript module. Site copy and links live in a clearly named data module so the owner can edit the content without navigating presentation code. The site requires no user account, server-side application, database, build step, or paid service. Local/preview serving uses Python's static HTTP server on port 3000; public deployment can use a free static host such as GitHub Pages or Netlify after owner review.

The one-page information architecture is: Home, About, Work, Projects / Things I'm Building, Beyond the Miles, Education, Contact. The optional “Notes Along the Way” journal is omitted until real articles exist. No invented client work or case studies are displayed. A custom 404 page is included for hosts that honor a static `404.html` file.

## Design system

### Design movement

Contemporary editorial minimalism with the calm precision of a private journal and the restraint of a premium creative studio.

### Core principles

1. Lead with identity and a point of view, not a generic résumé summary.
2. Let typography, spacing, and a quiet route-line motif carry the visual story.
3. Present current skills and experience honestly as work in progress.
4. Make every interactive element accessible, useful, and restrained.

### Color philosophy

Near-black and charcoal create a reflective, focused atmosphere; warm white keeps long-form text readable; muted grey supports hierarchy; champagne gold is reserved for small rules, key words, and interaction states. Gold never carries meaning by itself.

### Palette

- `--ink`: `#090a0b`
- `--panel`: `#111315`
- `--panel-raised`: `#171a1c`
- `--paper`: `#f2f0ea`
- `--muted`: `#9a9a93`
- `--line`: `rgba(242, 240, 234, .14)`
- `--gold`: `#c8a66a`

### Layout paradigm

A long-form editorial canvas with a restrained sticky masthead, asymmetric split sections, wide statement blocks, and alternating text/image compositions. Avoid repetitive card grids; use open rows, thin dividers, and small numbered section labels. At mobile sizes, sections become a clear vertical reading sequence with comfortable margins and no horizontal overflow.

### Signature elements

- A compact “I / 1st” wordmark with a fine champagne vertical rule.
- A subtle route-line / contour motif that ties the personal narrative to long-distance running.
- Oversized serif statements paired with small uppercase editorial labels.

### Interaction and animation

Links and buttons use clear hover and focus-visible states. Smooth anchor navigation is enabled only when reduced motion is not requested. Subtle opacity/translation reveals may be used only when motion is allowed, and content remains available if scripting or animation is disabled. No autoplay, parallax, or motion that delays reading.

### Typography

Use a system sans-serif stack for body copy and a classic Georgia / `Times New Roman` serif stack for expressive headings, avoiding a network font dependency. Hero display text uses fluid sizing with a tight line height; section titles use a medium-large serif; body copy stays at a comfortable 16–18px with generous line height; labels are small uppercase sans with tracking.

### Brand essence

Israel1st is the digital home of a multidisciplinary learner who is building meaningful work with discipline and intention. Personality: thoughtful, disciplined, quietly ambitious.

Brand voice is personal, grounded, and reflective. Example lines: “Learning with intention. Creating with purpose. Building what matters.” and “Still becoming. Still learning. Still building.”

### Wordmark and signature color

A custom text-led “ISRAEL1ST” wordmark uses a distinctive raised `1ST` treatment and a tiny route-line mark; it is designed in CSS/SVG rather than represented as a personal portrait. Champagne gold (`#c8a66a`) is the ownable accent and is used sparingly.

## Project structure

```text
.
├── index.html
├── 404.html
├── styles.css
├── app.js
├── content.js
├── public/
│   ├── favicon.svg
│   ├── manus-routes.json
│   └── robots.txt
├── assets/
│   └── images/
│       └── night-running-track.jpg
│       ├── israel-portrait-professional.png
│       └── futa-campus-entrance.jpg
├── README.md
├── requirements.md
└── architecture.md
```

Photography includes the owner-supplied, professionally edited portrait in the hero, a credited FUTA entrance image in Education, and the atmospheric running-track photograph in “Beyond the Miles.” Keep their sources clear in the markup and README; never describe the running-track image as a photograph of Israel.
