<div align="center">

<img src="assets/banner.svg" alt="TeWei02.github.io" width="100%"/>

</div>
<div align="center">

[![線上試用 Live Demo](https://img.shields.io/badge/線上試用-Live_Demo-0d4f5e?style=for-the-badge&logo=githubpages&logoColor=white)](https://tewei02.github.io/)

</div>
**Language:** [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E4%B8%AD%E6%96%87%E7%89%88-blue?style=flat-square)](README.md) [![English](https://img.shields.io/badge/English-English-blue?style=flat-square)](README.en.md)

# TeWei02.github.io

Personal website and portfolio of Te-Wei Ko （柯德瑋）, founder of Modern Tech （摩登科技） in Tainan, Taiwan. His research centers on affective computing, cognitive science, interaction design, and accessible tactile interfaces, asking one question throughout: how can experience itself be computed and rebuilt?

## Live Site

<https://tewei02.github.io/>

## Features

- **Project showcase** with live links you can open and try directly.
- **Articles and publications** under `articles/` and `publications/`.
- **Measured benchmarks** under `benchmarks/`: self-measured performance numbers, including results unfavorable to the projects.
- **Services pages** under `services/` describing available services.
- **Dark / light theme** toggle.
- **Bilingual layout** in Traditional Chinese and English.
- **SEO**: Open Graph, Twitter Card, JSON-LD structured data, `sitemap.xml`, and `robots.txt`.
- **Responsive single-page design** that reads well on phone and desktop.

## Highlights

- **Project H.O.L.O.**: multi-sensory story reconstruction engine (ModernReader).
- **qbridge**: quantum computing simulator in C++ / Python.
- **sensory-shield**: neurodiversity-friendly Chrome extension.
- **iq-analysis-bot**: 48-question interactive IQ analysis quiz, live on GitHub Pages.
- **wildstream-guardian**: river water-quality monitoring platform (FastAPI).
- **Real-time Packet Monitoring**: traffic statistics system in Python.

## Quick Start

Open the live site above. To preview locally:

```bash
git clone https://github.com/TeWei02/TeWei02.github.io.git
cd TeWei02.github.io
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Pushing to the `main` branch publishes via GitHub Pages.

## Project Structure

```
TeWei02.github.io/
├── index.html        # Home page (single-page portfolio)
├── articles/         # Articles
├── publications/     # Publications
├── benchmarks/       # Benchmark data and pages
├── services/         # Services pages
├── css/              # Styles
├── js/               # Front-end logic
├── assets/           # README banner and assets
├── sitemap.xml
├── robots.txt
├── LICENSE
├── README.md
└── README.en.md
```

## Tech Stack

- HTML5 / CSS3 / Vanilla JavaScript
- CSS Custom Properties theme tokens (dark / light)
- Static hosting on GitHub Pages

## License

MIT License. See [LICENSE](LICENSE).
