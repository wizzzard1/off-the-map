# off the map.

## Description

Off the Map is an accessible, responsive hiking website based on an original visual design. It presents three different landscapes in Catalonia — coast, forest, and mountains — and provides general advice for planning a walk.

This is the vanilla implementation for IT Academy's Responsive and Accessible Layout exercise. It is built with plain HTML and CSS, without JavaScript, frameworks, build tools, or external dependencies.

The landscape image was sourced from the internet. The route descriptions are illustrative and do not represent official hiking itineraries.

## Preview

### Desktop

<img src="design/desktop.png" alt="Desktop design preview of Off the Map" width="720">

### Mobile

<img src="design/mobile.png" alt="Mobile design preview of Off the Map" width="260">

## Project Structure

```text
off-the-map/
├── index.html                     # Main page
├── src/
│   ├── css/
│   │   └── styles.css              # CSS styles and responsive layout
│   └── assets/
│       └── img/
│           └── mountain.png       # Landscape image
├── design/
│   ├── desktop.png                # Desktop design reference
│   └── mobile.png                 # Mobile design reference
├── recommendations/               # Best practices and Git documentation
├── .gitignore
├── README.example.md
└── README.md
```

This project follows a Git branching strategy in which each implementation is developed on a separate feature branch based on `develop`. Each iteration has its own README with instructions specific to the technologies used.

```text
main
└── develop
    └── feature/vanilla-implementation
```

Separate feature branches may be created from `develop` for future iterations, such as `feature/sass-implementation` and `feature/tailwind-implementation`. These future implementations are not part of the current vanilla version.

Changes are reviewed through a pull request targeting `develop`, rather than being made directly on `main`.

## Technologies Used

- **HTML5** - Semantic structure and accessible content.
- **CSS3** - Styling, CSS Grid, Flexbox and responsive media queries.
- **Git and GitHub** - Version control and repository management.
- **Figma** - Visual design reference and responsive layouts.

## Installation and Execution

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari).
- A code editor (VS Code is recommended).
- Git installed to clone the repository.

### Steps to run the project

1. **Clone the repository:**

   ```bash
   git clone https://github.com/wizzzard1/off-the-map.git
   ```

2. **Navigate to the project folder and switch to the vanilla implementation:**

   ```bash
   cd off-the-map
   git switch feature/vanilla-implementation
   ```

3. **Open the HTML file in your browser:**

   - Option 1: Double-click on `index.html`.
   - Option 2: Use Live Server in Visual Studio Code (recommended).

No packages need to be installed.

### Using Live Server in VS Code (recommended)

1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension.
2. Open the project folder in VS Code.
3. Right-click on `index.html`.
4. Select **Open with Live Server**.

## Usage

Customize the project by editing:

- `index.html` - Modify the content and semantic structure.
- `src/css/styles.css` - Change styles, colors, typography, and responsive layouts.
- `src/assets/img/` - Add or replace images.
- `design/` - Refer to the desktop and mobile design mockups.

The layout uses a mobile-first approach, with CSS Grid and Flexbox, relative units, fluid typography, semantic elements, labeled sections, descriptive alternative text, and visible keyboard focus.

## Contributors

- **Taisiia Nemtseva** - [wizzzard1](https://github.com/wizzzard1)

## License

No license file is currently included in this repository. The image's original source and usage rights should be documented before redistribution.

---

If you liked this project, give it a star on GitHub.
