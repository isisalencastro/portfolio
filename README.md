# Portfolio · Isis Beatriz de Alencastro

🇺🇸 English · 🇧🇷 [Leia em português](README.pt-BR.md)

**Live:** [isisalencastro.site](https://isisalencastro.site/) · [English version](https://isisalencastro.site/en/)

Professional, bilingual (PT-BR / EN) portfolio built with plain HTML, CSS and JavaScript. It presents the services,
projects and contact details of **Isis Beatriz de Alencastro**, a Computer Science student focused on AI automation,
web development and digital marketing.

---

## About the project

A responsive static site that works as a digital business card, with:

- **Hero** with a typing effect listing my areas of work
- **About me** with personal details, education and social links
- **Services** in a carousel with explanatory modals
- **Projects** with cover images and links to repositories and live sites, plus a detail page per project
- **Contact** with email, location, WhatsApp and social links

The layout has a light/dark theme (persisted in `localStorage`), a hamburger menu on mobile and a "back to top" button.

---

## Features

| Feature | Description |
|--------|------------|
| **Dark mode** | Toggle between light and dark themes; preference saved in the browser |
| **Responsive menu** | Animated hamburger menu on small screens |
| **Auto-typing** | Animated hero text cycling through: Software Developer, Automation Manager, Digital Marketing Analyst |
| **Services carousel** | Previous/next navigation between service cards |
| **Modals** | Details for each service in a modal, with a WhatsApp contact option |
| **Back to top** | Shown after scrolling; smooth scroll on click |
| **Copy email** | Button that copies the email to the clipboard |
| **Smooth scroll** | Anchor navigation (#sobre, #servicos, etc.) with smooth scrolling |
| **Bilingual** | Every page has a PT-BR and an EN version, linked with `hreflang` and an EN / PT switch |
| **SEO** | `sitemap.xml`, `robots.txt`, canonical URLs and per-page metadata |

---

## Tech stack

- **HTML5**: semantic, accessible markup (`aria-label`, `aria-labelledby`)
- **CSS3**: custom properties (light/dark theme), Flexbox, animations, responsive design
- **JavaScript (vanilla)**: interactions with no frameworks

### Stack shown in the portfolio

Figma, Canva, VS Code, HTML5, CSS3, JavaScript, Python, n8n, Supabase, Google Ads, Meta Ads, Notion.

---

## Project structure

```
portfolio/
├── index.html              # Home page (hero, about, services, projects, contact)
├── projetos.html           # "All projects" page
├── projetos/               # One page per project
├── curriculo.html          # Résumé
├── en/                     # English version of every page
├── sitemap.xml / robots.txt
├── README.md
└── assets/
    ├── css/
    │   ├── style.css            # Global styles, theme, modals, components
    │   └── responsividade.css   # Breakpoints and mobile menu
    ├── js/
    │   └── script.js            # Dark mode, menu, auto-typing, carousel, modals, copy email
    ├── docs/
    │   └── CurriculoIsisAlencastro.pdf
    └── images/
        ├── capas-projetos/   # Project covers
        ├── fotos/            # Profile photos
        ├── icons/            # Icons (moon, sun, arrows, services, etc.)
        ├── icons-contato/    # Contact icons
        ├── icons-stacks/     # Technology icons
        └── social/           # LinkedIn, GitHub, YouTube
```

---

## Pages

### `index.html`

- **Home:** introduction, photo, auto-typing and stack list
- **About:** photo, details (name, date of birth, location, education), social links and a short bio
- **Services:** carousel with 5 services (AI Automation, Web Development, Paid Traffic Management, PC Building and
  Maintenance, Digital Consulting), each with a "Learn more" modal and a WhatsApp link
- **Projects:** featured project cards plus an "All projects" link
- **Contact:** email, location, social links, WhatsApp and a copy-email button
- Header with the "IBA" logo, navigation links and the dark mode toggle
- Footer with the same contact details and copyright
- Fixed "back to top" button

### `projetos.html`

- Full list of projects (Prompt Manager, Isis Alencastro Portfolio, Vivi Delfino · Psychoanalyst)
- Same header (link to Home), dark mode and contact footer

### `projetos/<project>.html`

- One page per project, written in the first person: why I built it, the idea, the creative process, the decisions I
  made and the outcome
- A fact sheet with year, type, category and tools, links to the site or repository, and previous/next navigation
- The cards in `index.html` and `projetos.html` have an "About the project" button pointing to these pages

### `en/` (English version)

- English version of every page: `en/index.html`, `en/projects.html` and `en/projects/<project>.html`
- An **EN / PT** button at the top of each page leads to the same page in the other language
- Each page declares both versions with `hreflang` (`pt-BR`, `en`, and `x-default` in Portuguese), and `sitemap.xml`
  lists both
- Text written by JavaScript (auto-typing, "Copied!", menu label) follows the page `lang`
- When you edit a Portuguese text, remember to update the matching page in `en/`

---

## Running locally

1. Clone the repository:
   ```bash
   git clone https://github.com/isisalencastro/portfolio.git
   cd portfolio
   ```

2. Open `index.html` in a browser:
   - Double-click the file, or
   - Use the "Live Server" extension in VS Code and open `http://127.0.0.1:5500`

No server or dependencies are needed; the project is fully static.

---

## Customization

- **Colors and theme:** in `assets/css/style.css`, change the variables in `:root` and in the `.darkmode` block
  (e.g. `--primary-color`, `--background-color`, `--text-color`).
- **Text and services:** edit the content directly in the HTML pages (and their `en/` counterparts).
- **Auto-typing:** in `assets/js/script.js`, change the `texts` array to update the hero phrases.
- **Contact:** replace the email, WhatsApp link and social links in the HTML pages.

---

## Accessibility

- `aria-label` and `aria-labelledby` on sections and navigation
- Keyboard navigation and visible focus on interactive elements
- Alt text on images and descriptive titles

---

## License and credits

© 2026. All rights reserved.
Design and code by **Isis Beatriz de Alencastro**.

---

## Contact

- **Email:** alencastroisis@gmail.com
- **Location:** Porto Alegre, RS, Brazil
- **LinkedIn:** [linkedin.com/in/isisalencastro](https://www.linkedin.com/in/isisalencastro)
- **GitHub:** [github.com/isisalencastro](https://github.com/isisalencastro)
- **YouTube:** [@IsisAlencastro](https://www.youtube.com/@IsisAlencastro)
