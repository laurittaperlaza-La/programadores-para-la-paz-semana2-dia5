# Programadores para la Paz – Semana 2 Día 5

## Overview
Static educational website for the "Programadores para la Paz" course (Week 2, Day 5). Contains a community participation form ("Formulario Participa") along with accessibility checklist and verification reflection notes.

## Project Structure
- `semana2/` — Source files served as the static site
  - `index.html` — Main participation form page
  - `styles.css` — Page styling
  - `checklist-accesibilidad.txt` — Accessibility checklist
  - `reflexion-verificacion.txt` — Responsible verification reflection
- `instrucciones/` — Course instruction documents
- `README.md` — Activity instructions for students

## Tech Stack
- Plain HTML/CSS (no build step)
- Served via Python's built-in `http.server` in development

## Replit Setup
- **Workflow**: `Start application` runs `python3 -m http.server 5000 --bind 0.0.0.0 --directory semana2` on port 5000 (webview).
- **Deployment**: Configured as a static deployment with `publicDir = semana2`.
