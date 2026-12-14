# Mostafa Sherif | Online CV

A browser-based CV presenting professional experience, projects, education, courses and technical skills.

## Highlights

- Single-page sections for experience, projects, education and skills.
- Links to selected GitHub projects and professional profiles.
- Animated introduction text.
- Existing CSS/SCSS styling and bundled browser libraries.

## Run locally

Serve the repository root with a local HTTP server. With Python installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/index.html`. This is a static frontend; there is no package installation or build command in this repository.

## Project structure

- `index.html` — CV content and links
- `css/` — compiled styles
- `scss/` — SCSS sources
- `js/site.js` — page interaction code
- `img/` — page imagery
- `fonts/` — local fonts

## Current scope

- The CV content and downloadable documents are maintained separately from the GitHub profile README.
- Review dates, role descriptions and external links when updating this historical CV version.
- No backend or form-processing service is included.
