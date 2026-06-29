# Implementation Plan: Averlyn Legal Group Website

This plan details the implementation of a professional, modern, responsive website for **Averlyn Legal Group** (a law firm) using **Astro JS**. The design is optimized for high performance, utilizing Zero JavaScript by default, and styled according to a high-end "Corporate Trust" design system with deep indigo, violet, and dark navy colors.

## User Review Required

> [!IMPORTANT]
> The site will run on **Astro JS** with Zero JavaScript by default. Any interactive components (like a mobile nav toggle or a contact form submission) will use semantic HTML/CSS patterns or standard browser form actions to maintain zero JS.
>
> We will create the project inside `C:\Users\ASUS\.gemini\antigravity\scratch\averlyn-legal-group`. After approval, we recommend setting this directory as your active workspace in Antigravity.

## Open Questions

*There are no open questions remaining, as all content and team specs have been fully detailed in your latest request. We will proceed directly based on this plan once approved.*

## Proposed Changes

We will initialize a new Astro project and structure it as follows:

```
C:\Users\ASUS\.gemini\antigravity\scratch\averlyn-legal-group/
├── public/
│   └── images/                # Static assets, logos, and generated graphics
├── src/
│   ├── components/            # Reusable UI components
│   │   ├── Button.astro       # Premium responsive button
│   │   ├── Footer.astro       # Detailed corporate footer
│   │   ├── Header.astro       # Responsive navigation header
│   │   ├── PracticeCard.astro # Styled card for practice areas
│   │   ├── TeamCard.astro     # Attorney profile card
│   │   └── ValueCard.astro    # Core values cards
│   ├── layouts/
│   │   └── MainLayout.astro   # Core shell, SEO tags, typography
│   ├── pages/
│   │   ├── about.astro        # Vision, mission, and firm history
│   │   ├── contact.astro      # Contact page with interactive form
│   │   ├── index.astro        # Hero, core values, highlights
│   │   ├── practice-areas.astro # Full practice areas listing
│   │   └── team.astro         # Meet the attorneys
│   └── styles/
│       └── global.css         # Custom CSS (Color variables, glassmorphism, animations)
├── package.json
└── astro.config.mjs
```

---

### Component Specifications

#### [NEW] [MainLayout.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/layouts/MainLayout.astro)
- HTML5 skeleton with SEO tags (meta title, description, viewport).
- Imports Plus Jakarta Sans font from Google Fonts.
- Wraps all pages in `<Header />` and `<Footer />` layout containers.
- Applies standard background (`#0B0F1A`) and text defaults to body.

#### [NEW] [global.css](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/styles/global.css)
- CSS Custom Variables for colors:
  - `--color-bg`: `#0B0F1A` (Dark Navy)
  - `--color-surface`: `#111827` (Light Surface)
  - `--color-indigo-dark`: `#1B1B3A` (Deep Indigo)
  - `--color-violet`: `#6D28D9` (Royal Violet)
  - `--color-text`: `#F3F4F6` (Cool Gray)
  - `--color-text-muted`: `#9CA3AF`
- Style declarations for colored shadows (`box-shadow` using semi-transparent Violet/Indigo).
- Custom border radius variables (`--radius-sm: 0.375rem`, `--radius-md: 0.75rem`, `--radius-lg: 1.25rem`).
- CSS transitions and animations for hover states.

#### [NEW] [Header.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/components/Header.astro)
- Modern sticky navbar with glassmorphism styling (`backdrop-filter: blur(12px)`).
- Averlyn Legal Group logo text with gradient fill (`#6D28D9` to `#A78BFA`).
- Desktop nav links and a responsive hamburger button working with pure CSS checkboxes/toggles (Zero JS).

#### [NEW] [Footer.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/components/Footer.astro)
- Sleek 4-column footer showing logo, practice areas, quick links, and contact information.
- Copywrite note and subtle social media icon links.

#### [NEW] [Button.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/components/Button.astro)
- Multi-variant button component supporting:
  - `primary` (Royal Violet gradient fill, colored hover shadow)
  - `secondary` (Transparent body with bordered Indigo/Violet)
  - `text` (Clean typography link with micro-animations)

---

### Pages Specifications

#### [NEW] [index.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/pages/index.astro)
- **Hero Section**:
  - Headline: "Strategic Legal Expertise for Businesses and Individuals Who Demand Certainty."
  - Sub-headline: "Averlyn Legal Group provides modern legal solutions through strategic thinking, professional integrity, and trusted legal representation for individuals, businesses and corporations."
  - Primary CTA ("Konsultasi Hukum") and Secondary CTA ("Layanan Kami").
  - Abstract isometric SVG design element on the right, showcasing a multi-layered dimension of "certainty" and "trust" in legal defense.
- **Core Values Section**:
  - Grid of 3 key values:
    1. **Strategic Vision**: Menyelaraskan hukum dengan strategi bisnis dan personal.
    2. **Uncompromising Integrity**: Membangun kepercayaan melalui transparansi penuh dan etika profesional yang ketat.
    3. **Trusted Representation**: Menghadirkan pendampingan hukum yang tangguh untuk kepastian hukum klien.
- **Quick Links Section**: Easy entry points to Practice Areas and Contact Page.

#### [NEW] [about.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/pages/about.astro)
- **Narrative Section**: 
  - "Averlyn Legal Group didirikan oleh para praktisi hukum yang berpengalaman yang memiliki visi untuk menghadirkan layanan hukum modern, transparan, dan berbasis solusi. Firma ini menggabungkan pendekatan hukum tradisional dengan strategi kontemporer untuk memberikan hasil terbaik bagi klien."
- **Vision & Mission**:
  - **Vision**: Menjadi firma hukum premium yang dipercaya secara nasional dan regional melalui standar layanan internasional.
  - **Mission**:
    1. Memberikan solusi hukum yang efektif dan strategis.
    2. Menjaga integritas profesi dan kepercayaan klien.
    3. Mendorong inovasi dalam layanan hukum modern.
    4. Memberikan perlindungan hukum yang berkelanjutan.
- **Timeline / History Section**: Elegant visual timeline showing the foundation and milestones of the firm.

#### [NEW] [practice-areas.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/pages/practice-areas.astro)
- **Grid Layout**: Displays cards representing the 6 primary law fields:
  1. **Corporate Law**: Konsultasi hukum perusahaan, merger, akuisisi, dan kepatuhan hukum.
  2. **Civil Litigation**: Penyelesaian sengketa perdata secara profesional dan efektif.
  3. **Criminal Defense**: Pendampingan dan pembelaan hukum dalam perkara pidana.
  4. **Family Law**: Perceraian, hak asuh, dan warisan dengan pendekatan humanis.
  5. **Business & Contract Law**: Penyusunan dan peninjauan kontrak bisnis.
  6. **Arbitration & Dispute Resolution**: Penyelesaian sengketa melalui arbitrase dan mediasi.
- **PracticeCard**: Each card contains a customized SVG icon, brief explanation of the field, and a hover effect that scales the card with a glowing purple shadow.

#### [NEW] [team.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/pages/team.astro)
- **Grid of Lawyers**: Profiles for the 4 core members:
  1. **Dr. Adrian Wiratama, S.H., LL.M.** - Senior Partner (Corporate & International Law)
  2. **Maya Prasetya, S.H., M.H.** - Managing Partner (Civil Litigation & Family Law)
  3. **Rizky Maulana, S.H.** - Associate Lawyer (Criminal Defense Specialist)
  4. **Elvira Santoso, S.H., M.Kn.** - Legal Consultant
- **TeamCard**:
  - Photo placeholder: Dark gray card background with a colored gradient circle (indigo-violet) and a sleek user avatar icon.
  - Profile detail rendering with specialty tag and direct contact button.

#### [NEW] [contact.astro](file:///C:/Users/ASUS/.gemini/antigravity/scratch/averlyn-legal-group/src/pages/contact.astro)
- **Contact Info Layout**: Two-column layout with physical address, phone, email, and opening hours on the left, form on the right.
- **Address & Contact Info**:
  - Alamat: Averlyn Legal Group, Menara Sudirman Tower, Lantai 18, Jl. Jenderal Sudirman Kav. 60, Jakarta Selatan, DKI Jakarta 12190, Indonesia.
  - Email: info@averlynlegal.com
  - Phone: +62215558899
  - Whatsapp: +6281234567890
  - Map: Embed styled map or custom card linking to Google Maps (Sudirman, Jakarta Selatan).
- **Contact Form Fields**:
  - Nama Lengkap (Text)
  - Email (Email)
  - Nomor Telepon (Tel)
  - Subjek Konsultasi (Select/Text)
  - Detail Kasus / Pesan (Textarea)

---

## Verification Plan

### Automated Tests
- Build verification via `npm run build` or `npx astro build` to check for compilation issues and layout integrity.
- Page rendering verification inside the browser using the Browser subagent.

### Manual Verification
- Verify responsiveness on mobile, tablet, and desktop views.
- Test form validation styling on interaction.
- Check accessibility colors (contrast verification) for readability.
- Validate that JavaScript is not loaded on pages, verifying Zero JS performance.
