# Complete Portfolio Source Code — Dhanashri Bhaguji Kudekar

All files listed below are already saved and built inside `e:\Projects\Dhanashri Portfolio`. This document provides the complete verbatim source code for every file in the project.

---
## `.gitignore`

```gitignore
node_modules/
dist/
portfolio-static/
portfolio-static.zip
.DS_Store
*.log
.env
.env.local
```

## `package.json`

```json
{
  "name": "dhanashri-kudekar-portfolio",
  "private": true,
  "version": "1.0.0",
  "description": "Personal Cybersecurity & Digital Forensics Portfolio for Dhanashri Bhaguji Kudekar",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "lucide-react": "^0.561.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^6.0.0"
  }
}
```

## `vite.config.js`

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  // Relative base ensures assets resolve cleanly on GitHub Pages
  // whether hosted at root (<user>.github.io) or a subpath (/<repo>/).
  base: './',
});
```

## `.github/workflows/deploy.yml`

```yaml
name: Deploy Portfolio to GitHub Pages

on:
  push:
    branches: ['main']
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: 'pages'
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build production bundle
        run: npm run build

      - name: Upload GitHub Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Dhanashri Bhaguji Kudekar — Cybersecurity &amp; Digital Forensics Portfolio</title>
    <meta
      name="description"
      content="Personal portfolio of Dhanashri Bhaguji Kudekar, Cyber and Digital Science student specializing in digital forensics, security operations, Linux environments, and practical Python prototypes."
    />
    <meta
      name="keywords"
      content="Dhanashri Bhaguji Kudekar, Cybersecurity Student, Digital Forensics, Security Operations, CyberTrace India, DFIR Toolkit, Python, Kali Linux, MIT ACSC, Zplus Cyber Secure Technologies"
    />
    <meta name="author" content="Dhanashri Bhaguji Kudekar" />
    <meta name="theme-color" content="#F3F0E9" />

    <!-- Open Graph -->
    <meta
      property="og:title"
      content="Dhanashri Bhaguji Kudekar — Cybersecurity &amp; Digital Forensics Portfolio"
    />
    <meta
      property="og:description"
      content="Understanding Digital Evidence. Exploring Cybersecurity. Building Practical Solutions. SY Cyber &amp; Digital Science student portfolio."
    />
    <meta property="og:type" content="website" />
    <meta property="og:locale" content="en_IN" />

    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary" />
    <meta
      name="twitter:title"
      content="Dhanashri Bhaguji Kudekar — Cybersecurity &amp; Digital Forensics"
    />
    <meta
      name="twitter:description"
      content="Academic background, CyberTrace India &amp; DFIR Toolkit projects, Linux &amp; Python learning, and cybersecurity profiles."
    />

    <link rel="icon" type="image/svg+xml" href="./favicon/favicon.svg" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Inter:wght@400;500;600;700&family=Manrope:wght@500;600;700;800&display=swap"
      rel="stylesheet"
    />

    <script type="application/ld+json">
      {
        "@context": "https://schema.org",
        "@type": "Person",
        "name": "Dhanashri Bhaguji Kudekar",
        "email": "mailto:dhanshrikudekar439@gmail.com",
        "jobTitle": "Cybersecurity & Digital Forensics Student",
        "address": {
          "@type": "PostalAddress",
          "addressRegion": "Maharashtra",
          "addressCountry": "IN"
        },
        "affiliation": {
          "@type": "EducationalOrganization",
          "name": "MIT Arts, Commerce & Science College (MIT ACSC), Alandi"
        },
        "sameAs": [
          "https://github.com/dhanshrikudekar439-png/",
          "https://www.linkedin.com/in/dhanshri-kudekar/",
          "https://tryhackme.com/p/dhanshrikudekar4",
          "https://profile.hackthebox.com/profile/01a26ba8-ec5e-74c4-8512-3e0eb3d863f5",
          "https://hackerone.com/dhanashri_k",
          "https://bugcrowd.com/h/dhanshrikudekar",
          "https://www.instagram.com/dhanshri___24/"
        ]
      }
    </script>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## `README.md`

````markdown
# Dhanashri Bhaguji Kudekar — Cybersecurity & Digital Forensics Portfolio

Personal portfolio website for **Dhanashri Bhaguji Kudekar**, Second-Year Cyber and Digital Science student at **MIT Arts, Commerce & Science College (MIT ACSC), Alandi** (CGPA: `8.18`), based in **Maharashtra, India**, and Cybersecurity Intern at **Zplus Cyber Secure Technologies**.

Built with **React 19**, **Vite 6**, semantic HTML, and modular CSS around an editorial technology aesthetic (`#F3F0E9`, `#252B29`, `#718477`, `#A4775C`, `#D7D1C5`) using **Manrope / Inter** and **IBM Plex Mono**. Designed for authenticity—communicating verified academic progress, Linux & Python practical work, transparent project statuses, and live GitHub repository integration without fabricated metrics or decorative clichés.

---

## Key Features & Sections

1. **Sticky Navigation & Active Section Scrollspy:** Clean sticky header (`Home`, `About`, `Skills`, `Projects`, `Experience`, `Profiles`, `Contact`) with smooth scrolling, live active-section indicator, keyboard `Escape` handling, and responsive mobile drawer.
2. **Hero, Replaceable Portrait & Evidence Specimen:** Stacked editorial typography (`DHANASHRI / BHAGUJI KUDEKAR`), tagline, primary CTAs (`Explore My Projects`, `Download Resume`, `Explore GitHub`, `Contact Me`), replaceable profile portrait slot, and an interactive 4-view specimen (`Hash Integrity`, `Timeline`, `Auth Logs`, `Network`).
3. **About Me:** Academic grounding, technical curiosity across Linux and Python, 10 core study areas, and a clear separation between self-directed learning and verified internship exposure.
4. **Technical Skills & Tools:** 7 skill domains (without invented percentages) plus Security, Digital Forensics, and Development tools labeled strictly by context of study and usage.
5. **Projects Showcase:**
   - **01 · CyberTrace India (`Digital Evidence Correlation & Investigation Platform`):** Python + Streamlit local prototype developed on Kali Linux featuring problem statement, objectives, 4-stage technical architecture, development journey, 11 prototype capabilities (authorized/fictional CSV analysis, SHA-256 hash generation & verification, duplicate detection, identifier correlation, timeline analysis, data quality diagnostics, evidence reporting, manifest hash generation), and explicit scope boundaries (never claiming certified forensic imaging or tamper-proof chain of custody).
   - **02 · DFIR Toolkit (`Digital Forensics & Incident Response Toolkit`):** Python, Flask, SQLite, HTML, CSS, JavaScript, and Kali Linux architecture featuring a **Neutral Project Preview Placeholder** (no fabricated screenshot) and all 7 proposed modules accurately labeled **`Planned`** pending public source code verification.
6. **Internship & Experience Timeline:** Structured timeline for **Zplus Cyber Secure Technologies (`Cybersecurity Intern`)** with learning experience, technical exposure, and an editable milestone placeholder for verified dates and deliverables.
7. **Education Timeline:** Dedicated editorial section highlighting **MIT ACSC, Alandi** (`SY – Second Year Cyber and Digital Science`, `CGPA: 8.18`) and academic progression.
8. **Find Me Across Cybersecurity Platforms:** Direct external cards for GitHub, Hack The Box, HackerOne, TryHackMe, Bugcrowd, LinkedIn, and Instagram without invented ranks, badges, or points.
9. **Live GitHub Repositories:** Dynamically queries `https://api.github.com/users/dhanshrikudekar439-png/repos?sort=updated&per_page=100` with loading skeletons, error handling + retry, empty state, repository descriptions, languages, live star counts, update dates, and `View Repository` links.
10. **Contact & Verified Resume Download:** Direct `mailto:` CTA (`dhanshrikudekar439@gmail.com`), one-click email copy, profile directory, and `/public/resume.pdf` download with a graceful availability-checked fallback dialog if the PDF is removed or unavailable.

---

## Project Structure

```text
├── .github/workflows/
│   └── deploy.yml                    # GitHub Actions workflow for GitHub Pages
├── public/
│   ├── favicon/
│   │   └── favicon.svg               # Editorial DBK monogram favicon
│   ├── images/
│   │   ├── cybertrace-india-preview.png
│   │   └── profile-placeholder.svg   # Replaceable editorial portrait slot
│   ├── .nojekyll
│   ├── favicon.svg
│   └── resume.pdf                    # Dedicated resume download path
├── src/
│   ├── assets/
│   ├── components/                   # Reusable UI components (Navbar, ResumeButton, Portrait, Specimen, Placeholder)
│   ├── data/                         # Structured portfolio content (profile, projects, skills, tools, platforms)
│   ├── hooks/                        # Custom React hooks (useActiveSection, useGitHubRepos, useRevealOnScroll)
│   ├── sections/                     # Page sections (Hero, About, Skills, Tools, Projects, Experience, Education, Platforms, GitHubRepos, Contact, Footer)
│   ├── services/                     # API & asset availability services (githubApi, resumeService)
│   ├── styles/                       # Design tokens & global styles
│   ├── App.jsx
│   └── main.jsx
├── index.html                        # SEO, Open Graph, Twitter Card & JSON-LD metadata
├── package.json
└── vite.config.js                    # Configured with base: './' for GitHub Pages
```

---

## Updating Content & Assets

- **Replace Resume PDF:** Replace `public/resume.pdf` with your latest resume file. If `public/resume.pdf` is temporarily removed, `ResumeButton` detects the missing PDF and opens a clean fallback notice directing visitors to email you instead of triggering a broken 404 download.
- **Add Profile Photograph:** Place your photograph at `public/images/profile-photo.jpg` (recommended 4:5 portrait ratio) and update `portraitPath` in `src/data/profile.js` to `'./images/profile-photo.jpg'`. If missing, it falls back automatically to `profile-placeholder.svg`.
- **Add or Update Projects:** Edit `src/data/projects.js`. Keep `features[].status` strictly aligned with inspected code (`'implemented'`, `'in-development'`, or `'planned'`) and set `previewType: 'placeholder'` whenever screenshots are unavailable.
- **Update Internship Milestones:** Edit `profile.internship.timeline` in `src/data/profile.js` to add verified internship dates, deliverables, or certifications.
- **Update Skills, Tools, or Platforms:** Edit `src/data/skills.js`, `src/data/tools.js`, or `src/data/platforms.js`.

---

## Local Development

```bash
# 1. Install dependencies
npm install

# 2. Start local Vite development server
npm run dev

# 3. Build optimized production bundle (outputs to dist/)
npm run build

# 4. Preview production build locally
npm run preview
```

---

## Deploying to GitHub Pages

Because `vite.config.js` sets `base: './'` and `public/.nojekyll` is included, the built site works cleanly both on a root user site (`https://dhanshrikudekar439-png.github.io/`) and on a project subpath (`https://dhanshrikudekar439-png.github.io/<repo-name>/`).

### Option 1 — Automatic CI/CD via GitHub Actions (Recommended)

1. Push this repository to GitHub on the `main` branch.
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The included [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) workflow automatically runs `npm ci`, `npm run build`, and deploys `./dist` to GitHub Pages on every push to `main`.

### Option 2 — Manual Static Upload

1. Run `npm run build` locally to generate the `dist/` folder (or upload the pre-built `portfolio-static/` directory).
2. Upload the contents of `dist/` (`index.html`, `.nojekyll`, `resume.pdf`, `favicon/`, `images/`, `assets/`) to your GitHub Pages branch (`main` or `gh-pages`).
3. Enable **Settings → Pages → Deploy from a branch**.
````

## `src/main.jsx`

```jsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import './styles/tokens.css';
import './styles/global.css';
import App from './App';

createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## `src/App.jsx`

```jsx
import React from 'react';
import { Navbar } from './components/Navbar';
import { Hero } from './sections/Hero';
import { About } from './sections/About';
import { Skills } from './sections/Skills';
import { Tools } from './sections/Tools';
import { Projects } from './sections/Projects';
import { Experience } from './sections/Experience';
import { Education } from './sections/Education';
import { Platforms } from './sections/Platforms';
import { GitHubRepos } from './sections/GitHubRepos';
import { Contact } from './sections/Contact';
import { Footer } from './sections/Footer';
import { useRevealOnScroll } from './hooks/useRevealOnScroll';

export function App() {
  useRevealOnScroll();

  return (
    <>
      <a href="#main-content" className="skip-link">
        Skip to main content
      </a>
      <Navbar />
      <main id="main-content">
        <Hero />
        <div className="reveal">
          <About />
        </div>
        <div className="reveal">
          <Skills />
        </div>
        <div className="reveal">
          <Tools />
        </div>
        <div className="reveal">
          <Projects />
        </div>
        <div className="reveal">
          <Experience />
        </div>
        <div className="reveal">
          <Education />
        </div>
        <div className="reveal">
          <Platforms />
        </div>
        <div className="reveal">
          <GitHubRepos />
        </div>
        <div className="reveal">
          <Contact />
        </div>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

## `src/styles/tokens.css`

```css
:root {
  /* Core Editorial Palette */
  --bg-canvas: #F3F0E9;
  --bg-paper: #FAF8F4;
  --bg-subtle: #EAE5DA;
  --ink-primary: #252B29;
  --ink-secondary: #48504D;
  --ink-muted: #5C6561;

  --sage: #718477;
  --sage-deep: #43574A;
  --sage-tint: #E7EEE9;

  --brown: #A4775C;
  --brown-deep: #7A523B;
  --brown-tint: #F4EAE3;

  --border-grey: #D7D1C5;
  --border-strong: #B9B1A3;

  /* Typography */
  --font-sans: 'Manrope', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono: 'IBM Plex Mono', ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;

  /* Layout & Rhythm */
  --container-max: 1180px;
  --header-height: 68px;
  --radius-xs: 2px;
  --radius-sm: 4px;

  /* Elevation */
  --shadow-subtle: 0 1px 2px rgba(37, 43, 41, 0.04);
  --shadow-hover: 0 6px 20px rgba(37, 43, 41, 0.06);

  /* Motion */
  --ease-editorial: cubic-bezier(0.22, 1, 0.36, 1);
}
```

## `src/styles/global.css`

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: calc(var(--header-height) + 20px);
  background-color: var(--bg-canvas);
  color: var(--ink-primary);
  font-family: var(--font-sans);
  overflow-x: clip;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  margin: 0;
  background-color: var(--bg-canvas);
  color: var(--ink-primary);
  font-size: 16px;
  line-height: 1.65;
  overflow-x: clip;
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
}

button {
  font-family: inherit;
}

:focus-visible {
  outline: 2px solid var(--brown);
  outline-offset: 3px;
}

.skip-link {
  position: absolute;
  left: -9999px;
  top: 0;
  z-index: 1000;
  background: var(--ink-primary);
  color: var(--bg-canvas);
  padding: 10px 16px;
  font-family: var(--font-mono);
  font-size: 0.85rem;
  text-decoration: none;
}

.skip-link:focus {
  left: 16px;
  top: 16px;
}

.container {
  width: 100%;
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 20px;
}

@media (min-width: 768px) {
  .container {
    padding: 0 32px;
  }
}

.section {
  padding: 72px 0;
  border-top: 1px solid var(--border-grey);
}

@media (min-width: 960px) {
  .section {
    padding: 92px 0;
  }
}

.section-header {
  display: grid;
  gap: 14px;
  margin-bottom: 40px;
}

@media (min-width: 900px) {
  .section-header {
    grid-template-columns: 240px 1fr;
    gap: 32px;
    align-items: start;
    margin-bottom: 48px;
  }
}

.section-index {
  font-family: var(--font-mono);
  font-size: 0.78rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--brown-deep);
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding-top: 6px;
}

.section-index::before {
  content: '';
  width: 18px;
  height: 1px;
  background-color: var(--brown);
}

.section-title {
  margin: 0;
  font-size: clamp(1.75rem, 2.8vw, 2.35rem);
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.18;
  color: var(--ink-primary);
}

.section-lead {
  margin: 10px 0 0;
  max-width: 66ch;
  color: var(--ink-secondary);
  font-size: 1.02rem;
}

.mono {
  font-family: var(--font-mono);
}

/* Editorial Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 11px 18px;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: -0.01em;
  border-radius: var(--radius-xs);
  border: 1px solid transparent;
  text-decoration: none;
  cursor: pointer;
  transition:
    background-color 180ms var(--ease-editorial),
    border-color 180ms var(--ease-editorial),
    color 180ms var(--ease-editorial),
    transform 180ms var(--ease-editorial);
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background-color: var(--ink-primary);
  color: var(--bg-canvas);
  border-color: var(--ink-primary);
}

.btn-primary:hover {
  background-color: #343C39;
  border-color: #343C39;
}

.btn-secondary {
  background-color: var(--bg-paper);
  color: var(--ink-primary);
  border-color: var(--border-strong);
}

.btn-secondary:hover {
  background-color: var(--bg-subtle);
  border-color: var(--ink-primary);
}

.btn-accent {
  background-color: transparent;
  color: var(--brown-deep);
  border-color: var(--brown);
}

.btn-accent:hover {
  background-color: var(--brown-tint);
}

.btn-ghost {
  background-color: transparent;
  color: var(--ink-primary);
  border-color: var(--border-grey);
}

.btn-ghost:hover {
  border-color: var(--ink-primary);
  background-color: var(--bg-paper);
}

/* Badges & Tags */
.tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 9px;
  font-family: var(--font-mono);
  font-size: 0.74rem;
  font-weight: 500;
  letter-spacing: 0.03em;
  border-radius: var(--radius-xs);
  border: 1px solid var(--border-grey);
  background-color: var(--bg-paper);
  color: var(--ink-secondary);
}

.tag-sage {
  background-color: var(--sage-tint);
  border-color: var(--sage);
  color: var(--sage-deep);
}

.tag-brown {
  background-color: var(--brown-tint);
  border-color: var(--brown);
  color: var(--brown-deep);
}

.tag-neutral {
  background-color: var(--bg-subtle);
  border-color: var(--border-grey);
  color: var(--ink-secondary);
}

/* Surface Cards */
.editorial-card {
  background-color: var(--bg-paper);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  box-shadow: var(--shadow-subtle);
  transition:
    border-color 200ms var(--ease-editorial),
    box-shadow 200ms var(--ease-editorial);
}

.editorial-card:hover {
  border-color: var(--border-strong);
  box-shadow: var(--shadow-hover);
}

/* Restrained Reveal Motion */
.reveal {
  opacity: 0;
  transform: translateY(10px);
  transition:
    opacity 450ms var(--ease-editorial),
    transform 450ms var(--ease-editorial);
}

.reveal.is-visible {
  opacity: 1;
  transform: none;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  .reveal {
    opacity: 1;
    transform: none;
    transition: none;
  }

  .btn:hover {
    transform: none;
  }
}
```

## `src/data/profile.js`

```js
export const profile = {
  fullName: 'Dhanashri Bhaguji Kudekar',
  firstName: 'DHANASHRI',
  lastName: 'BHAGUJI KUDEKAR',
  shortName: 'Dhanashri Kudekar',
  monogram: 'DBK',
  professionalTitle:
    'Cybersecurity Student | Digital Forensics | Security Operations | Python & Linux',
  heroSubtitle: 'Cybersecurity & Digital Forensics Student',
  tagline:
    'Understanding Digital Evidence. Exploring Cybersecurity. Building Practical Solutions.',
  introduction:
    'I am a Cyber and Digital Science student interested in cybersecurity, digital forensics, security operations, and ethical security research. I enjoy working with Linux environments, exploring security tools, analyzing digital evidence, and developing practical Python-based projects. I am continuously improving my technical knowledge through academic practicals, hands-on learning, and independent projects.',
  location: 'Maharashtra, India',
  email: 'dhanshrikudekar439@gmail.com',
  githubUsername: 'dhanshrikudekar439-png',
  githubUrl: 'https://github.com/dhanshrikudekar439-png/',
  linkedinUrl: 'https://www.linkedin.com/in/dhanshri-kudekar/',
  // Replace public/resume.pdf with your final PDF anytime.
  resumePath: './resume.pdf',
  resumeFileName: 'Dhanashri_Bhaguji_Kudekar_Resume.pdf',
  // To use your real photograph, place it in public/images/ (e.g. profile-photo.jpg)
  // and update portraitPath to './images/profile-photo.jpg'.
  portraitPath: './images/profile-placeholder.svg',
  portraitFallbackPath: './images/profile-placeholder.svg',
  portraitAlt: 'Portrait placeholder frame for Dhanashri Bhaguji Kudekar',
  education: {
    program: 'SY – Second Year Cyber and Digital Science',
    institution: 'MIT Arts, Commerce & Science College (MIT ACSC), Alandi',
    cgpa: '8.18',
    location: 'Alandi, Pune, Maharashtra, India',
    timeline: [
      {
        stage: 'First Year (FY) · Foundation',
        title: 'B.Sc. Cyber and Digital Science — Core Foundations',
        institution: 'MIT Arts, Commerce & Science College (MIT ACSC), Alandi',
        detail:
          'Built core grounding in C programming, mathematical reasoning, foundational computer science, and introductory Linux usage.',
      },
      {
        stage: 'Second Year (SY · Current) · CGPA 8.18',
        title: 'SY – Second Year Cyber and Digital Science',
        institution: 'MIT Arts, Commerce & Science College (MIT ACSC), Alandi',
        detail:
          'Studying cybersecurity fundamentals, networking concepts, digital forensics workflows, Python development, and database fundamentals alongside practical lab sessions.',
      },
      {
        stage: 'Ongoing · Independent Practical Study',
        title: 'Linux Security Environments & Local Prototype Development',
        institution: 'Kali Linux & Ubuntu Labs · CyberTrace India',
        detail:
          'Translating classroom concepts into reproducible Python prototypes, structured log inspection exercises, and TryHackMe / Hack The Box lab study.',
      },
    ],
  },
  internship: {
    organization: 'Zplus Cyber Secure Technologies',
    role: 'Cybersecurity Intern',
    programTitle: 'Cybersecurity Internship',
    context: 'Industry Internship Exposure',
    timeline: [
      {
        phase: 'Organization & Role',
        title: 'Zplus Cyber Secure Technologies — Cybersecurity Intern',
        description:
          'Engaged in a Cybersecurity Internship focused on structured workplace observation and practical cybersecurity learning.',
      },
      {
        phase: 'Learning Experience',
        title: 'Connecting Academic Theory with Security Practices',
        description:
          'Bridging Second Year Cyber and Digital Science coursework—networking, Linux fundamentals, and security concepts—with real-world organizational workflows.',
      },
      {
        phase: 'Technical Exposure',
        title: 'Security Operations & Structured Documentation Habits',
        description:
          'Observing foundational security operations concepts, Linux command-line workflows, and clear technical documentation standards without overstating responsibilities.',
      },
      {
        phase: 'Future Achievements (Editable Placeholder)',
        title: 'Verified Internship Dates, Tasks & Milestones',
        description:
          'Reserved slot in src/data/profile.js for verified internship dates, documented project deliverables, mentor feedback, and earned credentials as they are finalized.',
        isPlaceholder: true,
      },
    ],
  },
  learningInterests: [
    'Digital Forensics',
    'Cybercrime Investigation',
    'Security Operations',
    'Ethical Hacking',
    'Network Security',
    'Web Security Fundamentals',
    'Incident Response',
    'Evidence Analysis',
    'Linux System Administration',
    'Vulnerability Assessment Fundamentals',
  ],
};
```

## `src/data/projects.js`

```js
// Adding a new project: append an object following this schema.
// Feature statuses MUST reflect verified source code only:
// 'implemented' | 'in-development' | 'planned'
// Set previewType: 'image' when a real preview image exists, or 'placeholder' when unavailable.

export const featuredProjects = [
  {
    id: 'cybertrace-india',
    number: '01',
    name: 'CyberTrace India',
    subtitle: 'Digital Evidence Correlation & Investigation Platform',
    description:
      'A Python-based digital forensics project developed as a local prototype on Kali Linux.',
    statusLabel: 'Local Prototype · Kali Linux',
    statusTone: 'sage',
    environment: 'Kali Linux (Local Prototype)',
    repoUrl: null,
    repoStatusLabel: 'Local Prototype — GitHub Repository Pending Upload',
    previewType: 'image',
    screenshot: './images/cybertrace-india-preview.png',
    screenshotAlt:
      'CyberTrace India Streamlit prototype interface preview displaying sample CSV evidence quality checks, SHA-256 file hash verification, duplicate detection, and timeline correlation.',
    screenshotCaption:
      'Prototype interface preview illustrating the local Streamlit workflow with fictional CSV sample evidence and deterministic SHA-256 verification.',
    problemStatement:
      'Raw CSV evidence exports often contain malformed fields, duplicate rows, inconsistent timestamps, and unverified input files. Manual spreadsheet checks are error-prone and lack repeatable hash verification or manifest reporting.',
    objectives: [
      'Analyze authorized and fictional CSV evidence datasets reproducibly in a local Kali Linux environment.',
      'Compute and verify deterministic SHA-256 hashes before and after processing to track input integrity.',
      'Detect duplicate records, flag data-quality anomalies, and correlate entries using shared identifiers.',
      'Assemble chronological event timelines and export structured evidence reports with manifest hashes.',
    ],
    architecture: {
      summary:
        'Layered local Streamlit application running on Kali Linux using Python standard cryptographic hashing (SHA-256) and tabular CSV processing.',
      stages: [
        { step: '01', label: 'Ingest', detail: 'Authorized / fictional CSV datasets' },
        { step: '02', label: 'Hash & Audit', detail: 'SHA-256 digest & quality checks' },
        { step: '03', label: 'Correlate', detail: 'Identifier matching & UTC timeline' },
        { step: '04', label: 'Report', detail: 'Evidence summary & manifest hash' },
      ],
    },
    developmentJourney:
      'Built as an iterative Python and Streamlit prototype on Kali Linux. Development began with CSV schema validation and data-quality diagnostics, progressed to deterministic SHA-256 hashing and duplicate detection, and expanded into identifier-based record correlation, chronological timeline ordering, and exportable manifest summaries.',
    technologies: ['Python', 'Streamlit', 'Kali Linux', 'CSV', 'SHA-256'],
    capabilitiesHeading: 'Prototype Features (Local Kali Linux Prototype)',
    features: [
      {
        name: 'Authorized & Fictional CSV Evidence Analysis',
        status: 'implemented',
        detail: 'Ingests structured CSV datasets prepared for academic or fictional case review.',
      },
      {
        name: 'Digital Evidence Correlation',
        status: 'implemented',
        detail: 'Cross-references related rows across imported CSV evidence tables.',
      },
      {
        name: 'SHA-256 Hash Generation',
        status: 'implemented',
        detail: 'Computes deterministic SHA-256 cryptographic digests for loaded evidence inputs.',
      },
      {
        name: 'Hash Verification',
        status: 'implemented',
        detail: 'Compares computed file digests against reference hashes to detect modification.',
      },
      {
        name: 'Evidence Identification',
        status: 'implemented',
        detail: 'Tags and catalogs loaded evidence records with consistent reference IDs.',
      },
      {
        name: 'Duplicate Detection',
        status: 'implemented',
        detail: 'Flags duplicate rows and repeated entries across ingested CSV files.',
      },
      {
        name: 'Timeline Analysis',
        status: 'implemented',
        detail: 'Orders timestamped CSV events chronologically for sequence review.',
      },
      {
        name: 'Identifier-Based Record Correlation',
        status: 'implemented',
        detail: 'Matches shared identifiers across distinct tables to surface record links.',
      },
      {
        name: 'Data Quality Analysis',
        status: 'implemented',
        detail: 'Reports missing fields, formatting warnings, and schema completeness metrics.',
      },
      {
        name: 'Evidence Reporting',
        status: 'implemented',
        detail: 'Generates structured investigation summaries from verified sample datasets.',
      },
      {
        name: 'Manifest Hash Generation',
        status: 'implemented',
        detail: 'Produces summary manifest hashes covering exported report artifacts.',
      },
    ],
    scopeDisclaimer:
      'Scope Boundary: CyberTrace India is an academic local prototype built for structured CSV correlation and SHA-256 verification exercises. It does not perform certified forensic disk imaging, tamper-proof legal chain-of-custody enforcement, or unauthorized device-data extraction.',
  },
  {
    id: 'dfir-toolkit',
    number: '02',
    name: 'DFIR Toolkit',
    subtitle: 'Digital Forensics & Incident Response Toolkit',
    description:
      'A digital forensics toolkit focused on evidence investigation and forensic workflow management.',
    statusLabel: 'Planned Architecture · Source Unpublished',
    statusTone: 'brown',
    environment: 'Python · Flask · SQLite · Kali Linux',
    repoUrl: null,
    repoStatusLabel: 'Source Code Not Yet Published — All Modules Labeled Planned',
    previewType: 'placeholder',
    placeholderMeta: {
      title: 'Screenshot Unavailable — Neutral Architectural Placeholder',
      subtitle:
        'Application source code for DFIR Toolkit is not published in this repository yet. Rather than showing a fabricated screenshot, this neutral placeholder documents the planned Flask + SQLite module layout.',
      stack: 'Python · Flask · SQLite · HTML · CSS · JavaScript · Kali Linux',
      modulesCount: '7 Proposed Modules (Status: Planned)',
    },
    problemStatement:
      'Early-stage digital forensics learners often juggle disconnected command-line scripts without a unified local workspace to organize case items, hash digests, metadata outputs, and timeline notes consistently.',
    objectives: [
      'Unify common student DFIR workflow tasks inside a lightweight local Flask web interface.',
      'Persist case metadata, hash records, and analyst notes cleanly using an embedded SQLite database.',
      'Standardize static inspection steps—from hash verification and metadata checks to log review.',
      'Export concise, structured forensic workflow summaries for academic documentation.',
    ],
    architecture: {
      summary:
        'Proposed local Flask web application backed by SQLite storage and vanilla HTML/CSS/JavaScript templates, targeted for execution on Kali Linux.',
      stages: [
        { step: '01', label: 'UI Layer', detail: 'HTML, CSS & JavaScript workspace' },
        { step: '02', label: 'App Routes', detail: 'Python Flask modular blueprints' },
        { step: '03', label: 'Persistence', detail: 'SQLite case & evidence tables' },
        { step: '04', label: 'Runtime', detail: 'Local Kali Linux environment' },
      ],
    },
    developmentJourney:
      'Currently scoped around a Python, Flask, SQLite, HTML/CSS/JavaScript architecture for Kali Linux. Because the source code has not yet been inspected or published publicly, every proposed module below is explicitly marked Planned rather than completed functionality.',
    technologies: ['Python', 'Flask', 'SQLite', 'HTML', 'CSS', 'JavaScript', 'Kali Linux'],
    capabilitiesHeading: 'Proposed Modules (Source-Verified Status)',
    features: [
      {
        name: 'File Hash Verification',
        status: 'planned',
        detail: 'SHA-256, SHA-1, and MD5 digest computation and comparison workflow.',
      },
      {
        name: 'Metadata Extraction',
        status: 'planned',
        detail: 'Structured extraction and display of document and media file metadata.',
      },
      {
        name: 'Log Analysis',
        status: 'planned',
        detail: 'Filtering and reviewing Linux authentication and system log entries.',
      },
      {
        name: 'Evidence Management',
        status: 'planned',
        detail: 'SQLite-backed tracking for case items, digests, and analyst notes.',
      },
      {
        name: 'Timeline Analysis',
        status: 'planned',
        detail: 'Chronological alignment of timestamped events across artifacts.',
      },
      {
        name: 'Suspicious-File Analysis',
        status: 'planned',
        detail: 'Basic static triage checks such as file signatures and extension inspection.',
      },
      {
        name: 'Forensic Report Generation',
        status: 'planned',
        detail: 'Generating structured case summaries containing recorded hashes and notes.',
      },
    ],
    scopeDisclaimer:
      'Verification Note: Per strict source-verification standards, because DFIR Toolkit source code is not present in this workspace or published on GitHub, all seven proposed modules are marked Planned and no fake application screenshot is displayed.',
  },
];
```

## `src/data/skills.js`

```js
export const skillCategories = [
  {
    id: 'cybersecurity',
    index: '01',
    title: 'Cybersecurity',
    summary: 'Defensive fundamentals, network & web security basics, and security operations concepts.',
    items: [
      'Cybersecurity Fundamentals',
      'Information Security Basics',
      'Network Security Fundamentals',
      'Web Security Fundamentals',
      'Vulnerability Assessment Fundamentals',
      'Ethical Hacking Fundamentals',
      'Incident Response Basics',
      'Security Monitoring Fundamentals',
      'OWASP Security Concepts',
    ],
  },
  {
    id: 'digital-forensics',
    index: '02',
    title: 'Digital Forensics',
    summary: 'Artifact inspection concepts, cryptographic hashing, timeline ordering, and documentation.',
    items: [
      'Digital Evidence Analysis',
      'File Hash Verification',
      'SHA-256, SHA-1, MD5',
      'Metadata Extraction',
      'Timeline Analysis',
      'Log Analysis',
      'Evidence Management',
      'Chain-of-Custody Concepts',
      'Forensic Documentation',
    ],
  },
  {
    id: 'operating-systems',
    index: '03',
    title: 'Operating Systems',
    summary: 'Hands-on familiarity with Linux distributions and shell workflows.',
    items: ['Kali Linux', 'Ubuntu', 'Linux', 'Bash Shell'],
  },
  {
    id: 'programming',
    index: '04',
    title: 'Programming',
    summary: 'Developing forensic prototypes, coursework programs, queries, and shell scripts.',
    items: ['Python', 'C', 'SQL', 'Bash Scripting'],
  },
  {
    id: 'web-development',
    index: '05',
    title: 'Web Development',
    summary: 'Building structured web interfaces and lightweight local application backends.',
    items: ['HTML', 'CSS', 'JavaScript', 'React', 'Flask', 'REST API Fundamentals'],
  },
  {
    id: 'networking',
    index: '06',
    title: 'Networking',
    summary: 'Core protocol concepts, traffic observation, and foundational security investigation.',
    items: [
      'TCP/IP Fundamentals',
      'DNS Fundamentals',
      'Network Traffic Analysis',
      'Log Analysis',
      'Basic Security Investigation',
    ],
  },
  {
    id: 'academic-skills',
    index: '07',
    title: 'Academic Skills',
    summary: 'Quantitative reasoning and analytical habits supporting Cyber & Digital Science study.',
    items: ['Mathematics', 'Logical Reasoning', 'Analytical Thinking', 'Problem Solving'],
  },
];
```

## `src/data/tools.js`

```js
export const toolCategories = [
  {
    id: 'security-tools',
    title: 'Security Tools',
    subtitle: 'Tools studied and explored in coursework, defensive practice, and controlled labs.',
    tools: [
      {
        name: 'Nmap',
        iconKey: 'nmap',
        context: 'Studied in Labs',
        focus: 'Host discovery, port enumeration, and service fingerprinting basics.',
      },
      {
        name: 'Wireshark',
        iconKey: 'wireshark',
        context: 'Studied & Explored',
        focus: 'Packet capture inspection and TCP/IP & DNS protocol analysis.',
      },
      {
        name: 'Burp Suite',
        iconKey: 'burpsuite',
        context: 'Studied in Web Labs',
        focus: 'HTTP request inspection and OWASP web security fundamentals.',
      },
      {
        name: 'Metasploit',
        iconKey: 'metasploit',
        context: 'Explored in Labs',
        focus: 'Understanding vulnerability verification concepts in isolated practice labs.',
      },
    ],
  },
  {
    id: 'forensics-tools',
    title: 'Forensics Tools',
    subtitle: 'Digital forensics tools studied and explored for artifact inspection and evidence review.',
    tools: [
      {
        name: 'Autopsy',
        iconKey: 'autopsy',
        context: 'Studied & Explored',
        focus: 'Case organization, file browsing, and artifact review workflows.',
      },
      {
        name: 'The Sleuth Kit',
        iconKey: 'sleuthkit',
        context: 'Studied (CLI)',
        focus: 'File system structure concepts and command-line artifact examination.',
      },
      {
        name: 'FTK Imager',
        iconKey: 'ftkimager',
        context: 'Studied in Coursework',
        focus: 'Understanding evidence previewing and cryptographic hash verification concepts.',
      },
      {
        name: 'Volatility',
        iconKey: 'volatility',
        context: 'Explored (Memory)',
        focus: 'Learning volatile memory artifact concepts and process inspection basics.',
      },
      {
        name: 'ExifTool',
        iconKey: 'exiftool',
        context: 'Used & Explored',
        focus: 'Inspecting embedded metadata across sample documents and image files.',
      },
    ],
  },
  {
    id: 'development-tools',
    title: 'Development',
    subtitle: 'Languages, environments, frameworks, and version control used in projects and coursework.',
    tools: [
      {
        name: 'Python',
        iconKey: 'python',
        context: 'Used in Projects',
        focus: 'Primary language for forensic prototypes, CSV correlation, and SHA-256 hashing.',
      },
      {
        name: 'C',
        iconKey: 'c',
        context: 'Academic Coursework',
        focus: 'Structured programming fundamentals, memory concepts, and algorithmic logic.',
      },
      {
        name: 'Bash',
        iconKey: 'bash',
        context: 'Used in Linux Practice',
        focus: 'Shell scripting, file inspection pipelines, and command-line tasks.',
      },
      {
        name: 'Kali Linux',
        iconKey: 'kalilinux',
        context: 'Used in Prototypes',
        focus: 'Primary Linux environment for CyberTrace India and security tool practice.',
      },
      {
        name: 'Ubuntu',
        iconKey: 'ubuntu',
        context: 'Used & Explored',
        focus: 'General Linux administration practice and local development setup.',
      },
      {
        name: 'SQLite',
        iconKey: 'sqlite',
        context: 'Used in Design',
        focus: 'Lightweight relational persistence for planned local DFIR workflows.',
      },
      {
        name: 'Flask',
        iconKey: 'flask',
        context: 'Explored for Projects',
        focus: 'Python web routing and templates planned for DFIR Toolkit.',
      },
      {
        name: 'React',
        iconKey: 'react',
        context: 'Used in Frontend',
        focus: 'Component-driven frontend architecture and responsive user interfaces.',
      },
      {
        name: 'Git',
        iconKey: 'git',
        context: 'Used for Versioning',
        focus: 'Tracking source changes and maintaining organized project history.',
      },
      {
        name: 'GitHub',
        iconKey: 'github',
        context: 'Used for Publishing',
        focus: 'Hosting public repositories, documentation, and portfolio deployment.',
      },
    ],
  },
];
```

## `src/data/platforms.js`

```js
export const platforms = [
  {
    id: 'github',
    name: 'GitHub',
    handle: '@dhanshrikudekar439-png',
    url: 'https://github.com/dhanshrikudekar439-png/',
    category: 'Code & Projects',
    description: 'Public source repositories, Python learning prototypes, and portfolio code.',
    iconKey: 'github',
  },
  {
    id: 'hackthebox',
    name: 'Hack The Box',
    handle: 'HTB Learner Profile',
    url: 'https://profile.hackthebox.com/profile/01a26ba8-ec5e-74c4-8512-3e0eb3d863f5',
    category: 'Practical Labs',
    description: 'Public Hack The Box profile for hands-on cybersecurity lab exploration.',
    iconKey: 'hackthebox',
  },
  {
    id: 'tryhackme',
    name: 'TryHackMe',
    handle: '@dhanshrikudekar4',
    url: 'https://tryhackme.com/p/dhanshrikudekar4',
    category: 'Guided Learning',
    description: 'Public TryHackMe profile for SOC, Linux, and security fundamentals paths.',
    iconKey: 'tryhackme',
  },
  {
    id: 'hackerone',
    name: 'HackerOne',
    handle: '@dhanashri_k',
    url: 'https://hackerone.com/dhanashri_k',
    category: 'Security Research',
    description: 'Public HackerOne profile exploring responsible vulnerability research.',
    iconKey: 'hackerone',
  },
  {
    id: 'bugcrowd',
    name: 'Bugcrowd',
    handle: '@dhanshrikudekar',
    url: 'https://bugcrowd.com/h/dhanshrikudekar',
    category: 'Security Research',
    description: 'Public Bugcrowd researcher profile for web and security fundamentals.',
    iconKey: 'bugcrowd',
  },
  {
    id: 'linkedin',
    name: 'LinkedIn',
    handle: '/in/dhanshri-kudekar',
    url: 'https://www.linkedin.com/in/dhanshri-kudekar/',
    category: 'Professional Network',
    description: 'Academic background, internship updates, and professional connections.',
    iconKey: 'linkedin',
  },
  {
    id: 'instagram',
    name: 'Instagram',
    handle: '@dhanshri___24',
    url: 'https://www.instagram.com/dhanshri___24/',
    category: 'Social Profile',
    description: 'Personal public profile link.',
    iconKey: 'instagram',
  },
];
```

## `src/services/githubApi.js`

```js
const GITHUB_API_BASE = 'https://api.github.com';

/**
 * Fetches public GitHub user metadata and public repositories sorted by last update.
 * Uses only live GitHub REST API data with zero fabricated fallback metrics.
 */
export async function fetchGitHubPortfolioData(username, signal) {
  const headers = {
    Accept: 'application/vnd.github+json',
  };

  const [userResponse, reposResponse] = await Promise.all([
    fetch(`${GITHUB_API_BASE}/users/${encodeURIComponent(username)}`, {
      headers,
      cache: 'no-store',
      signal,
    }),
    fetch(
      `${GITHUB_API_BASE}/users/${encodeURIComponent(username)}/repos?sort=updated&per_page=100`,
      {
        headers,
        cache: 'no-store',
        signal,
      }
    ),
  ]);

  if (!userResponse.ok || !reposResponse.ok) {
    const failing = !reposResponse.ok ? reposResponse : userResponse;
    if (failing.status === 403 || failing.status === 429) {
      throw new Error(
        'GitHub API rate limit reached for this IP address. Please wait a moment or visit the GitHub profile directly.'
      );
    }
    throw new Error(`Unable to fetch GitHub repositories (HTTP ${failing.status}).`);
  }

  const [user, repos] = await Promise.all([userResponse.json(), reposResponse.json()]);

  return {
    user,
    repos: Array.isArray(repos) ? repos : [],
  };
}
```

## `src/services/resumeService.js`

```js
/**
 * Checks whether the configured resume PDF actually exists and resolves to a PDF document.
 * Prevents broken 404 downloads when the user deploys before adding their real PDF.
 */
export async function verifyResumeAvailability(resumeUrl) {
  try {
    const response = await fetch(resumeUrl, { method: 'HEAD' });
    if (!response.ok) {
      return { available: false, reason: `HTTP ${response.status}` };
    }

    const contentType = (response.headers.get('content-type') || '').toLowerCase();
    // Vite dev server returns text/html for missing static files instead of 404 (SPA fallback)
    if (contentType && contentType.includes('text/html')) {
      return { available: false, reason: 'File not found (HTML fallback)' };
    }

    return { available: true };
  } catch (err) {
    return {
      available: false,
      reason: err instanceof Error ? err.message : 'Unable to reach resume file',
    };
  }
}
```

## `src/hooks/useActiveSection.js`

```js
import { useEffect, useState } from 'react';

/**
 * Tracks which primary navigation section is currently active in the viewport.
 * Maps sub-sections (e.g. tools -> skills, education -> experience, repositories -> platforms)
 * cleanly to the 7 primary navigation destinations.
 */
const SECTION_TO_NAV = {
  home: 'home',
  about: 'about',
  skills: 'skills',
  tools: 'skills',
  projects: 'projects',
  experience: 'experience',
  education: 'experience',
  platforms: 'platforms',
  repositories: 'platforms',
  contact: 'contact',
};

export function useActiveSection() {
  const [activeNavId, setActiveNavId] = useState('home');

  useEffect(() => {
    const sectionIds = Object.keys(SECTION_TO_NAV);
    const elements = sectionIds
      .map((id) => document.getElementById(id))
      .filter(Boolean);

    if (elements.length === 0) return undefined;

    const updateFromScroll = () => {
      const scrollMarker = window.scrollY + 140;

      // If near the bottom of the page, highlight Contact cleanly
      if (
        window.innerHeight + window.scrollY >=
        document.documentElement.scrollHeight - 40
      ) {
        setActiveNavId('contact');
        return;
      }

      let currentSection = 'home';
      for (const el of elements) {
        if (el.offsetTop <= scrollMarker) {
          currentSection = el.id;
        }
      }

      setActiveNavId(SECTION_TO_NAV[currentSection] || 'home');
    };

    updateFromScroll();
    window.addEventListener('scroll', updateFromScroll, { passive: true });
    window.addEventListener('resize', updateFromScroll, { passive: true });

    return () => {
      window.removeEventListener('scroll', updateFromScroll);
      window.removeEventListener('resize', updateFromScroll);
    };
  }, []);

  return activeNavId;
}
```

## `src/hooks/useGitHubRepos.js`

```js
import { useState, useEffect, useCallback, useRef } from 'react';
import { fetchGitHubPortfolioData } from '../services/githubApi';

/**
 * Manages live GitHub API state with explicit loading, success, empty, and error states.
 */
export function useGitHubRepos(username) {
  const [user, setUser] = useState(null);
  const [repos, setRepos] = useState([]);
  const [status, setStatus] = useState('loading'); // 'loading' | 'success' | 'error'
  const [errorMessage, setErrorMessage] = useState('');
  const [lastSyncedAt, setLastSyncedAt] = useState(null);
  const abortRef = useRef(null);

  const loadRepositories = useCallback(async () => {
    if (abortRef.current) {
      abortRef.current.abort();
    }
    const controller = new AbortController();
    abortRef.current = controller;

    setStatus('loading');
    setErrorMessage('');

    try {
      const data = await fetchGitHubPortfolioData(username, controller.signal);
      setUser(data.user);
      setRepos(data.repos);
      setLastSyncedAt(new Date().toISOString());
      setStatus('success');
    } catch (err) {
      if (err && err.name === 'AbortError') return;
      setStatus('error');
      setErrorMessage(
        err instanceof Error
          ? err.message
          : 'Unable to load public repositories from GitHub right now.'
      );
    }
  }, [username]);

  useEffect(() => {
    loadRepositories();
    return () => {
      if (abortRef.current) {
        abortRef.current.abort();
      }
    };
  }, [loadRepositories]);

  return {
    user,
    repos,
    status,
    errorMessage,
    lastSyncedAt,
    retry: loadRepositories,
  };
}
```

## `src/hooks/useRevealOnScroll.js`

```js
import { useEffect } from 'react';

/**
 * Applies restrained intersection-based visibility transitions to `.reveal` wrappers.
 * Respects `prefers-reduced-motion` and falls back safely if IntersectionObserver is missing.
 */
export function useRevealOnScroll() {
  useEffect(() => {
    const sections = document.querySelectorAll('.reveal');
    const prefersReducedMotion =
      typeof window !== 'undefined' &&
      window.matchMedia &&
      window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    if (prefersReducedMotion || !('IntersectionObserver' in window)) {
      sections.forEach((el) => el.classList.add('is-visible'));
      return undefined;
    }

    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add('is-visible');
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.06, rootMargin: '0px 0px -24px 0px' }
    );

    sections.forEach((el) => observer.observe(el));
    return () => observer.disconnect();
  }, []);
}
```

## `src/components/Navbar.jsx`

```jsx
import React, { useState, useEffect } from 'react';
import { Menu, X } from 'lucide-react';
import { profile } from '../data/profile';
import { useActiveSection } from '../hooks/useActiveSection';
import { ResumeButton } from './ResumeButton';
import './Navbar.css';

const navLinks = [
  { id: 'home', href: '#home', label: 'Home' },
  { id: 'about', href: '#about', label: 'About' },
  { id: 'skills', href: '#skills', label: 'Skills' },
  { id: 'projects', href: '#projects', label: 'Projects' },
  { id: 'experience', href: '#experience', label: 'Experience' },
  { id: 'platforms', href: '#platforms', label: 'Profiles' },
  { id: 'contact', href: '#contact', label: 'Contact' },
];

export function Navbar() {
  const [menuOpen, setMenuOpen] = useState(false);
  const activeNavId = useActiveSection();

  useEffect(() => {
    const onKeyDown = (e) => {
      if (e.key === 'Escape') setMenuOpen(false);
    };
    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, []);

  return (
    <header className="site-header">
      <div className="container header-inner">
        <a href="#home" className="brand-link" aria-label="Dhanashri Bhaguji Kudekar — Home">
          <span className="brand-mark" aria-hidden="true">
            DK
          </span>
          <span className="brand-text">
            <span className="brand-name">{profile.shortName}</span>
            <span className="brand-role mono">CYBER &amp; DIGITAL SCIENCE</span>
          </span>
        </a>

        <nav className="desktop-nav" aria-label="Primary navigation">
          <ul className="nav-list">
            {navLinks.map((item) => {
              const isActive = activeNavId === item.id;
              return (
                <li key={item.href}>
                  <a
                    href={item.href}
                    className={`nav-link ${isActive ? 'is-active' : ''}`}
                    aria-current={isActive ? 'location' : undefined}
                  >
                    {item.label}
                  </a>
                </li>
              );
            })}
          </ul>
        </nav>

        <div className="header-actions">
          <ResumeButton
            label="Resume"
            iconSize={15}
            className="btn btn-secondary btn-sm header-resume-btn"
          />

          <button
            type="button"
            className="mobile-menu-toggle"
            aria-expanded={menuOpen}
            aria-controls="mobile-nav-drawer"
            aria-label={menuOpen ? 'Close navigation menu' : 'Open navigation menu'}
            onClick={() => setMenuOpen((prev) => !prev)}
          >
            {menuOpen ? <X size={20} /> : <Menu size={20} />}
          </button>
        </div>
      </div>

      {menuOpen ? (
        <nav id="mobile-nav-drawer" className="mobile-nav" aria-label="Mobile navigation">
          <div className="container">
            <ul className="mobile-nav-list">
              {navLinks.map((item) => {
                const isActive = activeNavId === item.id;
                return (
                  <li key={item.href}>
                    <a
                      href={item.href}
                      className={`mobile-nav-link ${isActive ? 'is-active' : ''}`}
                      aria-current={isActive ? 'location' : undefined}
                      onClick={() => setMenuOpen(false)}
                    >
                      <span>{item.label}</span>
                      {isActive ? <span className="mobile-active-dot mono">ACTIVE</span> : null}
                    </a>
                  </li>
                );
              })}
              <li className="mobile-nav-cta">
                <ResumeButton
                  label="Download Resume (PDF)"
                  iconSize={16}
                  className="btn btn-primary"
                  onAfterAction={() => setMenuOpen(false)}
                />
              </li>
            </ul>
          </div>
        </nav>
      ) : null}
    </header>
  );
}
```

## `src/components/Navbar.css`

```css
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: var(--bg-canvas);
  border-bottom: 1px solid var(--border-grey);
}

.header-inner {
  height: var(--header-height);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.brand-link {
  display: inline-flex;
  align-items: center;
  gap: 11px;
  text-decoration: none;
  flex-shrink: 0;
}

.brand-mark {
  width: 34px;
  height: 34px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--ink-primary);
  color: var(--bg-canvas);
  font-family: var(--font-mono);
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  border-radius: var(--radius-xs);
  border: 1px solid var(--ink-primary);
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.brand-name {
  font-size: 0.94rem;
  font-weight: 700;
  letter-spacing: -0.015em;
  color: var(--ink-primary);
}

.brand-role {
  font-size: 0.66rem;
  letter-spacing: 0.09em;
  color: var(--ink-muted);
  margin-top: 2px;
}

.desktop-nav {
  display: none;
}

.nav-list {
  display: flex;
  align-items: center;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: 4px;
}

.nav-link {
  position: relative;
  display: inline-flex;
  align-items: center;
  padding: 7px 11px;
  font-size: 0.87rem;
  font-weight: 500;
  color: var(--ink-secondary);
  text-decoration: none;
  border-radius: var(--radius-xs);
  transition: color 160ms ease, background-color 160ms ease;
}

.nav-link:hover {
  color: var(--ink-primary);
  background-color: var(--bg-subtle);
}

.nav-link.is-active {
  color: var(--ink-primary);
  font-weight: 600;
  background-color: var(--bg-paper);
}

.nav-link.is-active::after {
  content: '';
  position: absolute;
  left: 11px;
  right: 11px;
  bottom: 2px;
  height: 2px;
  background-color: var(--brown);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.btn-sm {
  padding: 7px 12px;
  font-size: 0.82rem;
}

.header-resume-btn {
  display: none;
}

.mobile-menu-toggle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 38px;
  height: 38px;
  border: 1px solid var(--border-grey);
  background-color: var(--bg-paper);
  color: var(--ink-primary);
  border-radius: var(--radius-xs);
  cursor: pointer;
}

.mobile-nav {
  border-top: 1px solid var(--border-grey);
  background-color: var(--bg-paper);
  padding: 14px 0 20px;
}

.mobile-nav-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 2px;
}

.mobile-nav-link {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 8px;
  text-decoration: none;
  font-size: 0.96rem;
  font-weight: 500;
  color: var(--ink-primary);
  border-bottom: 1px solid var(--bg-subtle);
  border-left: 2px solid transparent;
}

.mobile-nav-link.is-active {
  background-color: var(--bg-canvas);
  border-left-color: var(--brown);
  font-weight: 700;
}

.mobile-active-dot {
  font-size: 0.66rem;
  letter-spacing: 0.08em;
  color: var(--brown-deep);
}

.mobile-nav-cta {
  padding-top: 12px;
}

.mobile-nav-cta .btn {
  width: 100%;
}

@media (min-width: 980px) {
  .desktop-nav {
    display: block;
  }

  .header-resume-btn {
    display: inline-flex;
  }

  .mobile-menu-toggle,
  .mobile-nav {
    display: none;
  }
}
```

## `src/components/ProfilePortrait.jsx`

```jsx
import React, { useState } from 'react';
import { UserCheck, MapPin } from 'lucide-react';
import { profile } from '../data/profile';

export function ProfilePortrait() {
  const [imgSrc, setImgSrc] = useState(profile.portraitPath);

  const handleImageError = () => {
    if (imgSrc !== profile.portraitFallbackPath) {
      setImgSrc(profile.portraitFallbackPath);
    }
  };

  return (
    <div className="portrait-dossier editorial-card">
      <div className="portrait-frame">
        <img
          src={imgSrc}
          alt={profile.portraitAlt}
          onError={handleImageError}
          className="portrait-image"
        />
      </div>

      <div className="portrait-meta">
        <div className="portrait-badge mono">
          <UserCheck size={13} aria-hidden="true" />
          <span>CANDIDATE PROFILE</span>
        </div>
        <p className="portrait-name">{profile.fullName}</p>
        <p className="portrait-detail">{profile.education.program}</p>
        <p className="portrait-detail mono">MIT ACSC, Alandi · CGPA {profile.education.cgpa}</p>
        <div className="portrait-loc mono">
          <MapPin size={12} aria-hidden="true" />
          <span>{profile.location}</span>
        </div>
      </div>
    </div>
  );
}
```

## `src/components/EvidenceSpecimen.jsx`

```jsx
import React, { useState } from 'react';
import { FileCheck2, Clock, TerminalSquare, Network } from 'lucide-react';

const SPECIMEN_TABS = [
  {
    id: 'hash',
    label: 'Hash Integrity',
    icon: FileCheck2,
    caption: 'Illustrative SHA-256 verification workflow (fictional sample CSV dataset)',
  },
  {
    id: 'timeline',
    label: 'Timeline',
    icon: Clock,
    caption: 'Illustrative chronological UTC correlation across fictional CSV exports',
  },
  {
    id: 'logs',
    label: 'Auth Logs',
    icon: TerminalSquare,
    caption: 'Sample Linux /var/log/auth.log field structure inspection exercise',
  },
  {
    id: 'network',
    label: 'Network',
    icon: Network,
    caption: 'Illustrative TCP/IP & DNS packet metadata review structure',
  },
];

export function EvidenceSpecimen() {
  const [activeTab, setActiveTab] = useState('hash');

  return (
    <aside
      className="specimen-frame"
      aria-label="Technical specimen illustrating digital evidence hash verification, timeline correlation, security logs, and network inspection"
    >
      <div className="specimen-topbar">
        <div className="specimen-title-row">
          <span className="specimen-dot" aria-hidden="true" />
          <span className="mono specimen-doc-id">SPECIMEN // DIGITAL EVIDENCE</span>
        </div>
        <span className="mono specimen-env-pill">KALI LINUX · SAMPLE</span>
      </div>

      <div className="specimen-tabs" role="tablist" aria-label="Evidence specimen views">
        {SPECIMEN_TABS.map((tab) => {
          const Icon = tab.icon;
          const isSelected = activeTab === tab.id;
          return (
            <button
              key={tab.id}
              type="button"
              role="tab"
              aria-selected={isSelected}
              className={`specimen-tab ${isSelected ? 'is-active' : ''}`}
              onClick={() => setActiveTab(tab.id)}
            >
              <Icon size={13} aria-hidden="true" />
              <span>{tab.label}</span>
            </button>
          );
        })}
      </div>

      <div className="specimen-body" role="tabpanel">
        {activeTab === 'hash' ? (
          <div className="specimen-pane">
            <div className="specimen-kv-grid">
              <div className="specimen-kv">
                <span className="kv-label mono">SAMPLE DATASET</span>
                <span className="kv-val mono">fictional_case_04.csv</span>
              </div>
              <div className="specimen-kv">
                <span className="kv-label mono">DUPLICATE CHECK</span>
                <span className="kv-val mono">Row digest deduplication</span>
              </div>
            </div>

            <div className="digest-box">
              <div className="digest-head">
                <span className="mono">SHA-256 COMPUTED DIGEST</span>
                <span className="tag tag-sage">INTEGRITY MATCH</span>
              </div>
              <code className="digest-code">
                26c80ed2629d71d35eb9513c9d89c158
                <br />
                75ae8997e1655fa6828238ea7f8bb40c
              </code>
            </div>

            <div className="specimen-checklist">
              <div className="check-line">
                <span className="mono check-k">Schema completeness</span>
                <span className="mono check-v">Required fields checked</span>
              </div>
              <div className="check-line">
                <span className="mono check-k">Manifest output</span>
                <span className="mono check-v">manifest.sha256 generated</span>
              </div>
            </div>
          </div>
        ) : null}

        {activeTab === 'timeline' ? (
          <div className="specimen-pane">
            <div className="specimen-table-wrap">
              <table className="specimen-table">
                <thead>
                  <tr>
                    <th>UTC Time</th>
                    <th>Ref ID</th>
                    <th>Observation</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td className="mono">09:12:04</td>
                    <td className="mono">REF-4081</td>
                    <td>Entry logged in CSV-A</td>
                  </tr>
                  <tr>
                    <td className="mono">09:18:42</td>
                    <td className="mono">REF-4081</td>
                    <td>Identifier match in CSV-B</td>
                  </tr>
                  <tr>
                    <td className="mono">09:24:11</td>
                    <td className="mono">REF-4109</td>
                    <td>
                      <span className="inline-flag">Duplicate flagged</span>
                    </td>
                  </tr>
                  <tr>
                    <td className="mono">09:47:19</td>
                    <td className="mono">REF-4120</td>
                    <td>
                      <span className="inline-flag">Missing optional field</span>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        ) : null}

        {activeTab === 'logs' ? (
          <div className="specimen-pane">
            <div className="log-entries">
              <div className="log-entry">
                <div className="log-meta mono">
                  <span>09:14:02 UTC</span>
                  <span className="tag tag-neutral">sshd[1402]</span>
                </div>
                <code className="log-line">
                  Accepted publickey for analyst from 192.0.2.18 port 51204 ssh2
                </code>
              </div>
              <div className="log-entry">
                <div className="log-meta mono">
                  <span>09:16:39 UTC</span>
                  <span className="tag tag-brown">REVIEW NOTE</span>
                </div>
                <code className="log-line">
                  Failed password for invalid user admin from 198.51.100.42 port 40812 ssh2
                </code>
              </div>
              <div className="log-entry">
                <div className="log-meta mono">
                  <span>09:19:11 UTC</span>
                  <span className="tag tag-sage">INTEGRITY</span>
                </div>
                <code className="log-line">
                  sha256sum -c manifest.sha256 : fictional_case_04.csv OK
                </code>
              </div>
            </div>
          </div>
        ) : null}

        {activeTab === 'network' ? (
          <div className="specimen-pane">
            <div className="specimen-table-wrap">
              <table className="specimen-table">
                <thead>
                  <tr>
                    <th>Proto</th>
                    <th>Endpoint (RFC 5737)</th>
                    <th>Inspection Note</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td className="mono">DNS</td>
                    <td className="mono">192.0.2.10:53</td>
                    <td>A-record query check</td>
                  </tr>
                  <tr>
                    <td className="mono">TLS</td>
                    <td className="mono">198.51.100.24:443</td>
                    <td>Handshake SNI review</td>
                  </tr>
                  <tr>
                    <td className="mono">TCP</td>
                    <td className="mono">203.0.113.7:22</td>
                    <td>
                      <span className="inline-flag">Repeated SYN probe</span>
                    </td>
                  </tr>
                  <tr>
                    <td className="mono">HTTP</td>
                    <td className="mono">192.0.2.45:80</td>
                    <td>Header &amp; status inspect</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        ) : null}
      </div>

      <div className="specimen-footer">
        <span className="mono">
          {SPECIMEN_TABS.find((t) => t.id === activeTab)?.caption}
        </span>
      </div>
    </aside>
  );
}
```

## `src/components/ProjectPlaceholder.jsx`

```jsx
import React from 'react';
import { FolderCode, Layers } from 'lucide-react';
import './ProjectPlaceholder.css';

/**
 * Neutral project preview placeholder displayed when an actual application
 * screenshot is unavailable (never presents a fabricated UI screenshot).
 */
export function ProjectPlaceholder({ project }) {
  const { placeholderMeta, features } = project;

  return (
    <div
      className="neutral-placeholder"
      role="img"
      aria-label={`Neutral architectural placeholder for ${project.name}: screenshot unavailable`}
    >
      <div className="placeholder-banner mono">
        <Layers size={14} aria-hidden="true" />
        <span>NEUTRAL PREVIEW PLACEHOLDER // SCREENSHOT UNAVAILABLE</span>
      </div>

      <div className="placeholder-body">
        <div className="placeholder-top">
          <span className="placeholder-icon" aria-hidden="true">
            <FolderCode size={22} />
          </span>
          <div>
            <p className="placeholder-title">{placeholderMeta.title}</p>
            <p className="placeholder-sub">{placeholderMeta.subtitle}</p>
          </div>
        </div>

        <div className="placeholder-grid" aria-hidden="true">
          {features.map((feat, idx) => (
            <div key={feat.name} className="placeholder-slot">
              <span className="slot-num mono">0{idx + 1}</span>
              <span className="slot-name">{feat.name}</span>
              <span className="slot-state mono">PLANNED</span>
            </div>
          ))}
        </div>

        <div className="placeholder-foot mono">
          <span>{placeholderMeta.stack}</span>
          <span>{placeholderMeta.modulesCount}</span>
        </div>
      </div>
    </div>
  );
}
```

## `src/components/ProjectPlaceholder.css`

```css
.neutral-placeholder {
  width: 100%;
  max-width: 100%;
  min-width: 0;
  border: 1px dashed var(--border-strong);
  border-radius: var(--radius-xs);
  background-color: var(--bg-canvas);
  overflow: hidden;
}

.placeholder-banner {
  padding: 10px 14px;
  background-color: var(--bg-subtle);
  border-bottom: 1px solid var(--border-grey);
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: var(--brown-deep);
}

.placeholder-body {
  padding: 16px;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 16px;
  min-width: 0;
}

.placeholder-top {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  min-width: 0;
}

.placeholder-icon {
  width: 40px;
  height: 40px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  color: var(--ink-primary);
  flex-shrink: 0;
}

.placeholder-title {
  margin: 0;
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--ink-primary);
  line-height: 1.3;
}

.placeholder-sub {
  margin: 4px 0 0;
  font-size: 0.82rem;
  line-height: 1.5;
  color: var(--ink-secondary);
}

.placeholder-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 8px;
  min-width: 0;
}

.placeholder-slot {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
  width: 100%;
  padding: 8px 11px;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
}

.slot-num {
  font-size: 0.68rem;
  color: var(--ink-muted);
  flex-shrink: 0;
}

.slot-name {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--ink-primary);
  min-width: 0;
  flex: 1;
  line-height: 1.3;
}

.slot-state {
  margin-left: auto;
  font-size: 0.63rem;
  color: var(--brown-deep);
  background-color: var(--brown-tint);
  padding: 2px 6px;
  border: 1px solid rgba(164, 119, 92, 0.35);
  flex-shrink: 0;
}

.placeholder-foot {
  padding-top: 12px;
  border-top: 1px solid var(--border-grey);
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 6px 12px;
  font-size: 0.71rem;
  color: var(--ink-muted);
  min-width: 0;
}
```

## `src/components/ResumeButton.jsx`

```jsx
import React, { useState, useEffect } from 'react';
import { createPortal } from 'react-dom';
import { Download, AlertCircle, Mail, X } from 'lucide-react';
import { profile } from '../data/profile';
import { verifyResumeAvailability } from '../services/resumeService';
import './ResumeButton.css';

export function ResumeButton({
  label = 'Download Resume',
  className = 'btn btn-secondary',
  iconSize = 16,
  onAfterAction,
}) {
  const [checking, setChecking] = useState(false);
  const [fallbackOpen, setFallbackOpen] = useState(false);

  useEffect(() => {
    if (!fallbackOpen) return undefined;
    const onKeyDown = (e) => {
      if (e.key === 'Escape') setFallbackOpen(false);
    };
    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, [fallbackOpen]);

  const handleClick = async (e) => {
    e.preventDefault();
    if (checking) return;

    setChecking(true);
    const result = await verifyResumeAvailability(profile.resumePath);
    setChecking(false);

    if (!result.available) {
      setFallbackOpen(true);
      return;
    }

    const link = document.createElement('a');
    link.href = profile.resumePath;
    link.download = profile.resumeFileName;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);

    if (typeof onAfterAction === 'function') {
      onAfterAction();
    }
  };

  return (
    <>
      <a
        href={profile.resumePath}
        download={profile.resumeFileName}
        className={className}
        onClick={handleClick}
        aria-busy={checking}
      >
        <Download size={iconSize} aria-hidden="true" />
        <span>{checking ? 'Preparing PDF...' : label}</span>
      </a>

      {fallbackOpen
        ? createPortal(
            <div
              className="resume-fallback-backdrop"
              role="dialog"
              aria-modal="true"
              aria-labelledby="resume-fallback-title"
              onClick={() => setFallbackOpen(false)}
            >
              <div
                className="resume-fallback-dialog"
                onClick={(ev) => ev.stopPropagation()}
              >
                <div className="resume-fallback-head">
                  <span className="mono resume-fallback-tag">RESUME STATUS</span>
                  <button
                    type="button"
                    className="resume-fallback-close"
                    onClick={() => setFallbackOpen(false)}
                    aria-label="Close notice"
                  >
                    <X size={16} />
                  </button>
                </div>
                <div className="resume-fallback-body">
                  <div className="resume-fallback-icon-row">
                    <AlertCircle size={18} aria-hidden="true" />
                    <h3 id="resume-fallback-title">Resume PDF Temporarily Unavailable</h3>
                  </div>
                  <p>
                    The downloadable PDF at <code className="mono">/public/resume.pdf</code> is
                    currently unavailable or being updated. Please contact directly via email to
                    request the latest academic resume, or add your PDF file to{' '}
                    <code className="mono">public/resume.pdf</code> before rebuilding.
                  </p>
                  <div className="resume-fallback-actions">
                    <a
                      href={`mailto:${profile.email}?subject=Resume%20Request%20-%20Dhanashri%20Kudekar`}
                      className="btn btn-primary btn-sm"
                    >
                      <Mail size={14} aria-hidden="true" />
                      <span>Request via Email</span>
                    </a>
                    <button
                      type="button"
                      className="btn btn-secondary btn-sm"
                      onClick={() => setFallbackOpen(false)}
                    >
                      Close
                    </button>
                  </div>
                </div>
              </div>
            </div>,
            document.body
          )
        : null}
    </>
  );
}
```

## `src/components/ResumeButton.css`

```css
.resume-fallback-backdrop {
  position: fixed;
  inset: 0;
  z-index: 600;
  background-color: rgba(37, 43, 41, 0.72);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.resume-fallback-dialog {
  width: 100%;
  max-width: 480px;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  box-shadow: var(--shadow-hover);
  overflow: hidden;
}

.resume-fallback-head {
  padding: 11px 16px;
  background-color: var(--ink-primary);
  color: var(--bg-canvas);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.resume-fallback-tag {
  font-size: 0.74rem;
  letter-spacing: 0.08em;
}

.resume-fallback-close {
  background: transparent;
  border: 1px solid rgba(243, 240, 233, 0.3);
  color: var(--bg-canvas);
  width: 28px;
  height: 28px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.resume-fallback-body {
  padding: 20px;
}

.resume-fallback-icon-row {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--brown-deep);
  margin-bottom: 10px;
}

.resume-fallback-icon-row h3 {
  margin: 0;
  font-size: 1.05rem;
  color: var(--ink-primary);
}

.resume-fallback-body p {
  margin: 0 0 18px;
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--ink-secondary);
}

.resume-fallback-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
```

## `src/components/SectionHeader.jsx`

```jsx
import React from 'react';

export function SectionHeader({ index, label, title, lead, titleId }) {
  return (
    <div className="section-header">
      <div className="section-index">
        <span>{index}</span>
        <span>/</span>
        <span>{label}</span>
      </div>
      <div>
        <h2 id={titleId} className="section-title">
          {title}
        </h2>
        {lead ? <p className="section-lead">{lead}</p> : null}
      </div>
    </div>
  );
}
```

## `src/components/Icons.jsx`

```jsx
import React from 'react';

export function ToolIcon({ iconKey, size = 20 }) {
  const common = {
    width: size,
    height: size,
    viewBox: '0 0 24 24',
    fill: 'none',
    stroke: 'currentColor',
    strokeWidth: '1.6',
    strokeLinecap: 'round',
    strokeLinejoin: 'round',
    'aria-hidden': 'true',
  };

  switch (iconKey) {
    case 'nmap':
      return (
        <svg {...common}>
          <path d="M2 12s3.5-6 10-6 10 6 10 6-3.5 6-10 6-10-6-10-6Z" />
          <circle cx="12" cy="12" r="2.8" />
          <path d="M12 6V3M12 21v-3" />
        </svg>
      );
    case 'wireshark':
      return (
        <svg {...common}>
          <path d="M4 17c2.5-6 5.5-9.5 11-11-1.5 3.8-1 7.2 2 11" />
          <path d="M3 17h18" />
          <path d="M5 20h14" />
        </svg>
      );
    case 'burpsuite':
      return (
        <svg {...common}>
          <rect x="4" y="4" width="16" height="16" rx="2" />
          <path d="M12 4v5l-3.5 3L12 15v5" />
          <path d="M12 9l3.5 3L12 15" />
        </svg>
      );
    case 'metasploit':
      return (
        <svg {...common}>
          <path d="M5 4h14v9c0 4-3.2 6.5-7 8-3.8-1.5-7-4-7-8V4Z" />
          <path d="M8.5 14V8.5L12 12l3.5-3.5V14" />
        </svg>
      );
    case 'autopsy':
      return (
        <svg {...common}>
          <circle cx="10.5" cy="10.5" r="6" />
          <path d="m15 15 5 5" />
          <path d="M8 10.5h5M10.5 8v5" />
        </svg>
      );
    case 'sleuthkit':
      return (
        <svg {...common}>
          <rect x="4" y="4" width="16" height="16" rx="1.5" />
          <path d="M8 9h8M8 13h5M8 17h7" />
          <circle cx="17" cy="14" r="1.5" />
        </svg>
      );
    case 'ftkimager':
      return (
        <svg {...common}>
          <rect x="4" y="5" width="16" height="14" rx="2" />
          <circle cx="12" cy="12" r="3" />
          <path d="M7 8h.01M17 16h.01" />
        </svg>
      );
    case 'volatility':
      return (
        <svg {...common}>
          <path d="M3 12h3.5l2-5 3 10 2.5-7 2 2H21" />
          <path d="M4 5h16M4 19h16" strokeOpacity="0.45" />
        </svg>
      );
    case 'exiftool':
      return (
        <svg {...common}>
          <rect x="3" y="5" width="18" height="14" rx="2" />
          <circle cx="9" cy="10" r="1.5" />
          <path d="m21 15-4.5-4.5L9 18" />
        </svg>
      );
    case 'python':
      return (
        <svg {...common}>
          <path d="M12 3c-3 0-3 1.8-3 3v2h6v1H7.5C5.5 9 4 10.4 4 12.8c0 2.3 1.4 3.7 3.5 3.7H9v-2c0-1.6 1.3-2.5 3-2.5h3c1.5 0 2.5-1 2.5-2.5V6c0-1.8-1.4-3-3.5-3H12Z" />
          <path d="M12 21c3 0 3-1.8 3-3v-2H9v-1h7.5c2 0 3.5-1.4 3.5-3.8 0-2.3-1.4-3.7-3.5-3.7H15v2c0 1.6-1.3 2.5-3 2.5H9c-1.5 0-2.5 1-2.5 2.5V18c0 1.8 1.4 3 3.5 3H12Z" />
        </svg>
      );
    case 'c':
      return (
        <svg {...common}>
          <polygon points="12 2.5 20 7 20 17 12 21.5 4 17 4 7 12 2.5" />
          <path d="M14.8 9.2A4 4 0 1 0 14.8 14.8" />
        </svg>
      );
    case 'bash':
      return (
        <svg {...common}>
          <rect x="3" y="4" width="18" height="16" rx="2" />
          <path d="m7 9 3 3-3 3" />
          <path d="M12 15h5" />
        </svg>
      );
    case 'kalilinux':
      return (
        <svg {...common}>
          <path d="M5 17c2-5 5.5-9 13-11-3.2 2.5-4.8 5-5 8 2-1.2 4-1.5 6-1-3 2.2-5 4-9 6" />
          <path d="M4 19h16" strokeOpacity="0.45" />
        </svg>
      );
    case 'ubuntu':
      return (
        <svg {...common}>
          <circle cx="12" cy="12" r="5" />
          <circle cx="12" cy="4.5" r="1.5" />
          <circle cx="5.5" cy="15.8" r="1.5" />
          <circle cx="18.5" cy="15.8" r="1.5" />
        </svg>
      );
    case 'terminal':
      return (
        <svg {...common}>
          <rect x="3" y="4" width="18" height="16" rx="2" />
          <path d="M7 10h2.5l1.5 2-1.5 2H7" />
          <path d="M13 14h4" />
        </svg>
      );
    case 'sqlite':
      return (
        <svg {...common}>
          <ellipse cx="12" cy="6" rx="7" ry="2.8" />
          <path d="M5 6v12c0 1.6 3.1 2.8 7 2.8s7-1.2 7-2.8V6" />
          <path d="M5 12c0 1.6 3.1 2.8 7 2.8s7-1.2 7-2.8" />
        </svg>
      );
    case 'flask':
      return (
        <svg {...common}>
          <path d="M9 3h6" />
          <path d="M10 3v5.5L5.5 17a2.2 2.2 0 0 0 2 3h9a2.2 2.2 0 0 0 2-3L14 8.5V3" />
          <path d="M7.5 14h9" />
        </svg>
      );
    case 'react':
      return (
        <svg {...common}>
          <circle cx="12" cy="12" r="1.6" fill="currentColor" stroke="none" />
          <ellipse cx="12" cy="12" rx="9" ry="3.6" />
          <ellipse cx="12" cy="12" rx="9" ry="3.6" transform="rotate(60 12 12)" />
          <ellipse cx="12" cy="12" rx="9" ry="3.6" transform="rotate(120 12 12)" />
        </svg>
      );
    case 'git':
      return (
        <svg {...common}>
          <circle cx="6" cy="6" r="2" />
          <circle cx="6" cy="18" r="2" />
          <circle cx="18" cy="9" r="2" />
          <path d="M6 8v8" />
          <path d="M8 6h6a4 4 0 0 1 4 4v-1" />
        </svg>
      );
    case 'github':
    default:
      return (
        <svg {...common}>
          <path d="M15 21v-3.5a2.8 2.8 0 0 0-.8-2.2c2.7-.3 5.5-1.3 5.5-6a4.7 4.7 0 0 0-1.2-3.2 4.3 4.3 0 0 0-.1-3.2s-1-.3-3.4 1.3a11.7 11.7 0 0 0-6.2 0C6.4 2.6 5.4 2.9 5.4 2.9a4.3 4.3 0 0 0-.1 3.2A4.7 4.7 0 0 0 4 9.3c0 4.7 2.8 5.7 5.5 6a2.8 2.8 0 0 0-.8 2.2V21" />
          <path d="M8.7 18.5c-3 1-3.7-1.5-4.7-1.8" />
        </svg>
      );
  }
}

export function PlatformIcon({ iconKey, size = 20 }) {
  const common = {
    width: size,
    height: size,
    viewBox: '0 0 24 24',
    fill: 'none',
    stroke: 'currentColor',
    strokeWidth: '1.6',
    strokeLinecap: 'round',
    strokeLinejoin: 'round',
    'aria-hidden': 'true',
  };

  switch (iconKey) {
    case 'github':
      return <ToolIcon iconKey="github" size={size} />;
    case 'hackthebox':
      return (
        <svg {...common}>
          <polygon points="12 2.5 20.5 7.2 20.5 16.8 12 21.5 3.5 16.8 3.5 7.2 12 2.5" />
          <path d="M12 21.5V12M20.5 7.2 12 12 3.5 7.2" />
        </svg>
      );
    case 'tryhackme':
      return (
        <svg {...common}>
          <path d="M7.5 18h9.8a3.7 3.7 0 0 0 .5-7.3 5.2 5.2 0 0 0-10-1.3A4.2 4.2 0 0 0 7.5 18Z" />
          <path d="M10 13.5h4M12 11.5v4" />
        </svg>
      );
    case 'hackerone':
      return (
        <svg {...common}>
          <path d="M7 4v16" />
          <path d="M7 12h6.5a2.5 2.5 0 0 1 2.5 2.5V20" />
          <path d="M17.5 6.5v3" />
        </svg>
      );
    case 'bugcrowd':
      return (
        <svg {...common}>
          <polygon points="12 2.5 20 7 20 17 12 21.5 4 17 4 7 12 2.5" />
          <circle cx="12" cy="12" r="2.6" />
          <path d="M12 9.4V7M9.4 12H7M17 12h-2.4" />
        </svg>
      );
    case 'linkedin':
      return (
        <svg {...common}>
          <rect x="3" y="3" width="18" height="18" rx="3" />
          <path d="M8 11v5M8 8v.01" />
          <path d="M12 16v-5M12 12.5a2.3 2.3 0 0 1 4.5.7V16" />
        </svg>
      );
    case 'instagram':
      return (
        <svg {...common}>
          <rect x="3" y="3" width="18" height="18" rx="5" />
          <circle cx="12" cy="12" r="4" />
          <circle cx="17.2" cy="6.8" r="0.8" fill="currentColor" stroke="none" />
        </svg>
      );
    default:
      return null;
  }
}
```

## `src/sections/Hero.jsx`

```jsx
import React from 'react';
import { ArrowDownRight, Github, Mail, MapPin, GraduationCap, Shield } from 'lucide-react';
import { profile } from '../data/profile';
import { EvidenceSpecimen } from '../components/EvidenceSpecimen';
import { ProfilePortrait } from '../components/ProfilePortrait';
import { ResumeButton } from '../components/ResumeButton';
import './Hero.css';

export function Hero() {
  return (
    <section id="home" className="hero-section">
      <div className="container">
        <div className="hero-meta-strip">
          <span className="mono hero-meta-item">
            <MapPin size={14} aria-hidden="true" />
            <span>{profile.location}</span>
          </span>
          <span className="hero-meta-sep" aria-hidden="true">
            ·
          </span>
          <span className="mono hero-meta-item">
            <GraduationCap size={14} aria-hidden="true" />
            <span>{profile.education.program} · CGPA {profile.education.cgpa}</span>
          </span>
          <span className="hero-meta-sep" aria-hidden="true">
            ·
          </span>
          <span className="mono hero-meta-item">
            <Shield size={14} aria-hidden="true" />
            <span>{profile.internship.organization} — {profile.internship.programTitle}</span>
          </span>
        </div>

        <div className="hero-grid">
          <div className="hero-content">
            <p className="hero-subtitle mono">{profile.heroSubtitle}</p>
            <h1 className="hero-name">
              <span className="hero-name-first">{profile.firstName}</span>
              <span className="hero-name-rest">{profile.lastName}</span>
            </h1>
            <p className="hero-tagline">
              &ldquo;{profile.tagline}&rdquo;
            </p>
            <p className="hero-title-line mono">{profile.professionalTitle}</p>
            <p className="hero-intro">{profile.introduction}</p>

            <div className="hero-actions" role="group" aria-label="Primary actions">
              <a href="#projects" className="btn btn-primary">
                <span>Explore My Projects</span>
                <ArrowDownRight size={16} aria-hidden="true" />
              </a>

              <ResumeButton
                label="Download Resume"
                iconSize={16}
                className="btn btn-secondary"
              />

              <a
                href={profile.githubUrl}
                target="_blank"
                rel="noopener noreferrer"
                className="btn btn-ghost"
              >
                <Github size={16} aria-hidden="true" />
                <span>Explore GitHub</span>
              </a>

              <a href="#contact" className="btn btn-accent">
                <Mail size={16} aria-hidden="true" />
                <span>Contact Me</span>
              </a>
            </div>
          </div>

          <div className="hero-visual-col">
            <ProfilePortrait />
            <EvidenceSpecimen />
          </div>
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Hero.css`

```css
.hero-section {
  padding: 36px 0 72px;
}

@media (min-width: 960px) {
  .hero-section {
    padding: 52px 0 88px;
  }
}

.hero-meta-strip {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 14px;
  padding-bottom: 24px;
  margin-bottom: 32px;
  border-bottom: 1px solid var(--border-grey);
  font-size: 0.77rem;
  color: var(--ink-muted);
}

.hero-meta-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.hero-meta-sep {
  display: none;
  color: var(--border-strong);
}

@media (min-width: 640px) {
  .hero-meta-sep {
    display: inline;
  }
}

.hero-grid {
  display: grid;
  gap: 36px;
  align-items: start;
}

.hero-content,
.hero-visual-col {
  min-width: 0;
}

.hero-visual-col {
  display: grid;
  gap: 18px;
}

@media (min-width: 1024px) {
  .hero-grid {
    grid-template-columns: 1.15fr 0.85fr;
    gap: 44px;
  }
}

.hero-subtitle {
  margin: 0 0 12px;
  font-size: 0.82rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--sage-deep);
}

.hero-name {
  margin: 0;
  font-size: clamp(2.15rem, 4.4vw, 3.45rem);
  font-weight: 800;
  line-height: 1.04;
  letter-spacing: -0.03em;
  color: var(--ink-primary);
}

.hero-name-first,
.hero-name-rest {
  display: block;
}

.hero-name-rest {
  color: var(--ink-primary);
  margin-top: 4px;
}

.hero-tagline {
  margin: 20px 0 0;
  font-size: clamp(1.12rem, 1.8vw, 1.34rem);
  font-weight: 600;
  line-height: 1.42;
  color: var(--ink-primary);
  padding-left: 16px;
  border-left: 2px solid var(--brown);
  max-width: 38ch;
}

.hero-title-line {
  margin: 18px 0 0;
  font-size: 0.8rem;
  color: var(--brown-deep);
  letter-spacing: 0.01em;
}

.hero-intro {
  margin: 18px 0 0;
  max-width: 62ch;
  color: var(--ink-secondary);
  font-size: 1.02rem;
  line-height: 1.72;
}

.hero-actions {
  margin-top: 28px;
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
}

.hero-actions .btn {
  padding: 10px 14px;
  font-size: 0.86rem;
}

/* Profile Portrait Dossier Card */
.portrait-dossier {
  padding: 14px;
  display: grid;
  grid-template-columns: 108px 1fr;
  gap: 16px;
  align-items: center;
}

@media (max-width: 420px) {
  .portrait-dossier {
    grid-template-columns: 88px 1fr;
    gap: 12px;
  }
}

.portrait-frame {
  aspect-ratio: 4 / 4.6;
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  overflow: hidden;
}

.portrait-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
}

.portrait-meta {
  min-width: 0;
  display: grid;
  gap: 4px;
}

.portrait-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--sage-deep);
  margin-bottom: 2px;
}

.portrait-name {
  margin: 0;
  font-size: 0.98rem;
  font-weight: 700;
  color: var(--ink-primary);
  line-height: 1.25;
}

.portrait-detail {
  margin: 0;
  font-size: 0.8rem;
  color: var(--ink-secondary);
  line-height: 1.38;
}

.portrait-loc {
  margin-top: 4px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 0.72rem;
  color: var(--brown-deep);
}

/* Evidence Specimen Technical Visual */
.specimen-frame {
  min-width: 0;
  max-width: 100%;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  box-shadow: var(--shadow-subtle);
  overflow: hidden;
}

.specimen-topbar {
  background-color: var(--ink-primary);
  color: var(--bg-canvas);
  padding: 11px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.specimen-title-row {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.specimen-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background-color: var(--brown);
  flex-shrink: 0;
}

.specimen-doc-id {
  font-size: 0.71rem;
  letter-spacing: 0.06em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.specimen-env-pill {
  font-size: 0.68rem;
  padding: 2px 7px;
  border: 1px solid rgba(215, 209, 197, 0.35);
  color: var(--bg-canvas);
  flex-shrink: 0;
}

.specimen-tabs {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  background-color: var(--bg-subtle);
  border-bottom: 1px solid var(--border-grey);
}

@media (min-width: 480px) {
  .specimen-tabs {
    grid-template-columns: repeat(4, 1fr);
  }
}

.specimen-tab {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  padding: 9px 6px;
  border: none;
  border-right: 1px solid var(--border-grey);
  border-bottom: 1px solid var(--border-grey);
  background: transparent;
  color: var(--ink-secondary);
  font-size: 0.74rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 150ms ease, color 150ms ease;
}

@media (min-width: 480px) {
  .specimen-tab {
    border-bottom: none;
  }
}

.specimen-tab:last-child {
  border-right: none;
}

.specimen-tab:hover {
  background-color: rgba(250, 248, 244, 0.65);
  color: var(--ink-primary);
}

.specimen-tab.is-active {
  background-color: var(--bg-paper);
  color: var(--ink-primary);
  box-shadow: inset 0 -2px 0 var(--brown);
}

.specimen-body {
  padding: 16px;
  min-height: 224px;
  min-width: 0;
}

.specimen-pane {
  min-width: 0;
}

.specimen-kv-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
  margin-bottom: 14px;
}

@media (min-width: 440px) {
  .specimen-kv-grid {
    grid-template-columns: 1fr 1fr;
  }
}

.specimen-kv {
  min-width: 0;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  padding: 10px 12px;
}

.kv-label {
  display: block;
  font-size: 0.66rem;
  letter-spacing: 0.06em;
  color: var(--ink-muted);
  margin-bottom: 3px;
}

.kv-val {
  font-size: 0.79rem;
  font-weight: 600;
  color: var(--ink-primary);
}

.digest-box {
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  padding: 12px;
  margin-bottom: 14px;
}

.digest-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 8px;
  font-size: 0.69rem;
  font-weight: 600;
  color: var(--ink-muted);
}

.digest-code {
  display: block;
  font-family: var(--font-mono);
  font-size: 0.72rem;
  line-height: 1.55;
  color: var(--ink-primary);
  overflow-wrap: anywhere;
  word-break: break-all;
}

.specimen-checklist {
  display: grid;
  gap: 6px;
}

.check-line {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 6px 0;
  border-bottom: 1px dashed var(--border-grey);
  font-size: 0.76rem;
}

.check-line:last-child {
  border-bottom: none;
}

.check-k {
  color: var(--ink-muted);
}

.check-v {
  color: var(--sage-deep);
  font-weight: 500;
}

.specimen-table-wrap {
  overflow-x: auto;
  border: 1px solid var(--border-grey);
}

.specimen-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.76rem;
}

.specimen-table th {
  text-align: left;
  padding: 8px 10px;
  background-color: var(--bg-canvas);
  border-bottom: 1px solid var(--border-grey);
  font-family: var(--font-mono);
  font-size: 0.67rem;
  text-transform: uppercase;
  color: var(--ink-muted);
}

.specimen-table td {
  padding: 8px 10px;
  border-bottom: 1px solid var(--bg-subtle);
  color: var(--ink-primary);
}

.specimen-table tr:last-child td {
  border-bottom: none;
}

.inline-flag {
  font-family: var(--font-mono);
  font-size: 0.71rem;
  color: var(--brown-deep);
  background-color: var(--brown-tint);
  padding: 2px 6px;
  border: 1px solid rgba(164, 119, 92, 0.45);
}

.log-entries {
  display: grid;
  gap: 10px;
}

.log-entry {
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  padding: 10px 12px;
}

.log-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 0.7rem;
  color: var(--ink-muted);
  margin-bottom: 6px;
}

.log-line {
  display: block;
  font-family: var(--font-mono);
  font-size: 0.74rem;
  line-height: 1.48;
  color: var(--ink-primary);
  word-break: break-word;
}

.specimen-footer {
  padding: 10px 16px;
  background-color: var(--bg-subtle);
  border-top: 1px solid var(--border-grey);
  font-size: 0.71rem;
  color: var(--ink-muted);
}
```

## `src/sections/About.jsx`

```jsx
import React from 'react';
import { BookOpen, Compass, Briefcase } from 'lucide-react';
import { profile } from '../data/profile';
import { SectionHeader } from '../components/SectionHeader';
import './About.css';

export function About() {
  return (
    <section id="about" className="section" aria-labelledby="about-heading">
      <div className="container">
        <SectionHeader
          index="01"
          label="ABOUT ME"
          titleId="about-heading"
          title="Academic Grounding & Practical Curiosity"
          lead="Building a disciplined foundation in cyber and digital science while clearly separating active coursework and self-study from verified professional internship exposure."
        />

        <div className="about-layout">
          <div className="about-narrative editorial-card">
            <div className="card-eyebrow mono">
              <BookOpen size={15} aria-hidden="true" />
              <span>ACADEMIC JOURNEY &amp; PRACTICAL LEARNING</span>
            </div>

            <p className="about-paragraph">
              I am pursuing my <strong>{profile.education.program}</strong> at{' '}
              <strong>{profile.education.institution}</strong> in Maharashtra, India, with a
              current <strong>CGPA of {profile.education.cgpa}</strong>. My studies center on
              understanding how operating systems, networks, and digital artifacts behave—and how
              disciplined forensic analysis preserves evidence integrity.
            </p>

            <p className="about-paragraph">
              Alongside college practicals, I spend time in Kali Linux and Ubuntu environments
              developing Python scripts and local workflow prototypes, studying security logs and
              packet captures, and practicing fundamentals on TryHackMe and Hack The Box.
              Projects such as CyberTrace India emerged directly from wanting to apply theoretical
              hash verification and evidence correlation concepts in working code.
            </p>

            <div className="edu-summary-box">
              <div className="edu-row">
                <span className="edu-k mono">PROGRAM</span>
                <span className="edu-v">{profile.education.program}</span>
              </div>
              <div className="edu-row">
                <span className="edu-k mono">INSTITUTION</span>
                <span className="edu-v">{profile.education.institution}</span>
              </div>
              <div className="edu-row">
                <span className="edu-k mono">ACADEMIC SCORE</span>
                <span className="edu-v mono">CGPA {profile.education.cgpa}</span>
              </div>
              <div className="edu-row">
                <span className="edu-k mono">LOCATION</span>
                <span className="edu-v">{profile.location}</span>
              </div>
            </div>
          </div>

          <div className="about-right-col">
            <div className="editorial-card interests-card">
              <div className="card-eyebrow mono">
                <Compass size={15} aria-hidden="true" />
                <span>AREAS OF STUDY &amp; INTEREST</span>
              </div>
              <p className="sub-note">
                Core cybersecurity and digital forensics areas explored through coursework,
                documentation, and guided practice:
              </p>
              <ul className="interests-grid">
                {profile.learningInterests.map((interest) => (
                  <li key={interest} className="interest-item">
                    <span className="interest-dot" aria-hidden="true" />
                    <span>{interest}</span>
                  </li>
                ))}
              </ul>
            </div>

            <div className="editorial-card distinction-card">
              <div className="card-eyebrow mono">
                <Briefcase size={15} aria-hidden="true" />
                <span>LEARNING INTERESTS VS. VERIFIED EXPERIENCE</span>
              </div>
              <div className="distinction-columns">
                <div className="distinction-block">
                  <h3 className="distinction-heading">Academic &amp; Self-Directed Study</h3>
                  <p>
                    Exploring Linux system administration, Python scripting, CSV evidence
                    correlation prototypes, and security fundamentals through college practicals and
                    cybersecurity learning platforms.
                  </p>
                </div>
                <div className="distinction-block">
                  <h3 className="distinction-heading">Verified Internship Exposure</h3>
                  <p>
                    <strong>{profile.internship.role}</strong> ({profile.internship.programTitle}) at{' '}
                    <strong>{profile.internship.organization}</strong> — structured exposure to
                    real-world cybersecurity practices without overstating responsibilities.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/About.css`

```css
.about-layout {
  display: grid;
  gap: 24px;
}

@media (min-width: 960px) {
  .about-layout {
    grid-template-columns: 1.05fr 1fr;
    gap: 28px;
    align-items: start;
  }
}

.about-narrative,
.interests-card,
.distinction-card {
  padding: 26px;
}

.card-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.74rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--sage-deep);
  margin-bottom: 16px;
}

.about-paragraph {
  margin: 0 0 16px;
  color: var(--ink-secondary);
  line-height: 1.72;
}

.about-paragraph strong {
  color: var(--ink-primary);
  font-weight: 600;
}

.edu-summary-box {
  margin-top: 22px;
  border-top: 1px solid var(--border-grey);
  padding-top: 16px;
  display: grid;
  gap: 10px;
}

.edu-row {
  display: grid;
  gap: 4px;
}

@media (min-width: 560px) {
  .edu-row {
    grid-template-columns: 140px 1fr;
    align-items: baseline;
    gap: 14px;
  }
}

.edu-k {
  font-size: 0.71rem;
  color: var(--ink-muted);
  letter-spacing: 0.06em;
}

.edu-v {
  font-size: 0.93rem;
  font-weight: 600;
  color: var(--ink-primary);
}

.about-right-col {
  display: grid;
  gap: 20px;
}

.sub-note {
  margin: 0 0 16px;
  font-size: 0.92rem;
  color: var(--ink-secondary);
}

.interests-grid {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 10px;
}

@media (min-width: 560px) {
  .interests-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 10px 16px;
  }
}

.interest-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.92rem;
  font-weight: 500;
  color: var(--ink-primary);
  padding: 7px 10px;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
}

.interest-dot {
  width: 6px;
  height: 6px;
  background-color: var(--brown);
  flex-shrink: 0;
}

.distinction-columns {
  display: grid;
  gap: 16px;
}

@media (min-width: 600px) {
  .distinction-columns {
    grid-template-columns: 1fr 1fr;
    gap: 18px;
  }
}

.distinction-block {
  padding: 14px;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
}

.distinction-heading {
  margin: 0 0 6px;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.distinction-block p {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.58;
  color: var(--ink-secondary);
}
```

## `src/sections/Skills.jsx`

```jsx
import React from 'react';
import { skillCategories } from '../data/skills';
import { SectionHeader } from '../components/SectionHeader';
import './Skills.css';

export function Skills() {
  return (
    <section id="skills" className="section" aria-labelledby="skills-heading">
      <div className="container">
        <SectionHeader
          index="02"
          label="TECHNICAL SKILLS"
          titleId="skills-heading"
          title="Foundational Domains & Competencies"
          lead="Organized across cybersecurity, digital forensics, Linux operating systems, programming, web development, networking, and academic reasoning—without fabricated proficiency percentages."
        />

        <div className="skills-grid">
          {skillCategories.map((category) => (
            <article key={category.id} className="skill-card editorial-card">
              <div className="skill-card-head">
                <span className="skill-idx mono">{category.index}</span>
                <div>
                  <h3 className="skill-title">{category.title}</h3>
                  <p className="skill-summary">{category.summary}</p>
                </div>
              </div>

              <ul className="skill-items">
                {category.items.map((item) => (
                  <li key={item} className="skill-pill">
                    {item}
                  </li>
                ))}
              </ul>
            </article>
          ))}
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Skills.css`

```css
.skills-grid {
  display: grid;
  gap: 20px;
}

@media (min-width: 720px) {
  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1080px) {
  .skills-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .skills-grid > :last-child {
    grid-column: span 3;
  }
}

.skill-card {
  padding: 22px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.skill-card-head {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding-bottom: 14px;
  border-bottom: 1px solid var(--border-grey);
}

.skill-idx {
  font-size: 0.74rem;
  font-weight: 600;
  color: var(--brown-deep);
  background-color: var(--brown-tint);
  border: 1px solid rgba(164, 119, 92, 0.4);
  padding: 3px 7px;
  flex-shrink: 0;
  margin-top: 2px;
}

.skill-title {
  margin: 0;
  font-size: 1.08rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.skill-summary {
  margin: 4px 0 0;
  font-size: 0.86rem;
  line-height: 1.48;
  color: var(--ink-secondary);
}

.skill-items {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-pill {
  font-size: 0.83rem;
  font-weight: 500;
  color: var(--ink-primary);
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  padding: 5px 10px;
  border-radius: var(--radius-xs);
}
```

## `src/sections/Tools.jsx`

```jsx
import React from 'react';
import { toolCategories } from '../data/tools';
import { SectionHeader } from '../components/SectionHeader';
import { ToolIcon } from '../components/Icons';
import './Tools.css';

export function Tools() {
  return (
    <section id="tools" className="section" aria-labelledby="tools-heading">
      <div className="container">
        <SectionHeader
          index="03"
          label="TOOLS & TECHNOLOGIES"
          titleId="tools-heading"
          title="Security, Forensics & Development Environment"
          lead="Tools and environments studied, explored, or used across academic practicals and local prototypes. Context labels accurately distinguish coursework study from active project usage."
        />

        <div className="tools-groups">
          {toolCategories.map((group) => (
            <div key={group.id} className="tools-group">
              <div className="tools-group-head">
                <h3 className="tools-group-title">{group.title}</h3>
                <p className="tools-group-sub">{group.subtitle}</p>
              </div>

              <div className="tools-grid">
                {group.tools.map((tool) => (
                  <article key={tool.name} className="tool-card editorial-card">
                    <div className="tool-card-top">
                      <span className="tool-icon-box" aria-hidden="true">
                        <ToolIcon iconKey={tool.iconKey} size={20} />
                      </span>
                      <span className="tool-context mono">{tool.context}</span>
                    </div>
                    <h4 className="tool-name">{tool.name}</h4>
                    <p className="tool-focus">{tool.focus}</p>
                  </article>
                ))}
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Tools.css`

```css
.tools-groups {
  display: grid;
  gap: 42px;
}

.tools-group-head {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding-bottom: 14px;
  margin-bottom: 18px;
  border-bottom: 1px solid var(--border-grey);
}

@media (min-width: 760px) {
  .tools-group-head {
    flex-direction: row;
    align-items: baseline;
    justify-content: space-between;
  }
}

.tools-group-title {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.tools-group-sub {
  margin: 0;
  font-size: 0.9rem;
  color: var(--ink-muted);
}

.tools-grid {
  display: grid;
  gap: 14px;
  grid-template-columns: 1fr;
}

@media (min-width: 560px) {
  .tools-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 960px) {
  .tools-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

.tool-card {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.tool-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.tool-icon-box {
  width: 36px;
  height: 36px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  color: var(--ink-primary);
  border-radius: var(--radius-xs);
}

.tool-context {
  font-size: 0.67rem;
  color: var(--sage-deep);
  background-color: var(--sage-tint);
  border: 1px solid rgba(113, 132, 119, 0.45);
  padding: 2px 7px;
  border-radius: var(--radius-xs);
  text-align: right;
}

.tool-name {
  margin: 2px 0 0;
  font-size: 1rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.tool-focus {
  margin: 0;
  font-size: 0.85rem;
  line-height: 1.5;
  color: var(--ink-secondary);
}
```

## `src/sections/Projects.jsx`

```jsx
import React, { useState, useEffect } from 'react';
import { createPortal } from 'react-dom';
import {
  ExternalLink,
  Maximize2,
  X,
  AlertCircle,
  CheckCircle2,
  Clock3,
  Layers,
  Github,
  Target,
  Cpu,
} from 'lucide-react';
import { featuredProjects } from '../data/projects';
import { profile } from '../data/profile';
import { SectionHeader } from '../components/SectionHeader';
import { ProjectPlaceholder } from '../components/ProjectPlaceholder';
import './Projects.css';

const STATUS_META = {
  implemented: {
    label: 'Implemented',
    className: 'tag-sage',
    Icon: CheckCircle2,
  },
  'in-development': {
    label: 'In Development',
    className: 'tag-neutral',
    Icon: Clock3,
  },
  planned: {
    label: 'Planned',
    className: 'tag-brown',
    Icon: Layers,
  },
};

export function Projects() {
  const [lightboxImage, setLightboxImage] = useState(null);

  useEffect(() => {
    if (!lightboxImage) return undefined;
    const handleKey = (e) => {
      if (e.key === 'Escape') setLightboxImage(null);
    };
    window.addEventListener('keydown', handleKey);
    return () => window.removeEventListener('keydown', handleKey);
  }, [lightboxImage]);

  return (
    <section id="projects" className="section" aria-labelledby="projects-heading">
      <div className="container">
        <SectionHeader
          index="04"
          label="FEATURED PROJECTS"
          titleId="projects-heading"
          title="Forensic Prototypes & Workflow Engineering"
          lead="Hands-on Python and Linux projects exploring digital evidence correlation, SHA-256 integrity verification, and DFIR workflow architecture—with explicit scope boundaries and verified feature statuses."
        />

        <div className="projects-list">
          {featuredProjects.map((project) => (
            <article key={project.id} className="project-dossier editorial-card">
              <div className="project-header-bar">
                <div className="project-id-block">
                  <span className="project-number mono">PROJECT {project.number}</span>
                  <h3 className="project-name">{project.name}</h3>
                  <p className="project-subtitle">{project.subtitle}</p>
                  <p className="project-desc">{project.description}</p>
                </div>

                <div className="project-meta-badges">
                  <span
                    className={`tag ${
                      project.statusTone === 'sage' ? 'tag-sage' : 'tag-brown'
                    }`}
                  >
                    {project.statusLabel}
                  </span>

                  {project.repoUrl ? (
                    <a
                      href={project.repoUrl}
                      target="_blank"
                      rel="noopener noreferrer"
                      className="btn btn-primary btn-sm"
                    >
                      <Github size={14} aria-hidden="true" />
                      <span>GitHub Repository</span>
                      <ExternalLink size={13} aria-hidden="true" />
                    </a>
                  ) : (
                    <div className="repo-pending-stack">
                      <span className="repo-pending mono">{project.repoStatusLabel}</span>
                      <a
                        href={profile.githubUrl}
                        target="_blank"
                        rel="noopener noreferrer"
                        className="btn btn-ghost btn-sm"
                      >
                        <Github size={14} aria-hidden="true" />
                        <span>GitHub Profile (@{profile.githubUsername})</span>
                        <ExternalLink size={13} aria-hidden="true" />
                      </a>
                    </div>
                  )}
                </div>
              </div>

              <div className="project-body-grid">
                <div className="project-visual-col">
                  {project.previewType === 'image' ? (
                    <>
                      <button
                        type="button"
                        className="screenshot-trigger"
                        onClick={() =>
                          setLightboxImage({
                            src: project.screenshot,
                            alt: project.screenshotAlt,
                            title: `${project.name} — ${project.subtitle}`,
                            caption: project.screenshotCaption,
                          })
                        }
                        aria-label={`Enlarge ${project.name} prototype preview`}
                      >
                        <img
                          src={project.screenshot}
                          alt={project.screenshotAlt}
                          loading="lazy"
                          className="project-screenshot"
                        />
                        <span className="screenshot-zoom-hint mono">
                          <Maximize2 size={13} aria-hidden="true" />
                          <span>Inspect Preview</span>
                        </span>
                      </button>
                      <p className="screenshot-caption">{project.screenshotCaption}</p>
                    </>
                  ) : (
                    <ProjectPlaceholder project={project} />
                  )}

                  <div className="tech-stack-block">
                    <span className="block-label mono">TECHNOLOGIES</span>
                    <ul className="tech-list">
                      {project.technologies.map((tech) => (
                        <li key={tech} className="tag tag-neutral">
                          {tech}
                        </li>
                      ))}
                    </ul>
                  </div>

                  <div className="scope-callout" role="note">
                    <AlertCircle size={16} className="scope-icon" aria-hidden="true" />
                    <p>{project.scopeDisclaimer}</p>
                  </div>
                </div>

                <div className="project-details-col">
                  <div className="narrative-grid">
                    <div className="narrative-block">
                      <h4 className="detail-heading mono">PROBLEM STATEMENT</h4>
                      <p>{project.problemStatement}</p>
                    </div>
                    <div className="narrative-block">
                      <h4 className="detail-heading mono">DEVELOPMENT JOURNEY</h4>
                      <p>{project.developmentJourney}</p>
                    </div>
                  </div>

                  <div className="narrative-block">
                    <h4 className="detail-heading mono detail-heading-icon">
                      <Target size={13} aria-hidden="true" />
                      <span>PROJECT OBJECTIVES</span>
                    </h4>
                    <ul className="objectives-list">
                      {project.objectives.map((obj) => (
                        <li key={obj}>{obj}</li>
                      ))}
                    </ul>
                  </div>

                  <div className="narrative-block">
                    <h4 className="detail-heading mono detail-heading-icon">
                      <Cpu size={13} aria-hidden="true" />
                      <span>TECHNICAL ARCHITECTURE</span>
                    </h4>
                    <p className="arch-summary">{project.architecture.summary}</p>
                    <div className="arch-pipeline">
                      {project.architecture.stages.map((stage) => (
                        <div key={stage.step} className="arch-stage">
                          <span className="arch-step mono">{stage.step}</span>
                          <span className="arch-label">{stage.label}</span>
                          <span className="arch-detail">{stage.detail}</span>
                        </div>
                      ))}
                    </div>
                  </div>

                  <div className="features-matrix">
                    <div className="features-matrix-head">
                      <h4 className="detail-heading mono">{project.capabilitiesHeading}</h4>
                      <span className="mono matrix-count">
                        {project.features.length} ITEMS
                      </span>
                    </div>

                    <ul className="feature-list">
                      {project.features.map((feat) => {
                        const meta = STATUS_META[feat.status] || STATUS_META.planned;
                        const StatusIcon = meta.Icon;
                        return (
                          <li key={feat.name} className="feature-row">
                            <div className="feature-main">
                              <span className="feature-title">{feat.name}</span>
                              <span className="feature-detail">{feat.detail}</span>
                            </div>
                            <span className={`tag ${meta.className} feature-status`}>
                              <StatusIcon size={12} aria-hidden="true" />
                              <span>{meta.label}</span>
                            </span>
                          </li>
                        );
                      })}
                    </ul>
                  </div>
                </div>
              </div>
            </article>
          ))}
        </div>
      </div>

      {lightboxImage
        ? createPortal(
            <div
              className="lightbox-backdrop"
              role="dialog"
              aria-modal="true"
              aria-label={lightboxImage.title}
              onClick={() => setLightboxImage(null)}
            >
              <div className="lightbox-dialog" onClick={(e) => e.stopPropagation()}>
                <div className="lightbox-header">
                  <span className="mono lightbox-title">{lightboxImage.title}</span>
                  <button
                    type="button"
                    className="lightbox-close"
                    onClick={() => setLightboxImage(null)}
                    aria-label="Close preview"
                  >
                    <X size={18} />
                  </button>
                </div>
                <div className="lightbox-img-wrap">
                  <img src={lightboxImage.src} alt={lightboxImage.alt} />
                </div>
                <p className="lightbox-caption">{lightboxImage.caption}</p>
              </div>
            </div>,
            document.body
          )
        : null}
    </section>
  );
}
```

## `src/sections/Projects.css`

```css
.projects-list {
  display: grid;
  gap: 36px;
}

.project-dossier {
  overflow: hidden;
}

.project-header-bar {
  padding: 24px 26px;
  border-bottom: 1px solid var(--border-grey);
  background-color: var(--bg-canvas);
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (min-width: 820px) {
  .project-header-bar {
    flex-direction: row;
    align-items: flex-start;
    justify-content: space-between;
  }
}

.project-number {
  display: block;
  font-size: 0.74rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--brown-deep);
  margin-bottom: 4px;
}

.project-name {
  margin: 0;
  font-size: clamp(1.45rem, 2.2vw, 1.8rem);
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--ink-primary);
}

.project-subtitle {
  margin: 4px 0 0;
  font-size: 0.98rem;
  font-weight: 600;
  color: var(--ink-primary);
}

.project-desc {
  margin: 6px 0 0;
  font-size: 0.92rem;
  color: var(--ink-secondary);
  max-width: 62ch;
}

.project-meta-badges {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 10px;
  flex-shrink: 0;
}

@media (min-width: 820px) {
  .project-meta-badges {
    align-items: flex-end;
    text-align: right;
  }
}

.repo-pending-stack {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

@media (min-width: 820px) {
  .repo-pending-stack {
    align-items: flex-end;
  }
}

.repo-pending {
  font-size: 0.73rem;
  color: var(--ink-muted);
  max-width: 34ch;
}

.project-body-grid {
  padding: 26px;
  display: grid;
  gap: 28px;
}

.project-visual-col,
.project-details-col {
  min-width: 0;
}

@media (min-width: 980px) {
  .project-body-grid {
    grid-template-columns: minmax(0, 0.92fr) minmax(0, 1.18fr);
    gap: 32px;
    align-items: start;
  }

  .project-visual-col {
    position: sticky;
    top: calc(var(--header-height) + 24px);
  }
}

.screenshot-trigger {
  position: relative;
  display: block;
  width: 100%;
  padding: 0;
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  background: var(--bg-canvas);
  cursor: zoom-in;
  overflow: hidden;
  transition: border-color 180ms ease;
}

.screenshot-trigger:hover {
  border-color: var(--ink-primary);
}

.project-screenshot {
  width: 100%;
  height: auto;
}

.screenshot-zoom-hint {
  position: absolute;
  right: 10px;
  bottom: 10px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 9px;
  font-size: 0.7rem;
  background-color: rgba(37, 43, 41, 0.9);
  color: var(--bg-canvas);
  border-radius: var(--radius-xs);
}

.screenshot-caption {
  margin: 10px 0 0;
  font-size: 0.83rem;
  line-height: 1.5;
  color: var(--ink-muted);
}

.tech-stack-block {
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--border-grey);
}

.block-label {
  display: block;
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  color: var(--ink-muted);
  margin-bottom: 10px;
}

.tech-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

.scope-callout {
  margin-top: 18px;
  padding: 13px 14px;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-left: 3px solid var(--brown);
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.scope-icon {
  color: var(--brown-deep);
  flex-shrink: 0;
  margin-top: 2px;
}

.scope-callout p {
  margin: 0;
  font-size: 0.84rem;
  line-height: 1.55;
  color: var(--ink-secondary);
}

.project-details-col {
  display: grid;
  gap: 18px;
}

.narrative-grid {
  display: grid;
  gap: 16px;
}

@media (min-width: 640px) {
  .narrative-grid {
    grid-template-columns: 1fr 1fr;
    gap: 18px;
  }
}

.narrative-block {
  padding: 16px;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
}

.detail-heading {
  margin: 0 0 8px;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--sage-deep);
}

.detail-heading-icon {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.narrative-block p {
  margin: 0;
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--ink-secondary);
}

.objectives-list {
  margin: 0;
  padding-left: 18px;
  display: grid;
  gap: 6px;
  font-size: 0.89rem;
  line-height: 1.55;
  color: var(--ink-secondary);
}

.arch-summary {
  margin-bottom: 12px !important;
}

.arch-pipeline {
  display: grid;
  gap: 8px;
}

@media (min-width: 640px) {
  .arch-pipeline {
    grid-template-columns: repeat(4, 1fr);
  }
}

.arch-stage {
  padding: 10px;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  display: grid;
  gap: 3px;
}

.arch-step {
  font-size: 0.67rem;
  font-weight: 600;
  color: var(--brown-deep);
}

.arch-label {
  font-size: 0.84rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.arch-detail {
  font-size: 0.76rem;
  line-height: 1.4;
  color: var(--ink-secondary);
}

.features-matrix {
  border: 1px solid var(--border-grey);
  background-color: var(--bg-canvas);
  border-radius: var(--radius-xs);
}

.features-matrix-head {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border-grey);
  background-color: var(--bg-subtle);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.features-matrix-head .detail-heading {
  margin: 0;
}

.matrix-count {
  font-size: 0.7rem;
  color: var(--ink-muted);
}

.feature-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.feature-row {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border-grey);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.feature-row:last-child {
  border-bottom: none;
}

@media (min-width: 640px) {
  .feature-row {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
  }
}

.feature-main {
  display: grid;
  gap: 2px;
}

.feature-title {
  font-size: 0.91rem;
  font-weight: 600;
  color: var(--ink-primary);
}

.feature-detail {
  font-size: 0.82rem;
  color: var(--ink-secondary);
}

.feature-status {
  flex-shrink: 0;
  align-self: flex-start;
}

@media (min-width: 640px) {
  .feature-status {
    align-self: center;
  }
}

/* Lightbox Modal */
.lightbox-backdrop {
  position: fixed;
  inset: 0;
  z-index: 500;
  background-color: rgba(37, 43, 41, 0.82);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.lightbox-dialog {
  width: 100%;
  max-width: 1080px;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  overflow: hidden;
}

.lightbox-header {
  padding: 12px 16px;
  background-color: var(--ink-primary);
  color: var(--bg-canvas);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.lightbox-title {
  font-size: 0.8rem;
}

.lightbox-close {
  background: transparent;
  border: 1px solid rgba(243, 240, 233, 0.3);
  color: var(--bg-canvas);
  width: 30px;
  height: 30px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.lightbox-img-wrap {
  max-height: 75vh;
  overflow: auto;
  background-color: var(--bg-canvas);
}

.lightbox-caption {
  margin: 0;
  padding: 12px 16px;
  font-size: 0.85rem;
  color: var(--ink-secondary);
  border-top: 1px solid var(--border-grey);
}
```

## `src/sections/Experience.jsx`

```jsx
import React from 'react';
import { Building2, Compass } from 'lucide-react';
import { profile } from '../data/profile';
import { SectionHeader } from '../components/SectionHeader';
import './Experience.css';

export function Experience() {
  return (
    <section id="experience" className="section" aria-labelledby="experience-heading">
      <div className="container">
        <SectionHeader
          index="05"
          label="INTERNSHIP & EXPERIENCE"
          titleId="experience-heading"
          title="Internship & Practical Exposure Timeline"
          lead="Presenting my cybersecurity internship factually—with structured space reserved for verified dates, project milestones, and certifications as they are completed."
        />

        <div className="exp-dossier editorial-card">
          <div className="exp-banner">
            <div className="exp-banner-left">
              <span className="exp-icon" aria-hidden="true">
                <Building2 size={21} />
              </span>
              <div>
                <span className="tag tag-sage">INTERNSHIP</span>
                <h3 className="exp-org">{profile.internship.organization}</h3>
                <p className="exp-role">
                  Role: <strong>{profile.internship.role}</strong> · {profile.internship.programTitle}
                </p>
              </div>
            </div>
            <span className="mono exp-context-pill">{profile.internship.context}</span>
          </div>

          <ol className="exp-timeline">
            {profile.internship.timeline.map((entry, idx) => (
              <li
                key={entry.phase}
                className={`timeline-node ${entry.isPlaceholder ? 'is-placeholder' : ''}`}
              >
                <div className="timeline-marker" aria-hidden="true">
                  <span className="timeline-num mono">0{idx + 1}</span>
                </div>
                <div className="timeline-content">
                  <span className="timeline-phase mono">
                    {entry.isPlaceholder ? <Compass size={12} aria-hidden="true" /> : null}
                    <span>{entry.phase}</span>
                  </span>
                  <h4 className="timeline-title">{entry.title}</h4>
                  <p className="timeline-desc">{entry.description}</p>
                </div>
              </li>
            ))}
          </ol>
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Experience.css`

```css
.exp-dossier {
  padding: 26px;
}

.exp-banner {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding-bottom: 22px;
  margin-bottom: 24px;
  border-bottom: 1px solid var(--border-grey);
}

@media (min-width: 780px) {
  .exp-banner {
    flex-direction: row;
    align-items: flex-start;
    justify-content: space-between;
  }
}

.exp-banner-left {
  display: flex;
  align-items: flex-start;
  gap: 14px;
}

.exp-icon {
  width: 44px;
  height: 44px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  color: var(--ink-primary);
  flex-shrink: 0;
}

.exp-org {
  margin: 8px 0 3px;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--ink-primary);
  line-height: 1.25;
}

.exp-role {
  margin: 0;
  font-size: 0.94rem;
  color: var(--ink-secondary);
}

.exp-role strong {
  color: var(--ink-primary);
}

.exp-context-pill {
  align-self: flex-start;
  font-size: 0.72rem;
  letter-spacing: 0.06em;
  color: var(--brown-deep);
  background-color: var(--brown-tint);
  border: 1px solid rgba(164, 119, 92, 0.45);
  padding: 5px 10px;
  border-radius: var(--radius-xs);
}

.exp-timeline {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 18px;
}

@media (min-width: 820px) {
  .exp-timeline {
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
  }
}

.timeline-node {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 18px;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
}

.timeline-node.is-placeholder {
  border-style: dashed;
  border-color: var(--border-strong);
  background-color: var(--bg-subtle);
}

.timeline-marker {
  width: 30px;
  height: 30px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-paper);
  border: 1px solid var(--border-strong);
  border-radius: var(--radius-xs);
  flex-shrink: 0;
}

.timeline-num {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--brown-deep);
}

.timeline-content {
  min-width: 0;
  display: grid;
  gap: 5px;
}

.timeline-phase {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  color: var(--sage-deep);
}

.timeline-node.is-placeholder .timeline-phase {
  color: var(--brown-deep);
}

.timeline-title {
  margin: 0;
  font-size: 0.99rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.timeline-desc {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.58;
  color: var(--ink-secondary);
}
```

## `src/sections/Education.jsx`

```jsx
import React from 'react';
import { GraduationCap, MapPin, Award } from 'lucide-react';
import { profile } from '../data/profile';
import { SectionHeader } from '../components/SectionHeader';
import './Education.css';

export function Education() {
  return (
    <section id="education" className="section" aria-labelledby="education-heading">
      <div className="container">
        <SectionHeader
          index="06"
          label="EDUCATION"
          titleId="education-heading"
          title="Academic Record & Progression"
          lead="Formal undergraduate foundation in Cyber and Digital Science at MIT Arts, Commerce & Science College (MIT ACSC), Alandi."
        />

        <div className="education-layout">
          <aside className="edu-highlight editorial-card">
            <div className="edu-highlight-head">
              <span className="edu-icon" aria-hidden="true">
                <GraduationCap size={22} />
              </span>
              <span className="tag tag-brown">CURRENT DEGREE</span>
            </div>

            <h3 className="edu-institution">{profile.education.institution}</h3>
            <p className="edu-program">{profile.education.program}</p>

            <div className="edu-metrics-grid">
              <div className="edu-metric-box">
                <span className="edu-metric-label mono">
                  <Award size={12} aria-hidden="true" />
                  <span>ACADEMIC CGPA</span>
                </span>
                <span className="edu-metric-value">{profile.education.cgpa}</span>
              </div>
              <div className="edu-metric-box">
                <span className="edu-metric-label mono">
                  <MapPin size={12} aria-hidden="true" />
                  <span>CAMPUS</span>
                </span>
                <span className="edu-metric-loc">{profile.education.location}</span>
              </div>
            </div>
          </aside>

          <ol className="edu-timeline editorial-card">
            {profile.education.timeline.map((step, index) => (
              <li key={step.stage} className="edu-step">
                <div className="edu-step-rail" aria-hidden="true">
                  <span className="edu-step-dot" />
                  {index < profile.education.timeline.length - 1 ? (
                    <span className="edu-step-line" />
                  ) : null}
                </div>
                <div className="edu-step-body">
                  <span className="edu-step-stage mono">{step.stage}</span>
                  <h4 className="edu-step-title">{step.title}</h4>
                  <p className="edu-step-inst mono">{step.institution}</p>
                  <p className="edu-step-detail">{step.detail}</p>
                </div>
              </li>
            ))}
          </ol>
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Education.css`

```css
.education-layout {
  display: grid;
  gap: 24px;
}

@media (min-width: 960px) {
  .education-layout {
    grid-template-columns: 0.85fr 1.15fr;
    gap: 28px;
    align-items: start;
  }
}

.edu-highlight,
.edu-timeline {
  padding: 26px;
}

.edu-highlight-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 18px;
}

.edu-icon {
  width: 44px;
  height: 44px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  color: var(--ink-primary);
}

.edu-institution {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
  line-height: 1.28;
  color: var(--ink-primary);
}

.edu-program {
  margin: 8px 0 0;
  font-size: 0.96rem;
  font-weight: 600;
  color: var(--sage-deep);
}

.edu-metrics-grid {
  margin-top: 22px;
  padding-top: 18px;
  border-top: 1px solid var(--border-grey);
  display: grid;
  grid-template-columns: 120px 1fr;
  gap: 12px;
}

.edu-metric-box {
  padding: 12px;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
}

.edu-metric-label {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 0.67rem;
  letter-spacing: 0.06em;
  color: var(--ink-muted);
  margin-bottom: 4px;
}

.edu-metric-value {
  display: block;
  font-size: 1.4rem;
  font-weight: 800;
  color: var(--ink-primary);
  line-height: 1.1;
}

.edu-metric-loc {
  display: block;
  font-size: 0.86rem;
  font-weight: 600;
  color: var(--ink-primary);
  line-height: 1.35;
}

.edu-timeline {
  list-style: none;
  margin: 0;
  display: grid;
  gap: 0;
}

.edu-step {
  display: grid;
  grid-template-columns: 22px 1fr;
  gap: 16px;
}

.edu-step-rail {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 5px;
}

.edu-step-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background-color: var(--brown);
  border: 2px solid var(--bg-paper);
  box-shadow: 0 0 0 1px var(--brown);
  flex-shrink: 0;
}

.edu-step-line {
  width: 1px;
  flex: 1;
  background-color: var(--border-strong);
  margin: 6px 0;
}

.edu-step-body {
  padding-bottom: 24px;
}

.edu-step:last-child .edu-step-body {
  padding-bottom: 0;
}

.edu-step-stage {
  display: block;
  font-size: 0.71rem;
  font-weight: 600;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  color: var(--brown-deep);
  margin-bottom: 4px;
}

.edu-step-title {
  margin: 0;
  font-size: 1.02rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.edu-step-inst {
  margin: 3px 0 8px;
  font-size: 0.77rem;
  color: var(--ink-muted);
}

.edu-step-detail {
  margin: 0;
  font-size: 0.9rem;
  line-height: 1.58;
  color: var(--ink-secondary);
}
```

## `src/sections/Platforms.jsx`

```jsx
import React from 'react';
import { ArrowUpRight } from 'lucide-react';
import { platforms } from '../data/platforms';
import { SectionHeader } from '../components/SectionHeader';
import { PlatformIcon } from '../components/Icons';
import './Platforms.css';

export function Platforms() {
  return (
    <section id="platforms" className="section" aria-labelledby="platforms-heading">
      <div className="container">
        <SectionHeader
          index="07"
          label="CYBERSECURITY PROFILES"
          titleId="platforms-heading"
          title="Find Me Across Cybersecurity Platforms"
          lead="Verified public profiles across source code hosting, hands-on security labs, vulnerability research platforms, and professional networking—without inflated badges or rankings."
        />

        <div className="platforms-grid">
          {platforms.map((platform) => (
            <a
              key={platform.id}
              href={platform.url}
              target="_blank"
              rel="noopener noreferrer"
              className="platform-card editorial-card"
            >
              <div className="platform-top">
                <span className="platform-icon" aria-hidden="true">
                  <PlatformIcon iconKey={platform.iconKey} size={20} />
                </span>
                <span className="platform-category mono">{platform.category}</span>
                <ArrowUpRight size={16} className="platform-ext" aria-hidden="true" />
              </div>

              <div className="platform-body">
                <h3 className="platform-name">{platform.name}</h3>
                <p className="platform-handle mono">{platform.handle}</p>
                <p className="platform-desc">{platform.description}</p>
              </div>
            </a>
          ))}
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Platforms.css`

```css
.platforms-grid {
  display: grid;
  gap: 16px;
}

@media (min-width: 600px) {
  .platforms-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .platforms-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.platform-card {
  padding: 20px;
  text-decoration: none;
  display: flex;
  flex-direction: column;
  gap: 14px;
  transition:
    border-color 180ms var(--ease-editorial),
    transform 180ms var(--ease-editorial),
    box-shadow 180ms var(--ease-editorial);
}

.platform-card:hover {
  border-color: var(--ink-primary);
  transform: translateY(-2px);
}

.platform-top {
  display: flex;
  align-items: center;
  gap: 10px;
}

.platform-icon {
  width: 38px;
  height: 38px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  color: var(--ink-primary);
  border-radius: var(--radius-xs);
  flex-shrink: 0;
}

.platform-category {
  font-size: 0.7rem;
  color: var(--brown-deep);
  letter-spacing: 0.04em;
}

.platform-ext {
  margin-left: auto;
  color: var(--ink-muted);
  transition: transform 180ms ease, color 180ms ease;
}

.platform-card:hover .platform-ext {
  color: var(--ink-primary);
  transform: translate(2px, -2px);
}

.platform-body {
  display: grid;
  gap: 4px;
}

.platform-name {
  margin: 0;
  font-size: 1.08rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.platform-handle {
  margin: 0;
  font-size: 0.78rem;
  color: var(--sage-deep);
}

.platform-desc {
  margin: 6px 0 0;
  font-size: 0.87rem;
  line-height: 1.5;
  color: var(--ink-secondary);
}
```

## `src/sections/GitHubRepos.jsx`

```jsx
import React from 'react';
import {
  ExternalLink,
  RefreshCw,
  FolderGit2,
  Star,
  AlertTriangle,
  Inbox,
  Code2,
  Calendar,
} from 'lucide-react';
import { profile } from '../data/profile';
import { useGitHubRepos } from '../hooks/useGitHubRepos';
import { SectionHeader } from '../components/SectionHeader';
import './GitHubRepos.css';

function formatDate(isoDate) {
  if (!isoDate) return '—';
  try {
    return new Intl.DateTimeFormat('en-IN', {
      year: 'numeric',
      month: 'short',
      day: 'numeric',
    }).format(new Date(isoDate));
  } catch {
    return isoDate.slice(0, 10);
  }
}

export function GitHubRepos() {
  const { user, repos, status, errorMessage, retry } = useGitHubRepos(profile.githubUsername);

  return (
    <section id="repositories" className="section" aria-labelledby="repos-heading">
      <div className="container">
        <SectionHeader
          index="08"
          label="GITHUB REPOSITORIES"
          titleId="repos-heading"
          title="Live Public GitHub Repositories"
          lead="Fetched dynamically from the public GitHub REST API. New public repositories pushed to @dhanshrikudekar439-png appear here automatically—with zero hardcoded stars or contributions."
        />

        <div className="gh-profile-strip editorial-card">
          <div className="gh-profile-left">
            <span className="gh-icon-box" aria-hidden="true">
              <FolderGit2 size={20} />
            </span>
            <div>
              <div className="gh-handle-row">
                <h3 className="gh-display-name">
                  {user?.name || profile.shortName}
                </h3>
                <span className="mono gh-username">
                  @{user?.login || profile.githubUsername}
                </span>
                <span
                  className={`tag ${
                    status === 'success'
                      ? 'tag-sage'
                      : status === 'error'
                      ? 'tag-brown'
                      : 'tag-neutral'
                  }`}
                >
                  {status === 'success'
                    ? `LIVE API · ${repos.length} PUBLIC ${repos.length === 1 ? 'REPO' : 'REPOS'}`
                    : status === 'loading'
                    ? 'FETCHING GITHUB API...'
                    : 'API UNAVAILABLE'}
                </span>
              </div>
              {user?.bio ? <p className="gh-bio">{user.bio}</p> : null}
            </div>
          </div>

          <div className="gh-profile-actions">
            <button
              type="button"
              className="btn btn-ghost btn-sm"
              onClick={retry}
              disabled={status === 'loading'}
            >
              <RefreshCw
                size={14}
                className={status === 'loading' ? 'spin-icon' : ''}
                aria-hidden="true"
              />
              <span>{status === 'loading' ? 'Refreshing...' : 'Refresh'}</span>
            </button>
            <a
              href={profile.githubUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="btn btn-secondary btn-sm"
            >
              <span>Explore GitHub</span>
              <ExternalLink size={14} aria-hidden="true" />
            </a>
          </div>
        </div>

        {status === 'loading' ? (
          <div className="repos-grid" aria-live="polite" aria-busy="true">
            {[1, 2].map((skeleton) => (
              <div key={skeleton} className="repo-card editorial-card repo-skeleton">
                <div className="skeleton-line skeleton-tag" />
                <div className="skeleton-line skeleton-title" />
                <div className="skeleton-line skeleton-text" />
                <div className="skeleton-line skeleton-text short" />
                <div className="skeleton-foot" />
              </div>
            ))}
          </div>
        ) : null}

        {status === 'error' ? (
          <div className="repo-state-box editorial-card" role="alert">
            <div className="repo-state-icon" aria-hidden="true">
              <AlertTriangle size={20} />
            </div>
            <div className="repo-state-body">
              <h4>Unable to Load GitHub Repositories Dynamically</h4>
              <p>{errorMessage}</p>
              <div className="repo-state-actions">
                <button type="button" className="btn btn-primary btn-sm" onClick={retry}>
                  <RefreshCw size={14} aria-hidden="true" />
                  <span>Retry API Request</span>
                </button>
                <a
                  href={profile.githubUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="btn btn-secondary btn-sm"
                >
                  <span>Open GitHub Profile Directly</span>
                  <ExternalLink size={14} aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        ) : null}

        {status === 'success' && repos.length === 0 ? (
          <div className="repo-state-box editorial-card">
            <div className="repo-state-icon" aria-hidden="true">
              <Inbox size={20} />
            </div>
            <div className="repo-state-body">
              <h4>No Public Repositories Found</h4>
              <p>
                The GitHub REST API returned zero public repositories for{' '}
                <code className="mono">@{profile.githubUsername}</code> at this time.
              </p>
              <div className="repo-state-actions">
                <a
                  href={profile.githubUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="btn btn-secondary btn-sm"
                >
                  <span>Visit GitHub Profile</span>
                  <ExternalLink size={14} aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        ) : null}

        {status === 'success' && repos.length > 0 ? (
          <div className="repos-grid">
            {repos.map((repo) => (
              <article key={repo.id} className="repo-card editorial-card">
                <div className="repo-top">
                  <div className="repo-title-row">
                    <h4 className="repo-name">{repo.name}</h4>
                    {repo.fork ? <span className="tag tag-neutral">FORK</span> : null}
                  </div>
                </div>

                <p className="repo-desc">
                  {repo.description
                    ? repo.description
                    : 'No repository description provided on GitHub.'}
                </p>

                <div className="repo-meta-row mono">
                  {repo.language ? (
                    <span className="repo-meta-chip">
                      <Code2 size={13} aria-hidden="true" />
                      <span>{repo.language}</span>
                    </span>
                  ) : null}

                  <span className="repo-meta-chip">
                    <Star size={13} aria-hidden="true" />
                    <span>
                      {repo.stargazers_count}{' '}
                      {repo.stargazers_count === 1 ? 'star' : 'stars'}
                    </span>
                  </span>

                  <span className="repo-meta-chip">
                    <Calendar size={13} aria-hidden="true" />
                    <span>Updated {formatDate(repo.updated_at)}</span>
                  </span>
                </div>

                <div className="repo-actions">
                  <a
                    href={repo.html_url}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="btn btn-secondary btn-sm"
                  >
                    <span>View Repository</span>
                    <ExternalLink size={14} aria-hidden="true" />
                  </a>
                </div>
              </article>
            ))}
          </div>
        ) : null}
      </div>
    </section>
  );
}
```

## `src/sections/GitHubRepos.css`

```css
.gh-profile-strip {
  padding: 20px 22px;
  margin-bottom: 22px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (min-width: 860px) {
  .gh-profile-strip {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
}

.gh-profile-left {
  display: flex;
  align-items: flex-start;
  gap: 14px;
}

.gh-icon-box {
  width: 40px;
  height: 40px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  color: var(--ink-primary);
  flex-shrink: 0;
}

.gh-handle-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 12px;
}

.gh-display-name {
  margin: 0;
  font-size: 1.08rem;
  font-weight: 700;
  color: var(--ink-primary);
}

.gh-username {
  font-size: 0.82rem;
  color: var(--ink-muted);
}

.gh-bio {
  margin: 6px 0 0;
  font-size: 0.88rem;
  color: var(--ink-secondary);
  max-width: 68ch;
}

.gh-profile-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  flex-shrink: 0;
}

.spin-icon {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (prefers-reduced-motion: reduce) {
  .spin-icon {
    animation: none;
  }
}

.repos-grid {
  display: grid;
  gap: 18px;
}

@media (min-width: 760px) {
  .repos-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

.repo-card {
  padding: 22px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.repo-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.repo-name {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--ink-primary);
  word-break: break-word;
}

.repo-desc {
  margin: 0;
  font-size: 0.91rem;
  line-height: 1.55;
  color: var(--ink-secondary);
}

.repo-meta-row {
  margin-top: auto;
  padding-top: 12px;
  border-top: 1px solid var(--border-grey);
  display: flex;
  flex-wrap: wrap;
  gap: 10px 16px;
  font-size: 0.74rem;
  color: var(--ink-muted);
}

.repo-meta-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.repo-actions {
  padding-top: 4px;
}

/* Loading Skeleton */
.repo-skeleton {
  gap: 12px;
}

.skeleton-line {
  height: 14px;
  background-color: var(--bg-subtle);
  border-radius: var(--radius-xs);
}

.skeleton-tag {
  width: 96px;
  height: 20px;
}

.skeleton-title {
  width: 60%;
  height: 22px;
}

.skeleton-text {
  width: 100%;
}

.skeleton-text.short {
  width: 72%;
}

.skeleton-foot {
  margin-top: 10px;
  height: 30px;
  width: 140px;
  background-color: var(--bg-subtle);
  border-radius: var(--radius-xs);
}

/* Error & Empty State Box */
.repo-state-box {
  padding: 26px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

@media (min-width: 640px) {
  .repo-state-box {
    flex-direction: row;
    align-items: flex-start;
    gap: 18px;
  }
}

.repo-state-icon {
  width: 42px;
  height: 42px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--brown-tint);
  border: 1px solid rgba(164, 119, 92, 0.45);
  border-radius: var(--radius-xs);
  color: var(--brown-deep);
  flex-shrink: 0;
}

.repo-state-body h4 {
  margin: 0 0 6px;
  font-size: 1.05rem;
  color: var(--ink-primary);
}

.repo-state-body p {
  margin: 0 0 16px;
  font-size: 0.91rem;
  color: var(--ink-secondary);
  max-width: 62ch;
}

.repo-state-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
```

## `src/sections/Contact.jsx`

```jsx
import React, { useState } from 'react';
import { Mail, Copy, Check, ArrowUpRight, MapPin } from 'lucide-react';
import { profile } from '../data/profile';
import { platforms } from '../data/platforms';
import { SectionHeader } from '../components/SectionHeader';
import { ResumeButton } from '../components/ResumeButton';
import './Contact.css';

export function Contact() {
  const [copied, setCopied] = useState(false);

  const handleCopyEmail = async () => {
    try {
      await navigator.clipboard.writeText(profile.email);
      setCopied(true);
      setTimeout(() => setCopied(false), 2200);
    } catch {
      setCopied(false);
    }
  };

  return (
    <section id="contact" className="section contact-section" aria-labelledby="contact-heading">
      <div className="container">
        <SectionHeader
          index="09"
          label="CONTACT"
          titleId="contact-heading"
          title="Let's Connect & Grow Together."
          lead="Open to cybersecurity internship opportunities, digital forensics project discussions, academic collaboration, and constructive feedback."
        />

        <div className="contact-layout">
          <div className="contact-primary editorial-card">
            <span className="mono contact-eyebrow">DIRECT EMAIL</span>
            <a href={`mailto:${profile.email}`} className="contact-email-link">
              {profile.email}
            </a>
            <p className="contact-note">
              Reach out directly by email for internship inquiries, academic demonstrations, or
              technical conversations.
            </p>

            <div className="contact-actions">
              <a href={`mailto:${profile.email}`} className="btn btn-primary">
                <Mail size={16} aria-hidden="true" />
                <span>Email Me</span>
              </a>

              <button type="button" className="btn btn-secondary" onClick={handleCopyEmail}>
                {copied ? (
                  <>
                    <Check size={16} aria-hidden="true" />
                    <span>Copied Email</span>
                  </>
                ) : (
                  <>
                    <Copy size={16} aria-hidden="true" />
                    <span>Copy Address</span>
                  </>
                )}
              </button>

              <ResumeButton
                label="Download Resume"
                iconSize={16}
                className="btn btn-ghost"
              />
            </div>

            <div className="contact-location mono">
              <MapPin size={14} aria-hidden="true" />
              <span>{profile.location}</span>
            </div>
          </div>

          <div className="contact-links-card editorial-card">
            <span className="mono contact-eyebrow">GITHUB, LINKEDIN &amp; LEARNING PROFILES</span>
            <ul className="contact-profile-list">
              {platforms.map((item) => (
                <li key={item.id}>
                  <a
                    href={item.url}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="contact-profile-row"
                  >
                    <span className="cp-name">{item.name}</span>
                    <span className="cp-handle mono">{item.handle}</span>
                    <ArrowUpRight size={15} className="cp-arrow" aria-hidden="true" />
                  </a>
                </li>
              ))}
            </ul>
          </div>
        </div>
      </div>
    </section>
  );
}
```

## `src/sections/Contact.css`

```css
.contact-layout {
  display: grid;
  gap: 24px;
}

@media (min-width: 880px) {
  .contact-layout {
    grid-template-columns: 1.1fr 0.9fr;
    gap: 28px;
  }
}

.contact-primary,
.contact-links-card {
  padding: 26px;
}

.contact-eyebrow {
  display: block;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--sage-deep);
  margin-bottom: 12px;
}

.contact-email-link {
  display: inline-block;
  font-size: clamp(1.15rem, 2.2vw, 1.5rem);
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--ink-primary);
  text-decoration: none;
  border-bottom: 1px solid var(--brown);
  padding-bottom: 4px;
  word-break: break-word;
}

.contact-email-link:hover {
  color: var(--brown-deep);
}

.contact-note {
  margin: 14px 0 0;
  color: var(--ink-secondary);
  font-size: 0.94rem;
  max-width: 50ch;
}

.contact-actions {
  margin-top: 22px;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.contact-location {
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid var(--border-grey);
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 0.78rem;
  color: var(--ink-muted);
}

.contact-profile-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
}

.contact-profile-row {
  display: grid;
  grid-template-columns: 118px 1fr auto;
  align-items: center;
  gap: 10px;
  padding: 11px 6px;
  text-decoration: none;
  border-bottom: 1px solid var(--border-grey);
  transition: background-color 150ms ease;
}

.contact-profile-list li:last-child .contact-profile-row {
  border-bottom: none;
}

.contact-profile-row:hover {
  background-color: var(--bg-canvas);
}

.cp-name {
  font-size: 0.92rem;
  font-weight: 600;
  color: var(--ink-primary);
}

.cp-handle {
  font-size: 0.77rem;
  color: var(--ink-muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.cp-arrow {
  color: var(--brown-deep);
}
```

## `src/sections/Footer.jsx`

```jsx
import React from 'react';
import { Github, Linkedin, Mail } from 'lucide-react';
import { profile } from '../data/profile';
import './Footer.css';

export function Footer() {
  const currentYear = new Date().getFullYear();

  return (
    <footer className="site-footer">
      <div className="container footer-inner">
        <div className="footer-left">
          <p className="footer-name">{profile.fullName.toUpperCase()}</p>
          <p className="footer-tagline mono">
            Cybersecurity | Digital Forensics | Continuous Learning
          </p>
          <p className="footer-copyright mono">
            &copy; {currentYear} {profile.fullName} · {profile.location}
          </p>
        </div>

        <div className="footer-right">
          <nav className="footer-links" aria-label="Footer links">
            <a
              href={profile.githubUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="footer-social-link"
            >
              <Github size={15} aria-hidden="true" />
              <span>GitHub</span>
            </a>
            <a
              href={profile.linkedinUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="footer-social-link"
            >
              <Linkedin size={15} aria-hidden="true" />
              <span>LinkedIn</span>
            </a>
            <a href={`mailto:${profile.email}`} className="footer-social-link">
              <Mail size={15} aria-hidden="true" />
              <span>Email</span>
            </a>
          </nav>

          <a href="#home" className="footer-top-link mono">
            Back to top &uarr;
          </a>
        </div>
      </div>
    </footer>
  );
}
```

## `src/sections/Footer.css`

```css
.site-footer {
  border-top: 1px solid var(--border-grey);
  background-color: var(--bg-paper);
  padding: 36px 0;
}

.footer-inner {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

@media (min-width: 780px) {
  .footer-inner {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
}

.footer-name {
  margin: 0;
  font-size: 1rem;
  font-weight: 800;
  letter-spacing: 0.02em;
  color: var(--ink-primary);
}

.footer-tagline {
  margin: 5px 0 0;
  font-size: 0.78rem;
  color: var(--sage-deep);
}

.footer-copyright {
  margin: 8px 0 0;
  font-size: 0.73rem;
  color: var(--ink-muted);
}

.footer-right {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

@media (min-width: 780px) {
  .footer-right {
    align-items: flex-end;
    text-align: right;
  }
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.footer-social-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 11px;
  font-size: 0.84rem;
  font-weight: 600;
  text-decoration: none;
  color: var(--ink-primary);
  background-color: var(--bg-canvas);
  border: 1px solid var(--border-grey);
  border-radius: var(--radius-xs);
  transition: border-color 160ms ease, background-color 160ms ease;
}

.footer-social-link:hover {
  border-color: var(--ink-primary);
  background-color: var(--bg-subtle);
}

.footer-top-link {
  font-size: 0.76rem;
  color: var(--brown-deep);
  text-decoration: none;
}

.footer-top-link:hover {
  text-decoration: underline;
  text-underline-offset: 4px;
}
```

## `public/favicon/favicon.svg`

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" fill="none">
  <rect width="64" height="64" rx="6" fill="#252B29" />
  <rect x="6" y="6" width="52" height="52" rx="3" stroke="#718477" stroke-width="1.5" stroke-opacity="0.7" />
  <path d="M18 14V10H14M46 10H50V14M14 50V54H18M50 50V54H46" stroke="#A4775C" stroke-width="1.5" stroke-linecap="square" />
  <text x="32" y="38" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="18" font-weight="600" letter-spacing="1" fill="#F3F0E9">DK</text>
</svg>
```

## `public/images/profile-placeholder.svg`

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 460" fill="none" role="img" aria-labelledby="portrait-title portrait-desc">
  <title id="portrait-title">Dhanashri Bhaguji Kudekar — Portrait Placeholder</title>
  <desc id="portrait-desc">Editorial portrait placeholder frame ready to be replaced with an actual photograph.</desc>

  <!-- Warm paper backdrop -->
  <rect width="400" height="460" fill="#EAE5DA" />
  <rect x="16" y="16" width="368" height="428" stroke="#B9B1A3" stroke-width="1" />

  <!-- Subtle architectural grid lines -->
  <line x1="200" y1="16" x2="200" y2="444" stroke="#D7D1C5" stroke-width="1" stroke-dasharray="4 4" />
  <line x1="16" y1="210" x2="384" y2="210" stroke="#D7D1C5" stroke-width="1" stroke-dasharray="4 4" />

  <!-- Editorial crop marks -->
  <path d="M28 40V28H40M360 28H372V40M28 420V432H40M360 432H372V420" stroke="#A4775C" stroke-width="1.5" />

  <!-- Minimalist portrait silhouette -->
  <circle cx="200" cy="176" r="54" fill="#FAF8F4" stroke="#252B29" stroke-width="1.5" />
  <path d="M104 374C104 313.249 146.981 264 200 264C253.019 264 296 313.249 296 374V444H104V374Z" fill="#FAF8F4" stroke="#252B29" stroke-width="1.5" />

  <!-- Monogram badge inside portrait -->
  <circle cx="200" cy="176" r="38" stroke="#718477" stroke-width="1" stroke-dasharray="3 3" />
  <text x="200" y="185" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="24" font-weight="600" letter-spacing="3" fill="#252B29">DBK</text>

  <!-- Subtle editorial caption strip -->
  <rect x="76" y="392" width="248" height="32" fill="#F3F0E9" stroke="#B9B1A3" stroke-width="1" />
  <text x="200" y="412" text-anchor="middle" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" font-size="11" font-weight="500" letter-spacing="1.4" fill="#48504D">PORTRAIT PLACEHOLDER // 4:5</text>
</svg>
```

