# Brytan Labs — Landing page

Landing page de **Brytan Labs**, estudio de software a medida, aplicaciones web y agentes de IA. Es un sitio estático de una sola página construido con HTML, Tailwind CSS y JavaScript vanilla, con animaciones e interacciones sin framework.

**Sitio publicado:** https://brayandev16.github.io/brytanlabs-landing/

## Funcionalidades

- Hero con fondo WebGL animado.
- Carruseles de servicios y casos de estudio.
- Secciones de beneficios, proceso y preguntas frecuentes.
- Formulario de consulta (maqueta visual; ver notas).
- Header sticky con scrollspy, menú móvil y enlaces de contacto.
- Metadatos SEO y Open Graph.
- Diseño responsive y tema oscuro.

## Stack

| Capa | Tecnología |
| --- | --- |
| Markup | HTML5 |
| Estilos | Tailwind CSS 3.4 |
| Interacción | JavaScript vanilla |
| Tipografías | Geist, JetBrains Mono y Space Grotesk |
| Build | Tailwind CLI |
| Hosting | GitHub Pages (repositorio de despliegue separado) |

## Requisitos

- Node.js 18 o superior.
- npm.

## Desarrollo

```bash
npm install
npm run watch:css
npx serve .
```

Abre `http://localhost:3000/index2.html`.

> El archivo editable es `index2.html`. El sitio publicado vive en el repositorio de despliegue `brytanlabs-landing`.

Para compilar el CSS una sola vez:

```bash
npm run build:css
```

## Estructura

```text
.
├── index2.html             # Página fuente
├── src/input.css           # Entrada de Tailwind
├── assets/css/tailwind.css # CSS compilado
├── assets/img/             # Fondos, OG image y portafolio
├── assets/img2/            # Tarjetas e imágenes de secciones
├── tailwind.config.js      # Tokens de diseño y contenido escaneado
└── package.json
```

## Personalización

- **Contenido**: edita `index2.html`.
- **Colores, tipografías y breakpoints**: `tailwind.config.js`.
- **Estilos personalizados**: `src/input.css` y bloques `<style>` de la página.
- **Imágenes**: `assets/img/` y `assets/img2/`.
- **SEO**: título, descripción, canonical y Open Graph en el `<head>`.

## Antes de publicar

- Reemplaza `TU_NUMERO_WHATSAPP` en el enlace de WhatsApp por el número real.
- El formulario actual solo muestra un `alert`; conéctalo a un backend, Formspree, Netlify Forms u otro servicio si debe enviar consultas.
- Actualiza las URLs canónicas y de Open Graph si el sitio cambia de dominio.
- Verifica el correo de contacto `contacto@brytanlabs.dev`.

## Despliegue

Este repositorio contiene el código fuente. La versión pública se sirve desde el repositorio `brytanlabs-landing` mediante GitHub Pages:

1. Genera el CSS con `npm run build:css`.
2. Copia el HTML construido como `index.html` y la carpeta `assets/` al repositorio de despliegue.
3. Haz commit y push en `brytanlabs-landing`.

El directorio `deploy/` y los artefactos de `.preview/` están ignorados en este repositorio.

## Seguridad

- `.gitignore` excluye dependencias, variables de entorno, llaves y artefactos de vista previa.
- No se incluyen secretos ni credenciales.
- No publiques el directorio `deploy/` ni archivos `.env` en el repositorio fuente.
