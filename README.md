# Neurocomputación desde Cero

Curso abierto de neurociencia computacional y teórica: de la membrana de una neurona a las redes, la plasticidad y los modelos del cerebro a gran escala.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de [Visión desde Cero](https://wowito68.github.io/vision-desde-cero/). El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- El código de las clases usa solo Python estándar: `python3` basta para ejecutarlo.
