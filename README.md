# Saad Bin Mahmood — Portfolio

A single-page personal portfolio website built using AI-assisted prompt engineering
as part of the Panaversity **"Markdown In, HTML Out"** course (Lecture 6 Task).

---

## Live Demo

🔗 [https://saadbinmehmood.github.io/my-portfolio/](https://saadbinmehmood.github.io/my-portfolio/)

> _Update this link after GitHub Pages deployment (see deployment steps below)_

---

## About the Project

This portfolio showcases 15+ years of experience in fiber optics, national telecom
infrastructure, and Python/AI automation. It is built as a **single self-contained HTML
file** with zero external dependencies — fully functional when:

- Opened as a local file (`file://`) on desktop browsers
- Shared via WhatsApp on iOS (WKWebView) and Android
- Published online via GitHub Pages

---

## Sections

| Section | Contents |
|---|---|
| **Hero** | Profile photo, name, title, rotating tagline, CTA buttons |
| **About** | Professional summary and career highlights |
| **Skills** | Grouped by domain: Languages & AI · Telecom & Fiber · Tools · DevOps · Management |
| **Projects** | 6 key projects with tech tags and view links |
| **Experience** | 4-role career timeline spanning 20 years |
| **Education** | BE from UCET Mirpur (Gold Medalist) |
| **Contact** | Email · WhatsApp · GitHub · LinkedIn · Location |

---

## Tech Stack

- **HTML5 · CSS3 · Vanilla JavaScript** — no frameworks, no libraries
- **Zero CDN dependencies** — works fully offline and on `file://` protocol
- **Inline SVG icons** — no icon fonts
- **System font stack** — no Google Fonts required
- **CSS keyframe animations** — rotating tagline, section fade-in
- **WhatsApp iOS WKWebView compatible** — tested and verified

---

## How to View Locally

Open `index.html` directly in any browser — no server needed.

Works on:
- Desktop: Chrome, Firefox, Edge, Safari
- Mobile: iOS Safari, Android Chrome
- In-app: WhatsApp iOS, WhatsApp Android

---

## How to Deploy on GitHub Pages

1. Create a new GitHub repository (e.g. `my-portfolio`)
2. Upload `index.html` as the root file of the repository
3. Go to **Settings → Pages → Branch: main → Folder: / (root) → Save**
4. GitHub will publish the site at `https://saadbinmehmood.github.io/my-portfolio/`
5. Update the Live Demo link at the top of this README
6. Update the `og:url` meta tag and Live Demo button URL inside `index.html`

---

## Prompt Engineering Log

This portfolio was built through **6 iterative prompt cycles**. Each prompt was
scored on four criteria before implementation:

- **Requirement Fulfillment** — does it cover all assignment requirements?
- **Prompt Clarity** — is it specific enough to produce the right output?
- **Visual Appeal** — will the output look professional?
- **Cross-platform Compatibility** — Browser / iOS / Android / WhatsApp

Minimum score to proceed: **9/10** on all criteria.

---

### Iteration 1 — Initial Portfolio Generation

**Score:** 6/10  
**Goal:** Generate a basic one-page portfolio from CV details and assignment requirements.

**Prompt used:**
```
Turn this Markdown into a clean, mobile-friendly one-page portfolio website in HTML.
Include sections: Name, About Me, Skills, Projects, Contact.
Use a professional colour theme. Give me a single HTML file.
```

**Result:** Working HTML with all required sections and a dark navy/teal colour theme.  
**Issues found:** CDN dependencies (Google Fonts, Font Awesome) failed on `file://`
protocol. Content used `opacity: 0` defaults — invisible on WhatsApp iOS.

---

### Iteration 2 — Cross-Platform Compatibility Investigation

**Score:** 6.5/10  
**Goal:** Identify why content was invisible on WhatsApp iOS and fix root causes.

**Prompt used:**
```
The portfolio looks good in a desktop browser but most content is invisible on
WhatsApp iOS. Sections and nav tabs at the top are also not visible while scrolling.
Diagnose these issues, fix them, and recreate the prompt.
Score ≥9/10 before building — do not touch the existing file.
```

**Root causes identified:**
- CDN font/icon libraries blocked on `file://` in iOS WKWebView
- `opacity: 0` CSS defaults waiting for IntersectionObserver (unreliable in WKWebView)
- `position: fixed` unreliable for the mobile menu in WKWebView

---

### Iteration 3 — Zero CDN, Always-Visible Content

**Score:** 9/10  
**Goal:** Enforce zero external dependencies and guarantee all content is visible on load.

**Prompt used:**
```
Rewrite the portfolio HTML with these absolute rules:
(1) Zero CDN — no Google Fonts, no Font Awesome, no external scripts
(2) All content must have opacity:1 on load — no IntersectionObserver, no scroll-reveal
(3) Replace all icon fonts with inline SVG
(4) Use system font stack only
(5) Hardcode all hex colour values — no CSS var()
Score all 4 criteria ≥9/10 before building.
```

**Result:** New file with guaranteed visible content. CDN and opacity issues resolved.

---

### Iteration 4 — iOS WKWebView Hamburger & Mobile Menu Fix

**Score:** 9.5/10  
**Goal:** Fix mobile navigation failures specific to iOS WhatsApp WKWebView.

**Prompt used:**
```
Fix these WKWebView-specific issues:
(1) Hamburger button unresponsive on iOS — replace e.stopPropagation() with
    btn.contains(e.target) check which is reliable in WKWebView
(2) Mobile dropdown uses position:fixed which is unreliable in WKWebView —
    move the mobile menu INSIDE <nav> as a normal-flow flex column element
(3) Use position:-webkit-sticky; position:sticky for the nav bar itself
```

**Result:** Hamburger fully functional on iOS WhatsApp. Mobile menu opens and closes
reliably across all tested devices.

---

### Iteration 5 — Rotating Tagline & Footer Year Fix

**Score:** 9.5/10  
**Goal:** Fix two visual bugs — overlapping tagline phrases and wrong copyright year.

**Prompt used:**
```
Fix two remaining issues:
(1) Rotating tagline shows two phrases simultaneously — redesign with coordinated
    keyframes using a strict 9-second cycle where only one of three phrases is
    visible per time slot. Phrase 1 must have opacity:1 as a CSS fallback
    so content shows even if animation fails.
(2) Footer copyright year shows 2025 — change to 2026.
```

**Result:** Clean single-phrase tagline rotation. All cross-platform testing confirmed.

---

### Iteration 6 — Assignment Gap Analysis & Final Enhancements

**Score:** 9.5/10  
**Goal:** Compare completed portfolio against Lecture6Task.pdf and add all missing items.

**Gap analysis findings:**
| Missing Item | Action Taken |
|---|---|
| No profile photo | Saad.JPG embedded as base64 circular photo |
| No GitHub link | GitHub button added to Contact section |
| No LinkedIn link | LinkedIn button added to Contact section |
| No city in Contact | "📍 Riyadh, Saudi Arabia" added below buttons |
| No live demo link | "Live Demo ↗" button added to Hero section |
| No project view links | "View →" link added to all 6 project cards |
| No README.md | This file created with full prompt log |

**Prompt used:**
```
Modify Profile.html with 6 surgical additions — do not rewrite the file:
(1) Embed Saad.JPG as base64 circular photo in hero section
(2) Add Live Demo button in hero linking to GitHub Pages URL
(3) Add GitHub button (https://github.com/saadbinmehmood) to Contact
(4) Add LinkedIn button to Contact
(5) Add "📍 Riyadh, Saudi Arabia" below contact buttons
(6) Add "View →" link to each of the 6 project cards
Mobile verification: all touch targets ≥44px, no horizontal overflow,
hero photo centred on small screens, CTA buttons stack vertically on mobile.
Also create README.md documenting all prompt iterations and deployment steps.
```

**Result:** `index.html` and `README.md` produced. All Lecture6Task requirements met.

---

## Author

**Saad Bin Mahmood**  
📧 [saadbinmehmood@gmail.com](mailto:saadbinmehmood@gmail.com)  
🐙 [github.com/saadbinmehmood](https://github.com/saadbinmehmood)  
💼 [linkedin.com/in/saad-mahmood-b36ba7aa](https://www.linkedin.com/in/saad-mahmood-b36ba7aa/)  
📍 Riyadh, Saudi Arabia

---

_Built through 6 AI prompt iterations as part of Panaversity Lecture 6 Task — "Markdown In, HTML Out"_
