# Jhon Alejandro Piraquive — Hoja de vida

Sitio personal (hoja de vida interactiva, bilingüe ES/EN) desplegado en [GitHub Pages](https://jhonpiraquive.github.io).

**Marca:** *Construyendo el futuro digital.*

> El material de enseñanza vive ahora en un repositorio y sitio aparte (**portal-docente**, de acceso
> privado para estudiantes). Este repositorio contiene solo la hoja de vida.

---

## Qué incluye

| Área | Descripción |
|------|-------------|
| **Portafolio** | Hoja de vida bilingüe (ES/EN): experiencia, habilidades, certificaciones, publicaciones e intereses. Exporta HV/CV en PDF. |
| **Knowledge Base (`kb/`)** | ADRs, identidad de marca, inventario de contenido y archivo del sitio legacy. |

## Stack técnico

- **Next.js 16** (App Router) con export estático (`output: 'export'`)
- **React 19** + **TypeScript**
- **next-intl** — internacionalización ES/EN
- **Tailwind CSS 4** + design system **claymorphism** (tokens en `src/styles/`)
- **react-pdf** / **@react-pdf/renderer** para la vista y exportación del CV
- Deploy automático vía **GitHub Actions** → carpeta `out/`

---

## Inicio rápido

Requisitos: Node.js 20+ y npm.

```bash
npm ci
npm run dev        # http://localhost:3000 — redirige a /es/
npm run build      # genera out/ + redirects legacy + sitemap
npm run lint
```

---

## Estructura

```
src/
  app/[locale]/              # Rutas Next.js del portafolio
  components/{clay,layout,portfolio,resume,ui}/
  content/portfolio/{es,en}.json   # Contenido del CV
  lib/                             # Contenido, estadísticas, PDF
  messages/{es,en}.json            # Traducciones UI
  styles/                          # tokens.css, clay.css
public/assets/                     # Imágenes y certificaciones
kb/                                # Knowledge base (ver kb/README.md)
scripts/                           # Redirects y sitemap (post-build)
.github/workflows/deploy.yml       # CI/CD GitHub Pages
```

Consultar **[kb/README.md](kb/README.md)** antes de cualquier cambio.

---

## Deploy

Push a `main` o `master` dispara `.github/workflows/deploy.yml`: `npm ci` + `npm run build`, subida de `out/` y
deploy a GitHub Pages. Configuración en `next.config.ts` (`output: 'export'`, `trailingSlash: true`,
`images.unoptimized: true`).

---

## Seguridad e información sensible

Este repositorio es **público**. Antes de hacer commit:

- No subir `.env*`, claves API, tokens ni certificados (`.pem`, `.key`): cubiertos por `.gitignore`.
- Los datos de contacto del portafolio y los PDFs de certificaciones son públicos a propósito.
- Ejecutar `git diff` antes de push para verificar que no se incluyan archivos no deseados.
- Material de enseñanza, guías docentes y rúbricas **no** van aquí: pertenecen al repositorio privado del portal docente.

---

## Licencia

Contenido del portafolio © Jhon Alejandro Piraquive.
