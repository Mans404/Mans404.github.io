# Mohamed Mansour - Portfolio

Personal portfolio site for Mohamed Mansour, an Agentic and Generative AI engineer. It is one static page: a single `index.html`, a single `style.css`, and an `images/` folder. There is no build step, no framework, no package manager and nothing to install. GitHub Pages serves the files in this repository exactly as they are committed.

Live site: **https://mans404.github.io/**

## Sections of the page

The page is a single scroll with a fixed header and these anchor sections, in this order:

| Anchor | Section | Contents |
| --- | --- | --- |
| hero | Intro | Name, headline "Agentic and Generative AI Enigneer" (spelled that way in the markup), availability badge, education block, YouTube channel and "Let's Talk" buttons, profile photo |
| `#skills` | Skills & Expertise | 10 cards: Programming Languages, Computer Vision, NLP, Generative and Agentic AI, Data Analysis, Backend Development, Front-End, Developer Skills, Soft Skills, Another Skills |
| `#experience` | Work Experience | 4 timeline entries: NVIDIA "Building RAG Agents with LLMs", NVIDIA "Building LLM Applications", Phoenix "Automation Engineer (Internship)", DEPI "AI and Data Science Training" |
| `#projects` | AI Projects, then Software Development Projects | 4 AI cards (VectorChat RAG App, Recommendation System, Machine Learning Projects, Brain Tumer) and 2 software cards (Discussion Board, Portfolio Website) |
| `#certificates` | Certificates | 8 certificate cards with the PDF embedded in an `<iframe>`, plus a final card linking to the `My_Certificates` repository |
| `#contact` | Contact | Phone/WhatsApp, email, GitHub, LinkedIn, Upwork |

The education block in the hero states a B.Sc. in Communication and Electronics Engineering, Faculty of Engineering, SVU University, grade 79.64% (Very Good), GPA 3.3, graduated 2026.

The header nav ends with a CV button that opens a PDF hosted in a separate repository (`Mans404/My_CV`), and the last certificate card links to `Mans404/My_Certificates`. Both are external links, not files in this repository.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | 869 lines. All page markup, all written content, and the only JavaScript (one `<script>` block at the end of the body). |
| `style.css` | 165 lines. All styling, theme tokens and responsive rules. |
| `images/` | 17 files: 8 certificate PDFs used as the embedded previews, `back61.jpg` (the profile photo), and 8 files that the page does not reference. |
| `README.md` | This file. |

## Stack

Plain front end, no tooling:

- **HTML5**, one page, semantic sections, `id` anchors for the nav.
- **CSS3** in `style.css`. CSS custom properties for the palette and the bevel shadows, CSS Grid for the card grids (`repeat(auto-fit, minmax(...))`), Flexbox for the header, timeline and card contents, two media queries at `1000px` and `768px`, and a `prefers-reduced-motion` block that turns off the reveal animation and the card glint.
- **Vanilla JavaScript**, inline in `index.html`:
  - an `IntersectionObserver` that adds `.animate` to every `.scroll-animate` element once it scrolls into view;
  - a hamburger menu that is created in JS only below `768px` and removed again on resize;
  - smooth scrolling for in-page anchor links;
  - staggered `animationDelay` per card so grids reveal in sequence;
  - a scroll listener that sets a header background on scroll (the `background` rule in `style.css` is marked `!important`, so the header keeps its CSS colour).
- **External assets loaded at runtime**: Font Awesome 6.0.0 from cdnjs, and the Inter and Outfit families from Google Fonts (`@import` at the top of `style.css`).

The visual style is deliberately blocky: pixel-style bevels built from inset box shadows, a grass-and-dirt strip under the hero, a gold "featured" card for Generative and Agentic AI (targeted as the 4th card in `#skills`), and a one-time glint sweep across that card.

## Running it locally

There is nothing to build.

```bash
git clone https://github.com/Mans404/Mans404.github.io.git
cd Mans404.github.io
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly with `file://` mostly works, but the certificate `<iframe>` previews and the root-relative favicon path behave better through a local server.

## Publishing

The site is published with GitHub Pages from the `main` branch root: `index.html` at the repository root is the entry point, so a push to `main` is a deploy. There is no workflow file, no build output, no `CNAME` (no custom domain) and no `.nojekyll`, so Jekyll's default processing applies to the uploaded files.

## Editing the content

- Text for each section lives inline in `index.html` inside the matching `<section>`. Nav links are `#skills`, `#experience`, `#projects`, `#certificates`, `#contact`.
- Skills are one `.bento-card` per card, with the items as `<li>` in `.skills-list`. The gold styling is keyed to `#skills .bento-card:nth-child(4)`, so reordering the cards moves the gold treatment.
- Experience entries are `.timeline-item` blocks with `.timeline-date`, `.timeline-title` and `.timeline-company`.
- Projects are `.project-card` blocks with a `.project-description`, `.tech-tag` spans and a `.project-link`.
- A certificate card needs the PDF in `images/`, an `<iframe src="./images/<file>.pdf">`, and the external link to the original.
- Contact links are in the `#contact` grid and are repeated in the fixed `.social-icons` rail on the right.

## Notes on the current files

Small things found while writing this, left as they are:

- The favicon points to `/images/id_shallow.png`, which is not in the repository.
- `images/Data_Science.pdf` is an empty file (1 byte) and is not referenced by the page.
- 8 files in `images/` are not used by `index.html`: `Data_Science.pdf`, `Nvidia.jpg`, `b431ack6.jpg`, `back6.png`, `bbbb.jpeg`, `nti_ai.jpg`, `nti_ccna.jpg`, `upwork-50.png`.
- Two experience entries are present in the markup but commented out: the NTI/Huawei AI summer training and the NTI CCNA v7 training.
- The repository has no license file.
