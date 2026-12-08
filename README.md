# 503MD — Peptide & Hormone Education

A plain-language, sourced educational reference on peptides, blends, GLP-1 medicines
and hormone therapy, for licensed providers and the patients they care for, plus a
gateway (Provider Sign-In) to a separate ordering platform.

- **Audience:** licensed providers and informed patients.
- **Scope:** educational reference only. **PHI-free** and **script-free.** It does not
  sell, dispense, or ship medication, and it collects no health information. Any
  ordering/clinical layer lives on a separate platform reached via Provider Sign-In.
- **Stance:** every page states "educational information only" — not medical advice,
  no dosing; compounded medications are not FDA-approved.

## Stack

- **Static HTML + CSS.** No framework, no build step, no JavaScript.
- Fonts: Google Fonts (Cormorant Garamond + Inter).
- Host: **Vercel** (domain `503md.com`), served as static files (see `vercel.json`).
- Design: editorial serif — navy / gold on ivory.

> **History:** this repo was previously a Next.js "Lab" data-reference app. It was
> replaced on 2026-12-07 with the static educational site delivered by Todd Dyson
> (Medvora). The prior app — including the attorney-verified compound dataset
> `src/data/compounds.json` (~74 entries with PubMed PMIDs, tiers, and evidence
> grades) — is preserved in git history at commit `436bece` on `main` and can be
> ported into these pages later.

## Structure

Flat static site; internal links use `.html`. Key pages:

| Page | What |
|---|---|
| `index.html` | Home |
| `library.html` | Single-peptide library |
| `blends.html`, `sprays.html` | Blends and sublingual/nasal sprays |
| `glp-1.html`, `hormone-therapy.html`, `weight-management.html` | Therapy areas |
| `peptide-*.html`, `hormone-*.html` | Per-compound education pages |
| `how-peptides-work.html`, `foundations.html`, `learn-*.html`, `plain-answers.html` | Learn |
| `labs.html`, `fda.html` | Blood testing; peptides and the FDA |
| `faq.html`, `privacy.html`, `terms.html` | Help & legal |
| `providers.html` | **Provider Sign-In stand-in** — the only off-site link (see below) |
| `robots.txt`, `sitemap.xml`, `llms.txt` | SEO / AEO |
| `deeper-dive/` | Long-form PDFs the per-compound "deeper dive" buttons link to |

## Open items (require inputs — see PR)

1. **Provider Sign-In URL** — replace every `href="providers.html"` with the real
   ordering-platform address, then delete `providers.html`.
2. **FAQ copy** — `faq.html` is a stub; add education-only Q&A.
3. **Legal contact** — `privacy.html` / `terms.html` use `privacy@503md.com`; confirm
   the mailbox and the legal entity name.
4. **QR address** — the live URL for the printout QR code.
5. **Deeper-dive PDFs** — drop the 22 named PDFs into `deeper-dive/` (see its README).

## Deploy

Vercel builds on push to `main`. As a static site, `vercel.json` sets `framework: null`
and no build command. If the Vercel **project's Framework Preset** is still pinned to
"Next.js" in the dashboard, set it to **Other** so it serves the static files.

## CI

- `ci.yml` — static checks: entry page present, internal `.html` links resolve, and
  the PHI-free/script-free guard. (Job name kept as the legacy required context.)
- `security.yml` — still references CodeQL (javascript-typescript) + dependency-review
  from the Next.js era; **needs updating for a static site** (no JS/TS, no deps).

## Emergency contact

Michael Roth — mroth@rothandroth.net
