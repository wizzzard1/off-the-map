# Off the Map — Trails of Catalonia

A responsive, accessible landing page for a fictional hiking guide in Catalonia. This project is the vanilla HTML and CSS implementation for IT Academy's responsive layout exercise.

## Design reference

- [Desktop design](design/desktop.png)
- [Mobile design](design/mobile.png)

## Technologies

- HTML5 semantic elements
- CSS3 Grid and Flexbox
- Mobile-first media queries (43.75rem and 64rem)
- Relative units and fluid typography with `clamp()`
- Git and GitHub

## Project structure

```text
off-the-map/
├── index.html
├── src/
│   ├── css/
│   │   └── styles.css
│   └── assets/
│       └── img/
│           └── mountain.png
├── design/
│   ├── desktop.png
│   └── mobile.png
├── recommendations/
├── .gitignore
└── README.md
```

## Run locally

```bash
git clone https://github.com/wizzzard1/off-the-map.git
cd off-the-map
git switch develop
```

Open `index.html` in a browser or use the Live Server extension in VS Code. No dependencies or build tools are required.

## Accessibility

Semantic landmarks, a skip link, descriptive alternative text, visible keyboard focus and labelled sections are included. The brand text contrast was adjusted from 2.82:1 to 6.15:1 against the page background.

## Verification

The layout uses CSS breakpoints for mobile, tablet and desktop. Full browser-based accessibility checks, W3C HTML validation, visual comparison with the design reference and Lighthouse performance testing should be completed before release.

## Git workflow

The `main` branch contains the initial repository setup. Development takes place in `feature/vanilla-implementation`, based on `develop`. Completed changes are reviewed through a pull request targeting `develop`.

Author: [Taisiia Nemtseva (@wizzzard1)](https://github.com/wizzzard1).
