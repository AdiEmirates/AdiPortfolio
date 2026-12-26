# Aditya Bhandare — Developer Portfolio

A modern, responsive, and high-performance developer portfolio website built for **Aditya Bhandare**, a Full Stack .NET Developer with 2+ years of experience in BFSI and regulatory reporting systems (RBI OTCR, CCIL).

**Live Site:** [adiemirates.github.io/AdiPortfolio](https://adiemirates.github.io/AdiPortfolio/)

## ✨ Features

- **Dark / Light Mode:** Persistent theme toggle respecting system preferences via `localStorage`.
- **Responsive Design:** Mobile-first layout optimized for phones, tablets, and desktops.
- **Interactive Project Filtering:** Filter enterprise systems and work by category (`.NET & Backend`, `Full Stack`, `Data & Monitoring`).
- **Scroll-Reveal Animations:** Smooth transitions powered by `IntersectionObserver` with `prefers-reduced-motion` accessibility support.
- **Zero-Build Static Architecture:** Pure HTML5, CSS3, and Vanilla JavaScript—deploys directly to GitHub Pages with no bundler required.
- **SEO & Accessibility:** Semantic HTML5 landmarks, Open Graph metadata, skip-link navigation, and ARIA labels.

## 🛠 Tech Stack

- **Markup:** HTML5 (Semantic)
- **Styling:** CSS3 (Custom Properties, CSS Grid, Flexbox)
- **Scripting:** Vanilla JavaScript (ES6+)
- **Typography:** Inter & JetBrains Mono (Google Fonts)

## 📁 Project Structure

```text
AdiPortfolio/
├── index.html                  # Main HTML structure
├── styles.css                  # Design tokens, dark/light theme & layout
├── script.js                   # Theme toggle, filtering, scroll reveal & form logic
├── README.md                   # Project documentation
├── images/
│   └── Profilephoto.jpeg       # Keep your existing images folder here
└── PDF/
    ├── Aditya_Bhandare-Resume.pdf
    └── Barc internship.pdf
```

> **Note:** Make sure to copy your existing `images/` and `PDF/` folders into this directory before running locally or pushing to GitHub Pages.

## 🚀 Running Locally in VS Code

1. Open the extracted folder in **Visual Studio Code**.
2. Install the **Live Server** extension by Ritwick Dey (if not already installed).
3. Right-click `index.html` and select **Open with Live Server**.
4. Your portfolio will launch automatically at `http://127.0.0.1:5500`.

## 🌐 Deploying to GitHub Pages

1. Replace the files in your `AdiPortfolio` GitHub repository with these updated files (keeping `images/` and `PDF/`).
2. Commit and push to the `main` branch:
   ```bash
   git add .
   git commit -m "Upgrade portfolio UI/UX with dark/light mode and filtering"
   git push origin main
   ```
3. In GitHub, go to **Settings → Pages**, ensure **Source** is set to `Deploy from a branch` (`main` / `/ (root)`), and save.

## 📬 Contact

- **Email:** adityabhandare19@gmail.com
- **LinkedIn:** [linkedin.com/in/adityabhandare19](https://www.linkedin.com/in/adityabhandare19)
- **GitHub:** [github.com/adiemirates](https://github.com/adiemirates)
