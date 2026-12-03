<p align="center">
  <img src="assets/upscalar-wordmark.png" alt="UpScalar — Digital Growth + AI Solutions" width="560">
</p>

<h1 align="center">UpScalar — Digital Growth + AI Solutions</h1>

<p align="center"><strong>Build smarter. Automate better. Grow further.</strong></p>

UpScalar helps businesses build websites, custom software and AI-powered solutions. We create practical digital products and systems that help teams work smarter, improve customer experiences and scale with technology.

This repository contains the official UpScalar website, built with HTML, CSS and JavaScript and deployed through Netlify.

---

## Services

- **Web Development:** Business websites, landing pages and custom web applications.
- **Custom Software:** Software systems, database design and business-specific digital tools.
- **AI Automation:** Workflow automation, AI assistants and chatbot development.
- **Data & Analytics:** Data analysis, dashboards and business insights.
- **Computer Vision:** Image and video analysis, detection and visual quality workflows.
- **Digital Growth:** SEO, performance marketing, conversion optimization and related growth services.

## Website Features

- Responsive layouts for desktop, tablet and mobile.
- UpScalar brand identity and logo assets.
- Services, industries, work, team, insights and contact sections.
- Mobile navigation and interactive page elements.
- Free-audit request form integrated with Netlify Forms.
- SEO-oriented page title, description, semantic content and social-sharing metadata.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic content |
| CSS3 | Styling, responsive layouts and animations |
| JavaScript | Navigation, interactions and UI behavior |
| Netlify | Static hosting and form handling |
| Git & GitHub | Version control and continuous deployment |

No frontend framework, build command or backend server is required for the static website.

## Project Structure

```text
UpScalar-Website/
├── index.html
├── styles.css
├── script.js
├── netlify.toml
├── README.md
└── assets/
    ├── upscalar-symbol.png
    ├── upscalar-wordmark.png
    ├── upscalar-favicon.png
    ├── upscalar-social-card.jpg
    └── upscalar-business-growth-illustration.webp
```

## Run Locally

### Option 1: Python

From the project directory, run:

```bash
python -m http.server 8080
```

Then open <http://localhost:8080>.

### Option 2: VS Code Live Server

1. Open the project folder in VS Code.
2. Install the Live Server extension.
3. Open `index.html`.
4. Right-click and choose **Open with Live Server**.

## Deploy to Netlify

The included `netlify.toml` sets the project root (`.`) as the publish directory. No build command is required.

For Git-based deployment:

1. Push the project to your GitHub repository.
2. Connect that repository to the existing Netlify site.
3. Set the production branch to `main`.
4. Leave the build command and base directory empty.
5. Set the publish directory to `.`.

After the repository is connected, pushing commits to the production branch triggers an automatic Netlify deployment.

## Free Audit Form

The website uses Netlify Forms with the form name `growth-audit`. After deployment, open the Netlify dashboard and check **Forms** to confirm that the form has been detected and to view submissions.

## Brand Assets

- `assets/upscalar-symbol.png` — UpScalar symbol used in the footer.
- `assets/upscalar-wordmark.png` — Full horizontal UpScalar logo lockup.
- `assets/upscalar-favicon.png` — Browser and home-screen icon.
- `assets/upscalar-social-card.jpg` — Open Graph and social preview image.

Keep these filenames and paths unchanged unless the corresponding references in `index.html` are updated as well.

## Contributing

This repository maintains the official UpScalar website. Before submitting changes, test the page locally and preserve existing section anchors, responsive behavior, accessibility and working form functionality.

## License

No open-source license has been assigned. All rights are reserved by UpScalar unless otherwise stated.

---

**UpScalar — Digital Growth + AI Solutions**  
*Build smarter. Automate better. Grow further.*
