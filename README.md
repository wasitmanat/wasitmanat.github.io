# 🌐 Wasit Manat — Personal Portfolio

> A modern, fully responsive personal portfolio website for a Computer Science & Engineering student — built with pure HTML, CSS, and JavaScript. No frameworks and no build step. Just open `index.html` and go.

[![Live Demo](https://img.shields.io/badge/Live-Demo-00c9a7?style=flat-square&logo=github)](https://wasitmanat.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-wasitmanat-0f172a?style=flat-square&logo=github)](https://github.com/wasitmanat)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-wasitmanat-0a66c2?style=flat-square&logo=linkedin)](https://linkedin.com/in/wasitmanat)

---

## ✨ Features

- **Dark / Light Mode** — dark by default, toggle with one click, preference saved in `localStorage`
- **Typing Animation** — cycles through roles in the hero section
- **Scroll Fade-In** — staggered reveal animations on scroll using IntersectionObserver
- **Active Nav Highlight** — navbar link updates as you scroll through sections
- **Profile Photo** — falls back to an initials avatar if the image cannot load
- **Project Filtering** — filter cards by category (Web / C/C++ / Java / Data / Other)
- **Animated Skill Bars** — progress bars animate into view on scroll
- **Live GitHub Stats** — stats and top languages via `github-readme-stats`, streak via `github-readme-streak-stats`
- **Responsive** — mobile, tablet, and desktop layouts
- **Downloadable Resume** — direct PDF download button in hero
- **Visitor Counter** — live visit count in the footer
- **Contact Form (front end only)** — does not send messages until connected to Formspree or another backend
- **No frameworks** — no npm and no build step; fonts and icons load from Google Fonts and Font Awesome

---

## 🗂️ Project Structure

```
wasitmanat.github.io/
├── index.html           # Main HTML — all sections and content
├── styles.css           # All styling — variables, layout, animations, responsive
├── script.js            # Theme toggle, typing animation, scroll effects, filtering, visitor counter
├── wasit_manat.jpg      # Profile photo
├── CV__WASIT_MANAT.pdf  # Resume opened by the Resume button
├── LICENSE
└── README.md
```

---

## 🚀 Deploy on GitHub Pages

1. **Fork or push** this repo to your GitHub account
2. Go to **Settings → Pages**
3. Under **Source**, select `Deploy from a branch`
4. Choose `main` branch → `/ (root)` → click **Save**
5. Your site will be live at `https://<your-username>.github.io/<repo-name>`

> **Tip:** A repo named exactly `<your-username>.github.io` deploys to `https://<your-username>.github.io` directly. That is how this site is hosted.

---

## 🛠️ Customization Guide

### Change the Photo
Replace `wasit_manat.jpg` in the root folder (a square image works best). If the file is missing, the hero shows the initials avatar instead.

### Update the Resume
Replace `CV__WASIT_MANAT.pdf` and keep the same filename, or update the Resume link in `index.html`.

### Visitor Counter
The footer count uses the free [Abacus](https://abacus.jasoncameron.dev) service. It adds one visit per browser session on the live site only. Local previews show the count without adding to it.

If you fork this project, change `COUNTER_PATH` in `script.js` so you get your own count. If you use a custom domain, also update the `isLive` check, which only matches `.github.io` addresses.

### Connect the Contact Form
The form currently only simulates sending, so **messages are not delivered**. To make it real, sign up at [formspree.io](https://formspree.io) and replace `handleFormSubmit()` in `script.js`:

```js
async function handleFormSubmit(e) {
  e.preventDefault();
  const form = e.target;
  const btn = form.querySelector('button[type="submit"]');
  const success = document.getElementById('formSuccess');
  btn.disabled = true;

  try {
    const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
      method: 'POST',
      headers: { Accept: 'application/json' },
      body: new FormData(form),
    });
    if (!response.ok) throw new Error('Send failed');
    success.classList.add('show');
    form.reset();
  } catch (err) {
    alert('Sorry, your message could not be sent. Please email me instead.');
  } finally {
    btn.disabled = false;
  }
}
```

### Add a New Project
In `index.html`, duplicate any `.project-card` block inside `#projectsGrid` and update the content. Set `data-category` to `web`, `cpp`, `java`, `data`, or `other` for filtering:
```html
<div class="project-card fade-in" data-category="web">
  ...
</div>
```

### Update Typed Roles
In `script.js`, edit the `phrases` array:
```js
const phrases = [
  'CSE Student',
  'Your Custom Role',
  ...
];
```

---

## 🎨 Design System

| Token | Value |
|---|---|
| Accent (light) | `#00c9a7` |
| Accent (dark) | `#64ffda` |
| Display font | DM Serif Display |
| Body font | Outfit |
| Mono font | DM Mono |
| Base radius | 12px |

All colors are managed via CSS custom properties in `:root` and `[data-theme="dark"]` — easy to retheme by changing a few variables at the top of `styles.css`.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Designed & built with ♥ in Dhaka, Bangladesh by <a href="https://github.com/wasitmanat">Wasit Manat</a></p>
