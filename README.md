# Paradise Ranch website — high-performance hospitality site

> **Showcase repository.** The source code is private; this page documents the project.
> Built by [Rodrigo Specter](https://github.com/rodcoding123).

A full rebuild of the website for Paradise Ranch, a boutique chalet property in Chapada dos Veadeiros, Brazil (a UNESCO World Heritage region). The old WordPress site was replaced by a fast, bilingual static site with careful SEO migration.

---

## At a glance

| | |
|---|---|
| **Commits** | 300+ |
| **Languages** | Portuguese (default) and English |
| **Hosting** | Vercel edge |
| **QA** | Automated screenshot sweeps at mobile and desktop widths, Lighthouse reports, redirect checks |

---

## What was done

- **Research first**: project brief, brand audit, competitor benchmarks
- **Rescue of the legacy WordPress site**: assets and content recovered from API dumps and migrated
- **SEO-safe migration**: every legacy URL resolves to a 200, directly or through a single-hop 301, verified by script
- **Design system** in plain CSS tokens with variable fonts (Fraunces with real italics, Figtree)
- **Zero UI framework**: Astro components and two small vanilla-JS scripts, for maximum speed
- **Image pipeline** with sharp
- **Automated QA**: Playwright full-page screenshots of every route at 390px and 1440px, plus Lighthouse
- Booking handled by the hotel's external booking engine

## Tech stack

| Area | Technology |
|---|---|
| Framework | Astro 7 (static output), TypeScript strict |
| Styling | Vanilla CSS design tokens, Fontsource |
| Media | sharp |
| Quality | Vitest, Playwright, Lighthouse, redirect checker |
| Hosting | Vercel (Cloudflare Workers config kept as an alternative) |

---

New projects go through **[Outfight](https://outfight.studio)**: [outfight.studio](https://outfight.studio) · rod@outfight.studio
