# Copilot Instructions for School Lunch ERP

## Project Overview
This is a Node.js web application for school lunch ERP system, designed for Thai educational institutions. The system manages lunch programs with Thai language support using Sarabun font.

## Font Integration
- Use Sarabun font for all Thai text via Google Fonts CDN
- Import via `/assets/css/fonts.css` in HTML head or CSS
- CSS variable `--font-sans` defines the font stack
- For local fonts, place .woff2/.woff files in `assets/fonts/` and use `@font-face`

## Development Setup
- Node.js 20.x (as per CI/CD workflow)
- Standard npm commands: `npm install`, `npm run build`, `npm run test`
- Deploy to Azure Web Apps via GitHub Actions

## Architecture Patterns
- Static assets in `assets/` directory
- CSS in `assets/css/` with fonts.css for typography
- Thai language documents and forms in root directory

## Key Files
- `assets/css/fonts.css`: Font loading and CSS variables
- `FONT_INTEGRATION.md`: Font setup documentation
- `.github/workflows/azure-webapps-node.yml`: CI/CD pipeline

## Conventions
- Use Thai Sarabun font for UI text
- Follow standard Node.js project structure when implementing
- Include Thai language support in forms and interfaces