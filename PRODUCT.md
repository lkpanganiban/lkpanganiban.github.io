# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary visitors (confirmed):
- **Potential clients and collaborators** — evaluating Ian's services across geospatial development, data crunching & engineering, and workshops, then deciding whether to get in touch.
- **Recruiters and hiring managers** — assessing experience, skills, talks, publications, and résumé before contacting Ian about a role or engagement.

Secondary (evidenced by the site): readers arriving from talks, blog posts, or open-source repositories.

## Product Purpose

The personal website of Ian Panganiban, a data developer working across geospatial development, machine learning, cloud infrastructure and training. It exists to present his background, selected work, talks and writing, and to turn interest into direct contact at engage@lkpanganiban.com.

Success means a visitor can understand what Ian does, see verifiable evidence of it, and reach him (or his GitHub, résumé or blog) in a few clicks.

## Positioning

Full-spectrum data developer: one person spanning geospatial development (GIS, remote sensing, GeoAI), data crunching & engineering (pipelines, warehousing, cloud infrastructure) and workshops/training. The combination of geospatial science, production data/ML engineering and teaching is the through-line; the landing page frames it as "Working the full spectrum of data."

## Operating Context

- Public website at https://www.lkpanganiban.com, deployed on GitHub Pages as static HTML/CSS/JS with no backend.
- The landing page (`index.html`) is a single scrollable page with anchored sections: About, Offerings, Selected Work, Talks & Community, Career, Skills, and footer CTAs to contact, blog, and privacy.
- A legacy blog exists at `/blog/` (plus category paths `/python/`, `/machine-learning/`, `/database/`, `/devops/`, `/linux/`, `/discourse/`, `/data-science/`) on the older Jalpc/Jekyll template; RSS at `/feed.xml`, search index at `/search.json`, privacy policy at `/privacy/`, 404 at `/404.html`.
- Visitors typically arrive from GitHub, conference talk pages, search, or direct links, and leave toward GitHub, talk pages, the blog, the résumé PDF, or email.
- The site includes Google Analytics (G-PQC0GXQ1JC) and Google AdSense (ca-pub-6336153797582067); project star counts are fetched client-side from the public GitHub API.

## Capabilities and Constraints

- Confirmed canonical contact address: **engage@lkpanganiban.com** (the `hi@lkpanganiban.com` address on the privacy page is stale).
- Three offerings on the landing page: Geospatial Development; Data Crunching & Engineering; Workshops.
- Landing-page content is hand-authored in `index.html`; star counts are enhanced by `/static/js/github_api.js` from the GitHub API, and cards remain usable without it.
- The landing page uses `/static/css/portfolio.css` and does not share the blog's older styling.
- Static hosting: no server-side form handling or dynamic backend; the primary conversion path is `mailto:engage@lkpanganiban.com`.
- No pricing, testimonials, case studies, or booking/scheduling system exist.
- Open decision: whether and when the legacy blog template will be modernized or retired (only the canonical email was confirmed).

## Brand Commitments

- Name: Ian Panganiban; site identity and domain: www.lkpanganiban.com.
- Canonical contact email: engage@lkpanganiban.com.
- Existing first-person, plain-spoken copy and the "full-spectrum data developer" framing are confirmed positioning to preserve.
- No additional formal brand, voice, or visual commitments established.

## Evidence on Hand

Real, linked material already on the site:
- GitHub repositories: `2026-30-day-map-challenge` (with live gallery at https://www.lkpanganiban.com/2026-30-day-map-challenge/), `lightning-talk-python-asia2026-overpass-osm`, `pythonasia2026-intro-to-geoml`, `tidal-oss` (PhilSHORE OSS), `TherapEase`, `kabantayApp`, `HackTarlacApp`, `geopython-tutorial`, `license-generator-toolbox`, `my-django-template`, `playthrough-llama-index-langchain`, `openllama-experiment`, `web-screenshot-cli`, `map-styler-generator`, `pern-docker`, `ansible-templates`.
- 7+ conference talks and workshops (FOSS4G 2026, PythonAsia 2026, PyCon APAC 2025/2022, Pista ng Mapa 2019, PyCon PH 2016, and others) and 9 listed publications.
- Résumé PDF: `/static/assets/LuisCaezarIan_Panganiban_CV.pdf`.
- Imagery: `/static/assets/img/landing/avatar.jpg`, `/static/assets/img/projects/*.webp`, map gallery `/static/assets/img/projects/gallery/day*.webp`.
- Existing blog posts (2018–2023) across categories, listed on `/blog/`.
- Privacy policy text at `/privacy/`.
- Absent (do not fabricate): testimonials, client logos, pricing, case studies, benchmark claims.

## Product Principles

1. **Full-spectrum identity.** Present geospatial, data/ML engineering and training as one connected practice, not separate silos.
2. **Evidence over claims.** Lead with real repositories, talks, publications and maps; link to verifiable sources rather than inventing proof.
3. **Two audiences, one path.** Let potential clients/collaborators see offerings and let recruiters see experience and résumé quickly; both converge on engage@lkpanganiban.com.
4. **Keep the archive reachable.** Preserve the existing blog, category pages, RSS and résumé URLs as part of the public record.
5. **Static and lightweight.** Stay deployable on GitHub Pages with no backend; degrade gracefully when optional scripts or fonts fail.

## Accessibility & Inclusion

No formal standard established. Existing affordances (skip link, semantic landmarks, ARIA labels, reduced-motion handling) should not regress in future work.
