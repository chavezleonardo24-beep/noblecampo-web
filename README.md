# Noble Campo — sitio web

Sitio estático de noblecampo.com.ar, migrado desde Hostinger Website Builder a GitHub Pages.

## Estructura

- `index.html`, `menu-parrilla-gourmet/`, `sobre-nosotros-parrilla-gourmet/`, `contactoparrillagourmetcipolletti/` — páginas del sitio
- `_astro-*/` — CSS y JS del sitio (generados por el builder original)
- `assets/` — imágenes propias del local, copiadas localmente para no depender de la cuenta de Hostinger

## Dominio

El sitio espera servirse en `noblecampo.com.ar` (dominio canónico embebido en el JS del builder, sin `www`). Configurar DNS para que el apex apunte a GitHub Pages, y redirigir `www.noblecampo.com.ar` al apex.
