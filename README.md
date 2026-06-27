# Special Team 2.0 — Website

Professional landing page for premium remote engineering services.

## What's included

- Complete single-page website (`index.html`) built with Tailwind CSS via CDN
- 5 high-quality generated professional images:
  - `bending-audit.jpg` — **The key visual** showing bending force calculation (1.0 t, 24.54 N/mm) — this is what you kept asking Gemini for.
  - `printed-die.jpg` — 3D printed polymer die + bent stainless steel part
  - `hybrid-render.jpg` — CAD-style hybrid engineering visual
  - `hero-bg.jpg` — Hero background
  - `logo.jpg` — Professional logo
- Full English copy optimized for US / Luxembourg / Western European B2B clients
- Strong positioning around:
  - Universal press brake programming (SigmaBend + large machine library)
  - Hybrid engineering (CAD + industrial 3D printed tooling)
  - Security / Proton Drive / ABW experience
  - Value-based pricing and proof of savings

## How to use

1. Open `index.html` directly in a browser (double-click) to preview.
2. To host:
   - Netlify (drag & drop the whole folder)
   - Vercel
   - GitHub Pages
   - Any static host
3. Replace the contact form logic:
   - Currently uses `alert()` for demo.
   - Recommended: connect to Formspree, Tally, Netlify Forms, or your own backend.
   - For real secure uploads: send clients a Proton Drive / Tresorit link after first contact.

## CMS — edycja treści bez grzebania w kodzie

Dodano **Decap CMS** (dawniej Netlify CMS).

- Panel: otwórz `/admin` (po wdrożeniu)
- Treści i obrazy edytujesz w `content/home.json` przez wygodny panel
- Pliki konfiguracyjne: `admin/config.yml` + `admin/index.html`
- Szczegółowa instrukcja: przeczytaj **[CMS-SETUP.md](./CMS-SETUP.md)**

Najłatwiej działa z **Netlify** (Git Gateway + Identity). Na GitHub Pages wymaga trochę więcej konfiguracji OAuth.

## Customization tips

- Add your real photos (but remember the rule: no desk shots in marketing materials).
- Update phone, exact email, LinkedIn, etc.
- If you want a Polish version of the site, duplicate `index.html` as `index-pl.html` and translate the text.
- You can replace generated images later with real renders from SolidWorks + actual printed tooling shots.

## Key section to show clients

The **Proof** section (`#proof`) contains the bending force audit image with exact numbers from your simulation:
- 1.5 mm stainless
- R35 mm radius
- 400 mm length
- 24.54 N/mm

This is powerful sales ammunition.

## Next steps you can take

- Add real case studies / more calculations
- Integrate Calendly for booking calls
- Add testimonials once you have clients
- Prepare NDA template and secure upload instructions

Built based on your Gemini coaching conversation. This is ready to use as a strong foundation for Special Team 2.0.