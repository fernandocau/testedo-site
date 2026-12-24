# 🤖 História do Mascote do Android (Tech Curiosities)

A responsive informational web page built with **HTML5** and **CSS3** that tells the story of how the Android mascot (**Bugdroid**) was created—from Dan Morrill's early *Dandroids* sketch to Irina Blok's iconic final design.

---

## ✨ Features

* **Semantic HTML5 Layout:** Structured with `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, and `<footer>` for better accessibility and SEO.
* **Responsive Images:** Uses the `<picture>` and `<source>` elements to serve adapted images based on viewport width, plus fluid sizing for images and media.
* **Embedded Video Container:** Responsive 16:9-style YouTube iframe wrapper inside `.video`.
* **Custom Typography & Theme:** Uses CSS custom properties (`:root` variables) for an Android-inspired green color palette, fluid `clamp()` font sizing, and the variable **Satoshi** font via `@font-face`.
* **Interactive Styling:** Includes hover transitions on navigation links, custom list markers (`👉`) arranged in a 2-column grid for Android dessert versions, external link indicators (`🔗`), and `<abbr>` tooltips.

---

## 📂 Project Structure

Based on the file paths referenced in the HTML and CSS:

```text
.
├── index.html
├── style/
│   └── style.css
└── pacote-projeto-d010/
    ├── fonts/
    │   └── WEB/
    │       └── fonts/
    │           ├── Satoshi-Variable.woff2
    │           ├── Satoshi-Variable.woff
    │           └── Satoshi-Variable.ttf
    └── imagens/
        ├── favicon.ico
        ├── dan-droids.png
        ├── dan-droids.pg
        ├── irina-blok.jpg
        ├── irina-blok.pq
        └── bugdroid.png
