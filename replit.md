# Programadores para la Paz – Semana 2 Día 5

## Overview
Static educational web project for the "Formulario Participa" exercise. Plain HTML and CSS, no build step.

## Project Structure
- `semana2/` – Source files served by the dev server
  - `index.html` – Participation form
  - `styles.css` – Stylesheet
  - `checklist-accesibilidad.txt` – Accessibility checklist
  - `reflexion-verificacion.txt` – Verification reflection
- `instrucciones/` – Activity instructions
- `README.md` – Original assignment instructions

## Replit Setup
- Runtime: Python 3.11 (used only for `http.server`)
- Workflow: `Start application` runs `python -m http.server 5000 --bind 0.0.0.0 --directory semana2` on port 5000 (webview)
- Deployment target: `autoscale` serving the static site from `semana2/`
